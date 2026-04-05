# Data Generation Reference

## Table of Contents
1. [Setup](#setup)
2. [Recipe Providers](#recipe-providers)
3. [Tag Providers](#tag-providers)
4. [Loot Table Providers](#loot-table-providers)
5. [Model Providers](#model-providers)
6. [Language Providers](#language-providers)
7. [Datapack Registry Providers](#datapack-registry-providers)

---

## Setup

All data providers register in `GatherDataEvent.Client` (mod bus):

```java
@EventBusSubscriber(modid = MOD_ID, bus = Bus.MOD)
public class DataGeneration {
    @SubscribeEvent
    public static void gatherData(GatherDataEvent.Client event) {
        // Tags
        event.createProvider(ModBlockTagsProvider::new);
        event.createProvider((output, lookup) ->
            new ModItemTagsProvider(output, lookup, event.getLookup()));
        event.createProvider(ModEntityTagsProvider::new);

        // Recipes
        event.createProvider(ModRecipeProvider.Runner::new);

        // Loot tables
        event.createProvider((output, lookup) -> new LootTableProvider(
            output, Set.of(),
            List.of(new SubProviderEntry(ModBlockLoot::new, LootContextParamSets.BLOCK),
                    new SubProviderEntry(ModEntityLoot::new, LootContextParamSets.ENTITY)),
            lookup));

        // Models & blockstates
        event.createProvider(ModBlockStateProvider::new);
        event.createProvider(ModItemModelProvider::new);

        // Lang
        event.createProvider(ModLangProvider::new);

        // Datapack registries (worldgen etc.)
        event.createDatapackRegistryObjects(
            new RegistrySetBuilder()
                .add(Registries.CONFIGURED_FEATURE, ModWorldGen::configuredFeatures)
                .add(Registries.PLACED_FEATURE, ModWorldGen::placedFeatures),
            conditions -> {}, Set.of(MOD_ID));
    }
}
```

Run: `gradlew runData`

---

## Recipe Providers

```java
public class ModRecipeProvider extends RecipeProvider {
    protected ModRecipeProvider(HolderLookup.Provider provider, RecipeOutput output) {
        super(provider, output);
    }

    @Override
    protected void buildRecipes() {
        // Shaped crafting
        shaped(RecipeCategory.BUILDING_BLOCKS, ModBlocks.EXAMPLE_BLOCK.get())
            .pattern("SSS")
            .pattern("SDS")
            .pattern("SSS")
            .define('S', Items.STONE)
            .define('D', Items.DIAMOND)
            .unlockedBy("has_diamond", has(Items.DIAMOND))
            .save(output);

        // Shaped with custom name
        shaped(RecipeCategory.TOOLS, ModItems.MY_SWORD.get())
            .pattern(" D ")
            .pattern(" D ")
            .pattern(" S ")
            .define('D', Items.DIAMOND)
            .define('S', Items.STICK)
            .unlockedBy("has_diamond", has(Items.DIAMOND))
            .save(output, ResourceLocation.fromNamespaceAndPath(MOD_ID, "my_sword"));

        // Shapeless crafting
        shapeless(RecipeCategory.MISC, ModItems.EXAMPLE_ITEM.get(), 4)
            .requires(ModBlocks.EXAMPLE_BLOCK.get())
            .unlockedBy("has_block", has(ModBlocks.EXAMPLE_BLOCK.get()))
            .save(output);

        // Smelting
        smelting(List.of(ModItems.RAW_EXAMPLE.get()),
            RecipeCategory.MISC, ModItems.EXAMPLE_INGOT.get(),
            0.7f, 200) // XP, cook time (ticks)
            .unlockedBy("has_raw", has(ModItems.RAW_EXAMPLE.get()))
            .save(output, ResourceLocation.fromNamespaceAndPath(MOD_ID, "example_ingot_smelting"));

        // Blasting (faster smelting)
        blasting(List.of(ModItems.RAW_EXAMPLE.get()),
            RecipeCategory.MISC, ModItems.EXAMPLE_INGOT.get(),
            0.7f, 100)
            .unlockedBy("has_raw", has(ModItems.RAW_EXAMPLE.get()))
            .save(output, ResourceLocation.fromNamespaceAndPath(MOD_ID, "example_ingot_blasting"));

        // Smithing
        SmithingTransformRecipeBuilder.smithing(
            Ingredient.of(Items.NETHERITE_UPGRADE_SMITHING_TEMPLATE),
            Ingredient.of(ModItems.MY_SWORD.get()),
            Ingredient.of(Items.NETHERITE_INGOT),
            RecipeCategory.TOOLS, ModItems.NETHERITE_SWORD.get())
            .unlocks("has_ingot", has(Items.NETHERITE_INGOT))
            .save(output, ResourceLocation.fromNamespaceAndPath(MOD_ID, "netherite_sword"));

        // Stonecutting
        stonecutting(Ingredient.of(ModBlocks.EXAMPLE_BLOCK.get()),
            RecipeCategory.BUILDING_BLOCKS, ModBlocks.EXAMPLE_SLAB.get(), 2)
            .unlockedBy("has_block", has(ModBlocks.EXAMPLE_BLOCK.get()))
            .save(output);

        // 9-block storage (ingot <-> block)
        nineBlockStorageRecipes(RecipeCategory.BUILDING_BLOCKS,
            ModItems.EXAMPLE_INGOT.get(),
            RecipeCategory.MISC,
            ModBlocks.EXAMPLE_BLOCK.get());
    }

    // Inner class for GatherDataEvent registration
    public static class Runner extends RecipeProvider.Runner {
        public Runner(PackOutput output, CompletableFuture<HolderLookup.Provider> lookup) {
            super(output, lookup);
        }

        @Override
        protected RecipeProvider createRecipeProvider(HolderLookup.Provider lookup,
                RecipeOutput output) {
            return new ModRecipeProvider(lookup, output);
        }

        @Override
        public String getName() { return "Mod Recipes"; }
    }
}
```

### Recipe Ingredients
```java
Ingredient.of(Items.DIAMOND)                    // Single item
Ingredient.of(ModItems.MY_ITEM.get())           // Mod item
Ingredient.of(ItemTags.PLANKS)                  // Tag (any plank)
Ingredient.of(Items.APPLE, Items.GOLDEN_APPLE)  // Multiple items
```

---

## Tag Providers

### Block Tags
```java
public class ModBlockTagsProvider extends BlockTagsProvider {
    public ModBlockTagsProvider(PackOutput output,
            CompletableFuture<HolderLookup.Provider> lookup) {
        super(output, lookup, MOD_ID);
    }

    @Override
    protected void addTags(HolderLookup.Provider lookup) {
        // Mineable with pickaxe
        tag(BlockTags.MINEABLE_WITH_PICKAXE)
            .add(ModBlocks.EXAMPLE_BLOCK.get())
            .add(ModBlocks.EXAMPLE_ORE.get());

        // Needs iron tool
        tag(BlockTags.NEEDS_IRON_TOOL)
            .add(ModBlocks.EXAMPLE_ORE.get());

        // Needs diamond tool
        tag(BlockTags.NEEDS_DIAMOND_TOOL)
            .add(ModBlocks.DEEP_ORE.get());

        // Custom tag
        tag(ModTags.Blocks.MY_TAG)
            .add(ModBlocks.EXAMPLE_BLOCK.get())
            .addTag(BlockTags.PLANKS);       // Include another tag

        // NeoForge common tags (c: namespace)
        tag(Tags.Blocks.ORES)
            .add(ModBlocks.EXAMPLE_ORE.get());
    }
}
```

### Item Tags (with block tag copying)
```java
public class ModItemTagsProvider extends ItemTagsProvider {
    public ModItemTagsProvider(PackOutput output,
            CompletableFuture<HolderLookup.Provider> lookup,
            CompletableFuture<TagsProvider.TagLookup<Block>> blockTags) {
        super(output, lookup, blockTags, MOD_ID);
    }

    @Override
    protected void addTags(HolderLookup.Provider lookup) {
        // Copy block tags to item tags
        copy(BlockTags.PLANKS, ItemTags.PLANKS);
        copy(ModTags.Blocks.MY_TAG, ModTags.Items.MY_TAG);

        // Item-specific tags
        tag(ItemTags.SWORDS)
            .add(ModItems.MY_SWORD.get());

        tag(Tags.Items.INGOTS)
            .add(ModItems.EXAMPLE_INGOT.get());
    }
}
```

### Custom Tag Keys
```java
public class ModTags {
    public static class Blocks {
        public static final TagKey<Block> MY_TAG =
            TagKey.create(Registries.BLOCK,
                Identifier.fromNamespaceAndPath(MOD_ID, "my_tag"));
    }
    public static class Items {
        public static final TagKey<Item> MY_TAG =
            TagKey.create(Registries.ITEM,
                Identifier.fromNamespaceAndPath(MOD_ID, "my_tag"));
    }
}
```

---

## Loot Table Providers

### Block Loot
```java
public class ModBlockLoot extends BlockLootSubProvider {
    public ModBlockLoot(HolderLookup.Provider lookup) {
        super(Set.of(), FeatureFlags.DEFAULT_FLAGS, lookup);
    }

    @Override
    protected Iterable<Block> getKnownBlocks() {
        return ModBlocks.BLOCKS.getEntries().stream()
            .map(e -> (Block) e.value()).toList();
    }

    @Override
    protected void generate() {
        // Drop self (most blocks)
        dropSelf(ModBlocks.EXAMPLE_BLOCK.get());

        // Drop other item
        dropOther(ModBlocks.EXAMPLE_ORE.get(), ModItems.RAW_EXAMPLE.get());

        // Silk touch or drop item
        add(ModBlocks.EXAMPLE_ORE.get(),
            createOreDrop(ModBlocks.EXAMPLE_ORE.get(), ModItems.RAW_EXAMPLE.get()));

        // Drop with random count
        add(ModBlocks.EXAMPLE_ORE.get(),
            createSilkTouchDispatchTable(ModBlocks.EXAMPLE_ORE.get(),
                applyExplosionDecay(ModBlocks.EXAMPLE_ORE.get(),
                    LootItem.lootTableItem(ModItems.RAW_EXAMPLE.get())
                        .apply(SetItemCountFunction.setCount(
                            UniformGenerator.between(2.0f, 5.0f)))
                        .apply(ApplyBonusCount.addOreBonusCount(
                            Enchantments.FORTUNE)))));

        // Slab (drop 2 when double)
        add(ModBlocks.EXAMPLE_SLAB.get(),
            createSlabItemTable(ModBlocks.EXAMPLE_SLAB.get()));

        // Door (drop only bottom half)
        add(ModBlocks.EXAMPLE_DOOR.get(),
            createDoorTable(ModBlocks.EXAMPLE_DOOR.get()));

        // No drops
        noDrop(ModBlocks.CREATIVE_ONLY.get());
    }
}
```

### Entity Loot
```java
public class ModEntityLoot extends EntityLootSubProvider {
    public ModEntityLoot(HolderLookup.Provider lookup) {
        super(FeatureFlags.DEFAULT_FLAGS, lookup);
    }

    @Override
    protected Stream<EntityType<?>> getKnownEntityTypes() {
        return ModEntities.ENTITY_TYPES.getEntries().stream()
            .map(e -> (EntityType<?>) e.value());
    }

    @Override
    protected void generate() {
        add(ModEntities.MY_MOB.get(), LootTable.lootTable()
            .withPool(LootPool.lootPool()
                .setRolls(ConstantValue.exactly(1))
                .add(LootItem.lootTableItem(Items.BONE)
                    .apply(SetItemCountFunction.setCount(
                        UniformGenerator.between(0, 2)))
                    .apply(EnchantedCountIncreaseFunction.lootingMultiplier(
                        this.registries, UniformGenerator.between(0, 1)))))
            .withPool(LootPool.lootPool()
                .setRolls(ConstantValue.exactly(1))
                .add(LootItem.lootTableItem(ModItems.RARE_DROP.get()))
                .when(LootItemKilledByPlayerCondition.killedByPlayer())
                .when(LootItemRandomChanceWithEnchantedBonusCondition
                    .randomChanceAndLootingBoost(this.registries, 0.025f, 0.01f))));
    }
}
```

---

## Model Providers

### Block State Provider
```java
public class ModBlockStateProvider extends BlockStateProvider {
    public ModBlockStateProvider(PackOutput output, ExistingFileHelper fileHelper) {
        super(output, MOD_ID, fileHelper);
    }

    @Override
    protected void registerStatesAndModels() {
        // Simple cube (all sides same texture)
        simpleBlockWithItem(ModBlocks.EXAMPLE_BLOCK.get(),
            cubeAll(ModBlocks.EXAMPLE_BLOCK.get()));

        // Column (side + top/bottom)
        logBlock((RotatedPillarBlock) ModBlocks.EXAMPLE_LOG.get());

        // Stairs
        stairsBlock((StairBlock) ModBlocks.EXAMPLE_STAIRS.get(),
            blockTexture(ModBlocks.EXAMPLE_BLOCK.get()));

        // Slab
        slabBlock((SlabBlock) ModBlocks.EXAMPLE_SLAB.get(),
            blockTexture(ModBlocks.EXAMPLE_BLOCK.get()),
            blockTexture(ModBlocks.EXAMPLE_BLOCK.get()));

        // Fence
        fenceBlock((FenceBlock) ModBlocks.EXAMPLE_FENCE.get(),
            blockTexture(ModBlocks.EXAMPLE_BLOCK.get()));

        // Wall
        wallBlock((WallBlock) ModBlocks.EXAMPLE_WALL.get(),
            blockTexture(ModBlocks.EXAMPLE_BLOCK.get()));

        // Door
        doorBlockWithRenderType((DoorBlock) ModBlocks.EXAMPLE_DOOR.get(),
            modLoc("block/example_door_bottom"),
            modLoc("block/example_door_top"),
            "cutout");

        // Trapdoor
        trapdoorBlockWithRenderType((TrapDoorBlock) ModBlocks.EXAMPLE_TRAPDOOR.get(),
            modLoc("block/example_trapdoor"), true, "cutout");

        // Button
        buttonBlock((ButtonBlock) ModBlocks.EXAMPLE_BUTTON.get(),
            blockTexture(ModBlocks.EXAMPLE_BLOCK.get()));

        // Pressure plate
        pressurePlateBlock((PressurePlateBlock) ModBlocks.EXAMPLE_PLATE.get(),
            blockTexture(ModBlocks.EXAMPLE_BLOCK.get()));

        // Cross (flowers, tall grass)
        simpleBlockWithItem(ModBlocks.EXAMPLE_FLOWER.get(),
            models().cross(name(ModBlocks.EXAMPLE_FLOWER.get()),
                blockTexture(ModBlocks.EXAMPLE_FLOWER.get())).renderType("cutout"));

        // Custom model with different textures per face
        simpleBlockWithItem(ModBlocks.CUSTOM.get(),
            models().cube(name(ModBlocks.CUSTOM.get()),
                modLoc("block/custom_bottom"),  // down
                modLoc("block/custom_top"),      // up
                modLoc("block/custom_north"),    // north
                modLoc("block/custom_south"),    // south
                modLoc("block/custom_east"),     // east
                modLoc("block/custom_west"))     // west
                .texture("particle", modLoc("block/custom_north")));

        // Horizontal facing block
        horizontalBlock(ModBlocks.MACHINE.get(),
            models().orientable(name(ModBlocks.MACHINE.get()),
                modLoc("block/machine_side"),
                modLoc("block/machine_front"),
                modLoc("block/machine_top")));
    }

    private String name(Block block) {
        return BuiltInRegistries.BLOCK.getKey(block).getPath();
    }
}
```

### Item Model Provider
```java
public class ModItemModelProvider extends ItemModelProvider {
    public ModItemModelProvider(PackOutput output, ExistingFileHelper fileHelper) {
        super(output, MOD_ID, fileHelper);
    }

    @Override
    protected void registerModels() {
        // Simple flat item (item/generated)
        basicItem(ModItems.EXAMPLE_ITEM.get());

        // Tool (item/handheld)
        handheldItem(ModItems.MY_SWORD.get());

        // Block item (reference block model)
        // Usually handled by simpleBlockWithItem in BlockStateProvider

        // Custom model
        withExistingParent(ModItems.SPECIAL.getId().getPath(),
            mcLoc("item/generated"))
            .texture("layer0", modLoc("item/special"));

        // Spawn egg
        withExistingParent(ModItems.MY_MOB_SPAWN_EGG.getId().getPath(),
            mcLoc("item/template_spawn_egg"));
    }
}
```

---

## Language Providers

```java
public class ModLangProvider extends LanguageProvider {
    public ModLangProvider(PackOutput output) {
        super(output, MOD_ID, "en_us");
    }

    @Override
    protected void addTranslations() {
        // Blocks
        addBlock(ModBlocks.EXAMPLE_BLOCK, "Example Block");
        addBlock(ModBlocks.EXAMPLE_ORE, "Example Ore");

        // Items
        addItem(ModItems.EXAMPLE_ITEM, "Example Item");
        addItem(ModItems.MY_SWORD, "My Sword");

        // Entities
        addEntityType(ModEntities.MY_MOB, "My Mob");

        // Creative tab
        add("itemGroup." + MOD_ID + ".main", "Example Mod");

        // Custom keys
        add("tooltip." + MOD_ID + ".example", "This is a tooltip");
        add("message." + MOD_ID + ".welcome", "Welcome to the server!");
    }
}
```

---

## Datapack Registry Providers

For worldgen, biomes, etc. that use datapack registries:

```java
// In GatherDataEvent.Client handler:
event.createDatapackRegistryObjects(
    new RegistrySetBuilder()
        .add(Registries.CONFIGURED_FEATURE, bootstrap -> {
            bootstrap.register(
                ResourceKey.create(Registries.CONFIGURED_FEATURE,
                    Identifier.fromNamespaceAndPath(MOD_ID, "example_ore")),
                new ConfiguredFeature<>(Feature.ORE,
                    new OreConfiguration(
                        List.of(OreConfiguration.target(
                            new TagMatchTest(BlockTags.STONE_ORE_REPLACEABLES),
                            ModBlocks.EXAMPLE_ORE.get().defaultBlockState())),
                        9))); // Vein size
        })
        .add(Registries.PLACED_FEATURE, bootstrap -> {
            HolderGetter<ConfiguredFeature<?, ?>> features =
                bootstrap.lookup(Registries.CONFIGURED_FEATURE);
            bootstrap.register(
                ResourceKey.create(Registries.PLACED_FEATURE,
                    Identifier.fromNamespaceAndPath(MOD_ID, "example_ore")),
                new PlacedFeature(
                    features.getOrThrow(MY_CONFIGURED_FEATURE),
                    List.of(
                        CountPlacement.of(12),
                        InSquarePlacement.spread(),
                        HeightRangePlacement.uniform(
                            VerticalAnchor.bottom(),
                            VerticalAnchor.absolute(64)),
                        BiomeFilter.biome())));
        }),
    conditions -> {},
    Set.of(MOD_ID)
);
```
