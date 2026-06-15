# Corne → Voyager parity (thumbs + mod/layer placement)

**Date:** 2026-06-14
**Status:** Draft for review
**Goal:** Make the wireless Corne (nice!nano v2 + nice!view) feel like the wired
QMK Voyager so switching between the two costs minimal mental shift. The two
boards already share the same Colemak-DH alpha layout; this change ports the
Voyager's *thumb keys*, *modifier placement*, and *layer-access scheme* onto the
Corne. urob's "timeless homerow mods" design is set aside **for now** (the user
may revert to CAGS-on-homerow later if the timeless HRMs prove preferable).

Source of truth for the Voyager layout: Oryx layout `g7Y34`
(`https://configure.zsa.io/voyager/layouts/g7Y34/latest/0`), revision titled
"Switched mouse layer to left hand and while held."

---

## 1. What "match" means — and the two things that can't

The Voyager **inverts** urob's core idea:

- **Mods live on the top row** (Ctrl/Alt/Gui per hand) plus **Meh on the
  inner-index home keys** (`G`/`M`) — i.e. off the *main* homerow positions, as
  tap/hold mod-taps.
- **The main homerow keys are layer launches** (`MO` momentary on hold).
- **Thumbs are flat keys** (Space / sticky-Shift / Return / Backspace).

Two Voyager features physically cannot carry onto a Corne 5-column:

1. **No number row, no 6th (outer) column.** The Voyager's always-on number row
   (1–5 / 6–0), its outer Esc/Tab column, and the keys that launch Magnet/Gaming
   all live in space the Corne doesn't have. Numbers on the Corne remain
   layer-accessed (Number / Nav), as they already are.
2. **The Corne has 6 thumbs, the Voyager 4.** The four Voyager thumbs map to the
   four *inner* Corne thumbs; the two *outer* Corne thumbs are spare (decision in
   §3).

---

## 2. Scope

**In scope (now):**
- New base layer: mods on the top row (+ Meh on inner-index), layer-launches on
  the homerow, flat thumbs.
- Thumb keys matched to the Voyager (plus the 2 spare-thumb decisions).
- Seven layers reachable from the homerow holds, with contents ported from the
  Voyager: **Nav, Symbols, Number, Mouse, Function, Media, iTerm2**.

**Out of scope:**
- **Gaming layer** — dropped on the Corne.
- **Magnet layer** — deferred; map later (likely via a combo).
- Reverting to / keeping urob's CAGS homerow mods (possible future change).

---

## 3. Base layer

```
 Q    W⌃   F⌥   P⌘   B          J    L⌘   U⌥   Y⌃   '
 A    R    S    T    G⎈         M⎈   N    E    I    O
 Z    X    C    D    V          K    H    ,    .    /

       [Esc] [Space] [⇧]   ·   [Return] [Bspc] [Tab]
```

### 3.1 Modifiers (symmetric: Ctrl/Alt/Gui on the top row, Meh on inner-index)

| Key | Finger | Hold |
|-----|--------|------|
| W | L ring (top) | Left Ctrl |
| F | L middle (top) | Left Alt |
| P | L index (top) | Left Gui |
| G | L inner-index (home) | Meh (Ctrl+Alt+Shift) |
| Y | R ring (top) | Left Ctrl |
| U | R middle (top) | Left Alt |
| L | R index (top) | Left Gui |
| M | R inner-index (home) | Meh (Ctrl+Alt+Shift) |

Notes:
- **No Shift on the alphas** — Shift comes only from the thumbs (§3.3). This
  matches the Voyager exactly.
- Both hands carry the same positional layout: ring = Ctrl, middle = Alt, index
  = Gui on each top row, with Meh on each inner-index home key. (This diverges
  from the Voyager base, which had Alt on left-pinky `Z` and no left Alt on `F`;
  per user on 2026-06-14, `Z`=Alt removed and `F`=Alt added — also to be applied
  on the Voyager.)
