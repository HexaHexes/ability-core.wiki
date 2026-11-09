# Api Surface
> **Audience:** developer

The supported, consumer-facing API of `ability-core`: the packages a consumer
may compile against, the fourteen extension points providers build on, and the
exact signatures quoted verbatim from `src/`. Canonical source:
[docs/api-surface.md](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md)
(supported packages, extension points, breaking-change policy) - this wiki page
restates it with real usage from the ecosystem's repositories.

## Supported packages

| Package | Stability | Purpose |
|---|---|---|
| `org.bitwisemadness.abilitycore.api` | **Stable** - public API | Data types: `AbilityDefinition`, `ActivationRequest`/`Result`/`Outcome`/`Source`, `ActivationRequests` (slot gate), `TargetContext`, `ActivationType`, `ChargingModel`, `Affordability`, `ResourceCost`, `ResourceConsumer`, `RefundableConsumer`, overlay contract: `AbilityAvailability`, `Metric`, `AvailabilityState`, `AvailabilityProvider`, `AvailabilityProviders`, cooldown contract: `CooldownContract`, `CooldownOwners`, `CooldownHandler`, `CooldownTracker`, icon projection: `IconProvider`, `IconProviders`, resource pairs: `ResourceProvider`, `ResourceProviders`, `ResourceConsumers`, strategies: `ConsumptionStrategies`, pricing: `AmountResolvers`, modes contract: `AbilityModes`, `ModeOwners`, `ModeContract`, `ModeChangeRequest`, `ModeChangeHandler`, `ModeChangeHandlers`, unlock contract: `AbilityUnlocks`, `AbilityUnlocks.UnlockProvider`, presentation contract: `PresentationProviders`, `PresentationProvider`, `AbilityPresentation`, `PresentationField`, `Toggle`, menu visibility: `VisibilityHandlers`, `VisibilityHandlers.VisibilityHandler` |
| `org.bitwisemadness.abilitycore.registry` | **Stable** - public API | `AbilityRegistries` (registry key + `registry()` + `isReady()`) |
| `org.bitwisemadness.abilitycore.discovery` | **Stable** - public API | `AbilityDiscovery` (presence, enumeration, filtering) |
| `org.bitwisemadness.abilitycore.activation` | **Stable** - public API | `ActivationPipeline`, `ActivationHandler`, `ActivationHandlerRegistry`, `EligibilityChain`, `EligibilityRule`, `ExternalCooldownStep`, `ResourceChargeStep`, `TargetResolver`, `TargetValidationStep` |
| `org.bitwisemadness.abilitycore.sync` | **Stable** - public API | `ActivateAbilityPayload`, `NetworkRegistration`, `AbilitySyncNeededEvent`, `SyncEventWiring` |
| `org.bitwisemadness.abilitycore.interop` | **Supported (optional integration)** | `leylines.LeyLinesResources` - declare one adopter-chosen Sky's Ley Lines currency as a resource pair (core#96); the only package allowed to reference an optional upstream mod, exclusively behind the `ModList` gate, and no public signature names an upstream type |
| `org.bitwisemadness.abilitycore.config` | **Stable** - public API | `CoreConfig` (reference SERVER/CLIENT specs, `RefusalLogMode`), `ConfigDiagnostics` (loud-but-safe reads, notice hook) |

Everything not listed above is internal and subject to change without notice.
Two CI leak gates enforce the boundary - see
[Versioning and Breaking Changes](Versioning-and-Breaking-Changes).

## The fourteen extension points

Consumers extend core through exactly fourteen mechanisms. Each subsection
below quotes the extension point's signatures verbatim from `src/` and shows
real usage from a repository in the ecosystem.

1. Registry registration
2. Handler declaration
3. Eligibility rules
4. Sync events
5. Overlay providers
6. Cooldown ownership
7. Icon projection
8. Resource access and consumption
9. Consumption strategy declaration
10. Cost amount resolution
11. Ability-mode contract
12. Unlock providers
13. Menu presentation
14. Menu visibility

