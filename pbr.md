# PBR for Character mods

The trainer can draw a character with its own per-pixel shader: normal maps, roughness, metalness, room reflections, skin, velvet and hair. You make a few extra textures and ship them with your mod.

![pbr](https://i.imgur.com/A5Zmnls.png)

## 1. How it works

- The **diffuse** (colour) texture is still the one in your image pack. PBR maps do not replace it.
- Each set of maps belongs to **one diffuse texture**, identified by its pack and its slot in the pack.
- A texture without maps is drawn as in the original game.
- PBR turns on by itself when a mod ships maps. Nothing has to be declared.
- It applies to the playable character and the NPC Ashley, not to rooms or enemies yet.

## 2. Folder layout

For a ModInstaller mod:

```
Bin32\kreed\modInstaller\<Your Mod>\
  modinfo.ini                      (only for the option in section 7)
  BIO4\
    Em\plXX.udas.lfs               your model
    ImagePackHD\<pack>.pack.lfs    your textures
    pbr\
      <pack>_<slot>_n.dds
      <pack>_<slot>_m.dds
      defaults.toml                (optional, section 6)
```

If your mod does not ship a pack and uses the game's own textures, ship only the `pbr` folder. The trainer reads the game's pack to find the slots.

## 3. File names

```
<pack>_<slot>_<kind>.dds
```

- `<pack>`: the image pack id, 8 hexadecimal digits in lowercase, as in the pack file name (`01000002`).
- `<slot>`: the position of the diffuse texture inside the pack, 4 digits, starting at 0 (`0004`).
- `<kind>`: which map it is.

`01000002_0004_n.dds` is the normal map of slot 4 of pack `01000002`.

Two enabled mods that use the same pack id and slot share these names and will conflict.

Once one map of a pack is in place, **PBR > Materials** lists the other textures of that pack the model uses, with a thumbnail and their names. Use it to find which slot is which.

## 4. The map sets

Every texture needs one of these three sets.

| Set | Files | Use for |
|---|---|---|
| Standard | `_n` + `_m` | skin, cloth, leather, metal, eyes |
| Hair | `_n` + `_h` | hair only |
| RE Engine | `_nrmr` (+ `_atoc`, `_albd`) | maps taken from RE Engine games |

If both `_m` and `_h` exist, `_m` is used and the texture is not treated as hair.

### `_n`: normal map

| Channel | Content |
|---|---|
| A | normal X |
| G | normal Y |
| R, B | not used |

The X direction is the **inverse** of RE Engine's: `A = 255 - R of _nrmr`, `G = G of _nrmr`. If you bake in another program, check the result in game (section 7) and fix the direction in the map itself.

Save as DXT5.

### `_m`: material map

| Channel | Content |
|---|---|
| R | roughness (0 = mirror, 255 = matte) |
| G | metalness (0 = not metal, 255 = metal) |
| B | ambient occlusion (255 = none) |
| A | self light mask, only used with `_e.txt` |

### `_h`: hair map

| Channel | Content |
|---|---|
| R | highlight shift along the strand (128 = none) |
| G | strength of the second, hair-coloured highlight (0 turns it off) |
| B | ambient occlusion (255 = none) |

The `_n` file is still required for hair, but its content is ignored, so a small flat image is enough. A plain starting point is R=128, G=40, B=255. Vary G from strand to strand for a sparkle effect.

Notes on hair:

- The highlights assume hair that **hangs down**.
- Soft strands come from the **alpha** of the model's hair material. Fully opaque strands get no smoothing.
- The game's own anti-aliasing setting changes how the temporal hair looks. Depending on the hair it may be better on or off, **we recommend leaving it off**.
- Give `_h` to hair only. Other materials in the hair pass (eyelashes, for example) can make the hair look transparent.

### RE Engine set

| File | Channels used |
|---|---|
| `_nrmr` | R = normal X, G = normal Y, A = roughness |
| `_atoc` (optional) | B = ambient occlusion |
| `_albd` (optional) | A = 255 for non-metal, 0 for metal |

These are used as they come from the game, without converting channels (channel meanings in other RE Engine games are described in the [REEngine textures wiki](https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/Textures)). The colour of `_albd` is not used.

## 5. Optional files

All of them use the same `<pack>_<slot>` name as the map set.

### Detail normals (`_d.dds`, `_t.dds`, `_d.txt`)

Small tiled normal maps for pores, fabric weave or leather grain. All three files are required.

- `_d.dds`: mask. Each channel (R, G, B, A) says where one detail applies.
- `_t.dds`: 2x2 atlas with the four detail normals, in the order R top left, G top right, B bottom left, A bottom right. In each tile, R = X (inverted, as above) and G = Y. Use 512x512 tiles.
- `_d.txt`: one line per channel used: `<channel> <name> <tiling> <strength>`

```
r HumanSkin1 42.000 0.350
g Leather5 13.000 0.250
```

The name selects the slider that controls it: names containing `skin` follow **Detail skin**, names containing `leather` follow **Detail leather**, anything else follows **Detail cloth**. Skin details also turn on a little subsurface scattering for that texture.

### Velvet (`_v.txt`)

One line with five numbers: `intensity  shading_power  bias_power  rim_intensity  rim_power`

```
0.45 0.65 10.2 0.039 7.0
```

### Self light (`_e.txt`)

One line with two numbers: `glow  sparkle`

```
0.08 1.0
```

- `glow` keeps the whole texture slightly lit in the dark.
- `sparkle` lights the areas painted in the alpha of `_m` (which then must be DXT5). Alpha up to about 153 (60%) glows in the texture's colour, towards 255 it glows white, useful for eye catchlights.

## 6. Factory values (`defaults.toml`)

The trainer recognises a mod by the character model it ships (`BIO4\Em\plXX.udas`). A mod with textures and maps only still gets PBR, but it shares the settings of `<Character> (original)` and its `defaults.toml` is not read.

Players tune your mod in the PBR tab, and their values are saved to `Bin32\kreed\config\PBR\models\<Your Mod>.toml`. To ship your own starting values:

1. Tune your mod in game.
2. Copy that file to `<Your Mod>\BIO4\pbr\defaults.toml`.

The NPC Ashley has her own values, separate from the player's, and her mod can ship its own `defaults.toml`. When she is on screen, the PBR tab lets you pick **Player** or **NPC Ashley** to tune each one.

**Reset** then goes back to your values instead of the trainer's. You can keep only the lines you want to change. Per-texture values look like this:

```toml
PBR_HairPrimary = 0.2700

[materials."01000002_0004"]
normal = 1.000
specular = 0.150
roughness = 1.000
metal = 0.000
detail = 1.000
velvet = 1.000
subsurface = 0.000
```

## 7. Testing

- Restart the game after adding or changing maps.
- **PBR** tab: `Editing: <name>` must show your mod. Each mod has its own settings.
- **PBR > Materials**: each texture shows which set was loaded. Textures without maps are listed apart.

To check a map, use **Debug view** in the PBR tab (normals, lighting only, roughness/metalness/occlusion).

One option can go in your mod's `modinfo.ini`:

| Line | Effect |
|---|---|
| `features=pbr_flip_y` | flips the Y of **your mod's** normal maps |

It only affects the maps your mod ships. Older mods with `features=pbr` need no change: the line is no longer necessary.

## 8. Common problems

| Problem | Check |
|---|---|
| Texture not listed as PBR | name (lowercase pack id, 4-digit slot), both files of a set present, game restarted |
| Maps on the wrong part | slot number, two identical diffuse textures in a pack get the same maps |
| Dents look like bumps | normal X or Y direction (section 4) |
| Hair looks flat | the set must be `_n` + `_h`, without `_m` |
| Hair looks transparent | another material is using `_h` |
