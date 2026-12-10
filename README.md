# Ferris Sweep Keymap & Firmware

Personal keymap, firmware config, and notes for my 34-key Ferris Sweep Bling LP
(Choc low-profile, MX-less) running Vial firmware on a 0xCB Helios (RP2040) controller.

## Hardware

| | |
|---|---|
| Board | Ferris Sweep Bling LP (3×5 + 2 thumbs per half, 34 keys) |
| Switches | Choc V1 (low-profile) |
| Controller | 0xCB Helios (RP2040, USB-C, Pro Micro footprint) |
| Connection | Wired TRRS split |
| Firmware | Vial-QMK (`CONVERT_TO=helios` over `ferris/sweep`) |

There's no PCB reset button, and the Helios sits flush, so bootloader entry is software-only
(see *Flashing* below).

> **Note:** The `QK_BOOT` keys have been removed from the layout to prevent accidental use.
> To flash, bind `QK_BOOT` again in Vial first (live over USB, no flash needed) on each half,
> then remove it once you're done.

## Layout

QWERTY base with home-row mods.

![Keymap: Base, Nav, Sym, and Mouse layers](docs/keymap.svg)

The drawing is generated from `vial/sweep.vil` with [keymap-drawer](https://github.com/caksoylar/keymap-drawer).
A GitHub Action redraws it whenever the `.vil` changes; to redraw locally, run `uv run scripts/draw_keymap.py`.
Labels live in `keymap_drawer.config.yaml`.

Getting to each layer:

- Nav (numbers, arrows, Home/End/PgUp/PgDn, Del): hold the left outer thumb (`MO1`).
  Plain Alt, Gui, and Shift sit on `S D F` (same order as Base) for selecting and jumping by word with the arrows.
- Sym: hold the right outer thumb (`MO2`).
- Mouse / Media: hold both outer thumbs (`MO3` sits on the other thumb in Nav and Sym).

Home-row mods (CAGS, pinky→index): `A`=Ctrl `S`=Alt `D`=Gui `F`=Shift / `J`=Shift `K`=Gui `L`=Alt `'`=Ctrl.
Caps Word (`CW_TOGG`) is on the right index home key (`J` position) in Sym.

## Why it's set up this way

- Operators left / brackets right so common code sequences (`= (`, `=>`, `: [`) alternate hands.
- Vertical bracket stack: open on the ring, close on the pinky, running round → square → curly.
- `=` on the left index (strongest finger), since it's the most-typed operator.
- CAGS mod order (Ctrl-Alt-Gui-Shift, pinky→index), with Shift on the index and Ctrl out on the pinky.

## Settings (tap-hold)

Tuned to minimize accidental home-row mods:

| Setting | Value |
|---|---|
| Tapping Term | 220 ms (set live in Vial; compile-time default 220) |
| Permissive Hold | on |
| Chordal Hold | on |
| Flow Tap | 150 ms |
| Quick Tap Term | 120 ms |
| Mod-tap interrupt | QMK default (hold not selected on interrupt) |
| Retro Tapping | off |

All of these are runtime QMK Settings in Vial (Tap-Hold tab), so no reflash is needed to change them.

Chordal Hold settles a home-row mod as a tap when the next key is on the same hand,
so rolls like `as` or `jk` stay letters. That means mods are opposite-hand: Cmd+Space
is `K`+Space, Cmd+C is `K`+`C`, Cmd+L is `D`+`L`. A same-hand chord still works if the
mod is held past the tapping term first. Flow Tap makes a home-row key a tap if it's
pressed within 150 ms of the previous key, so pause briefly before a shortcut mid-typing.
With both on, the tapping term came down from 290 ms to 220 ms.

Combos: `Q+W` → Tab, `I+O` → Bksp
Right inner thumb: `ALL_T(KC_ENTER)`, tap = Enter, hold = Hyper (window management on macOS); outer thumb = `MO2`. This mirrors the left (outer = `MO1`, inner = Space).

## Firmware-only customizations

These live in code rather than the Vial GUI. The source is committed here (`keymap/`),
but it only takes effect once the next firmware build is flashed (see *TODO* below):

- Caps Word: `CAPS_WORD_ENABLE = yes` in `rules.mk`, bound to `CW_TOGG`. Auto-ends on space, so it's good for `SCREAMING_SNAKE_CASE`.

## Flashing

RP2040 → drag-and-drop UF2. The split flashes one half at a time.

```bash
# one-time setup
qmk setup   # or clone vial-qmk and point qmk at it
cp -r keymap vial-qmk/keyboards/ferris/sweep/keymaps/<me>

# build (produces a .uf2)
# CONVERT_TO=helios is set in rules.mk, so no -e flag is needed.
qmk compile -kb ferris/sweep -km <me>
```

Then per half:
1. Plug in one half via USB.
2. Enter bootloader in software (no buttons, since the controller is flush).
   The `QK_BOOT` keys are not bound by default (see the note under *Hardware*), so bind them
   in Vial first, on these keys:
   - Left half: hold left thumb (MO1) → Layer 1 → tap the bootloader key (bottom-left pinky).
   - Right half: hold right thumb (MO2) → Layer 2 → tap the bootloader key (innermost bottom-row key).
   - Keycode is `QK_BOOT` ("Bootloader" in Vial), not `QK_REBOOT`.
3. The `RPI-RP2` drive mounts; copy the `.uf2` onto it. It reboots into the new firmware.
4. Repeat for the other half.

> The bootloader key must be reachable on each half independently (Layer 1 left / Layer 2 right),
> because when only one half is plugged in, the other half's keys are dead.

## Restoring the keymap

If a flash wipes the on-board keymap or anything looks off:

1. Open Vial.
2. File → Import → `vial/sweep.vil`.

Keep `sweep.vil` updated whenever you change layers, combos, or keymaps in the GUI.

## Applying the layout to both halves

The Vial layout lives in **each half's own EEPROM**, written live over USB (HID, so
no flashing — this works even on a machine that blocks external media). For daily
typing only the USB-connected (master) half needs it, and since each half has its
own EEPROM, apply `sweep.vil` to both:

