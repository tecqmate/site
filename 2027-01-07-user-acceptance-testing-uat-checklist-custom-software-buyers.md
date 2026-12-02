---
layout: post
title: "User Acceptance Testing (UAT) for Custom Software: A Practical Checklist for Buyers"
description: "Before you pay the final invoice, test the software the way your team will really use it. Learn what UAT is, how to prepare, who should test, how to log and rank defects, when to sign off and templates you can copy."
date: 2027-01-07
tags: ["uat", "user-acceptance-testing", "software-testing", "software-outsourcing", "project-management", "acceptance-criteria", "software"]
topic: software
read_mins: 8
audience: "Founders, product owners and business managers who have commissioned custom software or a website and need to accept it from a vendor"
---

A development team tells you the software is "ready". The demo looked fine. But will it work on a normal Tuesday, with your real data, your staff and your customers? **User acceptance testing (UAT)** is how you find out before you sign off, and before the final payment.

This guide explains UAT in plain language, with a process, templates and a checklist you can use on any custom software or website project.

## Quick answer

UAT is the final round of testing, done **by the people who will use the software**, against the **acceptance criteria** you agreed at the start. Prepare a test environment with realistic data, write test cases from your requirements, log every problem with a clear severity, agree **exit criteria** (what must be fixed before sign-off), and only accept the work when those criteria are met. Tie your final payment to acceptance.

## What UAT is, and what it is not

| Testing type | Who does it | Question it answers |
| --- | --- | --- |
| Developer testing | The development team | Does the code work as the developer intended? |
| QA or system testing | The vendor's testers | Does the whole system meet the technical requirements? |
| **User acceptance testing** | **You and your users** | **Does it do what our business needs, in our real situations?** |
| Production monitoring | Operations | Is it working well for real customers now? |

UAT does not replace the vendor's own testing. It is your last chance to catch gaps between what was built and what your business actually needs. It is not the time to add new features. New ideas go on a list for a later release.

## Before UAT: what to have in place

1. **Acceptance criteria.** Written, testable statements of what "done" means for each feature. If you wrote a project brief, the must-have list is the starting point. See our guide on [writing a software project brief]({{ '/2026/11/23/how-to-write-software-project-brief-rfp-template/' | relative_url }}).
2. **A test environment** that matches production as closely as possible, separate from live data.
3. **Realistic test data.** Use anonymised or invented data. Do not put real customer data into a test system without proper safeguards.
4. **Test accounts** for each type of user, such as admin, staff and customer.
5. **A test plan** with scope, dates, people and the process for reporting problems.
6. **A named person on the vendor side** who fixes defects and answers questions.
7. **A contract that links acceptance to payment.** See our guide on [contract models]({{ '/2026/11/26/fixed-price-vs-time-and-materials-vs-dedicated-team/' | relative_url }}).

## Who should test

- **Real users** from each role: the person who takes orders, the person who approves them, the person who runs the reports.
- **A product owner** who knows the requirements, and can decide whether a problem is a defect or a new request.
- **A coordinator** who collects results and talks to the vendor.

Give testers time in their calendar. UAT done "between other jobs" misses things.

## Writing test cases

A test case is a short script: a goal, steps and an expected result. Base them on **real business scenarios**, not on screens.

| Field | Example |
| --- | --- |
| ID | UAT-014 |
| Feature | Order approval |
| User role | Manager |
| Precondition | An order of 500 is waiting for approval |
| Steps | 1. Log in as a manager. 2. Open the pending order. 3. Click Approve. |
| Expected result | The order status changes to Approved, and the customer receives a confirmation email |
| Actual result | (filled in during testing) |
| Status | Pass, Fail or Blocked |
| Notes and screenshot | |

Cover:

- **The main journeys** your business runs every day
- **Exceptions:** a wrong entry, a cancelled order, a refund, a missing field
- **Permissions:** can each role do only what it should?
- **Reports and exports:** are the numbers right?
- **Integrations:** payments, email, SMS, accounting and other connected tools
- **Devices and browsers** your users really use
- **Performance in normal use,** such as pages that feel slow with realistic data
- **Accessibility basics,** such as keyboard use and readable text

## Logging and ranking defects

Every problem should be recorded the same way:

| Field | What to write |
| --- | --- |
| Title | A short description of the problem |
| Steps to reproduce | Exactly what you did |
| Expected and actual result | What should happen, and what happened |
| Evidence | Screenshot, video or log |
| Severity | How serious it is (see below) |
| Environment | Browser, device, account, date and time |

**Severity levels**

| Severity | Meaning | Example | Usually |
| --- | --- | --- | --- |
| Critical | Blocks a key process or risks data loss or security | Customers cannot pay | Must be fixed before sign-off |
| High | A major feature is wrong, with no easy workaround | Totals calculate incorrectly | Must be fixed before sign-off |
| Medium | A feature works but poorly, or has a workaround | A filter resets after each search | Fix before sign-off, or agree a date |
| Low | A cosmetic or minor issue | A misaligned button | Can be fixed later |

