# Changelog

## 1.1.0

### Minor Changes

- `createLocaleHandle` no longer seeds the `locale` cookie for a cookie-less
  request on a prefixed path; it only corrects a cookie the visitor already
  carries. The seed put `Set-Cookie` on every crawler's and first visitor's
  `/en/…` page, and a CDN never caches a response that sets a cookie, so a whole
  non-default locale went uncached (szkolyjogi.pl, 2026-11-16: daily crawler
  bursts on `/en` reached the origin and took it down). Behaviour change: a first
  visit to `/en/…` is no longer remembered server-side — write `LOCALE_COOKIE`
  in the browser if the app wants it (the switcher still writes it on a switch).

## 1.0.0

### Major Changes

- 1.0.0 — the API is a promise now: from here, anything that breaks a consumer
  costs a major. It ships with the defects a three-app audit turned up, because a
  1.0 should freeze behaviour that is right.
  
  **Routing.** `localizeHref` prefixes the *path*, not the string: `/?a=b` was
  becoming `/en/?a=b`, and a query hid an existing prefix from the double-prefix
  guard (`/en?a=b` → `/en/en?a=b`). The bare-root redirect in `createLocaleHandle`
  keeps the query string — `/` is where ad traffic lands, and utm/gclid were lost
  on every non-default-locale entry.
  
  **The preference cookie.** `createLocaleHandle` writes it only where the URL
  decided the locale — a prefixed path, or the bare root. An un-prefixed path says
  nothing about a locale, so the default locale there is an assumption, and
  writing it erased the visitor's stored choice on every deep un-prefixed request.
  A cookie naming a locale the app no longer serves is ignored rather than obeyed:
  left in, it suppressed the redirect and let the canonical `/` serve whatever
  Accept-Language negotiated. The bare root now sends `Vary: accept-language,
  cookie` — it is the one path whose response depends on who is asking.
  
  **The store.** A catalog key literally named `default` no longer collapses the
  whole locale: the module-namespace unwrap tested truthiness, not shape. A slow
  load for an abandoned locale is cached but never published, so switching PL then
  DE no longer lands on DE-with-Polish-text, permanently. Concurrent loads of one
  locale share a single fetch — the documented SSR recipe was issuing two. A
  failed switch restores the previous locale instead of claiming one whose
  messages never arrived, and the eager default-locale load handles its own
  rejection: it runs at module scope in every consumer, where an unhandled one
  takes the SSR process down with it. `t()` and `interpolate()` read own keys
  only — `t('constructor')` returned a function where the signature promises a
  string.
  
  **`<LocaleSwitcher />`.** `label` translates the accessible name; an i18n
  library should not render one English string you cannot change. The choice is
  written to the `locale` cookie with or without `routing`, so a switcher in a
  preference-only app remembers instead of forgetting on the next reload. The
  `setLocale` rejection is caught rather than left to surface as an unhandled one.
  
  New: `LOCALE_COOKIE`, the cookie name the handle and the switcher share, so
  consumers that read it need not hardcode the string. `MessageLoader` accepts a
  `{ default: Messages }` module namespace — the store already unwrapped one at
  runtime, but the type rejected it, so the dynamic-import loader the README
  recommended did not typecheck.
  
  Docs: plurals, the headline 0.6.0 feature, were documented nowhere; they have a
  section now. The quick start leads with the synchronous loader every SSR
  consumer actually uses, and the `<LocaleSwitcher />` reference lists the props
  it grew in 0.5.1.

## 0.6.0

### Minor Changes

- e0ef585: `t(key, { count })` now selects CLDR plural forms. When no exact key exists
  and `count` is a number, `t` resolves `key_one` / `key_few` / `key_many` /
  `key_other` via `Intl.PluralRules` for the active locale, falling back to
  `_other`. This is the suffix convention app catalogs already used by hand —
  the apps had grown four separate selectors for it: two inline
  `Intl.PluralRules` template-key helpers, a hand-written mod-10/mod-100
  Polish rule function duplicated across two pages, and one plain-wrong
  ternary that rendered "2 zajęć" where Polish requires "2 zajęcia". An exact
  key always wins, so every existing call is unchanged. Zero dependencies,
  as before: the browser does the selecting.

## 0.5.1 — 2026-08-17

### Added
- `<LocaleSwitcher routing unprefixed>` — with a routing config the switch
  navigates to the same page under the new prefix and writes the `locale`
  cookie `createLocaleHandle` reads (unprefixed areas reload in place).
  Without `routing` it stays the in-memory switch it was.

## 0.5.0 — 2026-08-17

### Added
- **`createLocaleHandle(routing, { unprefixed? })`** — the SvelteKit server
  hook every URL-routed app was hand-writing next to `createReroute`: bare-root
  redirect to the visitor's locale, `locals.locale`, `locale` cookie sync
  (no `Set-Cookie` for cookie-less default-locale visitors, so responses stay
  CDN-cacheable), `%lang%` replacement. `unprefixed` names areas served without
  a locale prefix, where the locale is a preference and never written back.

## 0.4.0 — 2026-08-09

