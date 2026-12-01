---
layout: post
title: "SMS API Integration Checklist: Delivery Receipts, Webhooks, Retries and Idempotency"
description: "How to integrate an SMS API without sending duplicates or losing delivery status. Message lifecycle, delivery receipts, safe retries, idempotency keys, webhook handling, monitoring and a developer checklist for production."
date: 2026-12-31
tags: ["sms-api", "delivery-receipts", "webhooks", "idempotency", "retries", "cpaas", "telecom"]
topic: telecom
read_mins: 9
audience: "Developers and technical founders integrating an SMS or messaging API into an application"
---

Sending a test SMS with an API takes ten minutes. Running SMS reliably in production takes more care. The common failures are not about the first request. They are **duplicate messages** after a retry, **missing delivery status** because a webhook was dropped, **"sent" confused with "delivered"**, and no alert when a route quietly degrades.

This guide covers the pieces of a solid SMS integration, in provider-neutral terms, with a checklist you can apply to any messaging API.

## Quick answer

Treat an SMS send as a **multi-step lifecycle**, not a single call. Generate your own **idempotency key** for every message so that retries cannot double-send. Retry only on **temporary** failures, with backoff. Receive **delivery receipts** through webhooks that you verify, acknowledge fast and process **asynchronously and idempotently**. Store the provider's message ID and status history, and monitor **delivery rate by operator and failure reason**, not just API success.

## The message lifecycle

A message passes through stages, and your provider reports them with different names. The common pattern:

| Stage | Meaning | What your system should do |
| --- | --- | --- |
| Accepted or queued | The provider received your request and gave it an ID | Save the ID against your own message record |
| Sent or submitted | The provider passed it to a carrier | Mark as in progress |
| Delivered | The carrier confirmed delivery to the handset | Mark as delivered |
| Failed or undelivered | The carrier or handset rejected it, with a reason code | Record the reason, and decide whether to retry or switch channel |
| Expired | It was not delivered within the validity period | Treat as undelivered |
| Unknown | No final status arrived | Do not assume success. Flag it, and reconcile later |

An API response of "accepted" means only that the provider took your request. It does **not** mean that the customer received anything. Our guide on [OTP SMS not being delivered]({{ '/2026/11/21/otp-sms-not-delivered-india-causes-fixes/' | relative_url }}) explains common reasons for failure in India.

## Design your own message record

Before you call the API, create a record in your database:

- Your **internal message ID** (unique)
- The **idempotency key** you will send to the provider
- Recipient number, in a standard international format
- Message type or template, and the content or template variables
- Status and a **status history** with timestamps
- The **provider's message ID** once you receive it
- Segment count and cost, if the provider reports them
- Failure reason code, when available

Having your own record means a restart, a retry or a lost response does not leave you guessing.

## Idempotency: never send twice by accident

Network calls fail in the middle. If your request times out, you do not know whether the provider received it. Retrying blindly can send the customer two OTPs or two reminders.

Ways to prevent duplicates:

1. **Use the provider's idempotency feature,** if it offers one, by sending a unique key with each request. Repeated requests with the same key should not create a second message.
2. **If it has none, deduplicate on your side.** Create the message record first with a unique constraint, send once, and update the record. A retry checks the record before sending.
3. **Make the key stable.** Derive it from the business event (for example, "order 8472 shipped"), not from a random value generated on every attempt.

A simple pattern:

```python
def send_sms(event_id, to, body):
    # 1. Create or fetch the message record keyed by the business event.
    record = db.get_or_create_message(key=event_id, to=to, body=body)
    if record.status in ("accepted", "delivered"):
        return record  # already handled, do not send again

    # 2. Call the provider with a stable idempotency key.
    try:
        resp = provider.send(
            to=to,
            body=body,
            idempotency_key=record.key,
            timeout=10,
        )
    except TemporaryError:
        schedule_retry(record, backoff=True)
        return record

    # 3. Save the provider's ID and status.
    record.provider_id = resp.id
    record.status = "accepted"
    db.save(record)
    return record
```

This is simplified. The point is the order: record first, stable key, then the call.

## Retries: when and how

| Situation | Retry? | Notes |
| --- | --- | --- |
| Network timeout or connection error | Yes | Use the same idempotency key |
| Provider server error (5xx) | Yes | With backoff |
| Rate limit (429) | Yes | Wait for the delay the provider suggests, and slow down |
| Invalid number, invalid template, authentication failure (4xx) | No | Fix the cause. Retrying will not help |
| Carrier rejection or content block | Usually no | Investigate, and consider another channel |
| Message expired undelivered | Depends | For OTPs, send a fresh code instead of the old one |

