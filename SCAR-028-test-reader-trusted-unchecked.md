# SCAR-028 — A test reader is trusted without a check of its own

**Area:** Verification / Test tooling
**Severity:** Medium — paragraphs vanished from what the tests read; one earlier symptom was explained away and the defect stayed for weeks

---

## The Wound

The tests read the text of a PDF with a small reader of their own. Some
paragraphs were missing from what it returned, although the PDF showed them.
The first time it was seen, the loss was explained by the page ("text is
missing on pages that carry an image") and the tests were moved to another
way of reading. The second time a marker paragraph vanished from a page with
no image. The reader ended a literal string at the first `)`, but the format
allows balanced, unescaped parentheses inside a string, and the compiler
writes some glyph runs that way.

In Obsidian2Typst: US-028 spike and US-026 G2 (2026-10-28). `readPdfPages`
lost the text after a run such as `(\000(\000\006\000)\000*)`; replaced by a
tokenizer that counts nesting; all other integration tests stayed green.

## The Trap

A reader written for the tests is a dependency like any other, but it was
treated as an instrument that cannot be wrong. Its pattern was written from
the strings seen at the time, not from the syntax the format allows, and a
reading that came back short was explained by the input instead of checked
against the reader.

## The Circuit Breaker

`!Check-the-Reader` — if a test reader reports less than the source contains, stop attributing the result to the input and challenge the reader with a known case.

## The Permanent Reflex

- When a reader returns less than the source holds, check the reader first:
  read a known input with the same feature (here a page that shows the text)
  and compare, before any explanation of the input is written down.
  The reader's definition of the defect is checked against the defect as the
  user sees it. Example (2026-12-23, RPG Publisher #116): the empty-page
  reader also required an empty running header, but the empty page in the
  owner's book kept its header and folio; ~4,200 test exports reported no
  empty page partly because of the reader.
- A reader of a file format is written from the format's syntax rules (nesting,
  escapes, alternative forms such as hex strings) and gets a test per rule,
  not only for the strings seen so far.
- An explanation that a reader "cannot see" some part of the output is marked
  unverified (SCAR-024) until a test of the reader shows it.
- An instrument placed into the output to measure it (position marks,
  debug labels, metadata) can change what it measures. Before its numbers
  are used, compare one value it reports with the same value from the
  output without it. Example (2026-11-10, Obsidian2Typst #157): Typst marks
  written `[#metadata(x) <kp>]` put a space (about 1 mm) into every measured
  item; the gaps and "before" counts offered to the user and written into
  the story were too high, found only when the code's own fact disagreed.
- A data or config file that ships is loaded by a test (through the
  reader the product uses) before its first real use. Example (2026-12-09,
  a companion tool): a shipped TOML data file with a non-ASCII bare key
  failed on its first real use; no test had loaded the shipped file.
- Applies next to: PDF, YAML, CSS and source-text readers in tests, log
  parsers, any helper that turns output into data for an assertion.