- **All mods send the LEFT-side code** (the right hand uses `LCTRL`/`LALT`/`LGUI`
  too, not `R*`). Decided 2026-06-14: on macOS/visionOS L/R mods are equivalent,
  there's no AltGr to worry about, and all-left stays portable to Win/Linux and
  simplifies the keymap. So the implementation does **not** use urob's `&hmr`
  right-mod variants — both hands map onto a single left-mod hold-tap set. Meh
  and Hyper are already left-side stacks.
- Optional Voyager detail: **Q double-tap → Gui**. Low value; **proposed: skip**
  (flag if you want it).

### 3.2 Homerow = layer launches (tap = letter, hold = momentary layer)

| Finger | Tap | Hold → layer |
|--------|-----|--------------|
| L ring (R) | R | Media |
| L middle (S) | S | Mouse |
| L index (T) | T | Number |
| R index (N) | N | Nav |
| R middle (E) | E | Symbols |
| R ring (I) | I | iTerm2 |
| R pinky (O) | O | Function |

The seven layers we keep map one-to-one onto the seven homerow holds. The two
inner-index homerow keys (G, M) are Meh mod-holds, not layers (§3.1).

### 3.3 Thumbs

Four inner thumbs = the Voyager's four thumbs; two outer thumbs = spare.

| Corne thumb | Tap | Hold |
|-------------|-----|------|
| L-outer (spare) | **Esc** | — |
| L-mid | Space | — |
| L-inner | **Shift** (one-shot / sticky) | — |
| R-inner | Return | Left Shift |
| R-mid | Backspace | Hyper (all mods) |
| R-outer (spare) | **Tab** | — |

- Esc/Tab on the spares preserve the Voyager's outer-column Esc/Tab, which the
  5-col Corne otherwise has nowhere to put. If either misfires from accidental
  thumb presses, relocate it to a combo (agreed fallback).
- This **retires** the current Corne thumb behaviors `&smart_mouse` (Mouse now
  lives on the S-hold) and `&bs_del` (Backspace is the R-mid thumb).
- L-inner Shift = urob's `magic_shift` (sticky + tap-repeat + caps-word), kept
  per §6.2 — it covers the Voyager's `OSM MOD_LSFT` sticky behavior and more.

---

## 4. Hold-tap strategy

Almost every non-thumb key on the home row (layer-hold) and the eight mod keys
(mod-hold) become hold-taps. This is a structural change to `base.keymap`:

- urob's `MAKE_HRM` macro is built for homerow **mods**; here the homerow holds
  are **layers**. So define a layer hold-tap (`&lt`-style) for the homerow, and a
  mod hold-tap for the off-homerow mod keys.
- **Proposed flavor:** reuse urob's tuned hold-tap settings (`balanced`,
  `require-prior-idle-ms`, positional `hold-trigger-key-positions`,
  `hold-trigger-on-release`) rather than QMK-default timing, because they are
  proven on this firmware and reduce misfires. This is a *feel* deviation from
  the Voyager's QMK defaults but should be strictly better; flag if you'd rather
  match QMK timing literally. (Open item §6.)
- The six **top-row** mod-taps (`W/F/P`, `Y/U/L`) are more roll-prone than the
  homerow; the positional `hold-trigger-key-positions` tuning matters more here.
  The Meh keys (`G`/`M`) sit on the homerow's inner-index.

---

## 5. Layer contents (ported from the Voyager)

Codes below are translated to ZMK. `·` = transparent. Grids are the Corne's
5-col alpha block (left top/home/bottom, then right) plus the 4 inner thumbs.

### 5.1 Nav (R index hold)
```
 PG_UP  HOME   UP     END    INS         MINUS  N7     N8     N9     SLASH
 PG_DN  LEFT   DOWN   RIGHT  CAPS_WD     PLUS   ·      N5     N6     ·
 UNDO   CUT    COPY   PASTE  ·           EQUAL  N1     N2     N3     DOT
                    thumbs: Space ·  ·  N0
```
- Left = nav/edit cluster (arrows, Home/End/PgUp/PgDn/Ins, Undo/Cut/Copy/Paste
  as `LG(Z/X/C/V)`), `CAPS_WD` = caps-word toggle (Voyager `CW_TOGG`).
