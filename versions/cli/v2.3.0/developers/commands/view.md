# View, screen, events

```bash
s32 --loopback view state
s32 --loopback view nav racks
s32 --loopback view index 3
s32 --loopback view back
s32 --loopback screen png /tmp/oled.png
s32 --loopback watch 2000
```

## View

| Command | What it does |
|---------|--------------|
| `view state` | The screen, highlighted row, Back depth and context (rack, device, knob, macro, bank) |
| `view nav MENU [RACK [DEVICE]] [part=NAME] [pot=N] [macro=N] [lfo=N] [index=N\|row=N\|step=N [field=NAME]\|layer=N]` | Opens a screen. `RACK` (`1`–`8`) and `DEVICE` (`1`–`10`) pick the rack and device it shows, or `none`. `index=N` highlights row `N` (from `1`); on a Step Seq or Euclid, `row=N` opens its **SETTINGS** row, `step=N` a Step Seq step and `layer=N` a Euclid layer (one target key per line). `step=N field=NAME` opens that step's parameters with `NAME` highlighted. `part=NAME` picks the bank (`knobs`, `lfos`, `rack1`…`rack8`), `pot=N` the knob (`1`–`32`), `macro=N` the macro (`1`–`4`) and `lfo=N` the LFO (`1`–`16`) |
| `view index N` | Moves the highlight to row `N` (from `1`); what a row is depends on the screen (see below) |
| `view back` | Like pressing **Back** once |

`view nav` replaces the current screen without adding a Back step. Back from there goes to Perform. A row number past the end is an error and the screen stays.

```bash
s32 --loopback view nav perform
s32 --loopback view nav s32-lfo index=3
s32 --loopback view nav device-params 1 2
s32 --loopback view nav device-params 1 2 row=3
s32 --loopback view nav device-params 1 3 layer=2
s32 --loopback view nav device-params 1 2 step=4 field=note
```

`view nav device-params 1 2` opens rack 1, device 2. `index=` is the row, never the LFO, rack or device.

`row=`, `step=` and `layer=` land where the editor's "show on the S32" lands: `row=3` opens the Step Seq **RATE** row (BYPASS is `row=1`), `step=4` focuses step 4 on the Step Seq grid, `layer=2` focuses Euclid layer 2. They apply also when that screen is already open, and need firmware 1.1.4 or later (`s32 hello` prints `navTarget yes`); an older S32 answers `this S32 cannot open a setting row (firmware 1.1.4 or later)`. Use one of `index=`, `row=`, `step=`, `layer=` on a line.

`step=4 field=note` opens the **STEP 04** parameters of the Step Seq with **NOTE** highlighted, the screen a long press of **Select** on step 4 opens; Back returns to the grid on step 4. `field=` is one of `active`, `note`, `velocity`, `gate`, `channel`, `probability` and needs `step=`. A step past the Step Seq's **STEPS**, or a device that is not a Step Seq, is an error and the screen stays. It needs firmware 1.1.5 or later (`s32 hello` prints `stepFieldNav yes`); an older S32 answers `this S32 cannot open a step field (firmware 1.1.5 or later)`.

Screens `view nav` opens:

`perform`, `main`, `settings`, `project-settings`, `clock`, `midi-settings`, `global-channel`, `middle-c`, `encoder-button`, `racks`, `devices`, `device`, `device-params`, `lfos`, `s32-lfo`, `projects`, `project-list`, `project-racks`, `snapshots`, `snapshot-parts`, `snapshot-racks`, `usb`, `macro`, `firmware`, `storage`, `snapshot-bank`, `snapshot-lane` (also `arrange`)

`snapshots` and `snapshot-parts` both open the SNAPSHOTS hub (KNOBS / RACKS / LFOS).

```bash
s32 --loopback view nav snapshot-bank part=rack3 index=5
s32 --loopback view nav snapshot-bank part=knobs index=12
s32 --loopback view nav arrange part=rack2 index=9
s32 --loopback view nav macro pot=3 macro=2
s32 --loopback view nav firmware index=2
s32 --loopback view nav perform pot=6
s32 --loopback view nav s32-lfo lfo=5 index=3
```

