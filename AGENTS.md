# AGENTS.md: papyrus-log-check for AI assistants

Plain steps for an AI assistant helping someone use papyrus-log-check. Every command here was run once on
papyrus-log-check 0.6.3 before release. The [README](README.md) has the full description.

## 1. What it is for

papyrus-log-check reads Starfield Papyrus logs (`Papyrus.0.log` and older ones, a folder of them, or a zip) and
checks them against a rule file the mod author writes (`*.logrules.json`). For each rule it says PASS, FAIL or
NOT SEEN, and it points out Papyrus errors that name the mod's scripts, crash logs and suspended stacks. Its
starter rule pack (`rules\`) explains the game's own Papyrus error and warning lines on any log; its matches show
as FOUND and never fail a run.

Use it when a mod author or tester wants to know whether a test session logged what the mod should log. Don't use
it to judge whether a mod is "good": its report is a reading aid, not a verdict.

## 2. Prerequisites

- Python 3.11 or newer (tested on 3.11 and 3.13). Standard library only: nothing to install.
- Windows or Linux.
- Papyrus logging turned on in the game (README section "Turn on Papyrus logging first").

## 3. Install

Download `papyrus-log-check-0.6.3.zip` from https://github.com/taosecurity/papyrus-log-check/releases and check it
against the `.sha256` file:

    certutil -hashfile papyrus-log-check-0.6.3.zip SHA256

Unpack it anywhere. On Linux, `sha256sum -c papyrus-log-check-0.6.3.zip.sha256` checks it.

## 4. Prove the install works

From the unpacked folder:

    python -I papyrus_log_check.py examples/Papyrus.0.log --rules examples/example-beacon.logrules.json --out out

It prints `PASS       Example Beacon 1.0.0` and the two report paths, and exits with code 0.

## 5. Common tasks

- Check one log against one rule file:

      python -I papyrus_log_check.py "<path>\Papyrus.0.log" --rules MyMod.logrules.json

- Check a log zip or a folder of logs (it finds Papyrus.N.log, plugins.txt and crash logs inside):

      python -I papyrus_log_check.py logs.zip --rules MyMod.logrules.json

- Explain the engine's error and warning lines in any log (no rule file of your own needed). Run it from the
  unpacked tool folder, where the `rules` folder is, or put the tool folder's path in front of each `rules/...`
  path. The pack's three files can be given together with the mod's own rule file:

      python -I papyrus_log_check.py "<path>\Papyrus.0.log" --rules rules/papyrus-runtime-errors.logrules.json --rules rules/papyrus-scripts-and-properties.logrules.json --rules rules/papyrus-saves-and-load.logrules.json

  On the shipped sample (`examples/starter-pack-sample.log` in place of the path) it prints `FOUND` for all three
  (`Papyrus runtime errors 1.0.0`, `Papyrus saves and engine load 1.0.0`, `Papyrus scripts and properties 1.0.0`)
  and a `FLAG suspended stacks` line, and exits with code 0. The base game writes many of these lines too: the
  report's `at ...` line under each error names the script that raised it, so look there before blaming a mod.

- Check every mod kept as `<root>\<project>\testplan\logrules.json` (also under up to two group folders, `<root>\<group>\<group>\<project>\...`) whose plugin is active in the input's plugins.txt:

      python -I papyrus_log_check.py logs.zip --root C:\Modding\Projects

  Each rule file found whose plugin isn't active (inactive or not in plugins.txt) is not checked and gets one
  `NOT LOADED <mod> <version>` line. A run where every line says NOT LOADED checked nothing, and exits with code 0.
  A rule file whose only plugins are official masters (Starfield.esm, the DLC, SFBGS*.esm,
  BlueprintShips-<official>.esm) counts as loaded without a plugins.txt line; only a collector manifest's
  `listing.dataPlugins` that lacks the master makes it NOT LOADED (Starfield.esm always counts). A
  `dataPlugins` list without Starfield.esm, an empty list in a manifest whose `gamePath` is empty, a `listing`
  that isn't an object, a `dataPlugins` or `sfsePluginDlls` value that is missing or isn't a list, counts as no
  list (stray .dll files in the input never stand in for it).

- Recheck an older log as an older version of the mod:

      python -I papyrus_log_check.py old.zip --rules MyMod.logrules.json --set-version "My Mod=0.9.1"

  Expect `FAIL` (exit code 1) when the log was written by yet another version: an `always` rule with `{version}`
  (such as the start line) then finds nothing, and the report shows the line with the version the log has. For example,
  `examples/Papyrus.0.log --rules examples/example-beacon.logrules.json --set-version "Example Beacon=0.9.1"`
  prints `FAIL       Example Beacon 0.9.1  (another version found, see the report)`, because that log says version
  1.0.0. Look for that text on a PASS line too: a rule without `always` doesn't fail the mod for a wrong build.
  Keep `{version}` out of `prefix`: with it there, another build's lines don't count as the mod's, so the `always`
  rule doesn't FAIL and the exit code can be 0.

- A rule found nothing although the line is in the log: when an `expect` rule that found nothing would match in
  another letter case, the report says so and shows the line, the screen ends the mod's line in
  `(another letter case found, see the report)`, and the JSON rule has `other_case_lines` (up to 50) and
  `other_case_count` (all). It is a hint: no status or exit code changes. First check that this mod wrote the line:
  it can be another mod's. Then the fix is `(?i:...)` around the words that differ, and around the `prefix` too if
  it differs (until a line matches the `prefix`, an `always` rule that finds nothing is NOT SEEN, not FAIL).
  `forbid` and `explain` rules get no hint.

- Start a rule file for a mod that doesn't log yet: follow the README section "Add logging to a Creation Kit mod"
  (one prefix, a `Log` helper, never `-release`), then copy `examples/starter-mymod.logrules.json` and change
  `mod`, `version`, `plugins`, `prefix` (without `{version}` in it) and the patterns. Check that the copy loads (exit 2 names a bad field):

      python -I papyrus_log_check.py examples/Papyrus.0.log --rules MyMod.logrules.json

  The example log is from another mod, so a good copy shows `NOT SEEN` with exit code 0.
  `examples/Papyrus.0.log --rules examples/example-quiet.logrules.json` shows the case where such a mod's explain
  rules still matched: it prints `NOT SEEN (2 found) Example Quiet 0.2.0` and exits with code 0.
  `always` must be true or false without quotes (text like "false" is refused, exit 2). `min` and `always` belong to expect rules only: on a forbid rule either one is a bad field (exit 2), and on an
  explain rule only `"min": 1` and `"always": false` are accepted (they change nothing).

- Find what one mod wrote across many test runs (the prefix mode: every line that holds a prefix, or that the
  mod's scripts wrote, in every collector zip of a folder, optionally between two days):

      python -I papyrus_log_check.py --logs-dir "<folder of zips>" --prefix "[MyMod]" --scripts MyMod_ --since 2026-11-20 --until 2026-11-23

  `--prefix` and `--scripts` are plain text in any letter case, and repeatable. A `--scripts` error is shown whole only when its line starts with the `[hh:mm:ss]` stamp. The mode reads no rule file:
  with `--rules`, `--mods`, `--root` or `--set-version` it exits 2. The last stdout line is `RESULT: FOUND, ...`
  (exit code 0) or `RESULT: NONE, ...` (exit code 1, no line found, or a date range that leaves out every zip;
  a `--logs-dir` with no `.zip` at all exits 2). A zip that can't be read is listed as `SKIPPED` and the run goes
  on; when no zip in the range holds a Papyrus log that can be read (each is `SKIPPED` or has no Papyrus log), or
  INPUT holds no Papyrus log (a folder of zips belongs in `--logs-dir`), nothing was searched, so it exits 2 with
  no `RESULT:` line and no report. The range picks zips by their date, not lines. `--prefix` and `--scripts`
  are searched as typed, so a space at either end is part of the text.
  Reports are `prefix-run<stamp>.txt` and `.json` in `--out`.

- Find where a mod went quiet, or time one step to another (prefix mode only):

      python -I papyrus_log_check.py --logs-dir "<folder of zips>" --prefix "[MyMod]" --gaps 60 --between "quest started" "quest finished"

  `--gaps N` lists silences longer than N seconds between two of the mod's lines in one log (give one mod's names
  per run; the time after its last line is not a gap). `--between START END` takes two regexes (any letter case) and
  looks at every time-stamped line, not only the mod's; a START with no END is listed as `NO END`. Both name a save
  loaded or made in between, and neither changes the exit code. `--max-lines` caps the lists in the text report;
  the JSON has every one. Clock time includes loading time. `[` and `]` have a meaning in a regex, so write the text
  `[MyMod]` in START or END as `\[MyMod\]` (`--between "\[MyMod\] quest started" "\[MyMod\] quest finished"`); `--prefix`
  is plain text. A START with no END is also counted on screen, as `1 starts without an end`.

- See long lines whole: add `--wide`. Without it the text report cuts long script error and Windows event lines (and says
  so) and the screen cuts long FLAG lines, ending them in `...`. Prefix mode lines are always whole.
  A Windows crash event names its faulting module when `events.txt` has that line, or a `P4:` line in a Windows
  Error Reporting `APPCRASH` event; on screen a long FLAG line may need `--wide` to show it. In the JSON flag,
  `text`, `data.detail` and `data.module` hold the whole line, with or
  without `--wide`. `data.module` is a line, not only the file name: `Faulting module name:` and the file
  name, then the version and time stamp when the event's own line has them (an `APPCRASH` event gives the name only).
  `--max-lines` must be 0 or more (1 or more in the prefix mode). The script error list
  shows the first 10 kinds of error and warning, errors first (2 x `--max-lines`), and says how many more there are;
  the JSON has every one.

- Troubleshoot a run: add `--verbose` (log on stderr) or `--log papyrus-log-check.log.txt` (log to a file).

## 6. Inputs, outputs, exit codes, log

- **Input:** a Papyrus log file, a folder holding Papyrus.N.log files, or a zip of them (read in memory, never
  unpacked). Rule files: `--rules FILE` (repeatable) or `--root FOLDER`.
- **Output:** two files in `--out` (without it, the `out\` folder next to the script, not the current folder): `logcheck-<input stamp>-run<run stamp>.txt`
  and `.json`. They are never overwritten. stdout gets one line per mod (`PASS`, `FAIL`, `FOUND`, `NOT SEEN`,
  `NOT LOADED`), any `SKIPPED` rule files and `FLAG` lines, then the two report paths. stderr gets the byline.
  A mod that never logged but whose explain rules matched shows `NOT SEEN (N found)` there and in the report's
  summary (N = the matches its explain rules found; a line two rules match counts twice); its JSON `status` stays `NOT SEEN`, and every checked mod has
  the number in `explain_found`.
  The JSON lists checked mods in `mods` and, with `--root`, the unchecked ones in `not_loaded`. Each NOT LOADED
  entry (in either list) has `not_loaded_reason`, a sentence that names what was checked (plugins.txt, the SFSE
  plugin DLL list, or both).
- **Prefix mode output:** see the task above: `prefix-run<run stamp>.txt` and `.json` in `--out`, and a last stdout line that starts `RESULT:`.
- **Exit codes:** 0 = no rule failed (FOUND counts as no failure), and `--help` (usage) and `--version`; 1 = at least one FAIL (in the prefix mode: `RESULT: NONE`, see section 5); 2 = bad arguments, a bad
  rule file (the message names the file and the field), a rule file that isn't UTF-8, a `--root`, `--logs-dir` or
  `--out` path that isn't a usable folder (the message names the option and the fix) or an input that couldn't be read
  (a zip entry that is damaged or uses a compression method Python can't read says to make the zip again; a log
  file in a folder that can't be read says to close the program holding it or copy the logs; a log file that
  went away during the run says to run again; a subfolder that can't be listed is named, except a Papyrus `User`
  log folder, which is skipped; when the check reads a file whose name differs from another only in case, both
  are named, to keep one). A bad option value gets Python's usage line and error instead of
  the tool's one-line error. A character the console can't show prints as a Python backslash escape (`\xNN`, `\uXXXX` or `\UXXXXXXXX`)
  on stdout and stderr; run `python -X utf8 papyrus_log_check.py ...` when a script must read the report paths
  from stdout with every valid character as it is (a name that isn't valid Unicode still prints as an escape).
  A failed report write also exits 2 and removes nothing: the error names any report file the run created, to
  delete, and a report name another run made meanwhile, with the fix (run again or another `--out`). Trust a
  report pair only when the run exited 0 or 1. Exit 2 means no report pair.
- **Log:** only when asked: `--verbose` to stderr, `--log FILE` to that file (overwritten each run; a name that
  would overwrite an input is refused).

## 7. Limits

- It never changes the logs, the rule files or the game. It writes only its two reports (and the log you ask for).
- It makes no network connections and uploads nothing.
- Reports quote log lines, and a log collector's manifest may add a user and computer name: read a report before
  posting it (PRIVACY.md).
- NOT SEEN usually means a feature wasn't tested, not that it's broken.
- It can only check what the mod logs. A mod without `Debug.Trace` lines gives NOT SEEN for everything.
- The starter pack explains messages; it doesn't decide whose fault they are. A FOUND line from the base game's
  own scripts is normal in every session.
