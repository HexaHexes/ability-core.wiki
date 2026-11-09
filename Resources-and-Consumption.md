# Resources and Consumption
> **Audience:** developer

How an ability is paid for: a declared cost list, a pair of halves per currency,
a strategy that selects which entries pay, and a resolver that prices them for
one request. Canonical source: [docs/api-surface.md](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md)
(Resource pairs, Consumption strategies, Cost amount resolution).

## Resource pairs

A currency's payment has two halves, declared as a pair. The interfaces,
verbatim:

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

| Half | Interface | Role |
|---|---|---|
| read | `ResourceProvider.check(abilityId, player, amount)` | affordability verdict for one cost entry - a pure server-side read; the snapshot carries the entry's amount (no re-derivation) |
| write | `ResourceConsumer.charge(abilityId, player, snapshot)` | deducts the validated snapshot after ACTED (`ChargingModel.EXTERNAL` only) |

- **Pairing rule**: `ResourceConsumers.declare` requires `ResourceProviders.has(id)`
  and fails with the resource id otherwise - validation and deduction can never
  drift apart. Exactly one provider and one consumer per resource id; duplicates
  fail loudly on both sides.
- **Timing**: declare both halves at mod construction. Ability definitions
  register at `RegisterEvent`, which fires after all mods are constructed, so
  registration-time cost decisions (`ResourceProviders.has` /
  `ResourceConsumers.has`) are order-safe.
- **Mod-gated declarations** (auto-disable): `declare(id, half, requiredModId)` - when the backing mod is not loaded the half is skipped with a debug line (no
  throw, and the pairing IAE does not fire), `has()` reads false, and abilities
  costing it fail closed with `no_provider`. Null `requiredModId` is ungated.

### Pair declarations in a real addon

ability-tensura collapses its three Tensura-currency pairs to configuration
over one shape: the read half answers the verdict from the balance, the write
half deducts the validated snapshot, and a null balance fails closed:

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

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/resource/ExistencePair.java

The same addon gates the declaration on Tensura being present - absence skips
with a debug line and the auto-disable chain owns everything downstream:

