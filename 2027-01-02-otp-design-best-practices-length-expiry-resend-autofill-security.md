---
layout: post
title: "OTP Design Best Practices: Code Length, Expiry, Resend Rules, Autofill and Security"
description: "A practical guide to designing one-time password (OTP) flows that are easy to use and hard to abuse: code length, expiry, resend limits, message wording, autofill, rate limiting, fallbacks and the limits of SMS OTP."
date: 2027-01-02
tags: ["otp", "sms-otp", "authentication", "rate-limiting", "autofill", "security", "telecom"]
topic: telecom
read_mins: 7
audience: "Product owners, designers and developers who add phone number verification or login codes to an app or website"
---

A one-time password (OTP) looks simple: send a code, the user types it in. In practice, the details decide whether people sign in smoothly, or give up, or whether attackers abuse your system and run up your messaging bill.

This guide covers the design choices that matter most, in plain language. If your OTPs are not arriving at all, start with our guide on [why OTP SMS messages are not delivered in India]({{ '/2026/11/21/otp-sms-not-delivered-india-causes-fixes/' | relative_url }}). This page is about designing the flow well.

## Quick answer

Use a **6-digit random code** that expires in **a few minutes**, works **once**, and is **tied to the specific request**. Limit how often a person can ask for a new code and how many wrong guesses are allowed. Write a **short, clear message** that supports automatic code entry. Offer **another way** to verify when SMS fails. And remember that SMS is a convenient factor, not the strongest one, so protect high-risk actions with more than a text message.

## The basics of a good OTP

| Design choice | Good practice |
| --- | --- |
| Code generation | Use a secure random number generator, not a predictable sequence, a timestamp or part of the phone number |
| Length | Six digits is a common balance of security and usability. Longer codes are harder to type on a phone |
| Expiry | Short, for example a few minutes. Long enough for slow networks, short enough to limit risk |
| One use | A code works once. After success, it is invalid |
| Binding | Tie the code to the user, the action and the device or session that requested it |
| Storage | Store only a hash of the code on your server, where practical, and delete it after use or expiry |
| Wrong guesses | Allow only a few attempts, then lock the code and require a new one |
| New code | Issuing a new code invalidates the old one |
{: .table .table-sm .table-bordered .table-striped }

## Expiry and timing

- **Pick an expiry that fits delivery reality.** SMS is usually fast but not guaranteed, so allow time for delays. Many services use a few minutes.
- **Show the user a countdown** or a clear message, so they know how long the code is valid.
- **Do not make the time so short that late messages are useless,** and do not make it so long that a stolen code can be used much later.
- **Handle clock differences** by checking expiry on your server, not in the browser.

## Resend rules

A "resend" button is helpful, and also a target for abuse.

- **Make the user wait** before they can request another code, for example 30 to 60 seconds, with a visible timer.
- **Limit the number of codes** per phone number, per account, per device and per IP address within a time window.
- **Invalidate the previous code** when a new one is sent, and tell the user which one to use.
- **Do not reveal too much.** Messages like "this number is not registered" can let attackers test which numbers have accounts. Where appropriate, use a neutral message.
- **Offer a different channel** after a failed resend, such as a voice call, WhatsApp message or email, if you have consent and support for it.

## Rate limiting and abuse protection

OTP endpoints are attacked in two ways: guessing codes, and triggering large numbers of messages (sometimes called SMS pumping or toll fraud), which cost you money.

- **Limit attempts** per code, per user and per IP address.
- **Limit sends** per number, per account, per device and per country or region, and watch for sudden jumps.
- **Add a bot check** where it fits, such as a challenge before sending a code from a public form.
- **Monitor your costs and volumes** by country and route, and set alerts for unusual spikes.
- **Block or restrict destinations** you do not serve.
- **Log** requests, but mask phone numbers and never log the code itself.

## Message wording

A good OTP message is short, clear and safe:

- Say **who it is from** and **what the code is for**.
- Put the **code** where it is easy to see and copy.
- Tell the user **not to share** the code.
- Keep it **short** to avoid extra message segments and cost. Our guide on [SMS segments, GSM-7 and UCS-2]({{ '/2026/12/09/sms-segment-calculator-explained-gsm-7-vs-ucs-2-cost-examples/' | relative_url }}) explains how to check this.
- Avoid links in OTP messages, because they look like phishing and can trigger filtering.

An example:

```
123456 is your Acme verification code. It expires in 5 minutes. Do not share it with anyone.
```

In India, the wording of an OTP message must match your registered template exactly. See our [DLT registration guide]({{ '/2026/11/17/dlt-registration-sms-india-step-by-step/' | relative_url }}).

