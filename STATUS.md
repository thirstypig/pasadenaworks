# STATUS — pasadenaworks
Last updated: 2026-11-30
TL;DR: The four-language site is live and publishing a post every week on its own, but the "How to fire a customer" post the content review flagged as a legal hazard went live on November 16 and is still up. Next is pulling or replacing it, then catching up the queue of posts still written for small businesses.

## What it is
- Four-language marketing site for Pasadena Works, a consultancy for independent health practices (medical, dental, eye care) in Southern California. Repositioned from small businesses on 2026-09-14.
- Services: Practice Checkup, Digitize the office, Get more patients, Transition Planning (preparation only until todos/046 (e) is answered).
- Ten data-backed city pages; organic search is the main way clients find it.
- English at the root; Spanish, Simplified and Traditional Chinese on prefixed paths.
- 68 date-gated blog posts, scheduled weekly through 2027-12-13.

## Stack & hosting
- Astro static site; Tina CMS (local `/admin` only); Vitest.
- GitHub Pages via Actions: `deploy.yml` runs on push to `main` plus a daily schedule that publishes due posts; `ci.yml` checks pull requests; `keepalive.yml` commits monthly so GitHub doesn't switch the schedule off.
- Contact form: Formspree plus a self-hosted n8n workflow into Twenty CRM.

## URLs
- https://pasadenaworks.com

## Shipped recently
- 2026-11-23 and 2026-11-16: scheduled posts published automatically ("Should you redesign your website, or just fix what's broken?" and "How to fire a customer"). No content commits since 2026-10-12, so neither was re-aimed at practices first.
- 2026-11-11: Added STATUS.md for the claude.ai assistant.
- 2026-10-12: CONTENT-STATUS.md regenerated (last time).
- 2026-09-23: One blog pillar per service; 61 unpublished posts triaged (6 keep / 52 adapt / 3 replace); first four re-aimed at practices.
- 2026-09-22: City pages in all four languages rewritten to lead with the practice's problem; blog posts end with a "who we are + free call" box; Transition Planning service added, with tests that block broker wording.
- 2026-09-21: About page in four languages; the call is described as free, and in English outside English pages.
- 2026-09-16: Every city page gets a photo and data strip; readability scorer fixes.
- 2026-09-15: Ten city pages in four languages; services repositioned around practices; homepage leads with new patients.
- 2026-09-12: MASTER-PORTS.md no longer published.

## In progress
- PR #100, "docs: adopt the Vibe Coding Playbook" (https://github.com/thirstypig/pasadenaworks/pull/100): adds the playbook rules to CLAUDE.md, `docs/decisions.md`, a spec template and `docs/setup-plan.md` (plans only, nothing installed). This STATUS.md handoff rides on the same PR. Awaiting Jimmy's review.
- Re-aiming scheduled posts in date order, meant to stay about 8 weeks ahead. Stalled: the 10-26, 11-02, 11-09, 11-16 and 11-23 posts went live un-adapted.

## Open issues / blockers
- "How to fire a customer" is live (confirmed in English and Spanish on 2026-11-30; Chinese versions unverified). The triage marked it REPLACE as a legal hazard, because dismissing a patient is regulated.
- The 2026-12-14 "online store" post is marked REPLACE and has not been replaced; it auto-publishes in two weeks. The 2026-12-07 post has not been re-aimed either.
- todos/046 pending: attorney questions on TCPA, CMIA, BAA wording and broker licensing. The Transition pillar has 0 posts, blocked on 046 (e).
- `npm audit`: 2 moderate (express/qs via Tina dev tooling), blocked upstream.
- CONTENT-STATUS.md last regenerated 2026-10-12.

## Next up
1. Take down or replace "How to fire a customer"; replace or reschedule the 12-14 post; catch up the adapt/replace queue.
2. Attorney hour (todos/046), then Transition posts.
3. Success stories, once real figures and consent exist (spec §9).
4. Per-specialty pages, if one practice type becomes a steady source of clients (spec §9).

## Recent decisions
- 2026-11-30: Playbook's `/features` folder rule adapted to Astro. Why: moving route files would change URLs and break Hard rule 3 (translated URL segments).
- 2026-09-23: Pillars changed from websites/search/consulting/ads to websites/digitize/consulting/transition. Why: one pillar per live service.
- Date unknown: Digitize post target lowered from 24 to 14. Why: to protect the AI-search, ADA and domain clusters.
- 2026-09-21: Transition Planning brought in (preparation only), partly reversing the removal of practice-sale messaging in PR #77. Why: the positioning spec of that date.
- 2026-09-14: Audience changed from small businesses to independent health practices. Why: unknown.
- 2026-09-12: MASTER-PORTS.md gitignored; PORTS.md retired. Why: unknown.

## Needs Jimmy
- Decide now: unpublish "How to fire a customer" or replace it, and what to do with the 12-14 "online store" post before it publishes.
- Book the attorney hour (todos/046).
- Review and merge PR #100. Its CI checks pass; the build and tests were not run locally when it was written.
