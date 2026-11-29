# Wentworth Global Advisors Architecture

This is the current high-level map for the Wentworth Global Advisors
repository. It summarizes how the public site is assembled and where the
authoritative files live. It does not restate page copy.

The public site is static HTML, CSS, and JavaScript. There is no CMS, no
marketing-site backend, and no analytics snippet in the committed pages.
A Vite training app is checked in under `training/` and is outside the
marketing deploy described by the root `netlify.toml`.

## System at a glance

```text
Browser
  |
  | GET static files (Netlify publish directory: ".")
  v
Root HTML + styles.css + main.js
  |
  +--> Netlify Forms (contact form on contact.html)
  |
  +--> pretty URLs and _redirects for old folder paths
  |
  +--> _headers noindex on the TWO Capital Partners briefing

training/   separate Vite + React app
            root Netlify config does not build it
            optional Supabase auth and progress when env vars are set
            localStorage key wga-lss-progress always used on that app
```

Public canonical host written into the pages and sitemap:
`https://www.wentworthglobaladvisors.com`.

Fonts load from Google Fonts (`Cormorant Garamond`, `DM Sans`). Colors and
type tokens live in `styles.css` (`--bg: #09090f`, `--gold: #c9a84c`).
`.21st/DESIGN.md` records the same dark-and-gold constraints for design work.

## Repository layout

```text
.
├── index.html, about.html, services.html, contact.html
├── case-studies.html, thank-you.html, 404.html
├── insights/                 one index plus one HTML file per article
├── briefings/two-capital-partners/index.html
├── styles.css                stylesheet the pages load
├── main.js                   shared browser behavior the pages load
├── assets/                   veteran-owned badge; unused CSS/JS copies; logo copies
├── images/                   drop folders; hero JPEGs are referenced, not committed
├── wentworth-*.svg           logos the pages load from the site root
├── training/                 separate app; see below
├── tests/site.test.mjs
├── netlify.toml, _headers, _redirects
├── sitemap.xml, robots.txt
├── AGENTS.md, ARCHITECTURE.md, README.md
└── .21st/                    design context for the static site
```

## README drift

`README.md` still described an older tree. The committed layout on `main` is
the tree above. Differences recorded from the README that shipped before this
map:

| README text | Repository on `main` |
| --- | --- |
| Nested `wentworth-website/` folder | Files live at the repository root |
| `services/index.html`, `about/index.html`, `contact/index.html` | `services.html`, `about.html`, `contact.html` |
| Separate `case-studies/<slug>/index.html` pages | One `case-studies.html` with three accordions |
| Styles only under `assets/styles.css` | Pages load `/styles.css?v=20260923b` and `/main.js?v=20260923` |
| `.nojekyll` present | No `.nojekyll` file |
| "All paths are document-relative" and open `index.html` by double-click | Pages use root-absolute URLs and need a local static server |
| Diagram omitted later directories | `insights/`, `briefings/`, `training/`, `tests/`, `thank-you.html`, `_headers`, root logo SVGs, and `images/` are in the tree |
| Earlier README: "Every push to `main` auto-deploys" | Current README records that wording as historical. Root `netlify.toml` has no auto-deploy switch. See Delivery below |

`_redirects` still sends the old folder URLs to the flat HTML files.

## Public pages

Each marketing page repeats its own header, footer, stylesheet link, and
script tag. There is no shared layout partial.

| Path on the site | File | Role |
| --- | --- | --- |
| `/` | `index.html` | Home. Service cards link to `/services#<id>`. Hero counters use `data-target` values already in the file. Federal contracting strip is on this page. |
| `/services` | `services.html` | Six sections: `fractional-coo`, `fractional-ceo`, `ma-integration`, `business-turnaround`, `lean-six-sigma`, `supply-chain`. |
| `/case-studies` | `case-studies.html` | Three accordions: LEO/MEO Satellite Ground Station Recovery, Aerospace Metallurgy Production Ramp, Silicon Valley Electronics Manufacturer Turnaround. |
| `/insights` | `insights/index.html` | Article index. |
| `/insights/<slug>` | `insights/<slug>.html` | One committed article per file. Nineteen article files plus the index. |
| `/about` | `about.html` | Firm and founder page. |
| `/contact` | `contact.html` | Netlify Form named `contact`. |
| `/thank-you` | `thank-you.html` | Form success page. `noindex,nofollow`. |
| `/404.html` | `404.html` | Custom not-found page. `noindex,follow`. |
| `/briefings/two-capital-partners/` | `briefings/two-capital-partners/index.html` | Unindexed introduction. Not in the sitemap. |

`main.js` adds the scrolled header class, the mobile nav (including
`aria-expanded` and Escape to close), scroll-reveal, homepage counter
animation, hero image `img-loaded`, and accordion open/close for the case
studies. `styles.css` includes a `prefers-reduced-motion: reduce` fallback.

## Request, form, and content flow

```text
Visitor -> HTML file
        -> /styles.css?v=... and /main.js?v=...
        -> optional Netlify Form POST from contact.html
              name=contact, action=/thank-you, honeypot=bot-field
              hidden form-name=contact
        -> Netlify stores the submission when the site has Forms enabled
        -> browser navigates to /thank-you
```

Fields on the contact form: `first-name`, `last-name`, `email`, `phone`,
`message`, `referral`.

Insights and case studies are authored by editing HTML. Nothing in the repo
loads them from a CMS, database, or markdown pipeline.

Old URLs in `_redirects` return 301 to the flat pages:

- `/services/`, `/about/`, `/contact/`, `/case-studies/`
- `/case-studies/leo-meo-satellite-ground-station-recovery`
- `/case-studies/aerospace-metallurgy-production-ramp`
- `/case-studies/silicon-valley-electronics-turnaround`

