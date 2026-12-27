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

## Probhat (প্রভাত) setup steps

Probhat is a free, Unicode-based, fixed-layout Bangla keyboard by
Taneem Ahmed (Ankur / Ekushey project). Its mapping is
phonetic-flavoured — consonants sit near their English sound — but
typing is fully fixed: every key always produces the same Bangla
character, with no transliteration engine and no candidate window.

It ships with the system two ways: the m17n table
`/usr/share/m17n/bn-probhat.mim` and the XKB layout `bd(probhat)`. This
setup uses the **m17n route through fcitx5**, same as Bijoy — no package
to install beyond the m17n engine above. Either add
**`probhat (M17N)`** in `fcitx5-configtool` (Input Method tab → Add →
search "Bengali"), or add the entry to `~/.config/fcitx5/profile` by
hand (stop fcitx5 first, see Current state):

```ini
[Groups/0/Items/2]
# Name
Name=m17n_bn_probhat
# Layout
# Layout=
```

(Item index depends on how many input methods precede it.) Verified
2026-12-28: `fcitx5-remote -s m17n_bn_probhat` switches to it and back
cleanly.

### The Probhat layout

Keys below are the physical QWERTY keys in Kanata `base`. Shift gives
the aspirated/heavier partner of a consonant, and the independent vowel
where the plain key is a vowel sign.

Consonants:

| Key | Plain | Shift | | Key | Plain | Shift |
| --- | --- | --- | --- | --- | --- | --- |
| `q` | দ | ধ | | `j` | জ | ঝ |
| `r` | র | ড় | | `k` | ক | খ |
| `t` | ট | ঠ | | `l` | ল | ং |
| `p` | প | ফ | | `z` | য় | য |
| `s` | স | ষ | | `x` | শ | ঢ় |
| `d` | ড | ঢ | | `c` | চ | ছ |
| `f` | ত | থ | | `b` | ব | ভ |
| `g` | গ | ঘ | | `n` | ন | ণ |
| `h` | হ | ঃ | | `m` | ম | ঙ |

Vowels — sign (কার) on the plain key, independent vowel on Shift:

| Key | Sign | Shift | | Key | Sign | Shift |
| --- | --- | --- | --- | --- | --- | --- |
| `a` | া | অ | | `y` | এ | ঐ |
| `i` | ি | ই | | `o` | ও | ঔ |
| `u` | ু | উ | | `[` | ে | ৈ (`{`) |
| `e` | ী | ঈ | | `]` | ো | ৌ (`}`) |
| `w` | ূ | ঊ | | `<` | ৃ | ঁ (`>`) |
| `v` | আ | ঋ | | | | |

Everything else:

| Key | Result | | Key | Result |
| --- | --- | --- | --- | --- |
| `1`–`0` | ১২৩৪৫৬৭৮৯০ | | `/` | ্ (হসন্ত) |
| `&` | ঞ | | `.` | । (দাঁড়ি) |
| `*` | ৎ | | `` ` `` | ZWJ |
| `$` | ৳ | | `\` | ZWNJ |
| `\|` | ॥ | | `;` `'` `,` `-` `=` | themselves |

### Probhat typing rules

- **Logical Unicode order:** consonant first, then its vowel sign —
  even ি, which is drawn before the consonant. কি = `k` `i`.
- **Conjuncts (যুক্তবর্ণ):** consonant + `/` (হসন্ত) + consonant.
  ক্ষ = `k` `/` `S`, প্র = `p` `/` `r`, কর্ম = `k` `r` `/` `m`.
- **Reph** is just র + হসন্ত in logical order: র্ = `r` `/`, then the
  next consonant.
- Examples: আমি = `v m i`, বাংলা = `b a L l a`,
  প্রভাত = `p / r B a f`, কেমন আছো = `k [ m n` space `v C ]`.

### Probhat + Kanata

Probhat's core is plain+Shift, which Kanata `base` passes through, so
practice needs no layer changes. One caveat: Probhat's AltGr layer
(rare glyphs — currency numerators ৴৵৶, ঌ, ৡ, avagraha ঽ, nukta ়,
vocalic signs) is **unreachable here**, because Right Alt is the Kanata
`r1` layer key. Nothing in normal Bangla typing lives on that layer;
ZWJ/ZWNJ are on plain keys. If those glyphs are ever needed, they need
another route (XCompose, character picker), not an AltGr remap.

### Probhat practice resources

- Printable A4 chart + on-screen practice keyboard (keys light up as
  you type): https://keyslingo.com/cheat-sheets/bangla-probhat
- Avro vs Probhat vs National comparison and learning advice:
  https://typekori.vercel.app/en/guide/avro-probhat-national-layouts
- The authoritative key table on this machine:
  `/usr/share/m17n/bn-probhat.mim`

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
