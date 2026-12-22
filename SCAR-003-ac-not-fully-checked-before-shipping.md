# SCAR-003 — Acceptance criteria not fully checked before shipping

**Area:** Process / Requirements
**Severity:** High — features shipped missing whole criterion classes

---

## The Wound

An acceptance criterion existed in the user story but was not implemented.
The implementation covered the primary function and most ACs, then shipped.
The missed AC was not caught until later because:

1. No checklist tied each AC to a test.
2. Tests were written alongside the code rather than against the full AC list.
3. There was no "every AC ticked before merge" gate.

In the Obsidian Vault Compiler: US-7.2 AC-10 required the heading tracker to skip re-counting
injected titles. This was missed in v0.8.0. It was only discovered during the
v0.10.0 session when the full test suite was audited.

## The Trap

ACs are often read at the start of implementation to understand scope, then
not revisited at the end. Developers naturally write tests for what they built,
not for what they were asked to build — so a missed implementation produces
no test and the gap is invisible until someone reads the spec again.

## The Circuit Breaker

`!Trace-Every-AC` — if an acceptance criterion lacks a meaningful test or has unchecked assertions, stop the implementation or release gate at the relevant phase until the gap is checked.

## The Permanent Reflex

- Before writing any code, read the complete AC list and create a test stub
  (even a failing `todo` test) for **each criterion**. An unticked AC is
  a blocked task, not a later concern.
- "It fails before the code" proves only the line where it fails. A test
  that stops at its first call to the missing function has checked none of
  the assertions after it, so a wrong expected value there stays hidden until
  the code exists. Derive every expected value from the story's example or
  the fixture, not from what the code is expected to return; when the code
  first passes, read each assertion against its criterion once more, and
  treat a failure at that point as "test or code?", not as a code bug.
  Example (2026-10-31, Vault Compiler US-4.10, #92): all 36 `todo` tests
  failed for the missing function; with the code, one failed because it
  expected three glows to remain after the labels group was removed, while
  one remains — the test was wrong, the code right.
- Before marking a task done or opening a PR, run through the AC list one more
  time and confirm each criterion has a passing test.
- A story is Done only when every part of every AC is delivered, or moved by
  name into a later story's own ACs. A status line or note that defers a part
  ("the registration comes with US-008 and US-015") is not a move: at the G1
  of each named story, check that its ACs now carry that part, and at G5 of
  the deferring story, list every deferred part with the AC that took it.
  Testing the pure body of a feature does not test that it is wired in: the
  entry point's call needs its own check (SCAR-031).
  Example (2026-12-03, Obsidian2Typst US-006 AC-2b, #202): the warnings note
  wrote `obsidian://obsidian2typst-goto` links from 0.1.0; the story was Done
  with "the handler registration … come[s] with US-008 and US-015", neither
  story named it, and the tested handler body was never registered. A click
  on a warning line did nothing for six weeks; found by the code review
  (WP-6), fixed in 0.19.1 (#203).
- Consider a lightweight table in the PR description: AC → test name → pass/fail.
  This takes two minutes and makes gaps immediately visible to a reviewer.
- Every prediction or measurement a gate produces (a page count, a
  layout run, a list of warnings) is read against every acceptance
  criterion before the report says the criterion holds, not only against
  the one it was made for. Example (2026-12-08, Obsidian2Typst 0.27.2): the
  G5 prediction for a book run already showed a leftover page break, an
  empty page, but it was not read against the criteria, and the report said
  "no empty page".
- A delegated agent's report lists every reading of the story it chose; each
  is checked against the story's own messages and examples before the work is
  accepted. A message that names a state means that state is allowed. Example
  (2026-12-17, RPG Publisher US-022 #90): the agent gave a glossary section
  without hand-written terms no entries, though the story's own warning told
  the author to add exactly such a section.
- At G2 every expected number, text or position that is not copied from the
  story's own example has a stated source in the test file or the G2 entry:
  a measurement of the old code or of a control run of the same fixture
  (feature off; the golden file of SCAR-027), never a formula or "index +
  1". A reader the test depends on is tried on a known input before its
  output is an expected value (SCAR-028). Every fixture that must contain
  the case under test asserts that precondition in its own `expect` (the
  count of pages, items or rows is greater than 0, named for the case),
  separately from the assertion about the feature, so a `> 0` cannot pass on
  an empty fixture. A test whose title and assertion disagree, or that reads
  a result from a stage that has not produced it yet (a warning before the
  compile), is a G2 defect, found by reading the test beside its criterion
  before the G2 entry is written.
- At G4 the tests that had to be corrected at code time are listed with old
  value, new value and cause, and counted by root cause, not by test; a
  cause that appears twice in one story is a gap in this reflex, to be
  reported at G5. Example (2026-12-22, RPG Publisher US-023 #109, #110): 22
  red tests, 8 causes; one cause (a warning read before the compile)
  accounted for 14 tests.
