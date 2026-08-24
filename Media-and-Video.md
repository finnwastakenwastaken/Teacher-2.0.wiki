# Media and video

Under **Media** are all your files, in two lists: **Images**, and **Files** for
documents and video.

---

## Uploading

Drag files into the box at the top, or click **Choose files**. Large files are
uploaded in parts automatically and you see the progress of each. Do not close
the page while it is uploading.

You do not have to start here. From a page's edit screen you can upload too,
and the file lands on that page straight away — see [[Writing a Page]] and
[[Downloads and Levels]]. Either way everything ends up here as well; this
stays the place where you find *everything* again.

---

## Images are converted for you

You do not need to think about formats or file sizes. Every image is converted
to **WebP** on the way in — a format every browser understands, and much
smaller.

That matters most for **photos from a phone**. An iPhone produces HEIC files,
which no browser can display; without this conversion such a photo would be a
blank box on the site. Now you can drag a photo straight off your phone.

Alongside that:

- **Large images are shrunk** — a 20 MB photo comes out under 2 MB and at most
  2560 pixels wide. Still sharper than a student's screen.
- **Location data is discarded.** A phone photo often carries the exact spot it
  was taken; that is stripped, so you cannot publish it by accident.
- **The photo stays upright**, even if the phone stored it rotated.

**SVG logos and animated GIFs are left exactly as they are** — flattening an
animation to one frame would destroy it silently. The filename does get the
right extension: `holiday.HEIC` becomes `holiday.webp`.

### Alt text is required

Every image needs alt text: the description read aloud to someone who cannot
see it, and what appears if the image fails to load. The site simply refuses an
image without one.

Describe what is visible — "A map of Western Europe" — not what the file is
("image 3"). **Edit alt text** changes it later.

---

## Uploading is not publishing

A file you upload is reachable by **nobody** until some page points at it.
Inserting it into a page, attaching it as a download, choosing it as a banner
image or setting it as the logo is what publishes it. So upload things ahead of
time freely.

If a file sits on a page with a password, that password also guards the file
itself. Guessing its address achieves nothing.

---

## Deleting

A file in use somewhere **cannot** be deleted. The site tells you which pages
it is on; remove it there first.

---

## Large videos

You can upload videos of around 2 GB and put them on a page as normal; the
player supports scrubbing.

Even so, for large video **an unlisted YouTube video is usually better**:

- The connection this site runs on is not meant for serving a lot of large
  video. A class of thirty watching at once will bring it down.
- An unlisted video does not appear in YouTube's own search results and is
  reachable only through the link — that is, through your page.

Use **Insert a YouTube video** for that.

### A file too large to upload

If the browser cannot manage it, whoever runs the server can put the file on
directly — see [[Server Commands]]. It then simply appears in your media
library like anything else.

---

**Next:** [[Downloads and Levels]] · [[Site Settings and Language]] · [[Server Commands]]
