# STATUS — pasadenaworks

**Last updated:** 2026-12-07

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
- GitHub Pages via Actions. `deploy.yml` runs on push to `main` plus a daily cron that publishes scheduled posts. `ci.yml` gates PRs. `keepalive.yml` commits monthly so GitHub doesn't disable the cron.
- Contact form: Formspree plus a self-hosted n8n → Twenty CRM.

## URLs
- https://pasadenaworks.com

## Shipped (last 60 days)
- Practice repositioning; homepage now leads with new patients.
- Ten city pages in four languages, with photo and data strip, rewritten to lead with the practice's problem.
- About page in four languages.
- Transition Planning service, with guard tests against broker wording.
- Blog posts end with a "who we are + free call" box.
- Content plan: one blog pillar per service; 61 unpublished posts triaged (6 keep / 52 adapt / 3 replace); first four re-aimed at practices.
- Readability scorer fixes; MASTER-PORTS.md no longer published.

## In progress
- Re-aiming scheduled posts in date order, meant to stay ~8 weeks ahead. Behind: 10-26, 11-02, 11-09 and 11-23 went live un-adapted. Rose Parade (moved 12-07 → 12-14 to fill the held online-store slot), Lunar New Year (01-04), the 01-11 post (now "when to drop an insurance plan" — commercial plans only, never declining patients), the two ChatGPT posts (01-18, 01-25: NPI/insurer-directory corroboration; clinician review and no patient data in chat) and the two AI-search posts (02-01 AI Overviews, 02-08 zero-click) are re-aimed at practices in all four languages as of 2026-12-07, which puts the queue back at eight weeks ahead. The two REPLACE posts shipped in #104 (online booking vs intake forms on 12-21, written front-desk procedures on 12-28; the held online-store and fire-a-customer drafts were deleted, never live), and 03-01 is re-aimed at AI inside the office (Digitize pillar). The next eight ADAPTs in date order (03-08, 03-15, 03-22, 04-12, 04-19, 04-26, 05-03, 05-24) are re-aimed in all four languages, and Small Business Saturday (2027-11-08) is replaced by a fax post (Digitize). Open: Google rewrote its AI-features page and its generative-AI Search Console report now shows clicks (verified 2026-12-07), so five earlier-written posts (01-18, 02-01, 05-31, 07-12, 07-26) and 02-08 quote stale Google wording and need correcting before 01-18. Next adapt: 05-31.

## Open bugs / known issues
- "How to fire a customer" (11-16) and "online store" (12-14) are held as drafts (PR #101); neither REPLACE post has been written. The 11-16 slot passed empty.
- The four live un-adapted posts can only be reworded in place; their URLs must not change.
- todos/046 pending: attorney questions on TCPA, CMIA, BAA wording and broker licensing.
- The Transition pillar has 0 posts, blocked on 046 (e).
- `npm audit`: 2 moderate (express/qs via Tina dev tooling), blocked upstream.

## Next phases (in order)
1. Correct the stale Google AI-features quotes and the "impressions only" claim in 01-18, 02-01, 02-08, 05-31, 07-12 and 07-26 (all four languages) before 01-18; then continue the adapt queue from 05-31.
2. Attorney hour (todos/046), then Transition posts.
3. Success stories, once real figures and consent exist (spec §9).
4. Per-specialty pages, if one practice type becomes a steady source of clients (spec §9).

## Decisions changed recently
- Audience: small businesses → independent health practices (2026-09-14).
- Pillars: websites/search/consulting/ads → websites/digitize/consulting/transition (2026-09-23).
- Digitize post target lowered from 24 to 14, to protect the AI-search, ADA and domain clusters.
- Practice-sale messaging: removed (PR #77), then partly reversed by the 2026-09-21 positioning spec, which brought in Transition Planning (preparation only).
- MASTER-PORTS.md gitignored; PORTS.md retired (2026-09-12).