## Autofill: make typing unnecessary

On many phones and browsers, a code can be filled in automatically, so that the user does not need to switch apps and copy it.

- **Mark up the input field** with the HTML attribute `autocomplete="one-time-code"`, so that browsers and phones can suggest the code.
- **Use `inputmode="numeric"`** to bring up a number keypad.
- **Follow your platform's message format** for automatic code detection. Android and iOS have mechanisms that recognise codes in messages, and some browsers support a format that ties a code to your website's domain. These features vary by platform and version, so check the current documentation for each.
- **Do not split the code into six separate boxes** unless you handle paste and autofill carefully, because many implementations break them.
- **Keep the field focused** and allow pasting.

## Error messages and recovery

- Say what went wrong: **wrong code**, **expired code** or **too many attempts**.
- **Never show the code in the interface,** even in test builds that could reach production.
- Offer **"Send a new code"** and **"Use a different method"** right where the error appears.
- Let the user **correct a mistyped phone number** without starting from scratch.
- Make the flow work with **screen readers** and keyboard navigation.

## The limits of SMS OTP

SMS OTP is widely used and familiar, but it has weaknesses:

- **SIM swap and number takeover.** If an attacker takes over a phone number, they receive the codes.
- **Phishing.** A user can be tricked into typing a code into a fake website, or reading it out to a scammer.
- **Interception and delivery problems.** Messages can be delayed, filtered or not delivered at all.

Security guidance, such as the US NIST digital identity guidelines, treats SMS-based codes as a restricted authenticator because of these risks. For high-risk actions, such as changing a password, adding a payee or making a large payment, consider stronger methods: an authenticator app, a hardware security key or passkeys, along with checks on the device and behaviour.

Also **tell users to be careful.** Remind them that you will never ask for a code over the phone or by chat.

## Operational points

- **Plan for delivery failures.** Track delivery rates by operator and country, and alert on drops. See our [SMS API integration checklist]({{ '/2026/12/31/sms-api-integration-checklist-delivery-receipts-webhooks-retries-idempotency/' | relative_url }}).
- **Do not retry old codes for long.** After a short window, send a new code instead.
- **Test with real phones and networks,** not only in a sandbox.
- **Consider cost.** OTPs are cheap per message but can add up at scale, especially with abuse.

## OTP design checklist

- ✅ Codes come from a secure random generator, and are six digits long
- ✅ Each code expires after a few minutes and works only once
- ✅ Codes are tied to the user, action and session, and stored as a hash
- ✅ Wrong guesses are limited, and a new code invalidates the old one
- ✅ Resend has a timer, and sends are limited by number, account, device and IP
- ✅ Costs and volumes are monitored by country, with alerts for spikes
- ✅ The message is short, names your brand, contains no link and says not to share the code
- ✅ The input field supports autofill, paste and a numeric keypad
- ✅ Error messages are clear, and a fallback method is available
- ✅ High-risk actions need a stronger method than SMS alone

## Common mistakes

- **Using predictable codes.**
- **No limit on resends,** which invites abuse and large bills.
- **Long expiry times** that give attackers time to guess or reuse codes.
- **Messages with links.**
- **Revealing whether a number has an account.**
- **Breaking autofill** with custom input boxes.
- **Using SMS alone** for high-value actions.

## FAQ

**Should an OTP be 4, 6 or 8 digits?**
Six digits is a common compromise. With attempt limits and short expiry, it gives a good level of protection while staying easy to type.

**How long should an OTP last?**
Long enough for slow delivery, and short enough to limit risk. Several minutes is common. Choose a value that suits your users and risk level.

**Is an email OTP better than an SMS OTP?**
Neither is always better. Email can be easier to deliver, and SMS is faster for many users, but both have weaknesses. Use more than one method where risk is high.

**Can I reuse an OTP for several actions?**
No. Each code should apply to one request.

**What if the SMS does not arrive?**
Offer a resend after a short wait, then another channel. Check your delivery reports for operator-level problems.

{% include lead-form.html topic="telecom" title="Need help designing or delivering OTP messages?" text="Tell us about your app and where your users are, and we will point you in the right direction." %}

## Further reading

- Our guides on [choosing a CPaaS or SMS provider]({{ '/2026/11/24/how-to-choose-cpaas-sms-provider-india-checklist/' | relative_url }}) and [WhatsApp Business API setup]({{ '/2026/11/18/whatsapp-business-api-india-how-to-get-started/' | relative_url }})
- The documentation of your mobile platforms and browsers, on one-time code autofill, and the current NIST digital identity guidelines

*This guide is for general information. Security requirements depend on your risk, users and local rules. Have a security professional review authentication for high-risk systems.*
