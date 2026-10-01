# Troubleshooting

Every command assumes you are in the site's directory:

```bash
cd /opt/teacher
```

---

## During installation

**The installer stops on the memory check.**
The server has less than 4 GB. Answer `n`, resize the machine, and run it
again.

**`FATAL: APP_KEY is not set`.**
`.env` has no application key. Generate one and put it in:

```bash
docker compose run --rm app php artisan key:generate --show
```

**`FATAL: PostgreSQL did not become available`.**
The database did not start. Look at why:

```bash
docker compose logs database
```

Usually an empty `DB_PASSWORD` in `.env`, or a full disk.

**Uploading large files fails.**
Check that nobody has raised `MEDIA_CHUNK_BYTES` in `.env`. Above 100 MB
Cloudflare refuses the request no matter what the server allows.

**I need to start over.**
This deletes the database and every uploaded file — only do it before the site
is in real use:

```bash
docker compose down -v && rm .env
```

Then run `sudo ./install.sh` again.

---

## Images and downloads stopped working

Pages load and login works, but every image, download and video errors.

This almost always means the web server can no longer read the files the
application wrote. They run as different users, and the web server has the
folder read-only. It happens after a change to the storage settings or the web
server image.

Check:

```bash
docker compose exec web ls -ld /var/www/html/storage/app/private/images
```

If that errors, restart the application container — it repairs the permissions
every time it starts:

```bash
docker compose restart app
```

If it comes back, the storage configuration has been changed and needs putting
back. Note that the automated tests do not catch this: they run without the web
server.

---

## The site is unreachable but the containers are running

```bash
docker compose logs --tail=50 tunnel
```

An expired or revoked token is the usual cause. Make a new one in Cloudflare,
put it in `.env`, and run:

```bash
docker compose up -d tunnel
```

---

## Everything is slow

```bash
free -h && df -h
```

A full disk shows up as slowness long before it shows up as errors. See
[[Server Commands]] for what to clear.

---

## An update failed partway

`update.sh` builds, migrates and only then recreates the containers, in that
order and for this reason: each of those steps stops the update while the old
version is still serving. So a failed build or a failed migration leaves your
site up, running exactly what it was running before, and the script says so.

Report the error either way — this should not happen, and it is a fault in the
software rather than in your server.

If a migration *did* fail, the database may be part-way between two versions:
PostgreSQL wraps each migration on its own, but not the run as a whole. Put it
back from the dump `update.sh` wrote before it started.

**That dump is a plain SQL stream, not a backup archive, so `restore.sh` does
not take it.** It is read like this, with the newest file from `/var/backups` (or from
`TEACHER_BACKUP_DIR`, if you set one):

```bash
docker compose stop app
```

```bash
gunzip -c /var/backups/teacher-db-pre-update-2026-08-24-1130.sql.gz | docker compose exec -T database sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

```bash
docker compose start app
```

`update.sh` prints these three lines itself whenever it stops badly, so you do
not have to find this page first.

The seven most recent dumps are kept and older ones removed on each run;
`TEACHER_KEEP_DUMPS` changes that number.

---

## Lost admin password

```bash
docker compose exec app php artisan admin:reset-password
```

Interactive prompts only — see [[Server Security]] for why there is no flag to
pass the password on the command line.

---

## Search stopped finding things it used to

If the content language was changed outside the admin panel, or an archive was
restored that had been taken under a different one, the stored index and the
setting disagree. Rebuild it:

```bash
docker compose exec app php artisan search:reindex
```

See [[Search]].

---

**Related:** [[Server Commands]] · [[Updating]] · [[Installation]]
