# Updating

```bash
cd /opt/teacher && sudo ./update.sh
```

That is the whole thing. The script takes a database dump first, fetches the
new version, rebuilds, restarts, waits until the site answers again, and cleans
up old files. It is safe to run at any time and safe to run twice.

The site stays reachable while it builds. There is a gap of a few seconds when
the new version takes over.

If it fails, it prints the last lines of the log and tells you where the dump
it just took is. **The site keeps running on the old version until the new one
builds successfully** — that ordering is deliberate, see below.

Afterwards, open the site and download one file. That single click confirms
both that the application works and that file serving works — the two halves
that can fail independently.

---

## Why the order matters

`update.sh` builds, migrates and only then recreates the containers, in that
order and for one reason: each of those steps stops the update while the old
version is still serving.

So a failed build or a failed migration leaves your site up, running exactly
what it was running before, and the script says so. Report the error either
way — that should not happen, and it is a fault in the software rather than in
your server.

If a migration did fail, see [[Troubleshooting]] for how to put the database
back from the dump the script took.

---

## Updating the server itself

```bash
apt update && apt upgrade -y
```

Security updates install themselves if the installer set up
`unattended-upgrades`, which it does. Reboot after a kernel update; the site
comes back on its own.

**That command patches the machine, not the site.** Nothing the site actually
runs — nginx, PHP, PostgreSQL, ImageMagick, OpenSSL, the tunnel — comes from
this machine's apt. Each lives inside a container built from its own base
image.

`update.sh` is what patches those: it re-pulls every base image and rebuilds
against it on each run. So running it occasionally matters even when there is
nothing new to pull, and a server left alone for a year is a year behind on all
of them however green `apt upgrade` looks.

---

**Related:** [[Backups and Restore]] · [[Troubleshooting]] · [[Server Security]]
