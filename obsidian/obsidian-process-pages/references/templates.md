# Templates & destination folders

Source of truth: `Templates/Archive/` in the vault. Only `Daily Template.md` uses
Templater syntax — every template below has **static** frontmatter. Field order matters:
rebuild frontmatter in exactly this order, keeping any extra pre-existing fields (aliases,
tags, related, urls values) but dropping fields not in the template.

Always: preserve `created` verbatim as found. Set `updated` to now (`YYYY-MM-DDTHH:MM`).

## Note → `Notes/`

```
type, created, updated, aliases, tags, urls, related, authors, sources, year, reference
```

## Quote → `References/`

```
type, created, updated, aliases, tags (- Zitat), urls, related, authors, publication,
sources, published, language, position, year, reference
```

## Book → `References/`

```
type, created, updated, aliases, tags (- Buch), photo, urls, published, authors,
genres, rating, pages, reference
```

## Movie → `References/`

```
type, created, updated, aliases, reference, tags (- Film), photo, urls, year,
directors, actors, genres, rating, IMDb rating
```

## TV Show → `References/`

```
type, created, updated, aliases, reference, tags (- TV-Show), urls, related, photo,
directors, actors, genres, rating, IMDb rating, network, started, ended, seasons, episodes
```

## Person → `References/`

```
type, created, updated, aliases, tags, photo, urls, related, birthday, death,
location, quotes, books, articles, podcasts, videos
```

## Podcast → `References/`

```
type, created, updated, aliases, reference, tags, photo, urls, hosts, guests,
genres, language, rating, status, started, ended, episodes
```

## Country → `References/`

```
type, created, updated, aliases, tags (- Land), urls, related, capital, continent,
language, currency, photo, visited, rating, cities
```

## City → `References/`

```
type, created, updated, aliases, tags (- Stadt), urls, related, country, region,
language, photo, visited, rating
```

## Place → `References/`

```
type, created, updated, aliases, tags (- Ort), urls, related, visited, photo,
city, country, category, address, location, rating
```

## Company → `References/`

```
type, created, updated, aliases, tags, urls, related, photo, category, rating,
visited, place, address, zip, city, location, telephone, email
```

## Product → `References/`

```
type, created, updated, aliases, tags, photo, urls, related, manufacturer, product,
date of acquisition, abolition date, price, rating
```

## Lyrics → `References/`

```
type, created, updated, aliases, tags (- Lyrics), urls, related, authors, album,
year, language, song, reference
```

## Prompt → `References/`

```
type, created, updated, aliases, tags (- Prompt), urls, related, authors, sources,
model, version, purpose, use case
```

## Trip → `References/`

```
type, created, updated, aliases, tags (- Reise), urls, related, photo, startdate,
enddate, country, cities, places, companions, rating
```

## Literature Note → `Notes/`

```
type, created, updated, aliases, tags, urls, related, authors, publication,
sources, reference, completed
```

Body starts with `## Zusammenfassung` and `## Notizen` headers if not already present —
but do not fabricate content, only keep what exists.

## Field-value conventions

- `authors`: list of `[[Wikilink]]`.
- `sources`: plain string (list), never a wikilink — strip `[[...]]` brackets if present.
- `publication`: `[[Wikilink]]` (Quote / Literature Note only).
- `urls`: list of bare URLs (no angle brackets).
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
