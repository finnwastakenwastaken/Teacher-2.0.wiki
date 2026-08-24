# Architecture

How the domain model, routing, page content, access control, search, settings,
authentication and the backup format fit together.

Three companion pages cover the rest: [[Media Pipeline]] for storage, upload
and gated serving; [[Frontend and Design]] for the React and Tailwind
conventions; and [[Testing]] for the three layers of verification. The stack
and the containers are on [[Technical Reference]].

---

## Domain model

```
Topic (self-referencing, depth 0–2)
 ├── Topic
 │    └── Topic
 └── Page  ← attaches at any depth
```

| Table | Notes |
|---|---|
| `topics` | `parent_id`, `depth` (0–2), slug, icon, `content` jsonb, `sort_order`, `is_hidden`, `access_password_id?` |
| `pages` | `topic_id`, `hero_image_id?`, `content` jsonb, `content_text`, `access_password_id?`, `search_vector` |
| `settings` | `key` (PK) → `value` jsonb. Overrides only; defaults live in PHP |
| `access_passwords` | `name`, `password_hash` (not fillable, `$hidden`) |
| `education_levels` | Seeded, never hardcoded |
| `images` | `alt_text` NOT NULL + DB CHECK |
| `media_files` | `kind` ∈ {`document`, `video`} |
| `page_downloads` | + `education_level_page_download` pivot, `downloads_count` |
| `page_media_references` | Derived; rebuilt wholesale on every body save |
| `slug_redirects` | Old full path → polymorphic target |
| `media_uploads` | Chunk staging for in-flight uploads |

**Depth and cross-table sibling-slug uniqueness are enforced by PostgreSQL
triggers**, not only in PHP — see the long comment in
`2026_08_09_000003_create_topic_tree_integrity_triggers.php` for the race an
application-level check cannot close. `App\Rules\SiblingSlugIsUnique` mirrors
the trigger so the common case becomes a friendly form error.

**Deletes block, they never cascade.** `App\Exceptions\DependentRecordsExistException`
is thrown from model `deleting` hooks and reports what depends on the record;
`restrictOnDelete()` backs it at the database level. This applies to topics with
children, education levels in use, images used as hero or branding, and media
files that are embedded or offered as downloads.

---

## Routing and the content tree

`routes/web.php` registers a `/{path}` catch-all **last**, so every specific
route wins first. `App\Support\ContentPathResolver` walks the segments; a path
that does not resolve falls back to `slug_redirects` before 404ing.

Renaming a title never changes a slug. Changing a slug — or moving a node —
writes 301 redirects for the whole affected subtree via
`App\Support\SlugRedirectRecorder`, wired through `TopicObserver` and
`PageObserver`'s `updating` hook. The redirect target is a polymorphic
reference rather than a frozen path, so it stays correct through later renames.
**Callers must wrap the triggering `update()` in `DB::transaction()`** — see the
recorder's doc block.

Hidden topics and pages are excluded from navigation, the homepage grid,
listings and search, but still resolve at their direct URL. Hidden is
discoverability, not secrecy.

### Crawlers

`App\Http\Controllers\SitemapController` generates **both** `/robots.txt` and
`/sitemap.xml`. Neither is a file: the `Sitemap:` line needs an absolute URL and
behind the tunnel the domain is whatever Cloudflare forwards, so `public/robots.txt`
was removed and the two are produced together from the request.

The sitemap lists the homepage plus every topic and page that is not hidden,
has no hidden ancestor, and has no effective access password.

> **It deliberately does not consult the request.** Elsewhere, readability is a
> question about a visitor — `AccessControl::allows()` waves the admin through
> and honours unlock cookies. A sitemap is a public document that anything may
> fetch, cache and pass on, so it asks the visitor-independent question
> (`effectivePasswordId() === null`). Calling `allows()` here would write every
> protected path into the file whenever the owner loaded it while logged in.
> `SitemapTest` asserts the admin and an unlocked visitor both receive the
> byte-identical anonymous sitemap.

nginx has an exact-match `location = /robots.txt` to keep crawler noise out of
the access log. **It carries its own `try_files`** — an exact-match location
does not inherit one from `location /`, and without it the route 404s through
nginx while the whole suite passes.

### Ordering

