# Yurt Marketing Site

Static marketing site for [Yurt](https://yurthome.co), a home management app.
Plain HTML + SCSS + vanilla JS, bundled by webpack, served by GitHub Pages.

The product application lives at `app.yurthome.co` in a **separate Rails repo**
that is not part of this build.

## Business name

The legal entity is **Yurt Home Management LLC** (a Georgia LLC). Use the full
name only where the legal entity is meant: the legal pages, the footer copyright
line on every page, and `legalName` in the homepage JSON-LD. Everywhere else,
including all marketing copy, the name is just **Yurt**.

## Layout

| Path | Role |
|---|---|
| `src/*.html` | Page templates (html-webpack-plugin, EJS interpolation) |
| `src/css/` | SCSS — `main.scss` and `pricing.scss` are the two roots, partials are `_*.scss` |
| `src/js/` | `main.js` and `pricing.js` entry points, plus `attribution.js` / `cta-events.js` |
| `src/fonts/` | Self-hosted Golos Text (`.woff2` + `OFL.txt`), emitted by webpack as hashed assets |
| `src/images/`, `robots.txt`, `sitemap.xml` | Copied to the output verbatim |
| `docs/` | **Build output — never edit.** `yarn build` deletes everything here except `CNAME`. |

Two webpack entries: `pricing.html` gets its own `pricing` chunk; every other
page (`index`, `404`, the four feature pages, `claude` and the four legal pages) uses
`main`. Anything that must run on all pages has to be wired into **both** entry
points.

Feature and legal pages are emitted into directories for clean URLs —
`src/expense-tracking.html` builds to `docs/expense-tracking/index.html`. The
pricing page works the same way (`/pricing`), and is also emitted as
`docs/pricing.html` so links to its old URL keep working; always link to
`/pricing`. Each
new page needs its own `HtmlWebpackPlugin` entry in `webpack.config.js` and a
`sitemap.xml` entry (`404` is deliberately not in the sitemap).

## Fonts

The site uses a single typeface, Golos Text (`$font-family` in
`src/css/_variables.scss`). It is **self-hosted**, not loaded from Google
Fonts, so visitors' IP addresses aren't sent to Google — the privacy policy
relies on this, so don't add a Google Fonts `<link>` back. `src/css/_font-faces.scss`
declares the variable font (weights 400–900) as latin and latin-ext subsets
from `src/fonts/golos-text/`; it must be `@use`d by both `main.scss` and
`pricing.scss`. The files are the same ones the Rails app ships in
`app/frontend/fonts/golos-text`.

## Features

| Feature | Landing page | Surfaced on the homepage as |
|---|---|---|
| Expense tracking | `/expense-tracking` | Full feature section |
| Home inventory | `/home-inventory` | Full feature section |
| Recurring bills | `/recurring-bills` | Full feature section |
| Tasks and automated reminders (3 recurring reminders on the free plan, unlimited on Plus) | — | "Also Included" card |
| Document storage (5 on the free plan, unlimited on Plus) | — | "Also Included" card |
| Paint colors (5 on the free plan, unlimited on Plus) | — | "Also Included" card |
| Collaborators | — | "Also Included" card |
| Home Report (all spending, by category) | — | Full feature section (`#home-report`, not linked) |
| Vehicle history, called "Vehicle Log" in the app (Plus plan only) | `/vehicle-log` | "Also Included" card, linked |

Tasks (one-off and recurring tasks/reminders) shipped in the app but has no
landing page of its own — it lives only in the "Also Included" grid on
`index.html`, so it is deliberately absent from the hero copy, the Features
dropdown, the footer tagline, and `sitemap.xml`. It *is* named in the homepage
metadata (`description`, `og:`/`twitter:` descriptions, and the
`SoftwareApplication` `featureList` in the JSON-LD block). Promoting it later
means adding `src/tasks.html`, a webpack entry, the nav dropdown and footer links on **all
twelve** pages, and a `sitemap.xml` entry.

`/vehicle-log` is for a Plus-only feature, so its buttons go to
`/signup?plan=plus` and say "Get Started" instead of "Start for Free". Its hero
image, `two-cars-in-a-garage-banner.png`, is `two-cars-in-a-garage.png` cropped
to 16:9 and mirrored, since the hero layout needs its subject on the right.

`/claude` (`src/claude.html`, "Yurt for Claude") is the marketing page for the
Claude connector, and the link given to the Connectors Directory. It sits in the
Features dropdown and footer Product column on every page. Its "What you can do"
cards and "Get started" steps mirror `src/connector.html` (the tool table and
section 1), so change them together. Its hero reuses the `landing-hero--photo`
layout from `/recurring-bills` with its own artwork, which must be the same
1456×816. Both pages send Claude users to the directory listing,
`https://claude.ai/directory/yurt`; the raw `https://app.yurthome.co/mcp` URL is
only offered for other assistants. The Claude logos in `src/images/logos/`
(`claude-icon.svg`, `claude.svg`) are Anthropic's official marks, supplied by
hand; follow Anthropic's brand guidelines when using them.

The homepage metadata is the one place that enumerates shipped features — when a
feature ships or changes name, update `src/index.html`'s meta descriptions and
the JSON-LD `featureList` together. Pricing-card feature lists in
`src/pricing.html` are a separate, plan-scoped list and only change when a
feature is actually gated by plan. They must match the app's own pricing table
(`components.pricing_table.features` in the Rails repo's `config/locales/en.yml`),
free limits included. The first pricing FAQ, and its copy in the JSON-LD, repeat
the free limits, so change them together.

## Legal pages

`src/terms.html`, `src/privacy.html`, `src/billing-policy.html` and
`src/connector.html` (the Yurt Connector docs + connector privacy, linked from
the app's OAuth consent page and required for AI connector directories) are
long-form pages styled by `src/css/_legal.scss`. They are linked from the
**Legal** footer column, which must stay identical on every page.

They are **drafts** until reviewed by a lawyer. All placeholders are filled in
(effective date December 3, 2026 for the billing policy, December 25, 2026 for
the terms and the connector page, and December 30, 2026 for the privacy policy,
`support@yurthome.co`, the Northwest Registered Agent mailing address, 8-week
backup retention); the
`.legal__placeholder` class in `_legal.scss` remains for marking any future
gaps. If a page changes materially, update its effective date. The privacy
policy's service-provider table and the connector's tool list describe the
Rails app's actual behaviour - update them when the app adds a service
(e.g. a new email or analytics provider) or connector tools.

## Commands

```bash
yarn install
yarn dev          # dev server at http://localhost:4321, hot reload
yarn build        # production build into docs/
yarn lint:js      # eslint --fix over src/js
yarn lint:css     # stylelint --fix over src/css
yarn format       # prettier over src/**/*.{js,scss,html}
```

Node 22 (`.nvmrc`). Yarn 1.x — use `yarn`, not `npm`. There is no test suite.

Deployment is GitHub Pages serving `docs/` off the default branch, so a build
will eventually need to be committed to go live. However, never run the build
programmatically - it will be manually run before publishing.

The Plausible snippet is only rendered when `isProd` is true, so
`window.plausible` is undefined under `yarn dev` — analytics code must no-op
rather than throw when it is missing.

The snippet loads Plausible through the Rails app's **first-party proxy**, not
`plausible.io`: `https://app.yurthome.co/pa.js`, with
`plausible.init({ endpoint: 'https://app.yurthome.co/pa/e' })`. Absolute URLs,
because this site is a different host from the proxy. Ad blockers match on the
`plausible.io` domain, so hitting it directly loses the tracker and every event.
The snippet is duplicated across all eleven `src/*.html` files — change them
together.

## Attribution

Full detail lives in `ATTRIBUTION.md` — read it only when changing attribution
behavior. Summary:

**Goal.** Know which upstream channel drove each signup, across the boundary
between this static site and the Rails app.

**Two independent systems, which will disagree, and neither is wrong:**

- **Plausible** — aggregate, session-scoped, *last touch*. Answers "which
  channel is working this month."
- **Rails database** — per-user, permanent, *both touches*, though reports group
  by last touch. Answers "where did this specific user come from."

Do not try to reconcile their numbers.

**How it works on this site** (`src/js/attribution.js`, initialised from both
entry points):

- On page load, campaign params (`utm_*`, `gclid`, `msclkid`, `ref`, `source`)
  and the referrer are captured, lowercased, and written as JSON into two
  cookies scoped to `.yurthome.co`, 90-day TTL: `yh_attr_first` (written only
  if absent — never overwritten) and `yh_attr_last` (rewritten on any visit
  carrying real signal).
- The `.yurthome.co` scope is the entire cross-host mechanism: `app.yurthome.co`
  is a subdomain, so Rails can read the same cookie. No ID syncing, no redirects.
- "Real signal" = a campaign param or an *external* referrer. Direct visits
  never overwrite last touch. Referrers from `yurthome.co` or its subdomains
  are internal hops and are discarded.
- Every `<a>` into `app.yurthome.co/signup` has campaign params appended to its
  `href` as a redundant fallback for blocked cookies. Existing params (e.g.
  `?plan=plus`) are never clobbered.
- The cookie is skipped on localhost, where a `.yurthome.co` cookie would be
  rejected.

**Analytics transport.** Both this site and the Rails app load the tracker
through the proxy the Rails app serves (`GET /pa.js`, `POST /pa/e`). One
consequence matters here: this site no longer hardcodes the Plausible site key,
so `PLAUSIBLE_ANALYTICS_KEY` in the Rails environment is the single definition
of which Plausible site both hosts report to. If it drifts, the two hosts stop
sharing sessions and every signup is attributed to `yurthome.co` as a referral.

**CTA events** (`src/js/cta-events.js`): one delegated click listener fires
`Signup CTA: <Location>` to Plausible. The location comes from a `data-cta`
attribute on the link or nearest ancestor — `nav`, `hero`, `banner`, `footer`,
`pricing-basic`, `pricing-plus` — falling back to `Signup CTA: Other` as a
tripwire for an unmarked CTA.

**Invariants — breaking these corrupts the data:**

1. **Signup links only.** Login links get neither decoration nor events.
   Decorating a login link makes a returning user look like fresh campaign
   traffic and inflates the exact numbers this system measures.
2. **First touch is immutable.** `yh_attr_first` is written once, ever.
3. **Self-referrals are never recorded** — on this site *and* on the Rails side,
   where `request.referer` will legitimately be `https://yurthome.co/...`.
4. **Adding a CTA** means adding `data-cta`, adding the value to
   `CTA_LOCATIONS`, and creating the matching goal in Plausible *before*
   deploying. Plausible does not backfill goals, and goal names must match
   event names character for character.
5. **Both entry points.** New analytics wiring goes in `main.js` *and*
   `pricing.js`.

**Status.** Both halves are implemented. The Rails app reads the cookies, saves
a `signup_attributions` row for each new user, fires `Signup`, and shows the
results on its superadmin pages. Only `Signup Started` isn't built.

The privacy policy lists what the cookies hold and what's saved at signup. Update
it when either changes.
