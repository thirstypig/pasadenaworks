# STATUS — pasadenaworks

**Last updated:** 2026-12-30

## One-line description
Four-language marketing site for Pasadena Works, a consultancy for independent health practices in Southern California.

## Scope / positioning
- Repositioned 2026-09-14 from small businesses to practices (medical, dental, eye care).
- Services: Practice Checkup, Digitize the office, Get more patients, Transition Planning (preparation only until todos/046 (e) is answered).
- Ten data-backed city pages. Organic search is the main acquisition channel.
- English at root; Spanish, Simplified and Traditional Chinese on prefixed paths.
- 68 date-gated blog posts, scheduled weekly through 2027-12-13.

## Stack & hosting
- Astro static site; Tina CMS (local `/admin` only); Vitest.
- GitHub Pages via Actions. `deploy.yml` runs on push to `main` plus a daily cron that publishes scheduled posts. `ci.yml` gates PRs; `keepalive.yml` keeps the cron alive.
- Contact form: Formspree plus a self-hosted n8n → Twenty CRM.

## URLs
- https://pasadenaworks.com

## Shipped (last 60 days)
- Practice repositioning; homepage leads with new patients.
- Ten city pages in four languages, problem-first, with photo and data strip.
- About page and Transition Planning service in four languages.
- Blog posts end with a "who we are + free call" box.
- One blog pillar per service; 61 unpublished posts triaged (keep / adapt / replace).
- Re-aimed at practices, all four languages (#97–#106): every ADAPT post through 05-24. Six posts corrected for Google's rewritten AI-features page (now quoted verbatim, all links on its new URL); a dead HHS link replaced with 45 CFR 164.524. All three REPLACE posts written: 12-21 online booking vs intake, 12-28 front-desk procedures, and a fax post replacing Small Business Saturday (2027-11-08). Replaced drafts were never live.

## In progress
- Re-aim queue, meant to stay ~8 weeks ahead; now well past that. Next adapt: 05-31.

## Open bugs / known issues
- 06-21 (un-adapted) argues Search Console has no AI line to read; the generative AI report now shows clicks, so its premise must be rebuilt when it is adapted. zh-tw Google pages now say AI 摘要, not AI 總覽.
- 10-26, 11-02, 11-09 and 11-23 went live un-adapted; reword in place only, URLs must not change.
- todos/046 pending: attorney questions on TCPA, CMIA, BAA wording and broker licensing. The Transition pillar has 0 posts until 046 (e).
- `npm audit`: 2 moderate (express/qs via Tina dev tooling), blocked upstream.

## Next phases (in order)
1. Continue the adapt queue from 05-31 (06-21 next after it).
2. Attorney hour (todos/046), then Transition posts.
3. Success stories, once real figures and consent exist (spec §9).
4. Per-specialty pages, if one practice type becomes a steady client source (spec §9).

## Decisions changed recently
- 2026-12-30: every "Book a free call" button goes to the contact form instead of the self-hosted Cal.com page, so Cal.com can be switched off to save money. The homepage's line above the form now offers the phone number.
- Audience: small businesses → independent health practices (2026-09-14).
- Pillars: websites/search/consulting/ads → websites/digitize/consulting/transition (2026-09-23).
- Digitize post target lowered 24 → 14, protecting the AI-search, ADA and domain clusters.
- Practice-sale messaging: removed (#77), partly reversed 2026-09-21 by Transition Planning (preparation only).