```java
static boolean declareAura(boolean tensuraPresent) {
    if (!tensuraPresent) {
        LOGGER.debug("Aura pair '{}' skipped: {} is not loaded", AURA, REQUIRED_MOD_ID);
        return false;
    }
    AuraPair.declare();
    return true;
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/resource/TensuraResources.java

### Built-ins (registered by core at construction)

| Resource id | Notes |
|---|---|
| `ability_core:health` | thin player adapter over pure, fixture-tested helpers |
| `ability_core:hunger` | same |
| `ability_core:experience_points` | same |
| `ability_core:experience_levels` | same |
| `ability_core:free` | always SUFFICIENT with **amount 0** (the requested amount is ignored); charge is a logged no-op |

Each built-in is a thin player adapter over a pure helper - the health pair
shows the whole shape, including its refund half:

```java
public static void registerAll() {
    ResourceProviders.declare(HEALTH, (abilityId, player, amount) ->
            poolCheck(HEALTH, player.getHealth(), amount));
    ResourceConsumers.declare(HEALTH, new RefundableConsumer() {
        @Override
        public void charge(net.minecraft.resources.ResourceLocation abilityId,
                ServerPlayer player, Affordability snapshot) {
            player.setHealth(Math.max(0.0f, player.getHealth() - (float) snapshot.amount()));
        }
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/BuiltinResources.java

There is **no implicit free** anywhere: an ability uses `free` only by naming it
as a cost entry, and an empty `costs` list plus `EXTERNAL` still refuses
undeclared. With multi-cost, `free` is the payment only when *every* entry is
`free`; a non-free sibling must be fully valid or the ability fails - `free`
never masks an invalid sibling.

**Refunds**: `RefundableConsumer extends ResourceConsumer` adds
`refund(abilityId, player, snapshot)`. `ResourceConsumers.refund(...)` dispatches
with the **exact charged snapshot** (never a recomputed amount) and answers
`false` with an error log - nothing thrown at the player - for an absent
consumer, a non-refundable consumer, or a throwing refund. Integrators that
route payments through someone else's consumer *ask* the owner; they cannot
invert a charge they did not implement.

**Sky's Ley Lines** (interop package): `LeyLinesResources.declare(currencyId)`
declares the pair for one adopter-chosen currency behind the `ModList` gate; the
resource id *is* `currencyId.toString()`. The gate-before-touch structure is
the method-level isolation rule - everything upstream-typed stays inside the
bridge, resolved only on first active use:

```java
static boolean declare(ResourceLocation currencyId, boolean leyLinesPresent) {
    if (currencyId == null) {
        throw new IllegalArgumentException("currencyId must not be null");
    }
    if (!leyLinesPresent) {
        LOGGER.debug("Ley Lines currency '{}' skipped: {} is not loaded",
                currencyId, REQUIRED_MOD_ID);
        return false;
    }
    // first active use: everything upstream-typed stays inside the bridge
    return LeyLinesBridge.declarePair(currencyId);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/interop/leylines/LeyLinesResources.java

### Fail-closed pipeline (`ResourceChargeStep`)

All-or-nothing per entry, the full list validated before anything is stashed:

| Condition | Refusal |
|---|---|
| cost entry without a provider | `ability.refused.unaffordable.no_provider` |
| cost entry without a consumer | `...no_consumer` |
| null or `UNKNOWN` check verdict | refuses - **nothing charged for any entry** |

Core's own fixture pins the charge contract: the validated snapshot is charged
exactly once, after activation, and nothing charges on a refusal:

```java
@Test
void externalAbilityChargesOnceWithTheValidatedSnapshotAfterActivation() {
    declareAnswering(Affordability.sufficient(RESOURCE, 10.0));
    handlers.register(PAID, (req, player) -> {
        trace.add("activate");
        return ActivationResult.ACTED;
    }, ChargingModel.EXTERNAL);
```

Source: ability-core, src/test/java/org/bitwisemadness/abilitycore/activation/ResourceChargeStepTest.java

`Affordability(resourceId, amount, state)` is three-state by design:
`SUFFICIENT` / `INSUFFICIENT` / `UNKNOWN`. Unknown is not "maybe yes" - it is a
fail-closed state mapped to `REFUSED_UNAFFORDABLE`. `toAvailability()` maps the
verdict into the overlay tuple's availability slot ([Availability and
Projections](Availability-and-Projections)).

## Consumption strategies

An ability's `consumption_strategy` field names **how** its `costs` entries are
consumed. The name resolves through `ConsumptionStrategies` at definition
registration - an unknown name fails loudly there (strategies declare at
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

The three built-ins are pre-registered in a static block - `random` re-rolls
among the affordable, `in_order` implements the recorded verbatim rule with the
early abort:

```java
static {
    declare(ALL, (request, player, entries, check) -> entries);

    declare(RANDOM, (request, player, entries, check) -> {
        List<ResourceCost> affordable = new ArrayList<>(entries.size());
        for (ResourceCost entry : entries) {
            Affordability verdict = check.check(entry);
            if (verdict != null && verdict.state() == Affordability.State.SUFFICIENT) {
                affordable.add(entry);
            }
        }
        if (affordable.isEmpty()) {
            return List.of(); // nothing to re-roll among -> refusal
        }
        return List.of(affordable.get(random.nextInt(affordable.size())));
    });

    declare(IN_ORDER, (request, player, entries, check) -> {
        for (ResourceCost entry : entries) {
            Affordability verdict = check.check(entry);
            if (verdict == null || verdict.state() != Affordability.State.SUFFICIENT) {
                // "if cost can not be satisfied, fail before consuming" -
                // empty selection refuses everything, later entries untouched
                return List.of();
            }
        }
        return entries; // satisfied in order -> consume all, in list order
    });
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/ConsumptionStrategies.java

Custom strategies are registerable code, same timing contract:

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

Source: ability-core, docs/api-surface.md (the custom-strategy example, issue #90)

Core's own fixture declares a request-aware custom strategy exactly like an
addon would - the slot's enchantment decides which entry pays (the
pseudocore#174 planning case):

```java
ConsumptionStrategies.declare("test:slot_selector", (request, player, entries, check) -> {
    String enchant = SLOT_ENCHANTS.get(request.slotContext());
    if ("aura".equals(enchant)) {
        return List.of(entries.get(0));
    }
    if ("magicule".equals(enchant)) {
        return List.of(entries.get(1));
    }
    return entries; // no relevant enchant: both halves (pseudocore#174's default)
});
```

Source: ability-core, src/test/java/org/bitwisemadness/abilitycore/activation/ConsumptionStrategyTest.java

`check` is a read-only affordability consult (missing provider / null verdict
read as `UNKNOWN` - not affordable); strategies never charge - charging stays at
core's single EXTERNAL site. An overlay naming an undeclared strategy refuses
fail-closed at runtime (`REFUSED_UNAVAILABLE`).

## Cost amount resolution

An ability's `amount_resolver` field names **how much** each declared `costs`
entry costs for one activation. Declared amounts stay the wire contract and the
nominal display value; a resolver re-prices the list per request. The
interface, verbatim:

```java
@FunctionalInterface
public interface AmountResolver {
    List<ResourceCost> resolve(List<ResourceCost> declared, ActivationRequest request,
            @Nullable ServerPlayer player, @Nullable Object resolvedTarget);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/AmountResolvers.java

```java
AmountResolvers.declare("mymod:ep_share",
        (declared, request, player, resolvedTarget) -> /* price for this request */ declared);
```

Source: ability-core, docs/api-surface.md (the custom-resolver example, issue #103)

- **Timing**: declare at mod construction; a name nobody declared fails at
  definition registration (`validateOrThrow`).
- **Order**: resolution runs **before** selection in `ResourceChargeStep` (after
  the empty-costs gate), so strategies see this request's priced entries;
  `provider.check(id, player, amount)` receives the priced amount and the
  consumer receives that `Affordability` snapshot verbatim. Core's fixture pins
  the observable consequence - every consult and the charge see the resolver's
  amount, never the declared one:

```java
@Test
void pricingRunsBeforeSelectionSoConsultsSeeThePricedAmount() {
    declareRecordingPair(RESOURCE);
    var result = pipeline.run(request(PRICED), null);
    assertEquals(ActivationOutcome.ACTED, result.outcome());
    // in_order consulted the priced 40 (never the declared 100), the
    // fail-closed re-check priced it again, and the charge got that snapshot
    assertEquals(3, seen.size(), "consult + validation + charge");
    assertEquals(List.of(40.0, 40.0, 40.0),
            seen.stream().map(Affordability::amount).toList(),
            "every consult and charge observes the resolver's amount");
    assertEquals(seen.get(1), seen.get(2),
            "charge received the validated snapshot verbatim");
    assertEquals(List.of("activate"), trace, "activation runs after validation");
}
```

Source: ability-core, src/test/java/org/bitwisemadness/abilitycore/activation/AmountResolverPipelineTest.java
- **Mirror contract**: a same-size list mirroring the declared resource ids in
  order, amounts `>= 0` and finite. Every violation - unknown or vanished name,
  null result, size/order/id mismatch, invalid amount, throwing resolver - is
  logged and refuses `REFUSED_UNAVAILABLE` with nothing charged.
- **`resolvedTarget`** is the server-stashed `TargetValidationStep.RESOLVED_ENTITY`
  value for entity-hint targets (null otherwise) - the resolver owns the cast.
- **Built-in `static`**: identity, pre-registered and default; existing
  definitions and datapacks are byte-identical.
- **Display is out of contract**: `AbilityAvailability.cost` stays a
  provider-side projection; a per-request estimate is the consumer's own surface.

## Related

- [Api Surface](Api-Surface) - the pair, strategy and resolver signatures in context
- [Activation Pipeline](Activation-Pipeline) - RESOURCE and CHARGE phases
- [Cooldowns](Cooldowns) - the other pre-activation gate, started after ACTED
- [Definitions and Datapack Overrides](Definitions-and-Datapack-Overrides) - the `costs`, `consumption_strategy`, `amount_resolver` fields
- [Availability and Projections](Availability-and-Projections) - how cost reads reach the overlay
