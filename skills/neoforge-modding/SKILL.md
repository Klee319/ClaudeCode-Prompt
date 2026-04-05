---
name: neoforge-modding
description: >
  Comprehensive Minecraft NeoForge mod development skill for Java.
  Covers full mod lifecycle: project setup (MDK, Gradle, neoforge.mods.toml),
  registry system (DeferredRegister for blocks/items/entities/block entities),
  event system (mod bus vs game bus), networking (CustomPacketPayload),
  data generation (recipes, tags, loot tables, models), world generation
  (biomes, ores, structures), GUI/screens, entity system (mobs, AI, rendering),
  data attachments, Codec/StreamCodec serialization, and resource management
  (blockstates, models, textures). Use when creating, modifying, debugging,
  or extending any Minecraft mod with NeoForge. Triggers on: "minecraft mod",
  "neoforge", "forge mod", "mod development", "create a mod", "block registration",
  "item registration", "entity registration", "modding", "minecraft java mod",
  "NeoForge", "Forge".
---

# NeoForge Mod Development

Target: **NeoForge 21.x** (Minecraft 1.21.x) / Java 21

## Table of Contents

1. [Project Setup](#project-setup)
2. [Core Architecture](#core-architecture)
3. [Registry System](#registry-system)
4. [Blocks & Items](#blocks--items)
5. [Block Entities](#block-entities)
6. [Entities](#entities)
7. [Event System](#event-system)
8. [Networking](#networking)
9. [Data Generation](#data-generation)
10. [Resources](#resources)
11. [Reference Files](#reference-files)

## Project Setup

### New Project
1. Use [NeoForge Mod Generator](https://github.com/neoforged/MDK) or download MDK
2. Extract, import as Gradle project in IntelliJ IDEA
3. Run `gradlew runClient` to verify

### Key Files
```
src/main/
  java/com/example/modid/
    ExampleMod.java          # @Mod entrypoint
    block/                   # Block classes
    item/                    # Item classes
    entity/                  # Entity classes
    blockentity/             # BlockEntity classes
    client/                  # Client-only code (renderers, screens)
    datagen/                 # Data generators
    network/                 # Networking payloads
  resources/
    META-INF/
      neoforge.mods.toml     # Mod metadata & dependencies
    assets/<modid>/
      blockstates/           # Blockstate JSONs
      models/block/          # Block model JSONs
      models/item/           # Item model JSONs
      textures/block/        # Block textures (16x16 PNG)
      textures/item/         # Item textures (16x16 PNG)
      lang/en_us.json        # Translations
    data/<modid>/
      recipe/                # Recipe JSONs
      loot_table/blocks/     # Block loot tables
      tags/                  # Tag JSONs
```

### neoforge.mods.toml
```toml
modLoader = "javafml"
loaderVersion = "[4,)"
license = "MIT"

[[mods]]
modId = "examplemod"
version = "${version}"
displayName = "Example Mod"
description = '''Example mod description.'''

[[dependencies.examplemod]]
modId = "neoforge"
type = "required"
versionRange = "[21.0,)"
ordering = "NONE"
side = "BOTH"

[[dependencies.examplemod]]
modId = "minecraft"
type = "required"
versionRange = "[1.21,)"
ordering = "NONE"
side = "BOTH"
```

### Mod Entrypoint
```java
@Mod("examplemod")
public class ExampleMod {
    public static final String MOD_ID = "examplemod";

    public ExampleMod(IEventBus modBus) {
        ModBlocks.BLOCKS.register(modBus);
        ModItems.ITEMS.register(modBus);
        ModBlockEntities.BLOCK_ENTITY_TYPES.register(modBus);
        ModEntities.ENTITY_TYPES.register(modBus);
        ModCreativeTabs.CREATIVE_MODE_TABS.register(modBus);

        modBus.addListener(this::commonSetup);
    }

    private void commonSetup(FMLCommonSetupEvent event) {
        // Thread-safe initialization
    }
}
```

## Core Architecture

### Minecraft Fundamentals
- **Client-Server**: Even single-player runs an integrated server. Always check `level.isClientSide()`
- **Tick System**: 20 ticks/second. 1 tick = 50ms
- **Singletons**: Blocks/Items/EntityTypes are singletons. One instance per registry entry. World references positions, not instances
- **ItemStack**: Mutable wrapper around Item + count + DataComponents
- **ResourceLocation/Identifier**: `namespace:path` format (e.g., `minecraft:dirt`)
- **Codec**: Mojang serialization system for JSON/NBT. `StreamCodec` for network
- **DataComponents**: Replaced item NBT in 1.20.5+. Type-safe key-value on ItemStacks

### Sided-ness
- **Physical Client** (`Dist.CLIENT`): Rendering, input, sounds
- **Physical Server** (`Dist.DEDICATED_SERVER`): No rendering
- **Logical Server** (`!level.isClientSide()`): Game logic, world state
- **Logical Client** (`level.isClientSide()`): Prediction, rendering
- Use `@EventBusSubscriber(value = Dist.CLIENT)` for client-only event handlers
- Never reference client-only classes from common code

## Registry System

Use `DeferredRegister` (recommended). All registrations happen during mod construction.

```java
// Generic
public static final DeferredRegister<Block> BLOCKS =
    DeferredRegister.create(BuiltInRegistries.BLOCK, MOD_ID);

// Specialized helpers
public static final DeferredRegister.Blocks BLOCKS =
    DeferredRegister.createBlocks(MOD_ID);
public static final DeferredRegister.Items ITEMS =
    DeferredRegister.createItems(MOD_ID);
public static final DeferredRegister.Entities ENTITY_TYPES =
    DeferredRegister.createEntities(MOD_ID);
```

Register in mod constructor: `BLOCKS.register(modBus);`

### Custom Registries
```java
public static final ResourceKey<Registry<Spell>> SPELL_REGISTRY_KEY =
    ResourceKey.createRegistryKey(Identifier.fromNamespaceAndPath(MOD_ID, "spells"));
// Register in NewRegistryEvent
```

## Blocks & Items

> Detailed patterns and examples: [references/blocks-items.md](references/blocks-items.md)

### Quick Block
```java
public static final DeferredBlock<Block> EXAMPLE_BLOCK = BLOCKS.registerSimpleBlock(
    "example_block", () -> BlockBehaviour.Properties.of()
        .destroyTime(3.0f).explosionResistance(6.0f).sound(SoundType.STONE)
);
```

### Quick Item
```java
public static final DeferredItem<Item> EXAMPLE_ITEM = ITEMS.registerSimpleItem(
    "example_item", () -> new Item.Properties().stacksTo(64)
);
```

### Block + BlockItem
```java
public static final DeferredBlock<Block> MY_BLOCK = BLOCKS.registerSimpleBlock("my_block",
    () -> BlockBehaviour.Properties.of().destroyTime(2.0f));
public static final DeferredItem<BlockItem> MY_BLOCK_ITEM = ITEMS.registerSimpleBlockItem(
    "my_block", MY_BLOCK);
```

### Creative Tab
```java
public static final Supplier<CreativeModeTab> TAB = CREATIVE_MODE_TABS.register("main",
    () -> CreativeModeTab.builder()
        .title(Component.translatable("itemGroup." + MOD_ID + ".main"))
        .icon(() -> new ItemStack(ModItems.EXAMPLE_ITEM.get()))
        .displayItems((params, output) -> {
            output.accept(ModItems.EXAMPLE_ITEM.get());
        }).build());
```

## Block Entities

> Detailed patterns: [references/blocks-items.md](references/blocks-items.md#block-entities)

```java
public class MyBlockEntity extends BlockEntity {
    private int progress = 0;

    public MyBlockEntity(BlockPos pos, BlockState state) {
        super(ModBlockEntities.MY_BE.get(), pos, state);
    }

    @Override
    protected void loadAdditional(ValueInput input) {
        super.loadAdditional(input);
        this.progress = input.getIntOr("progress", 0);
    }

    @Override
    protected void saveAdditional(ValueOutput output) {
        super.saveAdditional(output);
        output.putInt("progress", this.progress);
    }

    public static void tick(Level level, BlockPos pos, BlockState state, MyBlockEntity be) {
        if (!level.isClientSide()) {
            be.progress++;
            be.setChanged();
        }
    }
}
```

## Entities

> Detailed patterns: [references/entities.md](references/entities.md)

```java
// Registration
public static final Supplier<EntityType<MyMob>> MY_MOB = ENTITY_TYPES.registerEntityType(
    "my_mob", MyMob::new, MobCategory.MONSTER,
    builder -> builder.sized(0.6f, 1.8f).clientTrackingRange(8)
);

// Entity class
public class MyMob extends Monster {
    public MyMob(EntityType<? extends Monster> type, Level level) {
        super(type, level);
    }

    public static AttributeSupplier.Builder createAttributes() {
        return Monster.createMonsterAttributes()
            .add(Attributes.MAX_HEALTH, 20.0)
            .add(Attributes.ATTACK_DAMAGE, 5.0)
            .add(Attributes.MOVEMENT_SPEED, 0.3);
    }

    @Override
    protected void registerGoals() {
        this.goalSelector.addGoal(1, new FloatGoal(this));
        this.goalSelector.addGoal(2, new MeleeAttackGoal(this, 1.0, true));
        this.targetSelector.addGoal(1,
            new NearestAttackableTargetGoal<>(this, Player.class, true));
    }
}
// Register attributes in EntityAttributeCreationEvent (mod bus)
```

## Event System

> Detailed patterns: [references/events-networking.md](references/events-networking.md)

### Two Event Buses
- **Mod Bus** (`IEventBus modBus`): Registration, setup, lifecycle. Implements `IModBusEvent`
- **Game Bus** (`NeoForge.EVENT_BUS`): Gameplay events (ticking, interaction, damage)

### Registration Patterns
```java
// In constructor
modBus.addListener(this::onCommonSetup);
NeoForge.EVENT_BUS.addListener(MyMod::onPlayerJoin);

// Auto-discovery (static methods only)
@EventBusSubscriber(modid = MOD_ID)                        // Game bus
@EventBusSubscriber(modid = MOD_ID, bus = Bus.MOD)         // Mod bus
@EventBusSubscriber(modid = MOD_ID, value = Dist.CLIENT)   // Client only
```

### Cancellable Events
```java
@SubscribeEvent
public static void onBlockBreak(BlockEvent.BreakEvent event) {
    if (someCondition) event.setCanceled(true);
}
```

## Networking

> Detailed patterns: [references/events-networking.md](references/events-networking.md#networking)

```java
// Define payload
public record MyPayload(int value, String message) implements CustomPacketPayload {
    public static final Type<MyPayload> TYPE =
        new Type<>(Identifier.fromNamespaceAndPath(MOD_ID, "my_payload"));
    public static final StreamCodec<ByteBuf, MyPayload> STREAM_CODEC =
        StreamCodec.composite(
            ByteBufCodecs.VAR_INT, MyPayload::value,
            ByteBufCodecs.STRING_UTF8, MyPayload::message,
            MyPayload::new);
    @Override
    public Type<? extends CustomPacketPayload> type() { return TYPE; }
}

// Register (mod bus)
@SubscribeEvent
public static void onRegisterPayloads(RegisterPayloadHandlersEvent event) {
    event.registrar("1").playBidirectional(
        MyPayload.TYPE, MyPayload.STREAM_CODEC, MyPayload::handle);
}

// Send
PacketDistributor.sendToPlayer(serverPlayer, new MyPayload(42, "hello"));
ClientPacketDistributor.sendToServer(new MyPayload(42, "hello"));
```

## Data Generation

> Detailed patterns: [references/datagen.md](references/datagen.md)

Register all providers in `GatherDataEvent.Client`:
```java
@SubscribeEvent
public static void gatherData(GatherDataEvent.Client event) {
    event.createProvider(MyBlockTagsProvider::new);
    event.createProvider(MyItemTagsProvider::new);
    event.createProvider(MyRecipeProvider.Runner::new);
    event.createProvider((output, lookup) -> new MyLootTableProvider(output, Set.of(),
        List.of(new SubProviderEntry(MyBlockLoot::new, LootContextParamSets.BLOCK)),
        lookup));
}
```

Run: `gradlew runData`

## Resources

> Detailed patterns: [references/resources.md](references/resources.md)

### Minimal Block Resources
**Blockstate** (`assets/<modid>/blockstates/<block>.json`):
```json
{ "variants": { "": { "model": "<modid>:block/<block>" } } }
```
**Block Model** (`assets/<modid>/models/block/<block>.json`):
```json
{ "parent": "minecraft:block/cube_all", "textures": { "all": "<modid>:block/<block>" } }
```
**Item Model** (`assets/<modid>/models/item/<block>.json`):
```json
{ "parent": "<modid>:block/<block>" }
```
**Loot Table** (`data/<modid>/loot_table/blocks/<block>.json`):
```json
{
  "type": "minecraft:block",
  "pools": [{ "rolls": 1, "entries": [{ "type": "minecraft:item", "name": "<modid>:<block>" }],
    "conditions": [{ "condition": "minecraft:survives_explosion" }] }]
}
```
**Translation** (`assets/<modid>/lang/en_us.json`):
```json
{ "block.<modid>.<block>": "My Block" }
```

## Reference Files

| File | Content | Read when |
|------|---------|-----------|
| [references/blocks-items.md](references/blocks-items.md) | Block/Item/BlockEntity properties, advanced patterns, custom classes | Creating blocks, items, or block entities |
| [references/entities.md](references/entities.md) | Entity types, LivingEntity, Mob AI, attributes, spawning, rendering | Creating entities or mobs |
| [references/events-networking.md](references/events-networking.md) | Event bus details, lifecycle, networking payload system | Working with events or networking |
| [references/datagen.md](references/datagen.md) | Data gen providers: recipes, tags, loot tables, models, lang | Setting up data generation |
| [references/resources.md](references/resources.md) | Asset/data formats: models, blockstates, textures, render types | Working with resource files |
| [references/worldgen.md](references/worldgen.md) | World generation: ores, biomes, structures, features | Adding world generation |
| [references/advanced.md](references/advanced.md) | Data attachments, Codecs, GUIs/Menus, custom registries, Mixins | Advanced features |
