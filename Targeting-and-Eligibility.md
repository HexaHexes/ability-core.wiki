# Targeting and Eligibility
> **Audience:** developer

The ELIGIBILITY phase: what an attempt points at, and whether policy allows it
at all. Both halves run before cooldown, resources, the handler and any charge.

## `TargetContext` - what the attempt points at

A sealed interface of wire-safe **hints** the client proposes; the server
resolves them before any provider sees them - clients never carry authority.
The kinds, verbatim:

```java
public sealed interface TargetContext {

    /** No targeting intent (default for non-directional activations). */
    record None() implements TargetContext {
    }

    /** Self-targeted activation. */
    record Self() implements TargetContext {
    }

    /**
     * Entity hint resolved server-side against the player's own level;
     * an unresolvable id is refused, never ignored.
     */
    record EntityHint(UUID entityId) implements TargetContext {
        public EntityHint {
            if (entityId == null) {
                throw new IllegalArgumentException("entityId must not be null");
            }
        }
    }

    /** Block position hint; must be in a loaded chunk when resolved. */
    record BlockHint(BlockPos pos) implements TargetContext {
        public BlockHint {
            if (pos == null) {
                throw new IllegalArgumentException("pos must not be null");
            }
        }
    }

    /** Area centered on a position with a positive, finite radius. */
    record AreaHint(BlockPos center, double radius) implements TargetContext {
        public AreaHint {
            if (center == null) {
                throw new IllegalArgumentException("center must not be null");
            }
            if (!Double.isFinite(radius) || radius <= 0) {
                throw new IllegalArgumentException("radius must be finite and > 0, got " + radius);
            }
        }
    }

    enum Kind {
        NONE, SELF, ENTITY, BLOCK, AREA
    }
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/TargetContext.java (abridged - the file javadoc, kindOf() and the wire-parse helpers sit outside this region)

| Kind | Shape | Notes |
|---|---|---|
| `None` | `record None()` | no targeting intent; the default for non-directional activations |
| `Self` | `record Self()` | self-targeted |
| `EntityHint` | `record EntityHint(UUID entityId)` | resolved server-side against the player's own level; an unresolvable id is refused, never ignored |
| `BlockHint` | `record BlockHint(BlockPos pos)` | must be in a loaded chunk when resolved |
| `AreaHint` | `record AreaHint(BlockPos center, double radius)` | positive, finite radius enforced by the constructor |

`kindOf()` maps to `Kind { NONE, SELF, ENTITY, BLOCK, AREA }`; null reads as
`NONE` via `kindOfNullable`.

**Fail-closed parsing**: `TargetContext.fromWire(kind, params)` accepts
`entity=[uuid]`, `block=[x,y,z]`, `area=[x,y,z,radius]`; unknown kinds or
malformed values return `Optional.empty()` - the request layer then refuses
rather than activating on a guess. A declared-but-unparseable hint on
`ActivateAbilityPayload` builds **no request at all** (never a default target).

```java
static Optional<TargetContext> fromWire(String kind, Map<String, String> params) {
    if (kind == null) {
        return Optional.empty();
    }
    Map<String, String> p = params == null ? Map.of() : params;
    try {
        return switch (kind.trim().toLowerCase(java.util.Locale.ROOT)) {
            case "none" -> Optional.of(new None());
            case "self" -> Optional.of(new Self());
            case "entity" -> Optional.of(new EntityHint(UUID.fromString(required(p, "entity"))));
            case "block" -> Optional.of(new BlockHint(parsePos(p)));
            case "area" -> Optional.of(new AreaHint(parsePos(p),
                    Double.parseDouble(required(p, "radius"))));
            default -> Optional.empty();
        };
    } catch (RuntimeException e) {
        return Optional.empty();
    }
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/TargetContext.java

The client half of the same discipline. The hotbar attaches an entity hint
only for a definition tagged `targeted` and only when the crosshair resolves -
an unknown definition never hints:

```java
/**
 * Resolves the hint for an activation of the given ability against the
 * live crosshair. The crosshair read is a plain field access, so the
 * decision itself stays in the pure {@link #hintFor} half.
 *
 * @param abilityId the ability being activated
 * @return the aimed entity's id when the ability is tagged
 *         {@value #TARGETED_TAG} and the crosshair is on an entity;
 *         otherwise null (no hint is attached)
 */
public static @Nullable UUID forActivation(ResourceLocation abilityId) {
    var definition = AbilityDiscovery.get(abilityId).orElse(null);
    return hintFor(definition, crosshairEntity());
}

/**
 * The pure half of the decision, fixture-tested: the aim rides along only
 * for a tagged definition, and only when there is an aim at all.
 *
 * @param definition  the ability's definition, or null when unknown
 * @param aimedEntity the entity under the crosshair, or null
 * @return the hint to attach, or null for none
 */
static @Nullable UUID hintFor(@Nullable AbilityDefinition definition, @Nullable UUID aimedEntity) {
    if (definition == null || aimedEntity == null) {
        return null;
    }
    return definition.tags().contains(TARGETED_TAG) ? aimedEntity : null;
}
```

Source: ability-hotbar, src/main/java/org/bitwisemadness/abilityhotbar/client/TargetHints.java

## `TargetValidationStep` - resolution

Registered as the **first** ELIGIBILITY step at mod construction, so provider
eligibility rules run after targets are resolved:

1. **Accepted-kinds gate**: if the definition declares
  `data.accepted_targets` (comma-separated kind names), a hint of any other
  kind is refused `REFUSED_INVALID_TARGET`. **Absent key = no core kind gate** - the provider's native validation remains the authority (core does not invent
  policy). A datapack-adjusted `accepted_targets` is what gates, because the
  lookup is overlay-merged.
