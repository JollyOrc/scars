# SCAR-021 — Output that depends on its own layout is not checked for stability

**Area:** Verification
**Severity:** Medium — wrong output with no error; found only by a sweep across a page edge

---

## The Wound

Generated output asked where something lands on the page ("print the page
number unless the target is on this page") and the answer changed the layout
it had read: printing the number pushed the text to the next page, where the
number was no longer needed, and so on. The layout engine stopped after a few
passes and kept whatever state it had reached. Nothing reported the
non-convergence.

In Obsidian2Typst: US-018, the same-page variant of `page-ref` with Typst's
`locate` and `here`: at one filler length the links stayed on page 1, the
target moved to page 2, and no number was printed (moved from SCAR-008 on
2026-10-22).

## The Trap

A rule that reads its own effect is a fixed-point problem. It was tested at
lengths where the fixed point exists and is reached at once; the lengths
where it does not exist were never tried, and the compile path used gives
no warning (corrected 2026-11-03: Typst does warn, "layout did not converge
within 5 attempts", through `runWithWorld` diagnostics; `compiler.compile`
drops it — SCAR-032).

## The Circuit Breaker

`!Check-Convergence` — if a layout decision can move the location it reads and has only been tried away from boundaries, hold acceptance for a page-edge sweep and revise the proposal if the result oscillates.

## The Permanent Reflex

- Output that depends on its own layout (Typst `context`, `locate`, `here`,
  or any "unless it is on this page" rule) is swept across a page edge, step
  by step, and every result is checked for being stable and correct.
- Prefer a rule that does not read its own effect when a sweep shows an
  oscillation, and say so before the user chooses (SCAR-020).
- A decision whose result moves the place it reads (a float placed above
  its own probe) can settle on a second, wrong fixed point that confirms
  itself. Check such a decision against the output with the rule off, on the
  real composed document as well as by sweeps. Example (2026-10-29,
  TICKET-097): `figure-10.png` fits after its text at 100, but at 70 it was
  floated to the top of its own page, which pushed the probe down so that
  the float looked needed; 3,216 synthetic cases did not reach it, the
  sample's `Book.md` did.
- Stability depends on how many self-referential decisions chain, not
  only on a page edge: each decision moves the next. It is checked on
  generated inputs of growing size, and Typst's own convergence warning is
  read, not inferred from the output. Example (2026-11-03, #116): image fit
  settled on the sample's `Book.md` (M18) and on generated notes of a few
  images, but not at 10+ images in one flow; in a long book the padding
  pages and back notes that appear only in the last pass printed folio `1`
  and the last chapter's header.
- A rule that measures across the whole run (one size for all cards, a common height) is timed and compiled on
  runs of growing size up to the largest the user makes, before the code, not at the code stage: a call per item
  with the data of every item grows with the square of the run. Example (2026-11-16, Game Card Creator US-012 #48):
  equal title bands called the run-wide measurement from every card's builder with the statblocks of all cards;
  38 cards took 1.3 s, 120 took 7.7 s and 200 failed in typst.ts (`unreachable`). Measured once and kept in a
  state, 200 take 1.3 s; a test now compiles 200 cards. The story had listed this as "not measured yet".
- A decision pinned to stop an oscillation was read against a layout that
  later passes change. It is tested once more against the final layout (a
  last check after every pass that recompiles), or the premise of the pin is
  stated and checked there; a pin is never trusted past the layout it read.
  Example (2026-12-23, RPG Publisher #116): a keep break pinned in an early
  keep pass stayed after later passes made it unneeded, and a whole page of
  the owner's book stayed empty; image-fit decisions pinned before the keep
  passes were compared with the moved layout and warned "did not fit … needs
  183 %". Invented books reproduced it only after ~5,600 exports. Fixed by a
  last check that takes out every unneeded break, pinned or not.
- A check made after the passes rechecks **every** kind of decision the
  passes make (added and taken out), against the final layout, and lists
  every step that recompiles after the decision was taken. Recurrence
  (2026-12-23, RPG Publisher #117, the day #116 added the point above): the
  #116 last check rechecked only the breaks it could take out; a region that
  the column balancing or the footnote repair pushed across a spread after
  the keep passes had ended got no break and no warning (6 of 94 exports
  that ran those passes). The check now also adds the missing breaks.
- Applies next to: running headers, "continued" markers, keep-together rules,
  anything that reads a page number or a position.