- `snapshot-bank part=NAME [index=N]` opens that bank on its pads, with slot `N` highlighted (from `1`, default `1`). `part=` is required. `part=knobs` is the Perform screen with the knobs 4×8 grid over it, the same as **Main Menu → SNAPSHOTS → KNOBS**. The bank then works as it does after the panel door.
- `arrange [part=NAME] [index=N]` opens ARRANGE on its SONG tab with the cursor on row `N` (default `1`). With no `part=` the column is `K`. A row past the project's **LENGTH** is an error. `view state` keeps printing `snapshot-lane`.
- `macro pot=N macro=M` opens knob `N`'s macro `M` grid with the cursor on the first card. Both keys are required and nothing is changed.
- `firmware` and `storage` open the Settings screens read-only. Updating, formatting and compacting stay on the panel.
- `perform pot=N` shows knob `N` (use `pot=` or `index=`, not both). `view index N` on Perform does the same, except while the knobs 4×8 grid is open, where it is an error and nothing moves.
- `lfo=N` picks the LFO on `s32-lfo`. It works on firmware 1.1.5 too.

A key the screen does not take, or a missing required key, is a usage error and nothing is sent. `view index N` counts rows from `1` on every screen: Perform is the knob, a bank is the slot (or the settings row on its pencil tab, `1`–`3`), ARRANGE is the song row (or the settings row on its pencil tab, `1`–`7`). Past the end it is an error and the screen stays.

The bank, ARRANGE, macro, firmware and storage screens need firmware 1.1.6 or later. An older S32 answers `this S32 cannot open snapshot-bank over USB (firmware 1.1.6 or later)` and exits `4`.

Other screens (editors, text entry, the add-device list) stay on the panel. Rename, add devices or load projects with their own commands (`rack rename`, `device add`, `project load`, …).

## Screen

`screen png FILE.png` saves what the screen shows as a PNG.

`screen stream DIR [MS] [fps=N]` records the screen as a PNG sequence, for filming. `DIR` is an existing folder and `MS` how long to record in milliseconds, 1–3600000 (default 10000); `fps=N` sets the rate, 1–120 (default 30). It writes `DIR/frame_00000.png` … plus `DIR/frames.csv` (`frame,ms,frameSeq`), constant-rate, with the same PNG look as `screen png`. Ctrl-C stops early and still writes the frames, from the first screen read onwards. The recording reads the S32's screen stream and changes nothing on it; it stops streaming when it ends. A `DIR` that is missing, or a file instead of a folder, or an `MS` outside its range, is an error and records nothing.

```bash
mkdir -p take1
s32 --loopback screen stream take1 1000 fps=60
```

## Events

`watch [MS]` prints events for `MS` milliseconds (default 5000), including any queued by earlier commands in the same run. On `--usb`, turn a knob while it runs to see it, or change a Step Seq step on the panel: `EVT_STEPSEQ_PATTERN_CHANGED rack=1 device=2` says the editor should re-read that pattern. A snapshot store, recall or delete prints `EVT_SNAPSHOT_CHANGED part=knobs slot=1 action=recalled active=1 occupied=3`: the bank, the slot (counted from 1), what happened, the bank's active slot and how many slots are filled.

## JSON

`view state --json` prints the open menu as one object (`menu`, `index`, `backStack`, `ctx`, `dialog`, `dialogId`, `dialogName`); `dialogName` is `null` when the dialog has no named text. `index` and the `ctx` numbers count from 1, as on the panel; a context the screen does not use is `null` (`none` in text), and `ctx.part` is the bank word (`knobs`, `lfos`, `rack1`…`rack8`). `view nav`, `view back`, `view index` and `dialog dismiss` take [`--dry-run`](./session.md#preview-before-a-change) and send nothing.