2. **Resolution**: `EntityHint` must resolve in the requester's level - the
  resolved value is stashed under `TargetValidationStep.RESOLVED_ENTITY` so
  providers never re-resolve; `BlockHint`/`AreaHint` require a loaded chunk at
  the center; `None`/`Self` always pass. Unresolvable →
  `REFUSED_INVALID_TARGET`.
3. **Hints only**: providers still run their native targeting validation
  afterwards - core resolution precedes it, it does not replace it.

`TargetResolver` isolates resolution so the step is unit-testable: the
production default (`TargetResolver.DEFAULT`) resolves entities against the
requesting player's own level and checks chunk loading there:

```java
TargetResolver DEFAULT = new TargetResolver() {
    @Override
    @Nullable
    public Object resolveEntity(UUID entityId, ServerPlayer player) {
        // ServerLevel owns the UUID lookup on 1.21.1 (Level only has the int form)
        return ((net.minecraft.server.level.ServerLevel) player.level()).getEntity(entityId);
    }

    @Override
    public boolean isLoaded(net.minecraft.core.BlockPos pos, ServerPlayer player) {
        return player.level().isLoaded(pos);
    }
};
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/activation/TargetResolver.java

The resolved value is deliberately **opaque** (`Object`) at this boundary - core never
dereferences it; providers own the cast. Core's fixture pins the stash: a
provider-side step reads the resolved value from the context, not the hint:

```java
@Test
void entityHintResolvesAndStashesTheValueForProviders() {
    List<Object> seen = new ArrayList<>();
    pipeline.registerStep(ActivationPipeline.PipelinePhase.RESOURCE, (req, player, context) -> {
        seen.add(context.get(TargetValidationStep.RESOLVED_ENTITY, Object.class).orElseThrow());
        return Optional.empty();
    });

    var result = pipeline.run(request(ANY_KIND, new TargetContext.EntityHint(entityId)), null);
    assertTrue(result.isSuccess());
    assertEquals(1, seen.size());
    assertSame(resolvedSentinel, seen.get(0), "providers consume the server-resolved value, not the hint");
}
```

Source: ability-core, src/test/java/org/bitwisemadness/abilitycore/activation/TargetValidationStepTest.java

The provider side consumes the hint with its own validation. pseudocore-curios'
aimed capture re-looks up the entity (the HANDLERS entry is reachable without
the pipeline), range-checks with vanilla's own interact convention, and runs
its ordinary capture gates - the pipeline only carries the outcome vocabulary:

```java
private static ActivationResult captureAimed(ServerPlayer player, int slot,
                                             TargetContext.EntityHint hint) {
    var stacks = ActiveCore.stacks(player);
    if (stacks == null || slot < 0 || slot >= stacks.getSlots()
            || !ReleaseRecallAction.isCore(stacks.getStackInSlot(slot).getItem())) {
        // Stale cell (seeded, then emptied) or a slot that never held
        // a core: the bar shows unavailable; no message, no guessing.
        return ActivationResult.refused(ActivationOutcome.REFUSED_UNAVAILABLE);
    }
    var entity = player.serverLevel().getEntity(hint.entityId());
    if (!(entity instanceof LivingEntity target)
            || !player.canInteractWithEntity(target, 1.0)) {
        return ActivationResult.refused(ActivationOutcome.REFUSED_INVALID_TARGET);
    }
    if (PseudocoreItem.tryCapture(player, target, stacks.getStackInSlot(slot))
            == InteractionResult.SUCCESS) {
        return ActivationResult.ACTED;
    }
    // tryCapture has already messaged its specific reason; a single
    // InteractionResult cannot separate gates from an empty pool, so
    // the outcome is RESTRICTED (the actionbar tells the exact truth).
    return ActivationResult.refused(ActivationOutcome.REFUSED_RESTRICTED);
}
```

Source: pseudocore-curios, src/main/java/org/bitwisemadness/pseudocore/curios/compat/AbilityCoreBridge.java

## Eligibility rules

`EligibilityRule` (stable `activation` package) is the policy extension point:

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
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/activation/EligibilityRule.java (abridged - the file-level interface javadoc and the closing brace sit outside this region)

- `Optional.empty()` = this rule permits (chain continues); present = a terminal
  refusal that short-circuits the whole pipeline.
- Rules are read-only predicates over server state - they must not consume,
  mutate or activate anything. Returning a success outcome is a contract
  violation and throws.
- **Source scoping is part of the contract**: a rule declares the sources it
  applies to, which is how "filters affect combo activation only" becomes
  structural - a combo-chain filter declares `Set.of(ActivationSource.COMBO)`
  and is never invoked for menu or native-adapter requests. A scoped-out rule
  silently did not run, which differs from "ran and permitted".

### Rules in real providers

ability-tensura's unlock gate rules every cataloged id on ARR's own learned
state - one possession question, refusing before resources are validated:

```java
AbilityCore.ELIGIBILITY.register(new EligibilityRule() {
    @Override
    public Optional<ActivationResult> evaluate(ActivationRequest request, ServerPlayer player,
            ActivationContext context) {
        ResourceLocation id = request.abilityId();
        if (!ids.contains(id)) {
            return Optional.empty(); // not one of ours - never gate
        }
        return refusalFor(id, isLearned(player, id));
    }

    @Override
    public Set<ActivationSource> appliesTo() {
        // Every source: the unlock is a property of the player and
        // the ability, not of how the activation arrived.
        return Set.of();
    }
});
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/gate/UnlockGate.java

