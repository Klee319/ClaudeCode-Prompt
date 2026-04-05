# World Generation Reference

## Table of Contents
1. [Overview](#overview)
2. [Ore Generation](#ore-generation)
3. [Custom Features](#custom-features)
4. [Tree Generation](#tree-generation)
5. [Structure Generation](#structure-generation)
6. [Custom Biomes](#custom-biomes)
7. [Biome Modifiers](#biome-modifiers)

---

## Overview

World generation in NeoForge is data-driven via datapack registries. The pipeline:

1. **ConfiguredFeature** - What to generate (ore type, tree shape, etc.)
2. **PlacedFeature** - Where to place it (height, density, biome filter)
3. **BiomeModifier** - Which biomes get the feature (NeoForge system)

All defined as JSON in `data/<modid>/worldgen/` or generated via datagen.

### Generation Steps (order)
1. `raw_generation` - Bedrock, barriers
2. `lakes` - Water/lava lakes
3. `local_modifications` - Geodes, icebergs
4. `underground_structures` - Mineshafts, dungeons
5. `surface_structures` - Villages, temples
6. `strongholds` - Strongholds
7. `underground_ores` - **Ore generation**
8. `underground_decoration` - Glow lichen, infested blocks
9. `fluid_springs` - Water/lava springs
10. `vegetal_decoration` - Trees, flowers, mushrooms
11. `top_layer_modification` - Snow, ice

---

## Ore Generation

### Via JSON (Recommended)

**ConfiguredFeature** (`data/<modid>/worldgen/configured_feature/example_ore.json`):
```json
{
  "type": "minecraft:ore",
  "config": {
    "size": 9,
    "discard_chance_on_air_exposure": 0.0,
    "targets": [
      {
        "target": {
          "predicate_type": "minecraft:tag_match",
          "tag": "minecraft:stone_ore_replaceables"
        },
        "state": {
          "Name": "examplemod:example_ore"
        }
      },
      {
        "target": {
          "predicate_type": "minecraft:tag_match",
          "tag": "minecraft:deepslate_ore_replaceables"
        },
        "state": {
          "Name": "examplemod:deepslate_example_ore"
        }
      }
    ]
  }
}
```

**PlacedFeature** (`data/<modid>/worldgen/placed_feature/example_ore.json`):
```json
{
  "feature": "examplemod:example_ore",
  "placement": [
    { "type": "minecraft:count", "count": 12 },
    { "type": "minecraft:in_square" },
    {
      "type": "minecraft:height_range",
      "height": {
        "type": "minecraft:uniform",
        "min_inclusive": { "absolute": -64 },
        "max_inclusive": { "absolute": 64 }
      }
    },
    { "type": "minecraft:biome" }
  ]
}
```

**BiomeModifier** (`data/<modid>/neoforge/biome_modifier/add_example_ore.json`):
```json
{
  "type": "neoforge:add_features",
  "biomes": "#minecraft:is_overworld",
  "features": "examplemod:example_ore",
  "step": "underground_ores"
}
```

### Via Datagen

```java
// ResourceKeys
public static final ResourceKey<ConfiguredFeature<?, ?>> EXAMPLE_ORE_KEY =
    ResourceKey.create(Registries.CONFIGURED_FEATURE,
        Identifier.fromNamespaceAndPath(MOD_ID, "example_ore"));

public static final ResourceKey<PlacedFeature> EXAMPLE_ORE_PLACED_KEY =
    ResourceKey.create(Registries.PLACED_FEATURE,
        Identifier.fromNamespaceAndPath(MOD_ID, "example_ore"));

// In RegistrySetBuilder
public static void configuredFeatures(BootstrapContext<ConfiguredFeature<?, ?>> ctx) {
    ctx.register(EXAMPLE_ORE_KEY,
        new ConfiguredFeature<>(Feature.ORE,
            new OreConfiguration(
                List.of(
                    OreConfiguration.target(
                        new TagMatchTest(BlockTags.STONE_ORE_REPLACEABLES),
                        ModBlocks.EXAMPLE_ORE.get().defaultBlockState()),
                    OreConfiguration.target(
                        new TagMatchTest(BlockTags.DEEPSLATE_ORE_REPLACEABLES),
                        ModBlocks.DEEPSLATE_EXAMPLE_ORE.get().defaultBlockState())
                ),
                9  // vein size
            )));
}

public static void placedFeatures(BootstrapContext<PlacedFeature> ctx) {
    HolderGetter<ConfiguredFeature<?, ?>> features =
        ctx.lookup(Registries.CONFIGURED_FEATURE);

    ctx.register(EXAMPLE_ORE_PLACED_KEY,
        new PlacedFeature(
            features.getOrThrow(EXAMPLE_ORE_KEY),
            List.of(
                CountPlacement.of(12),             // 12 attempts per chunk
                InSquarePlacement.spread(),         // Random XZ spread
                HeightRangePlacement.uniform(       // Y range
                    VerticalAnchor.absolute(-64),
                    VerticalAnchor.absolute(64)),
                BiomeFilter.biome()                 // Only in allowed biomes
            )));
}
```

### Placement Modifiers
| Modifier | Description |
|----------|-------------|
| `CountPlacement.of(n)` | N attempts per chunk |
| `RarityFilter.onAverageOnceEvery(n)` | 1/n chance per chunk |
| `InSquarePlacement.spread()` | Random XZ within chunk |
| `HeightRangePlacement.uniform(min, max)` | Uniform Y distribution |
| `HeightRangePlacement.triangle(min, max)` | Triangle Y (peak at center) |
| `BiomeFilter.biome()` | Filter by biome (required) |
| `SurfaceWaterDepthFilter.forMaxDepth(n)` | Max water depth |
| `PlacementUtils.HEIGHTMAP` | At heightmap surface |
| `PlacementUtils.HEIGHTMAP_WORLD_SURFACE` | World surface heightmap |

### Rule Tests (what to replace)
| Test | Matches |
|------|---------|
| `TagMatchTest(tag)` | Blocks in tag |
| `BlockMatchTest(block)` | Specific block |
| `BlockStateMatchTest(state)` | Specific blockstate |
| `RandomBlockMatchTest(block, prob)` | Random chance per block |
| `AlwaysTrueTest.INSTANCE` | Any block |

---

## Custom Features

```java
public class MagicTreeFeature extends Feature<NoneFeatureConfiguration> {
    public MagicTreeFeature(Codec<NoneFeatureConfiguration> codec) {
        super(codec);
    }

    @Override
    public boolean place(FeaturePlaceContext<NoneFeatureConfiguration> context) {
        WorldGenLevel level = context.level();
        BlockPos origin = context.origin();
        RandomSource random = context.random();

        // Check placement validity
        if (!level.getBlockState(origin.below()).is(BlockTags.DIRT)) return false;

        // Place blocks
        for (int y = 0; y < 5; y++) {
            level.setBlock(origin.above(y), Blocks.OAK_LOG.defaultBlockState(),
                Block.UPDATE_ALL);
        }

        // Place leaves
        for (int dx = -2; dx <= 2; dx++) {
            for (int dz = -2; dz <= 2; dz++) {
                for (int dy = 3; dy <= 5; dy++) {
                    BlockPos leafPos = origin.offset(dx, dy, dz);
                    if (level.getBlockState(leafPos).isAir()) {
                        level.setBlock(leafPos, Blocks.OAK_LEAVES.defaultBlockState(),
                            Block.UPDATE_ALL);
                    }
                }
            }
        }
        return true;
    }
}

// Register
public static final DeferredRegister<Feature<?>> FEATURES =
    DeferredRegister.create(BuiltInRegistries.FEATURE, MOD_ID);
public static final Supplier<Feature<NoneFeatureConfiguration>> MAGIC_TREE =
    FEATURES.register("magic_tree",
        () -> new MagicTreeFeature(NoneFeatureConfiguration.CODEC));
```

---

## Tree Generation

Use vanilla's tree system with `TreeConfiguration`:

```java
// ConfiguredFeature for tree
ctx.register(MY_TREE_KEY,
    new ConfiguredFeature<>(Feature.TREE,
        new TreeConfiguration.TreeConfigurationBuilder(
            BlockStateProvider.simple(ModBlocks.MY_LOG.get()),     // Trunk
            new StraightTrunkPlacer(5, 2, 0),                     // Height: 5 + 0-2
            BlockStateProvider.simple(ModBlocks.MY_LEAVES.get()),  // Leaves
            new BlobFoliagePlacer(                                 // Leaf shape
                ConstantInt.of(2), ConstantInt.of(0), 3),
            new TwoLayersFeatureSize(1, 0, 1)                      // Size limits
        ).ignoreVines().build()));
```

### Trunk Placers
- `StraightTrunkPlacer(base, randA, randB)` - Straight trunk
- `ForkingTrunkPlacer(base, randA, randB)` - Forked (acacia)
- `GiantTrunkPlacer(base, randA, randB)` - 2x2 (giant spruce)
- `MegaJungleTrunkPlacer(base, randA, randB)` - Jungle giant
- `DarkOakTrunkPlacer(base, randA, randB)` - Dark oak
- `FancyTrunkPlacer(base, randA, randB)` - Large oak
- `BendingTrunkPlacer(base, randA, randB, bend)` - Mangrove

### Foliage Placers
- `BlobFoliagePlacer(radius, offset, height)` - Oak-style blob
- `SpruceFoliagePlacer(radius, offset, trunkHeight)` - Spruce cone
- `PineFoliagePlacer(radius, offset, height)` - Pine cone
- `AcaciaFoliagePlacer(radius, offset)` - Acacia flat
- `DarkOakFoliagePlacer(radius, offset)` - Dark oak dome
- `FancyFoliagePlacer(radius, offset, height)` - Fancy oak
- `MegaPineFoliagePlacer(radius, offset, height)` - Mega pine
- `BushFoliagePlacer(radius, offset, height)` - Short bush

---

## Structure Generation

### Jigsaw Structures (1.19+ data-driven)

**Structure** (`data/<modid>/worldgen/structure/my_structure.json`):
```json
{
  "type": "minecraft:jigsaw",
  "biomes": "#examplemod:has_my_structure",
  "step": "surface_structures",
  "spawn_overrides": {},
  "terrain_adaptation": "beard_thin",
  "start_pool": "examplemod:my_structure/start",
  "size": 3,
  "start_height": {
    "type": "minecraft:uniform",
    "min_inclusive": { "absolute": 0 },
    "max_inclusive": { "absolute": 0 }
  },
  "project_start_to_heightmap": "WORLD_SURFACE_WG",
  "max_distance_from_center": 80,
  "use_expansion_hack": false
}
```

**Template Pool** (`data/<modid>/worldgen/template_pool/my_structure/start.json`):
```json
{
  "name": "examplemod:my_structure/start",
  "fallback": "minecraft:empty",
  "elements": [
    {
      "weight": 1,
      "element": {
        "element_type": "minecraft:single_pool_element",
        "location": "examplemod:my_structure/house",
        "projection": "rigid",
        "processors": "minecraft:empty"
      }
    }
  ]
}
```

Structure templates: `.nbt` files in `data/<modid>/structure/` (create with Structure Block in-game)

**Structure Set** (`data/<modid>/worldgen/structure_set/my_structures.json`):
```json
{
  "structures": [
    {
      "structure": "examplemod:my_structure",
      "weight": 1
    }
  ],
  "placement": {
    "type": "minecraft:random_spread",
    "spacing": 32,
    "separation": 8,
    "salt": 123456789
  }
}
```

---

## Custom Biomes

**Biome** (`data/<modid>/worldgen/biome/magic_forest.json`):
```json
{
  "temperature": 0.7,
  "downfall": 0.8,
  "has_precipitation": true,
  "effects": {
    "sky_color": 7907327,
    "fog_color": 12638463,
    "water_color": 4159204,
    "water_fog_color": 329011,
    "grass_color": 4768340,
    "foliage_color": 4768340,
    "mood_sound": {
      "sound": "minecraft:ambient.cave",
      "tick_delay": 6000,
      "block_search_extent": 8,
      "offset": 2.0
    }
  },
  "spawners": {
    "monster": [],
    "creature": [
      { "type": "minecraft:rabbit", "weight": 10, "minCount": 2, "maxCount": 3 }
    ]
  },
  "spawn_costs": {},
  "carvers": {
    "air": ["minecraft:cave", "minecraft:cave_extra_underground", "minecraft:canyon"]
  },
  "features": [
    [],
    ["minecraft:lake_lava_underground"],
    [],
    [],
    [],
    [],
    ["minecraft:ore_iron_upper", "minecraft:ore_diamond"],
    [],
    [],
    ["examplemod:magic_trees", "minecraft:patch_grass_jungle"],
    []
  ]
}
```

### Adding Biomes to Dimension
Use biome tags and dimension-specific biome sources, or use NeoForge biome modifiers.

---

## Biome Modifiers

NeoForge's system for modifying existing biomes without replacing them.

Location: `data/<modid>/neoforge/biome_modifier/<name>.json`

### Add Features
```json
{
  "type": "neoforge:add_features",
  "biomes": "#minecraft:is_overworld",
  "features": "examplemod:example_ore",
  "step": "underground_ores"
}
```

### Add Spawns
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

### Remove Features
```json
{
  "type": "neoforge:remove_features",
  "biomes": "#minecraft:is_overworld",
  "features": "minecraft:ore_gold_lower",
  "steps": ["underground_ores"]
}
```

### Remove Spawns
```json
{
  "type": "neoforge:remove_spawns",
  "biomes": "#minecraft:is_overworld",
  "entity_types": "#minecraft:raiders"
}
```

### Biome Selector Tags
- `#minecraft:is_overworld` - All overworld biomes
- `#minecraft:is_nether` - All nether biomes
- `#minecraft:is_end` - All end biomes
- `#minecraft:is_forest` - Forest biomes
- `#minecraft:is_mountain` - Mountain biomes
- `#minecraft:is_ocean` - Ocean biomes
- `#minecraft:is_jungle` - Jungle biomes
- `#minecraft:is_badlands` - Badlands biomes
- Create custom: `data/<modid>/tags/worldgen/biome/<name>.json`
