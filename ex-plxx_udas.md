# Player Overrides - old plxx.udas guide

Resident Evil 4 keeps each character's models, textures and animations in their own file (`BIO4\Em\pl00.udas.lfs` is Leon, `pl01` Ashley, `pl0b` Ada, and so on). When the trainer lets a character use something that character does not own (Ashley throwing a grenade, Hunk holding a knife...), the data comes from a shared block of **entries** that the trainer prepares in memory every time the game loads a character.

That block used to be a file, `plxx.udas`, that modders edited by hand. **It no longer exists.** Every entry is now taken from the game's own files, and any entry can be replaced by a loose file. This document explains how and lists every entry.

## 1. Replacing an entry

Put a file in:

```
<game folder>\Bin32\kreed\sideload\User\Player Overrides\
```

named after the entry number and its type:

| File | Replaces |
|---|---|
| `043.FCV` | entry 43 (an animation) |
| `040.BIN` | entry 40 (a model) |
| `041.TPL` | entry 41 (a texture table) |
| `043.FCV.lfs` | the same, LFS-compressed |

Rules:

- The number is the entry number of section 4 (1 to 3 digits, `7` and `007` both work).
- The extension has to be the entry's own type. A `043.BIN` is ignored because entry 43 is an FCV.
- The file is checked: an FCV has to look like an FCV, a TPL has to start with the TPL signature, a BIN has to be at least 0x60 bytes, size between 64 bytes and 16 MB. A bad file is ignored and the trainer's data for that entry is used.
- The size can be bigger or smaller than the original.
- A loose file wins over everything else.
- Files are read when the game starts. Edit the file, restart the game.
- Entries not listed in section 4 do not exist, a file for them is ignored.

### Textures of the Ashley knife

The female knife (`040.BIN` + `041.TPL`) uses two DDS images that are loaded as separate files, in the same folder:

- `knife_ash_diff.dds`: diffuse (DXT1, 1024x1024 in the shipped version)
- `knife_ash_bump.dds`: bump (DXT5, 512x512 in the shipped version)

They have to be DXT1 or DXT5 with all their mip maps. If either is missing or invalid, the female knife is drawn without texture.

### Texture stubs

Entries marked "texture stub" are 64-byte TPLs, the trainer points their image at the game's own image packs at startup. If you provide your own file for one of them, it is used as is and the image reference is not touched.

## 2. Which slot the game reads

The game reads some slots of the player data directly. For characters that do not own them, the trainer redirects the slot to another entry before the game reads it:

| Character group | Slot the game reads | ...is taken from entry |
|---|---|---|
| Female (Ashley, Ada) | 9 / 10 | 40 / 41 |
| | 31 | 42 |
| | 78 | 60 |
| | 90, 91 | 43, 44 |
| | 92, 93 | 45, 46 |
| | 125 to 130 | 47 to 52 |
| Ashley only | 41, 42, 43, 44 (her own file, patched in memory, not in the plxx) | 33, 34, 35, 36 |
| Male, except Krauser (Leon, Hunk, Wesker...) | 31 | 53 |
| | 125 to 130 | 54 to 59 |
| Krauser | 31, 125 to 130 | his own entries 31, 125 to 130 |
| Ashley only | 20 (her own file, empty in the game), the right hand while a grenade is equipped | 137 |

So, to change the knife-aiming animations Ashley uses, edit entries 47 to 52, not 125 to 130.

### Grenade hands

**Ashley** has no open hand to hold a grenade, so the trainer gives her entry 137 (`137.BIN`) when a hand, flash or incendiary grenade is equipped. It needs no TPL: it uses the texture table of the costume she is wearing, and the trainer points its material at the same image her normal right hand uses (the number changes from costume to costume, so whatever number is inside `137.BIN` is overwritten). Only the first material of the hand is changed. Without `137.BIN` she keeps her normal hand.

**Ada** does not use an entry of this list, and a `Player Overrides` file does not change her grenade hand. Normally it is the hand that comes inside the grenade's own weapon file, as in the original game. Only with Ada Cinematic on does the trainer switch to the hand of her player file (slot 020).

## 3. Character files named in the list

| File | Character |
|---|---|
| `pl00` | Leon |
| `pl08`, `pl09`, `pl10` | Leon, other costumes |
| `pl01` | Ashley |
| `pl0b`, `pl0c`, `pl16` | Ada |
| `pl06` | Hunk |
| `pl0a` | Krauser |
| `pl0d` | Wesker |
| `emXX` | enemy files (animations that the player never owned) |

`file[N]` means entry N of that file, counted from 0, as the UDAS tools number them.

## 4. Entry list

