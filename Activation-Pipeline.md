# Activation Pipeline
> **Audience:** developer

One server-authoritative path from intent to outcome: a request enters, fixed
phases run, a result comes out. The refusal guarantee is structural - every
`REFUSED_*` outcome means zero consumption and zero execution.

## `ActivationRequest`

Intent only, built server-side (malformed wire input is never built into a
request - `fromWire` returns null instead). The record signature, verbatim:

```java
public record ActivationRequest(
        ResourceLocation abilityId,
        ActivationSource source,
        int slotContext,
        @Nullable String modeContext,
        long clientStamp,
        TargetContext target) {

    public static final int NO_SLOT = -1;
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/ActivationRequest.java

| Component | Meaning |
|---|---|
| `abilityId` | registry id of the ability |
| `source` | where the attempt originated (fail-closed on the wire) |
| `slotContext` | hotbar slot index, or `ActivationRequest.NO_SLOT` (`-1`) |
| `modeContext` | the activating slot's mode, or null; advisory, like the target hint |
| `clientStamp` | advisory client time - diagnostics only, never authority |
| `target` | `TargetContext` hint (default `TargetContext.None`), resolved server-side |

Builders: `of(abilityId, source)`, `withSlot(int)`, `withMode(String)` (blank
throws - omit it for "none"), `withClientStamp(long)`, `withTarget(TargetContext)`.

### Sources

`ActivationSource`: `DIRECT_SLOT`, `SELECTED_SLOT`, `COMBO`, `MENU`,
`NATIVE_ADAPTER`. `fromWire` maps unknown strings to null, so the request layer
refuses instead of guessing - source is part of the policy surface, and
eligibility rules scope themselves by it:

```java
public static ActivationSource fromWire(String raw) {
    if (raw == null) {
        return null;
    }
    return switch (raw.trim().toLowerCase(java.util.Locale.ROOT)) {
        case "direct_slot", "direct" -> DIRECT_SLOT;
        case "selected_slot", "selected" -> SELECTED_SLOT;
        case "combo" -> COMBO;
        case "menu" -> MENU;
        case "native_adapter", "adapter" -> NATIVE_ADAPTER;
        default -> null;
    };
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/ActivationSource.java

### Outcomes and results

`ActivationOutcome`: `ACTED`, `PENDING`, `REFUSED_UNAVAILABLE`,
`REFUSED_RESTRICTED`, `REFUSED_UNAFFORDABLE`, `REFUSED_COOLDOWN`,
`REFUSED_INVALID_TARGET`, `REFUSED_NO_ADAPTER`.

- `ACTED` - the provider executed (or natively started) the ability.
- `PENDING` - the provider's native pipeline owns ongoing execution; core never
  ticks costs itself.
- `isRefusal()` is everything except `ACTED`/`PENDING`; consumers switch over
  the enum exhaustively, with no `default` branch.
- `messageKey()` returns stable translation keys (`ability.refused.cooldown`,
  …) - contract data, not English strings:

```java
public String messageKey() {
    return switch (this) {
        case ACTED -> "ability.activated";
        case PENDING -> "ability.pending";
        case REFUSED_UNAVAILABLE -> "ability.refused.unavailable";
        case REFUSED_RESTRICTED -> "ability.refused.restricted";
        case REFUSED_UNAFFORDABLE -> "ability.refused.unaffordable";
        case REFUSED_COOLDOWN -> "ability.refused.cooldown";
        case REFUSED_INVALID_TARGET -> "ability.refused.invalid_target";
        case REFUSED_NO_ADAPTER -> "ability.refused.no_adapter";
    };
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/ActivationOutcome.java

`ActivationResult(ActivationOutcome outcome, @Nullable String messageKey)` wraps
an outcome; `ACTED` and `PENDING` constants are provided, `refused(outcome)`
and `refused(outcome, messageKey)` build refusals, and `effectiveMessageKey()`
falls back to the outcome's default key.

## Phases

`ActivationPipeline.run(request, player)` executes a fixed order - the enum
ordinal is the contract:

| # | Phase | Built-in? | What happens |
|---|---|---|---|
| 1 | `RESOLVE` | yes | id must exist in the registry, else `REFUSED_UNAVAILABLE` |
| 2 | `ADAPTER` | yes | a declaration (handler + charging model) must exist, else `REFUSED_NO_ADAPTER`; stashed in the context |
| 3 | `ELIGIBILITY` | steps | target validation, then policy rules - see [Targeting and Eligibility](Targeting-and-Eligibility) |
| 4 | `COOLDOWN` | steps | pre-activation cooldown gate - [Cooldowns](Cooldowns) |
| 5 | `RESOURCE` | steps | affordability pre-check; a refusal here means the provider is never invoked and nothing is charged - [Resources and Consumption](Resources-and-Consumption) |
| 6 | `ACTIVATION` | yes | the registered handler runs the provider's native pipeline |
| 7 | `CHARGE` | yes | the single core charge site: `EXTERNAL` abilities only, after ACTED/PENDING, charging each snapshot once in order |

```java
/** Fixed execution order; enum ordinal is the contract. */
public enum PipelinePhase {
    RESOLVE, ADAPTER, ELIGIBILITY, COOLDOWN, RESOURCE, ACTIVATION, CHARGE
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/activation/ActivationPipeline.java

Steps are registered with `pipeline.registerStep(phase, step)`; only
pre-activation phases accept steps (`ACTIVATION` and `CHARGE` throw on
registration). A `Step` returns `Optional.empty()` to continue or a terminal
result that short-circuits the whole pipeline. Steps share one
`ActivationContext`.

The built-in refusal path against the real loaded registry, from core's
GameTests - an unknown id answers `REFUSED_UNAVAILABLE` with no steps run:

```java
@GameTest(template = "empty")
public static void pipeline_refuses_unknown_ability(GameTestHelper helper) throws GameTestAssertException {
    var pipeline = new org.bitwisemadness.abilitycore.activation.ActivationPipeline(
            new org.bitwisemadness.abilitycore.activation.ActivationHandlerRegistry());
    var request = org.bitwisemadness.abilitycore.api.ActivationRequest.of(
            net.minecraft.resources.ResourceLocation.fromNamespaceAndPath("tensura", "definitely_not_registered"),
            org.bitwisemadness.abilitycore.api.ActivationSource.DIRECT_SLOT);
    // player is legitimately absent: no step may execute before the RESOLVE refusal
    var result = pipeline.run(request, null);
    if (result.outcome() != org.bitwisemadness.abilitycore.api.ActivationOutcome.REFUSED_UNAVAILABLE) {
        throw new GameTestAssertException("expected REFUSED_UNAVAILABLE, got " + result.outcome());
    }
    helper.succeed();
}
```

Source: ability-core, src/gametest/java/org/bitwisemadness/abilitycore/gametest/AbilityCoreGameTests.java

Post-activation, the pipeline starts `EXTERNAL` cooldowns (never at initiation)
and charges `EXTERNAL` abilities. Charge failures are logged, never re-run and
never reported as refusals - post-activation state cannot be un-done truthfully.
Handler exceptions are deliberately **not** converted to refusals: callers catch
and log with the ability id.

## Handler obligations

`ActivationHandler` is a `@FunctionalInterface`:

```java
@FunctionalInterface
public interface ActivationHandler {

    ActivationResult activate(ActivationRequest request, ServerPlayer player);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/activation/ActivationHandler.java

- run the provider's **native** validating pipeline - core never re-implements
  upstream validation;
- return a truthful result: a refusal means nothing executed and nothing was
  consumed; `PENDING` means the native pipeline owns ongoing execution;
- do not throw.

Register through `AbilityCore.HANDLERS` (`ActivationHandlerRegistry`): one
declaration per id, `register(id, handler)` defaults to `ChargingModel.NATIVE`,
`register(id, handler, model)` sets it explicitly, duplicates throw
`IllegalStateException`.

### Native handlers - full examples

pseudocore-curios' press: the request's slot names the Curios cell, a missing
cell refuses fail-closed, and the domain's own refusals map onto the outcome
vocabulary - the handler messages nothing itself:

```java
private static ActivationResult press(ActivationRequest request, ServerPlayer player) {
    int slot = request.slotContext();
    if (slot < 0) {
        // The pipeline's press exists only for the curios bar's
        // seeded cells (#72): a request without one refuses
        // fail-closed rather than guessing which core is meant.
        return ActivationResult.refused(ActivationOutcome.REFUSED_UNAVAILABLE);
    }
    if (request.target() instanceof TargetContext.EntityHint hint) {
        return captureAimed(player, slot, hint);
    }
    ReleaseRecallAction.Refusal refusal = ReleaseRecallAction.handleSlot(player, slot);
    if (refusal == null) {
        return ActivationResult.ACTED;
    }
    return ActivationResult.refused(switch (refusal) {
        case COOLDOWN -> ActivationOutcome.REFUSED_COOLDOWN;
        case UNREACHABLE -> ActivationOutcome.REFUSED_INVALID_TARGET;
        case GATED -> ActivationOutcome.REFUSED_RESTRICTED;
        default -> ActivationOutcome.REFUSED_UNAVAILABLE;
    });
}
```

Source: pseudocore-curios, src/main/java/org/bitwisemadness/pseudocore/curios/compat/AbilityCoreBridge.java

ability-iss' cast: the shared slot gate (`requireSlot`, below) runs against
the live book capacity, then casting delegates to ISS's own quick-cast - mana,
cooldowns and refusal messaging stay ISS's pipeline:

```java
private static ActivationResult cast(ActivationRequest request, ServerPlayer player) {
    var book = findBook(player);
    var container = book.isEmpty() ? null : ISpellContainer.get(book);
    var gate = ActivationRequests.requireSlot(request,
            container == null ? 0 : container.getMaxSpellCount());
    if (!gate.isValid()) {
        return gate.refusal();
    }
    if (!Utils.serverSideInitiateQuickCast(player, gate.slot())) {
        // ISS resolves the slot (null/empty/casting) and messages the
        // specific reason itself when it has one; we carry the outcome.
        return ActivationResult.refused(ActivationOutcome.REFUSED_UNAVAILABLE);
    }
    return ActivationResult.ACTED;
}
```

Source: ability-iss, src/main/java/org/bitwisemadness/abilityiss/compat/SpellbookBarBridge.java

ability-tensura's shared activation adds learn-gate and preset parity before
the native entry - unlearned and not-in-preset both refuse `RESTRICTED`, the
same gate the native keybind enforces:

```java
public static ActivationResult activate(ActivationRequest request, ServerPlayer player) {
    ResourceLocation id = request.abilityId();
    Optional<ManasSkillInstance> maybeInstance =
            SkillAPI.getSkillsFrom(player).getSkill(id);
    if (maybeInstance.isEmpty()) {
        // Defense in depth behind the eligibility rule: a direct
        // handler invocation must fail closed, never guess.
        return ActivationResult.refused(ActivationOutcome.REFUSED_RESTRICTED);
    }
    ManasSkillInstance instance = maybeInstance.get();

    int[] slotAndMode = resolvePresetSlot(player, instance);
    if (slotAndMode == null) {
        // Not in the active preset: the native keybind cannot fire
        // either (AbilityHandler interrupts) - same gate, same refusal.
        return ActivationResult.refused(ActivationOutcome.REFUSED_RESTRICTED);
    }
    int slot = slotAndMode[0];
    int mode = slotAndMode[1];
    if (mode < 0 || mode >= instance.getModes()) {
        // The preset holds a mode this skill no longer offers: stale
        // config, fail closed (startHoldSkill would reject it anyway).
        return ActivationResult.refused(ActivationOutcome.REFUSED_UNAVAILABLE);
    }
    if (!SkillAPI.getSkillsFrom(player).startHoldSkill(id, slot, mode)) {
        // Boolean-only domain: no stable codes for the rest (mastery,
        // policy, energy) - the ability-iss precedent carries
        // UNAVAILABLE; core's refusal log records the detail.
        return ActivationResult.refused(ActivationOutcome.REFUSED_UNAVAILABLE);
    }
    return ActivationResult.ACTED;
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/activation/TensuraActivation.java

## Slot gate

Abilities acting on a specific bar cell share one wire-level guard. The
signature and the tagged pair, verbatim - the refusal travels with the
gate instead of forcing callers to re-derive it:

```java
public static SlotGate requireSlot(ActivationRequest request, int slotCount) {
    int slot = request.slotContext();
    if (slot < 0 || slot >= slotCount) {
        // missing context and stale/out-of-range both fail closed with
        // the same outcome (the press handler's NO_SLOT fold)
        return SlotGate.refused(ActivationOutcome.REFUSED_UNAVAILABLE);
    }
    return SlotGate.valid(slot);
}

/**
 * Either the validated slot index ({@link #isValid()}) or the
 * {@link ActivationResult} the handler returns unchanged. One component
 * is always null - the tagged pair keeps the refusal's outcome travelling
 * with the gate instead of forcing callers to re-derive it.
 *
 * @param slot     the validated index when {@code refusal} is null
 * @param refusal  the refusal to return when the gate failed
 */
public record SlotGate(int slot, @Nullable ActivationResult refusal) {

    private static SlotGate valid(int slot) {
        return new SlotGate(slot, null);
    }

    private static SlotGate refused(ActivationOutcome outcome) {
        return new SlotGate(ActivationRequest.NO_SLOT, ActivationResult.refused(outcome));
    }

    /** @return true when {@link #slot()} carries a validated index. */
    public boolean isValid() {
        return refusal == null;
    }
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/ActivationRequests.java

- missing `slotContext` → refuse fail-closed; there is deliberately **no
  "active slot" fallback**;
- out-of-range or stale cell → refuse - pass your **live** slot count, re-read
  per call (the cast handler above passes `container.getMaxSpellCount()`);
- both failures refuse `REFUSED_UNAVAILABLE`; domain refusals (cooldown,
  gating, unreachable) stay in your handler with its own vocabulary;
- usable from `ChargingModel.NATIVE` handlers; carries no upstream-mod types.

## Related

- [Api Surface](Api-Surface) - the handler and registry signatures in context
- [Targeting and Eligibility](Targeting-and-Eligibility) - ELIGIBILITY phase detail
- [Resources and Consumption](Resources-and-Consumption) - RESOURCE and CHARGE phases
- [Cooldowns](Cooldowns) - COOLDOWN phase and the single-start rule
- [Sync and Payloads](Sync-and-Payloads) - how a client intent reaches the pipeline
