---
layout: post
title: "Website Accessibility Law in 2026: What UK, US and EU Rules Mean for Your Business Site (with a WCAG Checklist)"
description: "The European Accessibility Act has applied since June 2025, US ADA website lawsuits continue and the UK's Equality Act covers digital services. See which rules may apply to your website, what WCAG 2.1 and 2.2 AA mean in practice, and a practical checklist for fixing the most common problems."
date: 2026-12-29
tags: ["accessibility", "wcag", "european-accessibility-act", "ada", "equality-act", "website-development", "compliance", "software"]
topic: software
read_mins: 9
audience: "Business owners, product owners and developers in the UK, US and EU who run a website or web app for customers"
---

Accessibility used to be a nice-to-have. In 2026 it is a legal and commercial issue for many websites. In the EU, accessibility law for consumer-facing services has been enforceable since June 2025. In the US, private lawsuits over website accessibility continue. In the UK, disability discrimination law applies to digital services.

This guide explains, in plain language, which rules may apply to your website, what the technical standard (WCAG) asks for, and how to start fixing the most common problems.

*This is general information, not legal advice. Accessibility law differs by country, sector and business size, and it is changing. Ask a lawyer which rules apply to you.*

## Quick answer

Aim for **WCAG 2.2 Level AA** on your key customer journeys: browsing, searching, forms, checkout and account pages. WCAG 2.1 AA is the level most laws and courts reference today, and 2.2 builds on it, so targeting 2.2 covers both. Fix real code problems instead of relying on an accessibility "widget", test with a keyboard and a screen reader, publish an accessibility statement and keep checking as your site changes.

## Which rules may apply to you?

| Where your customers are | Main rules | What it means in practice |
| --- | --- | --- |
| EU (including non-EU businesses selling to EU consumers) | European Accessibility Act (EAA), in application since 28 June 2025 | Covers consumer-facing digital services such as e-commerce, banking services and e-books. The technical standard referred to is EN 301 549, which currently points to WCAG 2.1 AA, with a newer version moving to WCAG 2.2 |
| UK | Equality Act 2010, which requires reasonable adjustments and applies to digital services. Public sector bodies also have accessibility regulations and must publish an accessibility statement | A business with only UK customers is not covered by the EAA, but WCAG 2.1 AA is the working benchmark |
| US, private businesses | ADA Title III, enforced mainly through lawsuits | WCAG 2.1 AA is the standard that courts and plaintiffs commonly use |
| US, state and local government | ADA Title II web rule | The DOJ issued an interim final rule in April 2026 that moved the compliance dates to 26 April 2027 for entities serving 50,000 or more people and 26 April 2028 for smaller ones, according to published summaries |

A few points on the EU rules:

- The EAA applies to many businesses outside the EU that sell to EU consumers.
- Micro-enterprises that provide services (generally fewer than 10 employees and small turnover) are treated differently. Check the rules in each EU country where you sell.
- Enforcement is handled by national authorities, so details and penalties vary by country.
- Content published before 28 June 2025 has a longer transition for some requirements, and new content must comply from launch.

## What WCAG asks for

WCAG (Web Content Accessibility Guidelines) is the international standard, published by the W3C. It is organised around four principles: content must be **perceivable**, **operable**, **understandable** and **robust**. Levels A, AA and AAA show how strict a requirement is. Most laws refer to **Level AA**.

**What WCAG 2.2 added to 2.1:** among other things, a minimum size for touch and click targets, a rule that the focused item must not be hidden behind other content, alternatives to dragging movements, consistent placement of help, not asking users to re-enter information they already gave, and accessible ways to log in that do not rely on solving a puzzle or remembering a code.

## The most common problems, and how to fix them

| Problem | Why it matters | Fix |
| --- | --- | --- |
| Images with no text alternative | Screen reader users cannot tell what the image shows | Add meaningful `alt` text. Use empty `alt` for decorative images |
| Low colour contrast | People with low vision cannot read the text | Aim for at least 4.5:1 for normal text and 3:1 for large text |
| Site cannot be used with a keyboard | Many people cannot use a mouse | Make every control reachable and usable with Tab, Enter and Space, in a logical order |
| No visible focus indicator | Keyboard users lose their place | Keep a clear focus style, and make sure sticky headers do not cover the focused item |
| Form fields without labels | Screen readers announce nothing useful | Use real `label` elements linked to each field |
| Unclear error messages | People cannot tell what went wrong | Say which field has the error and how to fix it, in text and not by colour alone |
| Headings used for style, or skipped | Navigation by headings breaks | Use headings in order to describe structure |
| Links such as "click here" | Link lists become meaningless | Write link text that makes sense out of context |
| Videos with no captions | Deaf and hard-of-hearing users miss the content | Add captions, and a transcript for audio |
| Content that breaks when text is enlarged | Many users zoom or enlarge text | Support zoom to 200 percent, and use responsive layouts |
| Tiny touch targets | Hard to tap, especially on phones | Make buttons and links large enough, with space between them |
| Pop-ups and menus that trap focus | Keyboard users get stuck | Let people close pop-ups with Escape, and return focus to where they were |
| No page language set | Screen readers pronounce text wrongly | Set the `lang` attribute on the page |

## Overlays and widgets are not a shortcut

