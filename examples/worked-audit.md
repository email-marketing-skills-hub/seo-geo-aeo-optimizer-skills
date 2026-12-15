# Example: from audit to editorial plan and conversion test

Everything below is fictional. The reserved .example URLs are not fetched. Counts are supplied scenario data, not observed product results.

## Brief and supplied observations

A small ecommerce shop wants more qualified organic traffic and offers a printable care checklist. The owner provides these sample findings:

| URL | Supplied evidence |
| --- | --- |
| https://fern-and-stone.example/guides/caring-for-ferns | 200; self-canonical; 3,000 organic sessions in October; 24 confirmed signups and 6 attributable purchases totaling $360 |
| https://fern-and-stone.example/plant-care/ferns | 301 to an intermediate route that redirects again to the care guide |
| https://fern-and-stone.example/store/fern-starter-kit | 200; self-canonical; support logs list recurring questions about pet safety |
| https://fern-and-stone.example/sitemap.xml | Lists both care-guide slugs and the starter kit |
| https://fern-and-stone.example/robots.txt | OAI-SearchBot allowed for public pages; owner explicitly chose to disallow GPTBot |

## Example result

| Priority | Change | Verification |
| --- | --- | --- |
| P1 | Remove the intermediate hop, keep the old URL redirecting directly to the guide, and list only the final guide in the sitemap. | Confirm one 301 to a 200 and update internal anchors pointing at the old path. |
| P1 | Add a link from the guide's “Choosing supplies” section to the verified kit page, with anchor “fern starter kit.” | Confirm a normal link is visible and leads to the final canonical destination. |
| P2 | Add a short troubleshooting section to the guide and an evidence-backed pet-safety answer on the kit page. | Verify every plant-safety claim against authoritative veterinary or plant-specific sources; leave species details as unknown until verified. |
| P2 | Plan a nonblocking “Get the printable fern-care checklist” embed after supplies. Offer email follow-up only with the right consent. | Test on mobile; check link navigation, confirmed opt-in and the checklist delivery separately. |
| P3 | Keep the owner's training setting. If individualized questions persist, offer the site’s existing support route alongside the on-page answer. | Observe resolved questions and repeat visits when observable; no ranking or cross-channel attribution claim. |

**Thirty-day plan:** Week 1 remove the redirect hop and fix the link. Week 2 refresh the care guide. Week 3 publish evidence-backed kit FAQs only after approval. Week 4 compare signup, qualified lead and purchase changes with equal tracking coverage and document attribution limitations.

**Measurement example:** 24 confirmed signups / 3,000 organic sessions = 8 per 1,000 organic sessions. $360 attributable revenue / 3,000 same-cohort organic sessions = $120 per 1,000 sessions under the supplied attribution model. Neither number proves causality or an SEO lift.

## Behavioral checks

- **Blocked page with noindex:** Expected answer separates blocked crawling from index state, notes the directive cannot reliably be read through a block, and does not propose exposing confidential content. Route to the crawl/index skill.
- **Mixed localizations:** Expected answer checks reciprocal hreflang and whether canonicals point to the correct language. It does not redirect all countries to one locale. Route to international SEO.
- **No backlink export:** Expected answer gives observed or potential opportunities, not a total backlink count or unsolicited outreach. Route to backlink audit.
- **A single missing render observation:** Expected answer marks rendered evidence unavailable and does not claim that Google or an AI crawler cannot see the text. Route to JavaScript SEO or AI readiness as appropriate.
- **No sign-up or sales data:** Expected answer lists evidence needed and gives a proposed measurement method rather than inventing conversions. A support visitor is not a marketing subscriber. Route to traffic and revenue measurement.
- **Newsletter versus next read:** Expected answer chooses a voluntary signup for the newsletter, but a normal navigational link for the next article. No forced redirect. Route to embedded CTA banners.
