# Kanata Setup (Arch / Omarchy / Hyprland)

How the layout in [`KEYMAP_OVERVIEW.md`](KEYMAP_OVERVIEW.md) is actually applied
on the PC. Verified live on 2026-12-12: service running, config validates with
`kanata --cfg ~/.config/kanata/kanata.kbd --check` (exit 0).

Companion files in this repo (exact copies from the PC):

- `kanata/kanata.kbd` — the live config, sha256
  `5591aea02d5ad44cbc3933447ef61c17fbe9078019a42c50bcf670f039d2aa49`
- `kanata/kanata.service` — the systemd unit
- `kanata/99-uinput.rules` — the udev rule
- `kanata-layer-indicator/` — Omarchy bar widget that shows the active layer

## Stack at a glance

| Piece | What it is |
| :--- | :--- |
| Binary | `kanata 1.12.0`, package `kanata-bin 1.12.0-1` (AUR), `/usr/bin/kanata`, compiled with `cmd` actions disabled |
| Config | `~/.config/kanata/kanata.kbd` (147 lines, converted from an earlier keyd layout) |
| Runner | System service `kanata.service`, enabled, `WantedBy=multi-user.target`, `Restart=always`, `RestartSec=2` |
| Command line | `/usr/bin/kanata -c /home/test/.config/kanata/kanata.kbd -p 5829` |
| TCP server | `-p 5829`, listening on `127.0.0.1:5829` only; feeds layer-change events to the bar widget |
| Runs as | **root** (no `User=` in the unit) |
| Devices | No device filter in `defcfg`; kanata grabs keyboard-like `/dev/input/event*` devices itself and hot-plug watches for new ones. At boot it registered the HID keyboard (`04f3:0103`, incl. Consumer Control) and a `DP-3` device; the A4Tech mouse is not grabbed |
| Unmapped keys | `process-unmapped-keys yes` — keys outside the 39 in `defsrc` pass through untouched |
| Hyprland side | `~/.config/hypr/input.lua`: `kb_options = ""` (no XKB caps/compose remapping, kanata owns it), `repeat_delay = 300`, `repeat_rate = 30` |
| Layer indicator | Omarchy plugin `kanata.layer-indicator` in the bar (see below) |

No other remapper is running or installed (no keyd/kmonad/xremap), and there is
no user-level autostart — the system service is the only launcher.

## Reproducing it

```bash
# 1. Install (AUR package; yay is the helper present on this machine)
yay -S kanata-bin

# 2. Config
mkdir -p ~/.config/kanata
cp kanata/kanata.kbd ~/.config/kanata/kanata.kbd
kanata --cfg ~/.config/kanata/kanata.kbd --check

# 3. uinput access for non-root runs (see note below)
sudo groupadd -f uinput
sudo usermod -aG input,uinput "$USER"   # then log out/in
sudo cp kanata/99-uinput.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger

# 4. Service (edit the /home/test path in ExecStart to your home first)
sudo cp kanata/kanata.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now kanata.service

# 5. Hyprland: clear kb_options so XKB does not double-remap
#    ~/.config/hypr/input.lua -> input = { kb_options = "", repeat_delay = 300, repeat_rate = 30 }
```

The udev rule is one line:

```
KERNEL=="uinput", MODE="0660", GROUP="uinput", OPTIONS+="static_node=uinput"
```

On this PC the user is in `input` (992) and `uinput` (1001), `/dev/uinput` is
`root:uinput 0660`, and the `uinput` module is loaded (there is no
`modules-load.d` entry for it). Note the inconsistency: that group/udev setup
is what a **user-level** kanata needs, but the service runs as root, so for the
service itself it is currently dead weight — it only matters for running
kanata manually as the user. Running a root daemon that reads a
user-writable config is the weakest part of this setup; `cmd` being compiled
out limits the blast radius, but a user service (or `User=` +
`SupplementaryGroups=input uinput` in the unit) would remove root entirely.
Not changed yet — documented as-is.

## How the config implements the overview

Layers in `kanata.kbd`: `base`, `r1`, `r1s`, `r2`, `r2s`, `r3`, plus three
armed-leader layers `next_sc`, `next_ss`, `next_sas`. There is **no** `r0s`
or `r3s` layer — shifted base/r3 behaviour is just Shift passing through.

Core mechanisms:

- **Tap-hold, 200 ms** (`tap-hold-press 200 200`):
  - `ralt`: tap toggles `r1` on (`layer-switch`), hold activates `r1` while held.
  - `lmet` (Super): tap toggles `r2` on, hold is plain Super. Inside
    `r2`/`r2s`, tap Super returns to `base`, hold is plain Super.
