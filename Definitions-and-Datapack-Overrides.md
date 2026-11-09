# Definitions and Datapack Overrides
> **Audience:** developer

Two halves of one contract: how a definition is declared in code, and how a
datapack rewrites parts of it by id. Canonical source: [docs/api-surface.md](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md)
and [docs/datapack-overrides.md](https://github.com/HexaHexes/ability-core/blob/main/docs/datapack-overrides.md).

## `AbilityDefinition`

A provider-independent value record (`org.bitwisemadness.abilitycore.api`),
registered in the core-owned `ability_core:abilities` registry
(`AbilityRegistries.ABILITY_REGISTRY_KEY`) on your own mod bus via
`RegisterEvent`. The record signature, verbatim:

```java
public record AbilityDefinition(
        String displayNameKey,
        @Nullable ResourceLocation iconId,
        ResourceLocation category,
        ActivationType activationType,
        List<ResourceCost> costs,
        String consumptionStrategy,
        String amountResolver,
        Set<String> tags,
        Map<String, String> data,
        List<Stat> stats) {
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/AbilityDefinition.java

| Component | Meaning |
|---|---|
| `displayNameKey` | translation key for player-facing display (core invents no player strings) |
| `iconId` | static icon referenced by location; null when the provider supplies none - per-player icons go through `IconProviders` |
| `category` | open namespaced vocabulary (e.g. `tensura:magic`), never a closed enum |
| `activationType` | `INSTANT` / `CHARGED` / `CHANNELLED` / `TOGGLE`; `UNKNOWN` is permitted in data and refused at activation |
| `costs` | declared `ResourceCost` entries (`resourceId` + `amount`), empty when the provider owns costs without declaring them; validated all-or-nothing |
| `consumptionStrategy` | registered strategy name (`all`, `random`, `in_order` or an addon's), resolved at registration - unknown fails loudly |
| `amountResolver` | registered amount resolver name (`static` default), resolved at registration - unknown fails loudly |
| `tags` | open flat vocabulary for filtering (set-based, never a union with anything) |
| `data` | open string key/value slots; the `description` key is the formal description slot read through `description()` |
| `stats` | ordered menu stats (`labelKey` + `value`); declaration order is presentation order |

Rules:

- Immutability: `costs`, `tags`, `data` and `stats` are defensively copied at
  construction; blank keys, blank tags, negative or non-finite amounts throw.
- `validateOrThrow(id)` is the registration-time gate (wired as the registry's
  `onAdd` callback, which also runs on client-side sync rebuilds - both sides
  validate identically); the strategy and resolver name checks are the timing
  contract made executable.
- The definition codec **rejects** the legacy single `cost` object with an error
  naming the replacement key `costs`; silently ignoring it would turn a
  datapack's cost change into a no-op.

### Registration examples

The canonical single-definition shape. ability-iss registers its cast verb
with an empty costs list - the NATIVE-charged cast charges mana inside ISS's
own pipeline, and core's `EXTERNAL`-only refusal for an empty list does not
apply to it:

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

The dynamic-catalog shape. ability-tensura reads ARR's own category tag files
at `RegisterEvent` and registers one definition per skill and magic - the
metadata layering pattern, with `ActivationType.UNKNOWN` until the activation
slice maps them:

```java
public static void register(RegisterEvent event) {
    ModFile tensura = tensuraModFile();
    if (tensura == null) {
        return; // Tensura absent: nothing to catalog (the pairs' gate pattern)
    }
    for (Category category : CATEGORIES) {
        for (String artPath : readTag(tensura, category)) {
            ResourceLocation id = ResourceLocation.fromNamespaceAndPath(ID_NAMESPACE, artPath);
            UnlockGate.track(id);
            event.register(AbilityRegistries.ABILITY_REGISTRY_KEY, id,
                    () -> definitionFor(artPath, category));
        }
    }
}
```

Source: ability-tensura, src/main/java/org/bitwisemadness/abilitytensura/catalog/TensuraAbilityCatalog.java

## Stats and description

`stats` is an ordered `List<Stat>` (`labelKey` + `value`) presented by menus;
declaration order is presentation order. `Stat` is a two-field record with a
`{"label": ..., "value": ...}` wire shape:

```java
public record Stat(String labelKey, String value) {

    /** Wire shape: {@code {"label": "...", "value": "..."}} entries. */
    public static final Codec<Stat> CODEC = RecordCodecBuilder.create(instance -> instance.group(
            Codec.STRING.fieldOf("label").forGetter(Stat::labelKey),
            Codec.STRING.fieldOf("value").forGetter(Stat::value)
    ).apply(instance, Stat::new));
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/Stat.java

Labels are provider-owned translation keys (the `displayNameKey` rule - core
invents no player strings); values are literal display text (`"200"`, `"3s"`)
and are never parsed into anything authoritative. Empty means no stats. The
overlay replaces a present `stats` list wholesale - never a union - and keeps
the base's list when absent, pinned by core's own fixture:

```java
var withStats = new AbilityDefinition("tensura.skill.a", null, SKILL_CATEGORY,
        ActivationType.INSTANT, List.of(), ConsumptionStrategies.ALL,
        AmountResolvers.STATIC, Set.of("active"), Map.of("k", "v"),
        List.of(new Stat("tensura.stat.power", "200")));
var replaced = new DefinitionOverlay(null, null, null, null, null, null, null, null, null,
        List.of(new Stat("tensura.stat.range", "15 m"))).mergeInto(withStats);
assertEquals(List.of(new Stat("tensura.stat.range", "15 m")), replaced.stats(),
        "a present stats list replaces the base wholesale - no union");
```

Source: ability-core, src/test/java/org/bitwisemadness/abilitycore/registry/DefinitionOverlaysTest.java

The description is the `data` map's `description` key - the formal description
slot, read through one accessor:

```java
public Optional<String> description() {
    String value = data.get("description");
    return value == null || value.isBlank() ? Optional.empty() : Optional.of(value);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/api/AbilityDefinition.java

The per-key-merging `data` overlay already lets datapacks override it, and
there is deliberately no second source. Consumers render stats then the
description in the ability menu's inline tooltip.

## Discovery

`AbilityDiscovery` (stable package `...discovery`) is the consumer-facing read
side - never `ModList.isLoaded` for ability data:

| Call | Answers |
|---|---|
| `isReady()` | false until `NewRegistryEvent` constructed the registry |
| `presence(id)` | `NOT_READY` / `INERT_MISSING` / `AVAILABLE` |
| `isRegistered(id)` / `isResolvable(id)` | registered; registered **and** has an activation handler |
| `get(id)` / `getIfAvailable(id)` | the overlay-merged definition, or empty |
| `all()` / `entries()` / `byCategory(...)` / `byTag(...)` | enumeration; `entries()` carries ids (definitions are value-equal records) |

A saved reference to an absent provider's id resolves to `INERT_MISSING`: the
consumer renders a diagnosed inert slot and preserves the raw id. Before the
registry exists, presence is `NOT_READY` - render a placeholder, never a flash
of empty.

### Discovery reads in consumers

The hotbar's crosshair hint lookup shows the guarded `get` pattern - an
unknown definition never hints, fail-closed like every client-side gate:

```java
public static @Nullable UUID forActivation(ResourceLocation abilityId) {
    var definition = AbilityDiscovery.get(abilityId).orElse(null);
    return hintFor(definition, crosshairEntity());
}
```

Source: ability-hotbar, src/main/java/org/bitwisemadness/abilityhotbar/client/TargetHints.java

Core's own fixture pins the discovery view against overlays: the merged
definition is what every lookup returns, and presence semantics never move:

```java
AbilityDefinition fromGet = AbilityDiscovery.get(SKILL).orElseThrow();
assertEquals("tensura.skill.overlayed", fromGet.displayNameKey());
assertEquals(Map.of("k", "v", "k2", "v2"), fromGet.data());

assertEquals(fromGet, AbilityDiscovery.entries().get(SKILL),
        "the id-aware enumeration must show the same merged value");
assertTrue(AbilityDiscovery.all().contains(fromGet));
assertEquals(PresenceState.AVAILABLE, AbilityDiscovery.presence(SKILL),
        "overlays never change id or presence semantics");
```

Source: ability-core, src/test/java/org/bitwisemadness/abilitycore/registry/DefinitionOverlaysTest.java

## Datapack overrides

A datapack overrides parts of a **code-registered** definition by id, without a
second registry or any change to id sync. The overlay rides NeoForge registry
data maps attached to the built-in `ability_core:abilities` registry (ADR-001).

### File location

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

Source: ability-core, docs/datapack-overrides.md (the schema example; no
repository in the ecosystem ships an overlay JSON under
`src/main/resources/data/` today, so the documented schema is the working
example)

Each value is a **partial definition** in exactly `AbilityDefinition`'s JSON
shape (`display_name`, `icon`, `category`, `activation_type`, `costs`,
`consumption_strategy`, `amount_resolver`, `tags`, `data`, `stats`) - every
field optional. `costs` is an array of `{"resource": ..., "amount": ...}`
entries; `consumption_strategy` and `amount_resolver` are names resolving
through their registries (see [Resources and
Consumption](Resources-and-Consumption)); `stats` is an ordered array of
`{"label": ..., "value": ...}` entries; the legacy single `cost` object is
rejected with an error.

### Merge rules (applied at lookup)

| Field | Rule |
|---|---|
| `display_name`, `icon`, `category`, `activation_type`, `costs`, `consumption_strategy`, `amount_resolver` | present → **replaces** the base; absent → base kept |
| `tags`, `stats` | present → **replaces** wholesale (never a union; `stats` keeps overlay order); absent → base kept |
| `data` | **merged per-key**: base keys kept, overlay keys win conflicts |

- An overlay that changes nothing is legal (an empty value is a no-op).
- An overlay **cannot resurrect a removed ability**: values naming unregistered
  ids are dropped with an error in the log; lookup only ever *modifies* a base.
- Lookups are **live**: `AbilityDiscovery` and the activation pipeline read the
  overlay on every access, so `/reload` takes effect on the next lookup - no
  listener, no cache, no restart.
- The overlay **syncs to clients** (network codec, non-mandatory), so menus
  render the same merged definitions the server validates and charges against.
- Because the pipeline reads the merged view, a datapack-adjusted `costs` list
  is what gets validated and charged, and a datapack-adjusted
  `accepted_targets` is what gates targeting.

### Scope

- The Java type (`DefinitionOverlay`) is **internal** - the JSON schema above is
  the contract.
- Precedence: overlays are the datapack layer (layer 5 of the
  [Configuration](Configuration) ladder) - server config and code clamps still
  sit above them.
- Verification: unit fixtures cover schema, merge rules and the discovery view;
  the live end-to-end (drop a JSON, `/reload`, see it in the menu and on the
  client) is issue #12's documented dev-run check.

## Related

- [Getting Started](Getting-Started) - registration wiring
- [Api Surface](Api-Surface) - the `AbilityDefinition` record and `AbilityRegistries` signatures
- [Resources and Consumption](Resources-and-Consumption) - `costs`, strategies and resolvers named by a definition
- [Targeting and Eligibility](Targeting-and-Eligibility) - how `data.accepted_targets` gates a request
- [Availability and Projections](Availability-and-Projections) - stats and description presentation