| Entry | Type | Bytes | What it is | Source |
|---|---|---|---|---|
| 009 | BIN | 71168 | Knife model (BIN) for male characters that do not own one (Hunk, Wesker), Leon's knife | `pl00[9]` |
| 010 | TPL | 64 | Knife textures (TPL) for entry 9 | `pl00[1]` (TPL) + image of pack `01000000` |
| 031 | FCV | 7232 | Knife-drawing (krauser's animation) | `pl0a[31]` |
| 032 | SEQ | 128 | SEQ of the knife ready animation (Krauser) | `pl0a[32]` (same data also in `pl21[115]`) |
| 033 | FCV | 13728 | Falling down from a ledge, first motion (ada's animation), used by Ashley (her own entry 41) | `pl16[41]` |
| 034 | SEQ | 192 | SEQ of entry 33, sound cues and effects | `pl16[42]` (same data also in `pl0b[42]`) |
| 035 | FCV | 7456 | Falling down from a ledge, landing motion (Ashley's own animation), used by Ashley (her own entry 43). The camera joints are replaced by Ada's, re-timed to Ashley's 45 frames, without that the camera stays tilted | **file shipped with the trainer** (`035.FCV.lfs`, made from `pl01[43]`) |
| 036 | SEQ | 192 | SEQ of entry 35, Ashley's own landing sequence, used for her own entry 44. Its sound cue 22 is changed to 21, which is the landing sound in the sound bank that follows Ada's layout | `pl01[44]` |
| 040 | BIN | 142336 | Knife model (BIN) for Ashley | **file shipped with the trainer** (`040.BIN.lfs`) |
| 041 | TPL | 128 | Knife textures (TPL) for entry 40, two images loaded from `knife_ash_diff.dds` and `knife_ash_bump.dds` | **file shipped with the trainer** (`041.TPL.lfs`) |
| 042 | FCV | 6496 | Knife-drawing (ada's animation) | `pl16[31]` |
| 043 | FCV | 7936 | Jumping to another platform (ada's animation) | **file shipped with the trainer** (`043.FCV.lfs`) |
| 044 | FCV | 10528 | Landing jump and getting up (ada's animation) | `pl16[91]` |
| 045 | SEQ | 128 | SEQ of the ledge jump for female characters (read as slot 92) | `pl0b[92]` (same data also in `pl0c[92]`, `pl16[92]`, `pl02[93]`) |
| 046 | SEQ | 160 | SEQ of the ledge jump for female characters (read as slot 93) | `pl0b[93]` (same data also in `pl0c[93]`, `pl16[93]`, `pl02[94]`) |
| 047 | FCV | 5184 | Knife aiming forward (ada's animation) | `pl0b[125]` (same data also in `pl0c[125]`, `pl02[126]`) |
| 048 | FCV | 6400 | Knife slash aiming forward (ada's animation) | `pl0b[126]` (same data also in `pl0c[126]`, `pl02[127]`) |
| 049 | FCV | 5344 | Knife aiming up (ada's animation) | `pl0b[127]` (same data also in `pl0c[127]`, `pl02[128]`) |
| 050 | FCV | 6624 | Knife slash aiming up (ada's animation) | `pl0b[128]` (same data also in `pl0c[128]`, `pl02[129]`) |
| 051 | FCV | 5408 | Knife aiming down (ada's animation) | `pl0b[129]` (same data also in `pl0c[129]`, `pl02[130]`) |
| 052 | FCV | 6400 | Knife slash aiming down (ada's animation) | `pl0b[130]` (same data also in `pl0c[130]`, `pl02[131]`) |
| 053 | FCV | 6272 | Knife-drawing (leon's animation) | `pl00[31]` (same data also in `pl06[31]`, `pl0d[31]`, `pl10[31]`) |
| 054 | FCV | 5280 | Knife aiming forward (leon's animation) | `pl00[125]` (same data also in `pl06[125]`, `pl0d[125]`, `pl10[125]`) |
| 055 | FCV | 5056 | Knife slash aiming forward (leon's animation) | `pl00[126]` (same data also in `pl06[126]`, `pl0d[126]`, `pl10[126]`) |
| 056 | FCV | 5248 | Knife aiming up (leon's animation) | `pl00[127]` (same data also in `pl06[127]`, `pl0d[127]`, `pl10[127]`) |
| 057 | FCV | 5376 | Knife slash aiming up (leon's animation) | `pl00[128]` (same data also in `pl06[128]`, `pl0d[128]`, `pl10[128]`) |
| 058 | FCV | 5216 | Knife aiming down (leon's animation) | `pl00[129]` (same data also in `pl06[129]`, `pl0d[129]`, `pl10[129]`) |
| 059 | FCV | 5888 | Knife slash aiming down (leon's animation) | `pl00[130]` (same data also in `pl06[130]`, `pl0d[130]`, `pl10[130]`) |
| 060 | FCV | 10304 | Covers up from nearby explosion | `pl09[78]` (same data also in `pl08[78]`) |
| 077 | FCV | 8224 | Player gets thrown on the floor (from explosions and heavy ganados attacks) | `pl0b[77]` (same data also in `pl0c[77]`, `pl02[78]`) |
| 086 | FCV | 3712 | Getting down to crouch | `pl00[86]` (same data also in `pl06[86]`, `pl0d[86]`, `pl10[86]`) |
| 087 | FCV | 3232 | Crouch animation | `pl00[87]` (same data also in `pl06[87]`, `pl0d[87]`, `pl10[87]`) |
| 088 | FCV | 6720 | Getting up from crouching | `pl00[88]` (same data also in `pl06[88]`, `pl0d[88]`, `pl10[88]`) |
| 090 | FCV | 8576 | Jumping to another platform | `pl00[90]` (same data also in `pl06[90]`, `pl0d[90]`, `pl10[90]`) |
| 091 | FCV | 3840 | Landing jump and getting up | `pl00[91]` (same data also in `pl06[91]`, `pl0d[91]`, `pl10[91]`) |
| 092 | SEQ | 192 | SEQ of the ledge jump | `pl00[92]` (same data also in `pl06[92]`, `pl08[92]`, `pl09[92]`) |
| 093 | SEQ | 96 | SEQ of the ledge jump | `pl00[93]` (same data also in `pl06[93]`, `pl08[93]`, `pl09[93]`) |
| 099 | SEQ | 128 | SEQ of the damageBlow reaction (entry 77), Ada's | `pl0b[99]` (same data also in `pl0c[99]`, `pl16[99]`, `pl02[100]`) |
| 100 | FCV | 4064 | Crouch right turn | `pl00[100]` (same data also in `pl06[100]`, `pl0d[100]`, `pl10[100]`) |
| 101 | FCV | 4000 | Crouch left turn | `pl00[101]` (same data also in `pl06[101]`, `pl0d[101]`, `pl10[101]`) |
| 102 | BIN | 10272 | Hand grenade model (BIN) with three texture variants (stubs 103, 105, 107) | `pl00[102]` (same data also in `pl08[102]`, `pl09[102]`, `pl0a[102]`) |
| 103 | TPL | 64 | Texture stub (TPL) of BIN 102 | generated at startup (image taken from the game's image packs) |
| 105 | TPL | 64 | Texture stub (TPL) of BIN 102 | generated at startup (image taken from the game's image packs) |
| 107 | TPL | 64 | Texture stub (TPL) of BIN 102 | generated at startup (image taken from the game's image packs) |
| 108 | BIN | 29056 | Rocket projectile model (BIN) of the rocket launcher, textures: stub 109 | `pl00[108]` (same data also in `pl08[108]`, `pl09[108]`, `pl10[108]`) |
| 109 | TPL | 64 | Texture stub (TPL) of BIN 108 | generated at startup (image taken from the game's image packs) |
| 110 | BIN | 10336 | Mini-dart, textures: stub 111 | `pl00[110]` (same data also in `pl06[110]`, `pl08[110]`, `pl09[110]`) |
| 111 | TPL | 64 | Texture stub (TPL) of BIN 110 | generated at startup (image taken from the game's image packs) |
| 112 | FCV | 992 | Motion of the rocket projectile in flight (the game's cObjRocket) | `pl00[112]` (same data also in `pl06[112]`, `pl10[112]`, `pl19[112]`) |
| 113 | TPL | 64 | Texture stub (TPL) of BIN 114 | generated at startup (image taken from the game's image packs) |
| 114 | BIN | 217920 | Rocket launcher model (BIN), textures: stub 113 | `pl00[114]` (same data also in `pl08[114]`, `pl09[114]`, `pl10[114]`) |
| 118 | BIN | 2144 | Bullet case, textures: stub 119 | `pl00[118]` (same data also in `pl06[118]`, `pl08[118]`, `pl09[118]`) |
| 119 | TPL | 64 | Texture stub (TPL) of BIN 118 | generated at startup (image taken from the game's image packs) |
| 121 | BIN | 5856 | Egg model (BIN) with three texture variants (stubs 122, 123, 124), the trainer takes the HD Project version | HD Project `pl00[121]` |
| 122 | TPL | 64 | Texture stub (TPL) of BIN 121, normal egg | generated at startup (image taken from the game's image packs) |
| 123 | TPL | 64 | Texture stub (TPL) of BIN 121, brown egg | generated at startup (image taken from the game's image packs) |
| 124 | TPL | 64 | Texture stub (TPL) of BIN 121, golden egg | generated at startup (image taken from the game's image packs) |
| 125 | FCV | 11328 | Knife aiming forward (krauser's animation) | `pl0a[125]` |
| 126 | FCV | 9568 | Knife slash aiming forward (krauser's animation) | `pl0a[126]` |
| 127 | FCV | 11328 | Knife aiming up (krauser's animation) | `pl0a[127]` |
| 128 | FCV | 10016 | Knife slash aiming up (krauser's animation) | `pl0a[128]` |
| 129 | FCV | 11552 | Knife aiming down (krauser's knife animation) | `pl0a[129]` |
| 130 | FCV | 9568 | Knife slash aiming down (krauser's animation) | `pl0a[130]` |
| 134 | TPL | 64 | Texture stub (TPL) of BIN 133 | generated at startup (image taken from the game's image packs) |
| 137 | BIN | 15648 | Ashley's open right hand for holding a grenade (see section 2) | **file shipped with the trainer** (`137.BIN`) |
| 139 | FCV | 13696 | Reverse Kick (the Novistador's kick) | `em2d[92]` |
| 147 | FCV | 10944 |  | `em39[213]`, bytes patched |
| 148 | FCV | 15680 |  | `em3f[26]`, bytes patched |
| 149 | FCV | 10944 |  | `em39[213]`, bytes patched |
| 150 | FCV | 28096 | Neck breaker enemy animation | `em10[694]` (same data also in `em56[694]`, `em5c[694]`, `em5d[694]`) |
| 151 | SEQ | 544 |  | `em10[695]` (same data also in `em56[695]`, `em5c[695]`, `em5d[695]`) |
| 152 | FCV | 20640 | Neck breaker | `em10[693]` (same data also in `em56[693]`, `em5c[693]`, `em5d[693]`) |
| 153 | FCV | 8768 | Wesker low melee enemy animation | `em10[691]` (same data also in `em56[691]`, `em5c[691]`, `em5d[691]`) |
| 154 | SEQ | 160 |  | `em10[692]` (same data also in `em56[692]`, `em5c[692]`, `em5d[692]`) |
| 155 | FCV | 5696 | Thrust punch enemy animation part 2 | `em10[690]` (same data also in `em56[690]`, `em5c[690]`, `em5d[690]`) |
| 156 | FCV | 6912 | Thrust punch enemy animation part 1 | `em10[689]` (same data also in `em56[689]`, `em5c[689]`, `em5d[689]`) |
| 157 | FCV | 17088 | Thrust punch | `em10[688]` (same data also in `em56[688]`, `em5c[688]`, `em5d[688]`) |
| 158 | FCV | 11264 | Knee Strike victim animation (FCV), used by the melee swap | `em66[691]` (same data also in `em6c[691]`, `em6d[691]`, `em6f[691]`) |
| 159 | SEQ | 256 | SEQ of entry 158 | `em66[692]` (same data also in `em6c[692]`, `em6d[692]`, `em6f[692]`) |
| 160 | FCV | 16960 | Krauser low melee | `em70[688]`, bytes patched |
| 161 | FCV | 24928 | Krauser high melee | `em70[665]`, bytes patched |
| 162 | SEQ | 320 |  | `em66[666]` (same data also in `em6c[666]`, `em6d[666]`, `em6f[666]`) |
| 163 | FCV | 19360 | Kick animation of the melee swap (the game's plem10Kick2) | `em10[210]` (same data also in `em11[210]`, `em14[210]`, `em19[210]`) |
| 164 | FCV | 16512 | Suplex enemy animation | `em10[208]` (same data also in `em11[208]`, `em14[208]`, `em19[208]`) |
| 165 | SEQ | 320 | SEQ of entry 164 | `em10[209]` (same data also in `em11[209]`, `em14[209]`, `em19[209]`) |
| 166 | FCV | 12896 | Hunk low melee | `pl06[33]` |
| 167 | FCV | 13696 | Wesker low melee | `pl0d[33]` |
| 168 | FCV | 13472 | Ada high melee | **file shipped with the trainer** (`168.FCV.lfs`) |
| 169 | FCV | 12896 | Ada low melee | `pl16[33]` |
| 170 | FCV | 14464 | Leon high melee | `em10[665]` (same data also in `em11[665]`, `em12[665]`, `em13[665]`) |
| 171 | FCV | 13792 | Leon low melee | `pl00[33]` (same data also in `pl10[33]`, `pl19[33]`) |
| 172 | - | 64 | Filler (64 bytes) | built in |

Entries 136, 138 and 140 to 146 (the old grappling-hook set) are gone: the hookshot cable now comes straight from Ada's own file.

## Special Thanks
- WrathFul for providing the old plxx FCV list.