### Added
- **Locale-aware formatting**: `formatDateTime`, `formatMoney`, `intlLocale`.
  Pure and store-free, so they work on the server and in emails as well as in
  components — the reactive locale in `createI18n` races under concurrent
  per-request rendering, which is exactly where formatting is needed.
  - `intlLocale` gives bare codes a regional default. The one that earns its
    keep is `en → en-GB`: bare `'en'` makes Intl pick US conventions
    (`6/15/2026`, 12-hour), which is wrong here and easy to ship unnoticed.
    A tag with a region already in it is trusted as-is.
  - `formatMoney` takes integer minor units and derives the divisor from the
    currency rather than hardcoding 100 — JPY has no minor unit.

  These previously lived in `@nomideusz/svelte-notify`, which was the wrong
  home: an app formatting a price on a booking page should not import an email
  template library.

## 0.3.3 — 2026-08-02

### Changed
- `sideEffects: false` in package.json, so bundlers can tree-shake unused
  exports. Every module here is pure; without the declaration a consumer
  importing one helper had to ship the whole library.

## 0.3.2 — 2026-07-05

### Fixed
- **`LocaleSwitcher` dropdown contrast** — native `<option>`s now get explicit `background`/`color` (`--asini-surface`/`--asini-text` with light fallbacks). Previously the options inherited the select's text color while the popup background stayed UA-rendered, so consumers that restyle the select (e.g. white text over a hero image or in dark themes) could end up with unreadable white-on-white options.

## 0.3.1 — 2026-06-29

### Security
- Bump vulnerable devDependencies to clear npm High CVE alerts: `vite` ^7.3.1 → ^7.3.5, `vitest` ^4.0.18 → ^4.1.0, `@sveltejs/kit` ^2.50.2 → ^2.60.1. No runtime deps affected.

## 0.3.0 — 2026-06-24

### Added
- **URL prefix aliases** — new optional `prefixes` field on `LocaleRoutingConfig` maps a locale code to a different URL segment. Use when the recognizable URL differs from the ISO language code, e.g. `{ uk: 'ua' }` serves Ukrainian at `/ua/*` while `hreflang` and `<html lang>` correctly stay `uk`. `extractLocale`, `localizeHref`, `createReroute`, `resolveLocale`, and `alternates` all honor the alias for URLs while emitting the real locale code for `hreflang`/lang. Locales without an entry use their own code (fully backward compatible). +9 tests.

## 0.2.0 — 2026-06-24

### Added
- **URL-locale routing** — a set of pure, SSR-safe helpers for path-prefix i18n (`/krakow` for the default locale, `/en/krakow`, `/uk/krakow` for the rest):
  - `extractLocale(pathname, cfg)` — split a URL into `{ locale, pathname }`. The default locale is never a valid prefix, so `/pl/x` is **not** treated as a duplicate of `/x`.
  - `localizeHref(path, locale, cfg)` — inverse: prefix non-default locales, preserve query/hash, leave external/`mailto:`/`#` links untouched, never double-prefix.
  - `alternates(path, cfg, origin)` — the full `<link rel="alternate" hreflang>` set including `x-default`.
  - `negotiateLocale(acceptLanguage, cfg)` — quality-weighted `Accept-Language` → best supported locale.
  - `resolveLocale({ pathname, acceptLanguage }, cfg)` — URL prefix wins; negotiate only at the bare root; deep un-prefixed paths stay on the default (crawler-stable).
  - `createReroute(cfg)` — drop-in SvelteKit `reroute` hook that maps prefixed URLs onto the existing route tree (no duplicate route files).
  - New type `LocaleRoutingConfig`.
- 41 unit tests for the routing helpers (extract/localize round-trips across all locales, query/hash preservation, `x-default`, `Accept-Language` weighting, the no-`/pl/`-duplicate invariant).
- Demo: new interactive **URL routing (SSR)** playground.

## 0.1.1 — 2026-06-17

### Changed
- Add `homepage` field pointing to the live demo (now shown as Homepage on npm).
- Add a live-demo link to the README.
- Ship the MIT `LICENSE` file in the published tarball (previously absent).

## 0.1.0 — 2026-04-23

Initial public release.

### Added
- **`createI18n(config)`** — runes-based i18n store. Returns an `I18nInstance` with reactive `locale`, `isLoading`, `supportedLocales`, plus `t()` and `setLocale()`.
- **Flat-key translations** — keys are plain strings (e.g. `"nav.home"`), not nested paths. One `Map` lookup per `t()` call.
- **`{variable}` interpolation** — `interpolate(template, params)` is also exported standalone. Missing params are left in-place; numeric values coerce to string; repeated placeholders all substitute.
- **Async or sync loader** — `loader(locale)` can return a `Messages` object directly or a promise. Synchronous loaders apply messages immediately (no microtask, no `isLoading` flash — critical for SSR-rendered first paint). Handles both `{ default: {...} }` (dynamic JSON imports) and plain objects. Messages are cached per locale.
- **Missing-key transparency** — `t(key)` returns the key itself when the translation is missing, making gaps easy to spot visually.
- **`<LocaleSwitcher />`** — minimal drop-in `<select>` component. Optional `labels` map, optional `class` prop, `disabled` bound to `i18n.isLoading`. Styles via `--asini-*` CSS variables.
- **Types** — `Locale`, `Messages`, `MessageLoader`, `I18nConfig`, `I18nInstance`.
- 17 unit tests — 10 for `interpolate()` (missing params, numerics, zero, repeated placeholders, edge cases) and 7 for `createI18n()` (sync application, async loading state, caching, unsupported-locale warnings, missing-key fallback, `{ default }` unwrapping).