Agree the severity definitions with the vendor **before** testing starts, so there is no argument during it.

## Exit criteria: when can you sign off?

Decide in advance what must be true to accept the software. For example:

- All **critical and high** defects are fixed and re-tested
- No more than an agreed number of **medium** defects remain, each with a fix date
- **All must-have test cases** have passed
- **Data migration** has been checked against the source
- **Documentation and training** have been delivered
- **Access and ownership:** you hold the admin accounts, code repository and hosting accounts, as agreed in the contract
- **Backups and a recovery plan** are in place

## The UAT process, step by step

1. **Kick-off.** Share the plan, the test cases, the accounts and the reporting process with testers and the vendor.
2. **Test round one.** Testers work through the cases and log defects.
3. **Triage.** The product owner and the vendor review each defect: confirm it, rank it, and decide who fixes it.
4. **Fix and release to the test environment.** The vendor fixes the defects and deploys a new build.
5. **Re-test.** Testers check each fix, and run a few related tests to make sure nothing else broke.
6. **Repeat** until the exit criteria are met.
7. **Sign-off.** The product owner confirms acceptance in writing, listing any known issues that were agreed for later.
8. **Go-live and hypercare.** Plan a short period after launch with extra support. Make sure there is a rollback plan.

For a wider view of working with a team in another time zone, see our guide on [managing a remote development team in India]({{ '/2026/11/29/manage-remote-development-team-india-us-uk-time-zones/' | relative_url }}).

## Sign-off template

> **Acceptance statement**
> Project: [name]. Version: [number]. Date: [date].
> We have completed user acceptance testing against the agreed acceptance criteria. All critical and high-severity defects found have been fixed and re-tested. The following known issues remain and are agreed to be fixed by [date]: [list].
> Signed: [name and role of the product owner], [date].

Keep the signed statement with the contract. It marks the point where the work is accepted and the warranty period typically begins.

## Common problems in UAT, and how to avoid them

| Problem | How to avoid it |
| --- | --- |
| Acceptance criteria were never written | Write them from the project brief before development, and agree them in the contract |
| Testers have no time | Schedule UAT days in advance, and protect them |
| Testers invent new requirements | Keep a separate list for change requests |
| The test environment differs from production | Ask the vendor for a matching setup, and check it |
| Defects are reported vaguely | Use a standard defect template |
| Disputes over what counts as a defect | Agree the definitions of severity and "defect" in advance |
| No re-testing of fixes | Re-test every fix, and a few related areas |
| Sign-off under pressure | Do not skip exit criteria to meet a date |

## UAT checklist

- ✅ Acceptance criteria are written, testable and agreed with the vendor
- ✅ A test environment with realistic, anonymised data is ready
- ✅ Test accounts exist for every user role
- ✅ Real users from each role are scheduled to test
- ✅ Test cases cover main journeys, exceptions, permissions, reports and integrations
- ✅ Severity levels and the defect template are agreed
- ✅ Exit criteria for sign-off are written down
- ✅ Defects are logged, ranked, fixed and re-tested
- ✅ Data migration, documentation and training are checked
- ✅ You hold the admin accounts, repository and hosting accounts
- ✅ A written acceptance statement is signed before the final payment
- ✅ A go-live plan, support period and rollback plan are ready

## Common mistakes

- **Treating the demo as acceptance.**
- **Letting the vendor test on your behalf.**
- **Using real customer data** in a test system without safeguards.
- **Signing off with critical defects** "to be fixed later".
- **Mixing defects and new feature requests.**
- **Skipping the check of who owns the accounts and code.**
- **No plan for support after go-live.**

## FAQ

**How long should UAT take?**
It depends on the size of the system. Small projects may need a few days, and larger ones several weeks, including time for fixes and re-testing. Agree the duration in the project plan.

**Who pays for fixing defects found in UAT?**
Defects against the agreed requirements should be fixed by the vendor under the contract or warranty. New features are separate change requests. State this in the agreement.

**Do I need special tools?**
Not necessarily. A shared spreadsheet or an issue tracker is enough for many projects. What matters is that every defect is recorded the same way.

**What if the vendor says a defect is "not in scope"?**
That is why acceptance criteria and a written specification matter. Compare the problem with what was agreed. If it was not agreed, it may be a change request.

**Can I do UAT in stages?**
Yes. For larger projects, test each release or module as it is delivered. Final UAT then focuses on the whole system working together.

{% include lead-form.html topic="software" %}

## Further reading

- Our guides on [hiring a software development company in India]({{ '/2026/11/17/hire-software-development-company-india-checklist-us-uk-buyers/' | relative_url }}) and [website maintenance plans]({{ '/2026/12/02/website-maintenance-plans-what-is-included-how-to-choose/' | relative_url }})
- Your lawyer, for payment, acceptance and warranty terms in the contract

*This guide is for general information and is not legal advice. Practices vary by project and vendor, so agree the process and criteria in your contract.*