- Right = numpad — **note this duplicates the Number layer** (§6).

### 5.2 Symbols (R-middle "E" hold) — *new layer; replaces most symbol combos*
```
 AT     GRAVE  LPAR   RPAR   MINUS       CARET  PLUS   STAR   AMPS   HASH
 DLLR   PIPE   LBKT   RBKT   BSLH        UNDER  ·      FSLH   PRCNT  ·
 ·      TILDE  LBRC   RBRC   EQUAL       ·      HYP(TAB) HYP(TAB) ·   ·
                    thumbs: ·  ·  ·  ·
```
- Left = the Voyager symbol block, unchanged: `@ \` ( ) -`, `$ | [ ] \`,
  `~ { } =`.
- Right = the eight previously combo-only symbols folded in
  (`^ + * & # / _ %`), placed roughly at their old combo columns. **This
  replaces the Voyager Symbols layer's right-hand nav cluster** (which only
  duplicated the Nav layer); the two Hyper+Tab app-switch keys are kept on the
  bottom row.
- Consequence: nearly every symbol combo in `combos.dtsi` is now retired (§6.3) —
  the Symbols layer becomes the single home for symbols.

### 5.3 Number (L index hold)
```
 ·      ·      ·      ·      ·           MINUS  N7     N8     N9     SLASH
 ·      ·      ·      ·      ·           EQUAL  N4     N5     N6     STAR
 ·      ·      ·      ·      ·           DOT    N1     N2     N3     ·
                    thumbs: ·  ·  ·  N0
```
- Right-hand numpad with operators. Left blank.

### 5.4 Mouse (L middle hold) — maps to existing `mouse.dtsi`
```
 ·      ·      ·      ·      ·           ·      WH_DN  MS_UP  WH_UP  ·
 ·      ACC2   ·      ACC0   ·           ·      MS_LT  MS_DN  MS_RT  ·
 ·      ·      ·      ·      ·           ·      WH_LT  ·      WH_RT  ·
                    thumbs: ·  ·  LCLK  RCLK
```
- Movement on right, wheel around it, accel toggles (ACC0/ACC2) on left home,
  clicks on the two inner thumbs. Uses existing `U_MS_*` / `U_WH_*` defs.

### 5.5 Function (O pinky hold)
```
 ·      F7⌃    F8     F9     ·           ·      ·      ·      ·      ·
 ·      F4     F5     F6     ·           ·      ·      ·      ·      ·
 ·      F1     F2     F3     ·           ·      ·      ·      ·      ·
                    thumbs: ·  ·  ·  ·
```
- Left-hand F1–F9 (F7 carries a Ctrl hold on the Voyager — minor; keep or drop).

### 5.6 Media (L-ring "R" hold) — **RGB keys dropped (nice!view, not RGB)**
```
 ·      ·      ·      ·      ·           ·      [RGB]  [RGB]  [RGB]  [RGB]
 ·      ·      ·      ·      ·           VOL_DN PREV   PL/PS  NEXT   VOL_UP
 ·      ·      ·      ·      ·           ·      ·      ·      ·      ·
                    thumbs: ·  ·  ·  ·
```
- The Voyager top row here is RGB underglow control — **the Corne has no RGB**
  (nice!view e-paper), so those keys are omitted. The useful row is
  volume + media transport (`C_VOL_DN/UP`, `C_PREV`, `C_PP`, `C_NEXT`).

### 5.7 iTerm2 (R-ring "I" hold) — terminal pane navigation
```
 ·      ·      HYP(UP) ·     ·           ·      ·      ·      ·      ·
 ·      HYP(LFT) HYP(DN) HYP(RGT) ·      ·      ·      ·      ·      ·
 ·      ·      ·      ·      ·           ·      ·      ·      ·      ·
                    thumbs: ·  ·  ·  ·
```
- Four keys: Hyper + arrows = iTerm2 pane movement
  (`&kp LS(LC(LA(LG(LEFT))))` etc.). Tiny but high-value per the user.

