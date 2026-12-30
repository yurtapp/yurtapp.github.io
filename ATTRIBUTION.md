# Signup Attribution

How Yurt tracks a visitor from an upstream source through to account creation,
across two codebases:

- **`yurthome.co`** — this repo. Static site, webpack, GitHub Pages out of `docs/`.
- **`app.yurthome.co`** — the Rails app. Separate repo (`../yurt`).

Two hosts means attribution has to be carried across the boundary deliberately.

---

## The two systems

| | Plausible | Rails database |
|---|---|---|
| Answers | "Which channels drive signups?" | "Where did *this* user come from?" |
| Grain | Aggregate, session-scoped | Per-user, permanent |
| Model | Last touch | Both touches, frozen at signup. Reports group by last touch |
| Mechanism | Shared Plausible site across both hosts | `.yurthome.co` cookie |
| Status | **Built** | **Built** |

They will disagree, and neither is wrong. Plausible answers "which channel is
working this month"; the database answers "what are affiliate users worth."
Don't try to reconcile the numbers.

---

## The flow

```mermaid
flowchart TD
    A["Visitor arrives at yurthome.co<br/>?utm_source=… / gclid=… / a referrer"] --> B["attribution.js writes<br/>yh_attr_first + yh_attr_last<br/>cookies on .yurthome.co"]
    B --> C["Browses the site<br/>internal hops never overwrite"]
    C --> D["Clicks a signup CTA<br/>cta-events.js fires 'Signup CTA: Hero'<br/>href already decorated with utm_*"]
    D --> E["Lands on app.yurthome.co/signup or /login<br/>capture_attribution picks the last touch from the cookie,<br/>params or referrer into session[:attribution]"]
    E --> F["Account created"]
    F --> G["StoreAttribution writes one<br/>signup_attributions row, adding the<br/>first touch from yh_attr_first"]
    G --> H["BroadcastSignup POSTs 'Signup' to Plausible<br/>server-side, campaign params as props"]
```

---

## Marketing site (this repo)

| File | Role |
|---|---|
| `src/js/attribution.js` | Capture source, write cookies, decorate signup links |
| `src/js/cta-events.js` | Fire named Plausible events on signup CTA clicks |
| `src/js/main.js`, `src/js/pricing.js` | Both entry points initialise both modules |
| `src/*.html` | `data-cta` markers + the Plausible snippet (inside `isProd`) |

**Cookies.** Both scoped `domain=.yurthome.co`, `path=/`, `samesite=lax`,
`secure`, 90-day max-age. `app.yurthome.co` is a subdomain, so it reads the same
cookie — that is the entire cross-host mechanism. No ID syncing, no redirects.

- `yh_attr_first` — written only if absent. **Never overwritten.**
- `yh_attr_last` — rewritten on any visit carrying *real signal*: a campaign
  param or an **external** referrer. Direct visits and internal hops don't
  overwrite it, so an affiliate click on Monday survives a direct visit Tuesday.

Payload is URL-encoded JSON: the campaign params present, plus `referrer`,
`landing_page`, `ts`. Captured params are `utm_source`, `utm_medium`,
`utm_campaign`, `utm_content`, `utm_term`, `gclid`, `msclkid`, `ref`, `source` —
lowercased and truncated on the way in.

On localhost the `domain` attribute is dropped (a `.yurthome.co` cookie would be
rejected); the cookie is still written, unscoped.

**Link decoration.** Every `<a>` into `app.yurthome.co/signup` gets the campaign
params appended to its `href` — redundancy for blocked cookies. Existing params
(`?plan=plus`) are never clobbered. Only campaign params are forwarded; the
cookie already carries the rest.

**CTA events.** One delegated click listener. The location comes from `data-cta`
on the link or nearest ancestor:

`nav` · `hero` · `banner` · `footer` · `pricing-basic` · `pricing-plus` →
`Signup CTA: Nav`, `Signup CTA: Hero`, … and `Signup CTA: Other` as a tripwire
for an unmarked CTA.

`data-cta` is explicit rather than inferred from CSS classes because event names
are a contract with the dashboard — a redesign must not silently rename a goal.

