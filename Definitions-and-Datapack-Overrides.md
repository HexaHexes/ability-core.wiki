# Definitions and Datapack Overrides
> **Audience:** developer

Two halves of one contract: how a definition is declared in code, and how a
datapack rewrites parts of it by id. Canonical source: [docs/api-surface.md](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md)
and [docs/datapack-overrides.md](https://github.com/HexaHexes/ability-core/blob/main/docs/datapack-overrides.md).

## `AbilityDefinition`

A provider-independent value record (`org.bitwisemadness.abilitycore.api`),
registered in the core-owned `ability_core:abilities` registry
(`AbilityRegistries.ABILITY_REGISTRY_KEY`) on your own mod bus via
`RegisterEvent`:

| Component | Meaning |
|---|---|
| `displayNameKey` | translation key for player-facing display (core invents no player strings) |
| `iconId` | static icon referenced by location; null when the provider supplies none — per-player icons go through `IconProviders` |
| `category` | open namespaced vocabulary (e.g. `tensura:magic`), never a closed enum |
| `activationType` | `INSTANT` / `CHARGED` / `CHANNELLED` / `TOGGLE`; `UNKNOWN` is permitted in data and refused at activation |
| `costs` | declared `ResourceCost` entries (`resourceId` + `amount`), empty when the provider owns costs without declaring them; validated all-or-nothing |
| `consumptionStrategy` | registered strategy name (`all`, `random`, `in_order` or an addon's), resolved at registration — unknown fails loudly |
| `amountResolver` | registered amount resolver name (`static` default), resolved at registration — unknown fails loudly |
| `tags` | open flat vocabulary for filtering (set-based, never a union with anything) |
| `data` | open string key/value slots; the `description` key is the formal description slot read through `description()` |
| `stats` | ordered menu stats (`labelKey` + `value`); declaration order is presentation order |

Rules:

- Immutability: `costs`, `tags`, `data` and `stats` are defensively copied at
  construction; blank keys, blank tags, negative or non-finite amounts throw.
- `validateOrThrow(id)` is the registration-time gate (wired as the registry's
  `onAdd` callback, which also runs on client-side sync rebuilds — both sides
  validate identically).
- The definition codec **rejects** the legacy single `cost` object with an error
  naming the replacement key `costs`; silently ignoring it would turn a
  datapack's cost change into a no-op.

## Discovery

`AbilityDiscovery` (stable package `...discovery`) is the consumer-facing read
side — never `ModList.isLoaded` for ability data:

| Call | Answers |
|---|---|
| `isReady()` | false until `NewRegistryEvent` constructed the registry |
| `presence(id)` | `NOT_READY` / `INERT_MISSING` / `AVAILABLE` |
| `isRegistered(id)` / `isResolvable(id)` | registered; registered **and** has an activation handler |
| `get(id)` / `getIfAvailable(id)` | the overlay-merged definition, or empty |
| `all()` / `entries()` / `byCategory(...)` / `byTag(...)` | enumeration; `entries()` carries ids (definitions are value-equal records) |

A saved reference to an absent provider's id resolves to `INERT_MISSING`: the
consumer renders a diagnosed inert slot and preserves the raw id. Before the
registry exists, presence is `NOT_READY` — render a placeholder, never a flash
of empty.

## Datapack overrides

A datapack overrides parts of a **code-registered** definition by id, without a
second registry or any change to id sync. The overlay rides NeoForge registry
data maps attached to the built-in `ability_core:abilities` registry (ADR-001).

### File location

```text
<data pack>/data/<namespace>/data_maps/ability_core/abilities/<overlay name>.json
```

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

Each value is a **partial definition** in exactly `AbilityDefinition`'s JSON
shape (`display_name`, `icon`, `category`, `activation_type`, `costs`,
`consumption_strategy`, `amount_resolver`, `tags`, `data`, `stats`) — every
field optional. `costs` is an array of `{"resource": ..., "amount": ...}`
entries; `stats` is an ordered array of `{"label": ..., "value": ...}` entries;
the legacy single `cost` object is rejected with an error.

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
  overlay on every access, so `/reload` takes effect on the next lookup — no
  listener, no cache, no restart.
- The overlay **syncs to clients** (network codec, non-mandatory), so menus
  render the same merged definitions the server validates and charges against.
- Because the pipeline reads the merged view, a datapack-adjusted `costs` list
  is what gets validated and charged, and a datapack-adjusted
  `accepted_targets` is what gates targeting.

### Scope

- The Java type (`DefinitionOverlay`) is **internal** — the JSON schema above is
  the contract.
- Precedence: overlays are the datapack layer (layer 5 of the
  [Configuration](Configuration) ladder) — server config and code clamps still
  sit above them.

## Related

- [Getting Started](Getting-Started) — registration wiring
- [Resources and Consumption](Resources-and-Consumption) — `costs`, strategies and resolvers named by a definition
- [Targeting and Eligibility](Targeting-and-Eligibility) — how `data.accepted_targets` gates a request
- [Availability and Projections](Availability-and-Projections) — stats and description presentation
