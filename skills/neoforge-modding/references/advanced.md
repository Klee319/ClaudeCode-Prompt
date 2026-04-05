# Advanced Features Reference

## Table of Contents
1. [Data Attachments](#data-attachments)
2. [Capabilities](#capabilities)
3. [Codec System](#codec-system)
4. [GUI / Menus](#gui--menus)
5. [Custom Registries](#custom-registries)
6. [Data Components](#data-components)
7. [Mixins](#mixins)
8. [Access Transformers](#access-transformers)
8. [Particles](#particles)
9. [Commands](#commands)

---

## Data Attachments

Replaces old capabilities system. Attach data to BlockEntities, Chunks, Entities, Levels.

### Registration
```java
public static final DeferredRegister<AttachmentType<?>> ATTACHMENT_TYPES =
    DeferredRegister.create(NeoForgeRegistries.ATTACHMENT_TYPES, MOD_ID);

// Simple non-persistent
public static final Supplier<AttachmentType<Integer>> MANA =
    ATTACHMENT_TYPES.register("mana",
        () -> AttachmentType.builder(() -> 0).build());

// Persistent (saved to disk)
public static final Supplier<AttachmentType<Integer>> PERSISTENT_MANA =
    ATTACHMENT_TYPES.register("persistent_mana",
        () -> AttachmentType.builder(() -> 0)
            .serialize(Codec.INT)
            .copyOnDeath()          // Keep on player death
            .build());

// Complex type
public static final Supplier<AttachmentType<CustomData>> CUSTOM =
    ATTACHMENT_TYPES.register("custom",
        () -> AttachmentType.builder(() -> new CustomData())
            .serialize(CustomData.CODEC)
            .build());
```

### Usage
```java
// Get (creates default if absent)
int mana = player.getData(MANA);

// Set
player.setData(MANA, mana + 10);

// Check existence
if (player.hasData(MANA)) { }

// On entities, block entities, chunks, levels
chunk.getData(MY_ATTACHMENT);
blockEntity.getData(MY_ATTACHMENT);
level.getData(MY_ATTACHMENT);
```

### Player Death Handling
```java
// copyOnDeath() handles automatic copying.
// For complex logic:
@SubscribeEvent
public static void onPlayerClone(PlayerEvent.Clone event) {
    if (event.isWasDeath()) {
        int oldMana = event.getOriginal().getData(MANA);
        event.getEntity().setData(MANA, oldMana / 2); // Keep half
    }
}
```

### Client Sync
```java
AttachmentType.builder(() -> 0)
    .serialize(Codec.INT)
    .sync(new AttachmentSyncHandler.Simple<>(ByteBufCodecs.VAR_INT))
    .build();
```

---

## Capabilities

NeoForge's capability system for querying block/entity/item handlers. Different from data attachments - capabilities are for cross-mod interaction (inventories, fluids, energy).

### Built-in Capabilities
| Capability | Description | Variants |
|-----------|-------------|----------|
| `Capabilities.ItemHandler` | Item inventory access | BLOCK, ENTITY, ITEM |
| `Capabilities.FluidHandler` | Fluid tank access | BLOCK, ENTITY, ITEM |
| `Capabilities.EnergyStorage` | Energy storage (FE) | BLOCK, ENTITY, ITEM |

### Querying Capabilities

```java
// Block capability (with direction)
IItemHandler handler = level.getCapability(
    Capabilities.ItemHandler.BLOCK, pos, Direction.NORTH);
if (handler != null) {
    for (int i = 0; i < handler.getSlots(); i++) {
        ItemStack stack = handler.getStackInSlot(i);
    }
}

// Entity capability
IItemHandler entityHandler = entity.getCapability(
    Capabilities.ItemHandler.ENTITY, null);

// Item capability
IEnergyStorage energy = stack.getCapability(
    Capabilities.EnergyStorage.ITEM);
```

### Cached Capability Query (Efficient)
```java
// Cache for repeated queries (block entities, ticking)
BlockCapabilityCache<IItemHandler, Direction> cache =
    BlockCapabilityCache.create(
        Capabilities.ItemHandler.BLOCK,
        (ServerLevel) level, pos, Direction.NORTH);

// In tick method
IItemHandler cachedHandler = cache.getCapability(); // Fast, no lookup
if (cachedHandler != null) { /* use */ }
```

### Registering Capabilities for Your Blocks

```java
@SubscribeEvent
public static void registerCapabilities(RegisterCapabilitiesEvent event) {
    // Block entity with IItemHandler
    event.registerBlockEntity(
        Capabilities.ItemHandler.BLOCK,
        ModBlockEntities.MY_CHEST.get(),
        (blockEntity, direction) -> blockEntity.getItemHandler(direction));

    // Entity
    event.registerEntity(
        Capabilities.ItemHandler.ENTITY,
        ModEntities.MY_MOB.get(),
        (entity, ctx) -> entity.getInventory());

    // Item
    event.registerItem(
        Capabilities.EnergyStorage.ITEM,
        (stack, ctx) -> new EnergyBattery(stack),
        ModItems.BATTERY.get());
}
```

### IItemHandler Interface
```java
public interface IItemHandler {
    int getSlots();
    ItemStack getStackInSlot(int slot);
    ItemStack insertItem(int slot, ItemStack stack, boolean simulate);
    ItemStack extractItem(int slot, int amount, boolean simulate);
    int getSlotLimit(int slot);
    boolean isItemValid(int slot, ItemStack stack);
}
// Implementation: ItemStackHandler (default), use for simple inventories
```

### IEnergyStorage Interface
```java
public interface IEnergyStorage {
    int receiveEnergy(int maxReceive, boolean simulate);
    int extractEnergy(int maxExtract, boolean simulate);
    int getEnergyStored();
    int getMaxEnergyStored();
    boolean canExtract();
    boolean canReceive();
}
// Implementation: EnergyStorage (default)
```

---

## Codec System

Mojang's serialization framework for JSON, NBT, and network data.

### Basic Codecs
```java
Codec.INT          // Integer
Codec.LONG         // Long
Codec.FLOAT        // Float
Codec.DOUBLE       // Double
Codec.BOOL         // Boolean
Codec.STRING       // String
Codec.BYTE_BUFFER  // ByteBuffer
BlockPos.CODEC     // BlockPos
ResourceLocation.CODEC  // ResourceLocation
ItemStack.CODEC    // ItemStack
```

### Composite Codec (RecordCodecBuilder)
```java
public record SpellData(String name, int level, boolean active) {
    public static final Codec<SpellData> CODEC = RecordCodecBuilder.create(instance ->
        instance.group(
            Codec.STRING.fieldOf("name").forGetter(SpellData::name),
            Codec.INT.fieldOf("level").forGetter(SpellData::level),
            Codec.BOOL.optionalFieldOf("active", true).forGetter(SpellData::active)
        ).apply(instance, SpellData::new)
    );
}
```

### Collection Codecs
```java
Codec.STRING.listOf()                    // List<String>
Codec.unboundedMap(Codec.STRING, Codec.INT) // Map<String, Integer>
Codec.INT.optionalFieldOf("key", 0)      // Optional with default
SpellData.CODEC.listOf()                  // List<SpellData>
```

### Either / Dispatch
```java
// Either: accept two formats
Codec.either(Codec.INT, Codec.STRING)

// Dispatch: polymorphic (type field determines codec)
Codec.STRING.dispatch("type",
    obj -> obj.getType(),
    type -> switch (type) {
        case "spell" -> SpellData.CODEC;
        case "effect" -> EffectData.CODEC;
        default -> throw new IllegalArgumentException();
    })
```

### MapCodec vs Codec
- `Codec<T>` - Full serialization (standalone JSON value)
- `MapCodec<T>` - Requires object context (fields within a JSON object)
- `codec.fieldOf("key")` returns `MapCodec<T>`
- `mapCodec.codec()` returns `Codec<T>`

---

## GUI / Menus

### AbstractContainerMenu
```java
public class MyMenu extends AbstractContainerMenu {
    private final ContainerLevelAccess access;
    private final ContainerData data; // Synced int values

    // Server constructor
    public MyMenu(int containerId, Inventory playerInv, Container container,
            ContainerData data, ContainerLevelAccess access) {
        super(ModMenus.MY_MENU.get(), containerId);
        this.access = access;
        this.data = data;

        // Add container slots
        this.addSlot(new Slot(container, 0, 56, 35)); // Input
        this.addSlot(new FurnaceResultSlot(playerInv.player, container, 1, 116, 35)); // Output

        // Add player inventory (3 rows)
        for (int row = 0; row < 3; row++) {
            for (int col = 0; col < 9; col++) {
                this.addSlot(new Slot(playerInv, col + row * 9 + 9, 8 + col * 18, 84 + row * 18));
            }
        }
        // Add player hotbar
        for (int col = 0; col < 9; col++) {
            this.addSlot(new Slot(playerInv, col, 8 + col * 18, 142));
        }

        addDataSlots(data); // Sync data to client
    }

    // Client constructor (from network)
    public MyMenu(int containerId, Inventory playerInv, FriendlyByteBuf buf) {
        this(containerId, playerInv, new SimpleContainer(2),
            new SimpleContainerData(2), ContainerLevelAccess.NULL);
    }

    @Override
    public boolean stillValid(Player player) {
        return stillValid(access, player, ModBlocks.MY_BLOCK.get());
    }

    // Shift-click transfer
    @Override
    public ItemStack quickMoveStack(Player player, int index) {
        Slot slot = this.slots.get(index);
        if (!slot.hasItem()) return ItemStack.EMPTY;

        ItemStack stack = slot.getItem();
        ItemStack original = stack.copy();

        if (index < 2) { // Container slots -> Player
            if (!moveItemStackTo(stack, 2, 38, true)) return ItemStack.EMPTY;
        } else { // Player -> Container
            if (!moveItemStackTo(stack, 0, 1, false)) return ItemStack.EMPTY;
        }

        if (stack.isEmpty()) slot.set(ItemStack.EMPTY);
        else slot.setChanged();

        return original;
    }
}
```

### MenuType Registration
```java
public static final DeferredRegister<MenuType<?>> MENUS =
    DeferredRegister.create(BuiltInRegistries.MENU, MOD_ID);

public static final Supplier<MenuType<MyMenu>> MY_MENU = MENUS.register("my_menu",
    () -> IMenuTypeExtension.create(MyMenu::new));
```

### Screen (Client-only)
```java
public class MyScreen extends AbstractContainerScreen<MyMenu> {
    private static final ResourceLocation TEXTURE =
        ResourceLocation.fromNamespaceAndPath(MOD_ID, "textures/gui/my_menu.png");

    public MyScreen(MyMenu menu, Inventory playerInv, Component title) {
        super(menu, playerInv, title);
        this.imageWidth = 176;
        this.imageHeight = 166;
    }

    @Override
    protected void renderBg(GuiGraphics graphics, float partialTick, int mouseX, int mouseY) {
        graphics.blit(TEXTURE, leftPos, topPos, 0, 0, imageWidth, imageHeight);

        // Progress arrow example
        int progress = menu.getData().get(0); // Synced data
        int maxProgress = menu.getData().get(1);
        if (maxProgress > 0) {
            int width = progress * 24 / maxProgress;
            graphics.blit(TEXTURE, leftPos + 79, topPos + 34, 176, 0, width, 17);
        }
    }

    @Override
    public void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTick) {
        super.render(graphics, mouseX, mouseY, partialTick);
        renderTooltip(graphics, mouseX, mouseY);
    }
}
```

### Register Screen (Client, Mod Bus)
```java
@SubscribeEvent
public static void registerScreens(RegisterMenuScreensEvent event) {
    event.register(ModMenus.MY_MENU.get(), MyScreen::new);
}
```

### Opening Menu from Server
```java
// In block or item interaction handler (server side)
if (player instanceof ServerPlayer serverPlayer) {
    serverPlayer.openMenu(new SimpleMenuProvider(
        (id, inv, p) -> new MyMenu(id, inv, container, data,
            ContainerLevelAccess.create(level, pos)),
        Component.translatable("container.modid.my_menu")),
        buf -> buf.writeBlockPos(pos)); // Extra data for client constructor
}
```

---

## Custom Registries

```java
// Define registry key
public static final ResourceKey<Registry<Spell>> SPELL_REGISTRY_KEY =
    ResourceKey.createRegistryKey(Identifier.fromNamespaceAndPath(MOD_ID, "spells"));

// Create registry
public static final Registry<Spell> SPELL_REGISTRY =
    new RegistryBuilder<>(SPELL_REGISTRY_KEY)
        .sync(true)        // Sync to clients
        .maxId(256)        // Max entries
        .create();

// Register the registry (mod bus)
@SubscribeEvent
public static void registerRegistries(NewRegistryEvent event) {
    event.register(SPELL_REGISTRY);
}

// Use DeferredRegister for entries
public static final DeferredRegister<Spell> SPELLS =
    DeferredRegister.create(SPELL_REGISTRY, MOD_ID);

public static final Supplier<Spell> FIREBALL = SPELLS.register("fireball",
    () -> new Spell("Fireball", 10, DamageTypes.ON_FIRE));
```

---

## Data Components

Replaced NBT for items (1.20.5+). Type-safe key-value pairs on ItemStacks.

```java
// Register component type
public static final DeferredRegister.DataComponents DATA_COMPONENTS =
    DeferredRegister.createDataComponents(MOD_ID);

public static final Supplier<DataComponentType<Integer>> CHARGE =
    DATA_COMPONENTS.registerComponentType("charge",
        builder -> builder.persistent(Codec.INT).networkSynchronized(ByteBufCodecs.VAR_INT));

// Custom component record
public record SpellComponent(String spellId, int level) {
    public static final Codec<SpellComponent> CODEC = RecordCodecBuilder.create(i ->
        i.group(
            Codec.STRING.fieldOf("spell_id").forGetter(SpellComponent::spellId),
            Codec.INT.fieldOf("level").forGetter(SpellComponent::level)
        ).apply(i, SpellComponent::new));

    public static final StreamCodec<ByteBuf, SpellComponent> STREAM_CODEC =
        StreamCodec.composite(
            ByteBufCodecs.STRING_UTF8, SpellComponent::spellId,
            ByteBufCodecs.VAR_INT, SpellComponent::level,
            SpellComponent::new);
}

public static final Supplier<DataComponentType<SpellComponent>> SPELL =
    DATA_COMPONENTS.registerComponentType("spell",
        builder -> builder
            .persistent(SpellComponent.CODEC)
            .networkSynchronized(SpellComponent.STREAM_CODEC));

// Usage
ItemStack stack = new ItemStack(ModItems.WAND.get());
stack.set(CHARGE.get(), 100);              // Set
int charge = stack.getOrDefault(CHARGE.get(), 0); // Get with default
stack.remove(CHARGE.get());                 // Remove
boolean has = stack.has(CHARGE.get());      // Check
```

---

## Mixins

For modifying vanilla/NeoForge classes when no event exists.

### Setup (build.gradle already configured in MDK)

```java
// src/main/java/com/example/mixin/MyMixin.java
@Mixin(SomeVanillaClass.class)
public class MyMixin {

    // Inject at method head
    @Inject(method = "someMethod", at = @At("HEAD"), cancellable = true)
    private void onSomeMethod(CallbackInfo ci) {
        // Custom logic
        ci.cancel(); // Optionally cancel
    }

    // Inject at return
    @Inject(method = "someMethod", at = @At("RETURN"), cancellable = true)
    private void onSomeMethodReturn(CallbackInfoReturnable<Integer> cir) {
        cir.setReturnValue(cir.getReturnValue() * 2);
    }

    // Redirect method call
    @Redirect(method = "someMethod",
        at = @At(value = "INVOKE", target = "Lsome/Class;someCall()V"))
    private void redirectCall(Object instance) {
        // Replace the call
    }

    // Modify variable
    @ModifyVariable(method = "someMethod", at = @At("STORE"), ordinal = 0)
    private int modifyVar(int original) {
        return original + 10;
    }
}
```

### Mixin Config (`src/main/resources/<modid>.mixins.json`)
```json
{
  "required": true,
  "package": "com.example.modid.mixin",
  "compatibilityLevel": "JAVA_21",
  "mixins": ["MyMixin"],
  "client": ["ClientOnlyMixin"],
  "injectors": { "defaultRequire": 1 }
}
```

**Prefer events over Mixins whenever possible.** Use Mixins only as last resort.

---

## Access Transformers

Make private/protected fields/methods accessible. File: `src/main/resources/META-INF/accesstransformer.cfg`

```
public net.minecraft.world.level.block.Block f_49792_ # Properties field
public net.minecraft.world.entity.Mob m_8024_()V       # Method
```

Use Mojang mapping names. Check NeoForge docs for current syntax.

---

## Particles

### Registration
```java
public static final DeferredRegister<ParticleType<?>> PARTICLES =
    DeferredRegister.create(BuiltInRegistries.PARTICLE_TYPE, MOD_ID);

public static final Supplier<SimpleParticleType> MY_PARTICLE =
    PARTICLES.register("my_particle",
        () -> new SimpleParticleType(false)); // alwaysShow
```

### Client Registration (mod bus, Dist.CLIENT)
```java
@SubscribeEvent
public static void registerParticleFactories(RegisterParticleProvidersEvent event) {
    event.registerSpriteSet(ModParticles.MY_PARTICLE.get(), MyParticle.Provider::new);
}
```

### Spawning
```java
// Server (synced to clients)
((ServerLevel) level).sendParticles(ModParticles.MY_PARTICLE.get(),
    x, y, z, 10, 0.5, 0.5, 0.5, 0.05); // count, dx, dy, dz, speed

// Client only
level.addParticle(ModParticles.MY_PARTICLE.get(),
    x, y, z, 0, 0.1, 0); // xSpeed, ySpeed, zSpeed
```

---

## Commands

### Registration (game bus)
```java
@SubscribeEvent
public static void registerCommands(RegisterCommandsEvent event) {
    event.getDispatcher().register(
        Commands.literal("mymod")
            .then(Commands.literal("setmana")
                .requires(source -> source.hasPermission(2)) // Op level 2
                .then(Commands.argument("amount", IntegerArgumentType.integer(0, 1000))
                    .executes(context -> {
                        ServerPlayer player = context.getSource().getPlayerOrException();
                        int amount = IntegerArgumentType.getInteger(context, "amount");
                        player.setData(ModAttachments.MANA, amount);
                        context.getSource().sendSuccess(
                            () -> Component.literal("Mana set to " + amount), true);
                        return 1;
                    })))
            .then(Commands.literal("getmana")
                .executes(context -> {
                    ServerPlayer player = context.getSource().getPlayerOrException();
                    int mana = player.getData(ModAttachments.MANA);
                    context.getSource().sendSuccess(
                        () -> Component.literal("Mana: " + mana), false);
                    return mana;
                }))
    );
}
```
