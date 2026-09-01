# Mazak Tools

> 📖 **Public showcase.** This repo holds only this README and the
> screenshots below — no source code. The app itself lives in a private
> repository; the write-up here documents its architecture and behavior
> in full. See the companion project, **[MLS-PC](https://github.com/FuzzBC/aerosoft_mls-showcase)**.

A single-file Windows desktop app (HTA) for a Mazak CNC shop floor: pushes
`.eia` programs from the office network onto a machine's own folder with
automatic tool/correction matching and a backup-before-overwrite safety net,
and estimates a program's cycle time from G-code alone, without ever running
it on the machine.

Two modules, one app: **Transfer Program** and **Calculare Timp** (Time
Calc), sharing one config file and one machine-reachability engine.

## Screenshots

| | |
|---|---|
| ![Transfer Program](docs/screenshots/01-transfer-program.png) **Transfer Program** — old (machine) vs. new (network) program lists, per-machine tabs | ![Suggestion match](docs/screenshots/02-suggestion-match.png) **Name-similarity suggestion** — picking the old file auto-highlights its likely network replacement |
| ![Tool/op matching](docs/screenshots/05-tool-op-matching.png) **Tool & operation matching** — T-numbers renumbered, H/R corrections carried forward from the old program by name | ![Confirm transfer](docs/screenshots/06-confirm-transfer.png) **Confirm dialog** — per-row, even per-correction, include/exclude before anything is written |
| ![Transfer result](docs/screenshots/07-transfer-result.png) **Result** — exact backup path and destination path, full change log | ![Machine picker](docs/screenshots/03-calculare-timp-machine.png) **Calculare Timp** — pick a configured machine (G53 rapids, rotary speed, clamp penalty) |
| ![Cycle time report](docs/screenshots/04-cycle-time-report.png) **Cycle time report** — per-operation feed/rapid/total time, exportable | |

All screenshots are from a throwaway local demo configuration (see
[Demoing it yourself](#demoing-it-yourself)) — no real machine, network path,
or program shown above is a production one.

## What it does

**Transfer Program.** Two panes: the program currently sitting on a
machine's own folder ("Program Vechi") and the network folder with the
current revisions ("Program Nou"). Selecting the old file scores every file
and folder in the current network view by name similarity and highlights
the best match above a 0.60 threshold — usually the newer revision of the
exact same program. Once both are picked, the app parses each file's tool
header and per-operation correction blocks and shows what would actually
change: which physical tools carry over by name (keeping the *old*
program's H/R offsets, since those are what's actually indexed on that
machine's tool table), which are brand new, and which operations match by
number or by name. Nothing is written until you confirm — and the confirm
dialog lets you exclude individual rows, or just one correction (H or R)
off an otherwise-included tool, before anything touches disk. Overwriting a
same-named file always makes a timestamped backup first.

**Calculare Timp.** A 4-step wizard — machine, program, rapid/feed
override, report — that walks a `.eia` file and estimates cycle time
without touching the machine: rapid moves are timed from the machine's
configured G53 axis distances and rotary speed, feed moves from the
program's own F-words, and a per-clamp-operation penalty (M46/M47) is added
in. The result is a per-operation and total time breakdown, exportable as
`.txt`.

## Repository layout

`README.md` and `docs/` (this file, the screenshots) sit at the repo root;
the actual runnable app is self-contained in the **`Mazak Tools/`**
subfolder — copy that one folder anywhere and it runs as-is.

Everything lives in one file: **`Mazak_Tools.hta`** (~3,000 lines of HTML +
CSS + JScript, no build step, no external dependencies — open it and it
runs). `scriptRes/` holds the two config files it reads on startup, and
`_bkp/` / `_log/` are runtime output (git-ignored — see below). All four
are siblings of the `.hta` itself — the app resolves every path relative
to its own location, so this subfolder can be moved or copied as a whole
without editing anything.

```
Mazak Tools/                 the actual app — copy this folder as a whole
  Mazak_Tools.hta             the entire app
  scriptRes/
    CNC_Programs.ini          machine list + network root (see Configuration)
    CNC_SkipPrograms.ini      program-name blacklist, hides names from every list
  _bkp/                       automatic pre-overwrite backups (runtime, not committed)
  _log/                       CNC_TransferLog.txt, one line per transfer (runtime, not committed)
docs/screenshots/             README images
README.md
```

## How it works

### Config: `CNC_Programs.ini`

A hand-editable INI-ish text file (`:` for comments), parsed by
`APP.ini.parse()` on every load/refresh:

```ini
CNC_NETWORK_PROGRAMS=\\server\share\CNC\Programs

[1]
CNC_NAME=MZ-INTEGREX-01
CNC_DIR=\\server\share\CNC\Programs\MZ01
CNC_G53_DIST_XYZ=1000,400,150
ROTARY_DEG=1500
CLAMP_SECS=1
TIME_CORR=1.0
```

| Key | Scope | Meaning |
|---|---|---|
| `CNC_NETWORK_PROGRAMS` | global, once | Root folder for "Program Nou" — the office network's current revisions |
| `[N]` | per machine | Menu number (1–999); order of appearance is the display order |
| `CNC_NAME` | per machine | Label shown on chips/cards/the Calc machine picker |
| `CNC_DIR` | per machine | The machine's own program folder — used as "Program Vechi" **and** as the file list Calculare Timp reads from |
| `CNC_G53_DIST_XYZ` | per machine | Rapid travel distance in mm for X,Y,Z (default `1000,400,150`) — feeds the cycle-time rapid estimate |
| `ROTARY_DEG` | per machine | Rotary axis rapid speed, deg/min (default `1500`) |
| `CLAMP_SECS` | per machine | Fixed seconds added per M46/M47 clamp op (default `1`) |
| `TIME_CORR` | per machine | Multiplier applied to the final total (`1.11` = "the real machine runs 11% slower than the math says"; default `1.0`) |

If the file is missing, the app writes this exact template on first launch
and asks you to fill it in — no machine list ships in the repo.

### Machine reachability — ping, then read

Every configured machine (and the network root) gets checked the same way,
via `APP.net`, before anything is shown as usable:

1. If the path is **not** a UNC path (`\\server\share\...`) — a local
   folder or mapped drive — it's "online" the instant `FolderExists()`
   says so. No network round trip to wait on.
2. If it **is** UNC, the host is pinged first: `ping.exe -n 1 -w 1000
   <host>`, run asynchronously (via `WshShell.Exec` polled through
   `setInterval`, since HTA/JScript has no `Sleep`) and hard-killed if it's
   still running 100ms past its own timeout. A dead host fails in ~1
   second — it never falls through to a raw `FolderExists()` call on a
   share that isn't there, which is the actual slow path: SMB's own
   connect timeout is 20+ seconds, and that call is synchronous, so it
   would freeze the whole UI for however long Windows felt like waiting.
3. Only once the ping succeeds does the code call `FolderExists()` on the
   share itself — the host being up doesn't guarantee the share is.

The whole machine list is checked **sequentially**, one host at a time —
deliberately not in parallel, so a long machine list never spawns a burst
of `ping.exe` processes at once. This logic is checked automatically on
every load and on every click of the Refresh icon, no separate "check
online" step to remember.

### Parsing a `.eia` program

`APP.parse` reads two things out of a program's raw text, both driven by
Mazak's own macro calls rather than a general G-code grammar:

- **Tool header** (`parseToolHeader`): every line before the first `G17`
  containing `G65` and `P9500` is a tool definition —
  `G65P9500 T<n> H<h> R<r> M1 (<name>) I<index>`. The name comes from the
  parenthetical comment; `T` is the physical tool number, `H`/`R` the
  length/radius correction register numbers.
- **Operations** (`parseOperations`): a comment line starting `(*` marks an
  operation boundary — `(* <num>-<name> )` — and the app scans forward for
  that operation's own `G65 ... P9602 H<h> R<r>` line, which carries its
  length/radius correction.

Token extraction (`getTok`) is a small hand-rolled scanner, not a regex: it
finds a bare letter (not preceded by another letter/digit, so `H` in
`WORKH` doesn't match) and reads the run of digits/`.`/leading `-` after
it, preserving the source's own formatting so a rewritten line changes only
the value, not the token's original width or precision.

### Matching old ↔ new, and rewriting

`APP.match` pairs up the old and new tool/operation lists:

- **Tools** match by **name** (case-sensitive comment text) — a tool
  physically re-numbered between revisions is still recognized as "the
  same tool" as long as its comment name didn't change, and its H/R
  corrections (which live on that specific machine's control) are carried
  forward from the *old* file rather than overwritten with the network
  copy's placeholder values. A network tool with no name match is flagged
  "scula nouă" (new tool) and keeps its own H/R with an editable T.
- **Operations** match **exactly** (same number *and* name), then by
  **name alone** if the number changed, and otherwise are flagged
  "operație nouă" (new operation).

The transfer itself (`runTransfer`) rewrites only the specific tokens that
changed — `T` in each `G65P9500` line, `H`/`R` in both the header and the
matching `P9602` line — via targeted regex substitution on that exact
line, never a full-file re-serialization. If the destination filename
already exists, it's copied to `_bkp/<name>_<timestamp>.EIA` first; the
transfer result screen reports the exact backup path and destination path
used.

### Cycle time estimate

Calculare Timp reuses the same `.eia` parser's operation list and, for
each motion line, classifies it as rapid (`G00`) or feed (`G01`/arcs with
an `F` word) and accumulates time from:

- **Rapid**: travel distance ÷ the machine's configured `G53` XYZ rapid
  rate, or the rotary deg/min rate for an axis move measured in degrees.
- **Feed**: travel distance ÷ the line's own `F` value (respecting the
  step-3 override percentage you pick, e.g. "R10 / 100%" scales the rapid
  rate table, the feed override scales every F).
- **Clamp penalty**: a fixed `CLAMP_SECS` added per `M46`/`M47` line.
- **Time correction**: the whole total is finally multiplied by
  `TIME_CORR`, the per-machine fudge factor for "the math says X, the
  real machine takes X × 1.1" kind of drift.

The report breaks this down per operation as well as summed, and can be
exported as `.txt`.

## Requirements

- Windows, with `mshta.exe` present (it ships with every Windows version
  Mazak controls run alongside) — double-click the `.hta` file to run it.
- No install, no build step, no external runtime. Everything is done via
  `Scripting.FileSystemObject`, `WScript.Shell`, and `ADODB.Stream`
  (ActiveX components built into Windows), which is also *why* it has to
  be an `.hta` and not a plain web page — a browser sandbox doesn't expose
  any of those.
- If Windows flags the file with a "this file came from another computer"
  security warning after copying it (Mark-of-the-Web on the zone
  identifier), right-click → Properties → **Unblock** before opening it.

## Demoing it yourself

Nothing above needs a real machine. Point `Mazak Tools/scriptRes/CNC_Programs.ini`
at two local folders instead of `\\server\share\...` paths — non-UNC paths
skip the ping and are "online" the instant the folder exists — and drop a
couple of `.eia` files with `G65P9500`/`G65 P9602` blocks in them (see
[How it works](#parsing-a-eia-program) for the exact syntax the parser
looks for). That's exactly how the screenshots above were produced: a
throwaway config under a temp folder, two machines, three sample programs,
never touching this repo's own `Mazak Tools/scriptRes/CNC_Programs.ini`,
which ships as the same empty template the app writes on first run.

## Notes / known rough edges

- `CNC_SkipPrograms.ini` hides names app-wide (both panes, both modules) —
  files aren't touched on disk, they're just filtered out of every list.
- The "T final" input on an unmatched tool accepts digits only, live-
  filtered as you type/paste.
- Backups accumulate in `_bkp/` forever — there's no retention/cleanup
  policy, so periodically clearing old ones is a manual housekeeping task.

## Credits

Built by **Pamfile Cristian Ștefan** for Aerostar's Mazak CNC shop floor.
