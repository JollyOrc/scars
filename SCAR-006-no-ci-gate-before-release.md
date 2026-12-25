# SCAR-006 — No automated test gate before release; test failures accumulated silently

**Area:** Process / CI
**Severity:** High — multiple releases shipped with substantially broken behaviour

---

## The Wound

Two consecutive releases shipped with failing tests. The failures were not
caught before tagging because there was no automated enforcement of "tests
green before release". At the start of the next work session 44 tests were
failing — covering features that were considered delivered.

The same gap, at the size of one commit (2026-11-07, Vault Compiler #113): on
a branch whose tests were written before the code, a test run and the commit
were chained in one command. The run's output went through `grep`, so its
exit code was lost, and the commit ran whatever the result. The output showed
one failure: a guard (only `readNote` may read note text) that the new code
broke. It was seen only after the commit; the code was fixed and the
unpushed commit amended.

An old result read as a new one (2026-12-25, RPG Publisher #123): the gate
script was not executable and never started. Its error message had been sent
to `/dev/null`, and the summary file of the previous ticket's run still lay in
its place, all green. The agent reported a green gate, and the owner approved
the commit and push on that word. It was noticed only while preparing release
1.6.0: every step had the same timing as in the older run, and the count
lacked the ten new tests. The gate, then really run, was green, and so was CI
on that commit.

## The Trap

- Tests existed but were not all run (or all passing) at release time.
- The release process was manual and did not include a test step.
- Some failing tests were silently known but treated as "will fix next
  iteration", without being tracked or skipped explicitly. This makes it
  impossible to distinguish "known acceptable red" from "new regression".

- A result file looks the same whether it was written a minute ago or
  yesterday, and a hidden error looks the same as no error.

## The Circuit Breaker

`!Release-Gate` — if a release is next and the required test set has no current passing result, stop the release and establish its gate.

## The Permanent Reflex

- On a branch where tests come before the code, the full suite is red by
  design, so "the suite is green" cannot gate anything. Name the set that
  must be green at each step (every test outside the tickets still to do)
  and keep it in a file; the gate is that set's exit code. Example
  (2026-11-07, Vault Compiler #113): the list of test files outside Epic 9's
  open tickets, run before each commit.
- A commit depends on the gate's exit code (`gate && git commit`), never on
  reading its output, and the gate's output is not piped through a filter
  (`grep`, `tail`) that replaces its exit code. Run the gate and the commit as
  two steps when the result has to be read first.
- Before a gate is called green, prove that this run made the result: note the
  time before the start; the runner's own exit code is 0; every log and the
  summary are newer than the start; every expected step is listed; and the
  test count has changed by the tests just added. The runner's error output is
  never discarded. A result that fails one of these is "not run", and is
  reported so. Example: The Wound, 2026-12-25.
- The build/release command must run the full test suite and **block on any
  failure**. A release that skips this step is not a release; it is a gamble.
  (Obsidian2Typst: fixed in v0.10.0, `npm run build` now runs tests first.
  Vault Compiler: recorded as fixed in v0.10.0, but on 2026-10-27
  `npm run build` still ran no tests and no lint; the gate was really added
  in v0.10.1 and proven with a deliberately failing test.)
- A fix to the process is checked like a fix to the code: run it once with a
  failure that it must stop, and note that run where the fix is recorded. A
  gate that was only written down is not a gate.
- A test that is intentionally deferred must be marked `skip` with a linked
  issue. A silently-red test is indistinguishable from a regression and erodes
  trust in the suite.
- Record the pass count in release notes ("360/360 tests passing"). This
  creates an auditable baseline and makes regressions immediately visible.
- Do not accumulate "will fix later" without a ticket (in every project: a
  GitHub issue). If it is worth fixing,
  it is worth tracking. If it is not worth tracking, it is not worth deferring.
- Every full gate run keeps its whole output in a log file, from a story's
  first run on, so that a failure which does not recur when the file runs
  alone can be read afterwards. Example (2026-11-17/18, Obsidian2Typst #182):
  integration files failed once each in full runs and passed alone; three
  outputs were not kept and had no message. Logged, the next one showed an
  assertion in a byte comparison, whose cause was then measured (#183).
- Temporary instrumentation (a debug print, a timing log) carries a fixed
  marker; it is removed by reading the code, not by a pattern over lines a
  formatter may have split, and the gate searches the sources for the marker
  before a commit. Example (2026-11-23, roa-character-sheets US-003 #22): a
  debug print was removed with a one-line pattern after formatting; one loop
  survived in the core and printed during a build.
- A gate's verdict covers the files as they were when it ran. The record of
  a step (a ledger entry, a state note, the AC-to-test map) is usually
  written last, after the gate; when a test reads that file, run that test
  again after writing it, before the step is reported. Example (2026-12-02
  and twice on 2026-12-03, Obsidian2Typst): ledger entries written after the
  gate had headings in a form the state-directory test refuses (`G0–G4`, a
  gate range, where one gate is required); the first two were found by the
  next gate, the third by running the test right after writing the entry.
- Run the full lint, prettier included, before every ticket commit, not
  only at the release gate. Example (2026-12-04, Obsidian2Typst US-048): a
  ticket commit held five files that prettier would change; only the
  release gate found them. The formatter runs with `--check`; `--write`
  only on named files (SCAR-018).
- Typecheck (root and every part) and the full lint, formatter included, run
  before every commit, also a follow-up commit that only touches tests.
  Example (2026-12-17, RPG Publisher US-022): two G2 tests were rewritten and
  committed after only their own test run; the root typecheck and prettier
  failed and needed the follow-up `baa22bb`.
- The release prep changes every text that states a release state, not only
  the release notes and versions: before the release commit, search the
  stories, the story index and the tickets' status lines for "not released",
  "awaiting release" and "awaiting <version>", and set each one that this
  release ships to "released in X.Y.Z" in the same commit. Each answer is
  checked against the first tag that contains the story's last ticket
  commit. Example (2026-12-22, RPG Publisher 1.5.0): the release commit held
  notes, versions and the RELEASES row, but US-021, US-022 and US-023 still
  read "awaiting release" after the release was published; fixed in a
  follow-up commit, and the search found six older stories (US-010 to
  US-020) that had said "not released" since 1.1.1, 1.2.0 and 1.4.0, while
  the index already named their releases.
  Recurrence (2026-12-25, RPG Publisher 1.6.0): this search was left out
  again; US-024 and the index still read "not released" after the release was
  published, and needed the follow-up commit `22fb76f`.
