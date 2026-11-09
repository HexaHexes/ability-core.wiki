# Getting Started
> **Audience:** developer

Four steps wire an addon against the artifact: depend on it, register a
definition, register an activation handler, and (optionally) override the
definition from a datapack. Depth lives on the contract pages.

## 1. Depend on the artifact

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

Source: ability-core, docs/api-surface.md

- `compileOnly`, not `implementation`: core ships as its own mod at runtime, so
  you compile against the artifact and never shade it. `testImplementation`
  covers fixtures that reference contract types.
- `mavenLocal()` first is the template idiom for local-publish testing
  (`gpr.user` / `gpr.key` in `~/.gradle/gradle.properties`).
- Pin the exact alpha version you were verified against; bump pins deliberately,
  never implicit. GitHub answers **404 (not 401)** when credentials are missing,
  so an unauthenticated read looks like a mistyped coordinate.
- Cross-repo reads use the org secret `PACKAGE_READ_TOKEN`, injected scoped to
  the Gradle step only.

Coordinates, pins and the four consumers: [Versioning and Breaking
Changes](Versioning-and-Breaking-Changes).

## 2. Register an `AbilityDefinition`

Providers register `AbilityDefinition` entries on their own mod bus via
`RegisterEvent` for `AbilityRegistries.ABILITY_REGISTRY_KEY` - extension point 1
of the [API surface](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md#extension-points),
restated with signatures on [Api Surface](Api-Surface). Definitions are value
records:

A real single-ability registration - the cast verb of the ISS spellbook bar,
with an empty costs list because ISS charges mana inside its own pipeline:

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

The same shape scales to catalogs. ability-tensura registers all 23 native
battlewills from one list, deriving each display key and icon from ARR's own
assets - metadata layering, nothing more:

```java
static AbilityDefinition definitionFor(String path) {
    return new AbilityDefinition(
            NAME_PREFIX + path,
            ResourceLocation.fromNamespaceAndPath("tensura",
                    "textures/battlewill/" + path + ".png"),
            CATEGORY,
            ActivationType.UNKNOWN,
            List.of(),
            ConsumptionStrategies.ALL,
            AmountResolvers.STATIC,
            Set.of(CATEGORY_TAG),
            Map.of());
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/catalog/BattlewillCatalog.java

Registration semantics worth knowing up front:

- Duplicate ids are rejected loudly by vanilla `Registry.register`; malformed
  definitions are rejected by the `onAdd` callback running
  `validateOrThrow(id)` - an unknown `consumption_strategy` or `amount_resolver`
  name fails there, which is why strategies, amount resolvers, providers and
  consumers all declare at mod construction while definitions register at
  `RegisterEvent` (order-safe by construction).
- `AbilityRegistries.registry()` returns null until mod loading constructs the
  registry; `AbilityDiscovery.isReady()` reports the same window.
- Datapack overlays modify these definitions afterwards - see step 4 and
  [Definitions and Datapack Overrides](Definitions-and-Datapack-Overrides).

## 3. Register an `ActivationHandler`

A full wiring block from a real provider: one handler, one availability
projection, one cooldown owner, one unlock provider and one visibility rule,
all idempotent because core's registries fail loudly on duplicates:

```java
public static void registerHandlers() {
    if (handlersRegistered) {
        return;
    }
    handlersRegistered = true;
    AbilityCore.HANDLERS.register(PRESS_ID, AbilityCoreBridge::press, ChargingModel.NATIVE);
    AvailabilityProviders.declare(PRESS_ID, AbilityCoreBridge::pressAvailability);
    // Cooldown moves to core's default fixed handler (alpha.45): one
    // in-memory window shared by the pipeline, the hotkey, the air
    // click and the clear gesture - the #69 invariant, now core's store.
    CooldownOwners.declareExternal(PRESS_ID, ReleaseRecallAction.COOLDOWN_TICKS);
    // The unlock contract's read seam (core#117): having press IS
    // wearing an active core - hotbar#135's menu and assignment
    // validation ask core instead of this addon.
    AbilityUnlocks.declare(PRESS_ID, (player, id) -> player == null
            ? Optional.empty()
            : Optional.of(hasActiveCore(player)));
    // Menu visibility (core#124): press exists only on the curios bar
    // it is scoped to - a provider-bar-exclusive ability is never
    // listed by the menu (hotbar#153), scope or no scope.
    VisibilityHandlers.declare(PRESS_ID, VisibilityHandlers.NEVER);
}
```

Source: pseudocore-curios, src/main/java/org/bitwisemadness/pseudocore/curios/compat/AbilityCoreBridge.java

Contract obligations on the handler (`ActivationHandler` is a
`@FunctionalInterface` with `ActivationResult activate(ActivationRequest,
ServerPlayer)`):

- run the provider's native validating pipeline - core never re-implements
  upstream validation;
- return a truthful result: a refusal means nothing executed and nothing was
  consumed, `PENDING` means the native pipeline owns ongoing execution;
- do not throw - callers catch and log with the ability id.

Duplicate registration for one id throws `IllegalStateException` (two adapters
claim one ability). `ChargingModel.EXTERNAL` abilities must declare a cost and
are charged once, post-activation, by core's single charge site; `NATIVE`
abilities charge themselves. Full phase order: [Activation
Pipeline](Activation-Pipeline).

Then declare the rest of the wiring at mod construction, in the order the
pairing rules require:

- cooldown ownership - [Cooldowns](Cooldowns);
- resource pair: `ResourceProviders.declare(id, check)` **first**, then
  `ResourceConsumers.declare(id, charge)` - [Resources and
  Consumption](Resources-and-Consumption);
- eligibility rules on `AbilityCore.ELIGIBILITY` or a composed child chain - [Targeting and Eligibility](Targeting-and-Eligibility);
- overlay, icon, unlock, mode and presentation declarations - [Availability and Projections](Availability-and-Projections).

## 4. First datapack override

A datapack overrides parts of a code-registered definition by id, at:

```text
<data pack>/data/<namespace>/data_maps/ability_core/abilities/<overlay name>.json
```

Source: ability-core, docs/datapack-overrides.md

```json
{
  "values": {
    "pseudocore_curios:capture": {
      "display_name": "pseudocore.skill.capture_renamed",
      "category": "tensura:skill",
      "tags": ["active", "targeted"],
      "data": {
        "accepted_targets": "entity",
        "custom_flag": "on"
      }
    }
  }
}
```

Source: ability-core, docs/datapack-overrides.md (the schema example; the
schema is the contract, since no repository in the ecosystem ships an overlay
JSON today)

Every field of the partial definition is optional: present replaces the base,
absent keeps it, `data` merges per-key with overlay keys winning. Lookups are
live, so `/reload` applies on the next lookup - no listener, no restart. Full
schema and merge table: [Definitions and Datapack
Overrides](Definitions-and-Datapack-Overrides).

## Where next

- [Api Surface](Api-Surface) - every package and extension point with exact signatures
- [Activation Pipeline](Activation-Pipeline) - requests, outcomes, sources, phases
- [Resources and Consumption](Resources-and-Consumption) - costs, strategies, pricing
- [Cooldowns](Cooldowns) - ownership and reads
- [Targeting and Eligibility](Targeting-and-Eligibility) - `TargetContext` and policy rules
- [Availability and Projections](Availability-and-Projections) - what consumers render
- [Sync and Payloads](Sync-and-Payloads) - channel, event, payload inventory
- [Configuration](Configuration) - the shared config contract
