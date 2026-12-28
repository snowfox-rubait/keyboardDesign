# XCompose guide

Compose-key sequences for this keyboard setup: what is configured, where it
lives, every sequence available, and how to add more without breaking the
existing ones. Last updated 2026-12-28.

## How Compose works here

Press **Super** (tap, into the `r2` Kanata layer), then **`c`**, then the
sequence keys in `base`. Example: Super, `c`, `m`, `s` = 😄 (confirmed
in-hand 2026-12-28). Three parts, all required:

1. **Kanata** (`kanata/kanata.kbd`): `r2` `c` = `@compose_key`
   `(multi menu @to_base)` — emits the `menu` keycode and returns to `base`.
   Kanata has no native Compose output; its `comp` key is context-menu.
2. **Hyprland** (`~/.config/hypr/input.lua`): `kb_options = "compose:menu"`
   remaps `menu` to `Multi_key` at the XKB level. Omarchy's stock
   `omarchy:shift_caps_compose` (Shift+CapsLock) does not work here because
   Kanata intercepts Caps before XKB sees it.
3. **Sequences** (`~/.XCompose`): served by fcitx5
   (`omarchy-fcitx5.service`, `XCOMPOSEFILE=/home/test/.XCompose` in the
   session environment).

`r2` `c` is the only Compose key in the Kanata layers. `c` in `r1`/`r1s`
used to emit `menu`; it was set to `XX` on 2026-12-28 because
`compose:menu` had silently turned it into a second Compose key, and the
context-menu function is currently unassigned in the layers. A physical
Menu key is not in `defsrc`, passes through unmapped, and therefore also
acts as Compose; intercepting it would mean adding `menu` to `defsrc` and
mapping it in every layer (open decision).

## Where the config lives

- `~/.XCompose` is a **symlink** to `xcompose/.XCompose` in this repo
  (since 2026-12-28). Editing either path edits the same file, and
  `git status` in this repo is the drift detector. Nothing rewrites
  `~/.XCompose` atomically, so the link is safe — but it dangles if this
  clone moves or is deleted, and Compose then loses all user sequences
  until re-linked:

  ```bash
  ln -sfn "$PWD/xcompose/.XCompose" ~/.XCompose
  omarchy restart xcompose
  ```

- **Apply any edit** with `omarchy restart xcompose` (restarts fcitx5).
- This repo is **public**. Never put an email address, password, token, or
  private snippet in `.XCompose` — committing publishes it permanently in
  git history. That is why the Identification slots below stay empty:
  Vaultwarden autofill covers login forms, which is where email-typing
  actually repeats. If private snippets are ever wanted, they belong in a
  separate uncommitted/private file included from here, not in this file.

## What the file contains

`xcompose/.XCompose` is three layers, in order:

1. `include "/usr/share/omarchy/default/xcompose"` — Omarchy's defaults,
   which themselves start with `include "%L"`, the system table
   (`/usr/share/X11/locale/en_US.UTF-8/Compose`, ~5,200 lines).
2. Identification slots (empty, see above).
3. The custom starter pack (2026-12-28), documented below.

Later definitions override earlier ones for the same sequence, so the
custom section *could* override system sequences — by design it does not:
every custom sequence was conflict-checked against the system table and
Omarchy's file, none overrides an existing sequence, and none is a prefix
of another (a prefix sequence would shadow or delay the longer one).

## Sequences

All sequences below start with Compose (Super tap, `c`). Keys are pressed
one at a time, in order.

### Omarchy emoji (`m` + letter)

From `/usr/share/omarchy/default/xcompose`. The Omarchy manual documents
these at the end of its Hotkeys page, written as `Shift + CapsLock M S`
etc. — same sequences, different Compose key.

| Keys | Result | Clue | | Keys | Result | Clue |
| --- | --- | --- | --- | --- | --- | --- |
| `m s` | 😄 | smile | | `m m` | 💰 | money |
| `m c` | 😂 | cry | | `m x` | 🎉 | xellebrate |
| `m l` | 😍 | love | | `m 1` | 💯 | 100% |
| `m v` | ✌️ | victory | | `m t` | 🥂 | toast |
| `m h` | ❤️ | heart | | `m p` | 🙏 | pray |
| `m y` | 👍 | yes | | `m i` | 😉 | wink |
| `m n` | 👎 | no | | `m o` | 👌 | OK |
| `m f` | 🖕 | fuck | | `m g` | 👋 | greeting |
| `m w` | 🤞 | wish | | `m a` | 💪 | arm |
| `m r` | 🤘 | rock | | `m b` | 🤯 | blowing |
| `m k` | 😘 | kiss | | `m e` | 🙄 | eyeroll |
| `m d` | 🤤 | drool | | | | |

Free `m` letters if more emoji are wanted: `j`, `q`, `u`, `z`.

### Completions

| Keys | Result | Notes |
| --- | --- | --- |
| `space space` | — | Omarchy typography |
| `space n` | (empty) | Identification: name slot, intentionally blank |
| `space e` | (empty) | Identification: email slot, intentionally blank |

### Useful system sequences (already available, no custom lines)

The system table is far bigger than the Omarchy subset. Verified present
in `/usr/share/X11/locale/en_US.UTF-8/Compose` on this machine:

