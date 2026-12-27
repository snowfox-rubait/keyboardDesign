# Bangla Keyboard Setup (Linux / Arch / Omarchy)

Bangla typing on this machine: Bijoy 52 and Probhat (প্রভাত) fixed
layouts, plus Avro Phonetic (currently disabled), all through fcitx5 +
m17n. Last updated 2026-12-28.

## Current state

fcitx5 profile (`~/.config/fcitx5/profile`) order, cycled with
**Super+I** (Omarchy):

| Input method | Layout | State |
| --- | --- | --- |
| `keyboard-us` | English (US) | enabled |
| `m17n_bn_bijoyUnicode` | Bijoy 52 Unicode | enabled, DefaultIM |
| `m17n_bn_probhat` | Probhat (প্রভাত) | enabled 2026-12-28, for practice |
| `m17n_bn_avro-phonetic` | Avro Phonetic | temporarily disabled 2026-12-28 (profile only; file kept) |

To edit the profile by hand, stop fcitx5 first
(`systemctl --user stop omarchy-fcitx5.service`), **wait for the process
to exit** — it rewrites the profile on stop and will overwrite edits
made too early — then edit and start it again.

## Quick Answer: Is this OpenBangla Keyboard?

**No.** This is **not** OpenBangla Keyboard.

- **Not OpenBangla Keyboard:** OpenBangla is a separate standalone
  application/engine (usually tied to IBus). It is not installed or used
  here.
- **What is used instead:** Native **Fcitx5 + m17n** (`fcitx5-m17n`)
  using `.mim` input method mapping files:
  - `~/.m17n.d/bn-bijoyUnicode.mim` (Bijoy 52 Unicode layout)
  - `~/.m17n.d/bn-bijoyClassic.mim` (Bijoy Classic ANSI layout)
  - `~/.m17n.d/bn-avro-phonetic.mim` (Avro phonetic typing)
  - `/usr/share/m17n/bn-probhat.mim` (Probhat, ships with m17n-db)
- **Why:** It runs directly inside Omarchy's pre-existing Fcitx5
  environment without needing an extra background daemon, third-party
  GUI, or conflicting IBus dependencies.

## Why fcitx5, not ibus

Omarchy ships fcitx5 by default (used for XCompose). Installing ibus
alongside it causes both input-method frameworks to run simultaneously
and fight over `GTK_IM_MODULE` / `QT_IM_MODULE` / `XMODIFIERS` — leads to
flaky or broken Bangla input in some apps. Stick to fcitx5 only unless
you deliberately rip fcitx5 out first.

The same `.mim` files work under ibus too (`ibus-m17n` package) if
you're ever on a non-Omarchy system without this conflict.

## Bijoy setup steps

Source project: https://github.com/nazdridoy/bijoyLinux
(Modified `.mim` files derived from Ananda Computers' official Bijoy
files — copyright © Mustafa Jabbar. Used here for personal typing setup
only.)

1. Install the m17n engine for fcitx5:
   ```bash
   sudo pacman -S fcitx5-m17n fcitx5-configtool fcitx5-qt fcitx5-gtk
   ```

2. Clone the layout files and copy them into place:
   ```bash
   git clone https://github.com/nazdridoy/bijoyLinux.git
   cd bijoyLinux
   cp -rvf ./m17n.d ~/.m17n.d
   ```

3. Restart fcitx5 so it picks up the new engine:
   ```bash
   fcitx5 -r
   ```
   (or just log out/in)

4. Open the config tool and add the input method:
   ```bash
   fcitx5-configtool
   ```
   Go to **Input Method** tab → Add → search "Bengali" →
   select **`bijoyUnicode (M17N)`** → Add.

   (`bijoyClassic (M17N)` is also available if you ever need the old
   ANSI/SutonnyMJ encoding for legacy documents — Unicode is what you
   want for everyday typing.)

5. Make sure you have at least two input methods enabled (e.g. English
   (US) + bijoyUnicode) — the toggle hotkey switches between them.

If the ibus route is ever needed instead:

```bash
sudo pacman -S ibus ibus-m17n
cp -rvf ./m17n.d ~/.m17n.d
ibus-setup
```

Then add the Bijoy layout under the Input Method tab there. Don't run
this alongside fcitx5 — pick one.

## Probhat (প্রভাত)

Enabled 2026-12-28 for practice. Dedicated guide:
[`probhat-guide.md`](probhat-guide.md) — setup steps, full layout
tables, typing rules, Kanata/AltGr caveat, practice resources.

## Avro Phonetic (currently disabled)

Avro is phonetic (type `ami banglay likhi` → converts to Bengali),
unlike the fixed Bijoy/Probhat layouts. Different typing style, same
m17n mechanism — just another `.mim` file in the same folder.

Source: https://github.com/avro-phonetic/Avro-Phonetic-m17n

```bash
git clone https://github.com/avro-phonetic/Avro-Phonetic-m17n.git
cd Avro-Phonetic-m17n
cp -v bn-avro-phonetic.mim ~/.m17n.d/
fcitx5 -r
```

Then in `fcitx5-configtool` → Input Method tab → Add → search "Bengali"
→ select **`avro-phonetic (M17N)`** → Add.

**Current state:** temporarily disabled 2026-12-28 while Probhat is
being practised — removed from the fcitx5 profile only, so it leaves
the Super+I cycle. `~/.m17n.d/bn-avro-phonetic.mim` is untouched; to
turn it back on, re-add a `m17n_bn_avro-phonetic` item to the profile
(stop fcitx5 first) or add it in fcitx5-configtool as above.

## Switching between English and Bangla

**Super+I** cycles the enabled input methods (Omarchy). The fcitx5
default toggle Ctrl+Space may also work; if it does nothing (Hyprland
may bind it elsewhere), set a custom hotkey in `fcitx5-configtool` →
**Global Options** tab → "Trigger Input Method" / "Enumerate Input
Method".
