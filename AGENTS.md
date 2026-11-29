# Wentworth Global Advisors — Agent Entry Point

Read this file first for every task. It is the repository’s entry point for
coding agents, reviewers, and automation agents.

The public site is a static marketing site: HTML, CSS, and JavaScript at the
repository root. There is no CMS, application framework, or marketing-site
database. A separate Vite app lives under `training/` and is not part of the
public page set. Use [ARCHITECTURE.md](ARCHITECTURE.md) for the current map.
Do not import Feature-Sliced Design, Command Center, or other application
conventions this repository does not use.

## Required reading order

1. Read this file completely.
2. Read the current high-level [architecture map](ARCHITECTURE.md) before
   changing pages, assets, redirects, or the training app.
3. Read the HTML, CSS, or script you will edit, and the nearest existing page
   that already does the same job.
4. Read `tests/site.test.mjs` before changing homepage credentials, shared
   asset URLs, service anchors, or mobile navigation.
5. Treat [README.md](README.md) as a deploy sketch. Where it disagrees with
   the tree, follow `ARCHITECTURE.md`.

If instructions conflict, follow this precedence: explicit user request,
the standing rules in this file, then `ARCHITECTURE.md`, then `README.md`.
Do not silently ignore a conflict. Explain it and ask for direction when it
changes the intended work.

## Project map

| Area | Source of truth |
| --- | --- |
| Current pages, hosting, forms, and the training boundary | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Agent rules for this repository | This file |
| Public pages | Root `*.html`, `insights/`, `briefings/` |
| Shared presentation and behavior | `styles.css`, `main.js` |
| Netlify publish directory, pretty URLs, and cache/security headers | `netlify.toml` |
| Old folder URLs and the custom 404 | `_redirects` |
| Unindexed briefing response header | `_headers` |
| Public URL list | `sitemap.xml`, `robots.txt` |
| Homepage behavior checks | `tests/site.test.mjs` |
| Photo filenames the pages expect | `images/README.md` |
| Visual constraints recorded for the static site | `.21st/DESIGN.md` |
| Training app (separate from the marketing pages) | `training/README.md`, `training/package.json`, `training/netlify.toml` |

## Engineering approach

Optimize for pages a person can open, diff, and edit without a build step.
Prefer a straightforward change in the existing HTML, CSS, and `main.js`.
Simplicity must preserve the published wording, the contact form contract,
and the redirect and header behavior.

### Before implementation

For a non-trivial change, give a brief explanation of the problem, the
smallest appropriate edit, the files affected, and why that approach fits.
Use the current page and `tests/site.test.mjs` when they cover the behavior.
Small, obvious copy or style edits can proceed directly.

If an unresolved requirement changes public claims, contact handling, indexing,
or what gets published, ask a focused question. For routine choices, pick one
approach and state the tradeoff. A documentation task does not authorize a
visual redesign, a new case study, a DNS change, or a host-setting change.

### Implementation

- Keep each change focused. Leave unrelated cleanup for a separate task.
- Public marketing pages are hand-written HTML. Shared header, footer, and
  stylesheet links are copied per page. Match the neighboring page instead of
  introducing a template engine, bundler, or component framework.
- Edit root `styles.css` and `main.js`. Those are the files the pages load.
  `assets/styles.css` and `assets/main.js` are separate copies and are not
  linked from the HTML.
- Root-absolute URLs (`/styles.css`, `/services`) are the live pattern. Keep
  the cache-busting query string on shared CSS and JS when those files change,
  and update `tests/site.test.mjs` when the homepage URL it asserts changes.
- New public copy must already exist in a committed page, or the user must
  supply the exact wording. See the standing content rule below.
- The training app has its own toolchain. Change it only when the task is
  about `training/`. Do not add that toolchain to the marketing site.

### Review and handoff

Inspect the diff for accidental copy changes, broken root-absolute links,
redirect regressions, and files outside the request. Finish with a concise
summary:

- **Changes:** behavior and affected files.
- **How it works:** the page, redirect, or form path a visitor hits.
- **Verification:** commands actually run and their results. Mark anything
  unverified, including any live Netlify publish.
- **Risks:** content, indexing, or caching concerns, or state that none were
  identified within the reviewed scope.

## Standing rules

- **Production publishes are manual. Confirm with Mike.** Treat Netlify, GitHub
  Pages, Vercel, or any other host as publish-on-confirmation. An earlier
  README described every push to `main` as an auto-deploy. The current
  README records that wording as historical. Root `netlify.toml` does not
  contain an auto-deploy switch. It sets `publish = "."`, HTML pretty URLs,
  and response headers. Describe that committed config. Do not flip it, do not
  change host settings, and do not publish from a task that did not explicitly
  ask for a deploy.
- **Never invent client claims, case-study results, or stats.** Document and
  repeat only what the committed pages already say. Homepage counters,
  `case-studies.html`, insight articles, the about page, and the unindexed
  briefing are the sources. Do not add clients, outcomes, percentages, dollar
  figures, credentials, or testimonials.
- **Never commit secrets.** Do not commit `.env`, service-role keys, database
  passwords, tokens, or live Supabase keys. `training/.env.example` holds
  placeholders only.
- **Keep documentation-only work documentation-only.** A docs pass adds or
  corrects documentation. It does not redesign the site, add case studies,
  change DNS, or change deploy settings.

## Documentation maintenance

The repository is the canonical technical source for coding agents. When a
change alters a public page, a redirect, a form, indexing, or the boundary
between the static site and `training/`, update [ARCHITECTURE.md](ARCHITECTURE.md)
in the same change.

This root `AGENTS.md` is persistent repository guidance. Do not replace it for
a single task. Add a nested `AGENTS.md` only when a subdirectory needs a rule
this file does not already state.

## Required workflow before committing

Before staging or committing:

1. Read this file’s standing rules.
2. Inspect the full diff against `main` and drop unrelated files.
3. Run `node --test tests/site.test.mjs` when the change touches homepage
   markup, `styles.css`, `main.js`, or service-section ids.
4. Record what you ran and anything you did not verify.
5. Stage only the requested files and re-check the staged diff.

There is no GitHub Actions workflow and no root `package.json`. Git hooks are
not a substitute for reading the diff.

## Standard commands

From the repository root:

```bash
python3 -m http.server 8080
node --test tests/site.test.mjs
```

Open `http://localhost:8080/`. Root-absolute asset paths do not load from a
`file://` URL.

Training commands, only when the task changes `training/`:

```bash
cd training
npm ci
npm run dev
npm run build
```

`npm run dev` in `training/` starts the Vite app. The root Netlify config does
not run that build.