The final rule is `/* /404.html 404`, which supplies the custom 404 for paths
that do not match a file.

`sitemap.xml` lists the home page, services, case studies, about, contact,
the insights index, and the insight articles. It does not list thank-you,
404, the briefing, or training. One sitemap loc does not match its file:
the sitemap uses `what-to-do-when-aerospace-manufacturer-scaling-faster-than-processes`
and the file is `insights/what-to-do-when-aerospace-manufacturer-scales-faster-than-processes.html`.
`robots.txt` allows `/` and points at the sitemap.

`_headers` sets `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet` on
`/briefings/two-capital-partners/*`. Quote that page only by reading it. Do
not add its contents to public pages.

## Claims and credentials

Published numbers and outcomes stay in the HTML that already contains them.
Agents copy from those files and do not create new ones.

| What | Where it already appears |
| --- | --- |
| Homepage counters (`data-target` 18, 50, 600, 3) and their labels | `index.html` |
| CAGE `22AE5`, UEI `H6B9D2B9GL35`, DUNS `10-015-3590`, Veteran-Owned certification | `index.html` and `assets/veteran-owned-certified.jpg` |
| Three case-study narratives and result cells | `case-studies.html` |
| Article claims | The matching file under `insights/` |
| Public inboxes | `info@wentworthglobaladvisors.com` on the main pages; some insight footers use `nick.bobay@wentworthglobal.net` |

`tests/site.test.mjs` locks the homepage credential strip, the absence of
`DROP PHOTO HERE` on the home, about, and services pages, the versioned asset
URLs, button `color: inherit`, the six service deep links, and the mobile nav
attributes.

## Assets

Pages load logos from the site root:

- `/wentworth-logo-dark.svg` in the header
- `/wentworth-logo-light.svg` in the footer
- `/wentworth-mark.svg` as the favicon

Identical logo copies also exist under `assets/`. The certification image is
only at `assets/veteran-owned-certified.jpg`.

`index.html`, `services.html`, and `case-studies.html` reference
`/images/hero/homepage-hero.jpg`, `services-hero.jpg`, and
`case-studies-hero.jpg`. Those JPEGs are not in the tree. `images/hero/`,
`images/about/`, and `images/industry/` contain `.gitkeep` files.
`images/README.md` names the intended filenames. `assets/styles.css` and
`assets/main.js` differ from the root files and are not referenced by HTML.

## Training application

`training/` is a Vite, React, and TypeScript app with its own `package.json`
and `netlify.toml` (`command = "npm run build"`, `publish = "dist"`). The
root `netlify.toml` has no build command, so a site that publishes `.` does
not compile this app. Marketing navigation does not link to it. Its
`training/README.md` says the base path is `/training/` and that progress is
localStorage only. `training/vite.config.ts` sets `base: '/'`. Progress code
in `training/src/hooks/useProgress.ts` writes localStorage key
`wga-lss-progress` and, when a session exists, reads and upserts
`user_progress` through the Supabase client in `training/src/lib/supabase.ts`.
Auth calls live in `training/src/context/AuthContext.tsx`.

The client expects `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
`training/.env.example` shows placeholders. `training/.gitignore` ignores
`.env` files. `training/supabase-schema.sql` is a SQL-editor script for a
`user_progress` table and its row policies. This repository has no migration
runner. Do not apply that script, and do not invent a connected Supabase
project, from a marketing-site or docs task.

Course content is TypeScript data under `training/src/data/`, rendered by the
pages in `training/src/pages/`. That data includes lesson examples. It is not
a source of public-site claims.

## Introducing abstractions

Start with the smallest edit in the existing HTML, `styles.css`, or `main.js`.
Extract a new file when a second page needs the same new asset or when a
security or indexing rule needs its own Netlify block. A build step, CMS, or
component framework for the marketing site needs an explicit request. The
duplicated header and footer are the current composition. Matching them is the
default. The training app already has its own modules. Extend those modules
when the task is inside `training/`, and leave them alone when it is not.

## Delivery and quality boundaries

Root `netlify.toml`:

- `publish = "."`
- HTML processing with `pretty_urls = true`, so `/services.html` is also
  served as `/services`
- Security headers on `/*`: `X-Frame-Options`, `X-Content-Type-Options`,
  `Referrer-Policy`, `Permissions-Policy`, `Strict-Transport-Security`
- `Cache-Control` of one year, immutable, for `/*.css` and `/*.js`
- One hour for `/*.svg`
- Five minutes, `must-revalidate`, for `/*.html`

The version query on stylesheet and script URLs is how a changed asset gets a
new cache key while the immutable header stays in place. Bump that query in
the pages that load the file, and update the homepage assertion in
`tests/site.test.mjs` when the homepage query changes.

Production publishes stay manual. Confirm with Mike before a Netlify or other
host publish. Do not change site settings, and do not edit `netlify.toml` to
turn a deploy behavior on or off, unless the task is specifically that config
change. An earlier README described auto-deploy on push to `main`. The
current README records that wording as historical. That description was never
a switch in `netlify.toml`.

No `.github/workflows` directory is present. The marketing check is:

```bash
node --test tests/site.test.mjs
```

Local preview:

```bash
python3 -m http.server 8080
```

A local static server does not execute Netlify Forms, pretty URLs, or
`_redirects`. Those need Netlify or a Netlify-compatible preview, which is
still a publish and needs the confirmation above.

## Documentation ownership

Update this file when a change adds or removes a public page, changes a
redirect, changes the contact form contract, changes indexing, or moves the
boundary between the static site and `training/`.

Root [AGENTS.md](AGENTS.md) is the persistent entry point. It links here and
holds the publish, claims, and secrets rules. Add a nested `AGENTS.md` only
for a subdirectory that needs a rule the root file does not state.
