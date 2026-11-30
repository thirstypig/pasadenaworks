# Setup plan (2026-11-30)

Plans only. Nothing here has been installed or executed.

## Audit snapshot

- Stack: Astro 7 static site, TypeScript, four locales, GitHub Pages; Tina CMS as a local editor.
- Structure: `src/pages/` (routes), `src/data/` (copy and lookups), `src/components/`, `src/layouts/`, `src/i18n/`, `src/utils/`, `src/content/blog/` (Markdown posts per locale), `scripts/` (content and readability tools), `tina/`, `todos/`, `docs/`.
- Tests: Vitest, 36 test files beside the code, including checks on built pages that need `dist/`. `ci.yml` runs tests, a build, a post-build test pass and typecheck; `deploy.yml` runs tests before building.
- Playwright: not installed.
- Secrets: none found in committed files. `.env` is in `.gitignore`; the Formspree form ID is public by design.
- Logging: console output in the Node scripts only; none on pages (expected, no server).

## Testing plan

What to install: `@playwright/test` as a devDependency (a new dependency, which
this repo asks to be justified: the current suite reads built HTML but never
runs JavaScript or clicks anything, so the contact form, cookie banner, theme
toggle and language switcher have no behavioral coverage). Point it at
`npm run preview` on port 3180 after `npm run build`, and add it as a step in
`ci.yml` after the build. Keep it out of `deploy.yml` for the same reason
typecheck is kept out: the daily scheduled publish must not be blocked.

First flows to cover, in priority order:

1. Contact form: fill it in and submit on the English page and one translated page; intercept the request to the form endpoint so nothing is really sent, and check the success state appears.
2. Language switcher: from a service page and a city page, switching to each locale lands on the translated URL (translated segment and slug, Hard rule 3), and an English-only page offers no switch to a page that would 404.
3. Cookie consent: Google Analytics does not load before consent, loads once after accepting, and does not load a second time on the next page.
4. Booking path: the homepage, a service page and a blog post's closing blurb each reach "Book a free call" and the phone link.
5. Theme toggle: light/dark switch persists across a reload.

## Module isolation plan

Most of the separation already exists because copy is required to live in
`src/data/`. Route files never move; the work is extracting logic out of route
files where it has built up.

How the current code maps to features:

- Services: `src/pages/services/`, `src/pages/[locale]/[section]/`, `src/data/services.ts`, `src/data/retired-services.mjs`, `src/data/pillars.ts`.
- City pages: `src/pages/websites/`, `src/data/cities.ts`, `src/data/city-copy/`, `city-figures.ts`, `city-names.ts`, `city-photos.ts`, `CityBody`/`CityPhoto`/`CityDataStrip`.
- Blog: `src/pages/blog/`, `src/content/blog/`, `src/utils/blog.ts`, `reading-time.ts`, `hero-image.ts`, `hero-credit.ts`, `Post.astro`, `BlogPostGrid`, `EndCta`, `TagPill`.
- About and home: `src/data/about.ts`, `home.ts`, `AboutBody`, `src/pages/index.astro`.
- Contact and consent: `ContactForm`, `CookieConsent`, `src/data/site.ts`.
- Shared: `src/i18n/`, `Base.astro`, `src/utils/json-ld.ts`, `global.css`, `Header`, `Footer`, `LangSwitch`, `ThemeToggle`.

Order, lowest risk first (only where it pays off):

1. City pages: already modular and heavily tested; check `src/pages/websites/[city].astro` holds no logic that belongs in `src/data/cities.ts`.
2. Blog: move any lookup or filtering logic left in `src/pages/blog/` into `src/utils/blog.ts`.
3. Services: the two dual-purpose route files (`[locale]/[section]/`) carry typed `kind` unions; extract shared lookup logic into `src/data/services.ts`, leaving the routes as thin dispatchers. Riskiest, because these files generate pages in every locale and a mistake there once shipped 12 pages with empty titles.

What could break: hreflang sets and canonical URLs (Hard rules 1 and 3), the
built-page tests that assert exact output, Tina's collection match globs if
content paths change, and the retired-service redirects.

## Logging plan

- There is no server and none should be added (Hard rule 4), so there is nothing to log at runtime on the server side.
- Build time is where problems are caught: keep extending the Vitest built-page checks and the `ci.yml` build-log grep (which already promotes the duplicate-slug warning to a failure). A new feature that can fail silently gets a check there.
- Scripts in `scripts/` already print progress and errors to the console; new scripts should do the same and exit non-zero on failure.
- In the browser, at most: report JavaScript errors to an outside service, behind the same cookie consent as analytics, with a privacy-policy update. Not recommended until there is a real problem to catch; Google Analytics is already the only third-party script.
- The form provider's dashboard is the record of contact submissions; check it first when a lead seems lost.