The gate's decision is kept pure and fixture-able, separated from the ARR read:

```java
public static Optional<ActivationResult> refusalFor(ResourceLocation id, boolean learned) {
    if (!TRACKED.contains(id) || learned) {
        return Optional.empty();
    }
    return Optional.of(ActivationResult.refused(ActivationOutcome.REFUSED_RESTRICTED));
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/gate/UnlockGate.java

## The chain

`EligibilityChain` runs as the first ELIGIBILITY-phase step - after target
resolution, before cooldown and resource validation:

- rules run in **registration order**; the first present result refuses;
- `register(rule)` appends; a chain can be composed with a `parent` so
  consumer-specific rules run after the canonical set;
- `asStep()` exposes a chain as a single `ActivationPipeline.Step`;
- the chain itself never grants anything - it can only refuse or pass through;
  an unregistered id was already refused by RESOLVE;
- register on `AbilityCore.ELIGIBILITY` (or your own chain) at mod init - extension point 3 of the [API surface](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md#extension-points), restated with signatures on [Api Surface](Api-Surface).

The chain's run loop, verbatim - scoped-out rules skip silently, the first
present refusal short-circuits, and a success outcome from a rule throws:

```java
public Optional<ActivationResult> check(ActivationRequest request, ServerPlayer player,
        ActivationContext context) {
    for (Registration registration : rules) {
        EligibilityRule rule = registration.rule();
        if (!rule.appliesTo().isEmpty() && !rule.appliesTo().contains(request.source())) {
            continue; // scoped out: silently not applicable
        }
        Optional<ActivationResult> verdict = rule.evaluate(request, player, context);
        if (verdict.isPresent()) {
            ActivationResult result = verdict.get();
            if (result.outcome().isSuccess()) {
                // a rule claiming success is a contract violation: rules refuse or pass
                throw new IllegalStateException(
                        "Eligibility rule returned a success outcome - rules may only refuse or pass");
            }
            logRefusal(request, result);
            return Optional.of(result);
        }
    }
    if (parent != null) {
        return parent.check(request, player, context);
    }
    return Optional.empty();
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/activation/EligibilityChain.java

**Diagnostics**: a refusal debug-logs its reason (ability, source, outcome,
message key) under the server's `diagnostics.refusalLog` mode - `once-per-key`
(default, spam-safe with a bounded key set), `every` (debug a stuck activation),
`off`. The mode is read live on every refusal, never cached, so a config reload
applies to the next refusal without a restart. Permitted requests and
source-scoped-out rules are never logged. Details: [Configuration](Configuration).

## Related

- [Api Surface](Api-Surface) - the rule and chain signatures in context
- [Activation Pipeline](Activation-Pipeline) - where these steps sit
- [Definitions and Datapack Overrides](Definitions-and-Datapack-Overrides) - `data.accepted_targets` and overlay merges
- [Sync and Payloads](Sync-and-Payloads) - how the target hint travels on the wire
- [Availability and Projections](Availability-and-Projections) - eligibility outcomes surfacing to the client
