# SCAR-019 — A configurable rule is specified and tested only at its default value

**Area:** Requirements / Verification
**Severity:** Medium — the rule was correct for the default and wrong for another allowed value; found only by a dry run before a manual check

---

## The Wound

A rule that reads a setting was decided and written for the setting's default
value, then generalised in words to every allowed value. All examples, all
tests and the first implementation used the default. A value the rule allows
but no example used behaved differently from what the author wanted.

In Obsidian2Typst: the running header of US-019 shows a chapter title for a
heading level `L` (default 2). The rule was decided for level 2 ("the last H2,
else the H1 title") and written as "the last level-`L` heading, else the last
level-`(L − 1)` heading". For `L = 3` the pages of a new `#` section showed a
`##` title from the previous section. The M8 dry run with a non-default preset
(`runningHeaderLevel: 3`) found it; the user decided "the last heading of
level at most `L`", which gives the same results for level 2.

## The Trap

The decision was asked and answered in terms of the default ("H2", "H1"), and
the generalisation to any value was written without an example of its own. A
default value hides the cases where the rule's levels or thresholds meet the
structure differently (here: level `L − 1` is no longer the top level when
`L` is 3).

## The Circuit Breaker

`!Leave-the-Default` — if a rule claims to work at configurable values but examples cover only the default, hold the criterion until the range and a non-default interior case are covered.

## The Permanent Reflex

- Every rule that reads a setting has one AC example at the default, one at
  each end of the allowed range, and one at a non-default value in the middle.
  For a level `1 to 6`, that is 1, 2 (default), 3 and 6.
- When a decision is asked in terms of the default ("the H2"), ask in the same
  question what it means for the other values, or write the generalisation as
  an open decision with an example, not as a silent rewording.
- Tests use at least one non-default value for every setting a rule reads, and
  the end-to-end test runs one composed note with non-default settings.
- The dry run before a manual check uses every preset the check uses, not only
  the default one, and its output is read page by page against the rule.
- A manual check step that depends on a setting reads the setting's value
  where the check runs before the step is written. Example (2026-10-31,
  webpage-export US-002 M10): the folding step assumed `allowFoldingHeadings` on; the
  author's vault has it off, so the site showed no arrows and AC-8 was
  amended after the run.
- A rule that reads two settings which bound each other (a largest and a smallest
  size, a first and a last, a minimum and a maximum) is also specified and
  tested where the two are **equal**, if the checks allow it. The generated
  text for a list of one differs from a list of many. Example (2026-11-13, Game
  Card Creator US-004 #24): the settings allow a largest size equal to the
  smallest; the sheet wrote the sizes as `(7)`, which Typst reads as the number
  7, so every card kind failed to compile; no test had ever set both sizes to
  one value until the creature card's scaling test did.
- An example at a non-default value (or in a non-default position) is checked, before the story is Ready, to give
  a result different from the default's; one that gives the same result cannot show that the setting is read.
  Example (2026-11-16, Game Card Creator US-011): the example "size step 1" gave 8.1 pt like the default step, and
  the cards of a kind always started at card 0, so positions and indexes agreed; both were found only by mutants at
  the code stage and replaced (step 0.3 gives 8.2).
- Every built-in preset or default configuration the product ships runs
  through every layout feature at least once in the tests: the shipped
  defaults are what most users export with. A group of settings that a
  dependency may fold when all of them are equal (four page margins, four
  paddings) has one case where all are equal, not only a pair. When a test
  is moved off a configuration because it crashes, the crash is a ticket and
  the configuration comes back into the tests with its fix. Example
  (2026-12-23, RPG Publisher #118): the built-in "A4 digital" preset has
  four margins of 20 mm; columns and page pictures failed on it from 1.4.0
  (#62, #65), since no test used it, and #116's tests had moved to margins
  1 mm apart once the crash was seen.
- A rule with a chain of fallbacks (a note's value, else a setting, else
  another setting) has one example with **every link empty, as the product
  ships**, and one with a refused value at each link; each message says which
  link the value came from. An example called "empty everywhere" names the
  value of every link. Example (2026-12-24, RPG Publisher #113): the story's
  row "empty everywhere" had the last link set to `Export`; the shipped
  default is empty, so every first publish was refused with "name a folder,
  not the vault root", a value nobody had written, from 1.0.0 to 1.5.0.
- Applies next to: page-number position and format (US-018), heading levels,
  numbering patterns, thresholds such as `cropWarningPercent`, column counts
  and any future per-preset rule.
- A pair of setting values counts only if some case in the file gives
  different output for the two values, or the AC says why it cannot; the
  AC-to-test map marks the case that proves the setting matters. Example
  (2026-12-17, RPG Publisher US-022 #91): a Normalise headings on/off parity
  test ran over a fixture with one heading per note, where the setting changes
  nothing.
