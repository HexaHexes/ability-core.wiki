# Availability and Projections
> **Audience:** developer

Everything a consumer renders about an ability without asking a provider class:
the overlay tuple, icons, unlocks, modes, menu presentation. One discipline
holds them all - **never guess**: an absent metric is reported as unknown, and
unknown renders as *nothing to show*, never as a fabricated value.

## Overlay contract (REQ-HOT-08)

The bar renders an ability's cooldown/cost/availability overlay from one
provider-neutral tuple, `AbilityAvailability`, and never from a provider class.
The record and its metric type, verbatim:

```java
public record AbilityAvailability(
        Metric<Double> cooldown,
        Metric<ResourceCost> cost,
        AvailabilityState availability) {

    public AbilityAvailability {
        Objects.requireNonNull(cooldown, "cooldown");
        Objects.requireNonNull(cost, "cost");
        Objects.requireNonNull(availability, "availability");
        cooldown.knownValue().ifPresent(progress -> {
            if (!Double.isFinite(progress) || progress < 0.0 || progress > 1.0) {
                throw new IllegalArgumentException(
                        "cooldown progress must be finite and in [0,1], got " + progress);
            }
        });
    }

    /**
     * The no-metric tuple a synthetic or partial provider returns: every metric
     * unknown, so the overlay renders nothing and never lies (the issue's
     * fail-safe display requirement).
     */
    public static AbilityAvailability allUnknown() {
        return new AbilityAvailability(Metric.unknown(), Metric.unknown(), AvailabilityState.unknown());
    }

    /** @return true only when the provider affirmatively marked it available. */
    public boolean isAvailable() {
        return availability.isAvailable();
    }
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/AbilityAvailability.java

```java
public sealed interface Metric<T> {

    /**
     * The provider exposes this metric with a real, validated value.
     *
     * @param value the metric value; must not be null
     */
    record Known<T>(T value) implements Metric<T> {
        public Known {
            if (value == null) {
                throw new IllegalArgumentException("known metric value must not be null");
            }
        }
    }

    /**
     * The provider does not expose this metric (render no overlay; never a
     * guessed or zeroed value).
     */
    record Unknown<T>() implements Metric<T> {
    }

    /** Marks a metric the provider exposes. */
    static <T> Metric<T> known(T value) {
        return new Known<>(value);
    }

