# SCAR-015 — Every check passes on an output that is missing its main content

**Area:** Verification / Acceptance
**Severity:** High — the whole export "worked" (zero compile errors, PDF header, images, page size, all automated tests and all manual M3 steps green) while the PDF contained no text at all

---

## The Wound

M3 (US-008, US-007) passed. Afterwards the tester added that the PDF had no
visible text; he had not reported it because the check did not say text was
expected. The cause was simple: the plugin ships no fonts and the export passed
an empty font list, and the compiler does not warn about that (spike S4:
unknown families and missing glyphs are silent). The images were in the PDF, so
the output looked plausible at a glance.

## The Trap

Success was defined by the absence of errors and by the presence of
containers (file exists, `%PDF-` header, size above 1000 bytes, page size),
never by the presence of the content the reader is there for. The same
blind spot sat in the automated test, the acceptance criterion
("zero compile errors in 30 s") and the manual check (the list of what to
see did not include the text). A tester who reports only what the list asks
for does not report what the list forgot, and a test cannot see what it
does not assert. The known state ("the font list is empty until US-010") was
noted in the code but never connected to a statement of what the user then
gets.

## The Circuit Breaker

`!Prove-the-Content` — if a green end-to-end check only proves that a container exists or no error was raised, hold acceptance until the expected content has been observed.

## The Permanent Reflex

- An end-to-end acceptance criterion names the content that must be in the
  output, not only that producing it did not fail: for a PDF, the text of a
  known sentence, the fonts that are embedded, the number of images. "No
  errors" is a necessary condition and never the definition of done.
- Keep a guard test that shows the blank result (compile without fonts:
  the PDF names no font) beside the test that shows the real one, so the
  difference is visible and measured with the real consumer (compare SCAR-008).
- Manual checks end every procedure with an open question: "Is anything
  missing, odd or ugly that this list did not ask about? Report it even if it
  seems unrelated", and list what a correct result looks like (what is
  readable on page 1, which images, which fonts), not only what must not
  fail.
- A known gap that makes the output visibly incomplete (no fonts, no cover)
  is stated in the check and in the handover as a known limitation, or it is
  closed before the handover. Never leave it for the tester to find.
- A replacement is compared with what it replaces by structure (each
  embed's content, element counts per kind), not only by a sample of text.
  Example (2026-10-30, webpage-export US-002): a check of each note's first words passed a
  renderer that emptied 4 embeds and dropped 1 457 heading arrows; a
  per-page structure comparison found them.
- Content placed in a container that cannot break (a grid cell, a box, a
  fixed-height frame, a non-breaking block) is tested with more than the
  container can hold, and the test checks that every word of the source
  reaches the output or that a warning names the loss: a layout engine may
  cut the overflow at the page foot without any message. Example
  (2026-11-08, Obsidian2Typst #139): in 0.12.0 the first paragraph beside
  an entry's statblock sat in a non-breaking grid; a paragraph taller than
  the page lost its end, silently, in 3 of 400 generated entries. Every
  example and test had used paragraphs that fit; a letter-by-letter
  comparison of source and PDF in a spike found it.
- A manual check whose steps write files says, per step, which file it writes and its expected size (or lines),
  and the developer compares the disk with that list before recording the check as passed. A run reported as
  passing can still have skipped or repeated a step; the files show it. Example (2026-11-16, Game Card Creator
  M09 and M10): after both runs were reported as "all tests pass", the disk showed that two steps had left no
  file (M09) and that a later run had replaced step 11's PDF with one made with the switches off (M10, identified
  by its bytes against a rehearsal); the author confirmed the missing step afterwards.
  When the output is deterministic, a rewrite gives the same bytes: compare the modification times too (taken
  before the run), not only the checksums. Example (2026-11-17, Game Card Creator US-013 M12 re-check, R7): the
  run reported as passing had not been made; the PDF still had the time of an earlier step; asked, the author
  ran it, and the file's time changed while its bytes stayed equal.
- Every route that produces the output (export, preview, a publish command)
  is checked on what it renders, not on the request it sends. At story
  review, list for each route how many compile passes it runs; a feature
  that needs passes (balancing, keep rules, fitting) names what the route
  with fewer passes shows, and that route gets a test on its rendered
  pages. Example (2026-12-15, RPG Publisher US-018 #63): the preview's
  tests checked the Typst it sent and were green before any code; the
  preview compiles once while the export balances two-column sections in
  up to four compiles, and a single compile let a section overflow into
  the text after it in 19 of 24 test books.
- A fix that moves content on a page is checked on what it moved the content
  into, not only on the content it was made for. Each end-to-end test of such
  a fix also asserts that no text lies on other text and that nothing new
  leaves the page, read from the finished output, with the layout before the
  fix as the control. The rendered pages of the test inputs are looked at
  before the ticket is done. A fix that can make a page unreadable needs a
  test inside the product that falls back to the layout before it. Example
  (2026-12-24, RPG Publisher #117, found at #119): a page break kept a box
  and its introduction together after column balancing had fixed the height
  of the column section; the section then ran over the text below it. The
  tests asked whether the kept text stood together or was warned about, and
  were green, also on a book whose page had text over text; the manual check
  passed on other books. In 55 books with such a box, 11 had unreadable lines
  after the fix and none before it. One rendered page showed it. The export
  now tests every column section before it accepts the new layout.
- Applies next to: previews, cover pages, headers and footers, fonts per role,
  anything that is judged by looking at it.
