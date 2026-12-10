# Mazak Tools

> 📖 **Public showcase.** This repo holds only this README and the
> screenshots below — no source code. The app itself lives in a private
> repository; the write-up here documents its architecture and behavior
> in full. See the companion project, **[MLS-PC](https://github.com/FuzzBC/aerosoft_mls-showcase)**.

A single-file Windows desktop app (HTA) for a Mazak CNC shop floor: pushes
`.eia` programs from the office network onto a machine's own folder with
automatic tool/correction matching and a backup-before-overwrite safety net,
estimates a program's cycle time from G-code alone, builds the tool list a
machine needs for a batch of programs, and lets you inspect (and, on the
machine's own copy, correct) a program's tools, corrections and M0 stops
without opening a text editor.

Four modules, one app: **Transfer Program**, **Calculare Timp** (Time
Calc), **Lista Scule** (Tool List) and **Vizualizare Program** (Program
Viewer), sharing one config file and one machine-reachability engine. The
modules are tabs in the top bar, so the whole width of the screen is left
for the work itself; the `📁 Folder Backup` button sits on the right of the
same bar.

## Screenshots

| | |
|---|---|
| ![Transfer Program](docs/screenshots/01-transfer-program.png) **Transfer Program**: old (machine) vs. new (network) program lists, per-machine tabs | ![Suggestion match](docs/screenshots/02-suggestion-match.png) **Name-similarity suggestion**: picking the old file auto-highlights its likely network replacement |
| ![Tool/op matching](docs/screenshots/03-tool-op-matching.png) **Tool & operation matching**: T-numbers renumbered, H/R corrections carried forward from the old program by name | ![Confirm transfer](docs/screenshots/04-confirm-transfer.png) **Confirm dialog**: per-row, even per-correction, include/exclude before anything is written |
| ![Transfer result](docs/screenshots/05-transfer-result.png) **Result**: exact backup path and destination path, full change log | ![Calculare Timp](docs/screenshots/06-calculare-timp.png) **Calculare Timp**: program list on the left, a narrow speed column (R1/R2/R10, Avans −/+ and presets) right next to it |
| ![Cycle time report](docs/screenshots/07-cycle-time-report.png) **Cycle time report**: per-operation feed/rapid/total time, M0 stops inline, recalculated live | ![Lista Scule](docs/screenshots/08-lista-scule.png) **Lista Scule**: up to 5 programs (P1–P5), magazine map of used / free pockets |
| ![Lista Scule tool table](docs/screenshots/09-lista-scule-program.png) **Lista Scule, tool table**: every tool with a ✓ under each program (P1–P5) that uses it | ![Vizualizare Program](docs/screenshots/10-vizualizare-program.png) **Vizualizare Program**: tools (T / index / H / R), operations and M0 stops of any program |
| ![Vizualizare edit](docs/screenshots/11-vizualizare-edit.png) **Edit mode** (machine copies only): the program list hides behind one context bar, changed values turn yellow with a counter, M0 stops are switches; saved with a backup and an `Editat` stamp | |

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

**Calculare Timp.** One screen: pick a machine **or the network
programs root**, pick a program from the list (network sources are browsed
folder by folder, with breadcrumbs and a filter), and the report appears
underneath. Right of the program list is a narrow speed column: rapid as
a segmented R1 / R2 / R10 switch, feed override (Avans) as a −/+ stepper
from 10% to 200%, and presets 50 / 80 / 100 / 120 / 150%. Every click
recalculates the report on the spot, with no "Next" steps. Rapid moves are timed from the machine's configured G53 axis
distances and rotary speed, feed moves from the program's own F-words, and
a per-clamp-operation penalty (M46/M47) is added in. When a network program
is picked, the timing parameters come from the selected (or first online)
machine. The report breaks the time down per operation and in total, lists
the program's tools, shows every **M0 stop** (with its operator message)
inline as a `STOP` row where it occurs, and exports as `.txt`.

**Lista Scule.** Pick a machine and tick up to **5 programs** you are
about to run (a sixth tick is refused with a short message). Each ticked
program gets a short name, **P1..P5**, in the order you ticked it, shown in
the list and as chips above the magazine. The view updates as you tick:

- a **magazine map**: one small box per pocket (`1..MAGAZINE_SIZE`, ten per
  row), marked used or free, so the free pockets are visible at a glance;
  any T above the magazine size is flagged;
- a **tool table**: one row per T number with its name or names, and a ✓
  column for each of P1..P5 that uses it.

The whole view is laid out for printing (`Printează Lista Scule`, black and
white), so it can go to the machine on paper. Tools come from the same `G65 P9500` header the transfer
parser reads.

**Vizualizare Program.** A viewer for any program, on a machine or
anywhere under the network root: its tools (name, index, T, H, R), its
operations with their H/R corrections, and every M0 stop with its message,
including which stops sit at the start or end of an operation. `Deschide
extern` opens the file in its default editor (Notepad as fallback). For
programs **on the machine** there is an **Edit** mode. Entering it hides
the program list and replaces it with one yellow context bar (machine,
file, a `‹ Programe` way back, `Anulare` / `Salvează`), so the editor gets
the full width. Change a tool's T/H/R, an operation's H/R, or add, reword
or remove the M0 stop at the start and at the end of each operation (M0
stops are on/off switches). Every changed value turns yellow and a counter
shows how many changes are pending; leaving or cancelling asks for
confirmation only if something changed. `Salvează` re-reads the file,
refuses to write if it changed since it was opened, backs it up to `_bkp/`
first, and then rewrites only the lines that changed. Network copies are
always read-only here.

Every saved edit also stamps the program with a comment line,
`( Editat Mazak Tools : HH:MM DD.MM.YYYY )`, right under the
`( Mazak Transfer Program : ... )` line that a transfer writes below the
tool header (or under the last tool line if the program was never
transferred). Editing the same program again updates that one line in
place instead of adding another, and the viewer shows an `EDITAT` badge
with the date on edited programs.

## Repository layout

`README.md` and `docs/` (this file, the screenshots) sit at the repo root;
the actual runnable app is self-contained in the **`Mazak Tools/`**
subfolder — copy that one folder anywhere and it runs as-is.

Everything lives in one file: **`Mazak_Tools.hta`** (~4,100 lines of HTML +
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
MAGAZINE_SIZE=40
```

| Key | Scope | Meaning |
|---|---|---|
| `CNC_NETWORK_PROGRAMS` | global, once | Root folder for "Program Nou" — the office network's current revisions |
| `[N]` | per machine | Menu number (1–999); order of appearance is the display order |
| `CNC_NAME` | per machine | Label shown on the machine buttons in every module (a pill with an online/offline dot) |
| `CNC_DIR` | per machine | The machine's own program folder — used as "Program Vechi" **and** as the file list Calculare Timp reads from |
| `CNC_G53_DIST_XYZ` | per machine | Rapid travel distance in mm for X,Y,Z (default `1000,400,150`) — feeds the cycle-time rapid estimate |
| `ROTARY_DEG` | per machine | Rotary axis rapid speed, deg/min (default `1500`) |
| `CLAMP_SECS` | per machine | Fixed seconds added per M46/M47 clamp op (default `1`) |
| `TIME_CORR` | per machine | Multiplier applied to the final total (`1.11` = "the real machine runs 11% slower than the math says"; default `1.0`) |
| `MAGAZINE_SIZE` | per machine | Number of pockets in the tool magazine; Lista Scule lists the free T numbers from `1` to this value (default `0` = not set, free list hidden) |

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
- **Feed**: travel distance ÷ the line's own `F` value, scaled by the
  Avans override you pick (the R1/R2/R10 switch scales the rapid rate
  table, the Avans percentage scales every F).
- **Clamp penalty**: a fixed `CLAMP_SECS` added per `M46`/`M47` line.
- **Time correction**: the whole total is finally multiplied by
  `TIME_CORR`, the per-machine fudge factor for "the math says X, the
  real machine takes X × 1.1" kind of drift.

The report breaks this down per operation as well as summed, and can be
exported as `.txt`.

### Tool list — `Lista Scule`

For every ticked program (at most 5) the header is scanned once (`mzPreScanTools`, the
same `G65 P9500` reader Calculare Timp uses) and cached, so ticking and
unticking is instant. The cached lists are merged by T number (`tlMerge`):
one row per T with every distinct tool name seen for it, so two programs
calling different tools on the same T stand out. The free list is
simply every number from 1 to the machine's `MAGAZINE_SIZE` that no ticked
program uses. The tool index (`I`) is deliberately ignored here, since only
the T number decides the magazine pocket.

### Program viewer and M0 editing — `Vizualizare Program`

The viewer reuses the two existing parsers (tool header and
`(* N-NAME )` operations) and adds an M0 scan that reads stops exactly the
way Calculare Timp does: an `M0` / `M00` line (a sequence number in front
is fine), with the message taken from a comment on that line or on the
next comment-only line. Inside each operation it builds a map of real
**work moves** (axis words while the modal motion is G1/G2/G3 or a canned
cycle; G0 rapids and G53 moves don't count) so that it can tell an M0
*before the first cut* from an M0 *after the last cut*. Those two are the
ones Edit mode manages; any stop in between is shown but left alone.

On save, changes are applied as line-targeted edits, the same way the
transfer does it: `T` only in the header line (a `T` inside the program
body is never touched), `H`/`R` in the header or the operation's `P9602`
line, and M0 blocks inserted or removed bottom-up so line numbers stay
valid. An M0 is written as `M0` plus a `( : message )` line; brackets and
line breaks in the message are stripped so they can't break the comment.
The `Editat Mazak Tools` stamp is found by pattern in the first 200 lines
and rewritten in place, so repeated edits never stack up stamp lines.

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
throwaway config under a temp folder, two demo machines (`MZ-DEMO-01`,
`MZ-DEMO-02`) and a handful of invented `DEMO-*` programs with a few M0
stops, plus newer revisions of some of them in a fake network tree,
never touching this repo's own `Mazak Tools/scriptRes/CNC_Programs.ini`,
which ships as the same empty template the app writes on first run.

## Notes / known rough edges

- `CNC_SkipPrograms.ini` hides names app-wide (both panes, both modules) —
  files aren't touched on disk, they're just filtered out of every list.
- The "T final" input on an unmatched tool accepts digits only, live-
  filtered as you type/paste.
- Calculare Timp's report no longer has its own Print button (Lista
  Scule has one); use Export .TXT for a copy of the report.
- Backups accumulate in `_bkp/` forever (Transfer and Vizualizare Program
  edits both write there) — there's no retention/cleanup
  policy, so periodically clearing old ones is a manual housekeeping task.

## Credits

Built by **Pamfile Cristian Ștefan** for Aerostar's Mazak CNC shop floor.