1. Plug in the **left** half alone → Vial → File → Import → `vial/sweep.vil`.
2. Plug in the **right** half alone → Vial → Import → `vial/sweep.vil` again.

Before flashing, bind `QK_BOOT` again on each half the same way (plug in that half alone,
edit the key in Vial). It's a standard keycode that works on the current firmware, so it gets
you into the bootloader to flash the new build.

## TODO (next firmware build)

Pending until I'm on a machine that can write to the board (work laptop blocks
external media; flash from an unrestricted computer):

- [ ] Upload the most recent `sweep.vil` export to the repo after any layout
      change, so `vial/sweep.vil` always matches what's on the board.
- [x] Bind per-half bootloader keys: `QK_BOOT` on a left-hand Layer 1 key
      (bottom-left pinky) and a right-hand Layer 2 key (innermost bottom-row key).
      Each half can reach it alone, since only the plugged-in half is live during flashing.
- [x] Enable Caps Word: `CAPS_WORD_ENABLE = yes` in `rules.mk`, flashed and
      bound to `CW_TOGG` on Layer 2 (right index). Auto-ends on space; good for
      `SCREAMING_SNAKE_CASE`.
- [x] ~~Static per-finger tapping terms~~: dropped. Chordal Hold and Flow Tap
      fixed the pinky/ring misfires with a single 220 ms term. The notes stay in
      [`docs/per-finger-tapping-term.md`](docs/per-finger-tapping-term.md) in case.
- [x] Resolve the `get_tapping_term()` vs. QMK Settings question: vial-qmk's
      `quantum/vial.c` owns a non-`weak` `get_tapping_term()` (it wires up the
      QMK Settings runtime slider + per-tap-dance terms), so a keymap-level
      override collides at link time. Dropped the custom function; the term is now
      a single global value tunable live in Vial.
- [x] Remove `IGNORE_MOD_TAP_INTERRUPT` — deleted from QMK; its behavior (don't
      select hold on interrupt) is now the default. If hold-on-interrupt is ever
      wanted, switch to `PERMISSIVE_HOLD` / `HOLD_ON_OTHER_KEY_PRESS`.
- [x] Re-evaluate the `E+R` → Tab combo (`er` is a top English bigram on the
      synchronized index+middle pair, so it misfired): moved Tab to `Q+W`, a
      rare bigram that stays one-handed (left) for use with the mouse hand.
- [x] Remove the unused `TD0` tap-dance entry in Vial (the thumb uses
      `ALL_T(KC_ENTER)` directly, so TD0 is dead config).

## Changelog

- _2026-06-08_ Initial commit: layout, tap-hold tuning, symbol layer.
- _2026-06-14_ Bound per-half `QK_BOOT` keys, removed the stray Layer 3 `RGUI`, and cleared the unused `TD0`.
- _2026-06-14_ Set `CONVERT_TO=helios` in `rules.mk` so the build always targets the RP2040 Helios; reverted the AVR-only workarounds (LTO, `QMK_SETTINGS=no`, 8-entry Vial caps) now that we build for the correct MCU.
- _2026-06-14_ Removed the custom `get_tapping_term()` (it collided with vial-qmk's own definition); the tapping term is now a single global value, tunable live in Vial. Static per-finger split documented as a follow-up.
- _2026-06-14_ Fixed a mirrored right half: the original `.vil` export had the right-hand columns (alphas rows 4–6 and the two thumbs) entered in reverse order, so the right side typed mirrored. Reversed them in `vial/sweep.vil` and regenerated `keymap.c` to match the firmware's `LAYOUT_split_3x5_2` matrix (right index = innermost).
- _2026-06-14_ Bound Caps Word (`CW_TOGG`) on Layer 2; enabled Permissive Hold and set the tapping term to 275 ms (both runtime QMK Settings, persisted in `sweep.vil`). Aligned the compile-time `TAPPING_TERM` default to 275.
- _2026-06-14_ Moved the Tab combo from `E+R` (a common, misfire-prone bigram) to `Q+W`, and relocated Caps Word to the right index home key.
- _2026-11-10_ Swapped `+`/`_`, `` ` ``/`~`, and `\`/`|` on Layer 2 (`+` now sits next to `=`). Removed both `QK_BOOT` keys to prevent accidental use (bind them again in Vial before flashing). Raised the tapping term to 290 ms.
- _2026-12-10_ Turned on Chordal Hold and Flow Tap (150 ms), lowered the tapping term to 220 ms and Quick Tap Term to 120 ms (all runtime, no flash). Added Alt/Gui/Shift on Nav's `S D F`, Home/PgUp/PgDn/End on Nav's left bottom row, and Del under Backspace. Updated `keymap.c` and the compile-time `TAPPING_TERM` to match.