`sort_order` is set by dragging, on `/admin/topics` (root topics, each topic's
subtopics, each topic's pages) and `/admin/levels`. The edit forms no longer
carry a number field.

`App\Support\SortOrder::apply()` is the single writer, behind
`topics.reorder`, `pages.reorder` and `levels.reorder`. It **reorders and never
reparents**: it refuses any request whose records do not already share the
grouping column (`parent_id` for topics, `topic_id` for pages; levels are flat
and pass `null`). Reparenting stays in the edit form because a move has to
carry the depth cap, cross-table sibling-slug uniqueness and the 301 redirects
a changed path leaves behind — none of which a drag would trigger. It writes
with `saveQuietly()` inside a transaction, so no observer fires and a reorder
leaves no redirects behind.

Because the field is absent from the forms, the requests infer it: `Store*`
puts a new record at the end of its own group, and `Update*` **keeps the
current value**, except when the parent changed, where the record joins the end
of its new group. Defaulting it to 0 there would throw the dragged order away
on every unrelated save.

`resources/js/components/admin/sortable-list.tsx` wraps `@dnd-kit`. The drag
handle is a real button with an accessible name, and the keyboard sensor is not
optional — every admin screen is operable without a mouse. Reordering posts and
re-renders from the server response; there is no optimistic client-side copy of
the tree.

### Duplicating a page

`POST admin/pages/{page}/duplicate` → `App\Actions\DuplicatePage`, which copies
the row, the body, the downloads and their level pivots in one transaction, and
redirects to the copy's edit screen.

What it does **not** copy is the interesting part:

| Not copied | Why |
|---|---|
| `downloads_count` | The tally belongs to the attachment that earned it. |
| `is_hidden` | Forced to `true`. A duplicate is identical to a live page until edited. |
| `slug_redirects` | A copy is a new page, not a page that moved. |

The body goes through `Page::writeContent()` rather than being assigned to the
column, so `content_text` is re-derived and `page_media_references` is rebuilt
for the copy — those rows are what make the files in the body reachable through
it. The slug is `-kopie`, then `-kopie-2` upward, checked against **both**
`topics` and `pages` because sibling uniqueness spans them and the Postgres
trigger turns a wrong guess into an exception.

---

## Page content

TipTap v3, storing **JSON, never HTML**.

`App\Support\PageContent` is the server-side whitelist: an allow-list of node
types, per-node attributes and marks. Anything else is dropped. Link `href` is
restricted to http/https/mailto/relative — `javascript:`, `data:` and
protocol-relative are refused (the text survives; only the link mark is
dropped). This is what makes "store JSON" actually eliminate stored XSS: the
document comes from the browser, so constraining it server-side is the entire
point.

> **A node type added to the editor must be added here too, or it silently
> stops saving.** That is the safe direction to fail.

The whitelist covers paragraphs, three heading levels, both list kinds,
blockquote, hard breaks, the three embed blocks, **tables** (`table`,
`tableRow`, `tableHeader`, `tableCell`), and the marks bold, italic,
**subscript**, **superscript** and link. Paragraphs and headings may carry
`textAlign`.

Two attributes are listed in `NULLABLE_ATTRS`, and the distinction matters:
TipTap writes an explicit `null` for a paragraph nobody aligned and a column
nobody resized. Everywhere else in `sanitiseAttrs()` a null result means the
node is malformed and gets dropped; for `textAlign` and `colwidth` it means
there is no value, so the key is dropped and the node survives. Without that,
every table cell was rejected. A bad `colspan`/`rowspan` falls back to `1`
rather than rejecting — a merged cell drawn unmerged is cosmetic, a missing
cell is a hole in the table.

> **The `@tiptap/*` packages must be upgraded as a set.** v3 pins its peers to
> an *exact* version, so adding one package at a caret range pulls in a newer
> `@tiptap/pm` than the rest of the set allows and npm refuses to resolve. If
> the lockfile has already pinned the old versions, npm treats them as
> immovable — strip the `@tiptap` entries from `package-lock.json` and
> reinstall rather than fighting it with `--legacy-peer-deps`.

`Page::writeContent()` is the only writer. In one transaction it sanitises the
document, derives `content_text` (never client-supplied — it must describe what
is actually stored) and rebuilds the page's `page_media_references`.

`PageContent::sanitiseWithoutEmbeds()` additionally strips `fileEmbed`,
`youtubeEmbed` and `imageGallery`. Two bodies use it: the homepage
introduction (see [below](#settings-and-branding)) and a topic's.

### Topic introductions

`topics.content` holds the same kind of document, written only by
`Topic::writeContent()` and rendered above the grid of children. It is edited
in the ordinary topic form, which carries the document on the `<Form>`'s
`transform` rather than in a hidden input.

Three things differ from a page body, each deliberately:

- **No embeds**, for the reason above: a file is published by walking from it
  to the *pages* showing it, and a topic is not a page row. An embed here
  would render for the owner and 403 for every student.
- **No `content_text` twin.** That column exists to feed
  `pages.search_vector`, and topics do not enter search results. Adding them
  means a column, a trigger and a product decision, together.
- **`content` is absent from `Topic`'s `#[Fillable]`**, so no future
  `update($request->validated())` can put an unwhitelisted document in the
  column by adding one validation rule. The form requests validate its
  *shape* only — enough to turn malformed input into a validation error
  rather than a TypeError — and the value is discarded on the way through
  `create()`/`update()`.

Access is inherited, not re-implemented: `ContentController::show()` runs the
password check before it decides whether to render a topic at all, so a locked
topic's introduction is never in the payload.

The renderer `resources/js/components/content/rich-text.tsx` maps node types to
React components and **never** uses `dangerouslySetInnerHTML` or TipTap's
`generateHTML`/`getHTML`. The single sanctioned exception in the tree is
Fortify's server-generated 2FA QR SVG in `two-factor-setup-modal.tsx`.

---

## Access control

### Pages

`App\Support\AccessControl` resolves a page's effective password: **nearest
ancestor wins**, so a page inside a protected branch can carry its own password
without the branch's leaking into it. Resolution is deliberately **uncached** —
a stale answer here is a disclosure bug, not a slow page. If it ever matters,
denormalise into a trigger-maintained column; do not add a static cache.

The unlock cookie carries a **fingerprint of the current hash**, not just the
record id, so changing a password invalidates every cookie issued under the old
one. That is the only revocation mechanism, and the reason
`AccessPassword::changePassword()` exists rather than a plain `update()`.

The prompt **replaces** the content server-side (`content/locked`); no part of
a locked body is ever sent. Unlock is `POST /unlock` taking the **path**, never
a password id, so the form cannot be used to probe which password guards what.
Rate limited per IP per password (`config/access.php`), which depends on
`trustProxies(at: '*')` in `bootstrap/app.php`.

Password **names are shown to visitors**, so someone holding two passwords
knows which is being asked for.

### Media

`MediaAccess::allows()`:

1. Authenticated → allow. There is exactly one account, it cannot be deleted,
   and registration does not exist, so authentication is sufficient — the owner
   must be able to preview everything, including files not yet on a page.
2. Otherwise `isPubliclyReachable()`, which allows a file when:
   - it is currently referenced by a **branding setting** (logo, favicon,
     homepage banner) — the one category not reached through a page at all; or
   - **some page showing it** is one this visitor may open.

"Showing it" means: embedded in a body (`page_media_references`), offered as a
download (`page_downloads`), or — for images — used as a page's
`hero_image_id`. The hero deliberately resolves through the same page walk
rather than getting a case of its own, so it inherits the page's password.

Any reachable page is enough. A worksheet published on an open revision page is
public even if it also appears on a protected class page: refusing it via one
URL while serving it via another protects nothing. **Passwords guard pages, not
files.**

Hidden pages count as reachable, for the same reason they still render at their
direct URL.

Downloads and body embeds are checked **separately** on purpose:
`page_media_references` is derived data rebuilt wholesale on every body save, so
a download folded in there would be deleted the next time the body was edited.

---

## Search

`pages.search_vector` is a `tsvector` maintained by a **database trigger**,
weighted A/B/C over title, description and `content_text`, with a GIN index.
`content_text` is already derived; a second derivation in PHP would be one more
thing that can drift.

### Which language the corpus is stemmed in

The configuration is not named in the trigger. It comes from a `STABLE` SQL
function, `content_search_config()`, which reads the `content_language` setting
and falls back to `dutch`:

```sql
create or replace function content_search_config() returns regconfig as $$
    select coalesce(
        (select cfgname::regconfig
           from pg_ts_config
          where cfgname = (select value #>> '{}' from settings
                            where key = 'content_language')),
        'dutch'::regconfig);
$$ language sql stable;
```

Three things about that are deliberate:

- **It is looked up in `pg_ts_config`, not cast.** A direct
  `value::regconfig` turns one wrong settings row into an exception on **every
  page save**. The value arrives from a form, through `jsonb`, from a table;
  falling back is the only acceptable failure.
- **`STABLE`, so the planner may call it once per statement** rather than once
  per row. It is one extra `SELECT` on a write performed by one person a few
  times a day.
- **This is the owner's writing language, not the visitor's interface locale.**
  They are different questions. `search_vector` is one stored column, stemmed
  once when the page is saved; re-stemming per visitor is not something
  Postgres can do, and it would be the wrong answer anyway — a Dutch worksheet
  is still Dutch when an English-reading visitor searches for it. See
  `App\Support\ContentLanguage`, which owns the allow-list
  (`dutch`, `english`) and is the only thing that decides what the settings
  screen offers.

`SearchController` calls `content_search_config()` too, in all three places it
needs a configuration. A query parsed with a different stemmer than the index
was built with silently fails to match pages that plainly contain the word, so
the two read the same function rather than agreeing by convention.

**Changing the setting re-indexes synchronously.** The trigger only fires on a
write, so pages already stored keep their old stemming — the setting appears to
take effect and search quietly keeps missing words.
`SiteSettingsController::update()` runs `php artisan search:reindex` when the
value changed; the command is `update pages set title = title`, the migration's
own backfill idiom, which touches a column the trigger watches. No queue and no
chunking: the corpus is tens to hundreds of rows, and one statement means a
failure leaves the old index intact rather than half of a new one.

Queries use **`websearch_to_tsquery`**, not `to_tsquery`: it parses what people
actually type (quoted phrases, `-word`) and never throws on punctuation. That
is load-bearing — the input is a public search box.

Results exclude hidden pages always, and protected pages unless the visitor has
unlocked them; a title and snippet would leak precisely what the password
withholds. Access filtering happens in PHP after an over-fetch, because
readability depends on cookies and on walking the tree.

`ts_headline` runs with `StartSel`/`StopSel` emptied: snippets are rendered as
text, never markup.

---

## Settings and branding

`settings` holds **overrides**; `App\Support\SiteSettings::DEFAULTS` owns the
defaults. An empty table therefore renders correctly, and resetting a setting is
a delete rather than a guess at what it used to say. Deliberately uncached, for
the same reason `AccessControl` is.

Image settings store an `images.id`. `SiteSettings::all()` **normalises them to
`int`** — they arrive from an HTML form as `"7"`, and every reader compares
strictly (`in_array(..., true)` in `MediaAccess`, `===` in the React picker).

The site title and favicon are rendered by `resources/views/app.blade.php`
through a view composer registered in `AppServiceProvider::shareBranding()`,
not from React: they must be right before hydration or the tab flickers from
the default name on every first load. `resources/js/app.tsx` reads
`<meta name="app-name">` for the title template so client-side navigations
agree with the server. `HandleInertiaRequests::share()` additionally exposes
`branding` (title, logo, favicon) to every page.

**The homepage introduction cannot contain embeds.** Embeds publish a file by
walking from it to the *pages* showing it, and the homepage is not a page row —
an embed would render for the owner and 403 for everyone else.
`SiteSettingsController::update()` runs the document through
`PageContent::sanitiseWithoutEmbeds()`;
`resources/js/components/editor/simple-text-editor.tsx` simply does not offer
the buttons.

The top-level category grid always renders and cannot be edited away.

---

## Authentication

- **No registration.** `Features::registration()` is removed from
  `config/fortify.php`; there is no register route, action or page.
- **The admin account cannot be deleted.** No route, no controller action, and
  a `deleting` guard on `User` that throws.
- **No `verified` middleware anywhere.** E-mail verification is disabled, so the
  only account never has a `verified_at`; gating on it would lock the owner out.
- **First-run claim** at `/admin/claim`, gated by `guest` + `admin.unclaimed`.
  The exists-check-and-insert is atomic via a PostgreSQL advisory lock in
  `App\Support\AdminAccount::claim()` — see its doc block for why a plain
  transaction is not enough.
- `FortifyServiceProvider`'s `loginView` closure redirects on to the claim
  screen while unclaimed, so future admin routes inherit the gate for free by
  living behind `auth`.
- Optional `ADMIN_SETUP_TOKEN` (`App\Support\AdminSetupToken`, constant-time
  compare) closes the first-come-first-served claim window.
- Recovery is `php artisan admin:reset-password`, interactive only. There is
  deliberately no `--password` flag.
- Rate limiters: Fortify's `login`, plus `claim` and `uploads` in
  `AppServiceProvider`.

---

## Backup and restore

`App\Services\BackupArchive` builds and applies one `.tar.gz` that is enough to
stand the site up somewhere else. Its layout is flat and boring:

```
manifest.json      format version, timestamp, last migration, row counts
database.sql       pg_dump --clean --if-exists, plain SQL
images/ media/     the private disk, verbatim
```

**Both halves or neither.** A database dump without the media restores into a
site whose every image and download is a dead link — worse than an obvious
failure, because it looks like it worked.

Plain SQL rather than pg_dump's custom format: it restores with `psql` alone, a
human can read and repair it when something has gone wrong, and it is not tied
to one `pg_restore` version. The whole thing is gzipped, so the text costs
little.

### What is deliberately not in it

- **`.env`.** It holds the database password and `APP_KEY`, and an archive is a
  file the owner is encouraged to copy onto a laptop and a USB stick. Leaking
  the key alongside a full database dump is a different category of accident
  from losing it. The install guide says to keep `.env` separately.
- **Chunk staging.** Half-finished uploads are worth nothing to a restore and
  can be enormous.
- **The code.** It comes from the repository.

### Where archives live, and why not on the media disk

Their own disk (`backups` in `config/filesystems.php`) on their own Docker
volume. Two reasons, and both bite:

- the media volume is one of the things an archive *contains*, so archives kept
  inside it would make every backup contain the previous ones;
- `MediaStream` aliases the private disk root and serves anything under the two
  library directories. An archive holds the whole database, the admin password
  hash included.

### Serving one

Same mechanism as gated media, a **different** decision. nginx streams from an
`internal` location — but `/__backup/`, not `/__media/`, mounted `:ro` on the
web container. `MediaStream::send()` and `sendArchive()` share one private
`emit()` so there is a single copy of the X-Accel logic; what they do *not*
share is the authorisation.

`BackupController` never consults `MediaAccess`. That class answers "may this
visitor see this file", and its answer is yes for anything a public page shows
— exactly the wrong question. The right one is "is this the owner", which the
`auth` middleware already answered. Everything else about an archive follows
from that: `BackupArchive::resolve()` accepts only
`teacher-backup-\d{4}-\d{2}-\d{2}-\d{6}\.tar\.gz`, filenames only, no
directories and no traversal.

### Restoring

`backup:restore` replaces the database and both media directories. Media is
replaced **wholesale, not merged**: a file the archive does not contain is a
file the restored database knows nothing about, and leaving it behind would
quietly keep an old site's uploads on the new machine. There is no merge mode
at all — reconciling two sites' content needs decisions a command line cannot
ask for.

The manifest's `format` is checked first. An archive from a newer version is
refused with an explanation rather than half-applied; a partly-restored site is
worse than one that never started. A non-interactive run without `--force`
refuses too — this is the one command in the project that can destroy
everything.

`restore.sh` wraps it for an operator: safety archive, `docker cp` in,
`backup:restore --force`, restart, health check. `install.sh` calls the same
script when `TEACHER_RESTORE=` is set, which is how a site moves machine —
install, restore, done. The admin account comes back with the database, so
there is no claim screen to race and no setup token to find, and the installer
suppresses the claim instructions in its summary when it restored.

### Retention

Nothing is deleted unless asked. `backup:run --prune` keeps `BACKUP_KEEP`
(default 7); `--keep=N` overrides it for one run. A nightly cron line that
silently discarded the only copy of a year's work because a default said seven
is not a trade this application makes — hence the flag, and hence the
maintenance guide putting the schedule on the host where the operator can see
it rather than in Laravel's scheduler, which nothing in this stack runs.

### `pg_dump` and `tar` live in the image

`postgresql17-client` and `tar` are installed in the Dockerfile's base stage.
The client major version must match the server: `pg_dump` refuses a server
newer than itself.

`writeArchive()` streams the media directories in place with repeated `-C`
rather than copying them first — a media volume is routinely larger than the
free space needed to duplicate it. Secrets reach `pg_dump` and `psql` through
`PGPASSWORD` in the environment, never argv, the same rule `install.sh`
follows.

---

**Related:** [[Media Pipeline]] · [[Frontend and Design]] · [[Testing]] · [[Technical Reference]]
