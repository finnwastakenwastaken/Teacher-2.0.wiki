# Search

At the top of the public site is a search field, at `/zoeken`. That address
stays in Dutch, like the rest of the visitor-facing site's technical paths,
whichever interface language is showing.

It searches the **title, description and text** of pages. Inflections count, so
*worksheets* also finds *worksheet* — in the language you chose under
**Settings**, see [[Site Settings and Language]].

You can quote a phrase (`"the golden age"`) and exclude a word with a minus
sign (`worksheet -answers`).

**Hidden pages never appear in the results.** Protected pages appear only for
someone who has already entered the password — a title and a snippet would leak
exactly what the password withholds.

---

## Being found by Google

The site hands search engines a list of its pages at `/sitemap.xml`. You never
have to configure or update it: it is rebuilt from whatever is on the site each
time it is requested.

What it does **not** contain matters as much:

- hidden topics and pages, and everything underneath them;
- anything with a password, including pages inside a protected branch.

That holds even when **you** request the list while signed in. You see exactly
what any visitor gets — otherwise your own overview would give you a false
picture of what is out there.

To keep something out of Google, set the topic hidden or put a password on it.
There is deliberately no separate "invisible to search engines" switch: that
would be a third way to hide something alongside the two that already exist.

---

## If search stops finding things

Almost always this means the stored index and the content-language setting have
drifted apart — after restoring a backup taken under a different one, for
example. Changing the setting in the admin panel rebuilds the index for you;
otherwise it is one command on the server, in [[Troubleshooting]].

---

**Next:** [[Site Settings and Language]] · [[Class Passwords]] · [[Topics and Pages]]