### 1. Registry registration

Providers register `AbilityDefinition` entries on their own mod bus via
`RegisterEvent` for `AbilityRegistries.ABILITY_REGISTRY_KEY`:

```java
    /** Registry key providers register against on their own mod bus. */
    public static final ResourceKey<Registry<AbilityDefinition>> ABILITY_REGISTRY_KEY =
            ResourceKey.createRegistryKey(
                    ResourceLocation.fromNamespaceAndPath(AbilityCore.MOD_ID, "abilities"));

    private static Registry<AbilityDefinition> registry;

    private AbilityRegistries() {
    }

    /**
     * The live registry, or null until mod loading constructs it (never null
     * once the game reaches gameplay state - GameTest-asserted).
     */
    @Nullable
    public static Registry<AbilityDefinition> registry() {
        return registry;
    }

    /**
     * The definition for this id <b>with any datapack overlay merged at
     * lookup</b> (issue #12), or null when the id is absent or the registry
     * does not exist yet. Every definition read in core goes through here so
     * display, validation and charging all see the same overlaid values;
     * lookups are live, so a datapack {@code /reload} applies immediately.
     */
    @Nullable
    public static AbilityDefinition definition(ResourceLocation abilityId) {
        Registry<AbilityDefinition> current = registry;
        if (current == null) {
            return null;
        }
        AbilityDefinition base = current.get(abilityId);
        if (base == null) {
            return null;
        }
        DefinitionOverlay overlay = DefinitionOverlays.get(abilityId);
        return overlay != null ? overlay.mergeInto(base) : base;
    }

    /** False until {@link #onNewRegistry} ran (login-window placeholder rule). */
    public static boolean isReady() {
        return registry != null;
    }
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/registry/AbilityRegistries.java
(`definition()` merges the datapack overlay at lookup - see
[Definitions and Datapack Overrides](Definitions-and-Datapack-Overrides)).

The cast verb registers one definition through the exported key:

```java
event.register(AbilityRegistries.ABILITY_REGISTRY_KEY, CAST_ID,
        () -> new AbilityDefinition(
                "ability_iss.ability.cast",
                ResourceLocation.fromNamespaceAndPath("irons_spellbooks",
                        "textures/item/copper_spell_book.png"),
                ResourceLocation.fromNamespaceAndPath("ability_iss", "spellbook"),
                ActivationType.INSTANT,
                List.of(),
                "all",
                "static",
                Set.of("spell", "cast"),
                Map.of()));
```

Source: ability-iss, src/main/java/org/bitwisemadness/abilityiss/compat/SpellbookBarBridge.java
(`registerDefinitions`, called from the mod-bus `RegisterEvent`).

### 2. Handler declaration

Providers register `ActivationHandler` + `ChargingModel` (+ optional
`ChargeAction`) via `ActivationHandlerRegistry.register(...)`:

```java
@FunctionalInterface
public interface ActivationHandler {

