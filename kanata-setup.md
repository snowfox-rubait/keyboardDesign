# Kanata Setup (Arch / Omarchy / Hyprland)

How the layout in [`KEYMAP_OVERVIEW.md`](KEYMAP_OVERVIEW.md) is actually applied
on the PC. Re-verified live on 2026-12-30: service running as the user (not root), config validates with
`kanata --cfg ~/.config/kanata/kanata.kbd --check` (exit 0).

Companion files in this repo (exact copies from the PC):

- `kanata/kanata.kbd` — the live config, sha256
  `9086cefb0010c144320fe9cdef4bfbee3bbf3f25032829796a93e9ce457ed696`
- `xcompose/.XCompose` — the live `~/.XCompose` is a symlink to this file
  (see [Compose / XCompose](#compose--xcompose))
- `kanata/kanata.service` — the systemd unit
- `kanata/99-uinput.rules` — the udev rule
- The layer-indicator bar widget lives in its own repo:
  [omarchy-kanata-layer-indicator](https://github.com/snowfox-rubait/omarchy-kanata-layer-indicator)

## Stack at a glance

| Piece | What it is |
| :--- | :--- |
| Binary | `kanata 1.13.0`, package `kanata-bin 1.13.0-1` (AUR), `/usr/bin/kanata`, compiled with `cmd` actions disabled |
| Config | `~/.config/kanata/kanata.kbd` (151 lines, converted from an earlier keyd layout) |
| Runner | System service `kanata.service`, enabled, `WantedBy=multi-user.target`, `Restart=always`, `RestartSec=2` (system unit, user process — see below) |
| Command line | `/usr/bin/kanata -c /home/test/.config/kanata/kanata.kbd -p 5829` |
| TCP server | `-p 5829`, listening on `127.0.0.1:5829` only; feeds layer-change events to the bar widget |
| Runs as | **`test`** (`User=test`, `Group=test`, `SupplementaryGroups=input uinput` in the unit; converted from root 2026-12-30) |
| Devices | No device filter in `defcfg`; kanata grabs keyboard-like `/dev/input/event*` devices itself and hot-plug watches for new ones. At boot it registered the HID keyboard (`04f3:0103`, incl. Consumer Control) and a `DP-3` device; the A4Tech mouse is not grabbed |
| Unmapped keys | `process-unmapped-keys yes` — keys outside the 39 in `defsrc` pass through untouched |
| Hyprland side | `~/.config/hypr/input.lua`: `kb_options = "compose:menu"` (the `menu` keycode Kanata emits on `r2` `c` becomes Compose/`Multi_key`; Kanata still owns Caps/layers), `repeat_delay = 300`, `repeat_rate = 30` |
| Layer indicator | Omarchy plugin `kanata.layer-indicator` in the bar (see below) |

No other remapper is running or installed (no keyd/kmonad/xremap), and there is
no user-level autostart — the system service is the only launcher. It is a
system unit running a user process, deliberately: boot coverage before login
and the bar widgets' `systemctl restart kanata.service` (scoped polkit rule)
keep working unchanged, with no root daemon.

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

# 5. Hyprland: compose:menu turns the menu keycode from r2 c into Compose;
#    no other XKB remapping (kanata owns Caps/layers)
#    ~/.config/hypr/input.lua -> input = { kb_options = "compose:menu", repeat_delay = 300, repeat_rate = 30 }

# 6. Compose sequences (live file symlinks into this repo, stow-style;
#    run from the repo root — on this PC the clone is ~/Projects/keyboardDesign)
ln -sfn "$PWD/xcompose/.XCompose" ~/.XCompose
omarchy restart xcompose   # apply ~/.XCompose changes
```

The udev rule is one line:

```
KERNEL=="uinput", MODE="0660", GROUP="uinput", OPTIONS+="static_node=uinput"
```

On this PC the user is in `input` (992) and `uinput` (1001), `/dev/uinput` is
`root:uinput 0660`, and the `uinput` module is loaded (there is no
`modules-load.d` entry for it). That group/udev setup is what lets the service
run as `test` instead of root: it did run as root until 2026-12-30, when
`User=test`, `Group=test`, and `SupplementaryGroups=input uinput` were added
to the unit (old unit backed up as
`/etc/systemd/system/kanata.service.bak.<timestamp>`), the service was
restarted through the polkit path, and the process came back as `test` with
the keyboard devices registered and the layer widget reconnected. Note
systemd also adds the user's own supplementary groups (here including
`docker` and `wheel`), so this removes the root daemon, not every
privilege-adjacent group the user belongs to.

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
- **Compose from `r2`**: `c` is `@compose_key` = `(multi menu @to_base)` —
  emits the `menu` keycode and drops back to `base` so the sequence keys
  type normally. Hyprland's `compose:menu` makes that keycode `Multi_key`.
  See [Compose / XCompose](#compose--xcompose).
- **Armed leaders from `r2`**: `a` arms Super+Alt+Shift (`next_sas`), `d`
  arms Super+Ctrl (`next_sc`), `f` arms Super+Shift (`next_ss`). Each armed
  layer maps every key to `(multi <mods>-<key> @to_base)` — one shot, then
  back to base — except `h j k l` in `next_ss`, which stay armed so
  Super+Shift+arrows can repeat for tiling. `ralt+caps` panic also works
  from the armed layers.

## KEYMAP_OVERVIEW.md accuracy

The overview was checked row by row against `kanata.kbd` on 2026-12-12 and
corrected on 2026-12-16. The points that are easy to get wrong, now reflected
in the overview itself:

1. **Panic is `ralt+caps`, not `alt+caps`** — and only where both keys are
   chord keys: `base` and the three armed layers. In `r1`/`r3`, `ralt` alone
   already returns to base; in `r2`/`r2s` there is no panic chord (tap Super
   to leave). Likewise `ralt+spc` → `r3` only fires from `base`/armed layers,
   because `spc` is a plain space in `r1`/`r2`/`r3`.
2. **`lmet` in `r1`, `r1s`, `r3` is not plain Super** — it is the same
   tap-hold as base: tap goes to `r2`, hold is Super.
3. **There is no `r3s` layer.** Shift in `r3` is plain Shift, so
   Shift+`s` gives `{`, Shift+`l` gives `}`, and Shift+`n` gives `+`.
   Shift+`;` = `_` only because Shift+`-` is `_`.
4. **`base + Shift` is not a layer either** — it is ordinary shifted typing.
5. The armed layers (`next_sc`/`next_ss`/`next_sas`) are described in the
   overview's layer guide; they are not separate matrix columns.

## Compose / XCompose

Compose is `Super` (tap, into `r2`) then `c`, then the sequence keys in
`base` — e.g. `Super`, `c`, `m`, `s` = 😄. The chain has three parts, and
all three are needed:

1. **Kanata** (`kanata/kanata.kbd`): `r2` `c` = `@compose_key`
   `(multi menu @to_base)`. Kanata has no native Compose output (its `comp`
   key is the context-menu key), so it emits `menu` and returns to `base`.
2. **Hyprland** (`~/.config/hypr/input.lua`): `kb_options = "compose:menu"`
   remaps the `menu` keycode to `Multi_key` at the XKB level. Omarchy's
   stock `omarchy:shift_caps_compose` does not work here — Kanata intercepts
   Caps before XKB sees it.
3. **Sequences** (`~/.XCompose`, a symlink to `xcompose/.XCompose` in
   this repo since 2026-12-28, so editing either path edits the same file
   and `git status` here is the drift detector; nothing rewrites the file
   atomically, so the link is safe — but it dangles if the clone moves):
   includes Omarchy's
   `/usr/share/omarchy/default/xcompose` (system table via `include "%L"`,
   emoji under `Multi_key m <letter>`, `Multi_key space space` = `—`), the
   Identification slots `Multi_key space n` / `Multi_key space e`
   (intentionally empty — this repo is public and Vaultwarden covers
   logins), and a custom starter pack added 2026-12-28 (emoticon
   sequences, arrows, ✓/✗/★/🦊/৳, `k`-prefix keyboard symbols, `b`-prefix
   box drawing, kaomoji/snippets; conflict-checked against the system and
   Omarchy tables). fcitx5 serves the file
   (`XCOMPOSEFILE=/home/test/.XCompose` in the session environment).
   Apply edits with `omarchy restart xcompose`. Full guide — every
   sequence, syntax, and the rules for adding more — in
   [`xcompose/GUIDE.md`](xcompose/GUIDE.md).

`r2` `c` is the only Compose key in the layers. `c` in `r1`/`r1s` used to
emit `menu` (the context-menu key); it was set to `XX` on 2026-12-28
because `compose:menu` had silently turned it into a second Compose key.
A physical Menu key is not in `defsrc`, passes through unmapped, and
therefore also acts as Compose — intercepting it would mean adding `menu`
to `defsrc` and mapping it in every layer.

## Layer indicator widget

`~/.config/omarchy/plugins/kanata.layer-indicator/` is a clone of
[omarchy-kanata-layer-indicator](https://github.com/snowfox-rubait/omarchy-kanata-layer-indicator)
(manifest + QML + JS), enabled in `~/.config/omarchy/shell.json`. Its
restart sibling is
[omarchy-kanata-restart](https://github.com/snowfox-rubait/omarchy-kanata-restart). A small embedded Python client connects to
kanata's TCP server at `127.0.0.1:5829`, parses newline-delimited JSON
`LayerChange` events, auto-reconnects every 2 s, and the bar shows
`BASE` / `R1` / `R1 ⇧` / `R2` / `R2 ⇧` / `R3` / `R2 ❖^` / `R2 ❖⇧` /
`R2 ❖⌥⇧`. Clicking it (or the restart widget) runs `systemctl restart kanata.service`,
authorized without a password by a scoped polkit rule
(`/etc/polkit-1/rules.d/49-kanata-restart.rules`, restart of this unit only).
This widget is the only consumer of the `-p 5829` flag; without it the flag
can be dropped.

## Operating it

```bash
systemctl status kanata.service          # is it up, since when
journalctl -u kanata.service -b          # startup, device registration, hot-plug rescans
kanata --cfg ~/.config/kanata/kanata.kbd --check   # validate before restarting
systemctl restart kanata.service         # apply a config change (polkit rule, no password)
ss -tln | grep 5829                      # TCP layer-event server
```

Notes:

- Kanata sleeps 2 s at startup ("release all keys") before grabbing devices.
- Force-exit combo from the journal: `lctl+spc+esc` in pre-remap (physical)
  keys.
- Editing `kanata.kbd` does not auto-reload, but the TCP server can
  hot-reload it without a restart or root:
  `kanata msg -p 127.0.0.1:5829 reload` (verified 2026-12-27/28, layer
  returns to `base`). Restarting the service also works. Validate with
  `--check` first — a broken config plus `Restart=always` means a keyboard
  that flaps every 2 s.
