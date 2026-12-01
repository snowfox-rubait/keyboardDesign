# Bijoy Bangla Keyboard Setup (Linux / Arch / Omarchy)

Setup notes for getting the Bijoy 52 Unicode keyboard layout working via fcitx5,
using the `bijoyLinux` project's m17n config files.

Source project: https://github.com/nazdridoy/bijoyLinux
(Modified `.mim` files derived from Ananda Computers' official Bijoy files —
copyright © Mustafa Jabbar. Used here for personal typing setup only.)

## Quick Answer: Is this OpenBangla Keyboard?

**No.** This is **not** OpenBangla Keyboard.

If anyone asks what is used for Bangla typing or whether this is OpenBangla:
- **Not OpenBangla Keyboard:** OpenBangla is a separate standalone application/engine (usually tied to IBus). It is not installed or used here.
- **What is used instead:** Native **Fcitx5 + m17n** (`fcitx5-m17n`) using `.mim` input method mapping files:
  - `bn-bijoyUnicode.mim` (Bijoy 52 Unicode layout)
  - `bn-bijoyClassic.mim` (Bijoy Classic ANSI layout)
  - `bn-avro-phonetic.mim` (Avro phonetic typing)
- **Why:** It runs directly inside Omarchy's pre-existing Fcitx5 environment without needing an extra background daemon, third-party GUI, or conflicting IBus dependencies.

## Why fcitx5, not ibus

Omarchy ships fcitx5 by default (used for XCompose). Installing ibus alongside
it causes both input-method frameworks to run simultaneously and fight over
`GTK_IM_MODULE` / `QT_IM_MODULE` / `XMODIFIERS` — leads to flaky or broken
Bangla input in some apps. Stick to fcitx5 only unless you deliberately rip
fcitx5 out first.

The same `.mim` files work under ibus too (`ibus-m17n` package) if you're ever
on a non-Omarchy system without this conflict.

## Setup steps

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
   ANSI/SutonnyMJ encoding for legacy documents — Unicode is what you want
   for everyday typing.)

5. Make sure you have at least two input methods enabled (e.g. English (US) +
   bijoyUnicode) — the toggle hotkey switches between them.

## Switching between English and Bangla

Default toggle: **Ctrl+Space**

If that doesn't do anything (Hyprland/Omarchy may already bind it elsewhere),
set a custom hotkey in `fcitx5-configtool` → **Global Options** tab →
"Trigger Input Method" / "Enumerate Input Method".

## If ibus route is ever needed instead

```bash
sudo pacman -S ibus ibus-m17n
cp -rvf ./m17n.d ~/.m17n.d
ibus-setup
```
Then add the Bijoy layout under the Input Method tab there. Don't run this
alongside fcitx5 — pick one.

## Adding Avro Phonetic too

Avro is phonetic (type `ami banglay likhi` → converts to Bengali), unlike
Bijoy's fixed key-position layout. Different typing style, same m17n
mechanism — just another `.mim` file in the same folder.

Source: https://github.com/avro-phonetic/Avro-Phonetic-m17n

```bash
git clone https://github.com/avro-phonetic/Avro-Phonetic-m17n.git
cd Avro-Phonetic-m17n
cp -v bn-avro-phonetic.mim ~/.m17n.d/
fcitx5 -r
```

Then in `fcitx5-configtool` → Input Method tab → Add → search "Bengali" →
select **`avro-phonetic (M17N)`** → Add.

With Bijoy + Avro + English all enabled, the toggle hotkey (Ctrl+Space or
whatever's set in Global Options) just cycles through whichever ones are in
the enabled list.
