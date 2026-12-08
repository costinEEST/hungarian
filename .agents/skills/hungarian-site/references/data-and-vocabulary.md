## Preserve repository data relationships

- `cuvinte-maghiare-cu-mai-multe-sensuri.md` is the maintained source for its
  HTML viewer. Keep its parser, displayed total, alphabetical groups, reading
  view, and error state synchronized; do not duplicate its vocabulary rows in
  HTML.
- `orase-romanesti-cu-nume-maghiare.md` is the single maintained source for its
  HTML viewer. Keep its narrative, explanatory tables, 143-row city table,
  county groups, and Hungarian reading view synchronized; do not restore a
  separate guide source or duplicate those sections in HTML.
- When adding or removing a lesson page, update its `index.html` card and
  section count plus the JSON-LD `numberOfItems`, positions, names, and
  canonical URLs.
- Keep resource cards on `index.html` free of badges. Put useful details such
  as level, cost, and audio availability in the description when the title
  or section does not already convey them.
- Keep `Constantin Câmpean` as the author in HTML metadata and structured data.

## Reuse the shared lesson and deck modules

- Both city and chapter lessons load `assets/lesson.css` and `assets/lesson.js`.
  Reuse `assets/lesson-markdown.js` for explanatory Markdown and the shared
  Hungarian-only reading controls; do not copy inline renderers or styles.
- Every shared Markdown-backed lesson and flashcard page selects an explicit
  `data-deck` identifier.
  `assets/decks.js` defines its Markdown URL, table schema, lesson columns,
  grouping, and Hungarian reading text. Add content-specific differences there.
- `assets/markdown-source.js` validates the maintained plain-text pipe tables.
  All three decks expose `group`, `romanian`, `hungarian`, and `notes`; city rows
  also expose locative forms. Reject malformed or empty tables consistently.
  Derive runtime counts from parsed entries. Keep expected totals in validation
  checks rather than rejecting valid source edits with runtime fixed counts.

## Review new vocabulary sources

When English-language PDFs, glossaries, grammar guides, or pasted passages
inform Hungarian lesson content, also read
[interpreting-hungarian](../../interpreting-hungarian/SKILL.md). Use it for
linguistic adaptation and review while retaining Romanian explanations and
source Hungarian examples. English coding instructions alone do not trigger it.

Before publishing or generating a page from a newly added Markdown vocabulary
or phrase source:

- Parse every maintained entry and report the exact entry and section totals.
- Check for exact duplicates and likely duplicates after normalizing case,
  surrounding whitespace, punctuation, and Unicode composition. Review matches
  across sections as well as within one table. Do not remove repeated Hungarian
  forms automatically when they intentionally teach different meanings or
  contexts; identify them and explain why they are retained.
- Review every Hungarian-to-Romanian meaning for correctness, natural Romanian,
  and alignment with the specific Hungarian form or phrase. Also flag misleading
  omissions, ambiguous translations presented as universal, and obvious
  spelling or grammatical errors. Pronunciation review is separate unless the
  task includes it.
- Say clearly what is wrong before or while correcting it. Distinguish definite
  errors from context-dependent or stylistic suggestions, and summarize every
  source correction in the handoff.
- Recompute visible totals and metadata after corrections rather than trusting
  approximate counts in a heading.

Use dictionaries approved for this repository when verifying meanings. Record
newly approved dictionaries in the list below with their role or limitations;
do not silently treat an unapproved source as the repository standard. If no
approved dictionary covers an entry, still perform the linguistic review and
state that dictionary verification remains pending rather than claiming it was
completed.

Dictionary sources selected for the MCC verification task at the user's request:

- [Transindex / Adatbank Hungarian–Romanian dictionary](https://szotar.adatbank.ro/?szotar=huro): ordinary lexical senses and Romanian meanings; exact-word searches do not validate whole MCC descriptions.
- [Szótár.net](https://www.szotar.net/): publisher dictionary headwords and accessible free entries; never claim verification of subscription-only definitions that were not read.
- [MEK English–Hungarian word list](https://mek.oszk.hu/00000/00076/html/index.htm): auxiliary candidate senses only. Its 1998 introduction explicitly says the collection is not fully linguistically checked; do not use it alone for technical or medical equivalence.

The MCC-specific audit and remaining gaps are recorded in `docs/coduri-mcc-verificare.md`. Visa's manual supplies category context, not dictionary authority.
