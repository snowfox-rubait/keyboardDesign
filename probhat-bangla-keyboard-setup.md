# Probhat Bangla Keyboard Setup (Linux / Arch / Omarchy)

প্রভাত (Probhat) is a free, Unicode-based, fixed-layout Bangla keyboard
by Taneem Ahmed (Ankur / Ekushey project). Its mapping is
phonetic-flavoured — consonants sit near their English sound — but typing
is fully fixed: every key always produces the same Bangla character, with
no transliteration engine and no candidate window. Enabled here
2026-12-28 for practice, alongside Bijoy
([`bijoy-bangla-keyboard-setup.md`](bijoy-bangla-keyboard-setup.md)) and
Avro Phonetic.

## How it is enabled here

Probhat ships with the system two ways: the m17n table
`/usr/share/m17n/bn-probhat.mim` and the XKB layout `bd(probhat)`. This
setup uses the **m17n route through fcitx5**, same as Bijoy and Avro —
no package to install, just one entry in `~/.config/fcitx5/profile`:

```ini
[Groups/0/Items/3]
# Name
Name=m17n_bn_probhat
# Layout
# Layout=
```

Profile order is now: `keyboard-us`, `m17n_bn_bijoyUnicode`,
`m17n_bn_probhat`. Switch input methods with **Super+I** (Omarchy) and
cycle to Probhat. Verified 2026-12-28:
`fcitx5-remote -s m17n_bn_probhat` switches to it and back cleanly.

Avro Phonetic was temporarily disabled the same day (removed from the
profile only, so it leaves the Super+I cycle while Probhat is being
practised). Its file `~/.m17n.d/bn-avro-phonetic.mim` is untouched; to
turn it back on, re-add a `m17n_bn_avro-phonetic` item to the profile
(stop fcitx5 first, as below) or add `avro-phonetic (M17N)` in
fcitx5-configtool.

To edit the profile by hand, stop fcitx5 first
(`systemctl --user stop omarchy-fcitx5.service`) — it rewrites the file
while running — then start it again.

## The layout

Press Compose... no — just type. Keys below are the physical QWERTY keys
in Kanata `base`. Shift gives the aspirated/heavier partner of a
consonant, and the independent vowel where the plain key is a vowel sign.

### Consonants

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

### Vowels: sign on the plain key, independent vowel on Shift

| Key | Sign (কার) | Shift | | Key | Sign | Shift |
| --- | --- | --- | --- | --- | --- | --- |
| `a` | া | অ | | `y` | এ | ঐ |
| `i` | ি | ই | | `o` | ও | ঔ |
| `u` | ু | উ | | `[` | ে | ৈ (`{`) |
| `e` | ী | ঈ | | `]` | ো | ৌ (`}`) |
| `w` | ূ | ঊ | | `<` | ৃ | ঁ (`>`) |
| `v` | আ | ঋ | | | | |

### Everything else

| Key | Result | | Key | Result |
| --- | --- | --- | --- | --- |
| `1`–`0` | ১২৩৪৫৬৭৮৯০ | | `/` | ্ (হসন্ত) |
| `&` | ঞ | | `.` | । (দাঁড়ি) |
| `*` | ৎ | | `` ` `` | ZWJ |
| `$` | ৳ | | `\` | ZWNJ |
| `\|` | ॥ | | `;` `'` `,` `-` `=` | themselves |

## Typing rules

- **Logical Unicode order:** consonant first, then its vowel sign — even
  ি, which is drawn before the consonant. কি = `k` `i`.
- **Conjuncts (যুক্তবর্ণ):** consonant + `/` (হসন্ত) + consonant.
  ক্ষ = `k` `/` `S`, প্র = `p` `/` `r`, কর্ম = `k` `r` `/` `m`.
- **Reph** is just র + হসন্ত in logical order: র্ = `r` `/`, then the
  next consonant.
- Examples: আমি = `v m i`, বাংলা = `b a L l a`,
  প্রভাত = `p / r B a f`, কেমন আছো = `k [ m n` space `v C ]`.

## Kanata interaction

Probhat's core is plain+Shift, which Kanata `base` passes through, so
practice needs no layer changes. One caveat: Probhat's AltGr layer
(rare glyphs — currency numerators ৴৵৶, ঌ, ৡ, avagraha ঽ, nukta ়,
vocalic signs) is **unreachable here**, because Right Alt is the Kanata
`r1` layer key. Nothing in normal Bangla typing lives on that layer;
ZWJ/ZWNJ are on plain keys. If those glyphs are ever needed, they need
another route (XCompose, character picker), not an AltGr remap.

## Practice resources

- Printable A4 chart + on-screen practice keyboard (keys light up as you
  type): https://keyslingo.com/cheat-sheets/bangla-probhat
- Avro vs Probhat vs National comparison and learning advice:
  https://typekori.vercel.app/en/guide/avro-probhat-national-layouts
- The authoritative key table on this machine:
  `/usr/share/m17n/bn-probhat.mim`