    /** Marks a metric the provider does not expose. */
    static <T> Metric<T> unknown() {
        return new Unknown<>();
    }
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/Metric.java (abridged - `isKnown`/`knownValue` and the interface's closing brace continue in the file)

| Metric | Type | Meaning |
|---|---|---|
| `cooldown` | `Metric<Double>` | cooldown progress `0..1` (0 = ready), or `Metric.unknown()` |
| `cost` | `Metric<ResourceCost>` | declarative resource cost, or `Metric.unknown()` - for multi-cost abilities the provider's single representative entry, or unknown |
| `availability` | `AvailabilityState` | `Available` / `Unavailable(reason)` / `Unknown` |

- **Option-typed, never a wrong value.** A provider that does not expose a
  metric returns `Metric.unknown()` (or `AvailabilityState.Unknown`) and the
  overlay renders *no overlay* for it - never a guessed grey-out or a zeroed
  cooldown. `Metric.known(0.0)` means "ready"; `Metric.unknown()` means "we
  cannot tell" - deliberately distinct. `AbilityAvailability.allUnknown()` is
  the synthetic no-metric tuple.
- **Providers** map their *already-synced* native state into the tuple once, at
  `AvailabilityProvider.availabilityFor(...)`. Read only synced or
  contract-synced values (the client never holds authority); return `unknown`
  for any metric you do not expose.
- **Consumers** look up `AvailabilityProviders.availabilityFor(player, id)`.
  `Optional.empty()` (no provider declared) means render no overlay - never
  crash. A provider returning `null` is logged and degraded to `allUnknown()`.
- **Side discipline**: the tuple is client-renderable but server-authoritative
  in origin; providers must not mutate state or derive authority the client was
  not given.

Declaration: `AvailabilityProviders.declare(...)` per ability - extension
point 5. `Affordability.toAvailability()` maps a resource verdict into the
availability slot (`SUFFICIENT` → available, `INSUFFICIENT` → unavailable with
reason `insufficient_<resourceId>`, `UNKNOWN` → unknown).

### Overlay providers - full examples

ability-iss projects the cast verb with both metrics honestly unknown - ISS
cooldowns are per-spell, so an ability-global number would be a lie:

```java
private static AbilityAvailability availability(Player player, ResourceLocation id) {
    boolean castable = player != null && hasCastableBook(player);
    return new AbilityAvailability(
            Metric.unknown(),
            Metric.unknown(),
            castable ? AvailabilityState.available()
                    : AvailabilityState.unavailable("no spellbook"));
}
```

Source: ability-iss, src/main/java/org/bitwisemadness/abilityiss/compat/SpellbookBarBridge.java

pseudocore-curios projects the shared throttle it also gates with, and degrades
to unknown off-server rather than drawing "ready" mid-cooldown:

```java
private static AbilityAvailability pressAvailability(Player player, ResourceLocation id) {
    Metric<Double> cooldown = player instanceof ServerPlayer serverPlayer
            ? Metric.known((double) ReleaseRecallAction.cooldownProgress(serverPlayer))
            : Metric.unknown();
    boolean hasCore = hasActiveCore(player);
    return new AbilityAvailability(
            cooldown,
            Metric.unknown(),
            hasCore ? AvailabilityState.available()
                    : AvailabilityState.unavailable("no active core"));
}
```

Source: pseudocore-curios, src/main/java/org/bitwisemadness/pseudocore/curios/compat/AbilityCoreBridge.java

The consumer read is one call per rendered slot - `Optional.empty()` renders
no overlay and never crashes:

```java
id -> AvailabilityProviders.availabilityFor(mc.player, id),
```

Source: ability-hotbar, src/main/java/org/bitwisemadness/abilityhotbar/client/AbilityBarLayer.java
(the slot-render mapping passed into the overlay renderer)

## Icon projection (core#62)

`AbilityDefinition.iconId` is static per definition - one texture for every
player. A provider whose icon varies with *player* state projects it through
`IconProviders`: `declare(id, provider)` / `iconFor(player, id)` / `has` /
`remove`, one provider per id (duplicates fail loudly).

Resolution order - deterministic, never null, never throws:

1. a provider is present and returns a value → that value;
2. else the definition's static `icon`;
3. else the consumer's own placeholder.

Client render-time and client-state only: `iconFor` reads already-synced state;
declaring a provider never triggers or requires a server sync. Icons are
display-only - no payload, no server trust. A provider that throws or returns
null is caught, logged **once per ability** (render time calls it every frame),
and resolution continues at step 2.

The provider boundary and the query, verbatim:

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

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/IconProvider.java

```java
/**
 * Projects one ability's icon for one player, or empty when no provider
 * is declared (or the provider failed) - the caller falls to the
 * definition's static icon next. Never throws.
 *
 * @param player    the player to project (nullable for tests)
 * @param abilityId the ability to project
 * @return the provider's icon, or empty to fall down the resolution order
 */
public static Optional<ResourceLocation> iconFor(@Nullable Player player, ResourceLocation abilityId) {
    IconProvider provider = abilityId == null ? null : PROVIDERS.get(abilityId);
    if (provider == null) {
        return Optional.empty();
    }
    ResourceLocation icon;
    try {
        icon = provider.iconFor(player, abilityId);
    } catch (Exception e) {
        logFailureOnce(abilityId, "threw", e);
        return Optional.empty();
    }
    if (icon == null) {
        logFailureOnce(abilityId, "returned null", null);
        return Optional.empty();
    }
    return Optional.of(icon);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/IconProviders.java

Core's fixture pins the consumer chain exactly as documented - provider, then
the definition's static icon, then the placeholder:

```java
/**
 * The consumer contract exactly as docs/api-surface.md documents it:
 * provider -> the definition's static icon -> this caller's placeholder.
 */
private static ResourceLocation resolveAsConsumer(
        net.minecraft.world.entity.player.Player player, ResourceLocation id, ResourceLocation placeholder) {
    ResourceLocation icon = IconProviders.iconFor(player, id).orElse(null);
    if (icon == null) {
        icon = AbilityDiscovery.get(id).map(AbilityDefinition::iconId).orElse(null);
    }
    if (icon == null) {
        icon = placeholder;
    }
    return icon;
}
```

Source: ability-core, src/test/java/org/bitwisemadness/abilitycore/api/IconProvidersTest.java

## Unlock contract (issues #116/#117)

"Does this player have this ability?" is a provider-declared, option-typed
query - the `AvailabilityProviders` mirror with a boolean answer:

| Piece | Shape |
|---|---|
| Declaration | `AbilityUnlocks.declare(abilityId, provider)` at mod setup - exactly one provider per id, duplicates fail loudly |
| Query | `AbilityUnlocks.isLearned(player, abilityId)` → `Optional<Boolean>`: `true` learned, `false` not, **empty = unknown** (undeclared id, abstaining provider, or a null-returning violation - logged once) |
| Provider | `UnlockProvider.learnedFor(player, id)` - upstream types live inside implementations only; no signature names another mod |

The provider interface, verbatim:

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

**Unknown stays unknown**: consumers render and validate `empty` as unknown,
never a guessed boolean. Providers answer *live* (the query never caches), act
on their upstream's own learn/unlock events as the side-effect half, and
reconcile at login so event-less mutation paths (commands, datapack resets) are
corrected. Core stores the provider function, never learned state - no payload
in v1: upstream learned state is client-readable today, so a provider that
cannot answer client-side abstains to unknown rather than core syncing a second
copy.

**Scope**: learned/unlearned only; the locked-list read is deferred until its
semantics are pinned.

### Unlock providers and readers - examples

ability-tensura's provider answers live from ARR's own storage and abstains to
unknown without a player; every cataloged id is declared, so downstream never
sees unknown for them:

```java
/** The contract's provider answer: live read; abstains to unknown without a player. */
public static Optional<Boolean> unlockAnswer(Player player, ResourceLocation id) {
    return player == null
            ? Optional.empty()
            : Optional.of(readLearned(player, id));
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/gate/UnlockGate.java

The consumer side never guesses. The hotbar's shared mapping treats only an
explicit `false` as blocking - unknown passes through:

```java
/**
 * @param learned core's answer for one ability (empty = unknown)
 * @return true only when core explicitly answered {@code false}
 */
public static boolean provenUnlearned(Optional<Boolean> learned) {
    return learned.isPresent() && !learned.get();
}
```

Source: ability-hotbar, src/main/java/org/bitwisemadness/abilityhotbar/UnlockRule.java

The assignment server handler applies that rule - a proven-unlearned ability
never lands in a slot (crafted payloads included), and a rejection echoes the
authoritative snapshot:

```java
public static void handle(AssignAbilityPayload payload, IPayloadContext context) {
    context.enqueueWork(() -> {
        if (context.player() instanceof ServerPlayer player) {
            BarState current = player.getData(BarStateAttachments.BAR_STATE);
            ResourceLocation abilityId = ResourceLocation.tryParse(payload.abilityId());
            Optional<BarState> next = abilityId == null
                    || !UnlockRule.provenUnlearned(
                            AbilityUnlocks.isLearned(player, abilityId))
                            ? BarAssignments.assign(current, payload.barId(),
                                    payload.slot(), payload.abilityId())
                            : Optional.empty();
            next.ifPresentOrElse(
                    applied -> BarStateSync.acceptAssignment(player, applied),
                    () -> BarStateSync.sendSnapshot(player));
        }
    });
}
```

Source: ability-hotbar, src/main/java/org/bitwisemadness/abilityhotbar/network/AssignAbilityPayload.java

The provider also owns the side-effect half - ability-tensura sweeps stale
assignments at login so event-less mutation paths (commands, datapack resets)
cannot leave the two sides disagreeing:

```java
public static void reconcile(ServerPlayer player) {
    if (ModList.get() == null || !ModList.get().isLoaded("tensura")
            || !ModList.get().isLoaded("ability_hotbar")) {
        return;
    }
    HotbarHygiene.apply(player, id -> TRACKED.contains(id) && !isLearned(player, id));
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/gate/UnlockGate.java

## Ability modes (issue #113)

Three layers own three different mode facts: the provider owns the
authoritative live mode (transitions, learned sets, effects), the consumer owns
the per-slot mode *setting* and keybind UX, and core owns the provider-neutral
contract - declaration, projection, request/intent shapes.

- **Declaration**: `AbilityModes.declare(abilityId, List<Mode>)` at setup - `Mode(id, nameKey)`, ordered, first = default, one declaration per id. The record, verbatim:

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
- **Live state**: `ModeOwners.declareNative(id[, projection])` read through
  `ModeContract.currentMode(player, id)` - core stores the function, never the
  state; undeclared or projection-less abilities answer empty (unknown, never a
  guessed mode).
- **Activation context**: `ActivationRequest.modeContext()` - advisory, like
  the target hint - travels on the wire as `ActivateAbilityPayload`'s mode field
  (channel version 3). Providers validate it against their own declared modes.
- **Mode-change intent**: `ModeChangeRequest(abilityId, slotContext[, barId])` routed
  through `ModeChangeHandlers.run(...)` - a mode change never charges, cools
  down or casts, and an unclaimed id refuses `REFUSED_NO_ADAPTER`. Core routes,
  consumers send, and the sender applies its state update only on ACTED. The
  optional `barId` names the hotbar bar the cycling slot lives on (the menu's
  row pill sends its tab's bar); **null = the player's active bar**, the mode
  keybind's own target, and the shape every pre-bar producer keeps.
- **Client sync**: declarations run at mod construction on both sides, so client
  reads need no payload; core sends no game data today and no dedicated modes
  payload exists by design.

### Modes - full examples

ability-tensura derives the vocabulary from ARR's own per-skill mode ids - the
declaring provider owns the name keys, and a modeless skill declares nothing:

```java
public static List<AbilityModes.Mode> vocabularyFor(ResourceLocation id, ManasSkill skill) {
    if (!(skill instanceof TensuraSkill tensuraSkill)) {
        return List.of();
    }
    ManasSkillInstance probe = skill.createDefaultInstance();
    int count = probe.getModes();
    if (count <= 1) {
        return List.of();
    }
    List<AbilityModes.Mode> modes = new ArrayList<>(count);
    Set<String> seen = new HashSet<>(count);
    for (int i = 0; i < count; i++) {
        String modeId = tensuraSkill.getModeId(probe, i);
        if (modeId == null || modeId.isBlank() || !seen.add(modeId)) {
            LOGGER.warn("Tensura mode vocabulary for {} skipped: mode id '{}' at index {}",
                    id, modeId, i);
            return List.of();
        }
        modes.add(new AbilityModes.Mode(modeId, id.getPath() + "_" + modeId));
    }
    return modes;
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/activation/TensuraActivation.java

The consumer cycle: the hotbar routes the intent through
`ModeChangeHandlers.run`, reads the provider's new live mode through
`ModeContract.currentMode`, and reflects it into the slot only on ACTED:

```java
var result = ModeChangeHandlers.run(
        new ModeChangeRequest(assignment.abilityId(),
                payload.slot(), payload.barId()), player);
if (result.outcome() != ActivationOutcome.ACTED) {
    BarStateSync.sendSnapshot(player);
    return;
}
BarState next = ModeContract.currentMode(player, assignment.abilityId())
        .map(mode -> current.withSlotMode(
                payload.barId(), payload.slot(), mode))
        .orElse(current);
BarStateSync.acceptAssignment(player, next);
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/network/CycleModePayload.java` - the payload carries the bar and the slot (the menu edits a bar that may not be the active one), and the cycle resolves against that bar

The client's stored setting is validated against the declared list before it is
sent - a stale mode falls back to the first declared mode, and a modeless
ability gets no context at all:

```java
@Nullable
private static String resolvedMode(SlotAssignment assignment, ResourceLocation abilityId) {
    String stored = assignment.mode();
    if (stored == null) {
        return null;
    }
    Optional<List<AbilityModes.Mode>> declared = AbilityModes.get(abilityId);
    if (declared.isEmpty() || declared.get().isEmpty()) {
        return null;
    }
    List<AbilityModes.Mode> modes = declared.get();
    for (AbilityModes.Mode mode : modes) {
        if (mode.id().equals(stored)) {
            return stored;
        }
    }
    return modes.get(0).id();
}
```

Source: ability-hotbar, src/main/java/org/bitwisemadness/abilityhotbar/state/ActivationResolver.java

## Menu presentation (core#122)

- `PresentationProviders.declare(id, provider)` - exactly one provider per
  ability; `present(player, id)` answers an `AbilityPresentation` or **empty**
  ("render the base row unchanged"). Undeclared ids and null-degrading providers
  never guess and never crash. The shapes, verbatim:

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
/** A progress field: label plus 0..1 fraction plus optional value text. */
public static PresentationField progress(String labelKey, float fraction, String valueText) {
    return new PresentationField(labelKey, Kind.PROGRESS, valueText, fraction);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/PresentationField.java

- Fields: ordered `PresentationField(labelKey, Kind, value, progress)` with
  `Kind { TEXT, PROGRESS }` - provider-owned label keys, display-only values,
  progress validated to 0..1; declaration order is presentation order.
- `Toggle(enabled)` present = the ability is togglable; the consumer's
  Enable/Disable control executes through the **existing activation pipeline**
  (`ActivateAbilityPayload`, `source = menu`, `NO_SLOT`) - no new intent type,
  every gate stays the authority.
- Stats and description: `AbilityDefinition.stats` is the ordered menu list
  (labels are provider-owned translation keys, values are literal display text
  and never parsed into anything authoritative); `description()` reads the
  formal `data.description` slot - there is deliberately no second source.
  Full detail: [Definitions and Datapack Overrides](Definitions-and-Datapack-Overrides).

### Presentation - examples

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

/** The toggle half: null when the skill cannot be toggled (never "off"). */
@Nullable
static Toggle toggleFor(Player player, ManasSkillInstance instance) {
    return instance.canBeToggled(player) ? new Toggle(instance.isToggled()) : null;
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/gate/TensuraPresentations.java

The consumer read is one call per rendered row - empty keeps the base row:

```java
private Optional<AbilityPresentation> presentationOf(ResourceLocation id) {
    return PresentationProviders.present(this.minecraft.player, id);
}
```

Source: ability-hotbar, src/main/java/org/bitwisemadness/abilityhotbar/client/AbilityMenuScreen.java

## Menu visibility (issue #124)

The menu's listing rule per ability (`VisibilityHandlers`), declared at mod
construction on **both sides** (ADR-003 same-construction: the client menu
reads it, so no payload exists). The handler shape and defaults, verbatim:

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

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/VisibilityHandlers.java

- **Two defaults ship**: `ALWAYS` and `NEVER` - `NEVER` is for abilities
  exclusive to a provider-owned bar (iss `cast`, curios `press`).
- **Undeclared ids stay visible** (never-guess, the #116/#117 reading):
  hiding would punish providers that have not adopted the contract.
- **Visibility hides; unlock greys**: a visible ability the player is
  provably unlearned for wears the unavailable tint (hotbar#135/#137) -
  two states, two mechanics, never conflated.
- `visible(player, id)` tolerates a null player (handlers must too); a
  null id is malformed input and answers "nothing to list"; duplicate
  declarations fail loudly like every other owner here.

### Visibility - examples

ability-iss hides the cast verb from the menu because it exists only on the
spellbook bar it is scoped to:

```java
VisibilityHandlers.declare(CAST_ID, VisibilityHandlers.NEVER);
```

Source: ability-iss, src/main/java/org/bitwisemadness/abilityiss/compat/SpellbookBarBridge.java

ability-tensura's rule ties listing to its own unlock state - an art lists
only when unlocked, and unknown never hides:

```java
/**
 * Tensura's menu visibility rule (core#124): an art lists only when
 * the player has unlocked it - the same live read the eligibility
 * gate, the menu dim and the assignment validation use (one
 * possession question, one answer). Unknown (no player) stays
 * visible: unknown never hides (hotbar#153's never-guess).
 */
public static boolean menuVisible(Player player, ResourceLocation id) {
    return AbilityUnlocks.isLearned(player, id).orElse(Boolean.TRUE);
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/gate/UnlockGate.java

The consumer applies the rule to the whole pool, so rows and the category/tag
chips can never disagree about what exists:

```java
public static Map<ResourceLocation, AbilityDefinition> visiblePool(
        Map<ResourceLocation, AbilityDefinition> entries, @Nullable Player player) {
    Map<ResourceLocation, AbilityDefinition> out = new LinkedHashMap<>(entries.size());
    entries.forEach((id, definition) -> {
        if (VisibilityHandlers.visible(player, id)) {
            out.put(id, definition);
        }
    });
    return out;
}
```

Source: ability-hotbar, src/main/java/org/bitwisemadness/abilityhotbar/client/MenuQuery.java

## Related

- [Api Surface](Api-Surface) - every projection signature in context
- [Sync and Payloads](Sync-and-Payloads) - why declarations need no payload and how state reaches the client
- [Cooldowns](Cooldowns) - what the cooldown metric reads
- [Resources and Consumption](Resources-and-Consumption) - what the cost metric reads
- [Targeting and Eligibility](Targeting-and-Eligibility) - refusals that surface as unavailable
