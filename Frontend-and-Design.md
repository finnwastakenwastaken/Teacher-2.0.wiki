# Frontend and design

React, Inertia and TypeScript conventions, and the colour system.

See [[Architecture]] for what the server sends these screens, and [[Testing]]
for how the front end is verified — there is no JS test runner in this project,
and that is a decision with consequences described there.

---

## Frontend conventions

- **Do not wrap a page in `AppLayout` yourself.** `resources/js/app.tsx`
  resolves the layout by page name. A page that also renders one gets **two
  sidebars** and a content column squeezed to a third of its width — invisible
  at 1280 px, clipping controls at 768 px. Set
  `Component.layout = { breadcrumbs: [...] }` like every other admin screen.
- Public pages (`welcome`, `content/*`) resolve to `null` and wrap themselves in
  `PublicLayout`; they must never inherit the admin shell. `PublicLayout`
  carries the search field and, **only for an authenticated visitor**, a
  *Beheer* link. There is no login link on the public site: students never log
  in, so the owner reaches `/login` by typing it.
- `DashboardController` renders the admin landing page. Its `nextSteps` array
  is the closest thing this application has to a setup wizard — a checklist
  that hides itself once every step is done. It is read-only; every action it
  suggests happens on the screen it links to.
- Flash messages (`session('status')` / `session('error')`) are shared globally
  by `HandleInertiaRequests::share()`, not passed per controller.
- Forms use Inertia's `<Form {...action.form()}>` with Wayfinder helpers.
- **`$request->validated()` returns only keys that have rules.** Validating
  `content.type` and then reading `validated()['content']` silently erases the
  whole document. Both `PageController::updateContent()` and
  `SiteSettingsController::update()` validate the shape and then read
  `$request->input(...)`.
### Interface language

Two locales, `nl` (the default) and `en`. **Only the interface is translated.**
Everything the owner writes — page and topic titles, descriptions, download
labels, education-level names, the site's own name, the homepage copy — is
content and is stored once, in whichever language it was written in. Which
language the *corpus* is stemmed in is a separate setting; see [[Architecture]].

- **`App\Support\Locale`** owns the supported set, the default and the cookie
  name, and resolves a request: a validated `locale` cookie, else
  `Accept-Language` negotiated against the set, else `nl`. Validated against
  the enum for the same reason `HandleAppearance` validates — the value reaches
  a Blade `<script>`, which is the wrong escaping context for `{{ }}`.
- **`App\Http\Middleware\SetLocale`** applies it (`app()->setLocale()`,
  `CarbonImmutable::setLocale()`) and shares the active dictionary to the view.
  Registered in `bootstrap/app.php` **before** `HandleInertiaRequests`.
- **`POST /taal`** (`LocaleController`) sets the cookie and redirects back. The
  cookie is server-set, so it stays encrypted and needs no entry in
  `encryptCookies(except:)` — strictly better than the `appearance` cookie,
  which JS writes.
- **Switching is a full page load**, not an Inertia visit. `<html lang>` and
  the document title are server-rendered.

**The dictionary is a Blade global, not an Inertia shared prop**, and that is
deliberate. `resources/views/app.blade.php` emits `window.__translations` and
`window.__locale` next to the existing first-paint appearance script. It ships
**once per document** rather than on every Inertia visit, and it is right
before hydration rather than after it. SSR is not enabled, so a boot-time
global is safe.

**Only `common` and `ui` reach the browser.** `Locale::dictionary()` filters on
an allow-list (`CLIENT_GROUPS`), not a deny-list, so a group added for the
server — `validation`, `admin`, `backup` — can never start riding along on
every document by accident.

`resources/js/lib/i18n.ts` is about forty lines: `t(key, params)` with `:name`
interpolation and Laravel's `singular|plural` choice form selected on
`params.count`, plus `intlLocale` (`nl-NL` / `en-GB`) for everything that
formats a date or a number. **No i18next, no react-intl** — a library would add
a second message format, a second place to register a locale, and a bundle, for
a lookup and a two-form plural.

Two traps worth knowing:

- **A module-scope constant freezes the language.** The dictionary is set per
  document, so `const LABELS = { done: 'Klaar' }` at import time keeps whichever
  language happened to load first. The uploader's status labels and the file
  library's kind labels hold *keys* and resolve at render for exactly this
  reason.
- **A key built from a variable cannot be checked.** `LocalisationTest` scans
  for literal `t('…')` and `__('…')`, so the few places that interpolate — the
  dashboard's steps, `IconCatalogue`'s library labels, the locale switcher's
  options — build the key from a fixed list.

`tests/Feature/LocalisationTest.php` is the whole guard, since there is no JS
test runner here: identical file sets, identical key sets compared recursively,
no message identical in both locales (with an explicit allow-list, because
Dutch borrowed most of the computing vocabulary wholesale), and every key the
application asks for present in every locale. Comments are stripped before the
scan — `lib/i18n.ts` documents itself with three example calls.

**Artisan output stays English.** It is an operator surface, like the code, the
comments and the commit messages. So is this wiki: the documentation is
English-only, which is what stops one language's copy silently drifting from
the other's. Only the running interface is bilingual.

### Icons

About 15,000 icons from four sets: lucide (ISC), tabler and tabler-filled
(MIT), and Material Design Icons (Apache-2.0). Licences: `database/data/LICENCES.md`.

- `scripts/build-icon-catalogue.mjs` (`npm run icons:build`) reads each
  package's **own exported geometry** and writes `database/data/icons.json`.
  **Never a hand-written list** — in v1 a hand-curated list produced blank
  tiles because names were guessed. The file is committed, because PHP cannot
  regenerate it and a deploy that failed to build it would silently lose every
  icon on the site.
- `php artisan icons:sync` loads it into the `icons` table. It runs from the
  entrypoint on every boot and is a no-op when a checksum matches.
- `App\Support\IconCatalogue` is the only lookup point. Controllers send
  geometry for **only the icons their page draws**; `components/icon.tsx`
  turns the stored `[tag, attributes]` nodes into React elements. Nothing is
  injected as HTML, and the browser downloads no icon catalogue at all.
- Stored values are `library:name`. **An unprefixed value means lucide**, which
  is what keeps icons chosen before the catalogue existed working without a
  migration.
- The picker searches server-side at `GET /admin/icons` (behind `auth`).
- Tabler and MDI are devDependencies. If you update them, re-run
  `npm run icons:build` — nothing warns you that the catalogue has gone stale.

---

## Design system

**All colour lives in `resources/css/app.css`.** The raw palette sits in one
block at the top; every semantic role points at it. To rebrand, edit that block
only. Never hard-code a colour in a component.

Two rules that are load-bearing rather than stylistic:

- **A fill role and a text role cannot be the same token.** A mid-luminance
  colour fails one way or the other. `destructive` is a fill with
  `destructive-foreground` on it; `error` is the text role. Green and yellow are
  fills with dark text and are never used as text colour on light backgrounds.
- **Anything used as text must clear AA on `--card`, not just on the page
  background.** In the dark theme the card is *lighter*, so it is the harder
  case.

White text on the brand blue is 3.2:1 and fails AA, which is why primary
buttons carry dark navy labels.

**Measure contrast by setting `localStorage.appearance` and reloading, never by
toggling `.dark` on a live page.** Components carry
`transition-[color,box-shadow]`, so `getComputedStyle().color` during a live
toggle returns a mid-animation value — that produced a page of confident,
entirely fictional failures before the cause was found.

---

**Related:** [[Architecture]] · [[Testing]] · [[Technical Reference]]
