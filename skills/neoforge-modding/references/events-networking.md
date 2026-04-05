# Events & Networking Reference

## Table of Contents
1. [Event System Architecture](#event-system-architecture)
2. [Mod Bus Events](#mod-bus-events)
3. [Game Bus Events](#game-bus-events)
4. [Event Features](#event-features)
5. [Networking](#networking)

---

## Event System Architecture

### Two Event Buses

| Bus | Access | Purpose | Threading |
|-----|--------|---------|-----------|
| **Mod Bus** | `IEventBus modBus` (constructor param) | Registration, setup, lifecycle | Parallel (except sequential ones) |
| **Game Bus** | `NeoForge.EVENT_BUS` | Gameplay events | Main thread, synchronous |

### Three Registration Methods

```java
// 1. addListener (in mod constructor)
public ExampleMod(IEventBus modBus) {
    modBus.addListener(this::onCommonSetup);              // Mod bus
    NeoForge.EVENT_BUS.addListener(ExampleMod::onJump);   // Game bus
}

// 2. @SubscribeEvent + register()
NeoForge.EVENT_BUS.register(new MyEventHandler());        // Instance
NeoForge.EVENT_BUS.register(MyEventHandler.class);        // Static

// 3. @EventBusSubscriber (auto-discovery, static only)
@EventBusSubscriber(modid = MOD_ID)                        // Game bus
@EventBusSubscriber(modid = MOD_ID, bus = Bus.MOD)         // Mod bus
@EventBusSubscriber(modid = MOD_ID, value = Dist.CLIENT)   // Client-only game bus
@EventBusSubscriber(modid = MOD_ID, value = Dist.CLIENT, bus = Bus.MOD) // Client-only mod bus
```

All handlers: single event parameter, void return.

## Mod Bus Events

### Lifecycle (in order)
1. **Mod constructor** executes
2. **`@EventBusSubscriber`** classes processed
3. **`FMLConstructModEvent`** fires
4. **`NewRegistryEvent`** - Custom registry creation
5. **`DataPackRegistryEvent.NewRegistry`** - Datapack registry creation
6. **`RegisterEvent`** - Object registration
7. **`FMLCommonSetupEvent`** - Common initialization (parallel, use `enqueueWork` for thread-unsafe)
8. **`FMLClientSetupEvent`** - Client initialization (Dist.CLIENT only)
9. **`FMLDedicatedServerSetupEvent`** - Server initialization
10. **`InterModEnqueueEvent`** - Send IMC messages
11. **`InterModProcessEvent`** - Process IMC messages
12. **`FMLLoadCompleteEvent`** - All mods loaded

### Registration Events (Mod Bus)
```java
// RegisterEvent - alternative to DeferredRegister
@SubscribeEvent
public static void register(RegisterEvent event) {
    event.register(BuiltInRegistries.BLOCK, registry -> {
        registry.register(Identifier.fromNamespaceAndPath(MOD_ID, "my_block"),
            new Block(BlockBehaviour.Properties.of()));
    });
}

// Entity attributes
@SubscribeEvent
public static void registerAttributes(EntityAttributeCreationEvent event) {
    event.put(ModEntities.MY_MOB.get(), MyMob.createAttributes().build());
}

// Spawn placements
@SubscribeEvent
public static void registerSpawnPlacements(RegisterSpawnPlacementsEvent event) {
    event.register(ModEntities.MY_MOB.get(), SpawnPlacementTypes.ON_GROUND,
        Heightmap.Types.MOTION_BLOCKING_NO_LEAVES, Monster::checkMonsterSpawnRules,
        RegisterSpawnPlacementsEvent.Operation.OR);
}

// Creative tab contents
@SubscribeEvent
public static void buildCreativeTabs(BuildCreativeModeTabContentsEvent event) {
    if (event.getTabKey() == CreativeModeTabs.INGREDIENTS) {
        event.accept(ModItems.MY_ITEM.get());
    }
}

// Payload registration
@SubscribeEvent
public static void registerPayloads(RegisterPayloadHandlersEvent event) { }

// Data generation
@SubscribeEvent
public static void gatherData(GatherDataEvent.Client event) { }
```

### Client Registration Events (Mod Bus, Dist.CLIENT)
```java
// Entity renderers
@SubscribeEvent
public static void registerRenderers(EntityRenderersEvent.RegisterRenderers event) {
    event.registerEntityRenderer(ModEntities.MY_MOB.get(), MyMobRenderer::new);
    event.registerBlockEntityRenderer(ModBlockEntities.MY_BE.get(), MyBERenderer::new);
}

// Layer definitions
@SubscribeEvent
public static void registerLayers(EntityRenderersEvent.RegisterLayerDefinitions event) {
    event.registerLayerDefinition(MyModel.LAYER, MyModel::createBodyLayer);
}

// Block color handlers
@SubscribeEvent
public static void registerBlockColors(RegisterColorHandlersEvent.Block event) {
    event.register((state, level, pos, tintIndex) -> 0xFF00FF00, ModBlocks.TINTED.get());
}

// Screen registration
@SubscribeEvent
public static void registerScreens(RegisterMenuScreensEvent event) {
    event.register(ModMenus.MY_MENU.get(), MyScreen::new);
}

// Keybindings
@SubscribeEvent
public static void registerKeyMappings(RegisterKeyMappingsEvent event) {
    event.register(MY_KEY);
}
```

## Game Bus Events

### Block Events
```java
BlockEvent.BreakEvent           // Player breaks block (cancellable)
BlockEvent.EntityPlaceEvent     // Entity places block (cancellable)
BlockEvent.NeighborNotifyEvent  // Neighbor update
BlockEvent.FarmlandTrampleEvent // Farmland trampled (cancellable)
```

### Entity Events
```java
EntityEvent.EnteringSection     // Entity enters new chunk section
EntityJoinLevelEvent            // Entity added to level (cancellable)
EntityLeaveLevelEvent           // Entity removed from level
LivingEvent.LivingTickEvent     // Living entity tick
LivingEvent.LivingJumpEvent     // Jump
LivingDamageEvent.Pre/Post      // Damage calculation
LivingDeathEvent                // Death (cancellable)
LivingDropsEvent                // Drop items on death (cancellable)
LivingChangeTargetEvent         // Target change
MobSpawnEvent.FinalizeSpawn     // Mob spawn initialization
```

### Player Events
```java
PlayerEvent.PlayerLoggedInEvent   // Join server
PlayerEvent.PlayerLoggedOutEvent  // Leave server
PlayerEvent.PlayerRespawnEvent    // Respawn
PlayerEvent.Clone                 // Data copy on respawn
PlayerEvent.ItemPickupEvent       // Pick up item
PlayerInteractEvent.RightClickBlock  // Right click block (cancellable)
PlayerInteractEvent.RightClickItem   // Right click item (cancellable)
PlayerInteractEvent.LeftClickBlock   // Left click block (cancellable)
PlayerInteractEvent.EntityInteract   // Right click entity
```

### Server Events
```java
ServerStartingEvent        // Server starting
ServerStartedEvent         // Server started
ServerStoppingEvent        // Server stopping
ServerStoppedEvent         // Server stopped
TickEvent.ServerTickEvent  // Server tick (Pre/Post)
TickEvent.LevelTickEvent   // Level tick (Pre/Post)
```

### Item Events
```java
ItemEntityPickupEvent.Pre/Post  // Item pickup
AnvilUpdateEvent               // Anvil recipe (set output)
```

### World Gen Events
```java
BiomeLoadingEvent  // Deprecated - use biome modifiers JSON instead
```

## Event Features

### Cancellable Events
```java
// Check if cancellable
if (event instanceof ICancellableEvent cancellable) {
    cancellable.setCanceled(true);
}

// Receive already-cancelled events
modBus.addListener(EventPriority.NORMAL, true, MyHandler::handle); // receiveCanceled=true
```

### TriState / Result Returns
```java
@SubscribeEvent
public static void onRenderNameTag(RenderNameTagEvent.CanRender event) {
    event.setCanRender(TriState.FALSE);  // Force hide
    event.setCanRender(TriState.TRUE);   // Force show
    event.setCanRender(TriState.DEFAULT); // Vanilla behavior
}
```

### Event Priority
`HIGHEST > HIGH > NORMAL > LOW > LOWEST`

```java
@SubscribeEvent(priority = EventPriority.HIGH)
public static void earlyHandler(SomeEvent event) { }
```

### Thread Safety in Parallel Events
```java
@SubscribeEvent
public static void onCommonSetup(FMLCommonSetupEvent event) {
    event.enqueueWork(() -> {
        // Runs on main thread safely
        // Use for non-thread-safe operations
    });
}
```

---

## Networking

### Payload System Overview
NeoForge uses `CustomPacketPayload` with `StreamCodec` for client-server communication.

**Size limits:**
- Client-bound: max 1 MiB
- Server-bound: max 32 KiB

### Complete Payload Implementation

```java
public record MyPayload(
    int value,
    String message,
    BlockPos pos
) implements CustomPacketPayload {

    public static final Type<MyPayload> TYPE =
        new Type<>(Identifier.fromNamespaceAndPath(MOD_ID, "my_payload"));

    public static final StreamCodec<ByteBuf, MyPayload> STREAM_CODEC =
        StreamCodec.composite(
            ByteBufCodecs.VAR_INT, MyPayload::value,
            ByteBufCodecs.STRING_UTF8, MyPayload::message,
            BlockPos.STREAM_CODEC, MyPayload::pos,
            MyPayload::new
        );

    @Override
    public Type<? extends CustomPacketPayload> type() {
        return TYPE;
    }

    // Server-side handler
    public static void handleOnServer(MyPayload payload, IPayloadContext context) {
        context.enqueueWork(() -> {
            ServerPlayer player = (ServerPlayer) context.player();
            // Safe main-thread operations
        });
    }

    // Client-side handler
    public static void handleOnClient(MyPayload payload, IPayloadContext context) {
        context.enqueueWork(() -> {
            // Client main-thread operations
        });
    }
}
```

### Registration

```java
@SubscribeEvent
public static void registerPayloads(RegisterPayloadHandlersEvent event) {
    PayloadRegistrar registrar = event.registrar("1"); // Protocol version

    // Bidirectional
    registrar.playBidirectional(MyPayload.TYPE, MyPayload.STREAM_CODEC,
        (payload, context) -> {
            if (context.flow().isServerbound()) {
                MyPayload.handleOnServer(payload, context);
            } else {
                MyPayload.handleOnClient(payload, context);
            }
        });

    // Server to client only
    registrar.playToClient(ClientPayload.TYPE, ClientPayload.STREAM_CODEC,
        ClientPayload::handle);

    // Client to server only
    registrar.playToServer(ServerPayload.TYPE, ServerPayload.STREAM_CODEC,
        ServerPayload::handle);
}
```

### Sending Packets

```java
// Client -> Server
ClientPacketDistributor.sendToServer(new MyPayload(1, "hello", pos));

// Server -> Specific player
PacketDistributor.sendToPlayer(serverPlayer, new MyPayload(1, "hello", pos));

// Server -> All players
PacketDistributor.sendToAllPlayers(new MyPayload(1, "hello", pos));

// Server -> Players tracking a chunk
PacketDistributor.sendToPlayersTrackingChunk(
    (ServerLevel) level, new ChunkPos(pos), new MyPayload(1, "hello", pos));

// Server -> Players near a point
PacketDistributor.sendToPlayersNear(
    serverLevel, null, x, y, z, 64.0, new MyPayload(1, "hello", pos));
```

### StreamCodec Common Types
| Type | Codec |
|------|-------|
| `int` (varint) | `ByteBufCodecs.VAR_INT` |
| `long` (varlong) | `ByteBufCodecs.VAR_LONG` |
| `float` | `ByteBufCodecs.FLOAT` |
| `double` | `ByteBufCodecs.DOUBLE` |
| `boolean` | `ByteBufCodecs.BOOL` |
| `String` | `ByteBufCodecs.STRING_UTF8` |
| `byte[]` | `ByteBufCodecs.BYTE_ARRAY` |
| `UUID` | `UUIDUtil.STREAM_CODEC` |
| `BlockPos` | `BlockPos.STREAM_CODEC` |
| `ItemStack` | `ItemStack.STREAM_CODEC` |
| `CompoundTag` | `ByteBufCodecs.COMPOUND_TAG` |
| `Component` | `ComponentSerialization.STREAM_CODEC` |
| `ResourceLocation` | `ResourceLocation.STREAM_CODEC` |
| `Optional<T>` | `ByteBufCodecs.optional(codec)` |
| `List<T>` | `codec.apply(ByteBufCodecs.list())` |
| `Enum<T>` | `NeoForgeStreamCodecs.enumCodec(MyEnum.class)` |

### Configuration Phase Payloads
For payloads during server join (before play phase):
```java
registrar.configurationToClient(ConfigPayload.TYPE, ConfigPayload.STREAM_CODEC,
    ConfigPayload::handle);
```
