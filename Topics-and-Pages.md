# Topics and pages

The structure of the site lives under **Content**. What you see there is the
whole tree.

---

## How deep it goes

- A **top-level topic** is a tile on the homepage — *History*, *Geography*,
  *French*.
- Under it hang **subtopics**, and under those one more layer:
  *Geography → Europe → The Alps*.
- **No deeper than three layers**, deliberately. Anything deeper becomes
  unfindable for a student on a phone.

The site assumes nothing about what you teach. The examples above are only
examples; the structure is yours.

A page may hang at **any** layer. You do not have to invent a subtopic you do
not need — a page directly under *Geography* is fine.

---

## Creating a topic

**+ New top-level topic**, or **+ Subtopic** on the topic it belongs under.

| Field | What it is |
|---|---|
| **Title** | What students see |
| **Slug** | The bit of the address — `europe` in `/geography/europe`. Suggested from the title. Lowercase and hyphens, no spaces |
| **Icon** | Pick one from the list. Search an English word: `book`, `star`, `map` |
| **Description** | A sentence or two, shown under the title on the tile |
| **Text** | Optional and longer: an introduction shown above the list of subtopics and pages |
| **Password** | See [[Class Passwords]] |
| **Hidden** | See below |

> **You cannot put files or videos in a topic's text.** Only on a page. That is
> not a quirk of the text box but of how the site releases files: a file becomes
> visible to students because a *page* points at it. Allowed here, you would see
> it and a student would get an error.

> **Changing the title does not change the address.** Links you have already
> shared keep working. If you do change the *slug*, the site remembers the old
> address and redirects visitors automatically — so those keep working too.

---

## Creating a page

**+ Page** on the topic it belongs under.

| Field | What it is |
|---|---|
| **Topic** | Where the page hangs. You can move it later |
| **Title**, **Slug**, **Icon**, **Description** | As for a topic |
| **Banner image** | A wide image above the title. Optional, from the media library |
| **Password** | See [[Class Passwords]] |
| **Hidden** | See below |

Click **Save**.

> A page has **three** parts you save separately: these settings, the content
> ([[Writing a Page]]) and the downloads ([[Downloads and Levels]]). Each has
> its own button. The downloads save immediately; the settings and the content
> only when you click theirs.

---

## Ordering

Every topic and page on **Content** has a handle (⠿). Drag it; the order saves
immediately, and it is exactly the order a student sees.

Prefer not to use a mouse? Tab to the handle, **space** to pick it up, **arrow
keys** to move, **space** to drop, **escape** to cancel.

Dragging only changes the order **within the same place**. A page stays under
the same topic — moving it elsewhere is a different operation, below.

---

## Moving

Edit the topic or page and choose a different parent. A whole branch moves with
its topic. If that would push the branch past three layers the site refuses and
nothing changes. Whatever you move lands at the end of its new list; drag it
into place from there.

---

## Copying a page

Every page on **Content** has a **Duplicate** button. Useful for "last year's
worksheet, but for this class": you get the text, the banner image, the
password and every download with its levels, and land in the copy's edit
screen.

Two things deliberately do not carry over:

- **The copy is hidden.** It says exactly what the original says, so publishing
  it immediately would show students two identical pages. Untick **Hidden**
  when you are done.
- **The download counter starts at zero.** That tally belongs to the original;
  last year's number on a new page is a figure that means nothing.

The copy gets `-copy` appended to its slug and lands at the end of the list.

---

## Hidden versus deleted

Every topic and page has a **Hidden** checkbox. A hidden item:

- does **not** appear in the menu, on the homepage or in search results;
- **can** still be opened normally through its direct link.

Use it for work in progress, or last year's material you do not want to throw
away. To genuinely restrict something, use a password — **hidden is not
secret**.

**Deleting is permanent**, and is refused as long as anything still hangs off
the item: a topic with subtopics or pages cannot be deleted, and the site tells
you what is still inside. One wrong click must never take out half a chapter.

---

**Next:** [[Writing a Page]] · [[Downloads and Levels]] · [[Class Passwords]]
