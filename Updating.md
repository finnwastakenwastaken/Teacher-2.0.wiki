# Updating

```bash
cd /opt/teacher && sudo ./update.sh
```

That is the whole thing. The script takes a database dump first, fetches the
new version, rebuilds, restarts, waits until the site answers again, and cleans
up old files. It is safe to run at any time and safe to run twice.

The site stays reachable while it builds. There is a gap of a few seconds when
the new version takes over.

If it fails, it says what went wrong and prints the three commands that put
the database back from the dump it just took. **The site keeps running on the
old version until the new one builds successfully** — that ordering is
deliberate, see below.

Afterwards, open the site and download one file. That single click confirms
both that the application works and that file serving works — the two halves
that can fail independently.

> **Installed before 26 August 2026?** Run `sudo git pull --ff-only` once,
> before `sudo ./update.sh`. An update runs the copy of `update.sh` already on
> your server, and the earliest copies either stop to ask about a file called
> `.update.lock` (answer `j`) or can misbehave when the script replaces itself
> half-way. Pulling first means the current script does the update. After that
> one time, `sudo ./update.sh` on its own is enough again.

---

## What it needs, and what it may ask

The update builds the new version on the server, so it needs about **4 GB of
memory and 10 GB of free disk space**. With less, it warns and asks whether to
carry on.

Its questions are in Dutch and end in `[j/N]`: type `j` (or `ja`, `y`, `yes`)
for yes; pressing Enter means **no** and stops the update without changing
anything. It only asks when something is unusual:

- the server has less memory or disk space than above;
- files in `/opt/teacher` were changed by hand — the update refuses to
  overwrite them, so put them back first (`git status` shows which);
- the database container is not running.

Only one update can run at a time: start a second while one is running and
the second stops straight away, saying so.

If you set up the Cloudflare tunnel, the script also warns when the tunnel is
not running after the update — the site would then be up but unreachable from
outside.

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

## Going back to the previous version

Before it builds, `update.sh` keeps the version that was running under the
name `previous`. If the new version misbehaves, switch back to it:

```bash
cd /opt/teacher
sudo docker image tag teacher-app:previous teacher-app:latest
sudo docker image tag teacher-web:previous teacher-web:latest
sudo docker compose up -d --no-build --force-recreate app web
```

That puts the old version back in a few seconds; your pages, files and
passwords are untouched. If the update had changed the database — under
*Migrating the database* it listed migrations, rather than saying *Nothing to
migrate* — also put the database back from the dump, as described in
[[Troubleshooting]].

The next `sudo ./update.sh` goes forward to the newest version again — report
what went wrong before you run it.

---

## Options

Put these in front of the command, for example
`sudo TEACHER_SMOKE=1 ./update.sh`. None of them are needed normally.

| Option | What it does |
|---|---|
| `TEACHER_SMOKE=1` | Runs a thorough check of the new version at the end (output in English, takes a few minutes) |
| `TEACHER_BACKUP_DIR=/path` | Where the database dump goes. Default `/var/backups` |
| `TEACHER_KEEP_DUMPS=7` | How many old dumps to keep |
| `TEACHER_SKIP_BACKUP=1` | Skips the dump. Only if you made a backup yourself just now |
| `TEACHER_SKIP_PULL=1` | Rebuilds what is already on the server without fetching anything new |
| `TEACHER_ASSUME_YES=1` | Answers every question with yes. For scripts, not for people |
| `TEACHER_DIR=/path` | Where the site is installed, if not where `update.sh` is |

An update can add a new setting to `.env` when a new version needs one, so copy
`.env` to safety again afterwards — see [[Backups and Restore]].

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
