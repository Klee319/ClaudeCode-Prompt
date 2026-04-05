# Entities Reference

## Table of Contents
1. [Entity Hierarchy](#entity-hierarchy)
2. [Entity Registration](#entity-registration)
3. [Living Entities & Mobs](#living-entities--mobs)
4. [Mob AI (Goal System)](#mob-ai-goal-system)
5. [Attributes](#attributes)
6. [Spawning](#spawning)
7. [Data Syncing](#data-syncing)
8. [Entity Rendering](#entity-rendering)
9. [Projectiles](#projectiles)

---

## Entity Hierarchy

```
Entity
├── Projectile
│   ├── AbstractArrow (Arrow, SpectralArrow, TridentLike)
│   ├── AbstractHurtingProjectile (Fireball, WitherSkull)
│   ├── ThrowableProjectile (Snowball, Egg, EnderPearl)
│   └── FishingHook, ShulkerBullet, LlamaSpit
├── LivingEntity
│   ├── Mob
│   │   ├── PathfinderMob
│   │   │   ├── Monster (Zombie, Skeleton, Creeper)
│   │   │   ├── Animal (Cow, Pig, Sheep)
│   │   │   └── WaterAnimal, AgeableMob
│   │   ├── AmbientCreature (Bat)
│   │   └── FlyingMob (Ghast, Phantom)
│   ├── ArmorStand
│   └── Player
├── VehicleEntity (Boat, Minecart variants)
├── BlockAttachedEntity (Painting, ItemFrame)
├── ItemEntity, ExperienceOrb, FallingBlockEntity
├── LightningBolt, PrimedTnt
└── Display (BlockDisplay, ItemDisplay, TextDisplay)
```

## Entity Registration

```java
public static final DeferredRegister.Entities ENTITY_TYPES =
    DeferredRegister.createEntities(MOD_ID);

public static final Supplier<EntityType<MyMob>> MY_MOB =
    ENTITY_TYPES.registerEntityType("my_mob",
        MyMob::new,
        MobCategory.MONSTER,
        builder -> builder
            .sized(0.6f, 1.95f)       // Width, Height
            .eyeHeight(1.62f)          // Eye position
            .clientTrackingRange(8)    // Chunks
            .updateInterval(3)         // Ticks between sync
            .fireImmune()              // Optional
    );
```

### MobCategory
| Category | Spawn Cap | Despawn? | Description |
|----------|-----------|----------|-------------|
| `MONSTER` | 70 | Yes | Hostile mobs |
| `CREATURE` | 10 | No | Passive animals |
| `AMBIENT` | 15 | Yes | Bats |
| `WATER_CREATURE` | 5 | No | Squid, dolphins |
| `WATER_AMBIENT` | 20 | Yes | Fish |
| `UNDERGROUND_WATER_CREATURE` | 5 | No | Glow squids |
| `AXOLOTLS` | 5 | No | Axolotls |
| `MISC` | - | - | No natural spawning |

### EntityType.Builder Methods
- `sized(width, height)` - Collision box dimensions
- `eyeHeight(float)` - Camera/eye Y offset
- `clientTrackingRange(int)` - Visibility range in chunks
- `updateInterval(int)` - Position sync frequency (ticks)
- `fireImmune()` - Immune to fire damage
- `noSummon()` - Cannot be summoned via command
- `noSave()` - Not saved to disk
- `passengerAttachment(float)` - Rider Y offset
- `ridingOffset(float)` - Mount Y offset

## Living Entities & Mobs

### Basic Mob Implementation

```java
public class MyMob extends Monster {
    public MyMob(EntityType<? extends Monster> type, Level level) {
        super(type, level);
    }

    // Required: define attributes
    public static AttributeSupplier.Builder createAttributes() {
        return Monster.createMonsterAttributes()
            .add(Attributes.MAX_HEALTH, 30.0)
            .add(Attributes.ATTACK_DAMAGE, 6.0)
            .add(Attributes.MOVEMENT_SPEED, 0.25)
            .add(Attributes.ARMOR, 4.0)
            .add(Attributes.FOLLOW_RANGE, 32.0)
            .add(Attributes.KNOCKBACK_RESISTANCE, 0.5);
    }

    @Override
    protected void registerGoals() {
        // See Mob AI section
    }

    // Custom damage handling
    @Override
    public boolean hurtServer(ServerLevel level, DamageSource source, float amount) {
        if (source.is(DamageTypeTags.IS_FIRE)) return false; // Immune to fire
        return super.hurtServer(level, source, amount);
    }

    // Custom drops
    @Override
    protected void dropCustomDeathLoot(ServerLevel level, DamageSource source,
            boolean recentlyHit) {
        super.dropCustomDeathLoot(level, source, recentlyHit);
        this.spawnAtLocation(Items.DIAMOND);
    }

    // Custom tick
    @Override
    public void tick() {
        super.tick();
        if (!this.level().isClientSide() && this.tickCount % 20 == 0) {
            // Every second on server
        }
    }

    // Save/Load custom data
    @Override
    public void addAdditionalSaveData(ValueOutput output) {
        super.addAdditionalSaveData(output);
        output.putInt("custom_data", this.customData);
    }

    @Override
    public void readAdditionalSaveData(ValueInput input) {
        super.readAdditionalSaveData(input);
        this.customData = input.getIntOr("custom_data", 0);
    }
}

// Register attributes (mod bus)
@SubscribeEvent
public static void onEntityAttributes(EntityAttributeCreationEvent event) {
    event.put(ModEntities.MY_MOB.get(), MyMob.createAttributes().build());
}
```

### Passive Animal

```java
public class MyAnimal extends Animal {
    public MyAnimal(EntityType<? extends Animal> type, Level level) {
        super(type, level);
    }

    public static AttributeSupplier.Builder createAttributes() {
        return Animal.createMobAttributes()
            .add(Attributes.MAX_HEALTH, 10.0)
            .add(Attributes.MOVEMENT_SPEED, 0.2);
    }

    @Override
    public boolean isFood(ItemStack stack) {
        return stack.is(Items.WHEAT);
    }

    @Override
    public @Nullable AgeableMob getBreedOffspring(ServerLevel level, AgeableMob other) {
        return ModEntities.MY_ANIMAL.get().create(level, EntitySpawnReason.BREEDING);
    }

    @Override
    protected void registerGoals() {
        this.goalSelector.addGoal(0, new FloatGoal(this));
        this.goalSelector.addGoal(1, new PanicGoal(this, 1.25));
        this.goalSelector.addGoal(2, new BreedGoal(this, 1.0));
        this.goalSelector.addGoal(3, new TemptGoal(this, 1.1, p -> p.is(Items.WHEAT), false));
        this.goalSelector.addGoal(4, new FollowParentGoal(this, 1.1));
        this.goalSelector.addGoal(5, new WaterAvoidingRandomStrollGoal(this, 1.0));
        this.goalSelector.addGoal(6, new LookAtPlayerGoal(this, Player.class, 6.0f));
        this.goalSelector.addGoal(7, new RandomLookAroundGoal(this));
    }
}
```

## Mob AI (Goal System)

### Goal Selectors
- `goalSelector` - Normal behavior (movement, eating, idle)
- `targetSelector` - Target selection (who to attack)

Lower priority number = higher priority. Goals run concurrently unless they conflict (same `Goal.Flag`).

### Common Goals

**Movement:**
- `FloatGoal` - Swim in water (priority 0)
- `PanicGoal(mob, speed)` - Flee when hurt
- `WaterAvoidingRandomStrollGoal(mob, speed)` - Wander
- `MoveTowardsTargetGoal(mob, speed, range)` - Approach target
- `FleeSunGoal(mob, speed)` - Avoid sunlight
- `RandomSwimmingGoal(mob, speed, interval)` - Aquatic movement

**Combat:**
- `MeleeAttackGoal(mob, speed, trackPath)` - Melee attacks
- `RangedAttackGoal(mob, speed, interval, range)` - Ranged attacks
- `LeapAtTargetGoal(mob, yMotion)` - Jump attack (spiders)

**Social:**
- `BreedGoal(animal, speed)` - Breeding
- `FollowParentGoal(animal, speed)` - Baby follows parent
- `TemptGoal(mob, speed, ingredient, scared)` - Follow player with item
- `LookAtPlayerGoal(mob, targetClass, range)` - Face player
- `RandomLookAroundGoal(mob)` - Random head movement

**Target Goals:**
- `NearestAttackableTargetGoal<>(mob, targetClass, mustSee)` - Find nearest
- `HurtByTargetGoal(mob, ignored...)` - Retaliate when hurt
- `DefendVillageTargetGoal(ironGolem)` - Protect villagers
- `OwnerHurtByTargetGoal(tame)` - Tamed mob defends owner
- `OwnerHurtTargetGoal(tame)` - Tamed mob attacks owner's target

### Custom Goal

```java
public class CustomGoal extends Goal {
    private final Mob mob;

    public CustomGoal(Mob mob) {
        this.mob = mob;
        this.setFlags(EnumSet.of(Goal.Flag.MOVE, Goal.Flag.LOOK));
    }

    @Override
    public boolean canUse() {
        return someCondition();
    }

    @Override
    public boolean canContinueToUse() {
        return stillValid();
    }

    @Override
    public void start() { /* Begin behavior */ }

    @Override
    public void stop() { /* Cleanup */ }

    @Override
    public void tick() { /* Per-tick logic */ }
}
```

## Attributes

### Built-in Attributes
| Attribute | Default | Description |
|-----------|---------|-------------|
| `MAX_HEALTH` | 20.0 | Hit points |
| `FOLLOW_RANGE` | 16.0 | AI detection range |
| `KNOCKBACK_RESISTANCE` | 0.0 | 0-1 resistance |
| `MOVEMENT_SPEED` | 0.7 | Block/tick base |
| `ATTACK_DAMAGE` | 2.0 | Melee damage |
| `ATTACK_SPEED` | 4.0 | Attacks/second |
| `ATTACK_KNOCKBACK` | 0.0 | Knockback strength |
| `ARMOR` | 0.0 | Damage reduction |
| `ARMOR_TOUGHNESS` | 0.0 | High-damage armor |
| `LUCK` | 0.0 | Loot table luck |
| `FLYING_SPEED` | 0.4 | Flight speed |
| `STEP_HEIGHT` | 0.6 | Auto-step height |
| `GRAVITY` | 0.08 | Gravity force |

### Custom Attribute
```java
public static final Supplier<Attribute> MANA = ATTRIBUTES.register("mana",
    () -> new RangedAttribute("attribute.modid.mana", 100.0, 0.0, 1000.0));
```

## Spawning

### Natural Spawning (Biome Modifiers)
```json
// data/<modid>/neoforge/biome_modifier/my_mob_spawn.json
{
  "type": "neoforge:add_spawns",
  "biomes": "#minecraft:is_overworld",
  "spawners": {
    "type": "<modid>:my_mob",
    "weight": 100,
    "minCount": 1,
    "maxCount": 3
  }
}
```

### Spawn Restrictions
```java
@SubscribeEvent
public static void registerSpawnPlacements(RegisterSpawnPlacementsEvent event) {
    event.register(ModEntities.MY_MOB.get(),
        SpawnPlacementTypes.ON_GROUND,
        Heightmap.Types.MOTION_BLOCKING_NO_LEAVES,
        Monster::checkMonsterSpawnRules,
        RegisterSpawnPlacementsEvent.Operation.OR);
}
```

### Manual Spawning
```java
if (!level.isClientSide()) {
    MyMob mob = ModEntities.MY_MOB.get().create(level, EntitySpawnReason.TRIGGERED);
    mob.moveTo(x, y, z, yRot, xRot);
    level.addFreshEntity(mob);
}
```

## Data Syncing

### SynchedEntityData (Automatic sync)
```java
private static final EntityDataAccessor<Integer> DATA_VARIANT =
    SynchedEntityData.defineId(MyMob.class, EntityDataSerializers.INT);

@Override
protected void defineSynchedData(SynchedEntityData.Builder builder) {
    super.defineSynchedData(builder);
    builder.define(DATA_VARIANT, 0);
}

// Get/Set
public int getVariant() { return this.entityData.get(DATA_VARIANT); }
public void setVariant(int v) { this.entityData.set(DATA_VARIANT, v); }
```

### EntityDataSerializers
`INT`, `FLOAT`, `STRING`, `BOOLEAN`, `BYTE`, `OPTIONAL_UNSIGNED_INT`,
`ITEM_STACK`, `BLOCK_STATE`, `OPTIONAL_BLOCK_STATE`, `BLOCK_POS`,
`OPTIONAL_BLOCK_POS`, `DIRECTION`, `COMPOUND_TAG`, `PARTICLE`,
`ROTATIONS`, `COMPONENT`, `OPTIONAL_COMPONENT`, `VECTOR3`, `QUATERNION`

## Entity Rendering

### Renderer Registration (Client-only, mod bus)
```java
@EventBusSubscriber(modid = MOD_ID, value = Dist.CLIENT, bus = Bus.MOD)
public class ClientSetup {
    @SubscribeEvent
    public static void registerRenderers(EntityRenderersEvent.RegisterRenderers event) {
        event.registerEntityRenderer(ModEntities.MY_MOB.get(), MyMobRenderer::new);
    }

    @SubscribeEvent
    public static void registerLayers(EntityRenderersEvent.RegisterLayerDefinitions event) {
        event.registerLayerDefinition(MyMobModel.LAYER_LOCATION,
            MyMobModel::createBodyLayer);
    }
}
```

### Simple Mob Renderer
```java
public class MyMobRenderer extends MobRenderer<MyMob, MyMobModel> {
    private static final ResourceLocation TEXTURE =
        ResourceLocation.fromNamespaceAndPath(MOD_ID, "textures/entity/my_mob.png");

    public MyMobRenderer(EntityRendererProvider.Context context) {
        super(context, new MyMobModel(context.bakeLayer(MyMobModel.LAYER_LOCATION)), 0.5f);
    }

    @Override
    public ResourceLocation getTextureLocation(MyMob entity) {
        return TEXTURE;
    }
}
```

### Entity Model (extends EntityModel / HierarchicalModel)
```java
public class MyMobModel extends HierarchicalModel<MyMob> {
    public static final ModelLayerLocation LAYER_LOCATION =
        new ModelLayerLocation(ResourceLocation.fromNamespaceAndPath(MOD_ID, "my_mob"), "main");

    private final ModelPart root;
    private final ModelPart head;
    private final ModelPart body;

    public MyMobModel(ModelPart root) {
        this.root = root;
        this.head = root.getChild("head");
        this.body = root.getChild("body");
    }

    public static LayerDefinition createBodyLayer() {
        MeshDefinition mesh = new MeshDefinition();
        PartDefinition root = mesh.getRoot();

        root.addOrReplaceChild("head",
            CubeListBuilder.create()
                .texOffs(0, 0)
                .addBox(-4.0f, -8.0f, -4.0f, 8.0f, 8.0f, 8.0f),
            PartPose.offset(0.0f, 0.0f, 0.0f));

        root.addOrReplaceChild("body",
            CubeListBuilder.create()
                .texOffs(16, 16)
                .addBox(-4.0f, 0.0f, -2.0f, 8.0f, 12.0f, 4.0f),
            PartPose.offset(0.0f, 0.0f, 0.0f));

        return LayerDefinition.create(mesh, 64, 64); // Texture size
    }

    @Override
    public ModelPart root() { return this.root; }

    @Override
    public void setupAnim(MyMob entity, float limbSwing, float limbSwingAmount,
            float ageInTicks, float netHeadYaw, float headPitch) {
        this.root().getAllParts().forEach(ModelPart::resetPose);
        this.head.yRot = netHeadYaw * Mth.DEG_TO_RAD;
        this.head.xRot = headPitch * Mth.DEG_TO_RAD;
    }
}
```

## Projectiles

### Custom Projectile
```java
public class MagicBolt extends AbstractHurtingProjectile {
    public MagicBolt(EntityType<? extends AbstractHurtingProjectile> type, Level level) {
        super(type, level);
    }

    public MagicBolt(Level level, LivingEntity shooter, Vec3 movement) {
        super(ModEntities.MAGIC_BOLT.get(), shooter, movement, level);
    }

    @Override
    protected void onHitEntity(EntityHitResult result) {
        super.onHitEntity(result);
        if (!this.level().isClientSide()) {
            result.getEntity().hurt(this.damageSources().magic(), 8.0f);
        }
    }

    @Override
    protected void onHitBlock(BlockHitResult result) {
        super.onHitBlock(result);
        this.discard();
    }

    @Override
    protected boolean canHitEntity(Entity target) {
        return super.canHitEntity(target) && !target.is(this.getOwner());
    }
}
```

### Shooting Projectile
```java
// From item use or mob attack
MagicBolt bolt = new MagicBolt(level, player,
    player.getLookAngle().scale(1.5));
bolt.setPos(player.getX(), player.getEyeY() - 0.1, player.getZ());
level.addFreshEntity(bolt);
```
