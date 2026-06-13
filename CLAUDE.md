# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal [ZMK firmware](https://github.com/zmkfirmware/zmk/) config, forked from
[urob/zmk-config](https://github.com/urob/zmk-config) and migrated to urob's "v2"
modular layout (official ZMK + west modules, no git submodules). Targets a
Corne (nice!nano v2 + nice!view, board `nice_nano//zmk`; HWMv2 / Zephyr 4.1). The keymap is a
cross-board 34-key base layout designed to be padded onto larger boards.

## Build

Firmware is built two ways — both compile the same `config/` against pinned ZMK.

- **GitHub Actions (primary):** Pushing/opening a PR triggers
  `.github/workflows/build.yml`, which calls ZMK's reusable
  `build-user-config.yml`. The build matrix is generated from `build.yaml`
  (one entry per board+shield). Artifacts (`.uf2`) are downloaded from the run.
- **Local (`scripts/zmk_build.sh`):** Docker/Podman (default) or a local Zephyr
  toolchain. Expects ZMK cloned at `~/zmk` and this repo at `~/zmk-config`
  (override with `--host-zmk-dir` / `--host-config-dir`). See
  `scripts/readme.md` for full setup. Common invocations:
  ```bash
  scripts/zmk_build.sh                 # build all boards in build.yaml (docker)
  scripts/zmk_build.sh -b nice_nano//zmk -- -p   # one board, pristine
  scripts/zmk_build.sh -l              # local toolchain instead of docker
  scripts/zmk_run_docker.sh            # interactive docker shell
  ```
  `zmk_build.sh` auto-derives `CONFIG_ZMK_COMBO_MAX_COMBOS_PER_KEY` and
  `MAX_KEYS_PER_COMBO` from `config/combos.dtsi` and rewrites them into
  `config/*.conf` before building. The GitHub Actions path does **not** do this,
  so those `.conf` values must be kept correct in-repo when combos change.

There are no tests or linters for the firmware itself; `.prettierrc` only governs
Markdown prose wrapping. A build succeeding (locally or in CI) is the verification.

## Dependency management (`config/west.yml`)

`west.yml` is the manifest. It pins ZMK, six ZMK behavior modules, and a
minimal allow-list of Zephyr HAL modules (trimmed for faster builds — restore by
removing the `name-allowlist` if uncommon hardware is needed). Revisions are
pinned to specific commit SHAs. To change ZMK or a module version, edit the
`revision` here. Local builds must re-run `west update` after manifest changes
(the docker script detects manifest md5 changes and does this automatically).

The behavior modules each provide custom ZMK behaviors used by the keymap:
`zmk-helpers` (macro DSL + key-position labels), `zmk-adaptive-key`,
`zmk-auto-layer` (num-word), `zmk-leader-key`, `zmk-tri-state` (smart-mouse,
alt-tab swapper), `zmk-unicode`.

## Keymap architecture

The keymap is written against **physical-position-independent** key labels, then
mapped onto a concrete board. This is the central abstraction — understanding it
requires reading `corne.keymap` and `base.keymap` together.

- `config/base.keymap` — the real keymap. Defines all behaviors, homerow mods,
  morphs, macros, and the six layers (`DEF NAV FN NUM SYS MOUSE`). Layers are
  declared with `ZMK_BASE_LAYER(name, LT, RT, LM, RM, LB, RB, LH, RH)`, an
  abstraction over 8 logical key groups rather than a fixed physical grid.
- `config/corne.keymap` — board entrypoint. Defines `CONFIG_WIRELESS`, supplies
  the board-specific `ZMK_BASE_LAYER` macro (mapping the logical groups onto the
  Corne's physical layout and injecting outer-thumb keys `&smart_mouse` /
  `&bs_del`), includes the `36.h` key-position labels, includes `base.keymap`,
  and sets `zmk,physical-layout`. **This is the file ZMK actually compiles** (per
  board, named `<shield>.keymap`).
- `config/combos.dtsi` — combos, included by `base.keymap` *after* the HRM-combo
  hack. Replaces a dedicated symbol layer. The key-position grid is documented at
  the top of the file. Editing combos may require updating `corne.conf` combo
  maxes (see Build note above).
- `config/leader.dtsi` — leader-key sequences (German umlauts, Greek letters via
  the unicode module).
- `config/mouse.dtsi` — mouse-emulation key definitions (`U_MS_*`, `U_WH_*`).
- `config/corne.conf` — Kconfig for the Corne build (sleep, pointing/mouse, BLE).

Heavy use of `zmk-helpers` macros (`ZMK_LAYER`, `ZMK_COMBO`, `ZMK_HOLD_TAP`,
`ZMK_MOD_MORPH`, `ZMK_TAP_DANCE`, `ZMK_TRI_STATE`, `ZMK_ADAPTIVE_KEY`,
`MAKE_HRM`). Key-position constants (`LT0..RH2`, `KEYS_L`, `KEYS_R`, `THUMBS`)
come from `zmk-helpers/key-labels/36.h`.

### Conventions worth knowing before editing

- **"Timeless" homerow mods:** `balanced` flavor + `require-prior-idle-ms` +
  positional `hold-trigger-key-positions` + `hold-trigger-on-release`. Defined
  via the `MAKE_HRM` macro (`hml` left, `hmr` right). The lengthy rationale is in
  `README.md` — preserve these properties when touching HRMs.
- **Combos overlapping HRMs** must themselves be hold-taps to allow instant mod
  chording — done via the 8-argument `ZMK_COMBO_8` hack in `base.keymap`. Don't
  "simplify" it away.
- Smart behaviors auto-toggle off: `smart_num` (num-word), `smart_mouse`
  (tri-state). `magic_shift` is an adaptive-key combining sticky-shift / repeat /
  caps-word.
- Comments marked `[TODO: ...]` (e.g. `caps_word` ignore-modifiers,
  misc-aliases cleanup) flag known rough edges carried from upstream.
- `base.keymap` is column-aligned ASCII-art with a `vim: tw=146` modeline. Keep
  the grid alignment when editing layers.