---

## 6. Decisions

**Resolved (2026-06-14):**

1. **SYS layer — KEEP, reached by a combo of the two outer thumbs**
   (Esc + Tab, i.e. `LH2 + RH2`). Bound to a momentary layer so bootloader / BT /
   reset stay reachable once the thumbs are flat. Cross-hand outer-thumb combo is
   unlikely to misfire.
2. **Sticky shift — KEEP `magic_shift`** (sticky + tap-repeat + caps-word) on the
   L-inner thumb, rather than a plain `&sk LSHFT`. More capable, no loss of feel.
3. **Symbols layer — ADD it and RETIRE the now-redundant combos.** The Symbols
   layer (and the thumbs/holds) make a chunk of `combos.dtsi` duplicative.
   Proposed retirement list (confirm during planning):
   - *Symbol combos covered by the Symbols layer:* `at`, `grave`, `dllr`, `pipe`,
     `bslh`, `tilde`, `equal`, `minus`, `lpar`, `rpar`, `lbkt`, `rbkt`, `lbrc`,
     `rbrc` (and `lt`/`gt` which were NAV-only paren morphs).
   - *Functional combos now duplicated by thumbs/layers:* `esc` (spare thumb),
     `tab` (spare thumb), `bspc` (R-mid thumb), `mouse` (S-hold layer).
   - **Keep:** `ldr`, `ldrsh` (leader — not replaced); `cut`/`copy`/`paste` and
     `del` (still handy on base even though also on Nav) — keep unless you'd
     rather thin further; the HRM-overlap 8-arg combo machinery stays.
   - *Previously combo-only symbols — now folded INTO the Symbols layer (§5.2)
     and their combos retired:* `hash`, `prcnt`, `caret`, `plus`, `star`, `amps`,
     `under`, `fslh`. (Decided 2026-06-14: fold in rather than keep as combos.)
   - Retiring combos may lower `CONFIG_ZMK_COMBO_MAX_COMBOS_PER_KEY` /
     `MAX_KEYS_PER_COMBO`; re-derive and update `corne.conf` (see CLAUDE.md).

**Minor — default unless you say otherwise:**

4. **Hold-tap timing** — use urob's tuned settings (`balanced`,
   `require-prior-idle-ms`, positional `hold-trigger-key-positions`), not literal
   QMK defaults. Strictly fewer misfires; no meaningful feel loss.
5. **Nav numpad** — Nav's right hand duplicates the Number layer on the Voyager;
   port faithfully (keep both) unless you want it stripped from Nav.
6. **Function F7-Ctrl** and **Q double-tap-Gui** — skip both (negligible value).

---

## 7. Files touched

- `config/base.keymap` — the bulk: new base layer, hold-tap definitions, the
  seven layers' contents, thumb bindings. Remove orphaned `&smart_mouse` /
  `&bs_del` base usage.
- `config/corne.keymap` — `ZMK_BASE_LAYER` macro maps logical groups → physical
  layout and injects the 2 spare thumbs (Esc/Tab) instead of
  `&smart_mouse`/`&bs_del`.
- `config/combos.dtsi` — only if Symbols/SYS decisions (§6) change combos; may
  also host the deferred Magnet and a SYS trigger.
- `config/corne.conf` — unchanged unless combo maxes shift.
- `config/mouse.dtsi`, `config/leader.dtsi` — likely unchanged.

## 8. Verification

No unit tests exist for the firmware. Verification = a clean build:
`scripts/zmk_build.sh -b nice_nano//zmk -- -p` (local) or the GitHub Actions
build on push. A successful `.uf2` for `corne_left` + `corne_right` is the bar.
Functional check is manual on-keyboard (thumbs, each homerow layer hold).
