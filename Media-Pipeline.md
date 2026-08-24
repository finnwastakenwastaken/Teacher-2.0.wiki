# Media pipeline

Storage, chunked upload, image optimisation, and gated serving through nginx.

This is the part of the application with the most invariants attached to it:
every uploaded byte lives on a private disk, one class decides who may read it,
and a second one hands the path to nginx. See [[Architecture]] for how access
control reaches a decision, and [[Server Security]] for the operator-facing
version of the same rules.

---

## Media: storage, upload, serving

Two libraries — `images` (alt text required) and `media_files`
(`document` | `video`). Both are addressed publicly **by ULID, never by id**,
so the library cannot be enumerated.

### Upload

`App\Services\MediaLibrary` owns the flow. The **server** picks the chunk size,
the storage path (ULID + extension derived from the *resolved* MIME) and the
final type; the owner's filename is kept only as a display label and as the
download name. Type resolution prefers content sniffing and falls back to the
filename when sniffing is ambiguous (a `.docx` really is a zip) — the uploader
is the trusted site owner, so ambiguity resolves in favour of intent.

Chunks are ~20 MB because **Cloudflare Free/Pro rejects request bodies over
100 MB**. Raising PHP or nginx limits does not help.

`ingest()` registers a file already on disk and is shared by the chunked upload
(which has just assembled one) and by `media:import`.

### Images: conversion and compression

`App\Services\ImageOptimiser` runs inside `ingest()`, so both entry points get
it. **Every raster image becomes WebP.** The first reason is not size: a photo
off any recent iPhone is HEIC, which no browser renders, so storing it as it
arrived produces a broken image on the public page and nothing in the admin
screen would say so.

This needs ImageMagick's coders, which are separate Alpine packages —
`imagemagick-heic` and `imagemagick-webp` in the Dockerfile, plus the `imagick`
extension. GD cannot read HEIC at all. `ImageOptimisationTest` carries a
tripwire asserting both formats are registered.

The rules, in order:

1. SVG passes through — it is vector, and rasterising would be a downgrade.
2. An animated GIF passes through — flattening it to one frame destroys it
   silently, the worst way for a conversion to fail.
3. EXIF orientation is **applied and then** metadata stripped. A phone records
   orientation rather than rotating pixels, so stripping first puts every
   portrait photo on its side. Losing the rest is a privacy gain the site wants
   anyway: phone photos carry GPS coordinates.
4. The long edge is capped at `media.images.max_dimension`; nothing is enlarged.
5. Quality steps down from `quality` toward `min_quality` until the file is
   under `media.images.max_bytes`, then the dimension cap tightens and quality
   resets — ten points of WebP quality is far less visible than 40% of the
   pixels.
6. A re-encode that comes out **larger** is discarded and the original kept: a
   small PNG of flat colour grows as WebP.

Failure is judged by what a browser can do with the original. A JPEG that will
not re-encode is still a good JPEG and is kept; a HEIC that will not decode is
useless to every visitor, so the upload is refused. Nothing that can never be
displayed is ever stored.

`original_filename` has its extension corrected (`foto.HEIC` → `foto.webp`) —
it is the name a download saves under.

**`php artisan media:optimise`** reaches what ingest cannot: images that were
already in the library. It reports and writes nothing without `--force`, and
keeps each ULID, because that is what every embed, download and banner points
at — only the stored path's extension and the recorded MIME move.

### Uploading from the page editor

`components/admin/media-uploader.tsx` is the one upload client, used on the
media screen, in the downloads section of the page editor and inside the two
embed pickers. Two props carry the difference:

- `onUploaded(record)` — called per finished file and **awaited** before the
  next one starts. Providing it also suppresses the `router.reload()` the media
  screen relies on: a reload in the editor would throw away an unsaved body.
  The await is not cosmetic. Linking is an Inertia visit, and Inertia cancels
  the visit in flight when a new one starts, so parallel links would silently
  drop all but the last file.
- `compact` — the one-row drop zone, for use inside a section or a dialog.

