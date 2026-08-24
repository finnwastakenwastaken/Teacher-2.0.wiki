# Teacher 2.0

A self-hosted course-materials website for a single teacher, whatever they
teach.

Students browse and download. They never register, never log in, and are never
tracked. There is **one admin account, ever** — no public registration exists
anywhere in the application.

Nothing in it is tied to a subject or a school. The topics, the education
levels, the site's name and logo are all defined by whoever owns the
installation. The examples in these pages are only examples.

The feature that justifies building this rather than adopting Moodle or
WordPress: **downloads tagged by education level**. One page carries one
worksheet in several track-specific variants, grouped per level, so each
student picks the version matching their track.

---

## Start here

**I need to put this on a server.**
→ [[Installation]], then [[Updating]] and [[Backups and Restore]] afterwards.
Half an hour from a bare Debian machine to a working site.

**I am the teacher and I need to publish material.**
→ [[Getting Started]]. You do not need to read anything about servers.

**I want to change the code.**
→ [[Technical Reference]].

**Something is broken.**
→ [[Troubleshooting]].

---

## What it does

### For students

No account, no login, nothing tracked.

- A homepage of category tiles, then up to three levels of topics.
- Pages with rich text, image galleries, embedded documents, self-hosted video
  with seeking, and YouTube embeds.
- A downloads section grouped by education level, plus a "my level" preference
  that reorders the groups. It never hides anything — a student who cannot see
  something has no way of knowing it is missing.
- Full-text search, including word forms, in the language the material is
  written in.
- Class passwords on a page or a whole branch, remembered for 30 days.
- The interface in **Dutch or English**, chosen by the visitor. Only the
  interface switches; the teacher's own words stay in the language they were
  written in.

### For the teacher

One admin panel, everything editable in the browser.

- Topics and pages with icons, drag-and-drop ordering, and a hidden toggle for
  drafts.
- Two media libraries — images, and documents and video — with chunked upload
  for large files, and an import command for files too big for a browser.
- Education levels you can rename, reorder and merge.
- Reusable named passwords, applied to a topic or a single page.
- Site name, logo, favicon, and the homepage heading, banner and introduction.
- One-click backups of everything.

### Deliberately absent

Student accounts, comments, analytics of any kind, and any third-party script
or font. The only counter in the system is a per-download tally with no visitor
data attached.

---

## Requirements

- A machine running **Debian 13 (Trixie)** — a VPS or a home-lab VM.
- **4 GB RAM.** A hard requirement: the front end is built on the server.
- **20 GB disk**, more if you publish video.
- A domain name, and a free Cloudflare account if you use the tunnel.

---

## Licence

[MIT](https://github.com/finnwastakenwastaken/Teacher-2.0/blob/main/LICENSE).
Use it, fork it, deploy it for your own school — keep the copyright notice.

The bundled icon catalogue is third-party work under its own terms, which the
MIT licence does not override: lucide (ISC), Tabler and Tabler Filled (MIT),
and MDI (Apache-2.0). All three permit redistribution with attribution; see
[`database/data/LICENCES.md`](https://github.com/finnwastakenwastaken/Teacher-2.0/blob/main/database/data/LICENCES.md)
in the repository.
