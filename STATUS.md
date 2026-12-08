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
- Re-aimed at practices, all four languages (#97–#106): every ADAPT post through 05-24. All three REPLACE posts written: 12-21 online booking vs intake, 12-28 front-desk procedures, and a fax post replacing Small Business Saturday (2027-11-08). Replaced drafts were never live.

## In progress
- Re-aim queue, meant to stay ~8 weeks ahead; now well past that. Next adapt: 05-31.

## Open bugs / known issues
- Google rewrote its AI-features page and its generative-AI Search Console report now shows clicks (verified 2026-12-07). 01-18, 02-01, 02-08, 05-31, 07-12 and 07-26 quote the old wording; fix before 01-18.
- 10-26, 11-02, 11-09 and 11-23 went live un-adapted; reword in place only, URLs must not change.
- hhs.gov and leginfo block scripts: check the HHS links and the fax post's e-prescribing date by hand.
- todos/046 pending: attorney questions on TCPA, CMIA, BAA wording and broker licensing. The Transition pillar has 0 posts until 046 (e).
- `npm audit`: 2 moderate (express/qs via Tina dev tooling), blocked upstream.

## Next phases (in order)
1. Correct the stale Google AI-features quotes and the "impressions only" claim in 01-18, 02-01, 02-08, 05-31, 07-12 and 07-26 (all four languages) before 01-18; then continue the adapt queue from 05-31.
2. Attorney hour (todos/046), then Transition posts.
3. Success stories, once real figures and consent exist (spec §9).
4. Per-specialty pages, if one practice type becomes a steady client source (spec §9).

## Decisions changed recently
- Audience: small businesses → independent health practices (2026-09-14).
- Pillars: websites/search/consulting/ads → websites/digitize/consulting/transition (2026-09-23).
- Digitize post target lowered 24 → 14, protecting the AI-search, ADA and domain clusters.
- Practice-sale messaging: removed (#77), partly reversed 2026-09-21 by Transition Planning (preparation only).
