# SCAR-012 — A manual test is handed over with a stale or incomplete environment, and the build cannot be told apart from an older one

**Area:** Process / Verification
**Severity:** Medium — cost the human tester a failed run and a round trip before the first step of the check could be judged

---

## The Wound

The manual checks M2 and M3 (US-008) were handed to the user after the code
and the automated gate were green. The user enabled the plugin in the scratch
vault, saw "version 0.1.0", and found neither the preset folder nor the
settings tab. The vault still held the build from the earlier check (M1): it
only knew the compiler command. The new build had been made in the project
folder but never copied to the vault. The version number was the same in both
builds, so nothing on screen told the user (or the developer) that the build
was old, and the failure looked like a bug in the new code.

## The Trap

"Done" was defined as "the gate is green". The step between the gate and the
human (put the current build in the place where the human will run it, with
the data the check needs) was left to the instructions in the check text, and
the instructions did not name the vault or say that a rebuild must be copied
again. In addition, every build carried the same version, so a stale build was
indistinguishable from a current one.

## The Circuit Breaker

`!Prove-the-Handover` — if a manual check is ready to send but the installed build, fixture or starting state is unverified, hold the handover and verify the actual environment.

## The Permanent Reflex

- Before handing anything to a human, make the test environment complete and
  current as far as it can be done from here: build, install the build in the
  place where it will be run, create the fixtures and the starting state the
  check assumes, and compare the installed file with the fresh build
  (checksum, not by eye). Do not leave a setup step to the tester that the
  developer can do.
- Say in the handover exactly where the test runs (which vault, which folder)
  and what the human still has to do (for example restart the app) and why.
- Every build handed over for a test has its own unique version, visible where
  the human looks (the plugin list and, for an Obsidian plugin, the settings tab and
  the check commands). A new test round, or any new build after a test was
  handed over, gets a new version. The check text states the version to expect
  as its first step, so a mismatch is found before any other step is run.
- A mismatch of expected and shown version is read first as "wrong build", not
  as "bug in the code".
- A fixture that refers to a file by its name (an embed, a cover, a font, an
  icon) uses a name that is unique where the lookup searches; the handover
  shows the listing that proves it. A name that exists twice makes the lookup
  pick a copy the check did not mean. Example (2026-10-22, M12): the first
  images chosen for the check existed twice in the test vault, once in a
  folder the check must not touch; a listing before the fixture was written
  found it.
- Every number a manual check names is measured through the plugin's own path
  with all of its inputs (the font catalog, the vault's files), or marked as
  depending on an input the measurement did not have. Example (2026-10-28,
  M15): the warning count was measured without the font catalog and said 148;
  the export lists 149, and four checks had copied the number.
- Every number, name or order a manual check predicts (a count, a file name, the order of a
  list of warnings) is read from the rule or measured, never written from memory. Example
  (2026-11-12, Game Card Creator): M01 step 4 listed the warnings in an order that US-005 AC-8
  does not give (it is card order), and M05 step 3 expected the file name `Reed Sweep cards`
  where AC-6 names a single chosen note `Cards`; both were found by reading the author's run
  against the rule, and both checks were corrected, not the code.
  Recurrence (2026-12-12, RPG Publisher M5): the step "the export report shows no warning"
  was written from the example's test (which did not collect the notes found after the
  compile), and the list of expected vault changes left out the export's warnings note at the
  vault root (the manual's own list of written files names it). Found at the checksum compare
  after the run. The list of expected changes is copied from the manual's list of what each
  command writes, not from memory.
- Before writing a manual check, read the acceptance criteria for the story
  that governs each expected behaviour. A cross-feature check may exercise
  rules from several stories. Example (2026-12-12, RPG Publisher M6): the
  pop-out check expected a redraw after editing a note, but the Book preview
  contract requires an explicit refresh.
- Before a manual check that depends on settings, read those settings
  where the check runs and compare them with what the check assumes; read
  them again before every run, because a setting can change between runs.
  Prepare any required non-default setting in the test environment before
  handover. Quit the app first if it can overwrite the setting on exit.
  Ask the tester to verify the starting value in step one and stop if it
  differs. Example (2026-12-10, Vault Compiler M49): the first run used the
  default because the requested setting change had not taken effect. The
  rerun passed with the setting prepared beforehand.
  A check that runs several times into one output folder says that the
  tester waits for the developer's go after each run, so that each result
  is copied away before the next one replaces it. Example (2026-11-11,
  webpage-export M12): the plugin's settings had been reset to defaults,
  including "export only modified files"; three runs wrote 8 of 413 pages,
  and only the last run was still on disk. The settings were restored and
  checked, and the next three runs were copied one by one.
- Before a manual check is handed over, each step is walked through against
  the real application, or its code when it cannot be run: where is the
  control the step names, is it there, and are the files the step needs
  prepared? A step that names a control that does not exist, or that is
  unprepared and "may be skipped if easier", is a step that was not checked.
  Walk the step in the same window or view the tester will use. Example
  (2026-12-12, RPG Publisher M6): a pop-out window has no ribbon, so the
  ribbon command in the check could only be run from the main window.
  Example (2026-11-16, Obsidian2Typst M30, step 7): the step said "in the
  settings tab set the band's font size through the preset"; the size is a
  field of the preset note, not a control of the tab, and nothing was
  prepared. The tester could not run it; the step was rewritten with two
  prepared presets and run a day later, after a Node rehearsal gave the
  expected values for both.
  Walking a step against the code includes every refusal on its path: a step
  that sets a value the code refuses (a check, a range, a commit that keeps the
  last valid value) cannot reach the state the step expects. Example
  (2026-11-17, Game Card Creator US-013 M12 step 3): to see the tab open the
  section with a problem, the step typed a card width of 10; the commit refuses
  it and keeps 62, so the problem never existed; the step needed a hand-edited
  settings file instead.
- A check that compares two runs gives the second run its own output and
  says where it goes, because applications remember the last folder. Example
  (2026-12-03, Obsidian2Typst M38): the export dialog offered the first
  run's folder again; the second export replaced the first, and the time
  and the equality of the two outputs could no longer be read.
- A manual check that depends on a preset or a setting names it in its
  steps (which export preset, which value), so that the tester and the
  developer run the same one. Example (2026-12-06, Obsidian2Typst M44): the
  description depended on the export preset but named none, and the results
  differed between two presets.
- Every value the developer places in the check's environment that is not
  the default (test settings, imported data, a switch turned on to give an
  import something to carry) is walked through every step, and its effect is
  written into the steps as an expected result. Example (2026-12-10, RPG
  Publisher M1): strict mode, switched on only so the settings import had a
  non-default value to carry, stopped the book export at step 4 because the
  sample note has warnings; the steps did not say so, and the tester had to
  find and switch it off. The corrected step expects the stop and uses it as
  proof that the imported setting is in force.
- A "not checked" item in a dry-run report that is a precondition of a step
  of the manual check (a setting absent from the test vault's own settings
  file, a folder the command refuses to use) is closed before the handover
  by running that step with the test vault's own settings file, not a
  probe's. Example (2026-12-22, RPG Publisher M24 step 7): the report listed
  "compile defaults without a `compile` entry in `data.json`" under not
  checked; Publish Game refused with `vault-folder: name a folder, not the
  vault root` on the tester's first run, and the test vault and its
  generator were fixed afterwards.
- Applies next to: every manual check (M1, M2, M3, later ones), release
  candidates, builds sent to other testers.
