# Blocks, Items & Block Entities Reference

## Table of Contents
1. [Block System](#block-system)
2. [Item System](#item-system)
3. [Block Entities](#block-entities)
4. [Common Patterns](#common-patterns)

---

## Block System

### BlockBehaviour.Properties

| Method | Purpose | Example Values |
|--------|---------|---------------|
| `destroyTime(float)` | Mining duration | Stone: 1.5, Obsidian: 50, Bedrock: -1 |
| `explosionResistance(float)` | Blast protection | Stone: 6.0, Obsidian: 1200 |
| `sound(SoundType)` | Break/place audio | `SoundType.STONE`, `WOOD`, `METAL`, `GLASS` |
| `lightLevel(state -> int)` | Light emission 0-15 | Glowstone: `s -> 15` |
| `friction(float)` | Slipperiness | Default: 0.6, Ice: 0.98 |
| `noCollission()` | No collision box | Flowers, tall grass |
| `noOcclusion()` | Transparent rendering | Glass, leaves |
| `randomTicks()` | Enable random tick | Crops, saplings |
| `requiresCorrectToolForDrops()` | Needs proper tool | Ores, stone |
| `strength(float, float)` | destroyTime + explosionResistance | `strength(3.0f, 6.0f)` |
| `mapColor(MapColor)` | Map display color | `MapColor.STONE` |
| `pushReaction(PushReaction)` | Piston behavior | `DESTROY`, `BLOCK`, `PUSH_ONLY` |
| `ignitedByLava()` | Burns from lava | Wooden blocks |
| `instrument(NoteBlockInstrument)` | Note block instrument | `BASS`, `HARP` |

### Block Registration Variants

```java
// Method 1: Full control
public static final DeferredBlock<Block> MY_BLOCK = BLOCKS.register(
    "my_block",
    registryName -> new Block(BlockBehaviour.Properties.of()
        .setId(ResourceKey.create(Registries.BLOCK, registryName))
        .destroyTime(2.0f)
        .explosionResistance(10.0f)));

// Method 2: registerBlock (constructor + properties separate)
public static final DeferredBlock<Block> MY_BLOCK = BLOCKS.registerBlock(
    "my_block", Block::new, () -> BlockBehaviour.Properties.of());

// Method 3: registerSimpleBlock (shorthand for Block::new)
public static final DeferredBlock<Block> MY_BLOCK = BLOCKS.registerSimpleBlock(
    "my_block", () -> BlockBehaviour.Properties.of());
```

### Custom Block Class

```java
public class MagicOreBlock extends Block {
    public MagicOreBlock(Properties properties) {
        super(properties);
    }

    // Right-click interaction
    @Override
    protected InteractionResult useWithoutItem(BlockState state, Level level,
            BlockPos pos, Player player, BlockHitResult hit) {
        if (!level.isClientSide()) {
            player.sendSystemMessage(Component.literal("Magic!"));
        }
        return InteractionResult.SUCCESS;
    }

    // Custom drops via code (alternative to loot table)
    @Override
    protected void spawnAfterBreak(BlockState state, ServerLevel level,
            BlockPos pos, ItemStack tool, boolean dropXp) {
        super.spawnAfterBreak(state, level, pos, tool, dropXp);
        if (dropXp) {
            this.popExperience(level, pos, RandomSource.create().nextIntBetweenInclusive(3, 7));
        }
    }

    // Neighbor change reaction
    @Override
    protected void neighborChanged(BlockState state, Level level, BlockPos pos,
            Block neighborBlock, Orientation orientation, boolean movedByPiston) {
        if (level.hasNeighborSignal(pos)) {
            // Redstone powered
        }
    }

    // Random tick behavior
    @Override
    protected void randomTick(BlockState state, ServerLevel level,
            BlockPos pos, RandomSource random) {
        // Grow, spread, etc.
    }

    // Custom shape (hitbox)
    private static final VoxelShape SHAPE = Block.box(2, 0, 2, 14, 12, 14); // 16ths

    @Override
    protected VoxelShape getShape(BlockState state, BlockGetter level,
            BlockPos pos, CollisionContext context) {
        return SHAPE;
    }
}
```

### Block States (Properties)

```java
public class MyDirectionalBlock extends Block {
    public static final DirectionProperty FACING = BlockStateProperties.HORIZONTAL_FACING;
    public static final BooleanProperty POWERED = BlockStateProperties.POWERED;

    public MyDirectionalBlock(Properties properties) {
        super(properties);
        this.registerDefaultState(this.stateDefinition.any()
            .setValue(FACING, Direction.NORTH)
            .setValue(POWERED, false));
    }

    @Override
    protected void createBlockStateDefinition(StateDefinition.Builder<Block, BlockState> builder) {
        builder.add(FACING, POWERED);
    }

    @Override
    public BlockState getStateForPlacement(BlockPlaceContext context) {
        return this.defaultBlockState()
            .setValue(FACING, context.getHorizontalDirection().getOpposite())
            .setValue(POWERED, context.getLevel().hasNeighborSignal(context.getClickedPos()));
    }
}
```

Common property types: `IntegerProperty`, `BooleanProperty`, `EnumProperty`, `DirectionProperty`

### Built-in Block Subclasses
- `StairBlock` - Stairs with automatic states
- `SlabBlock` - Half-slabs
- `FenceBlock`, `FenceGateBlock`, `WallBlock` - Connections
- `DoorBlock`, `TrapDoorBlock` - Openable
- `ButtonBlock`, `PressurePlateBlock` - Redstone
- `TorchBlock`, `WallTorchBlock` - Light sources
- `CropBlock` - Growable crops
- `BushBlock`, `FlowerBlock` - Vegetation
- `FallingBlock` - Gravity-affected (sand, gravel)
- `TransparentBlock`, `HalfTransparentBlock` - Glass-like
- `LiquidBlock` - Custom fluids

---

## Item System

### Item.Properties

| Method | Purpose |
|--------|---------|
| `stacksTo(int)` | Max stack size (default 64) |
| `durability(int)` | Durability (auto sets stacksTo(1)) |
| `fireResistant()` | Immune to fire/lava |
| `rarity(Rarity)` | Name color: COMMON, UNCOMMON, RARE, EPIC |
| `food(FoodProperties)` | Makes item edible |
| `enchantable(int)` | Enchantment value |
| `repairable(TagKey<Item>)` | Repair material tag |
| `equippable(EquipmentSlot)` | Wearable equipment |
| `useCooldown(float)` | Cooldown in seconds |
| `craftRemainder(Item)` | Stays in grid after crafting |

### Item Registration Variants

```java
// Full control
public static final DeferredItem<Item> MY_ITEM = ITEMS.register(
    "my_item", registryName -> new Item(new Item.Properties()
        .setId(ResourceKey.create(Registries.ITEM, registryName))
        .stacksTo(16)));

// registerItem (constructor + properties separate)
public static final DeferredItem<Item> MY_ITEM = ITEMS.registerItem(
    "my_item", Item::new, props -> props.stacksTo(16));

// registerSimpleItem
public static final DeferredItem<Item> MY_ITEM = ITEMS.registerSimpleItem(
    "my_item", () -> new Item.Properties());
```

### Custom Item Class

```java
public class MagicWand extends Item {
    public MagicWand(Properties properties) {
        super(properties.durability(100));
    }

    // Right-click in air
    @Override
    public InteractionResultHolder<ItemStack> use(Level level, Player player,
            InteractionHand hand) {
        ItemStack stack = player.getItemInHand(hand);
        if (!level.isClientSide()) {
            // Server-side logic
            stack.hurtAndBreak(1, player, EquipmentSlot.MAINHAND);
        }
        player.getCooldowns().addCooldown(this, 20); // 1 second
        return InteractionResultHolder.sidedSuccess(stack, level.isClientSide());
    }

    // Right-click on block
    @Override
    public InteractionResult useOn(UseOnContext context) {
        Level level = context.getLevel();
        BlockPos pos = context.getClickedPos();
        if (!level.isClientSide()) {
            level.setBlock(pos.above(), Blocks.FIRE.defaultBlockState(), 3);
        }
        return InteractionResult.sidedSuccess(level.isClientSide());
    }

    // Tooltip
    @Override
    public void appendHoverText(ItemStack stack, TooltipContext context,
            List<Component> tooltips, TooltipFlag flag) {
        tooltips.add(Component.translatable("item.modid.magic_wand.tooltip")
            .withStyle(ChatFormatting.GRAY));
    }

    // Enchantment glow
    @Override
    public boolean isFoil(ItemStack stack) {
        return true;
    }
}
```

### Food Items

```java
public static final DeferredItem<Item> MAGIC_APPLE = ITEMS.registerSimpleItem(
    "magic_apple", () -> new Item.Properties()
        .food(new FoodProperties.Builder()
            .nutrition(4)           // Hunger points (half shanks)
            .saturationModifier(0.3f) // Saturation
            .alwaysEdible()         // Eat when full
            .effect(() -> new MobEffectInstance(MobEffects.REGENERATION, 100, 1), 1.0f)
            .build()));
```

### Tools & Armor

```java
// ToolMaterial definition
public static final ToolMaterial MY_TOOL_MATERIAL = new ToolMaterial(
    ModTags.Blocks.INCORRECT_FOR_MY_TOOL, // blocks this tool can't mine
    250,    // durability
    6.0f,   // mining speed
    2.0f,   // attack damage bonus
    14,     // enchantment value
    ModTags.Items.MY_TOOL_REPAIR            // repair items tag
);

// Sword (new API: props.sword())
public static final DeferredItem<Item> MY_SWORD = ITEMS.registerItem(
    "my_sword", props -> new Item(props.sword(MY_TOOL_MATERIAL, 3.0f, -2.4f)));

// Pickaxe
public static final DeferredItem<Item> MY_PICKAXE = ITEMS.registerItem(
    "my_pickaxe", props -> new Item(props.pickaxe(MY_TOOL_MATERIAL, 1.0f, -2.8f)));

// Shovel
public static final DeferredItem<Item> MY_SHOVEL = ITEMS.registerItem(
    "my_shovel", props -> new Item(props.shovel(MY_TOOL_MATERIAL, 1.5f, -3.0f)));

// Axe
public static final DeferredItem<Item> MY_AXE = ITEMS.registerItem(
    "my_axe", props -> new Item(props.axe(MY_TOOL_MATERIAL, 6.0f, -3.1f)));

// Hoe
public static final DeferredItem<Item> MY_HOE = ITEMS.registerItem(
    "my_hoe", props -> new Item(props.hoe(MY_TOOL_MATERIAL, -2.0f, -1.0f)));
```

### Armor

```java
// Equipment asset key (for armor model rendering)
public static final ResourceKey<EquipmentAsset> MY_ARMOR_ASSET =
    ResourceKey.create(EquipmentAssets.ROOT_ID,
        Identifier.fromNamespaceAndPath(MOD_ID, "my_armor"));

// ArmorMaterial definition
public static final ArmorMaterial MY_ARMOR_MATERIAL = new ArmorMaterial(
    15,  // durability multiplier (iron=15, diamond=33, netherite=37)
    Util.make(new EnumMap<>(ArmorType.class), map -> {
        map.put(ArmorType.BOOTS, 2);       // defense per slot
        map.put(ArmorType.LEGGINGS, 5);
        map.put(ArmorType.CHESTPLATE, 6);
        map.put(ArmorType.HELMET, 2);
        map.put(ArmorType.BODY, 5);        // for horse armor etc.
    }),
    15,  // enchantment value
    SoundEvents.ARMOR_EQUIP_IRON,          // equip sound
    0f,  // toughness (diamond=2, netherite=3)
    0f,  // knockback resistance (netherite=0.1)
    ModTags.Items.MY_ARMOR_REPAIR,         // repair items tag
    MY_ARMOR_ASSET
);

// Armor pieces (new API: props.humanoidArmor())
public static final DeferredItem<Item> MY_HELMET = ITEMS.registerItem(
    "my_helmet", props -> new Item(props.humanoidArmor(MY_ARMOR_MATERIAL, ArmorType.HELMET)));
public static final DeferredItem<Item> MY_CHESTPLATE = ITEMS.registerItem(
    "my_chestplate", props -> new Item(props.humanoidArmor(MY_ARMOR_MATERIAL, ArmorType.CHESTPLATE)));
public static final DeferredItem<Item> MY_LEGGINGS = ITEMS.registerItem(
    "my_leggings", props -> new Item(props.humanoidArmor(MY_ARMOR_MATERIAL, ArmorType.LEGGINGS)));
public static final DeferredItem<Item> MY_BOOTS = ITEMS.registerItem(
    "my_boots", props -> new Item(props.humanoidArmor(MY_ARMOR_MATERIAL, ArmorType.BOOTS)));
```

### Spawn Eggs

```java
public static final DeferredItem<SpawnEggItem> MY_MOB_EGG = ITEMS.registerItem(
    "my_mob_spawn_egg",
    props -> new SpawnEggItem(props.spawnEgg(ModEntities.MY_MOB.get())));
```

---

## Block Entities

### Registration

```java
public static final DeferredRegister<BlockEntityType<?>> BLOCK_ENTITY_TYPES =
    DeferredRegister.create(Registries.BLOCK_ENTITY_TYPE, MOD_ID);

public static final Supplier<BlockEntityType<MyBlockEntity>> MY_BE =
    BLOCK_ENTITY_TYPES.register("my_block_entity",
        () -> new BlockEntityType<>(MyBlockEntity::new, false,
            ModBlocks.MY_BLOCK.get()));
```

### Associated Block (EntityBlock)

```java
public class MyEntityBlock extends Block implements EntityBlock {
    public MyEntityBlock(Properties properties) {
        super(properties);
    }

    @Override
    public BlockEntity newBlockEntity(BlockPos pos, BlockState state) {
        return new MyBlockEntity(pos, state);
    }

    @Override
    public <T extends BlockEntity> BlockEntityTicker<T> getTicker(
            Level level, BlockState state, BlockEntityType<T> type) {
        return createTickerHelper(type, ModBlockEntities.MY_BE.get(),
            MyBlockEntity::tick);
    }

    // Drop contents when broken
    @Override
    protected void onRemove(BlockState state, Level level, BlockPos pos,
            BlockState newState, boolean movedByPiston) {
        if (!state.is(newState.getBlock())) {
            BlockEntity be = level.getBlockEntity(pos);
            if (be instanceof MyBlockEntity myBe) {
                Containers.dropContents(level, pos, myBe.getItems());
            }
        }
        super.onRemove(state, level, pos, newState, movedByPiston);
    }
}
```

### Data Sync (Client-Server)

```java
// In BlockEntity class:

// Sync on chunk load
@Override
public CompoundTag getUpdateTag(HolderLookup.Provider registries) {
    return this.saveWithoutMetadata(registries);
}

// Sync on block update
@Override
public Packet<ClientGamePacketListener> getUpdatePacket() {
    return ClientboundBlockEntityDataPacket.create(this);
}

// Trigger sync from server:
// level.sendBlockUpdated(pos, state, state, Block.UPDATE_ALL);
```

### Inventory Block Entity

```java
public class ChestBlockEntity extends BlockEntity implements WorldlyContainer {
    private final NonNullList<ItemStack> items = NonNullList.withSize(27, ItemStack.EMPTY);

    // Implement Container methods: getContainerSize, getItem, setItem, etc.
    // Use Containers.dropContents on block break
}
```

---

## Common Patterns

### Translation Keys
| Type | Key Format |
|------|-----------|
| Block | `block.<modid>.<name>` |
| Item | `item.<modid>.<name>` |
| Entity | `entity.<modid>.<name>` |
| Creative Tab | `itemGroup.<modid>.<name>` |
| Enchantment | `enchantment.<modid>.<name>` |
| Effect | `effect.<modid>.<name>` |

### Placement Flags (Level#setBlock)
- `Block.UPDATE_NEIGHBORS` (1): Notify neighbors
- `Block.UPDATE_CLIENTS` (2): Sync to clients
- `Block.UPDATE_ALL` (3): Both above (most common)
- `Block.UPDATE_SUPPRESS_DROPS` (32): No drops

### Block.box() Coordinates
VoxelShape units are 1/16 of a block: `Block.box(minX, minY, minZ, maxX, maxY, maxZ)`
- Full block: `Block.box(0, 0, 0, 16, 16, 16)`
- Slab: `Block.box(0, 0, 0, 16, 8, 16)`
- Combine shapes: `Shapes.or(shape1, shape2)`