`UploadController::complete()` answers with everything needed to use the file
without a reload: `type` (`image` | `file`), the numeric `id`, the ULID and the
display fields, keyed to match what `PageController::edit` already sends. The
type comes from sniffing the assembled bytes, so **the client only finds out
here** — an image uploaded in the downloads section says so rather than
failing. The numeric id is not a break with "address media by ULID": this
endpoint is behind `auth`, attaching a download is a relational write keyed on
it, and public routes still resolve media by ULID only.

Where an upload lands:

| From | Result |
|---|---|
| Media screen | Library only. |
| Downloads section | Library **and** attached to this page, with the levels ticked above the drop zone. |
| File picker | Library **and** inserted into the body at the cursor. |
| Image picker | Library, and ticked in the selection — the gallery is a batch, so nothing is inserted until *Invoegen*. |

A download attached without a `sort_order` joins the end of the page's list
(`StorePageDownloadRequest`). A batch of uploads attaches faster than the
editor's copy of the list refreshes, so the client cannot count; the server is
the only one that sees them in sequence.

The editor's media library can now grow while the editor is open, which the
extension options were not built for: `useEditor` builds the extension list
once and the node views keep whatever object they were handed, so replacing it
would mean recreating the editor and losing the caret and undo history.
`GrowingEditorLibrary` (in `components/editor/media-library.ts`) is that one
object — the node views hold it for the editor's life while its arrays are
swapped, and a parallel React state copy re-renders the picker dialogs.

### Picking: three endpoints, none of them a library

No screen receives the media library any more. Each picker is handed only what
the thing being edited already points at, and searches for the rest:

| Endpoint | Addresses by | Feeds |
|---|---|---|
| `GET /admin/media/search/images` | ULID | the editor's image picker |
| `GET /admin/media/search/files` | ULID (+ an `exclude` id list) | the file picker and the downloads dialog |
| `GET /admin/media/search/image-options` | numeric id | the page banner and the three branding pickers |

All three live on `Admin\MediaSearchController`, behind `auth`, capped at 50
rows, matching with `ILIKE` on filename and — for images — alt text. This is
metadata, never bytes: `MediaAccess` gains no caller.

The last row is a separate endpoint rather than an extra field on the first,
and that separation is the point. The editor writes a ULID into a document; a
banner and the branding settings write a foreign key. Handing the editor's
picker an id it does not need is how that distinction quietly stops being
true. `Image::toPickerOption()` is the single definition of the id-addressed
shape, because three controllers send it and the search endpoint has to match.

Every `q` and the `exclude` list are `nullable`, which is load-bearing: a
picker fetches once when its dialog opens, before anything is typed, so the
browser sends `?q=` and `ConvertEmptyStringsToNull` makes that null.
`['sometimes', 'string']` then refuses it — `sometimes` does not help, the key
is present and only its value is empty — and the dialog draws an empty grid
with no explanation until a character is typed.

### Serving

Deciding and streaming are deliberately separate:

- `App\Support\MediaAccess` **decides**. Single decision point, fail-closed.
- `App\Support\MediaStream` **emits** an `X-Accel-Redirect` into the `internal`
  `/__media/` location, which nginx streams with native Range support.

Two routes stream media — `MediaController` (by ULID) and `DownloadController`
(a page's download, which also keeps the tally). Both authorise through
`MediaAccess` first. The invariant is that single decision, not any one
controller being the only door: a third caller is fine, a second copy of the
streaming code is not.

`MediaStream` refuses any stored path outside the two library directories — the
nginx alias points at the private disk root, so a bad `path` column would
otherwise be served verbatim.

`MEDIA_X_ACCEL=false` makes PHP stream instead. That exists for the test suite
and `artisan serve` only. **Authorisation runs before that branch**, so the two
paths cannot disagree.

The private disk sets explicit `permissions` in `config/filesystems.php` so
nginx — a different user, read-only mount — can read what PHP-FPM wrote. Chunk
staging is chmodded back to `0700`; nginx has no business reading
half-assembled uploads.

`'serve' => false` on the `local` disk must stay false. `serve => true`
registers framework GET/PUT routes at `/storage/{path}` that read and write
that disk behind nothing but a signed URL, and would make
`Storage::temporaryUrl()` mint shareable links that skip `MediaAccess`
entirely. `MediaAccessTest` asserts both routes stay absent.

---

**Related:** [[Architecture]] · [[Server Security]] · [[Testing]]