---

## Rails app

| File | Role |
|---|---|
| `app/controllers/concerns/capture_attribution.rb` | Read the cookies, params and referrer. The last touch goes into `session[:attribution]` |
| `app/services/analytics/store_attribution.rb` | Persist `session[:attribution]` and the first touch as a `SignupAttribution` row |
| `app/services/analytics/broadcast_signup.rb` | POST the `Signup` event to Plausible, server-side |
| `app/models/signup_attribution.rb` | The per-user record — one row per signup, never updated. `#channel` names its source |
| `app/services/superadmin/dashboard_metrics_service.rb` | Signups and paying users by source, for the superadmin Dashboard |
| `app/services/analytics/plausible_client.rb` | The proxy client (script fetch + event relay) |
| `app/controllers/analytics_controller.rb` | `GET /pa.js`, `POST /pa/e` |

Flow:

1. The marketing site would have set cookies with attribution data and store it in either `yh_attr_first` or `yh_attr_last`. The attribution data has keys `CaptureAttribution::CAMPAIGN_PARAMS`.

2. The Rails server captures attribution on `devise/sessions#new` and `devise/registrations#new` (the `/`ogin` and `/signup` pages)

3. The plausible analytics script only loads on unauthenticated pages (in `app/views/layouts/application.html.erb`). That should include `/login` and `/signup` above

4. When signing up and a user is succesfully created, the app calls a series of post-creation services in `@app/controllers/devise/custom/registrations_controller.rb` and `@app/controllers/devise/custom/omniauth_callbacks_controller.rb`.

5. One service (`app/services/analytics/store_attribution.rb`) writes the `signup_attributions` row

6. The other service (`app/services/analytics/broadcast_signup.rb`) sends the signup event to Plausible

   Order matters: `StoreAttribution` runs first and deliberately leaves
   `session[:attribution]` in place, because `BroadcastSignup` still reads it.


Notes:

* Self-referrals are suppressed here too, since `request.referer` on `/signup` is legitimately `https://yurthome.co/...`. The check uses `ENV['DOMAIN']`, not a hardcoded host.

* A click on "Create account" is only an *attempt*, which is why this is not client-side: validation failures and retries would each count as a conversion.

### Which source is captured

`capture_attribution` uses the first of these that has a campaign param or an
external referrer:

1. The `yh_attr_last` cookie
2. The campaign params on the URL
3. The request's own referrer
4. The `yh_attr_first` cookie. If it only has a landing page, that's kept

- **A stronger source replaces a weaker one** already in the session: campaign
  params beat a referrer alone, which beats a landing page alone. Otherwise the
  first one captured stays.
- `accounts.google.com` is never a referrer, since a canceled Google sign-in
  comes back to `/login` from there.
- **Bad values never break the page.** A cookie that isn't a JSON object is
  ignored, only text is kept, and long values are shortened (255 characters, or
  500 for the referrer).
- **Nothing is captured if it's over 1,200 bytes in total.** The session is a
  cookie with a 4 KB limit, shared with the page to return to after signing in.

The first touch isn't kept in the session, for the same reason. It's read from
`yh_attr_first` when the account is created.

### What gets stored

`signup_attributions` — one row per user, `user_id` uniquely indexed, written
once at signup and never updated afterwards.

| Column | Source |
|---|---|
| `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term` | The last touch: the cookie, else the URL params |
| `gclid`, `msclkid`, `ref`, `source` | Same |
| `referrer` | The cookie's `referrer`, else the app's own external referrer |
| `landing_page` | The cookie's `landing_page`, else the app path that captured it |
| `first_seen_at` | When the app captured the attribution |
| `first_touch` | `jsonb`, with the same keys as the columns above, from `yh_attr_first`. `NULL` if there was no cookie |
| `first_visited_at` | The `ts` of `yh_attr_first`. `NULL` if it's invalid, in the future or over 90 days old |
| `invited` | Whether they joined through an invitation |

The last three were added in December 2026, and are `NULL` for anyone who signed
up before.

Things to know before querying it:

- **Every user gets a row**, including a direct signup with nothing captured —
  those have every campaign column `NULL`. An all-`NULL` row means "arrived
  direct"; a *missing* row means something broke.
- **`referrer` and `landing_page` usually describe the marketing site, not the
  app.** When the cookie is present it carries its own values, and the Rails
  side only fills in its own as a fallback — so `landing_page` is typically `/`
  or `/pricing`, not `/users/sign_up`.
- **`first_seen_at` is when the *app* first saw the visitor** — the moment they
  hit `/login` or `/signup`. `first_visited_at` is when they first hit the
  marketing site.
- **A direct first visit is common.** Its `first_touch` has only a
  `landing_page`, and the source is in the last touch. That's why reports group
  by last touch.

Campaign params are attacker- and typo-controlled, so only ever show them as
escaped text, and never link a referrer. The service also swallows any failure: the `User` is already
committed by the time it runs, and losing an analytics row is never worth
failing a signup over. A `[Analytics::StoreAttribution]` line in the logs is the
signal that a row is missing.

### Where it's shown

Both are superadmin pages in the Rails app, and name a source with
`SignupAttribution#channel`: "Invitation" for invited users, else `utm_source`,
`source` or `ref`, else Google Ads (`gclid`) or Microsoft Ads (`msclkid`), else
the referrer's host, else "Direct".

- **A user's page** shows their source, first visit and both touches.
- **The Dashboard** shows signups and paying users by source. Paying means an
  active subscription today, so not someone who has since canceled.

Users from before `invited` was added can't be told apart, so collaborators among
them may show as "Direct".

---

## The first-party analytics proxy

The Plausible script is proxied through the rails app, so we can deliver the script as a first-party script.

| Route | Serves |
|---|---|
| `GET /pa.js` | Tracker fetched from `plausible.io/js/$PLAUSIBLE_ANALYTICS_KEY.js`, memoized 5 min, browser-cached 1 day. Falls back to an empty, uncached script if Plausible is down. |
| `POST /pa/e` | Relays the raw body to `plausible.io/api/event`, capped at 2 KB. Surfaces Plausible's `x-plausible-dropped` as a response header. |

This site loads it with absolute URLs (`https://app.yurthome.co/pa.js`, and
`plausible.init({ endpoint: 'https://app.yurthome.co/pa/e' })`) since it's a
different host. Cross-origin is fine: the tracker posts `text/plain`, which is
CORS-safelisted, so it's a simple request with no preflight and no CORS headers
needed.

---

## Status

**Built:** everything on the marketing site; the proxy; Rails-side capture; the
`signup_attributions` table and `StoreAttribution`; the server-side `Signup`
event; the superadmin views. Both halves cover the password and Google OAuth signup paths.

**Not built:**

- **`Signup Started`.** No submit-button event exists, so there is no form
  abandonment number today.
- **No backfill.** Users who signed up before `signup_attributions` shipped have
  no row at all (distinct from an all-`NULL` row). The Dashboard says how many.

---

## Invariants — breaking these corrupts the data

1. **Signup links only.** Login links get neither decoration nor CTA events.
   Decorating a login link makes a returning user look like fresh campaign
   traffic, inflating the exact numbers this system measures.
2. **First touch is immutable.** `yh_attr_first` is written once, ever.
3. **Self-referrals are never recorded** — on both sides.
4. **Adding a CTA** means adding `data-cta`, adding the value to `CTA_LOCATIONS`,
   *and* creating the matching goal in Plausible **before** deploying. Goal names
   must match event names character for character, and Plausible does not
   backfill — a goal created late counts from zero.
5. **Both entry points.** New analytics wiring goes in `main.js` *and*
   `pricing.js`.
6. **`PLAUSIBLE_ANALYTICS_KEY` is the single definition of site identity.** This
   site no longer hardcodes a key; it gets whatever the Rails env var points at.
   If it drifts, the hosts land in different Plausible sites, sessions stop being
   shared, and every signup is attributed to `yurthome.co` as a referral.
7. **`StoreAttribution` runs before `BroadcastSignup`, and leaves
   `session[:attribution]` alone.** Both read the same session entry; consuming
   it in the first service silently strips the props off every `Signup` event.
8. **`ENV['DOMAIN']` does double duty** — self-referral suppression *and* the
   Plausible site domain on server-side events. In production it must be
   `yurthome.co` (the Plausible site), not `app.yurthome.co`.

---

## Goals in Plausible

Marketing site: `Signup CTA: Nav` · `Hero` · `Banner` · `Footer` ·
`Pricing Basic` · `Pricing Plus` · `Other` (each prefixed `Signup CTA: `).
Rails: `Signup`.

```
Pageview on yurthome.co                    automatic
  → Signup CTA: Hero                       which button works
    → Pageview on app.yurthome.co/signup   automatic
      → Signup                             account created (server-side)
```

`Signup` carries the payoff: campaign params ride along as custom props, and
because both hosts share a Plausible site the session's original source survives
the hop. Custom properties and the Funnels report are Business-plan features —
the CTA location is baked into the event *name* precisely so the funnel works on
any plan.

---

## Known limitations

- **Cookie consent.** Plausible is cookieless, but `yh_attr_*` are ours and
  likely need consent under GDPR/ePrivacy for EU visitors. Dropping them means
  relying on link decoration alone, losing anyone who types the URL.
- **Safari ITP caps JS-set cookies at 7 days**, so the 90-day first-touch window
  is really 7 days there. The usual fix is a server-set cookie, impossible on a
  static GitHub Pages host.
- **Some CTA clicks are lost** to the navigation race — the page can unload
  before the event lands. Read CTA counts comparatively, not absolutely.
- **`gclid`/`msclkid` values are stripped by Plausible**, so a conversion can't
  be joined back to a specific ad click *in Plausible*. The raw value is stored
  in `signup_attributions`, so that join can be made in our own database.
- **Plausible sessions expire after 30 minutes.** Browse, walk away, come back
  and sign up, and the source is lost there. The cookie is unaffected, so
  `signup_attributions` still records it — this is the main thing the database
  half buys you, and the clearest case where the two systems disagree.
- **Subdomains only.** Session sharing works because `app.yurthome.co` is a
  subdomain. A genuinely separate domain would need a different approach.
- **This site's analytics depend on the Rails app.** Both the tracker and every
  event route through `app.yurthome.co`. A Rails outage takes analytics down
  here too.
- **Attribution is only captured on `/login` and `/signup`.** Any other entry
  into the app misses it.

---

## Verifying it works

1. Clear cookies for `yurthome.co`.
2. Visit `https://yurthome.co/?utm_source=test&utm_medium=manual`. In the Network
   tab, confirm `pa.js` loads from `app.yurthome.co` with a 200 and a **non-empty**
   body, and that the pageview POSTs to `app.yurthome.co/pa/e`, not `plausible.io`.
   An empty `pa.js` means `PLAUSIBLE_ANALYTICS_KEY` is unset or unreachable.
3. Application → Cookies: `yh_attr_first` and `yh_attr_last` exist on
   `.yurthome.co` and contain `utm_source: "test"`.
4. Navigate to `/pricing` — confirm the internal hop did **not** overwrite them.
5. Inspect a signup CTA's `href`: carries the params. Inspect a login link:
   carries nothing.
6. Create an account.
7. In Plausible, confirm `Signup` is attributed to source `test` — **not** to
   `yurthome.co` as a referral. A referral attribution means the two hosts aren't
   sharing a site.
8. In the Rails app, `User.last.signup_attribution` has `utm_source: "test"` and
   `utm_medium: "manual"`. This step is independent of Plausible — it works with
   `PLAUSIBLE_ANALYTICS_KEY` unset, and is the faster check when you only care
   about the database half. The user's superadmin page shows the same thing.

This repo has **no test suite**; the flow is covered on the Rails side by
`spec/features/auth/attribution_spec.rb` (cookie, first-touch-only, malformed
JSON, param fallback, no-attribution, Google OAuth, and the key-unset case; the
persisted row is asserted in all of those but the first-touch-only and
malformed-JSON cases), plus service specs for `BroadcastSignup` and
`StoreAttribution` and a model spec for `SignupAttribution`.
