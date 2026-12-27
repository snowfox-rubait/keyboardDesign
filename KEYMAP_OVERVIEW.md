# Keyboard Layout & Layer Keymap Overview

This document provides a complete overview of all physical keys intercepted by **Kanata** and how they behave across all primary and shifted layers.

The live config is [`kanata/kanata.kbd`](kanata/kanata.kbd); how it is installed and run is in [`kanata-setup.md`](kanata-setup.md). This overview was checked against that config (re-verified live on the PC, 2026-12-28). Compose sequences live in [`xcompose/.XCompose`](xcompose/.XCompose); the wiring is documented in [`kanata-setup.md`](kanata-setup.md#compose--xcompose).

---

## Modifier Legend

* **`SC`** = `Super + Ctrl` (armed for next keypress)
* **`SS`** = `Super + Shift` (armed for next keypress; special rule: arrow navigation on `h j k l` can be repeated without re-arming each time)
* **`SAS`** = `Super + Alt + Shift` (armed for next keypress)
* **`NULL`** = Key disabled (`XX` / no-op) in this layer
* **`(transparent)`** = Key not overridden in this layer (falls through to standard base output)
* **`esc`** = `Escape`
* **`ret`** = `Enter`
* **`bspc`** = `Backspace`
* **`del`** = `Delete`
* **`lmet`** = `Left Meta` (the **Super** / **Windows** key)
*  `panic button` = `ralt + caps` (physical Right Alt + physical Caps, pressed together). Returns to `base` and disarms an armed `SC` / `SS` / `SAS` leader. It only fires from `base` and the armed layers, where both keys are chord keys — in `r1` / `r3` `ralt` alone already returns to base, and in `r2` / `r2s` there is no panic chord (tap `Super` to leave).

---

## Layer Activation Guide

* **`base` (`r0`)**: Standard typing mode. There is no `r0s` layer — `base + Shift` in the matrix is ordinary shifted typing.
* **`r1`**: Tapped or held `Right Alt` (tap toggles it on, hold activates it while held; 200 ms tap-hold). Numbers and shifted symbols. Tap `Right Alt` again to return to `base`.
* **`r1s`**: `Shift` held while in `r1`. Keeps numbers and reveals paired punctuation / NumLock.
* **`r2`**: Tapped `Super` (hold is plain `Super`). Function keys, navigation, window manager leader arms, and Compose on `c`. Tap `Super` again to return to `base`.
* **`r2s`**: `Shift` held while in `r2`. Extends function keys (`F11`, `F12`) and navigation (`Home`, `PgDn`, `PgUp`, `End`).
* **`r3`**: `Right Alt + Space` chord — only from `base` (or an armed layer), where both are chord keys. Direct unshifted brackets and math symbols. Tap `Right Alt` to return to `base`.
* **`r3 + Shift`**: There is no `r3s` layer. `Shift` in `r3` is plain Shift, so it shifts whatever `r3` emits (e.g. Shift+`s` = `{`, Shift+`l` = `}`, Shift+`n` = `+`).
* **Armed leaders (`next_sc` / `next_ss` / `next_sas`)**: Armed from `r2` with `d` (`SC`), `f` (`SS`), or `a` (`SAS`). The next keypress is sent with those modifiers and the layer drops back to `base` — except `h j k l` under `SS`, which stay armed so Super+Shift+arrows can repeat. `ralt + caps` panics out of an armed layer.

---

## Complete Physical Key Matrix

| Physical Key | base (r0)               | base + Shift (no layer) | r1               | r1s              | r2           | r2s          | r3        | r3 + Shift (no layer) |
| :----------- | :---------------------- | :---------------------- | :--------------- | :--------------- | :----------- | :----------- | :-------- | :-------- |
| **`caps`**   | `esc`                   | `esc`                   | `esc`            | `esc`            | `esc`        | `esc`        | `esc`     | `esc`     |
| **`[`**      | `bspc`                  | `del`                   | `bspc`           | `del`            | `bspc`       | `del`        | `bspc`    | `del`     |
| **`\`**      | `ret`                   | `ret`                   | `ret`            | `ret`            | `ret`        | `ret`        | `ret`     | `ret`     |
| **`ralt`**   | Tap: `r1`, Hold: `r1`   | Tap: `r1`, Hold: `r1`   | `to_base`        | `to_base`        | `r1` (held)  | `r1s` (held) | `to_base` | `to_base` |
| **`lmet`**   | Tap: `r2`, Hold: `lmet` | Tap: `r2`, Hold: `lmet` | Tap: `r2`, Hold: `lmet` | Tap: `r2`, Hold: `lmet` | Tap: `to_base`, Hold: `lmet` | Tap: `to_base`, Hold: `lmet` | Tap: `r2`, Hold: `lmet` | Tap: `r2`, Hold: `lmet` |
| **`spc`**    | `spc`                   | `spc`                   | `spc`            | `spc`            | `spc`        | `spc`        | `spc`     | `spc`     |
| **`lsft`**   | `lsft` (chord: `caps`)  | `lsft`                  | `r1s` (held)     | `lsft`           | `r2s` (held) | `lsft`       | `lsft`    | `lsft`    |
| **`rsft`**   | `rsft` (chord: `caps`)  | `rsft`                  | `r1s` (held)     | `rsft`           | `r2s` (held) | `rsft`       | `rsft`    | `rsft`    |
| **`q`**      | `q`                     | `Q`                     | `!`              | `!`              | `F1`         | `F11`        | `NULL`    | `NULL`    |
| **`w`**      | `w`                     | `W`                     | `@`              | `@`              | `F2`         | `F12`        | `NULL`    | `NULL`    |
| **`e`**      | `e`                     | `E`                     | `#`              | `#`              | `F3`         | `F3`         | `NULL`    | `NULL`    |
| **`r`**      | `r`                     | `R`                     | `$`              | `$`              | `F4`         | `F4`         | `NULL`    | `NULL`    |
| **`t`**      | `t`                     | `T`                     | `%`              | `%`              | `F5`         | `F5`         | `NULL`    | `NULL`    |
| **`y`**      | `y`                     | `Y`                     | `~`              | `~`              | `F6`         | `F6`         | `NULL`    | `NULL`    |
| **`u`**      | `u`                     | `U`                     | `` ` ``          | `` ` ``          | `F7`         | `F7`         | `NULL`    | `NULL`    |
| **`i`**      | `i`                     | `I`                     | `&`              | `&`              | `F8`         | `F8`         | `NULL`    | `NULL`    |
| **`o`**      | `o`                     | `O`                     | `*`              | `*`              | `F9`         | `F9`         | `NULL`    | `NULL`    |
| **`p`**      | `p`                     | `P`                     | `^`              | `^`              | `F10`        | `F10`        | `NULL`    | `NULL`    |
| **`a`**      | `a`                     | `A`                     | `1`              | `1`              | `SAS`        | `NULL`       | `+`       | `+`       |
| **`s`**      | `s`                     | `S`                     | `2`              | `2`              | `NULL`       | `NULL`       | `[`       | `{`       |
| **`d`**      | `d`                     | `D`                     | `3`              | `3`              | `SC`         | `NULL`       | `{`       | `{`       |
| **`f`**      | `f`                     | `F`                     | `4`              | `4`              | `SS`         | `NULL`       | `(`       | `(`       |
| **`g`**      | `g`                     | `G`                     | `5`              | `5`              | `NULL`       | `NULL`       | `<`       | `<`       |
| **`h`**      | `h`                     | `H`                     | `6`              | `6`              | `Left`       | `Home`       | `>`       | `>`       |
| **`j`**      | `j`                     | `J`                     | `7`              | `7`              | `Down`       | `PgDn`       | `)`       | `)`       |
| **`k`**      | `k`                     | `K`                     | `8`              | `8`              | `Up`         | `PgUp`       | `}`       | `}`       |
| **`l`**      | `l`                     | `L`                     | `9`              | `9`              | `Right`      | `End`        | `]`       | `}`       |
| **`;`**      | `;`                     | `:`                     | `0`              | `0`              | `NULL`       | `NULL`       | `-`       | `_`       |
| **`'`**      | `'`                     | `"`                     | `'`              | `"`              | `del`        | `del`        | `NULL`    | `NULL`    |
| **`z`**      | `z`                     | `Z`                     | `PrintScreen`    | `PrintScreen`    | `NULL`       | `NULL`       | `NULL`    | `NULL`    |
| **`x`**      | `x`                     | `X`                     | `NULL`           | `NULL`           | `NULL`       | `NULL`       | `NULL`    | `NULL`    |
| **`c`**      | `c`                     | `C`                     | `NULL`           | `NULL`           | `Compose`    | `NULL`       | `NULL`    | `NULL`    |
| **`v`**      | `v`                     | `V`                     | `NULL`           | `NULL`           | `NULL`       | `NULL`       | `_`       | `_`       |
| **`b`**      | `b`                     | `B`                     | `NULL`           | `NULL`           | `NULL`       | `NULL`       | `NULL`    | `NULL`    |
| **`n`**      | `n`                     | `N`                     | `CapsLock`       | `NumLock`        | `NULL`       | `NULL`       | `=`       | `+`       |
| **`m`**      | `m`                     | `M`                     | `\`              | `\|`             | `NULL`       | `NULL`       | `NULL`    | `NULL`    |
| **`,`**      | `,`                     | `<`                     | `,`              | `,`              | `NULL`       | `NULL`       | `NULL`    | `NULL`    |
| **`.`**      | `.`                     | `>`                     | `.`              | `.`              | `NULL`       | `NULL`       | `NULL`    | `NULL`    |
| **`/`**      | `/`                     | `?`                     | `/`              | `?`              | `NULL`       | `NULL`       | `NULL`    | `NULL`    |

---

## Removed Physical Keys Checklist & Locations

For the keys you ripped out of your physical keyboard, here is where each is mapped in your virtual layers:

| Ripped Physical Key | Where to Find It in Your Layers |
| :--- | :--- |
| **`Escape`** | Physical `caps` key (in every layer). |
| **`Backspace`** | Physical `[` key (in every layer). |
| **`Enter`** | Physical `\` key (in every layer). |
| **`Delete`** | 1. `Shift + [` (in every layer).<br>2. Physical `'` key in layer `r2` / `r2s`. |
| **`F1` – `F10`** | In `r2` (tap `Super`): keys `q w e r t y u i o p`. |
| **`F11`, `F12`** | In `r2` (tap `Super`): `Shift + q` (`F11`), `Shift + w` (`F12`). |
| **`0` – `9`** | In `r1` (tap/hold `Right Alt`): home row `a s d f g h j k l ;`. |
| **`` ` `` (Grave) / `~`** | In `r1`: `u` (`` ` ``) and `y` (`~`). |
| **`-` (Minus) / `_`** | In `r3` (`Right Alt + Space`): `;` (`-`) and `v` (`_`). |
| **`=` (Equal) / `+`** | In `r3`: `n` (`=`) and `a` (`+`). |
| **Arrow Keys** | In `r2` (tap `Super`): `h` (Left), `j` (Down), `k` (Up), `l` (Right). |
| **`Home`, `End`** | In `r2` + Shift: `Shift + h` (Home), `Shift + l` (End). |
| **`PgUp`, `PgDn`** | In `r2` + Shift: `Shift + k` (PgUp), `Shift + j` (PgDn). |
| **`Print Screen`** | In `r1` (tap/hold `Right Alt`): key `z`. |
| **`CapsLock`** | 1. In `base`: press `Left Shift + Right Shift` together.<br>2. In `r1`: key `n`. |
| **`NumLock`** | In `r1` + Shift: key `n`. |
| **`Compose`** (`Multi_key`) | In `r2` (tap `Super`): key `c`. It returns to `base` immediately, so the sequence keys that follow type normally (e.g. `Super`, `c`, `m`, `s` = 😄). Sequences: `~/.XCompose`, symlinked to [`xcompose/.XCompose`](xcompose/.XCompose) in this repo. |
| **`Menu`** | *Unassigned in the layers.* `c` in `r1`/`r1s` used to emit `menu`, but was removed 2026-12-28: Hyprland's `compose:menu` turned it into a second Compose key. A physical Menu key still passes through Kanata unmapped and therefore also acts as Compose. |
| **`Insert`** | *Currently unassigned* (Can be mapped to `x` or `b` in `r2`). |
| **`Scroll Lock`** | *Currently unassigned* (Can be mapped to `z` or `c` in `r2`). |
