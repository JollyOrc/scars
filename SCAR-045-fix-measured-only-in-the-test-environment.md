# SCAR-045 — A fix is measured only in the test environment and fails where the user runs it

**Area:** Verification / Requirements
**Severity:** High — a story's main fix passed every automated test and froze the user's application three times

---

## The Wound

The failure to fix (the export froze) happened only on the user's desktop.
The test harness (a headless application in a container) did not reproduce
it. The fix was chosen and verified in the harness: three of three runs
complete, no fallback, all pages right. The story was implemented, the gate
was green, and the first manual check on the desktop froze again, as did two
diagnostic runs. A different approach, measured on the desktop before it
went into the story, ended the freeze.

In obsidian-webpage-export: US-002 (2026-10-30). The growing preview (D1, ticket #6)
passed headless at 500 px and at 2560 × 1550; M05, M06 and M07 froze on the
desktop; the detached renderer, tried on the desktop in M08 and M09 before
amendment 1, did not freeze; M10 passed.

## The Trap

The failure depends on the environment (window, display, the application's
interactive state), and the harness lacked the part that causes it. A
measurement in the harness was read as evidence about the user's
environment. The story said "freeze: not reproduced in Docker; not claimed",
but the plan still went from harness results to code without a desktop
measurement of the chosen approach.

## The Circuit Breaker

`!Measure-Where-It-Fails` — if a harness cannot reproduce the user's failure and its result is about to justify the fix, hold the claim and measure the approach in the affected environment.

## The Permanent Reflex

- When a failure was seen only in the user's environment and the harness
  does not reproduce it, the chosen approach is measured in the user's
  environment (a spike build and a manual check) before the story builds on
  it — at G1, not after the tickets.
- Every statement of a fix's effect names the environment it was measured
  in; "fixed" for an environment-dependent failure needs a measurement where
  the failure occurred.
- Try to make the harness reproduce the failure first (window size, load,
  the user's data); record each attempt, including the ones that did not
  reproduce it.
- Keep the diagnosis builds cheap to hand over (own version, per-step log,
  heartbeat), so a desktop measurement costs minutes, not a ticket.
- A pipeline that has never run (a release workflow) is run once before it
  is needed, and its environment is compared with the measured local one:
  runtime version, clone depth, token permissions, terminal colouring.
  Example (2026-10-31, release 1.10.0): the first tag needed three runs —
  shallow clone, Node 20 without type stripping plus coloured tool output,
  and a read-only token — each found only by the run itself.
- What is to be measured in the user's environment needs something the
  tester or the developer can observe there: a step counter, a log line,
  file times. A silent recovery path (a retry after a crash) is measurable
  only if it leaves a trace. Example (2026-12-03, Obsidian2Typst 0.20.0): a
  worker panic is retried silently in a new worker; the book export in
  Obsidian was timed from file times, but whether and when a panic happened
  could not be seen.
- A manual check that looks at the console asks for warnings as well as
  errors from its first run, and says what a quiet console looks like.
  Example (2026-12-11, RPG Publisher M4): the step asked only for the
  plugin's own lines and for red lines; a library warning from the Typst
  workers ("using deprecated parameters for the initialization function")
  ran only in a real worker and was found because the owner read the
  yellow lines. The fix got a test that runs the real worker core and fails
  on the warning.
- Before the first run in CI, the full gate runs in a container of the
  CI's operating system, every step to the end, not stopping at the first
  red. A difference that shows only on the other OS then costs one local
  pass, not one CI run each. Example (2026-12-12, RPG Publisher US-009
  #27): the workflow's first dry run went red at one Linux difference (the
  date format `unzip -l` prints); one full pass in a Linux container then
  found a second (the sample-vault generator's compressed bytes), both
  fixed before the next run.
- A defect found in a user's real document is run on a copy of that
  document before its ticket is closed, not at the release: the whole flow
  through the fixed code, and the user's own run where the harness takes
  another path. The analysis also asks what the cure does to everything
  after it, not only whether the reported spot is right. Example
  (2026-12-24, RPG Publisher #116): the ticket was closed on invented books
  and the check of the owner's rulebook was put off to the release. There
  the export found the unneeded page break, but taking it out pushed a later
  box across a spread, so the old layout stayed without a word; the PDF was
  byte-identical to the one before the fix. The ticket was reopened and the
  release held.
- Before a release tag, the full gate runs once with every tool hidden that
  the CI machine does not have (taken off the `PATH`), each step to the end.
  A test that needs such a tool looks for it on the `PATH`, never at a fixed
  path, and skips when it is missing. Example (2026-12-24, RPG Publisher
  1.5.1): 11 tests called the Typst program at a fixed Mac path; the gate was
  green on the Mac, the tagged run failed on Linux, and the tag had to be
  moved. The gate without Typst then passed in five minutes.
- Applies next to: freezes and hangs, timing and rendering in the live
  application, platform-specific file handling, anything a container or a
  headless run cannot show.
