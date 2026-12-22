# papyrus-log-check

papyrus-log-check tells you, after a test session, whether your Starfield mod's scripts did what they should. You write a short rule file that lists the log lines your mod ought to write, and the tool reads the game's Papyrus log and marks each rule PASS, FAIL or NOT SEEN. It also points out script errors that name your mod, crash logs and signs that the script engine fell behind. It can also search all your test logs for one mod's lines and show how long the mod was silent between them. Its starter rule pack explains the game's common Papyrus error lines in plain words, with no rule file of your own.

Download the latest zip from [Releases](https://github.com/taosecurity/papyrus-log-check/releases), unpack it, open a Command Prompt in the folder and run the built-in example first:

```
python papyrus_log_check.py examples\Papyrus.0.log --rules examples\example-beacon.logrules.json
```

For AI assistants: step-by-step instructions are in [AGENTS.md](AGENTS.md).

## Example

The release zip holds a made-up log and a rule file for a made-up mod called Example Beacon. This is a real run on them:

```
> python papyrus_log_check.py examples\Papyrus.0.log --rules examples\example-beacon.logrules.json
papyrus-log-check 0.6.3 by Richard Bejtlich - MIT - https://github.com/taosecurity/papyrus-log-check
Papyrus.0.log
  PASS       Example Beacon 1.0.0
Report: ...\out\logcheck-20261109-095824-run20261120-220538.txt
JSON:   ...\out\logcheck-20261109-095824-run20261120-220538.json
```

The summary gives one line per mod. The full text report in `out\` shows each rule and the log lines that matched it:

```
== Example Beacon 1.0.0: PASS
   Rules: examples\example-beacon.logrules.json
   Plugin: ExampleBeacon.esm (unknown)
   Mod log lines: 2 (first Papyrus.0.log:2, last Papyrus.0.log:3)
   PASS      expect started (at least 1, always): 1 found
             Papyrus.0.log:2  [21:00:04] [EXB] quest started, version 1.0.0
   PASS      expect beacon-placed (at least 1): 1 found
             Papyrus.0.log:3  [21:02:31] [EXB] beacon placed at 120.5, -44.0, 3.2
   NOT SEEN  expect beacon-removed (at least 1): 0 found
             (The player picked the beacon up again.)
   PASS      order started > beacon-placed: in order
   PASS      forbid no-double-start: 0 found
   PASS      script errors: 0 error(s), 0 warning(s)
...
```

Here the beacon was placed but never picked up again, so that rule is NOT SEEN: the feature simply wasn't tried in this session. Then point the tool at your own log and your own rule file:

```
python papyrus_log_check.py "C:\Users\<you>\Documents\My Games\Starfield\Logs\Script\Papyrus.0.log" --rules MyMod.logrules.json
```

## Install

The tool is one Python script that uses only Python's standard library, so there is nothing else to install. It needs Python 3.11 or newer and works on Windows and Linux (for example, on logs copied from a Steam Deck). It only reads: it never changes the logs or the rule files.

1. Install Python 3.11 or newer (the newest version is a good choice) from [python.org](https://www.python.org/downloads/). On the first screen of the installer, tick **Add python.exe to PATH**. To check that it worked, open a new Command Prompt and type `python --version`. It should print a version number.
2. Download `papyrus-log-check-0.6.3.zip` from [Releases](https://github.com/taosecurity/papyrus-log-check/releases) and unpack it anywhere.
3. Open the unpacked folder in File Explorer, click the address bar at the top, type `cmd` and press Enter. A Command Prompt window opens in that folder, ready for the commands in this README.
4. Run the example command at the top of this page. It should print `PASS       Example Beacon 1.0.0`.

## Words used here

- **Papyrus:** Starfield's scripting language. Scripts are written as `.psc` source files and compiled into `.pex` files that the game runs. The game can write what scripts do to a text file, the Papyrus log.
- **Plugin:** a mod's data file (`.esm`, `.esp` or `.esl`). It adds or changes records in the game.
- **`plugins.txt`:** the game's list of plugins, with `*` before each active one.
- **SFSE:** the Starfield Script Extender, which loads `.dll` plugins that add features the game lacks. Some SFSE plugins write their own log file, which this tool can check too.
- **Creation Kit (CK):** Bethesda's official editor for making Starfield mods.
- **Regex:** a search pattern, such as `quest started, version 1\.0`. The rule files use them to match log lines.

## Turn on Papyrus logging first

Starfield writes no Papyrus log until you ask it to. Add these lines to `Documents\My Games\Starfield\StarfieldCustom.ini` (make the file if it isn't there):

```ini
[Papyrus]
bEnableLogging=1
bEnableTrace=1
bLoadDebugInformation=1
```

- **Steam and Game Pass (Xbox app):** both use the same `Documents\My Games\Starfield` folder, so the steps are the same.
- **Vortex:** Vortex doesn't move this file, so edit it in `Documents\My Games\Starfield` as above.
- **Mod Organizer 2:** if your MO2 profile uses profile-specific INI files, edit the profile's `StarfieldCustom.ini` instead (MO2's INI editor does this). The logs still go to the `Documents` folder below.

Start the game, play the part you want to check, and quit. The logs are in `Documents\My Games\Starfield\Logs\Script\`: `Papyrus.0.log` is the newest session, `Papyrus.1.log` is the one before, and so on. The tool doesn't look for them by itself: you give it the file, folder or zip to read.

Your mod's own lines come from `Debug.Trace` calls in its scripts. If you compile with the `-release` flag, the compiler removes every `Debug` call, so nothing of yours reaches the log.

## Starter rule pack

You don't need a rule file of your own to get something out of the tool. The `rules\` folder holds three ready rule files that explain, in plain words, the error and warning lines the game's Papyrus engine writes. They work on any Papyrus log, with or without mods:

| Rule file | What it explains |
|---|---|
| [`rules/papyrus-runtime-errors.logrules.json`](rules/papyrus-runtime-errors.logrules.json) | Errors while a script runs: a call on an empty (None) variable, an object that no longer exists, an empty reference put into an alias, array mistakes, dividing by zero, None stored in a number or text variable, changing a constant global, an effect played on an object that isn't drawn, and runaway recursion ("Stack too deep"). |
| [`rules/papyrus-scripts-and-properties.logrules.json`](rules/papyrus-scripts-and-properties.logrules.json) | A missing script file ("Cannot open store ... missing file?"), a script attached to the wrong kind of object, a built-in function that nothing provides (usually a missing script extender plugin), properties that the script and the plugin disagree about, and scripts that are out of date with each other. |
| [`rules/papyrus-saves-and-load.logrules.json`](rules/papyrus-saves-and-load.logrules.json) | Warnings when a save was made with other versions of the scripts (a mod was updated or removed), and the warning that the script engine was overloaded and dumped its stacks. |

Their rules are **explain** rules. A rule that matches shows as FOUND, with its explanation, the first matching lines and, under each error, the script that raised it (`at ...`). FOUND never fails a run, so the exit code stays 0. Each file names `Starfield.esm` as its plugin, which the game always loads, so the pack is checked whatever your plugins.txt says.

The base game and most mods write some of these lines in every session, so a FOUND is not a fault by itself. Look at the `at` line to see whose script it is, and read the explanation when it names one of yours. The wording of each rule follows the Creation Kit wiki page "Papyrus Runtime Errors" and the lines Starfield actually writes.

The release zip has a made-up log, `examples\starter-pack-sample.log`, with one line for each rule. This is a real run of the whole pack on it, from the unpacked tool folder (from anywhere else, put the tool folder's path in front of `rules\` and `examples\`):

```
> python papyrus_log_check.py examples\starter-pack-sample.log --rules rules\papyrus-runtime-errors.logrules.json --rules rules\papyrus-scripts-and-properties.logrules.json --rules rules\papyrus-saves-and-load.logrules.json
papyrus-log-check 0.6.3 by Richard Bejtlich - MIT - https://github.com/taosecurity/papyrus-log-check
starter-pack-sample.log
  FOUND      Papyrus runtime errors 1.0.0
  FOUND      Papyrus saves and engine load 1.0.0
  FOUND      Papyrus scripts and properties 1.0.0
  FLAG       suspended stacks: 1 line(s), first starter-pack-sample.log:62
Report: ...\out\logcheck-20261120-220344-run20261120-220538.txt
JSON:   ...\out\logcheck-20261120-220344-run20261120-220538.json
```

The full report explains each line it found:

```
== Papyrus runtime errors 1.0.0: FOUND
   Rules: rules\papyrus-runtime-errors.logrules.json
   Plugin: Starfield.esm (active)
   Lines read: 36 (first starter-pack-sample.log:1, last starter-pack-sample.log:65)
   FOUND     explain none-object: 1 found
             (A script called a function on a variable or property that was empty (None). The usual cause is a property that was never filled in the Creation Kit, or an object that was deleted or not loaded yet. The script skipped that call and went on.)
             starter-pack-sample.log:24  [21:01:10] error: Cannot call GetReference() on a None object, aborting function call
                at [EXB_BeaconQuest (02000801)].EXB_BeaconScript.PlaceBeacon() - "EXB_BeaconScript.psc" Line 41
...
```

On the sample log every rule is FOUND. On a real log most rules find nothing, and those show as `PASS ... 0 found`. To check your own log, give the same three `--rules` with your log in place of the sample. You can also give them together with your mod's own rule file. Errors whose stack names your scripts already fail your mod through its `scripts` pattern. For a message that names the script itself, such as a missing script file, you can copy the pattern into your rule file's `forbid` list with your own script name in it, so that the line fails your mod.

## Add logging to a Creation Kit mod

The tool can only check what your mod writes to the log. If your scripts have no `Debug.Trace` lines yet, add a few. You don't need many: one when the mod starts and one at each step you want to confirm in a test.

1. **Pick one prefix and keep it.** Choose a short tag for your mod, such as `MYMOD:`, and start every line with it. The rule file's `prefix` matches it, so a line with a different spelling (`MyMod:` or `MYMOD -`) is invisible to the tool.
2. **Put the prefix in one place.** Give each script a small `Log` function that adds the prefix, and call it instead of `Debug.Trace`. Then a typo can't creep in.
3. **Log at the moments a tester would ask about.** Good places are the start of the events your mod reacts to (`OnQuestInit`, `OnInit`, `OnActivate`, `OnItemEquipped` and so on), the code in a quest stage fragment, the line just after the mod does its main job, and any branch where something goes wrong (write `WARNING` in those).
4. **Include the version in the start line.** An `expect` rule with `{version}` and `"always": true` then catches an old build that is still installed.
5. **Never compile with `-release`.** It removes every `Debug` call. Compile normally, from the Creation Kit or with the Papyrus compiler without that flag.

Here is a quest script for a made-up mod, in the script's `.psc` source:

```papyrus
ScriptName MYMOD_QuestScript extends Quest

String Property ModVersion = "0.1.0" AutoReadOnly

Function Log(String msg)
    Debug.Trace("MYMOD: " + msg)
EndFunction

Event OnQuestInit()
    Log("quest started, version " + ModVersion)
EndEvent

Function ItemUsed(ObjectReference akUser)
    Log("item used by " + akUser)
    If akUser == None
        Log("WARNING: no user, reward skipped")
        Return
    EndIf
    ; ... the mod's real work goes here ...
    Log("reward given")
EndFunction
```

In a quest stage fragment, write the whole call, with the same prefix: `Debug.Trace("MYMOD: stage 20 reached")`.

[`examples/starter-mymod.logrules.json`](examples/starter-mymod.logrules.json) is a starter rule file for exactly these lines. The start line (with the version) must appear, "item used" and "reward given" should appear in that order, and a `WARNING` line fails the mod. The script names (`scripts`) start with the same tag, so Papyrus errors in your scripts are counted as yours.

Copy it, change `mod`, `version`, `plugins`, `prefix` and the patterns to your own, and add a rule for each new line you log. To check that your copy loads, run it on the example log. That log comes from another mod, so a good copy shows NOT SEEN and exits with code 0, while a mistake in the file stops with exit code 2 and names the field:

```
> python papyrus_log_check.py examples\Papyrus.0.log --rules examples\starter-mymod.logrules.json
papyrus-log-check 0.6.3 by Richard Bejtlich - MIT - https://github.com/taosecurity/papyrus-log-check
Papyrus.0.log
  NOT SEEN   My Mod 0.1.0
Report: ...\out\logcheck-20261109-095824-run20261120-220538-2.txt
JSON:   ...\out\logcheck-20261109-095824-run20261120-220538-2.json
```

## What it can read

You can give it any of these three kinds of input:

| Input | What it reads |
|---|---|
| A log file (`Papyrus.0.log`, or any file in the same format, whatever its name) | It reads that one log. |
| A folder (for example `Logs\Script`) | It reads every `Papyrus.N.log` in the folder and its subfolders, oldest first. It skips logs in `User\` folders. |
| A zip | It reads the zip the same way as a folder. It reads the zip in memory and unpacks nothing. |

A text file in the input that was saved as UTF-16 with a byte order mark (Windows programs often call this "Unicode") is read too. A rule file must be UTF-8.

A folder or zip may also hold these files:

- **`plugins.txt`** is the game's plugin list. When it is there, a mod whose plugin isn't active is shown as NOT LOADED and isn't checked. When it is missing, a mod's own `.esm` plugins aren't looked up, so a mod is never shown as NOT LOADED because of them, and the report says so (official masters are still checked as below). A rule file whose only plugins are official masters always counts as active, because the game loads them without listing them there: `Starfield.esm`, the DLC masters (`Constellation.esm`, `OldMars.esm`, `ShatteredSpace.esm`), the `SFBGS*.esm` updates and `BlueprintShips-<official>.esm`. When the input is a collector package whose manifest lists the Data folder's plugins (`listing.dataPlugins`), an official master that isn't in that list doesn't count (`Starfield.esm` always does). In a file that also names other plugins, only those are looked up.
- **The collector's lists** in `manifest.json` (`listing.dataPlugins` and `listing.sfsePluginDlls`) are used as above. A Data plugin list without `Starfield.esm` counts as no list, and so do both empty lists when the collector didn't find the game folder (an empty `gamePath`), a `listing` that isn't an object, and a `dataPlugins` or `sfsePluginDlls` value that is missing or isn't a list. Stray .dll files in the input never stand in for a list the manifest lacks. Entries may be `{"name": ...}` objects or plain names, a path is cut to its file name, and an entry with no file name is skipped.
- **Crash logs** (`Crashlog*.txt`, `crash-*.log`, or files in a `crashlogs` folder) are listed as FLAG lines.
- **`events.txt`** holds Windows crash and hang events that a log collector saved, and each one is listed as a FLAG line. Each event starts with a line such as `==== 2026-11-22T19:20:00 Application Error ID 1000`, followed by the event's text. Text before the first such line is ignored. The module that crashed is found by its English label, `Faulting module name:`, which an `Application Error` event has. A `Windows Error Reporting` event for a crash (a line that ends in `: APPCRASH`) names the module on its `P4:` line instead, and the report shows it with the same label, without a version.
- **An SFSE plugin's own log** is checked when a rule file names it in `logs`.

## Running it

```
python papyrus_log_check.py INPUT --rules FILE [--rules FILE ...]
python papyrus_log_check.py INPUT --root FOLDER [--mods A,B]
python papyrus_log_check.py --logs-dir FOLDER --rules FILE
python papyrus_log_check.py --logs-dir FOLDER --prefix TEXT [--scripts TEXT] [--since DATE] [--until DATE] [--gaps SECONDS] [--between START END]
```

| Option | What it does |
|---|---|
| `INPUT` | This is the log file, folder or zip to check (see above). |
| `--rules FILE` | This names a rule file to check against. Repeat it, or give a comma list, for several mods. |
| `--root FOLDER` | If you keep many mods as `<FOLDER>\<project>\testplan\logrules.json` (or up to two levels deeper, `<FOLDER>\<group>\<group>\<project>\...`), this option finds all of their rule files. Without `--mods`, only mods whose plugin is active in `plugins.txt` (or whose DLL is loaded) are checked. Each of the others gets one `NOT LOADED` line in the summary and in a short list at the end of the report. A loaded mod's rule file that uses `{version}` with no `version` stops the whole run with exit code 2, and no mod is checked. The default is the current folder, and it is used only when no `--rules` is given. |
| `--mods A,B` | With `--root`, this checks only the project folders you name. |
| `--logs-dir FOLDER` | When no INPUT is given, this checks the newest `.zip` in the folder. "Newest" goes by the `yyyymmdd-hhmmss` stamp in the file name, or else by file time. The environment variable `PAPYRUS_LOG_CHECK_LOGS` does the same. |
| `--out FOLDER` | This sets where the reports go. Without it, the reports go into the `out\` folder next to the script (the tool's own folder), not the folder you ran the command from. |
| `--max-lines N` | This sets how many matching lines the text report shows per rule. The default is 5, and a rule's lists never hold more than 50, in the JSON report too. Each list that leaves lines out says how many more there are. In the normal mode N must be 0 or more (0 shows none), and in the prefix mode 1 or more. The script error list shows the first 2 x N kinds of error and warning, errors first (10 by default), and says how many more there are; the JSON report holds every kind. In the prefix mode it sets how many lines, gaps and pairs the text report shows per zip (default: all), and the JSON always holds them all. |
| `--wide` | This shows every line whole (see "Long lines" below). In the prefix mode it changes nothing, because those lines are already whole. |
| `--set-version MyMod=0.9.1` | This checks a mod as another version than its rule file says (give the mod name or project folder). It is for rechecking older logs, and you can repeat it. When the log was written by yet another version, an `always` rule with `{version}` FAILs, and the report shows the version the log has. |
| `--verbose` | This prints a troubleshooting log on stderr (see below). |
| `--log FILE` | This writes the same troubleshooting log to FILE, for example `--log papyrus-log-check.log.txt`. |
| `--prefix TEXT` | This turns on the prefix mode (see "Search all the test logs for one mod"). It lists every line that holds TEXT, in any letter case, across the zips in `--logs-dir`. Repeat it for more prefixes. |
| `--scripts TEXT` | This turns on the prefix mode for a mod's scripts: TEXT is the start of their names, such as `TIDE_`. You can use it with `--prefix`. |
| `--since YYYY-MM-DD`, `--until YYYY-MM-DD` | In the prefix mode, these leave out zips made before or after that day. Both days are included. |
| `--gaps SECONDS` | In the prefix mode, this lists every silence longer than SECONDS between two of the mod's lines (see "Time the gaps between a mod's lines"). |
| `--between START END` | In the prefix mode, this times each line that matches the regex START to the next line that matches the regex END. `[` and `]` have a meaning in a regex, so the text `[MyMod]` is written `\[MyMod\]`. |
| `--version` | This prints the version and license, then exits. |

When an `expect` rule with `{version}` finds nothing, the report also shows the same line logged with any other version that starts with a digit (or with a `v` and a digit), and the mod's line on the screen ends in `(another version found, see the report)`, even when it says PASS. That usually means a different build was installed. The text report shows the first of those lines (as many as `--max-lines`, and never more than 50) and says how many more there are; the JSON keeps up to 50 and counts them all in `other_version_count`.

When an `expect` rule finds nothing but would match a line in another letter case, the report says so under the rule and shows the line, and the mod's line on the screen ends in `(another letter case found, see the report)`, after the note about another version if both apply. It is only a hint: it changes no PASS, FAIL, NOT SEEN, `RESULT:` or exit code. To accept the line, first check that your mod wrote it, then put `(?i:...)` around the words that differ, and around the `prefix` too if it differs: until a line matches the `prefix`, an `always` rule that finds nothing is NOT SEEN, not FAIL. The text report shows as many lines as `--max-lines` and says how many more there are; the JSON keeps up to 50 in `other_case_lines` and counts them all in `other_case_count`. A rule with `{version}` gets the hint only for a line of the right version. A rule that found a line (even fewer than its `min`), a rule that already ignores letter case, and `forbid` and `explain` rules get no hint.

Each run writes two files, named after the input's time stamp and the time of the run, so nothing is ever overwritten. A second run in the same second gets `-2` added, as in the starter example above.

```
logcheck-20261109-095824-run20261120-220538.txt   plain-text report
logcheck-20261109-095824-run20261120-220538.json  the same data for other tools
```

The exit code tells scripts what happened:

- 0 means no rule failed. `--help` and `--version` also exit with 0, after printing the usage or the version.
- 1 means at least one rule failed. In the prefix mode, 1 means `RESULT: NONE` (no line found) instead; see "Search all the test logs for one mod".
- 2 means the arguments were wrong, a rule file was bad, the input couldn't be read, or the report couldn't be written.

With exit code 2, the error is on stderr. The tool's own errors come after the banner line and are one line that names the file or option and the fix. For example, `--root`, `--logs-dir` or `--out` on a path that isn't a usable folder says which option to correct, a rule file that isn't UTF-8 says to save it as UTF-8, and a zip entry that can't be read (a damaged zip, or one made with a compression method Python can't read) says to make the zip again.

A log file in a folder that can't be read (held by the game, or a OneDrive file that isn't on this device) says to close the program that holds it, or to copy the logs to another folder. A log file that went away while the check ran (the game renames its logs when it starts) says to run the check again, and a subfolder that can't be listed is named with the fix (a Papyrus `User` log folder is skipped, since its logs are never checked). When the check reads a file whose name differs from another only in upper and lower case (possible on Linux and in a zip), both are named, with the advice to keep only one.

A bad option value, such as `--max-lines abc`, gets Python's usage text and its own short error instead, with no banner. A character that your console can't show is printed as a Python backslash escape (`\xNN`, `\uXXXX` or `\UXXXXXXXX`) on stdout and stderr, so the `Report:` and `JSON:` lines and every error still name their file exactly. A script that reads the report paths from stdout and needs every valid character as it is should run the tool as `python -X utf8 papyrus_log_check.py ...`. A name that isn't valid Unicode (such as a non-UTF-8 file name on Linux) still prints as an escape then.

If the report can't be written, the run exits with code 2 and one error that names the folder or file and the fix. It removes nothing: when the run had already created report files, the error names them and says to delete them, because that report is incomplete. If another run or program makes a report file of the same name while this run is writing, the error names that file and says to run again or give `--out` another folder. A script should take the `.json` and `.txt` as a pair only from a run that exited 0 or 1, and treat exit code 2 as no report pair.

With `--root`, a rule file that can't be read at all is skipped and listed as SKIPPED in the summary and the report. A bad pattern in the rule file of a mod that isn't loaded never stops the run. A bad pattern in a loaded mod's rule file does stop it, with exit code 2 and the file and pattern named.

### Long lines

The text report cuts a long script error message, or the `at` line under it, at 160 characters, and each line it shows of a Windows event at 200. An event shows two lines, when the collector's `events.txt` has them: the first line of its text and the line that names the module that crashed (`Faulting module name:`). The summary on screen cuts a long FLAG line to 120 characters that end in `...`, which usually leaves out some or all of the module name, so add `--wide` to see the module on screen. A report that cut a line says so at its end. `--wide` shows every line whole, on screen and in the report. The JSON report always holds a Windows event's lines whole. These two runs check the same made-up log, in which one error line of the made-up mod is long:

```
> python papyrus_log_check.py Papyrus.0.log --rules examples\example-quest.logrules.json
```

```
             1x error: Property DeliveryMarkerReference on script TWE:ErrandQuestScript attached to TWE_ErrandQuest (0100080A) cannot be bound because alias DeliveryMarker on quest TW
...
Some lines in this report are cut short. Run again with --wide to see every line whole.
```

```
> python papyrus_log_check.py Papyrus.0.log --rules examples\example-quest.logrules.json --wide
```

```
             1x error: Property DeliveryMarkerReference on script TWE:ErrandQuestScript attached to TWE_ErrandQuest (0100080A) cannot be bound because alias DeliveryMarker on quest TWE_ErrandQuest is not the right type
```

The script error list is a separate limit: it shows the first 10 kinds of error and warning, errors first (2 x `--max-lines`), and ends with `... and N more kind(s) (the JSON has every one)` when it leaves some out. `--wide` doesn't lengthen it; a larger `--max-lines` does.

## Check a quest's stages

A quest mod can write one log line for each stage it sets, from its quest script or a stage fragment, such as `Debug.Trace("[TWE] stage 20: letter read")`. A rule file then proves which stages the tester reached, and the `order` rule proves that they came in the right order. [`examples/example-quest.logrules.json`](examples/example-quest.logrules.json) does this for a made-up mod, Tidewater Errand, whose quest has stages 10, 20 and 30, and [`examples/example-quest.log`](examples/example-quest.log) is a made-up log of one good run. Both are in the `examples` folder of the release zip and of the repository. This is a real run on them:

```
> python papyrus_log_check.py examples\example-quest.log --rules examples\example-quest.logrules.json
papyrus-log-check 0.6.3 by Richard Bejtlich - MIT - https://github.com/taosecurity/papyrus-log-check
example-quest.log
  PASS       Tidewater Errand 1.0.0
Report: ...\out\logcheck-20261124-123228-run20261124-123230.txt
JSON:   ...\out\logcheck-20261124-123228-run20261124-123230.json
```

The report shows each stage's line and the order result:

```
   PASS      expect stage-10 (at least 1): 1 found
             example-quest.log:3  [20:04:40] [TWE] stage 10: quest started
   PASS      expect stage-20 (at least 1): 1 found
             example-quest.log:4  [20:09:03] [TWE] stage 20: letter read
   PASS      expect stage-30 (at least 1): 1 found
             example-quest.log:7  [20:12:51] [TWE] stage 30: copper delivered
   PASS      order started > stage-10 > stage-20 > stage-30: in order
```

If the tester never read the letter, the log has no stage 20 or stage 30 line, and the report says so. The summary still reads PASS, because a stage that wasn't tried isn't a failure:

```
   NOT SEEN  expect stage-20 (at least 1): 0 found
   NOT SEEN  expect stage-30 (at least 1): 0 found
   NOT SEEN  order started > stage-10 > stage-20 > stage-30: not all seen: stage-20, stage-30
```

To write a rule for your own quest, copy the two example files, change `mod`, `version`, `plugins`, `names`, `prefix` and `scripts`, and write one `expect` rule for each stage line, using the exact text your script logs. List the stage ids in `order` in the sequence the stages must come. Add a `forbid` rule for a line your script writes when something goes wrong, such as a stage set out of order. The log only proves what the mod wrote. To see the stages the save itself holds, use `sf-save-reader quests <save> --data <Data folder> --filter <name> --details` ([sf-save-reader](https://github.com/taosecurity/sf-save-reader), a separate tool).

## Search all the test logs for one mod

The prefix mode answers "what did my mod write, across all my test runs?". It lists every line that holds one mod's prefix, or that a script of the mod wrote, from every log zip in a folder (the zips your log collector makes), and it can leave out zips by date. It reads no rule file.

```
python papyrus_log_check.py --logs-dir FOLDER --prefix TEXT [--prefix TEXT ...] [--scripts TEXT ...] [--since YYYY-MM-DD] [--until YYYY-MM-DD] [--gaps SECONDS] [--between START END]
```

- `--prefix TEXT` is plain text, in any letter case, such as `[TIDE]`. It is searched as typed, so a space at either end is part of the text. Repeat it for more than one prefix.
- `--scripts TEXT` is the start of the mod's script names, such as `TIDE_`. A Papyrus error that names one of those scripts is shown whole, with its `stack:` line. An error line counts only when it starts with its `[hh:mm:ss]` stamp, as Papyrus writes it (`[10:15:09] error: ...`); a line without the stamp is not shown as an error. You can use `--prefix` and `--scripts` together.
- `--logs-dir FOLDER` (or the environment variable `PAPYRUS_LOG_CHECK_LOGS`) is the folder whose `.zip` files are searched, oldest first. Zips in subfolders are not read. You can give one zip, folder or log as INPUT instead; then there is no date range.
- `--since` and `--until` pick zips by the day they were made, both days included. A zip's day comes from the `yyyymmdd-hhmmss` stamp in its name, or else the collector's manifest, or else the file time. `--verbose` says which one was used.
- `--max-lines N` shows only the first N lines per zip in the text report. The JSON report always holds every line.

This run searches three made-up collector zips for the made-up mod Tidewater Errand. The third zip is dated 2026-11-25, so the range leaves it out:

```
> python papyrus_log_check.py --logs-dir D:\TestLogs --prefix "[TIDE]" --scripts TIDE_ --since 2026-11-20 --until 2026-11-23
papyrus-log-check 0.6.3 by Richard Bejtlich - MIT - https://github.com/taosecurity/papyrus-log-check
prefix mode: D:\TestLogs, 2026-11-20 to 2026-11-23
  StarfieldLogs-20261120-101500.zip  1 lines
  StarfieldLogs-20261122-190000.zip  2 lines
Report: ...\out\prefix-run20261127-214609.txt
JSON:   ...\out\prefix-run20261127-214609.json
RESULT: FOUND, 3 lines in 2 of 2 zips (prefix [TIDE]: 2, scripts TIDE_: 1 lines in 1 errors), 1 left out by date
```

The first number in `RESULT:` and the count after each zip are every line shown, stack lines included. In `scripts TIDE_: 1 lines in 1 errors`, "lines" counts only the lines that name one of the scripts, and "errors" counts the Papyrus errors and warnings those scripts are named in, so it can be smaller than the zip's count.

The text report puts one line under each zip heading: the zip, the log and its line number, and the text.

```
== StarfieldLogs-20261120-101500.zip (2026-11-20 10:15:00, from name): 1 lines
StarfieldLogs-20261120-101500.zip  Papyrus.0.log:2  [10:15:09] [TIDE] quest started
== StarfieldLogs-20261122-190000.zip (2026-11-22 19:00:00, from name): 2 lines
StarfieldLogs-20261122-190000.zip  Papyrus.0.log:2  [19:00:03] [TIDE] stage 20: letter read
StarfieldLogs-20261122-190000.zip  Papyrus.0.log:3  [19:00:05] error: Property Letter on script TIDE_LetterScript attached to TIDE_Errand (0100080A) cannot be bound because <NULL form> is not the right type
```

The exit code is 0 when at least one line was found, 1 when none was (a mod that never logged, or a date range that leaves out every zip), and 2 for a refusal such as a bad date, `--prefix` together with `--rules`, or a `--logs-dir` folder with no `.zip` in it at all. A zip that can't be read is listed as SKIPPED with the reason, and the run goes on. When no zip in the range holds a Papyrus log that can be read (each one is SKIPPED or has no Papyrus log), nothing was searched, so the run stops with exit code 2 and an error that names the first zip, and writes no report. The same goes for an INPUT with no Papyrus log in it, such as a folder of zips given as INPUT instead of with `--logs-dir`. A run that exits 0 or 1 always ends stdout with the `RESULT:` line, so a script can read it.

### Time the gaps between a mod's lines

When a mod seems to stall, two more options of the prefix mode show where the time went. This run looks in a made-up collector zip for silences longer than 60 seconds, and times the quest from its first stage to its last:

```
> python papyrus_log_check.py --logs-dir D:\StallLogs --prefix "[TIDE]" --gaps 60 --between "quest started" "copper delivered"
papyrus-log-check 0.6.3 by Richard Bejtlich - MIT - https://github.com/taosecurity/papyrus-log-check
prefix mode: D:\StallLogs, any to any
  StarfieldLogs-20261122-190000.zip  3 lines, 1 gaps over 60 s, 1 pairs timed
Report: ...\out\prefix-run20261221-233226.txt
JSON:   ...\out\prefix-run20261221-233226.json
RESULT: FOUND, 3 lines in 1 of 1 zips (prefix [TIDE]: 3), 1 gaps over 60 s, 1 pairs timed
```

Under the zip's lines, the text report shows each gap and each pair with its two lines, and names a save that was loaded or made in between:

```
  GAP 212 s (3 min 32 s), Papyrus.0.log:3 to Papyrus.0.log:6; a save was loaded at line 5; the game was saved at line 4
      [19:00:40] [TIDE] stage 20: letter read
      [19:04:12] [TIDE] stage 30: copper delivered
  PAIR 249 s (4 min 9 s), Papyrus.0.log:2 to Papyrus.0.log:6; a save was loaded at line 5; the game was saved at line 4
      [19:00:03] [TIDE] stage 10: quest started
      [19:04:12] [TIDE] stage 30: copper delivered
```

- `--gaps SECONDS` lists each silence longer than SECONDS between two neighboring lines of the mod in one log (`--gaps 0` lists every silence above 0). All the `--prefix` and `--scripts` lines together count as one mod, so give one mod's names in each run. The time after the mod's last line is not a gap.
- `--between START END` takes two regexes, in any letter case, and times each line that matches START to the next line in the same log that matches END. Every line with a time stamp counts, not only the mod's. A START that comes again before an END leaves the earlier one listed as `NO END`, and so does a START with no END after it. The same regex for both times one matching line to the next. When a START has no END, the zip's line on screen and `RESULT:` say how many, as `1 starts without an end`.
- Times are clock time within one log file, and the game starts a new log at each restart. The clock runs while a save loads. The time on a log line has no date, so a time that goes back counts as past midnight, even when it was the PC's clock that was set back.
- Neither option changes the exit code. A gap is information, not a failure. The JSON report has them in `gaps`, `pairs` and `starts_without_end` under each zip.

`[` and `]` have a meaning in a regex: without backslashes, `[MyMod]` matches any one of the letters M, y, o and d, not the text `[MyMod]`. Put a backslash before each bracket in START and END (`--prefix` is plain text and needs none). This run on a made-up log works the same in Command Prompt and PowerShell:

```
> python papyrus_log_check.py --logs-dir D:\MyModLogs --prefix "[MyMod]" --between "\[MyMod\] quest started" "\[MyMod\] quest finished"
...
RESULT: FOUND, 3 lines in 1 of 1 zips (prefix [MyMod]: 3), 1 pairs timed
```

The same run without the backslashes finds the 3 lines but ends with `0 pairs timed`.

## Rule files

Each mod has one JSON rule file. [`examples/example-beacon.logrules.json`](examples/example-beacon.logrules.json) is a complete one for a made-up mod, and this one has the same shape:

```json
{
  "mod": "My Mod",
  "version": "1.2.0",
  "plugins": ["MyMod.esm"],
  "names": ["MyMod"],
  "prefix": "MYMOD:",
  "scripts": "^MYMOD_|\\bMYMOD_",
  "expect": [
    {"id": "setup", "re": "MYMOD: setup \\((new game|game loaded)\\), version {version}",
     "min": 1, "always": true,
     "show": "MYMOD: setup (new game / game loaded), version …",
     "means": "The mod writes this line at a new game and at every load."},
    {"id": "picked", "re": "MYMOD: picked target", "means": "The main feature ran."}
  ],
  "order": [["setup", "picked"]],
  "forbid": [
    {"id": "conflict", "re": "MYMOD: WARNING .* is also active", "means": "An older version is still enabled."}
  ],
  "ignore": [{"re": "Cannot call Delete\\(\\) on a None object", "why": "This error is harmless on cleanup."}]
}
```

| Field | What it means |
|---|---|
| `mod`, `version` | The report shows them. `{version}` in any regex is replaced by the version, and only the whole version matches: with version 1.0, a line that says 1.0.1, 1.0b, 1.0-beta, 1.0_2, 1.0+build2 or 11.0 is from another version. So is 1.0.0, so write the version in the rule file the way the log writes it. To accept more text around the version, put it in the regex right next to `{version}`: `{version}\\.\\d+` finds 1.0.345, and `2\\.{version}` finds 2.1.0. A wildcard such as `.*` or `\\S*` there doesn't count, and [some other forms](#what-version-does-not-cover) don't work either. A file ending counts as more of the version: to find MyMod-1.0.dll, write `MyMod-{version}\\.dll`. To make a wrong build show up as a FAIL, put `{version}` in an `expect` rule with `"always": true`, and leave it out of `prefix`. Without `always`, that rule is only NOT SEEN, and the mod can still be a PASS. A rule file that uses `{version}` but has no `version` is refused with exit code 2, unless `--set-version` gives one. |
| `plugins` | These are the mod's plugin files. If none of them is active in plugins.txt, the mod is NOT LOADED. `Starfield.esm` always counts as active, so a rule file about the game's own messages names it as its only plugin. The other official masters (the DLC, `SFBGS*.esm` and `BlueprintShips-<official>.esm`) count the same way when their file is in Data, so a rule file about a DLC's own messages names that DLC's master. In a rule file that also names other plugins or DLLs, official masters don't count: one of the others must be loaded. |
| `dlls` | These are the DLL names of an SFSE plugin. Without a DLL listing, `.dll` files in the input count as installed. Give `plugins`, `dlls` or both. |
| `logs` | These are log file names to check instead of the Papyrus logs, for example `["my_sfse_plugin.log"]`. |
| `names` | These are words to look for in the input's name. A match shows as "named in note" in the summary. |
| `prefix` | This required regex matches the mod's own log lines. If nothing matches anywhere, the mod never logged. With `{version}` in it, the lines of another build don't count as the mod's, so an `always` rule doesn't FAIL for a wrong build: it is NOT SEEN, or even PASS when its own regex matches the other build's line. |
| `scripts` | This regex matches the mod's script names. Papyrus errors whose message or stack matches it count as the mod's errors. |
| `expect` | These are lines that should appear. Each has an `id`, a regex `re`, an optional `min` (default 1) and an optional `always` (the line must appear whenever the mod logged at all; it must be `true` or `false` without quotes). |
| `order` | Each entry lists `expect` ids whose first lines must appear in that order. |
| `forbid` | These are lines that must not appear. Each has an `id` and a regex `re`. A forbid rule fails on any matching line, so it can't have `min` or `always`: the rule file is refused with a message that names the rule. |
| `explain` | These are lines worth knowing about, which don't fail the mod. Each has an `id`, a regex `re` and a `means` that says what the line means. The starter rule pack is made of them. An explain rule can't have `min` or `always`, except `"min": 1` and `"always": false`, which say what it does anyway and change nothing. |
| `ignore` | These regexes (or `{"re", "why"}` pairs) match errors of the mod's scripts that are known and harmless. |
| `show`, `means` | These hold free text for people. The report prints `means` when a rule isn't PASS. Other fields, such as the pack's `about` and `source`, are notes for people and are not read. |

Regexes use Python syntax and match anywhere in a log line. Double the backslashes in JSON. Papyrus sometimes changes the case of a string it has seen before ("Started" can come out as "started"), so use `(?i:...)` around such words. An `expect` rule that found nothing gets a hint about this; a `forbid` or `explain` rule gets none, so use `(?i:...)` there from the start.

The example log has a script error from Example Beacon (`Cannot call Delete() on a None object`), and the beacon's rule file lists it under `ignore`. That is why the Example's error is not held against the mod, and the full report ends with this "Package checks" part:

```
Package checks
  The input has no crash logs, Windows crash events or suspended stacks.
  Info: Papyrus.0.log has 1 error(s) and 1 warning(s) from other scripts (the base game or other mods). They are not counted.
```

### What `{version}` does not cover

If your rules use `{version}` with only words, spaces and backslashed brackets around it, as `version {version}` does, only the first two points below concern you, and "What stands after your own text" too if a word follows it. The examples use version 1.0. "Wrong PASS" means a rule accepts a line it shouldn't, so a wrong build can pass. "Wrong FAIL" means it misses the line of the right build (an `always` rule then FAILs). The two points about `forbid` rules say what happens to the rule.

- **Text after a space (wrong PASS):** `version {version}` also finds "version 1.0 beta". If the version ends the line, write `version {version}$`, which doesn't.
- **Text joined to the version (wrong FAIL):** a hyphen or a plus sign with a letter or digit after it, and any underscore, count as more of the version. So `MyMod {version}` doesn't find "MyMod 1.0-started", and `MM_{version}` doesn't find "MM_1.0_Main". Put the joined text in the regex: `MyMod {version}-started`, `MM_{version}_Main`.
- **Square brackets without backslashes (wrong PASS or wrong FAIL):** a regex reads them as a list of characters. So the prefix `[MyMod {version}]` matches almost every line, an `always` rule then FAILs even when the mod never logged, and `[MyMod {version}-beta]` is refused as a bad regex with exit code 2. Write `\\[MyMod {version}\\]` and `\\[MyMod {version}-beta\\]`.
- **A wildcard right before `{version}` (wrong PASS):** with version 2, `started.*{version}` also finds 1.0-2, 1.0b2, 1.0+2 and 1.0_2. Put what the log has right before the version after the wildcard, such as a space: `started.* {version}` finds none of them.
- **Optional text with a wildcard right after it (wrong FAIL):** `{version}(\\.\\d+)?.*ready` finds 1.0 but not 1.0.345. Put what the log has there between the two, such as a space: `{version}(\\.\\d+)? .*ready` finds both. A list of characters with a wildcard right after it is the same: `{version}[\\d.]+.*ready` doesn't find 1.0.345, and `{version}[\\d.]+ .*ready` does.
- **Optional text with a wildcard right before it (wrong FAIL):** `game.*(2\\.)?{version}` finds "game is 1.0" but not "game is 2.1.0". Put what the log has there between the two here too: `game.* (2\\.)?{version}` finds both.
- **Optional text on a line that names another version first (wrong FAIL):** `version {version}(\\.\\d+)?` doesn't find "updated from version 1.0-beta to version 1.0.345". Add the word that stands before the right one: `to version {version}(\\.\\d+)?` finds it.
- **Letters and digits after the version (wrong PASS):** `\\w*` counts as your own text, unlike `.*` and `\\S*`, so `{version}\\w*` finds 1.0b too. So does a list of characters such as `[ -~]*` or `[\\w. ]*`: `{version}[ -~]*ready` finds "1.0.1 ready" too.
- **What stands after your own text (wrong PASS):** it isn't checked, so `version {version} beta` finds "version 1.0 beta2" too, and `{version}\\.\\d+` finds 1.0.345b.
- **Optional text after `{version}` inside `(?!...)` (a `forbid` rule: wrong FAIL):** this is not supported in a rule for any other version. As a `forbid` rule, `version (?!{version}(\\.\\d+)?\\b)\\d` also finds 1.0.345, so the right build is a FAIL. Write `version (?!{version}\\b)(?!{version}\\.\\d)\\d` instead: it leaves 1.0 and 1.0.345 alone and finds 1.1 and 1.0b. If your log never adds to the version, `version (?!{version}\\b)\\d` is enough.
- **The version's own digits after `(?!...)` (a `forbid` rule: wrong PASS):** as a `forbid` rule for any other version, `version (?!{version}\\b)1\\.\\d` finds 1.1 but not 1.0.1, so that wrong build is a PASS. End the rule with `\\d` instead of the digits: `version (?!{version}\\b)\\d` finds both.
- **The `(?a)` flag (wrong PASS):** with it, `{version}\\b` finds 1.0.1 too. Leave the flag out.

## Results

Each mod gets one of five results:

- **NOT LOADED** means none of its plugins is active in plugins.txt and none of its DLLs is installed. Nothing else is checked. The report says which check it was: plugins.txt for a rule file that names only plugins, the input's list of SFSE plugin DLLs for one that names only DLLs, or both, and the Data plugin list for one that names only official masters. The JSON gives the same sentence in `not_loaded_reason`.
- **NOT SEEN** means no line matches `prefix` and no rule passed. Usually the mod's features weren't tested, or the debug lines don't reach the log.
- **FAIL** means at least one rule failed.
- **FOUND** means no rule failed, but at least one `explain` rule matched. Read its lines in the report. It doesn't change the exit code. A mod that never logged stays NOT SEEN even when an explain rule matched (its FOUND lines are still in the report), unless its rule file has only explain rules, as the starter pack's files do. For a mod that stays NOT SEEN this way, the screen and the report's summary show `NOT SEEN (N found)`, where N is the number of lines its explain rules found (a line two rules match counts twice). The JSON status stays `NOT SEEN`, and each checked mod has the number in `explain_found`.
- **PASS** means the mod logged and no rule failed. Some rules may still be NOT SEEN.

For example, [`examples/example-quiet.logrules.json`](examples/example-quiet.logrules.json) is for a made-up mod that never logged in the example log, but its explain rule matches two of the log's lines:

```
> python papyrus_log_check.py examples\Papyrus.0.log --rules examples\example-quiet.logrules.json
papyrus-log-check 0.6.3 by Richard Bejtlich - MIT - https://github.com/taosecurity/papyrus-log-check
Papyrus.0.log
  NOT SEEN (2 found) Example Quiet 0.2.0
Report: ...\out\logcheck-20261109-095824-run20261122-191459.txt
JSON:   ...\out\logcheck-20261109-095824-run20261122-191459.json
```

Each rule gets its own result:

- An **expect** rule passes when its line is found at least `min` times. It fails when an `always` line is missing, or when the line is found fewer than `min` times. It is NOT SEEN when the line isn't found at all, which usually means the feature wasn't tested.
- An **order** rule passes when all its lines are found in order, and fails when they are found out of order. It is NOT SEEN when some of them aren't found.
- A **forbid** rule fails when its line is found. It passes when the line isn't found and the mod logged, and it is NOT SEEN when the mod never logged.
- An **explain** rule is FOUND when its line is found, and never fails. Like a forbid rule, it passes when the line isn't found and the mod logged, and it is NOT SEEN when the mod never logged.
- The **script errors** check fails when an `error:` line names the mod's scripts, and passes when none does.

Warnings that name the mod's scripts are listed, but they don't fail the mod. Errors from other scripts (the base game, other mods), and errors on a mod's `ignore` list, are only counted.

Text from the logs, rule files and manifest is shown with control characters as `\xNN`, so escape codes hidden in a shared log can't change your terminal.

FLAG lines at the end of the report aren't tied to one mod. They report crash logs in the input, Windows crash and hang events, warnings from the log collector, and suspended-stack lines, which mean the Papyrus engine was falling behind.

The tool's report is a reading aid for mod authors and testers, not a verdict on the mod.

## Troubleshooting

When a run doesn't do what you expect, turn on the troubleshooting log. `--verbose` prints it on stderr, with each line starting `log: `. `--log FILE` writes it to a file you name, which is overwritten on each run.

The log says what was read (the input, how many logs, plugins.txt, the manifest), each rule file and what it holds, which mods were left out because their plugin isn't loaded, and each mod's result. When a run stops, it holds the full error. The report and the summary are the same with or without it.

`--log` refuses a name that would overwrite an input: a Papyrus log, the zip, a rule file or anything inside the input folder. This is the log of the Example run:

```
> python papyrus_log_check.py examples\Papyrus.0.log --rules examples\example-beacon.logrules.json --verbose
papyrus-log-check 0.6.3 by Richard Bejtlich - MIT - https://github.com/taosecurity/papyrus-log-check
log: papyrus-log-check 0.6.3 by Richard Bejtlich - MIT - https://github.com/taosecurity/papyrus-log-check; Python 3.13.15 on win32
log: arguments: examples\Papyrus.0.log --rules examples\example-beacon.logrules.json --verbose
log: input: log file examples\Papyrus.0.log: 1 files, 1 Papyrus log(s), plugins.txt none, manifest none
log: rule file examples\example-beacon.logrules.json: mod Example Beacon 1.0.0, 3 expect, 1 forbid, 1 order, 0 explain rule(s)
log: Papyrus errors and warnings: 2
log: Example Beacon: PASS (plugin unknown, 2 mod log line(s))
log: wrote ...\out\logcheck-20261109-095824-run20261120-220538-3.txt and ...\out\logcheck-20261109-095824-run20261120-220538-3.json; overall OK
...
```

## Known limits

These are known and left as they are. None of them changes a result in normal use.

- The prefix mode's date range picks whole zips by their date. A Papyrus line carries only a time of day, so lines can't be filtered by day. When the collector packed the same log in two zips, its lines show under both.
- `--prefix` and `--scripts` are plain text. There is no regex form, and the prefix mode doesn't read a mod's rule file for its prefix.
- Hidden text characters in a name are not escaped: bidi marks (U+202A to U+202E, U+2066 to U+2069, U+200E, U+200F), zero-width characters and U+FEFF. A name that holds one can reorder or hide text on its own line in the report, but it can't add a line.
- On stderr, an error message escapes control characters but does not join a line break inside a zip entry name, so a made-up entry name can add a line to an error message. The report and stdout don't have this.
- The `--log` check that the file isn't an input compares real paths in the letter case of the system. On a case-insensitive Linux or macOS drive, or with a hard link, it can miss that `--log` names an input.
- Two Papyrus logs with the same name in different subfolders show under one name, and their counts are added. A collector zip or a game log folder holds one log of each name.
- `"min": true` in a rule counts as a minimum of 1.
- A `manifest.json` nested about 990 levels deep stops the run with exit code 2 and "This is a bug". No collector writes such a file.
- A quantifier right after `{version}` in a rule skips the search for the same line with another version, without a message.

## Privacy

It runs offline and only reads the files you give it. It writes nothing but its two report files (and the troubleshooting log, if you ask for one). It never looks up your user name, computer name or anything else about your PC.

Reports quote lines from your logs (and, if your log zip has a collector's manifest, its user and computer names), so read a report before you post it. [PRIVACY.md](PRIVACY.md) has the details.

## Tests

```
python -I tests/test_papyrus_log_check.py
python -I tests/test_shared_cases.py
```

The tests build small made-up logs, folders and zips, so no game files are needed. The second file runs the shared test cases in `tests/shared` (output paths, damaged input files and text that must not reach the terminal raw). The GitHub workflow runs them on Windows and Linux.

## Found a mistake?

Open an issue: https://github.com/taosecurity/papyrus-log-check/issues

## Credits and License

papyrus-log-check was made by Richard Bejtlich and built with [Claude Code](https://claude.com/claude-code). It uses only the [Python](https://www.python.org/) standard library.

It is released under the MIT License; see [LICENSE](LICENSE). Changes are listed in [CHANGELOG.md](CHANGELOG.md).
