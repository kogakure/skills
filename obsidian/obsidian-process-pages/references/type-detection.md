# Category detection

Classify into the 2027 categories (the names below are the classification; the `categories`
value and template for each are in `references/templates.md`). Never write the result into
`type` — since Step 17 `type` only holds a sub-kind.

The overwhelming majority of `pages/` notes are **Note** or **Quote** — check those first.
Only fall through to the resource types below when the note is clearly *about* that kind
of resource (a dedicated record), not merely mentioning one in passing.

## Note vs Quote (the hot path)

Classify as **Quote** when any of these hold:

- The title matches the pattern `Author Name - Statement...` (a person's name, a space-hyphen-space,
  then a claim/quote).
- The note already carries the `Zitat` tag (such a note becomes a Quote,
  `categories: [[Quotes]]`).
- The body's main content is a `>` blockquote of someone else's words, presented as the point
  of the note (not illustrative).

Otherwise classify as **Note** — including when the body *contains* a blockquote but:

- It's a callout (`> [!SUMMARY]`, `> [!EXAMPLE]`, `> [!INFO]`, etc.) — callouts are not quotes.
- It's a joke/dialogue snippet illustrating a concept (e.g. a SpongeBob exchange demonstrating
  "Anecdotal Evidence") rather than a citation of a real external source.
- It's a definitional/atomic note, a list, an index/MOC, or reference material (e.g. ARIA
  attribute list) — even if tagged with a topic like `Buch` for "this note is about a book I read."

**Book-tagged study notes are a trap**: a note titled "Animal Farm" with tag `Buch` that
contains a bulleted analysis is a **Note** (a permanent note *about* the book), not a
**Book** resource record. Only classify as a Book (`categories: [[Books]]`) when the note itself is the book's
resource record (has/should have book metadata: author, published year, pages, genre) —
this essentially never happens in `pages/`, since Book records live in `References/`.
When genuinely unsure whether a note is a study-note-about-X vs a resource-record-for-X → `❓`.

## Other resource types (rare in `pages/`, check only if Note/Quote clearly don't fit)

- **Person / Movie / Show / Podcast / Country / City / Place / Company / Product /
  Lyrics / Prompt** (a trip has no template yet → `❓`): the note's *entire subject* is that single resource, and its content
  matches the resource's template fields (e.g. a Person note listing birthday, nationality;
  a Company note listing address/opening hours). A passing mention or wikilink to a person
  inside a Note does not make the Note a Person record.
- **Literature Note**: a structured note with `## Zusammenfassung` / `## Notizen` sections
  synthesizing a source, when it exists.

## MOC / index notes → always `❓`

If a note's body is essentially a list of `[[wikilinks]]` or `[text](url)` links with little
or no original prose (a hub/index), don't guess a category — tag `❓` and skip. These need manual
judgment on whether they should become a MOC (tag `MOC`, in `Notes/`) or be merged elsewhere.

## When to mark `UNSURE` (→ `❓` + skip)

- Can't tell Note vs Quote from title/tags/body shape.
- Content looks like a resource but is missing the defining metadata for its category.
- The note is an index/MOC/structural hub.
- Any genuine coin-flip — prefer `❓` over guessing. False negatives (skipping a note that
  could have been processed) are cheap; false positives (wrongly reclassifying/moving) are not.
