---
name: obsidian-search-vault
description: Search the Obsidian Zettelkasten vault using qmd hybrid search (BM25 + vector + LLM re-ranking). Use when the user wants to find notes, quotes, people, books, literature notes, permanent notes, or any content in their personal knowledge base.
allowed-tools: Bash(qmd*)
---

# Search Vault

Search the user's Obsidian Zettelkasten using `qmd`. The user's query is passed as arguments to `/obsidian-search-vault`.

## Argument parsing

The argument string may contain:

- A query (required): any free-form text
- `-c <collection>`: restrict search to a collection; repeat the flag for several
  (`-c notes -c references`). A comma-separated list is **not** supported and fails with
  `Collection not found: notes,references`.
- `--full`: fetch and display the full content of the top result
- `-n <num>`: number of results (default: 5)
- `--bm25`: use fast keyword-only search instead of hybrid
- `--vector`: use pure vector search instead of hybrid

If no arguments are provided, ask the user what they want to search for.

## Collections

The vault is indexed one collection per top-level folder (restructure 2027: flat folders). Sizes
are indicative, not exact.

| Name         | Folder       | Contents                                                                                        | Files |
| ------------ | ------------ | ----------------------------------------------------------------------------------------------- | ----: |
| `notes`      | `Notes`      | Own writing: evergreen notes, MOCs, literature notes, posts, former areas/projects/archives      |  4860 |
| `references` | `References` | External things, one note each: quotes (most of it), people, books, shows, movies, podcasts, lyrics, prompts, companies, products, places |  2490 |
| `daily`      | `Daily`      | Daily journal entries (`YYYY-MM-DD`) and weekly/monthly/yearly notes                             |   390 |
| `categories` | `Categories` | One overview note per category, each embedding its base; little text of its own                  |    25 |
| `clippings`  | `Clippings`  | Articles clipped from the web and kept verbatim                                                   |     1 |

Not indexed, so never searchable: `Meta/` (scripts, the tag registry), `Templates/`,
`Attachments/` and the root files (`ME.md`, `PLAN.md`, …). Read those with `Read` when you need
them.

**Kinds live in `categories`, not in collections.** `References/` is flat, so there is no
`quotes`, `people` or `books` collection any more. qmd's `--filter` cannot select them either:
it only reads a `qmd: metadata:` frontmatter block, which the vault does not use. To find one
kind, search `-c references` (adding the kind helps, e.g. `Podcaster`, `Buch`, `Zitat`) and keep
only the hits whose `categories` line matches (`[[People]]`, `[[Quotes]]`, `[[Books]]`,
`[[Shows]]`, …) — check it with `qmd get` when the snippet doesn't show it. Literature notes and
posts are in `notes` (`categories` `[[Literature notes]]`, `[[Posts]]`).

Because quotes are most of `references`, an unscoped search tends to return quotes. When the user
is after ideas rather than aphorisms, scope with `-c notes`.

## Steps

1. Parse the query and flags from the user's arguments
2. Choose the right command (default: `qmd query` for hybrid search)
3. Run the search and display results clearly
4. If `--full` is specified, or the user asks to open/read a note, fetch it with `qmd get <docid>`
5. If results are poor, suggest alternative collections or rephrase

## Commands

```bash
# Hybrid search — query expansion + BM25 + vector + LLM re-ranking (best quality)
qmd query "<query>"
qmd query "<query>" -c <collection>
qmd query "<query>" -n 10

# Fast BM25 keyword search (instant, no models)
qmd search "<query>"
qmd search "<query>" -c <collection>

# Pure vector similarity search
qmd vsearch "<query>"

# Several collections at once — repeat -c, never comma-separate
qmd query "<query>" -c notes -c references

# Fetch full note content
qmd get "qmd://references/Atlas Shrugged.md"   # quote it — most titles contain spaces
qmd get '#6e813e'                              # or by the docid shown in results

# List files in a collection
qmd ls references

# What the index currently holds
qmd collection list
```

## Output format

Present results as a clear numbered list:

- **Title** with score badge
- Collection name
- Relevant excerpt from the note
- `qmd get` path for reference

After showing results, offer to:

- Fetch the full content of any result
- Search a specific collection
- Try a different query

## When a collection is missing

If a search fails with `Collection not found`, the index predates the flat folders. Check with
`qmd collection list`:

- The old per-folder set (`permanent`, `quotes`, `people`, … pointing at `04 Permanent`,
  `03 Resources/…`) or a single `zettelkasten` collection: the machine has not been switched yet.
- Tell the user, and search **without `-c`** for this run. The old collections still cover the
  notes they indexed, but miss everything moved or created since.
- Do not re-register collections yourself — indexing is expensive and the owner runs it. The
  switch is `~/vault-restructure-2027/qmd/SWITCH.md`. The collection table lives in
  `~/Code/personal/obsidian/hoshikage/hoshikage.config.json`; once it lists the five collections,
  `pnpm qmd:setup --global --update` in that project registers them.
