# keyboardDesign

My keyboard setup on Arch / Omarchy / Hyprland: Kanata layers, a Compose
key with XCompose sequences, and Bijoy Bangla typing via fcitx5. This repo
is the documentation of record for the design; the configs here are the
live ones (see "Where things live" for the exact relationship).

## The layout in one paragraph

Kanata intercepts the keyboard and provides layers on top of ordinary
typing: `base` for typing, `r1`/`r1s` (Right Alt) for numbers and shifted
symbols, `r2`/`r2s` (Super tap) for function keys, navigation, armed
window-manager leaders (Super+Ctrl / Super+Shift / Super+Alt+Shift for the
next keypress), and Compose on `c`, and `r3` for the remaining extras.
Caps is Escape, both Shifts together are CapsLock, and `ralt + caps` is a
panic chord back to `base`. Compose is Super tap, then `c`, then the
sequence — `m s` 😄, `f x` 🦊, `s h r` ¯\_(ツ)_/¯.

## Documents

| File | What it covers |
| --- | --- |
| [`KEYMAP_OVERVIEW.md`](KEYMAP_OVERVIEW.md) | Every intercepted key across all layers, modifier legend, layer activation, removed-keys checklist |
| [`kanata-setup.md`](kanata-setup.md) | How it is installed and run: service, udev rule, reproduce steps, Compose/XCompose wiring, operating commands |
| [`xcompose/README.md`](xcompose/README.md) | Full XCompose guide: chain, every sequence (Omarchy, system, custom), syntax, rules for adding more |
| [`bijoy-bangla-keyboard-setup.md`](bijoy-bangla-keyboard-setup.md) | Bijoy 52 Bangla layout via fcitx5/m17n (not OpenBangla) |
| [`probhat-bangla-keyboard-setup.md`](probhat-bangla-keyboard-setup.md) | Probhat (প্রভাত) fixed Bangla layout via fcitx5/m17n: layout tables, typing rules, practice resources |

## Configs

| Path | What it is |
| --- | --- |
| [`kanata/kanata.kbd`](kanata/kanata.kbd) | The Kanata layer config |
| [`kanata/kanata.service`](kanata/kanata.service) | systemd unit |
| [`kanata/99-uinput.rules`](kanata/99-uinput.rules) | udev rule for `/dev/uinput` access |
| [`xcompose/.XCompose`](xcompose/.XCompose) | Compose sequences: Omarchy defaults + custom starter pack |
| [`kanata-layer-indicator/`](kanata-layer-indicator/) | Snapshot of the Omarchy bar widget showing the active layer (see note below) |

## Where things live

- **`~/.XCompose` is a symlink into this repo**
  (`xcompose/.XCompose`), so this repo is the single source for Compose
  sequences and `git status` here is the drift detector. Apply edits with
  `omarchy restart xcompose`. This repo is public — no email, tokens, or
  private snippets in that file, ever.
- **`~/.config/kanata/kanata.kbd` is a symlink into my dotfiles repo**;
  `kanata/kanata.kbd` here is a synced copy kept with the design docs.
  Kanata edits must land in both places or they drift. Validate with
  `kanata --cfg ~/.config/kanata/kanata.kbd --check`, hot-reload with
  `kanata msg -p 127.0.0.1:5829 reload`.
- **The bar widgets have their own repos** —
  [omarchy-kanata-layer-indicator](https://github.com/snowfox-rubait/omarchy-kanata-layer-indicator)
  and
  [omarchy-kanata-restart](https://github.com/snowfox-rubait/omarchy-kanata-restart).
  The `kanata-layer-indicator/` copy here is a snapshot from before the
  split and is not kept in sync.

## Reproduce

Follow [`kanata-setup.md`](kanata-setup.md) — it has the install steps,
the Hyprland `kb_options = "compose:menu"` piece, the XCompose symlink,
and the verification commands, all re-verified live on the PC.

## License

MIT — see [`LICENSE`](LICENSE). The Bijoy `.mim` files referenced in the
Bangla setup notes are third-party (see that document).
