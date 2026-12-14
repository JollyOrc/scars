# SCAR-027 — A replacement is specified from the thing it replaces, not from what its users rely on

**Area:** Requirements
**Severity:** Medium — found twice after the story was Ready: once before the tickets (nine test files), once while rewriting the manual checks

---

## The Wound

A test fixture was to be replaced by a generated one. The story specified the
replacement from the old fixture's own structure: a census of its elements
and their counts. The users of the fixture relied on more than that. Nine test
files asserted facts the census did not hold (how links resolve, how often
titles repeat, how many links get a page number), and the manual checks
needed a cover that fits the page and a hand-made note that lay inside the
old fixture's folder.

In Obsidian2Typst: US-024. G3 found the test facts and the story gained AC-2c
before the tickets; TICKET-073 found the cover and the note while rewriting
the manual checks, and the generator and the scratch vault were changed.

## The Trap

The replacement was described by what the old thing is, not by what each
user of it asserts or assumes. The users were known (they were counted for
the migration), but what each one relies on was not listed when the
acceptance criteria were written.

## The Circuit Breaker

`!Map-the-Consumers` — if replacement criteria describe the old artefact before anyone has listed what its consumers rely on, hold the criteria until the dependencies are mapped.

## The Permanent Reflex

- Before the acceptance criteria of a replacement are written, list every user
  of the thing being replaced — automated tests, manual checks, docs, scripts
  — and for each what it asserts or assumes (numbers, names, shapes, places).
- Each assumption becomes an acceptance criterion of the replacement, or is
  named as one that the replacement drops, with the user that must change.
- The users of a replaced path include test spies and wrappers: a test that
  wraps one method of a real object and copies the rest
  (`{...real, compile: spy}`) is bypassed by any new method the object gains. When a new
  path is added beside an old one, search the tests for wrappers of that
  object and let each watch the new path too. Example (2026-12-03,
  Obsidian2Typst #207): the export moved from `compile` to a compile
  session; a spreads test wrapped `compile` only, the session came along
  unwrapped, and 4 tests failed with "no PDF was written".
- A test that pins generated text verbatim is a user of that text: list it
  wherever the text is named, and change it with the text. Example
  (2026-12-03, Obsidian2Typst US-047 #208): the ticket for the fit warnings
  wrongly listed the US-028 AC-17 line test as unchanged although it pins the
  warning text verbatim; found at the code step and amended there.
- When a rule behind a warning changes, its users are the tests of the
  warning *and* of the data that drives it: search for the warning code and
  for the field it is computed from (e.g. `skippedFrom` behind
  `HEADING_LEVEL_SKIPPED`). Example (2026-12-04, Obsidian2Typst US-050 #219):
  the reader list was grepped for the warning code only; an index test that
  asserted the field for a heading after a quote was found red at the code
  step and changed there.
- Old code that gains a new entry beside its old ones has users that read
  its *source as text*: tests that find a function by its signature line,
  check every literal against a string table, check the order of calls in
  a file, or cap a file's length. Before editing such a file, search the
  tests for its file name and read each text check; fit the change to the
  check (signature on one line, text into the table, new methods after the
  ones the check looks for, pure code where the check does not scan), never
  the check to the change. A changed return type is the same: search for
  tests that compare the result whole. Example (2026-12-10, RPG Publisher
  #6): publish entries added to the three merged parts broke four text
  checks at the first gate (a `compileVault` body moved out of its
  signature's reach, two reason texts outside the string tables, a new
  `exportStarted` call ahead of the one checked) and one more later (a
  Typst literal in Book's plugin folder); a result field for Book's export
  was dropped before the gate because 64 tests compare that result whole.
- The users of a public API include the user's own scripts and notes, not
  only other plugins: before an API is dropped, renamed or moved, search the
  user's vault for `.js` files and code blocks (`dataviewjs`, `js`) that call
  it, and let each one be a user in the list above. Example (2026-12-10,
  RPG Publisher #7): US-001 AC-8 dropped Book's public API because "no other
  plugin uses it"; three Dataview views in the owner's vault call it. Found
  at the ticket's gate; the API was kept under the merged plugin's id, and
  manual check M3 ran a view like the owner's against it.
- The users of an artefact include the guards set on it, not only the code
  that calls it: size limits written into an earlier story, tests that pin a
  library's exact output, release checks. Before the replacement is
  specified, search the stories and tests for the artefact's name and size
  and let each guard be a user. Example (2026-12-12, RPG Publisher US-009):
  the switch from `node:zlib` to fflate missed US-002's size limit on
  `main.js` and the codec test that pinned `node:zlib`'s bytes; both were
  amended in the ticket on the owner's word (the test to its criterion,
  "standard gzip").
- Applies next to: fixtures, test vaults, settings files, file formats,
  libraries, APIs and any component that is swapped for another, generated
  texts that tests pin verbatim, source files that tests read as text.