    ActivationResult activate(ActivationRequest request, ServerPlayer player);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/activation/ActivationHandler.java

```java
    /** Registers a natively-charged ability (the default: providers charge themselves). */
    public void register(ResourceLocation abilityId, ActivationHandler handler) {
        register(abilityId, handler, ChargingModel.NATIVE);
    }

    /**
     * Registers an ability with its explicit charging model.
     *
     * @throws IllegalStateException on duplicate registration (loud conflict,
     *         never silent overwrite)
     */
    public void register(ResourceLocation abilityId, ActivationHandler handler, ChargingModel model) {
        Declaration declaration = new Declaration(handler, model);
        Declaration previous = declarations.putIfAbsent(abilityId, declaration);
        if (previous != null) {
            throw new IllegalStateException(
                    "Duplicate activation declaration for ability " + abilityId + " - two adapters claim one ability");
        }
    }
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/activation/ActivationHandlerRegistry.java

The canonical registry is
`AbilityCore.HANDLERS`. ability-tensura registers one shared handler per
tracked id, NATIVE-charged because ARR owns every cost:

```java
for (ResourceLocation id : UnlockGate.trackedIds()) {
    AbilityCore.HANDLERS.register(id, TensuraActivation::activate,
            ChargingModel.NATIVE);
    // Cooldown defers to ARR's own per-skill, per-mode window
    // (core's HANDLER contract, alpha.45): core gates with this
    // read, ARR stays the sole owner and start site of its state.
    CooldownOwners.declareHandler(id, TensuraActivation::cooldownRemaining);
    // The mode-change domain half (#53): core routes the hotbar's
    // intent here and ARR's native body moves the mode - no second
    // mode logic exists in this repo.
    ModeChangeHandlers.register(id, TensuraActivation::changeMode);
    // The mode vocabulary + live projection (core#113): what
    // hotbar#29's resolver validates stored modes against and what
    // the mode keybind cycles/displays (single-mode arts declare none).
    if (declareModes(id)) {
        ModeOwners.declareNative(id, TensuraActivation::modeProjection);
    }
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/activation/TensuraActivation.java
(`registerHandlers`).

### 3. Eligibility rules

Policy providers register `EligibilityRule` instances (source-scoped) via
`EligibilityChain.register(...)` on `AbilityCore.ELIGIBILITY` or a composed
child chain:

```java
public interface EligibilityRule {

    /**
     * Evaluates the rule for one request.
     *
     * @return empty = permitted by this rule; present = terminal refusal
     */
    Optional<ActivationResult> evaluate(ActivationRequest request, ServerPlayer player, ActivationContext context);

    /**
     * The activation sources this rule applies to. Empty = all sources.
     * Fail-closed convention for *content*: an unknown/invalid source on the
     * wire never reaches rules at all (the request layer refuses first).
     */
    Set<ActivationSource> appliesTo();


}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/activation/EligibilityRule.java.

The hotbar's bar-scope guard registers an anonymous rule on the canonical
chain; `appliesTo()` returning `Set.of()` scopes it to every source:

```java
public static void register() {
    AbilityCore.ELIGIBILITY.register(new EligibilityRule() {
        @Override
        public Optional<ActivationResult> evaluate(ActivationRequest request, ServerPlayer player,
                ActivationContext context) {
            BarState state = player.getData(BarStateAttachments.BAR_STATE);
            return refusalFor(request.abilityId(), state.activeBarId());
        }

        @Override
        public Set<ActivationSource> appliesTo() {
            // Every source: a scoped ability must be on its bar however
            // the activation arrives (direct slot, selected, native, menu).
            return Set.of();
        }
    });
}
```

Source: ability-hotbar, src/main/java/org/bitwisemadness/abilityhotbar/compat/CoreScopeCompat.java.
Full chain semantics: [Targeting and Eligibility](Targeting-and-Eligibility).

### 4. Sync events

Consumers listen for `AbilitySyncNeededEvent` on the NeoForge game bus and
send their state payloads:

```java
public class AbilitySyncNeededEvent extends Event {

    private final net.minecraft.server.level.ServerPlayer player;
    private final Reason reason;

    public enum Reason {
        /** Player joined the server. */
        LOGIN,
        /** Player respawned (death or end-portal return). */
        RESPAWN,
        /** Player changed dimension (client caches are unreliable across dimensions). */
        DIMENSION_CHANGE
    }

    public AbilitySyncNeededEvent(net.minecraft.server.level.ServerPlayer player, Reason reason) {
        this.player = player;
        this.reason = reason;
    }

    public net.minecraft.server.level.ServerPlayer player() {
        return player;
    }

    public Reason reason() {
        return reason;
    }

    /** Convenience: fires the appropriate event for a player lifecycle transition. */
    public static void fire(net.minecraft.server.level.ServerPlayer player, Reason reason) {
        if (!player.level().isClientSide()) {
            net.neoforged.neoforge.common.NeoForge.EVENT_BUS.post(new AbilitySyncNeededEvent(player, reason));
        }
    }

    /** True when running on the logical server (defensive; the event is server-only by construction). */
    public boolean isServerSide() {
        return !player.level().isClientSide();
    }

    /** The logical side this event fires on (always SERVER for this event). */
    public LogicalSide side() {
        return LogicalSide.SERVER;
    }
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/sync/AbilitySyncNeededEvent.java.

The hotbar answers the signal with its bar snapshot - one listener, one send:

```java
public static void register() {
    NeoForge.EVENT_BUS.addListener(CoreSyncCompat::onSyncNeeded);
}

private static void onSyncNeeded(AbilitySyncNeededEvent event) {
    BarStateSync.sendSnapshot(event.player());
}
```

Source: ability-hotbar, src/main/java/org/bitwisemadness/abilityhotbar/compat/CoreSyncCompat.java.
Payload inventory and channel discipline: [Sync and Payloads](Sync-and-Payloads).

### 5. Overlay providers

Providers declare an `AvailabilityProvider` per ability via
`AvailabilityProviders.declare(...)` to feed the bar's
cooldown/cost/availability overlay (REQ-HOT-08):

```java
@FunctionalInterface
public interface AvailabilityProvider {

    /**
     * Builds the overlay tuple for one ability.
     *
     * @param player    the player whose state is being projected (may be null
     *                  only in tests; production always passes a live player)
     * @param abilityId the ability to project
     * @return the tuple; never null in a conforming implementation
     */
    AbilityAvailability availabilityFor(@Nullable Player player, ResourceLocation abilityId);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/AvailabilityProvider.java.

ability-tensura's unlock gate projects its verdict with both metrics unknown -
the contract renders nothing rather than a guessed number:

```java
private static AbilityAvailability availabilityFor(Player player, ResourceLocation id) {
    boolean learned = player != null && isLearned(player, id);
    return new AbilityAvailability(
            Metric.unknown(),
            Metric.unknown(),
            learned
                    ? AvailabilityState.available()
                    : AvailabilityState.unavailable("not unlocked in Tensura"));
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/gate/UnlockGate.java.
Tuple semantics and consumer reads: [Availability and Projections](Availability-and-Projections).

### 6. Cooldown ownership

Providers declare per-ability cooldown ownership once via
`CooldownOwners.declareNative(id)` (optionally with a read-through
`NativeProjection`), `declareExternal(id, ticks[, tracker])`, or the
request-aware `declareHandler(id, handler)` - exactly one declaration per id:

```java
    /** Default semantics: providers own their cooldowns (most common case). */
    public static void declareNative(ResourceLocation abilityId) {
        declare(abilityId, new Entry(Owner.NATIVE, 0L, null, null, null));
    }

    /**
     * NATIVE with a read-through projection: core's contract reports this
     * provider's remaining exactly (core#16 AC1 parity) while the provider's
     * pipeline stays the only gate and start site. The projection is a
     * function, not state - core never copies or re-syncs the answer.
     */
    public static void declareNative(ResourceLocation abilityId, NativeProjection projection) {
        if (projection == null) {
            throw new IllegalArgumentException("projection must not be null - use declareNative(id) without one");
        }
        declare(abilityId, new Entry(Owner.NATIVE, 0L, null, projection, null));
    }

    /** Core-tracked cooldown with the built-in non-persistent store. */
    public static void declareExternal(ResourceLocation abilityId, long durationTicks) {
        declare(abilityId, new Entry(Owner.EXTERNAL, durationTicks, CoreCooldownTracker.INSTANCE, null, null));
    }

    /** Core-tracked cooldown with a provider-supplied tracker (e.g. for persisted state). */
    public static void declareExternal(ResourceLocation abilityId, long durationTicks, CooldownTracker tracker) {
        declare(abilityId, new Entry(Owner.EXTERNAL, durationTicks, tracker, null, null));
    }
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/CooldownOwners.java (abridged - the declaration half; `ownerOf`/`trackerFor` continue in the class)

```java
    public static void declareHandler(ResourceLocation abilityId, CooldownHandler handler) {
        if (handler == null) {
            throw new IllegalArgumentException(
                    "handler must not be null - declareHandler(id) without one gates nothing");
        }
        declare(abilityId, new Entry(Owner.HANDLER, 0L, null, null, handler));
    }
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/CooldownOwners.java (abridged - `declareHandler`, the request-aware gate; its javadoc continues above it in the class)

pseudocore-curios moves its press throttle to core's default fixed handler -
one in-memory window shared by the pipeline, the hotkey and the overlay:

```java
CooldownOwners.declareExternal(PRESS_ID, ReleaseRecallAction.COOLDOWN_TICKS);
```

Source: pseudocore-curios, src/main/java/org/bitwisemadness/pseudocore/curios/compat/AbilityCoreBridge.java
(`registerHandlers`). Contract detail: [Cooldowns](Cooldowns).

### 7. Icon projection

Providers declare an `IconProvider` per ability via `IconProviders.declare(...)`
for per-player dynamic icons; the resolution order (provider, then the
definition's `icon`, then the consumer placeholder) is the consumer contract:

```java
@FunctionalInterface
public interface IconProvider {

    /**
     * The icon for one ability and player.
     *
     * @param player    the player whose state to project (may be null only in
     *                  tests; production passes the player being rendered)
     * @param abilityId the ability to project
     * @return the icon id, or null when this provider has no answer (never a
     *         guess - absence falls down the resolution order)
     */
    @Nullable
    ResourceLocation iconFor(@Nullable Player player, ResourceLocation abilityId);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/IconProvider.java.

The consumer-side chain as `docs/api-surface.md` documents it:

```java
ResourceLocation icon = IconProviders.iconFor(player, id).orElse(null);
if (icon == null) {
    icon = AbilityDiscovery.get(id).map(AbilityDefinition::iconId).orElse(null);
}
if (icon == null) {
    icon = PLACEHOLDER; // the consumer's fallback texture
}
```

Source: ability-core, docs/api-surface.md (icon projection contract, core#62).

### 8. Resource access and consumption

Addons declare a pair per currency: `ResourceProviders.declare(id, check)`
first, then `ResourceConsumers.declare(id, charge)` (the pairing rule enforces
the order); the `has`/`get` queries support registration-time cost selection:

```java
@FunctionalInterface
public interface ResourceProvider {

    /**
     * Read-only affordability check for one cost entry (no side effects,
     * server-side).
     *
     * @param abilityId the ability whose cost is being checked (diagnostics)
     * @param player    the paying player
     * @param amount    the cost entry's amount (&gt;= 0, finite - validated by {@link ResourceCost})
     * @return the snapshot; never null (null is a contract violation - the
     *         pipeline fails closed instead of trusting it)
     */
    Affordability check(ResourceLocation abilityId, ServerPlayer player, double amount);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/ResourceProvider.java

```java
public interface ResourceConsumer {

    /**
     * Charges the validated snapshot after successful activation.
     * Implementations should treat the snapshot as authoritative (do not
     * re-derive amounts) and log-never-throw where a post-activation failure
     * would strand state (hardening detail tracked in core#15).
     */
    void charge(ResourceLocation abilityId, ServerPlayer player, Affordability validatedSnapshot);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/ResourceConsumer.java

ability-tensura declares the Tensura existence-storage pairs behind one gate -
the read half answers the verdict, the write half deducts the validated
snapshot:

```java
    void declare() {
        ResourceProviders.declare(id, (abilityId, player, amount) -> {
            Double balance = balanceRead.apply(player);
            if (balance == null) {
                // no entity to read (unit fixtures, absent storage): fail closed
                return Affordability.unknown(id);
            }
            return verdict.apply(balance, amount);
        });
        ResourceConsumers.declare(id, new ResourceConsumer() {
            @Override
            public void charge(ResourceLocation abilityId, ServerPlayer player, Affordability snapshot) {
                double amount = snapshot.amount();
                if (amount <= 0.0) {
                    LOGGER.debug(label + " charge for {} was zero - nothing deducted", abilityId);
                    return;
                }
                Double balance = balanceRead.apply(player);
                if (balance == null) {
                    LOGGER.error(label + " charge for {} had no balance to deduct from", abilityId);
                    return;
                }
                double next = TensuraResources.balanceAfterCharge(balance, amount);
                balanceWrite.accept(player, next);
                if (next == 0.0 && balance < amount) {
                    // validation passed moments ago - a concurrent drain is the
                    // only way here; never push the storage negative
                    LOGGER.warn(label + " charge for {} clamped at zero (balance {} < amount {})",
                            abilityId, balance, amount);
                } else {
                    LOGGER.debug(label + " charge for {}: {} -> {}", abilityId, balance, next);
                }
            }
        });
    }
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/resource/ExistencePair.java.
Pairs, built-ins and refunds: [Resources and Consumption](Resources-and-Consumption).

### 9. Consumption strategy declaration

Addons declare a named selection function via
`ConsumptionStrategies.declare(name, strategy)` for an ability's
`consumption_strategy` field:

```java
@FunctionalInterface
public interface Strategy {
    List<ResourceCost> select(ActivationRequest request, @Nullable ServerPlayer player,
            List<ResourceCost> entries, AffordabilityCheck check);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/ConsumptionStrategies.java.

A request-aware custom strategy (the planning example - the item at the
request's slot decides which entry pays):

```java
ConsumptionStrategies.declare("mymod:enchantment_pick",
        (request, player, entries, check) -> {
            // request-aware: the request carries slot/source/target context
            boolean hasAuraEnchant = /* inspect the item at request.slotContext() */ false;
            if (hasAuraEnchant) {
                return List.of(entries.get(0)); // only the aura entry pays
            }
            return entries; // otherwise both halves
        });
```

Source: ability-core, docs/api-surface.md (consumption strategies, issue #90).

### 10. Cost amount resolution

Addons declare a named per-request pricer via
`AmountResolvers.declare(name, resolver)` for an ability's `amount_resolver`
field:

```java
@FunctionalInterface
public interface AmountResolver {
    List<ResourceCost> resolve(List<ResourceCost> declared, ActivationRequest request,
            @Nullable ServerPlayer player, @Nullable Object resolvedTarget);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/AmountResolvers.java.

The capture-case resolver re-prices the declared list per request:

```java
AmountResolvers.declare("mymod:ep_share",
        (declared, request, player, resolvedTarget) -> /* price for this request */ declared);
```

Source: ability-core, docs/api-surface.md (cost amount resolution, issue #103).

### 11. Ability-mode contract

Providers declare an ability's mode cycle via `AbilityModes.declare(id, modes)`,
own its live state via `ModeOwners.declareNative(id[, projection])` (readable
through `ModeContract.currentMode`), and register a `ModeChangeHandler` for the
server-side mode-change intent:

```java
public record Mode(String id, String nameKey) {
    public Mode {
        if (id == null || id.isBlank()) {
            throw new IllegalArgumentException("mode id must not be blank");
        }
        if (nameKey == null || nameKey.isBlank()) {
            throw new IllegalArgumentException("mode name key must not be blank for " + id);
        }
    }
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/AbilityModes.java

```java
public static void declare(ResourceLocation abilityId, List<Mode> modes) {
    if (abilityId == null) {
        throw new IllegalArgumentException("ability id must not be null");
    }
    if (modes == null || modes.isEmpty()) {
        throw new IllegalArgumentException(
                "declared modes must not be empty for " + abilityId + " - declare nothing instead");
    }
    List<Mode> copy = List.copyOf(modes); // rejects null elements
    for (Mode mode : copy) {
        if (mode == null) {
            throw new IllegalArgumentException("mode must not be null for " + abilityId);
        }
    }
    for (int i = 0; i < copy.size(); i++) {
        for (int j = i + 1; j < copy.size(); j++) {
            if (copy.get(i).id().equals(copy.get(j).id())) {
                throw new IllegalArgumentException("duplicate mode id '" + copy.get(i).id()
                        + "' declared for " + abilityId + " - the cycle would be ambiguous");
            }
        }
    }
    List<Mode> previous = DECLARED.putIfAbsent(abilityId, copy);
    if (previous != null) {
        throw new IllegalStateException("Duplicate mode declaration for " + abilityId
                + " - one declaration per ability (issue #113)");
    }
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/AbilityModes.java
(one cycle per id; duplicate ids fail loudly).

```java
@FunctionalInterface
public interface NativeProjection {
    Optional<String> modeId(ServerPlayer player, ResourceLocation abilityId);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/ModeOwners.java

```java
public static Optional<String> currentMode(@Nullable ServerPlayer player,
        ResourceLocation abilityId) {
    if (abilityId == null) {
        return Optional.empty();
    }
    ModeOwners.NativeProjection projection = ModeOwners.projectionFor(abilityId);
    if (projection == null) {
        return Optional.empty();
    }
    Optional<String> answer = projection.modeId(player, abilityId);
    // a projection that answers null reports "cannot tell" - never a mode
    return answer == null ? Optional.empty() : answer;
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/ModeContract.java

ability-tensura derives the vocabulary from ARR's own per-skill mode ids and
pairs it with the live projection:

```java
private static boolean declareModes(ResourceLocation id) {
    List<AbilityModes.Mode> modes = vocabularyFor(id,
            SkillAPI.getSkillRegistry().get(id));
    if (modes.isEmpty()) {
        return false;
    }
    AbilityModes.declare(id, modes);
    return true;
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/activation/TensuraActivation.java.
Contract detail: [Availability and Projections](Availability-and-Projections).

### 12. Unlock providers

Providers declare a per-player unlock answer via `AbilityUnlocks.declare(id,
provider)` so consumers read "does the player have this ability?" through
`AbilityUnlocks.isLearned(...)` without upstream types:

```java
@FunctionalInterface
public interface UnlockProvider {

    /**
     * @param player    the asking player (nullable for tests - a
     *                  provider may abstain when it cannot answer)
     * @param abilityId the ability being asked about
     * @return true = learned, false = not learned, empty = unknown
     */
    Optional<Boolean> learnedFor(@Nullable Player player, ResourceLocation abilityId);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/AbilityUnlocks.java

```java
public static Optional<Boolean> isLearned(@Nullable Player player, ResourceLocation abilityId) {
    UnlockProvider provider = abilityId == null ? null : PROVIDERS.get(abilityId);
    if (provider == null) {
        return Optional.empty();
    }
    Optional<Boolean> result = provider.learnedFor(player, abilityId);
    if (result == null) {
        // contract violation: degrade to unknown rather than letting a
        // buggy provider produce a guessed verdict
        LOGGER.warn("Unlock provider for {} returned null - treating as unknown", abilityId);
        return Optional.empty();
    }
    return result;
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/AbilityUnlocks.java.

ability-tensura's provider answers live from ARR's own storage and abstains to
unknown without a player:

```java
/** The contract's provider answer: live read; abstains to unknown without a player. */
public static Optional<Boolean> unlockAnswer(Player player, ResourceLocation id) {
    return player == null
            ? Optional.empty()
            : Optional.of(readLearned(player, id));
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/gate/UnlockGate.java.

### 13. Menu presentation

Providers declare what their ability shows in the menu via
`PresentationProviders.declare(id, provider)`: ordered live fields
(`PresentationField`) plus an optional `Toggle` state:

```java
public record AbilityPresentation(@Nullable Toggle toggle, List<PresentationField> fields) {

    public AbilityPresentation {
        fields = List.copyOf(Objects.requireNonNull(fields, "fields"));
    }
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/AbilityPresentation.java

```java
public record PresentationField(String labelKey, Kind kind, String value, float progress) {

    /** How the menu renders the field. */
    public enum Kind {
        /** {@code label: value} text. */
        TEXT,
        /** A 0..1 progress meter (plus {@code value} when non-blank). */
        PROGRESS
    }
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/PresentationField.java (abridged - the record's compact constructor and `text`/`progress` factories continue in the class)

```java
public static Optional<AbilityPresentation> present(@Nullable Player player,
        ResourceLocation abilityId) {
    PresentationProvider provider = abilityId == null ? null : PROVIDERS.get(abilityId);
    if (provider == null) {
        return Optional.empty();
    }
    AbilityPresentation result = provider.presentFor(player, abilityId);
    if (result == null) {
        // contract violation: no presentation beats a crashing menu
        LOGGER.warn("Presentation provider for {} returned null - treating as no presentation",
                abilityId);
        return Optional.empty();
    }
    return Optional.of(result);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/PresentationProviders.java.

ability-tensura maps mastery and the toggle pair from the same instance ARR
syncs client-side; anything unknowable presents nothing:

```java
public static AbilityPresentation present(@Nullable Player player, ResourceLocation abilityId) {
    if (player == null) {
        return base();
    }
    ManasSkillInstance instance =
            SkillAPI.getSkillsFrom(player).getSkill(abilityId).orElse(null);
    if (instance == null) {
        return base(); // unlearned (the menu filters it) or not one of ours
    }
    return new AbilityPresentation(toggleFor(player, instance), masteryFields(instance));
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/gate/TensuraPresentations.java.

### 14. Menu visibility

Providers declare a listing rule per ability via
`VisibilityHandlers.declare(id, handler)` (the `ALWAYS`/`NEVER` defaults);
undeclared ids stay visible:

```java
@FunctionalInterface
public interface VisibilityHandler {
    boolean visible(@Nullable Player player, ResourceLocation abilityId);
}

/** The always-visible default. */
public static final VisibilityHandler ALWAYS = (player, abilityId) -> true;

/** The never-visible default (provider-bar-exclusive abilities). */
public static final VisibilityHandler NEVER = (player, abilityId) -> false;
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/VisibilityHandlers.java.

ability-iss hides its cast verb from the menu because it exists only on the
provider-owned spellbook bar:

```java
VisibilityHandlers.declare(CAST_ID, VisibilityHandlers.NEVER);
```

Source: ability-iss, src/main/java/org/bitwisemadness/abilityiss/compat/SpellbookBarBridge.java
(`registerHandlers`).

## Dependency coordinates

The reference pattern, verified verbatim against every current consumer's
`build.gradle`:

```groovy
repositories {
    mavenLocal()
    maven {
        name = 'AbilityCorePackages'
        url = uri('https://maven.pkg.github.com/HexaHexes/ability-core')
        credentials {
            username = System.getenv('GITHUB_ACTOR') ?: project.findProperty('gpr.user')
            password = System.getenv('GITHUB_TOKEN') ?: project.findProperty('gpr.key')
        }
    }
    mavenCentral()
}

def abilityCore = 'org.bitwisemadness.abilitycore:ability_core:<version>'
compileOnly abilityCore
testImplementation abilityCore
```

Source: ability-core, docs/api-surface.md (dependency coordinates, verified 2026-11-05).

`compileOnly`, not `implementation`: core ships as its own mod at runtime, so
consumers compile against the artifact but never shade it. Secrets, pins and
the four consumers: [Versioning and Breaking
Changes](Versioning-and-Breaking-Changes) and
[Getting Started](Getting-Started).

## Related

- [Getting Started](Getting-Started) - the wiring steps in order
- [Definitions and Datapack Overrides](Definitions-and-Datapack-Overrides) - the definition record and its data-map overlay
- [Activation Pipeline](Activation-Pipeline) - request, phases, handler contract
- [Resources and Consumption](Resources-and-Consumption) - pairs, strategies, resolvers
- [Cooldowns](Cooldowns) - ownership and reads
- [Targeting and Eligibility](Targeting-and-Eligibility) - the rule contract and the chain
- [Availability and Projections](Availability-and-Projections) - overlay, icons, unlocks, modes, presentation, visibility
- [Sync and Payloads](Sync-and-Payloads) - channel discipline and the lifecycle signal
