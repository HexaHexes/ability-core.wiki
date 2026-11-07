# Targeting and Eligibility
> **Audience:** developer

The ELIGIBILITY phase: what an attempt points at, and whether policy allows it
at all. Both halves run before cooldown, resources, the handler and any charge.

## `TargetContext` — what the attempt points at

A sealed interface of wire-safe **hints** the client proposes; the server
resolves them before any provider sees them — clients never carry authority.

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
malformed values return `Optional.empty()` — the request layer then refuses
rather than activating on a guess. A declared-but-unparseable hint on
`ActivateAbilityPayload` builds **no request at all** (never a default target).

## `TargetValidationStep` — resolution

Registered as the **first** ELIGIBILITY step at mod construction, so provider
eligibility rules run after targets are resolved:

1. **Accepted-kinds gate**: if the definition declares
   `data.accepted_targets` (comma-separated kind names), a hint of any other
   kind is refused `REFUSED_INVALID_TARGET`. **Absent key = no core kind gate** —
   the provider's native validation remains the authority (core does not invent
   policy). A datapack-adjusted `accepted_targets` is what gates, because the
   lookup is overlay-merged.
2. **Resolution**: `EntityHint` must resolve in the requester's level — the
   resolved value is stashed under `TargetValidationStep.RESOLVED_ENTITY` so
   providers never re-resolve; `BlockHint`/`AreaHint` require a loaded chunk at
   the center; `None`/`Self` always pass. Unresolvable →
   `REFUSED_INVALID_TARGET`.
3. **Hints only**: providers still run their native targeting validation
   afterwards — core resolution precedes it, it does not replace it.

`TargetResolver` isolates resolution so the step is unit-testable: the
production default (`TargetResolver.DEFAULT`) resolves entities against the
requesting player's own level and checks chunk loading there. The resolved value
is deliberately **opaque** (`Object`) at this boundary — core never
dereferences it; providers own the cast.

## Eligibility rules

`EligibilityRule` (stable `activation` package) is the policy extension point:

```java
Optional<ActivationResult> evaluate(ActivationRequest request, ServerPlayer player, ActivationContext context);
Set<ActivationSource> appliesTo();   // empty = all sources
```

- `Optional.empty()` = this rule permits (chain continues); present = a terminal
  refusal that short-circuits the whole pipeline.
- Rules are read-only predicates over server state — they must not consume,
  mutate or activate anything. Returning a success outcome is a contract
  violation and throws.
- **Source scoping is part of the contract**: a rule declares the sources it
  applies to, which is how "filters affect combo activation only" becomes
  structural — a combo-chain filter declares `Set.of(ActivationSource.COMBO)`
  and is never invoked for menu or native-adapter requests. A scoped-out rule
  silently did not run, which differs from "ran and permitted".

## The chain

`EligibilityChain` runs as the first ELIGIBILITY-phase step — after target
resolution, before cooldown and resource validation:

- rules run in **registration order**; the first present result refuses;
- `register(rule)` appends; a chain can be composed with a `parent` so
  consumer-specific rules run after the canonical set;
- `asStep()` exposes a chain as a single `ActivationPipeline.Step`;
- the chain itself never grants anything — it can only refuse or pass through;
  an unregistered id was already refused by RESOLVE;
- register on `AbilityCore.ELIGIBILITY` (or your own chain) at mod init —
  extension point 3 of the [API surface](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md#extension-points).

**Diagnostics**: a refusal debug-logs its reason (ability, source, outcome,
message key) under the server's `diagnostics.refusalLog` mode — `once-per-key`
(default, spam-safe with a bounded key set), `every` (debug a stuck activation),
`off`. The mode is read live on every refusal, never cached, so a config reload
applies to the next refusal without a restart. Permitted requests and
source-scoped-out rules are never logged. Details: [Configuration](Configuration).

## Related

- [Activation Pipeline](Activation-Pipeline) — where these steps sit
- [Definitions and Datapack Overrides](Definitions-and-Datapack-Overrides) — `data.accepted_targets` and overlay merges
- [Sync and Payloads](Sync-and-Payloads) — how the target hint travels on the wire
- [Availability and Projections](Availability-and-Projections) — eligibility outcomes surfacing to the client
