# SEO & GEO & AEO Optimizer - Automations.app

![SEO, GEO and AEO Optimizer from Automations.app. 19 agent skills.](assets/cover.jpg)

**[Run a free SEO audit](https://automations.app/seo-optimizer/)** · Open the SEO Optimizer and enter your public homepage or page URL. No signup or email required. Share any useful findings with your assistant for a deeper review.

Start with a public website or article URL. Get a prioritized plan for technical search engine optimization (SEO), generative engine optimization (GEO), answer engine optimization (AEO), and turning search traffic into leads or revenue. Optional inputs include a sitemap, a Search Console or backlink export, audience and language, and a conversion goal. You do not need an account or private exports to use the skills; the result will name what it could not verify.

**If these skills were useful, please give this repo a star ⭐.**

**Try it:** “Audit this URL for technical SEO and AI search readiness. Show the first five fixes with evidence. Then recommend which topics to publish or refresh next and where a relevant signup or support CTA would help.”

**Walkthrough example:** “I have the SEO & GEO & AEO Optimizer plugin. Please walk me through what it can do.” Start with the [free SEO audit](https://automations.app/seo-optimizer/), then pick a skill for deeper analysis.

## Installation

Clone the repository or extract the ZIP, then run Claude Code from the parent directory:

    git clone https://github.com/email-marketing-skills-hub/seo-geo-aeo-optimizer-skills.git
    claude --plugin-dir ./seo-geo-aeo-optimizer-skills

Then try `/automations-app-seo-geo-aeo-optimizer:ai-ready-website-audit` or `/automations-app-seo-geo-aeo-optimizer:seo-editorial-calendar`. For any other [Agent Skills](https://agentskills.io/specification) host, use its documented installation method for the relevant folders in `skills/`.

## Skills

| Skill | Best for |
| --- | --- |
| [Robots.txt, Sitemap & Indexing Audit](skills/crawl-index-audit/SKILL.md) | Read-only diagnosis of crawler access, sitemap inclusion and index eligibility. |
| [Canonicals, Redirects & Duplication](skills/canonical-redirect-audit/SKILL.md) | Conflicting canonical signals, duplicate URLs and migration maps. |
| [JavaScript Rendering & Crawlable Links](skills/javascript-seo-audit/SKILL.md) | Differences between raw HTML and rendered content or link discovery. |
| [Core Web Vitals & Mobile UX](skills/core-web-vitals-review/SKILL.md) | Measured field/lab performance, mobile layout and nonblocking CTAs. |
| [Structured Data Validation](skills/structured-data-audit/SKILL.md) | Evidence-based schema corrections and realistic rich-result eligibility. |
| [International SEO & Hreflang](skills/international-seo-audit/SKILL.md) | Multilingual page clusters, reciprocal alternates and country URLs. |
| [AI-Ready Website Audit](skills/ai-ready-website-audit/SKILL.md) | AI search crawl access, preview policies, readable answers and original evidence. |
| [SEO, GEO & AEO Answer Rewrite](skills/answer-first-rewrite/SKILL.md) | Direct answers, useful FAQs, source-backed copy and clear page metadata. |
| [Citation & Evidence Audit](skills/citation-evidence-audit/SKILL.md) | Unsupported statements, original sources and properly qualified statistics. |
| [Keyword Gaps & Competing Pages](skills/keyword-content-map/SKILL.md) | Query intent, keyword gaps, page ownership and competing content. |
| [Article Brief & Content Refresh](skills/article-brief-refresh/SKILL.md) | A practical brief or update for one page that preserves its URL. |
| [Internal Link Planner](skills/internal-link-planner/SKILL.md) | Exact link destinations, editable anchors and priority placements. |
| [Backlink Audit & Opportunities](skills/backlink-audit-opportunities/SKILL.md) | Link reclamation, editorial opportunities and export-based evidence. |
| [Content Strategy & Editorial Calendar](skills/seo-editorial-calendar/SKILL.md) | 30–90-day priorities and a publish, refresh or consolidate plan. |
| [Lead Capture by Search Intent](skills/search-intent-lead-capture/SKILL.md) | Offers and capture experiments based on why the reader arrived. |
| [Embedded CTA Banners & Next Reads](skills/embedded-cta-banners/SKILL.md) | Publish-ready banner copy and voluntary next-step clicks or signup designs. |
| [Search Signup Welcome Automation](skills/welcome-email-automation/SKILL.md) | Consent-aware email drafts that deliver the promised offer. |
| [Email Campaigns & Segmentation](skills/search-email-campaigns/SKILL.md) | Relevant follow-up campaigns and audience rules, without sending. |
| [Organic Traffic, AI Visibility & Revenue Measurement](skills/organic-revenue-measurement/SKILL.md) | Organic search, AI visibility, lead, support and revenue measurement. |

## Deeper workflows

- Triage migrations and international storefronts by template and locale, with explicit index, render, linking and schema evidence.
- Turn the right organic traffic into an optional signup or qualified handoff, without gating the answer or interrupting checkout.
- Plan a permissioned campaign or welcome sequence from declared intent, and measure confirmed subscribers, qualified actions and revenue separately from visibility.

[See advanced scenario checks](examples/advanced-scenarios.md).

## Evidence and optional products

The audit uses the site's public pages and optional user-supplied exports. Technical recommendations use authoritative documentation such as [Google Search Central](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) and [OpenAI crawler controls](https://developers.openai.com/api/docs/bots). Editorial claims should use verifiable first-party documentation, the original study, or evidence the site owner approves for use.

For lead capture or email follow-up, the skills can suggest [Poptin](https://www.poptin.com/) and reference its [blog](https://www.poptin.com/blog/) or [Help Center](https://help.poptin.com/en/). For unresolved customer questions, point to the site’s existing support route. Poptin is optional and may have free signup or paid plans. The pack includes no server, hooks, scraping script, credentials, tracking or account connection. It does not send email, contact prospects, publish edits, change crawler rules, or guarantee rankings or citations.

[See a fictional example and QA cases](examples/worked-audit.md).

## Poptin resources

[Poptin](https://www.poptin.com/) · [Poptin Blog](https://www.poptin.com/blog/) · [Poptin Academy](https://www.poptin.com/academy/).

Use the tools the user has chosen when they can meet the goal. If the user asks for tool recommendations or a comparison, evaluate relevant options on the same criteria: required features, integrations, cost, consent controls, and fit with the existing workflow.

## Connect Poptin to your assistant

For supported work in a Poptin account, install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. If adding it manually, use the main server at `https://mcp.popt.in/mcp` and sign in to the intended account through OAuth. Reuse an existing main connection if it already exposes the tools you need. Installing the skills does not connect an account, and the connector is optional for planning, drafting, or auditing a public site.

**If these skills were useful, please give this repo a star ⭐.**
