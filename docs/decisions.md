# Architecture decisions

One line per decision, newest at the bottom. Read this before changing the
architecture, and add a line for each new decision. The entries below were
recorded from `CLAUDE.md` on 2026-11-30; follow the pointer there for detail.

- Astro static site on GitHub Pages: no server, no SSR, no API routes; the contact form posts to a third-party endpoint. (CLAUDE.md Hard rule 4)
- Four locales: English at the root, Spanish and both Chinese variants on prefixed paths with translated URL segments, all generated from `SEGMENTS` in `src/i18n/routes.ts`. (Hard rule 3)
- hreflang alternates are generated from real data only; a page that exists in one language emits none. (Hard rule 1)
- Copy lives in `src/data/`, not in page templates; the English homepage is the one exception. (CLAUDE.md "Where things live")
- All SEO tags live in `src/layouts/Base.astro`. (CLAUDE.md "Where things live")
- Production runtime dependencies are kept to five; Tina CMS is a local-only devDependency, and `tina/tina-lock.json` is committed as the schema Tina Cloud serves. (CLAUDE.md "Who you're working with", "Gotchas")
- 2026-08-26: Fonts are self-hosted through `@fontsource` instead of the Google Fonts CDN. (CLAUDE.md "Who you're working with")
- 2026-09-01: Tests gate both workflows; 2026-09-03: `npm run typecheck` gates pull requests in `ci.yml` but deliberately not `deploy.yml`, so the daily scheduled publish is never blocked by a type error that cannot reach the built site. (CLAUDE.md "Commands")
- 2026-09-07: `strictPort` is on for dev and preview, because ports come from the workspace registry. (CLAUDE.md "Commands")
- 2026-09-14: Repositioned from general small businesses to independent health practices. (CLAUDE.md "What this is")
- 2026-11-30: Adopted the Vibe Coding Playbook. Its "/features/<name> folders and a /shared folder" rule was adapted to Astro: route files stay in `src/pages/` and stay thin, feature logic lives in `src/data/`, `src/components/` and `src/utils/`, and shared code lives in `src/i18n/`, `Base.astro`, `src/utils/` and `global.css`. Moving route files would change URLs and break Hard rule 3.
