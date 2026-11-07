# Activation Pipeline
> **Audience:** developer

One server-authoritative path from intent to outcome: a request enters, fixed
phases run, a result comes out. The refusal guarantee is structural - every
`REFUSED_*` outcome means zero consumption and zero execution.

## `ActivationRequest`

Intent only, built server-side (malformed wire input is never built into a
request - `fromWire` returns null instead):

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
eligibility rules scope themselves by it.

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
  …) - contract data, not English strings.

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

Steps are registered with `pipeline.registerStep(phase, step)`; only
pre-activation phases accept steps (`ACTIVATION` and `CHARGE` throw on
registration). A `Step` returns `Optional.empty()` to continue or a terminal
result that short-circuits the whole pipeline. Steps share one
`ActivationContext`.

Post-activation, the pipeline starts `EXTERNAL` cooldowns (never at initiation)
and charges `EXTERNAL` abilities. Charge failures are logged, never re-run and
never reported as refusals - post-activation state cannot be un-done truthfully.
Handler exceptions are deliberately **not** converted to refusals: callers catch
and log with the ability id.

## Handler obligations

`ActivationHandler` is a `@FunctionalInterface`:

```java
ActivationResult activate(ActivationRequest request, ServerPlayer player);
```

- run the provider's **native** validating pipeline - core never re-implements
  upstream validation;
- return a truthful result: a refusal means nothing executed and nothing was
  consumed; `PENDING` means the native pipeline owns ongoing execution;
- do not throw.

Register through `AbilityCore.HANDLERS` (`ActivationHandlerRegistry`): one
declaration per id, `register(id, handler)` defaults to `ChargingModel.NATIVE`,
`register(id, handler, model)` sets it explicitly, duplicates throw
`IllegalStateException`.

## Slot gate

Abilities acting on a specific bar cell share one wire-level guard:

```java
ActivationRequests.requireSlot(request, slotCount) // -> SlotGate
```

- missing `slotContext` → refuse fail-closed; there is deliberately **no
  "active slot" fallback**;
- out-of-range or stale cell → refuse - pass your **live** slot count, re-read
  per call;
- both failures refuse `REFUSED_UNAVAILABLE`; domain refusals (cooldown,
  gating, unreachable) stay in your handler with its own vocabulary;
- usable from `ChargingModel.NATIVE` handlers; carries no upstream-mod types.

## Related

- [Targeting and Eligibility](Targeting-and-Eligibility) - ELIGIBILITY phase detail
- [Resources and Consumption](Resources-and-Consumption) - RESOURCE and CHARGE phases
- [Cooldowns](Cooldowns) - COOLDOWN phase and the single-start rule
- [Sync and Payloads](Sync-and-Payloads) - how a client intent reaches the pipeline
