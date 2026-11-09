# Cooldowns
> **Audience:** developer

Exactly one cooldown owner per ability, declared once. Dual or malformed
declarations fail loudly at declaration time - the dual-owner state is
unconstructible. Canonical source: [docs/api-surface.md](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md)
(cooldown contract, REQ-CORE-05) and ADR-002.

## Ownership

Declare through `CooldownOwners` (stable `api` package):

| Owner | Declared by | Checked by | Reaching the client |
|---|---|---|---|
| `NATIVE` (default) | `declareNative(id)` (+ optional `NativeProjection`) | the provider's own pipeline | the provider's **own** sync; core sends nothing |
| `EXTERNAL` (the default fixed-cooldown handler for a whole ability) | `declareExternal(id, ticks[, tracker])` | `ExternalCooldownStep`, pre-activation (`REFUSED_COOLDOWN`), start post-activation | a consumer snapshot payload (ADR-003) or the overlay tuple - still no core packet |
| `HANDLER` | `declareHandler(id, handler)` | `ExternalCooldownStep` through the `CooldownHandler`, asked with the **whole request** (slot/mode context); **core never starts it** | the provider's own sync, like `NATIVE` (core sends nothing) |

Declaration rules enforced in the constructors:

- `EXTERNAL` requires a positive duration and a tracker; it forbids a projection
  (core's tracker is the answer source).
- `NATIVE` forbids a core tracker (the provider owns its state); a projection is
  optional and is a function, not state.
- `HANDLER` requires a handler and forbids a tracker, projection or duration - the handler answers alone.
- A second declaration for one id throws `IllegalStateException`.

### Declarations in real addons

pseudocore-curios' press moves to core's default fixed handler - one
in-memory window shared by the pipeline, the hotkey, the air click and the
clear gesture, and the non-pipeline triggers start the same window through the
tracker:

```java
static Refusal checkCooldown(ServerPlayer player) {
    var tracker = CooldownOwners.trackerFor(AbilityCoreBridge.PRESS_ID)
            .orElseThrow(() -> new IllegalStateException(
                    "press cooldown must be declared - core's default fixed handler"));
    if (tracker.remainingTicks(AbilityCoreBridge.PRESS_ID, player) > 0L) {
        return Refusal.COOLDOWN;
    }
    tracker.start(AbilityCoreBridge.PRESS_ID, player, COOLDOWN_TICKS);
    return null;
}
```

Source: pseudocore-curios, src/main/java/org/bitwisemadness/pseudocore/curios/hotkey/ReleaseRecallAction.java

ability-iss' cast defers to each spell's own window through the request-aware
handler - the request's cell names the spell, so ISS's per-spell state gates
and never an ability-global guess:

```java
// Cooldown defers to each spell's own window (core's HANDLER
// contract, alpha.45): the request's cell names the spell, so
// ISS's per-spell state gates - never an ability-global guess.
CooldownOwners.declareHandler(CAST_ID, SpellbookBarBridge::cooldownRemaining);
```

Source: ability-iss, src/main/java/org/bitwisemadness/abilityiss/compat/SpellbookBarBridge.java
(`registerHandlers`, common setup).

```java
/**
 * The per-spell cooldown gate (core's HANDLER contract, alpha.45): the
 * request's cell names the spell, so the answer is that spell's own
 * remaining from ISS's server-side window - the same store the native
 * cast gate reads. No book, no cell, or an unreadable capability
 * answers 0 (not cooling): the cast's own slot/spell gates refuse
 * those cases with their outcomes, never a fabricated cooldown.
 */
private static long cooldownRemaining(ActivationRequest request, ServerPlayer player) {
    var book = findBook(player);
    var container = book.isEmpty() ? null : ISpellContainer.get(book);
    int slot = request.slotContext();
    if (!isSpellCell(container, slot)) {
        return 0L;
    }
    MagicData magicData = MagicData.getPlayerMagicData(player);
    PlayerCooldowns cooldowns = magicData == null ? null : magicData.getPlayerCooldowns();
    if (cooldowns == null) {
        return 0L;
    }
    SpellData data = container.getSpellAtIndex(slot);
    CooldownInstance entry = cooldowns.getSpellCooldowns().get(data.getSpell().getSpellId());
    return entry == null ? 0L : entry.getCooldownRemaining();
}
```

Source: ability-iss, src/main/java/org/bitwisemadness/abilityiss/compat/SpellbookBarBridge.java

ability-tensura resolves the same way for ARR's per-skill, per-mode window -
the same preset slot the activation uses, so core's gate and the handler can
never disagree:

```java
public static long cooldownRemaining(ActivationRequest request, ServerPlayer player) {
    Optional<ManasSkillInstance> maybeInstance =
            SkillAPI.getSkillsFrom(player).getSkill(request.abilityId());
    if (maybeInstance.isEmpty()) {
        return 0L;
    }
    ManasSkillInstance instance = maybeInstance.get();
    int[] slotAndMode = resolvePresetSlot(player, instance);
    if (slotAndMode == null) {
        return 0L;
    }
    int mode = slotAndMode[1];
    if (mode < 0 || mode >= instance.getModes()) {
        return 0L;
    }
    if (instance.onCoolDown(mode)
            && !instance.canIgnoreCoolDown(player, mode)) {
        // ARR's boolean is the verdict; the floor of 1 keeps an
        // inconsistent tick read from waving a cooling skill through.
        return Math.max(1L, instance.getCoolDown(mode));
    }
    return 0L;
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/activation/TensuraActivation.java

The exclusivity rules are enforced in the constructors - a dual declaration is
unconstructible, and core's fixture pins the failure:

```java
@Test
void ownershipIsExclusiveAndFailClosed() {
    CooldownOwners.declareNative(NATIVE);
    CooldownOwners.declareExternal(COOLED, 100L, stubTracker()); // ensure present for the conflict case
    assertThrows(IllegalStateException.class,
            () -> CooldownOwners.declareExternal(NATIVE, 100L, stubTracker()),
            "dual-owner declaration must fail");
    assertThrows(IllegalStateException.class,
            () -> CooldownOwners.declareNative(COOLED));
    assertEquals(CooldownOwners.Owner.NATIVE, CooldownOwners.ownerOf(NATIVE));

    assertThrows(IllegalArgumentException.class,
            () -> CooldownOwners.declareExternal(COOLED, 0L, stubTracker()),
            "EXTERNAL requires a positive duration");
    assertThrows(IllegalArgumentException.class,
            () -> CooldownOwners.declareExternal(COOLED, -5L, stubTracker()));
    assertThrows(IllegalArgumentException.class,
            () -> CooldownOwners.declareExternal(COOLED, 100L, null),
            "EXTERNAL requires a tracker");
    // fail-closed default for undeclared ids
    assertEquals(CooldownOwners.Owner.NATIVE, CooldownOwners.ownerOf(UNKNOWN));
}
```

Source: ability-core, src/test/java/org/bitwisemadness/abilitycore/activation/ExternalCooldownTest.java

`ownerOf(id)` fail-closes to `NATIVE` for undeclared ids (gates refuse first).

## Reads

Go through `CooldownContract` - never through a provider class. The two reads,
verbatim:

```java
public static Optional<Duration> remaining(ResourceLocation abilityId, @Nullable ServerPlayer player) {
    if (abilityId == null) {
        return Optional.empty();
    }
    Optional<CooldownTracker> tracker = CooldownOwners.trackerFor(abilityId);
    if (tracker.isPresent()) {
        return Optional.of(toDuration(tracker.get().remainingTicks(abilityId, player)));
    }
    CooldownOwners.NativeProjection projection = CooldownOwners.projectionFor(abilityId);
    if (projection == null) {
        return Optional.empty();
    }
    return Optional.of(toDuration(projection.remainingTicks(abilityId, player)));
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/CooldownContract.java

```java
public static boolean isOnCooldown(ResourceLocation abilityId, @Nullable ServerPlayer player) {
    return remaining(abilityId, player).filter(remaining -> !remaining.isZero()).isPresent();
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/CooldownContract.java

- `remaining(abilityId, player)` → `Optional<Duration>`; one tick is 50 ms.
- `isOnCooldown(abilityId, player)` → true only while an affirmative answer says
  the ability is cooling; **unknown is never a cooldown claim**.

| Owner | Answer |
|---|---|
| `EXTERNAL` | the declared tracker - the same store the pipeline gate reads, so gate and query can never disagree |
| `NATIVE` with projection | the provider's own remaining *exactly* - core stores the function, never the state (nothing to re-sync) |
| `NATIVE` without projection | unknown (`Optional.empty()`): never a guessed "ready", never a claimed cooldown |
| `HANDLER` | unknown here too - the answer depends on the request; ask `CooldownOwners.handlerFor(id)` with the request instead |

The tracker-backed read is what makes the bar and the hotkey agree:
pseudocore-curios' overlay progress reads core's own store, read-only:

```java
/**
 * The shared throttle as the ability bar's overlay progress (#69):
 * 0.0 ready, 1.0 just pressed - read-only, never arms or moves the
 * window. Core's availability contract renders this exact number off
 * core's own store, so the bar can never disagree with the hotkey's
 * own cooldown.
 */
public static float cooldownProgress(ServerPlayer player) {
    return CooldownContract.remaining(AbilityCoreBridge.PRESS_ID, player)
            .map(duration -> (float) duration.toMillis()
```

Source: pseudocore-curios, src/main/java/org/bitwisemadness/pseudocore/curios/hotkey/ReleaseRecallAction.java
(the method continues mapping the duration onto the 0..1 progress range)

## Start sites

- The contract has **no public `start`**. Core's single start site is the
  pipeline's post-activation `ExternalCooldownStep.startExternalCooldown` - never at initiation (ISS starts cooldowns inside `castSpell`):

```java
public static void startExternalCooldown(ActivationRequest request, ServerPlayer player) {
    if (CooldownOwners.ownerOf(request.abilityId()) != CooldownOwners.Owner.EXTERNAL) {
        return;
    }
    var tracker = CooldownOwners.trackerFor(request.abilityId()).orElse(null);
    if (tracker == null) {
        LOGGER.error("EXTERNAL cooldown for {} cannot start - no tracker", request.abilityId());
        return;
    }
    long duration = CooldownOwners.declaredDurationTicks(request.abilityId());
    try {
        tracker.start(request.abilityId(), player, duration);
    } catch (RuntimeException e) {
        LOGGER.error("Cooldown start failed for {} after successful activation", request.abilityId(), e);
    }
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/activation/ExternalCooldownStep.java

- `HANDLER` cooldowns never start in core at all: the domain starts them at its
  native moment (the single-start rule extends to the handler).
- A second start site would break native start timing (AC2/AC4).

Core's fixture pins both halves of the timing: start happens post-activation
with the declared duration, and the contract read answers from the same store
the gate reads:

```java
@Test
void externalCooldownStartsOnlyAfterSuccessfulActivation() {
    CooldownOwners.declareExternal(COOLED, 100L, stubTracker());
    handlers.register(COOLED, (req, player) -> {
        trace.add("activate");
        return ActivationResult.ACTED;
    });

    assertTrue(startedDurations.isEmpty(), "no cooldown before any activation");
    var first = pipeline.run(request(COOLED), null);
    assertEquals(ActivationOutcome.ACTED, first.outcome());
    assertEquals(List.of(100L), startedDurations, "start happens post-activation with the declared duration");
    // core#16: the contract reads the same tracker the gate reads
    assertEquals(Optional.of(Duration.ofMillis(100L * 50L)),
            CooldownContract.remaining(COOLED, null));
}
```

Source: ability-core, src/test/java/org/bitwisemadness/abilitycore/activation/ExternalCooldownTest.java

## Packets and persistence

- **No duplicate packets**: core's compiled payload inventory is serverbound
  intent only, pinned mechanically by `SyncContractTest`
  (`corePayloadInventoryIsServerboundIntentOnly`) and inventoried in
  [Sync and Payloads](Sync-and-Payloads). Client cooldown rendering reads the
  overlay tuple, never this facade.
- **Persistence** (core#16): core-owned `EXTERNAL` cooldowns are **not
  persisted** - the built-in store recomputes from runtime state and clears on
  restart (recorded in `CooldownTracker`'s javadoc). Tying them to persisted
  resource state, if ever required, is filed as its own issue.

The COOLDOWN-phase wiring is GameTest-verified against the loaded registry: an
`EXTERNAL`-cooldown ability with a permanently-cooling stub tracker is refused
pre-activation on the canonical pipeline:

```java
AbilityCore.HANDLERS.register(cooldownId, (req, player) ->
        org.bitwisemadness.abilitycore.api.ActivationResult.ACTED);
org.bitwisemadness.abilitycore.api.CooldownOwners.declareExternal(cooldownId, 100L,
        new org.bitwisemadness.abilitycore.api.CooldownTracker() {
            @Override
            public long remainingTicks(net.minecraft.resources.ResourceLocation abilityId,
                    net.minecraft.server.level.ServerPlayer player) {
                return 999L; // permanently cooling for this test
            }

            @Override
            public void start(net.minecraft.resources.ResourceLocation abilityId,
                    net.minecraft.server.level.ServerPlayer player, long durationTicks) {
                // no-op: nothing activates in this test
            }
        });
var result = AbilityCore.PIPELINE.run(
        org.bitwisemadness.abilitycore.api.ActivationRequest.of(cooldownId,
                org.bitwisemadness.abilitycore.api.ActivationSource.DIRECT_SLOT), null);
if (result.outcome() != org.bitwisemadness.abilitycore.api.ActivationOutcome.REFUSED_COOLDOWN) {
    throw new GameTestAssertException("expected REFUSED_COOLDOWN, got " + result.outcome());
}
```

Source: ability-core, src/gametest/java/org/bitwisemadness/abilitycore/gametest/AbilityCoreGameTests.java
(`external_cooldown_gate_is_registered`)

## Related

- [Activation Pipeline](Activation-Pipeline) - where the COOLDOWN phase sits
- [Availability and Projections](Availability-and-Projections) - how remaining cooldown reaches the bar
- [Sync and Payloads](Sync-and-Payloads) - why no cooldown packet exists
