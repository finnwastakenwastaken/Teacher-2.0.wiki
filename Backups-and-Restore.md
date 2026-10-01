# Backups and restore

Every command on this page assumes you are in the site's directory:

```bash
cd /opt/teacher
```

---

## Making a backup

The site backs itself up. One command produces one file that holds everything
the site is:

```bash
docker compose exec app php artisan backup:run
```

That writes `teacher-backup-YYYY-MM-DD-HHMMSS.tar.gz` and prints where it went.
Inside it are the database — pages, topics, settings, the admin account — and
every uploaded image, document and video.

The teacher can do the same thing from **Back-ups** in the admin panel,
including downloading the file to their own computer.

### What is deliberately not in it

- **`.env`.** It holds the database password and the application key, and an
  archive is a file you are encouraged to copy onto a laptop and a USB stick.
  Back `.env` up separately, and keep it somewhere you would keep a password.
  An update can add a setting to it, so copy it again after updating.
- **The code.** It comes from the repository.

```bash
cp /opt/teacher/.env /var/backups/teacher-env-$(date +%F)
```

Losing `.env` is survivable — a new `APP_KEY` only invalidates unlock cookies
students already hold — but you need the database password to start the stack
against an existing volume, so keep it.

---

## Making it automatic

```bash
printf '#!/bin/sh\ncd /opt/teacher || exit 1\ndocker compose exec -T app php artisan backup:run --prune\ndocker compose exec -T app php artisan media:prune-uploads\n' > /usr/local/bin/teacher-backup.sh
```

```bash
chmod +x /usr/local/bin/teacher-backup.sh
```

Run it every night at half past two:

```bash
echo '30 2 * * * root /usr/local/bin/teacher-backup.sh' > /etc/cron.d/teacher-backup
```

The second line clears the leftovers of uploads that were started and never
finished. That also happens every time the container boots, which is enough on
a machine that gets restarted — but a server that runs untouched for months
never boots, and an abandoned two-gigabyte upload sits in the backed-up media
volume until something clears it.

`--prune` keeps the newest few archives and deletes the rest, so the volume
does not grow forever. How many it keeps is `BACKUP_KEEP` in `.env`, seven by
default. **Without that flag nothing is ever deleted** — an unattended job that
quietly discards the only copy of a year's work is not something this site does
on your behalf.

---

## Copy them off this machine

Archives live in the Docker volume `teacher_backups`, which is on the same disk
as everything else. A backup sitting next to the original protects you from a
mistake, not from a dead disk or a stolen server. Copy them somewhere else:

```bash
mkdir -p /var/backups/teacher && docker compose cp app:/var/www/html/storage/app/backups/. /var/backups/teacher/
```

Then sync `/var/backups/teacher` to another machine, or download the archive
from the Back-ups screen.

---

## Check it once a year

A backup you have never restored is a hope, not a backup. Once a year, restore
one onto a spare machine and confirm the site comes up. The procedure below is
exactly the one you would run in an emergency.

---

## Restoring

```bash
sudo ./restore.sh /var/backups/teacher/teacher-backup-2026-08-10-023000.tar.gz
```

That is the whole thing. It makes a safety archive of whatever is on the site
right now, replaces the database and every uploaded file with the archive's,
restarts, and waits until the site answers again. If you restored the wrong
file, the safety archive is on the Back-ups screen and goes back the same way.

It **replaces**, it does not merge. Two sites' content cannot be reconciled
without asking questions a script cannot ask, so there is no half-way mode.

### Onto a brand new machine

This is how the site moves house. On the new machine:

```bash
sudo ./install.sh
```

```bash
sudo ./restore.sh /path/to/teacher-backup-2026-08-10-023000.tar.gz
```

The admin account comes back with the database, so there is no claim screen to
race and no setup token to look up — log in with the password you already had.
If you also kept `.env` from the old machine, put it in place before running
`install.sh` and the site keeps its original application key too.

The installer can do both steps at once:

```bash
sudo TEACHER_RESTORE=/root/teacher-backup-2026-08-10-023000.tar.gz ./install.sh
```

### If the archive is on your laptop instead

Download it from the Back-ups screen, copy it up, and restore from there:

```bash
scp teacher-backup-2026-08-10-023000.tar.gz root@your-server:/root/
```

### Restoring by hand

`restore.sh` is a wrapper. If the container is already running and you only
want the artisan step:

```bash
docker compose cp teacher-backup-2026-08-10-023000.tar.gz app:/tmp/restore.tar.gz
```

```bash
docker compose exec app php artisan backup:restore /tmp/restore.tar.gz
```

Without `--force` it asks first and tells you what is in the archive.

---

**Related:** [[Updating]] · [[Server Commands]] · [[Troubleshooting]]
