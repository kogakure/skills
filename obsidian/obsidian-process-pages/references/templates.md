# Templates & destination folders

Source of truth: the current templates in the vault's `Templates/` folder (`Templates/<Name>
Template.md`, restructure 2027). **Never** use `Templates/Archive/`: those templates write the
old category values of `type` (`type: Note`, `type: Quote`, …), which the vault removed in
Step 17. Before the first note of a batch, read the frontmatter of each template you need,
because the owner edits them and this file only names them.

Always: preserve `created` verbatim as found. Set `updated` to now (`YYYY-MM-DDTHH:MM`).

## Category → template → folder

| Classified as   | `categories`                        | Template (`Templates/`)                                                  | Folder        |
| --------------- | ----------------------------------- | ------------------------------------------------------------------------ | ------------- |
| Note            | none (plain note)                   | `Note Template`                                                          | `Notes/`      |
| Quote           | `[[Quotes]]`                        | `Quote Template`                                                         | `References/` |
| Literature note | `[[Literature notes]]`              | `Literature Note Template`                                               | `Notes/`      |
| Book            | `[[Books]]`                         | `Book Template`                                                          | `References/` |
| Movie           | `[[Movies]]`                        | `Movie Template`                                                         | `References/` |
| Show (TV)       | `[[Shows]]`                         | `Show Template`                                                          | `References/` |
| Person          | `[[People]]`                        | `People Template` (or `Author`/`Actor`/`Director`/`Musician Template`)   | `References/` |
| Podcast         | `[[Podcasts]]`                      | `Podcast Template`                                                       | `References/` |
| Country         | `[[Places]]`, `type: [[Countries]]` | `Place Template`                                                         | `References/` |
| City            | `[[Places]]`, `type: [[Cities]]`    | `City Template`                                                          | `References/` |
| Place           | `[[Places]]`                        | `Place Template`                                                         | `References/` |
| Company         | `[[Companies]]`                     | `Company Template`                                                       | `References/` |
| Product         | `[[Products]]`                      | `Product Template`                                                       | `References/` |
| Lyrics          | `[[Lyrics]]`                        | `Lyrics Template`                                                        | `References/` |
| Prompt          | `[[Prompts]]`                       | `Prompt Template`                                                        | `References/` |

A trip, or any other kind without a template in `Templates/` → `❓` and skip.

## Field order

1. The template's keys, in the template's order (`categories` comes first in every template).
   Fill `categories` with the value from the table; a plain Note keeps `categories: []`.
2. Then, if the note already has a value for them or footnote parsing produced one, and the
   template has not placed them yet, in this order: `aliases`, `tags`, `url`, `related`,
   `author`, `source`, `publication`, `published`, `year`, `language`, `position`,
   `reference`, `topics`.
3. Drop every other field.

## `type` is only a sub-kind

Since Step 17, `type` holds a sub-kind link such as `[[Podcasters]]`, `[[Cities]]` or
`[[Countries]]`, never a category name. So:

- Remove an old category value (`Note`, `Quote`, `Book`, `Person`, `TV Show`, `Daily Note`, …)
  wherever you find it. Never write one.
- Write `type` only when the template has it: take the template's fixed value (e.g.
  `City Template` → `[[Cities]]`, `Author Template` → `[[Authors]]`), keep an existing
  sub-kind link, or leave it empty.

## Tags

Keep existing tags. Do not add the old kind tags (`Zitat`, `Buch`, `Film`, `TV-Show`, …): the
category carries the kind, and `Meta/Tag Registry.md` lists them under `## Keine Kategorien`,
which the AI never adds to a note.

## Literature note body

Body starts with `## Zusammenfassung` and `## Notizen` headers if not already present —
but do not fabricate content, only keep what exists.

## Field-value conventions

- `author`: list of `[[Wikilink]]`.
- `source`: plain string (list), never a wikilink — strip `[[...]]` brackets if present.
- `publication`: `[[Wikilink]]` (Quote / Literature Note only).
- `url`: list of bare URLs (no angle brackets).
- `reference`: list of footnote ids (e.g. `henderson2021bf`).
- `published`: `YYYY-MM-DD`, only when year+month+day are all known; otherwise omit the field.
- `year`: bare year number/string.

## Wikilinks with a colon in the display text

A bare `[[Text: With A Colon]]` is **invalid** Obsidian wikilink syntax — Obsidian (and
prettier's markdown formatter) parses everything before the first `:` as a namespace/page
prefix and silently drops or mangles the rest. This bites book/article titles extracted from
footnotes or attribution lines, e.g. a source titled `Mussolini: A New Life`.

Rule: never wrap extracted text containing a colon in bare `[[...]]`.

- If a note for that title already exists (or should exist) in the vault, use the alias
  form instead: `[[Actual Note Title|Mussolini: A New Life]]`.
- If no such note exists and creating one is out of scope (as it is for this skill — see the
  `--enrich` boundary), don't invent a wikilink at all. Write it as plain text, italicized to
  match the vault's citation convention: `_Mussolini: A New Life_`.

Always render-check any newly constructed wikilink before writing it: does the text between
`[[` and `]]` (ignoring an explicit `|alias`) contain a `:`? If yes, it needs one of the two
treatments above, not a bare double-bracket.
