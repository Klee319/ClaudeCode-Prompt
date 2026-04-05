# Resources Reference

## Table of Contents
1. [Directory Structure](#directory-structure)
2. [Blockstate Files](#blockstate-files)
3. [Block Models](#block-models)
4. [Item Models](#item-models)
5. [Textures](#textures)
6. [Sounds](#sounds)
7. [Language Files](#language-files)
8. [Render Types](#render-types)
9. [Data Resources](#data-resources)

---

## Directory Structure

```
src/main/resources/
├── META-INF/
│   └── neoforge.mods.toml
├── assets/<modid>/
│   ├── blockstates/         # Block -> Model mapping
│   ├── models/
│   │   ├── block/           # Block 3D models
│   │   └── item/            # Item display models
│   ├── textures/
│   │   ├── block/           # Block textures (16x16 PNG)
│   │   ├── item/            # Item textures (16x16 PNG)
│   │   ├── entity/          # Entity textures
│   │   ├── gui/             # GUI textures
│   │   └── particle/        # Custom particles
│   ├── lang/
│   │   ├── en_us.json       # English translations
│   │   └── ja_jp.json       # Japanese translations
│   └── sounds.json          # Sound definitions
└── data/<modid>/
    ├── recipe/              # Crafting/smelting recipes
    ├── loot_table/
    │   ├── blocks/          # Block drop tables
    │   └── entities/        # Entity drop tables
    ├── tags/
    │   ├── block/           # Block tags
    │   ├── item/            # Item tags
    │   └── entity_type/     # Entity tags
    ├── advancement/         # Custom advancements
    ├── worldgen/            # World generation
    │   ├── configured_feature/
    │   ├── placed_feature/
    │   └── biome/
    └── neoforge/
        └── biome_modifier/  # NeoForge biome modifications
```

---

## Blockstate Files

Location: `assets/<modid>/blockstates/<block_name>.json`

### Variants (most common)
```json
{
  "variants": {
    "": { "model": "examplemod:block/my_block" }
  }
}
```

### With block state properties
```json
{
  "variants": {
    "facing=north": { "model": "examplemod:block/machine", "y": 0 },
    "facing=east":  { "model": "examplemod:block/machine", "y": 90 },
    "facing=south": { "model": "examplemod:block/machine", "y": 180 },
    "facing=west":  { "model": "examplemod:block/machine", "y": 270 }
  }
}
```

### With multiple properties
```json
{
  "variants": {
    "facing=north,powered=false": { "model": "examplemod:block/machine_off" },
    "facing=north,powered=true":  { "model": "examplemod:block/machine_on" },
    "facing=east,powered=false":  { "model": "examplemod:block/machine_off", "y": 90 },
    "facing=east,powered=true":   { "model": "examplemod:block/machine_on", "y": 90 }
  }
}
```

### Random variants (weighted)
```json
{
  "variants": {
    "": [
      { "model": "examplemod:block/stone_1", "weight": 3 },
      { "model": "examplemod:block/stone_2", "weight": 1 }
    ]
  }
}
```

### Multipart (fences, walls, connections)
```json
{
  "multipart": [
    { "apply": { "model": "examplemod:block/fence_post" } },
    { "when": { "north": "true" }, "apply": { "model": "examplemod:block/fence_side" } },
    { "when": { "east": "true" },  "apply": { "model": "examplemod:block/fence_side", "y": 90 } },
    { "when": { "south": "true" }, "apply": { "model": "examplemod:block/fence_side", "y": 180 } },
    { "when": { "west": "true" },  "apply": { "model": "examplemod:block/fence_side", "y": 270 } }
  ]
}
```

### Model Object Properties
| Property | Description |
|----------|-------------|
| `model` | Model path (`namespace:block/name`) |
| `x` | X rotation (0, 90, 180, 270) |
| `y` | Y rotation (0, 90, 180, 270) |
| `uvlock` | Lock UVs during rotation (true/false) |
| `weight` | Random selection weight (arrays only) |

---

## Block Models

Location: `assets/<modid>/models/block/<name>.json`

### Common Parents

| Parent | Use Case |
|--------|----------|
| `minecraft:block/cube_all` | Same texture all sides |
| `minecraft:block/cube` | Different texture per face |
| `minecraft:block/cube_column` | Side + top/bottom |
| `minecraft:block/cube_bottom_top` | Side + separate top & bottom |
| `minecraft:block/orientable` | Front + side + top (furnace-like) |
| `minecraft:block/cross` | X-shaped (flowers, saplings) |
| `minecraft:block/crop` | Flat crop texture |
| `minecraft:block/slab` | Slab shape |
| `minecraft:block/stairs` | Stair shape |
| `minecraft:block/fence_post` | Fence post |
| `minecraft:block/wall_post` | Wall post |
| `minecraft:block/button` | Button shape |
| `minecraft:block/pressure_plate_up/down` | Pressure plate |
| `minecraft:block/door_bottom/top` | Door halves |
| `minecraft:block/trapdoor_bottom/top/open` | Trapdoor states |
| `minecraft:block/torch` | Torch |
| `minecraft:block/template_torch_wall` | Wall torch |

### cube_all Example
```json
{
  "parent": "minecraft:block/cube_all",
  "textures": {
    "all": "examplemod:block/my_block"
  }
}
```

### cube_column Example
```json
{
  "parent": "minecraft:block/cube_column",
  "textures": {
    "end": "examplemod:block/my_log_top",
    "side": "examplemod:block/my_log_side"
  }
}
```

### orientable Example (furnace-like)
```json
{
  "parent": "minecraft:block/orientable",
  "textures": {
    "top": "examplemod:block/machine_top",
    "front": "examplemod:block/machine_front",
    "side": "examplemod:block/machine_side"
  }
}
```

### Custom Elements
```json
{
  "parent": "minecraft:block/block",
  "textures": {
    "texture": "examplemod:block/custom",
    "particle": "examplemod:block/custom"
  },
  "elements": [
    {
      "from": [2, 0, 2],
      "to": [14, 12, 14],
      "faces": {
        "north": { "uv": [2, 4, 14, 16], "texture": "#texture" },
        "south": { "uv": [2, 4, 14, 16], "texture": "#texture" },
        "east":  { "uv": [2, 4, 14, 16], "texture": "#texture" },
        "west":  { "uv": [2, 4, 14, 16], "texture": "#texture" },
        "up":    { "uv": [2, 2, 14, 14], "texture": "#texture" },
        "down":  { "uv": [2, 2, 14, 14], "texture": "#texture", "cullface": "down" }
      }
    }
  ]
}
```

Element coordinates: 1 unit = 1/16 block. Range 0-16 recommended.

### Render Type (NeoForge addition)
```json
{
  "parent": "minecraft:block/cross",
  "render_type": "minecraft:cutout",
  "textures": {
    "cross": "examplemod:block/my_flower"
  }
}
```

---

## Item Models

Location: `assets/<modid>/models/item/<name>.json`

### Flat item (generated)
```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "examplemod:item/my_item"
  }
}
```

### Multi-layer item
```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "examplemod:item/base",
    "layer1": "examplemod:item/overlay"
  }
}
```

### Tool/handheld
```json
{
  "parent": "minecraft:item/handheld",
  "textures": {
    "layer0": "examplemod:item/my_sword"
  }
}
```

### Block item (reference block model)
```json
{
  "parent": "examplemod:block/my_block"
}
```

### Spawn egg
```json
{
  "parent": "minecraft:item/template_spawn_egg"
}
```

---

## Textures

- Format: PNG, 16x16 pixels (standard), power-of-2 for higher res
- Location: `assets/<modid>/textures/block/` or `textures/item/`
- Animation: Add `.mcmeta` file next to texture for animated textures

### Animated Texture (.mcmeta)
```json
{
  "animation": {
    "frametime": 5,
    "interpolate": false,
    "frames": [0, 1, 2, 3]
  }
}
```
The PNG must be a vertical strip of frames (16x32 for 2 frames, 16x48 for 3, etc.)

---

## Sounds

### sounds.json
Location: `assets/<modid>/sounds.json`
```json
{
  "my_sound": {
    "subtitle": "subtitles.examplemod.my_sound",
    "sounds": [
      "examplemod:my_sound_1",
      {
        "name": "examplemod:my_sound_2",
        "volume": 0.8,
        "pitch": 1.2,
        "weight": 3
      }
    ]
  }
}
```

Sound files: `assets/<modid>/sounds/my_sound_1.ogg` (OGG Vorbis format)

### Using Sounds in Code
```java
// Register SoundEvent
public static final DeferredRegister<SoundEvent> SOUND_EVENTS =
    DeferredRegister.create(BuiltInRegistries.SOUND_EVENT, MOD_ID);
public static final Supplier<SoundEvent> MY_SOUND = SOUND_EVENTS.register("my_sound",
    () -> SoundEvent.createVariableRangeEvent(
        Identifier.fromNamespaceAndPath(MOD_ID, "my_sound")));

// Play
level.playSound(null, pos, MY_SOUND.get(), SoundSource.BLOCKS, 1.0f, 1.0f);
```

---

## Language Files

Location: `assets/<modid>/lang/<locale>.json`

```json
{
  "block.examplemod.my_block": "My Block",
  "item.examplemod.my_item": "My Item",
  "entity.examplemod.my_mob": "My Mob",
  "itemGroup.examplemod.main": "Example Mod",
  "enchantment.examplemod.my_enchant": "My Enchantment",
  "effect.examplemod.my_effect": "My Effect",
  "tooltip.examplemod.info": "Shift for more info",
  "container.examplemod.my_menu": "My Machine",
  "subtitles.examplemod.my_sound": "Something happens"
}
```

Locale codes: `en_us`, `ja_jp`, `zh_cn`, `ko_kr`, `de_de`, `fr_fr`, `es_es`, etc.

---

## Render Types

| Render Type | Description | Use Case |
|-------------|-------------|----------|
| `minecraft:solid` | Fully opaque, no transparency | Stone, dirt, ores |
| `minecraft:cutout` | Binary transparency (full or none) | Glass, leaves, flowers |
| `minecraft:cutout_mipped` | Cutout with mipmapping | Leaves (distance) |
| `minecraft:translucent` | Partial transparency | Stained glass, water, ice |
| `minecraft:tripwire` | Weather-target rendering | Tripwire |

Set in model JSON:
```json
{ "render_type": "minecraft:cutout" }
```

Or in code for blocks:
```java
// In FMLClientSetupEvent
event.enqueueWork(() -> {
    ItemBlockRenderTypes.setRenderLayer(ModBlocks.MY_BLOCK.get(), RenderType.cutout());
});
```

---

## Data Resources

### Recipe JSON
Location: `data/<modid>/recipe/<name>.json`

**Shaped:**
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": ["DDD", "DSD", "DDD"],
  "key": {
    "D": { "item": "minecraft:diamond" },
    "S": { "item": "minecraft:stone" }
  },
  "result": { "id": "examplemod:my_block", "count": 1 }
}
```

**Shapeless:**
```json
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    { "item": "examplemod:my_block" }
  ],
  "result": { "id": "examplemod:my_item", "count": 4 }
}
```

**Smelting:**
```json
{
  "type": "minecraft:smelting",
  "ingredient": { "item": "examplemod:raw_example" },
  "result": { "id": "examplemod:example_ingot" },
  "experience": 0.7,
  "cookingtime": 200
}
```

### Tag JSON
Location: `data/<modid>/tags/<registry>/<name>.json`

```json
{
  "replace": false,
  "values": [
    "examplemod:my_block",
    "#minecraft:planks",
    { "id": "othermod:optional_block", "required": false }
  ]
}
```

### Biome Modifier (NeoForge)
Location: `data/<modid>/neoforge/biome_modifier/<name>.json`

**Add spawns:**
```json
{
  "type": "neoforge:add_spawns",
  "biomes": "#minecraft:is_overworld",
  "spawners": {
    "type": "examplemod:my_mob",
    "weight": 100,
    "minCount": 1,
    "maxCount": 3
  }
}
```

**Add features:**
```json
{
  "type": "neoforge:add_features",
  "biomes": "#minecraft:is_overworld",
  "features": "examplemod:example_ore",
  "step": "underground_ores"
}
```