Retry rules to follow:

- **Exponential backoff with jitter,** so that many failures do not retry at the same moment.
- **A maximum number of attempts** and a maximum total time.
- **Do not retry OTPs for long.** A code that arrives ten minutes late is useless, so send a new one or offer another channel.
- **Respect rate limits,** and queue bulk sends so that you do not exceed your allowed throughput.

## Delivery receipts and webhooks

Providers report status changes through **webhooks**, which are calls from the provider to an endpoint on your server. Some also offer a status lookup API. Use webhooks for speed, and a periodic lookup as a safety net.

### Build the webhook endpoint carefully

1. **Verify authenticity.** Check the signature or token the provider supplies, over HTTPS. Reject requests that fail. Do not trust a request just because it knows your URL.
2. **Respond quickly with a 2xx status,** and do the real work in the background. A slow endpoint can cause the provider to time out and retry.
3. **Queue the event** for processing, so a traffic spike does not drop events.
4. **Process idempotently.** The same event can arrive more than once. Use the provider's event or message ID plus the status to ignore repeats.
5. **Handle out-of-order events.** A "delivered" event can arrive before a "sent" event. Use a status order (a small state machine) and never move a message backwards from a final state.
6. **Log the raw payload** for troubleshooting, with phone numbers masked.
7. **Plan for outages.** If your endpoint is down, the provider may retry for a period and then stop. Reconcile missing statuses with a lookup job.

For the wider pattern of reliable event delivery, see our guide on [webhook delivery, the outbox pattern and retries]({{ '/2026/11/15/reliable-webhook-delivery-outbox-pattern-and-retries/' | relative_url }}).

### A minimal webhook handler

```python
def handle_webhook(request):
    if not verify_signature(request):
        return 401

    event = parse(request.body)
    queue.enqueue("process_sms_status", event)  # work happens in the background
    return 200  # acknowledge quickly

def process_sms_status(event):
    record = db.find_by_provider_id(event.message_id)
    if record is None:
        return  # unknown message, log for review
    if event.id in record.seen_event_ids:
        return  # duplicate event
    if is_final(record.status) and not is_later(event.status, record.status):
        return  # ignore late or out-of-order updates
    record.apply_status(event.status, event.reason, event.timestamp)
    db.save(record)
```

## Inbound messages and opt-outs

If customers can reply, you will receive inbound messages through a webhook too. Handle:

- **Opt-out keywords** such as STOP, and update your suppression list right away, across every system that sends messages
- **Help requests,** with a simple response
- **Replies to OTPs or confirmations,** if your flow uses them

Consent and opt-out rules differ by country. See our guides on [US TCPA consent]({{ '/2026/12/20/tcpa-text-message-consent-2026-new-fcc-opt-out-rules/' | relative_url }}), [UK PECR rules]({{ '/2026/12/25/uk-sms-marketing-rules-pecr-consent-soft-opt-in-fines/' | relative_url }}) and [consent in India]({{ '/2026/11/30/customer-consent-sms-whatsapp-india-trai-dlt-dpdp/' | relative_url }}).

## Country requirements belong in the request

Many countries require registration before messages are delivered. Build these into your configuration, not into scattered code:

- **India:** your DLT-registered sender header and template ID. See our [DLT registration guide]({{ '/2026/11/17/dlt-registration-sms-india-step-by-step/' | relative_url }}).
- **US:** a registered 10DLC number or another verified route. See our [10DLC guide]({{ '/2026/12/16/us-10dlc-registration-guide-business-sms-brand-campaign/' | relative_url }}).
- **Other countries:** sender ID rules and registration vary, so check your provider's documentation.

Also keep the **message length** in mind. Special characters can split a message into several segments and raise its cost. Our guide on [SMS segments, GSM-7 and UCS-2]({{ '/2026/12/09/sms-segment-calculator-explained-gsm-7-vs-ucs-2-cost-examples/' | relative_url }}) explains how to check this before you send.

## Monitoring and alerts

API success rate alone hides most SMS problems. Track:

- **Delivery rate** by country, operator, template and route
- **Time to deliver,** the gap between send and delivered
- **Failure reasons,** grouped by code
- **Messages stuck without a final status** after a set time
- **Webhook health:** failures, latency and queue backlog
- **Cost per message and per delivered message,** including segments
- **Opt-out and complaint rates**

