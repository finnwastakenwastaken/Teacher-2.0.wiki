# Server commands

Every command assumes you are in the site's directory:

```bash
cd /opt/teacher
```

---

## The five you actually need

| What | Command |
|---|---|
| Is it running? | `docker compose ps` |
| What is it doing? | `docker compose logs -f app` |
| Restart it | `docker compose restart` |
| Stop it | `docker compose down` |
| Start it | `docker compose --profile tunnel up -d` |

Press `Ctrl+C` to stop watching logs; it does not stop the site.

`docker compose down` removes the running programs but **not** the data. The
database and the uploaded files live in Docker volumes and survive. The one
command that would delete them is `docker compose down -v` — never use it.

---

## Where the logs are

| What | Command |
|---|---|
| The site | `docker compose logs app` |
| The web server | `docker compose logs web` |
| The database | `docker compose logs database` |
| The tunnel | `docker compose logs tunnel` |

Add `--tail=50` for just the recent lines, or `-f` to follow them live.

For a stubborn problem, set `LOG_LEVEL=debug` in `.env`, restart, reproduce it,
then **put it back to `warning`** — debug logging fills the disk quickly.

---

## Putting a huge file on the site

For a file too large to upload through the browser, put it on the server
directly.

From your own computer, copy it up:

```bash
scp big-video.mp4 root@203.0.113.10:/opt/teacher/storage-import/
```

Then, on the server, register it:

```bash
docker compose exec app php artisan media:import
```

It now appears in the teacher's media library like any other file.

Two useful options:

- `--alt="A description"` — required for images, same as in the browser.
- `--prune` — delete the original after importing it.

Imported images are converted to WebP and shrunk exactly as uploaded ones are.
Large videos are left alone; nothing happens to them.

By default the file is **copied**, so the original stays in `storage-import`.
Delete it yourself when you are done, or it sits there taking up space twice.

---

## Shrinking images already in the library

Conversion happens as a file arrives, so anything uploaded before that existed
is still whatever it was. One command finds those and says what it would save:

```bash
docker compose exec app php artisan media:optimise
```

It **changes nothing** until you add `--force`. Add `--all` to consider every
image rather than only those over 2 MB. Take a backup first — the old files are
replaced, and the originals are not kept.

---

## Rebuilding the search index

Only needed after restoring an archive that was taken under a different content
language, or after editing that setting outside the admin panel. Changing it in
the admin panel does this for you.

```bash
docker compose exec app php artisan search:reindex
```

See [[Search]] for what the setting does.

---

## Disk space

Video fills a disk fast. Check:

```bash
df -h
```

To reclaim space:

- **Old Docker images**, after a few updates. This touches no data:

  ```bash
  docker image prune -f
  ```

  Not `prune -a`: that also deletes the previous version `update.sh` keeps for
  going back (see [[Updating]]).

- **Abandoned uploads** are cleared automatically every time the site starts.
  By hand:

  ```bash
  docker compose exec app php artisan media:prune-uploads
  ```

- **Unused files** are deleted by the teacher in the admin panel under *Media*.
  The site refuses to delete a file that is still used somewhere, so this
  cannot accidentally break a page.

- **Old backup archives.** Each one holds a full copy of the media library, so
  they are the fastest-growing thing on the disk. Delete them from the Back-ups
  screen — but copy them off the machine first. The nightly job in
  [[Backups and Restore]] keeps this from happening at all.

---

**Related:** [[Backups and Restore]] · [[Updating]] · [[Troubleshooting]]
