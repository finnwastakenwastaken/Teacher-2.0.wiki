# Testing

Three layers, and each catches a class the others cannot: PHPUnit against real
PostgreSQL, Playwright against real nginx, and a production smoke script for
what only an unprivileged production boot can answer.

---

## Testing

PHPUnit-style feature tests under `tests/Feature`, against **real PostgreSQL** —
the schema needs tsvector, GIN and CHECK constraints, so SQLite is not an
option.

```bash
docker compose -f compose.yaml -f compose.dev.yaml exec app php artisan test
```

`tests/bootstrap.php` forces the test environment across `$_SERVER`, `$_ENV` and
`putenv()`. Compose injects `.env` into the real environment and Dotenv reads
`$_SERVER` first, so `<env force="true">` in `phpunit.xml` is not enough on its
own. Without the bootstrap, CSRF stays on (419 on every POST) and
`RefreshDatabase` truncates the **development** database. `TestCase::setUp()`
independently refuses any database whose name does not end in `_testing`.

> **The suite cannot catch nginx-side breakage of gated media.** Tests run with
> `MEDIA_X_ACCEL=false`, so PHP reads the file itself, as the same user that
> wrote it. Production hands the path to nginx, which reads it as a *different*
> user from a read-only mount. That difference already caused one total outage
> that 127 green tests did not notice: the private disk's Flysystem default
> created directories `0700`, nginx could not traverse them, and every image,
> download and video 403'd. After touching disk config, the web image or the
> `/__media/` location, **fetch a real gated URL through nginx.**

---

### Browser tests

Playwright drives **Chromium against the real stack, through nginx**:

```bash
docker compose -f compose.yaml -f compose.dev.yaml exec app php artisan e2e:seed
docker compose -f compose.yaml -f compose.dev.yaml --profile e2e run --rm e2e
```

Specs live in `tests/e2e`, configuration in `playwright.config.ts`. The service
is behind a profile so an ordinary `up -d` never starts it, and it reaches the
site as `http://web` rather than a published port — the point is to go through
the same nginx that ships.

**There is deliberately no jsdom half.** The regressions that justified a
JavaScript runner at all were a drag landing on the wrong list, an iframe
missing an attribute, and a header nginx sets. jsdom has no layout engine, so
`getBoundingClientRect()` returns zeroes and dnd-kit's collision detection
degenerates — a test for the first would only ever assert against rectangles
the test itself had faked, which is precisely what it must not do. Vitest is a
fine tool; it cannot see the class of bug this exists for.

`php artisan e2e:seed` writes the fixtures the specs expect and is **not**
reached from `DatabaseSeeder`, which the entrypoint runs on every boot
including on the teacher's own install. It refuses outside development, because
it writes throwaway content and resets the admin password so the specs can log
in. It restores fixture state rather than merely declining to duplicate it: the
ordering specs reorder what they find, so a second run has to put it back.

Four things that are load-bearing and easy to undo:

- **The suite logs in once**, in a setup project that saves the session to
  `tests/e2e/.auth` for the others to reuse. Fortify allows five logins a
  minute per e-mail and IP and the whole run comes from one address, so a login
  per test sat exactly on the limit: a second run inside the same minute was
  throttled, and the refusal looked like an admin screen that would not load.
  The saved cookies are added to each page's own context rather than set as a
  project-wide `storageState`, because the `request` fixture is a separate
  context and the media specs need it genuinely anonymous.
- **The Playwright image tag must match `@playwright/test` in `package.json`.**
  Playwright refuses to drive browsers it did not ship with. `.npmrc` sets
  `ignore-scripts=true`, so npm never downloads a second copy — the ones in the
  image are the ones used, and only the tag keeps them in step.
- **`SESSION_SECURE_COOKIE` is `false` in the development overlay.** A browser
  will not store a `Secure` cookie over `http://` unless the origin is
  trustworthy, and only `localhost` qualifies. Reaching the site by service
  name drops the session silently and every login looks like a wrong password.
- **The suite runs single-worker.** One database, one site, and several specs
  reorder or attach things; parallel workers would race through the same
  fixtures and the failures would read as product bugs. There are no retries
  either — a test that passes on the second attempt is telling you something.

CI starts `web`, seeds, and runs the same command. On failure it uploads the
Playwright trace, which is a step-by-step recording with the DOM at each step;
a failed browser test is close to unreadable from a log alone.

---

### The production smoke test

```bash
./scripts/smoke-production.sh https://your-site.example
```

Both suites above run against the **development** target: root, from a bind
mount, with `MEDIA_X_ACCEL=false`. Production is www-data, from a baked image,
with named volumes and nginx doing the streaming. That gap is a category of
bug neither suite can see, and it has already caused an outage — a directory
missing from the image became a root-owned mount point the application could
never write to, while every test stayed green.

So this script asks what only a production boot can answer, and asserts rather
than prints: the container is unprivileged, opcache is in its production
configuration, every named-volume mount point is writable by the user that
must write to it, a backup archive is produced and is a valid gzip, the built
assets are in the image, debug output is off, the security headers survive in
every location that sets one of its own, the internal locations are
unreachable, `robots.txt` and `sitemap.xml` are generated with an absolute
URL, and a gated download streams from nginx with an ETag and working ranges.

It reads `SMOKE_PROJECT` for the compose project to inspect (default
`teacher`) and takes the base URL as its first argument. It is safe against a
live site: it writes one archive and removes it, and otherwise only reads.

The gated-media check discovers a file through the site's own sitemap, because
a production image has no tinker to ask the database with. On a site whose
content is entirely hidden it finds nothing and says so; pass
`SMOKE_MEDIA_URL=/downloads/…` to point it at one.

> Only wrong **ownership** reproduces that outage. Laravel's local adapter
> re-applies the configured directory permissions, so a wrong mode heals
> itself on the next write — which also means a `chmod`-based test of this
> proves less than it appears to.

---

**Related:** [[Technical Reference]] · [[Media Pipeline]] · [[Frontend and Design]]