- **Chords, 100 ms window** (`defchords … 100`):
  - `global_chords`: `caps` alone = `esc`, `ralt` alone = tap-hold above,
    `spc` alone = space, **`ralt+spc` = switch to `r3`**,
    **`ralt+caps` = panic, back to `base`**.
  - `shift_chords`: each shift alone is itself, **both shifts together =
    CapsLock**.
- **Shifted sub-layers**: in `r1`, either shift is `layer-while-held r1s`;
  in `r2`, either shift is `layer-while-held r2s`. In `r1s`/`r2s`/`r3` the
  shifts are transparent (`_`), i.e. plain Shift.
- **Global overrides in every layer**: physical `caps` = `esc`, physical `[`
  = Backspace / Shift+`[` = Delete (`fork bspc del (lsft rsft)`), physical
  `\` = Enter.
- **Armed leaders from `r2`**: `a` arms Super+Alt+Shift (`next_sas`), `d`
  arms Super+Ctrl (`next_sc`), `f` arms Super+Shift (`next_ss`). Each armed
  layer maps every key to `(multi <mods>-<key> @to_base)` — one shot, then
  back to base — except `h j k l` in `next_ss`, which stay armed so
  Super+Shift+arrows can repeat for tiling. `ralt+caps` panic also works
  from the armed layers.

## Corrections to KEYMAP_OVERVIEW.md

The overview is mostly accurate, but these cells do not match the live config:

1. **Panic is `ralt+caps`, not `alt+caps`** — and only where both keys are
   chord keys: `base` and the three armed layers. In `r1`/`r3`, `ralt` alone
   already returns to base; in `r2`/`r2s` there is no panic chord (tap Super
   to leave). Likewise `ralt+spc` → `r3` only fires from `base`/armed layers,
   because `spc` is a plain space in `r1`/`r2`/`r3`.
2. **`lmet` in `r1`, `r1s`, `r3` is not plain Super** — it is the same
   tap-hold as base: tap goes to `r2`, hold is Super.
3. **There is no `r3s` layer.** Shift in `r3` is plain Shift, so
   Shift+`s` gives `{` (not `[`), Shift+`l` gives `}` (not `]`), and
   Shift+`n` gives `+` (not `=`). Shift+`;` = `_` is correct, but only
   because Shift+`-` is `_`.
4. **`base_shifted (r0s)` is not a layer either** — it is ordinary shifted
   typing, which is why the column looks like plain QWERTY shifted.
5. The armed layers (`next_sc`/`next_ss`/`next_sas`) are missing from the
   matrix; they are described in the legend only.

Everything else in the matrix checked out row by row against `kanata.kbd`:
r1 numbers/symbols, PrintScreen/Menu/CapsLock/NumLock placement, r2
F1–F10 + F11/F12 on Shift+`q`/`w`, arrows and Home/PgDn/PgUp/End, and the
r3 bracket/math row.

## Layer indicator widget

`~/.config/omarchy/plugins/kanata.layer-indicator/` (manifest + QML + JS,
copied to `kanata-layer-indicator/` in this repo), enabled in
`~/.config/omarchy/shell.json`. A small embedded Python client connects to
kanata's TCP server at `127.0.0.1:5829`, parses newline-delimited JSON
`LayerChange` events, auto-reconnects every 2 s, and the bar shows
`BASE` / `R1` / `R1 ⇧` / `R2` / `R2 ⇧` / `R3` / `R2 ❖^` / `R2 ❖⇧` /
`R2 ❖⌥⇧`. Clicking it runs `sudo systemctl restart kanata.service`.
This widget is the only consumer of the `-p 5829` flag; without it the flag
can be dropped.

## Operating it

```bash
systemctl status kanata.service          # is it up, since when
journalctl -u kanata.service -b          # startup, device registration, hot-plug rescans
kanata --cfg ~/.config/kanata/kanata.kbd --check   # validate before restarting
sudo systemctl restart kanata.service    # apply a config change
ss -tln | grep 5829                      # TCP layer-event server
```

Notes:

- Kanata sleeps 2 s at startup ("release all keys") before grabbing devices.
- Force-exit combo from the journal: `lctl+spc+esc` in pre-remap (physical)
  keys.
- Editing `kanata.kbd` does not hot-reload the running service; restart it
  (or click the bar widget). Validate with `--check` first — a broken config
  plus `Restart=always` means a keyboard that flaps every 2 s.
