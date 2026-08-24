# Server security

Worth understanding before you change anything.

---

## How the protection works

**There is exactly one account.** Registration does not exist — not as a
screen, not as a hidden address. The account cannot be deleted either, blocked
in three separate places so that one careless change cannot open a hole.

**No uploaded file sits in a public folder.** Everything is on a private disk,
and for each request the site decides whether *this* visitor may see *this*
file:

- logged in — everything;
- not logged in — only a file shown by a page they are allowed to open.

So a file sitting in the media library, used nowhere, is visible to nobody. A
file on a password-protected page needs that password. Guessing the address
achieves nothing.

**nginx does the actual sending.** The site only decides; it then hands nginx
an internal reference to the file. That internal address cannot be requested
from outside. This is what keeps a video from occupying a PHP process for its
whole length.

**Page passwords** are reusable records. Entering one gives the visitor a
cookie containing a fingerprint of that password. Change the password and every
cookie issued under the old one stops working immediately — that is how you
withdraw access at the end of a term. See [[Class Passwords]].

**Hidden is not secret.** A hidden page is absent from menus and search but
still opens for anyone with the link. Use a password for real protection.

**Rate limits** apply to logging in, to claiming the account, and to entering a
page password.

---

## HSTS is set at Cloudflare, not here

The site's own webserver only ever sees plain HTTP — Cloudflare terminates the
encryption and the tunnel carries the request in from there — so it is in no
position to promise a browser that this domain is always HTTPS.

Cloudflare is. Turn on **SSL/TLS → Edge Certificates → HTTP Strict Transport
Security** in its dashboard once the site is live and working.

Do it *after*, not before: HSTS is remembered by every browser that sees it, so
switching it on while something is still broken over HTTPS is awkward to undo.

Everything else — `X-Frame-Options`, `Referrer-Policy`, the content security
policy — is sent by the site itself and needs nothing from you.

---

## Things never to do

- **`docker compose down -v`** — deletes the database and every uploaded file.
- **Change `FILESYSTEM_DISK` to the public disk** — puts every uploaded file
  directly on the web and makes every password check meaningless.
- **Add a second web server rule that serves `storage/app/private`** — same
  effect.
- **Set `MEDIA_X_ACCEL=false` in production** — the site keeps working, but one
  class watching a video at once will take it down.
- **Set `APP_DEBUG=true` in production** — internal details end up on visitors'
  screens when something errors.
- **Share or commit `.env`** — it holds the application key, the database
  password and the tunnel token.
- **Put a backup archive anywhere the web server can reach it** — it contains
  the whole database, the admin password hash included. It is downloadable from
  the admin panel and nowhere else on purpose. Keep copies off the server, not
  in `public/`.
- **Type a password as part of a command** — it stays in your shell history and
  is visible to anyone who can list running processes.

---

## Lost admin password

There is deliberately no "forgot password" email — the site sends no mail at
all, so that route would be one more thing to break once every three years.

Recovery is a command on the server:

```bash
cd /opt/teacher && docker compose exec app php artisan admin:reset-password
```

It tells you which account it is resetting, asks for a new password twice, and
does not show what you type. There is no way to pass the password as part of
the command, on purpose: that would leave it in your shell history.

---

## Privacy

Nothing about visitors is recorded beyond the web server's own access log. The
site has no analytics and loads no third-party scripts or fonts.

The only counter in the system is a per-download tally with no visitor data
attached — it counts fetches, not people, and deliberately does not
de-duplicate per visitor, because knowing two requests came from the same
student would mean identifying students.

---

**Related:** [[Class Passwords]] · [[Troubleshooting]] · [[Technical Reference]]