| Keys | Result | | Keys | Result |
| --- | --- | --- | --- | --- |
| `- >` | → | | `< =` | ≤ |
| `< -` | ← | | `> =` | ≥ |
| `- -` | — | | `/ =` | ≠ |
| `- .` | – | | `~ ~` | ≈ |
| `. .` | … | | `o o` | ° |
| `. =` | • | | `+ -` | ± |
| `: )` | ☺ | | `x x` | × |
| `< 3` | ♥ | | `: -` | ÷ |
| `' e` | é (accents generally: mark + letter) | | `8 8` | ∞ |
| `o c` | © | | `m u` | µ |
| `t m` | ™ | | `1 2` | ½ |

Note `- ^` is ¯ (macron) in the system table, not ↑ — see custom arrows.

### Custom starter pack (2026-12-28)

Emoticons — type the emoticon, get the emoji:

| Keys | Result | | Keys | Result |
| --- | --- | --- | --- | --- |
| `: D` | 😀 | | `+ 1` | 👍 |
| `X D` | 😂 | | `- 1` | 👎 |
| `T _ T` | 😭 | | `: < 3` | 💜 |
| `X _ X` | 💀 | | `; < 3` | 💙 |
| `B )` | 😎 | | `* *` | ✨ |
| `u w u` | 🥺 | | | |

Arrows and symbols with no system sequence (`c k` was taken by ǩ, hence
`o k` for check):

| Keys | Result | | Keys | Result |
| --- | --- | --- | --- | --- |
| `a u` | ↑ | | `s t` | ★ |
| `a d` | ↓ | | `f x` | 🦊 |
| `o k` | ✓ | | `t k` | ৳ (taka) |
| `c x` | ✗ | | | |

Keyboard symbols, `k` prefix (for keymap documentation):

| Keys | Result | | Keys | Result |
| --- | --- | --- | --- | --- |
| `k s` | ⇧ | | `k b` | ⌫ |
| `k c` | ⌃ | | `k x` | ⎋ |
| `k a` | ⌥ | | `k t` | ⇥ |
| `k w` | ⊞ | | `k l` | ⇪ |
| `k e` | ⏎ | | | |

Box drawing, `b` prefix; digits follow numpad positions
(7/9/1/3 corners, 8/2/4/6 tees, 5 cross):

| Keys | Result | | Keys | Result |
| --- | --- | --- | --- | --- |
| `b h` | ─ | | `b 5` | ┼ |
| `b v` | │ | | `b 8` | ┬ |
| `b 7` | ┌ | | `b 2` | ┴ |
| `b 9` | ┐ | | `b 4` | ├ |
| `b 1` | └ | | `b 6` | ┤ |
| `b 3` | ┘ | | | |

Kaomoji and text snippets (public-safe strings only):

| Keys | Result |
| --- | --- |
| `s h r` | ¯\_(ツ)_/¯ |
| `t f` | (╯°□°)╯︵ ┻━┻ |
| `l e n` | ( ͡° ͜ʖ ͡°) |
| `t d` | `- [ ] ` (markdown todo) |
| `t x` | `- [x] ` (markdown done) |
| `g h` | `github.com/snowfox-rubait/` |
| `a w w` | Assalamualaikum Warahmatullahi Wabarakatuh |
| `w a w w` | Walaikum Assalam Warahmatullahi Wabarakatuh |

## Adding your own sequences

Syntax, one per line in `xcompose/.XCompose`:

```
<Multi_key> <key1> <key2> : "result"  # comment
```

- Key names are X11 keysym names (`colon`, `less`, `asterisk`,
  `parenright`, `underscore`, `semicolon`, `space`), not literal
  characters. Letters/digits are themselves; shifted letters are capital
  keysyms (`<X>`, `<D>`, `<T>`).
- The result can be a whole string, not just one character. There is no
  reliable way to embed a newline, and sequences never fire in
  password/PIN fields.
- Design rules used for the starter pack, keep them:
  1. **Mnemonic or iconic** — if you have to look it up, it will not be
     used. Emoticon-shaped and prefix-namespaced (`m`, `k`, `b`) sequences
     survive; giant imported tables (some public ones run to tens of
     thousands of sequences) do not.
  2. **Conflict-check before adding** against all three layers: the
     system table, Omarchy's default file, and this file. Check both
     directions — the new sequence must not already exist (unless
     overriding on purpose) and must not be a prefix of an existing
     sequence or extend one.
  3. **Public-safe only** — this file is in a public repo (see above).
- After editing: `omarchy restart xcompose`, test the sequence in a real
  app, then commit. A sequence that parses but was shadowed by an earlier
  definition fails silently, so the in-hand test is the verification.

## References

- Omarchy manual, Hotkeys (emoji/completions at the end):
  https://omarchy.org/manual/hotkeys/
- Omarchy manual, Dotfiles (`~/.XCompose` row):
  https://omarchy.org/manual/dotfiles/
- Emoticon-sequence inspiration: https://crescentro.se/posts/compose-key/
- Namespaced symbol sets (Greek/math/box/keyboard prefixes):
  https://github.com/phil-bowens/xcompose-stem
- Whole-string results, no-newline/password-field limits:
  https://hackaday.com/2025/12/30/linux-fu-compose-yourself/
- System table on this machine:
  `/usr/share/X11/locale/en_US.UTF-8/Compose`