Some products promise to make a site compliant with a single script. Accessibility specialists warn that these tools cannot fix underlying code problems on their own, and regulators and courts have taken action over misleading compliance claims. Treat them, at most, as an extra for user preferences, and fix the real issues in your templates and components.

## How to test your site

1. **Automated checks.** Run an accessibility checker on key pages. These tools find many technical problems, but only a portion of all issues.
2. **Keyboard test.** Put the mouse aside and try to complete your main journeys, from the home page to checkout, with the keyboard alone.
3. **Screen reader test.** Try the same journeys with a screen reader, such as the one built into your phone or computer.
4. **Zoom and text size test.** Zoom to 200 percent and check that nothing disappears or overlaps.
5. **Colour test.** Check contrast, and check that meaning is not carried by colour alone.
6. **Test with real users** with disabilities when you can. Their feedback finds problems that tools do not.
7. **Re-test after changes.** New features and content can introduce new problems.

## Build accessibility into your process

- Include accessibility in your **design system and component library**, so that every new page starts accessible.
- Add checks to your **review and release process**.
- Write accessible **content**: clear language, descriptive headings, alt text and captions.
- Choose **plug-ins and third-party tools** that are accessible, and ask vendors for accessibility conformance reports.
- Include accessibility requirements in your **project brief** and contracts. See our guide on [writing a software project brief]({{ '/2026/11/23/how-to-write-software-project-brief-rfp-template/' | relative_url }}).
- Keep it up as part of **ongoing maintenance**. See [website maintenance plans]({{ '/2026/12/02/website-maintenance-plans-what-is-included-how-to-choose/' | relative_url }}).

For the cost side, read [what drives the cost of a business website]({{ '/2026/11/20/what-drives-the-cost-of-a-business-website-2026/' | relative_url }}). If you are deciding what to build, our guide on [web app vs mobile app vs PWA]({{ '/2026/12/05/web-app-vs-mobile-app-vs-pwa-what-to-build-first/' | relative_url }}) has a section on trade-offs.

## Publish an accessibility statement

An accessibility statement tells visitors how accessible your site is, which known problems remain, how to contact you for help, and how to report issues. Public-sector bodies in the UK and EU must publish one. For private businesses, it is good practice, and it shows you are acting in good faith. Keep it honest and up to date.

## Website accessibility checklist

- ✅ You know which accessibility rules may apply, based on where your customers and business are
- ✅ Your target is WCAG 2.2 Level AA on key journeys
- ✅ Every meaningful image has useful alt text
- ✅ Text contrast meets the minimum ratios
- ✅ The whole site can be used with a keyboard, with a visible focus indicator
- ✅ Forms have labels and clear, text-based error messages
- ✅ Headings, links and page language are correct
- ✅ Videos have captions, and audio has a transcript
- ✅ The site works at 200 percent zoom and on mobile, with large enough touch targets
- ✅ You tested with automated tools, a keyboard and a screen reader
- ✅ An accessibility statement is published, and you have a way to receive feedback
- ✅ Accessibility is part of your design, development and maintenance process

## Common mistakes

- **Relying on an overlay** instead of fixing the code.
- **Only running an automated scan,** and assuming the site is accessible.
- **Treating accessibility as a one-off project.** New content and features create new problems.
- **Forgetting forms, checkout and account pages,** where most users complete tasks.
- **Ignoring third-party components,** such as chat widgets, booking tools and payment pages.
- **Assuming UK-only or US-only means no obligations.** Check the rules where your customers are.

## FAQ

**Does the EAA apply to my UK-only business?**
No, if you only serve customers in the UK, the EAA does not apply. The Equality Act 2010 may still require reasonable adjustments for disabled customers.

**Is WCAG 2.2 required by law?**
Most current laws refer to WCAG 2.1 Level AA, directly or through standards such as EN 301 549. WCAG 2.2 includes 2.1, and many organisations now target it to be ready for updates.

**Do small businesses have to comply?**
It depends on the law and the business. Some EU rules treat micro-enterprises that provide services differently, and US ADA Title III applies to many types of business. Ask a lawyer.

**What happens if my site is not accessible?**
Consequences range from complaints and demand letters to enforcement action or lawsuits, depending on the country. Beyond the legal risk, you may be turning away customers.

**How long does it take to fix?**
It depends on the size of the site and how it was built. An audit gives you a prioritised list, and you can fix the most serious problems on key journeys first.

{% include lead-form.html topic="software" title="Need an accessibility audit or fixes for your site?" text="Tell us about your website and where your customers are, and we will help you plan the work." %}

## Sources and further reading

- W3C, [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/)
- AudioEye, [Is there a legal deadline for website accessibility compliance in 2026?](https://www.audioeye.com/post/2026-web-accessibility-deadline/) (summary of the DOJ interim final rule on ADA Title II dates)
- Acquia, [Making sense of the European Accessibility Act, EN 301 549 and WCAG](https://www.acquia.com/blog/making-sense-european-accessibility-act-en-301-549-and-wcag)
- CookieYes, [European Accessibility Act: website requirements and compliance guide](https://www.cookieyes.com/blog/european-accessibility-act/)
- Your lawyer and, for the EU, the national authority in each country where you sell

*This guide is for general information and is not legal advice. Laws, deadlines and standards are changing, and some details come from industry summaries. Confirm the current position with a qualified lawyer.*
