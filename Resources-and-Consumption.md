# Resources and Consumption
> **Audience:** developer

How an ability is paid for: a declared cost list, a pair of halves per currency,
a strategy that selects which entries pay, and a resolver that prices them for
one request. Canonical source: [docs/api-surface.md](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md)
(Resource pairs, Consumption strategies, Cost amount resolution).

## Resource pairs

A currency's payment has two halves, declared as a pair:

| Half | Interface | Role |
|---|---|---|
| read | `ResourceProvider.check(abilityId, player, amount)` | affordability verdict for one cost entry — a pure server-side read; the snapshot carries the entry's amount (no re-derivation) |
| write | `ResourceConsumer.charge(abilityId, player, snapshot)` | deducts the validated snapshot after ACTED (`ChargingModel.EXTERNAL` only) |

```java
ResourceProviders.declare(id, check);   // first
ResourceConsumers.declare(id, charge);  // requires ResourceProviders.has(id)
```

- **Pairing rule**: `ResourceConsumers.declare` requires `ResourceProviders.has(id)`
  and fails with the resource id otherwise — validation and deduction can never
  drift apart. Exactly one provider and one consumer per resource id; duplicates
  fail loudly on both sides.
- **Timing**: declare both halves at mod construction. Ability definitions
  register at `RegisterEvent`, which fires after all mods are constructed, so
  registration-time cost decisions (`ResourceProviders.has` /
  `ResourceConsumers.has`) are order-safe.
- **Mod-gated declarations** (auto-disable): `declare(id, half, requiredModId)` —
  when the backing mod is not loaded the half is skipped with a debug line (no
  throw, and the pairing IAE does not fire), `has()` reads false, and abilities
  costing it fail closed with `no_provider`. Null `requiredModId` is ungated.

### Built-ins (registered by core at construction)

| Resource id | Notes |
|---|---|
| `ability_core:health` | thin player adapter over pure, fixture-tested helpers |
| `ability_core:hunger` | same |
| `ability_core:experience_points` | same |
| `ability_core:experience_levels` | same |
| `ability_core:free` | always SUFFICIENT with **amount 0** (the requested amount is ignored); charge is a logged no-op |

There is **no implicit free** anywhere: an ability uses `free` only by naming it
as a cost entry, and an empty `costs` list plus `EXTERNAL` still refuses
undeclared. With multi-cost, `free` is the payment only when *every* entry is
`free`; a non-free sibling must be fully valid or the ability fails — `free`
never masks an invalid sibling.

**Refunds**: `RefundableConsumer extends ResourceConsumer` adds
`refund(abilityId, player, snapshot)`. `ResourceConsumers.refund(...)` dispatches
with the **exact charged snapshot** (never a recomputed amount) and answers
`false` with an error log — nothing thrown at the player — for an absent
consumer, a non-refundable consumer, or a throwing refund. Integrators that
route payments through someone else's consumer *ask* the owner; they cannot
invert a charge they did not implement.

**Sky's Ley Lines** (interop package): `LeyLinesResources.declare(currencyId)`
declares the pair for one adopter-chosen currency behind the `ModList` gate; the
resource id *is* `currencyId.toString()`.

### Fail-closed pipeline (`ResourceChargeStep`)

All-or-nothing per entry, the full list validated before anything is stashed:

| Condition | Refusal |
|---|---|
| cost entry without a provider | `ability.refused.unaffordable.no_provider` |
| cost entry without a consumer | `...no_consumer` |
| null or `UNKNOWN` check verdict | refuses — **nothing charged for any entry** |

`Affordability(resourceId, amount, state)` is three-state by design:
`SUFFICIENT` / `INSUFFICIENT` / `UNKNOWN`. Unknown is not "maybe yes" — it is a
fail-closed state mapped to `REFUSED_UNAFFORDABLE`. `toAvailability()` maps the
verdict into the overlay tuple's availability slot ([Availability and
Projections](Availability-and-Projections)).

## Consumption strategies

An ability's `consumption_strategy` field names **how** its `costs` entries are
consumed. The name resolves through `ConsumptionStrategies` at definition
registration — an unknown name fails loudly there (strategies declare at
construction, definitions at `RegisterEvent`, so resolution is order-safe).

**Selection vs validation**: a strategy only *selects* the ordered subset to
charge (empty selection = refusal, nothing charged). Core then validates exactly
the selected entries fail-closed and charges them exactly once, in returned
order. A selected entry must be one of the definition's declared costs.

| Name | Semantics |
|---|---|
| `all` (default) | select every entry → validate all → charge in list order; existing JSON resolves here |
| `random` | uniform pick among the SUFFICIENT entries; none affordable → empty selection → refusal |
| `in_order` | consult in list order, early-abort at the first uncovered entry; a full pass charges all entries in list order |

Custom strategies are registerable code, same timing contract:

```java
ConsumptionStrategies.declare("mymod:enchantment_pick",
        (request, player, entries, check) -> {
            // request-aware: the request carries slot/source/target context
            return entries;
        });
```

`check` is a read-only affordability consult (missing provider / null verdict
read as `UNKNOWN` — not affordable); strategies never charge — charging stays at
core's single EXTERNAL site. An overlay naming an undeclared strategy refuses
fail-closed at runtime (`REFUSED_UNAVAILABLE`).

## Cost amount resolution

An ability's `amount_resolver` field names **how much** each declared `costs`
entry costs for one activation. Declared amounts stay the wire contract and the
nominal display value; a resolver re-prices the list per request:

```java
AmountResolvers.declare("mymod:ep_share",
        (declared, request, player, resolvedTarget) -> declared);
```

- **Timing**: declare at mod construction; a name nobody declared fails at
  definition registration (`validateOrThrow`).
- **Order**: resolution runs **before** selection in `ResourceChargeStep` (after
  the empty-costs gate), so strategies see this request's priced entries;
  `provider.check(id, player, amount)` receives the priced amount and the
  consumer receives that `Affordability` snapshot verbatim.
- **Mirror contract**: a same-size list mirroring the declared resource ids in
  order, amounts `>= 0` and finite. Every violation — unknown or vanished name,
  null result, size/order/id mismatch, invalid amount, throwing resolver — is
  logged and refuses `REFUSED_UNAVAILABLE` with nothing charged.
- **`resolvedTarget`** is the server-stashed `TargetValidationStep.RESOLVED_ENTITY`
  value for entity-hint targets (null otherwise) — the resolver owns the cast.
- **Built-in `static`**: identity, pre-registered and default; existing
  definitions and datapacks are byte-identical.
- **Display is out of contract**: `AbilityAvailability.cost` stays a
  provider-side projection; a per-request estimate is the consumer's own surface.

## Related

- [Activation Pipeline](Activation-Pipeline) — RESOURCE and CHARGE phases
- [Cooldowns](Cooldowns) — the other pre-activation gate, started after ACTED
- [Definitions and Datapack Overrides](Definitions-and-Datapack-Overrides) — the `costs`, `consumption_strategy`, `amount_resolver` fields
- [Availability and Projections](Availability-and-Projections) — how cost reads reach the overlay