Set alerts for sudden drops in delivery rate or rises in failures. An OTP flow that silently stops delivering on one operator can lock out customers for hours before anyone notices. For measuring campaign results, see our guide on [measuring SMS and WhatsApp campaign results]({{ '/2026/12/07/measure-sms-whatsapp-campaign-results-delivery-clicks-cost-per-outcome/' | relative_url }}).

## Fallbacks

For critical messages, plan what happens when SMS fails:

- Another channel, such as a WhatsApp message, voice call or in-app notification
- A "resend" option for the user, with limits to prevent abuse
- A second provider or route for critical traffic, if your volume justifies it

See our [comparison of SMS, WhatsApp and RCS]({{ '/2026/11/16/sms-vs-whatsapp-vs-rcs-business-messaging-india/' | relative_url }}) and our [checklist for choosing a provider]({{ '/2026/11/24/how-to-choose-cpaas-sms-provider-india-checklist/' | relative_url }}). If you want to understand how messages are routed at scale, read our guide on [high-throughput SMPP routing engines]({{ '/2026/11/21/high-throughput-cpaas-sms-smpp-routing-engines/' | relative_url }}).

## Security and privacy

- Keep **API keys** in a secrets manager, never in code or logs, and rotate them.
- Use **HTTPS** everywhere, and verify webhook signatures.
- **Mask phone numbers** in logs and dashboards where you can.
- **Do not put sensitive data in messages,** such as full card numbers or passwords.
- Limit who can send, through role-based access, and log who sent what.
- Set a **retention period** for message content and logs, and delete data you no longer need.
- Protect OTP endpoints with **rate limits** per number and per IP address, to stop abuse and unexpected cost.

## SMS API integration checklist

- ✅ Each message has your own record, with a unique key, before any API call
- ✅ A stable idempotency key is sent with every request, or you deduplicate on your side
- ✅ Retries happen only for temporary failures, with backoff, jitter and a maximum
- ✅ "Accepted" is never treated as "delivered"
- ✅ Webhooks are verified, acknowledged quickly and processed in the background
- ✅ Webhook processing is idempotent and handles out-of-order events
- ✅ A lookup job reconciles messages that never received a final status
- ✅ Inbound replies and opt-outs update a shared suppression list
- ✅ Country-specific sender and template settings are in configuration
- ✅ Delivery rate, latency, failure reasons and cost are monitored, with alerts
- ✅ A fallback exists for critical messages such as OTPs
- ✅ API keys are in a secrets manager, and phone numbers are masked in logs

## Common mistakes

- **Retrying every error,** including invalid numbers and authentication failures.
- **Generating a new idempotency key on each retry,** which defeats the point.
- **Doing heavy work inside the webhook request,** causing timeouts and repeats.
- **Assuming webhooks always arrive.** Reconcile with a lookup.
- **Moving a message from "delivered" back to "sent"** because events came in the wrong order.
- **No limits on OTP requests,** which invites abuse and large bills.
- **Not testing failure paths,** such as provider downtime and slow responses.

## FAQ

**Do I need idempotency if my provider is reliable?**
Yes. The risk comes from network failures between your system and the provider, not from provider quality. A timeout leaves you not knowing whether the message was sent.

**Should I use webhooks or polling for delivery status?**
Use webhooks as the main path, and a polling or lookup job as a safety net for missing events.

**How long should I keep retrying an OTP?**
Briefly. An old code is useless. Send a new code or offer another channel after a short window.

**What is a good delivery rate?**
It varies by country, route and message type. Track your own baseline by operator, and investigate sudden changes.

**Can I use one integration for several providers?**
Yes, with an abstraction layer that maps each provider's statuses and errors to your own states. It makes switching and fallback easier.

{% include lead-form.html topic="telecom" title="Need help integrating SMS or WhatsApp APIs?" text="Tell us about your application and traffic, and we will point you in the right direction." %}

## Further reading

- Your provider's API documentation, especially its pages on idempotency, webhooks, rate limits and error codes
- Our guides on [choosing a CPaaS or SMS provider]({{ '/2026/11/24/how-to-choose-cpaas-sms-provider-india-checklist/' | relative_url }}) and [WhatsApp Business API setup]({{ '/2026/11/18/whatsapp-business-api-india-how-to-get-started/' | relative_url }})

*This guide is for general information. Features and error handling differ between providers, so test every failure path against your own provider before you go live.*
