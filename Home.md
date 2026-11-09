# Ability Core
> **Audience:** developer

Documented against the 1.0.0-alpha line (exact version: gradle.properties); contracts may move under the breaking policy - see [Versioning and Breaking Changes](Versioning-and-Breaking-Changes).

Ability Core is the shared, provider-independent ability infrastructure for the
Tensura RPG pack: ability registration and metadata, activation request/result
contracts, resource, cooldown, targeting, eligibility and synchronisation
contracts that provider and consumer mods build on. It is deliberately
independent of Tensura, Iron's Spells, Better Combat and Better Spellcasting - upstream-specific behaviour belongs in the consuming adapters.

Platform: Minecraft 1.21.1 / NeoForge 21.1.259 / JDK 21. Mod id `ability_core`,
repo `HexaHexes/ability-core`, branch `main`.

## What core owns

| Area | Contract |
|---|---|
| Definitions | `AbilityDefinition` entries in the core-owned `ability_core:abilities` registry, read through `AbilityDiscovery`, extended by datapack overlays |
| Activation | one server-authoritative path: `ActivationRequest` → `ActivationPipeline` → `ActivationResult` carrying an `ActivationOutcome` |
| Resources | resource pairs (`ResourceProvider` / `ResourceConsumer`), `ConsumptionStrategies`, `AmountResolvers`, refunds |
| Cooldowns | exactly one owner per ability (`CooldownOwners`), read through `CooldownContract` |
| Targeting | `TargetContext` hints the server resolves before any provider runs |
| Eligibility | source-scoped `EligibilityRule`s on the `EligibilityChain` |
| Sync | channel discipline, the `AbilitySyncNeededEvent` lifecycle signal, `ActivateAbilityPayload` |
| Projections | availability overlay, icons, unlocks, modes and menu presentation - all option-typed, never guessed |

Core sends no game data of its own and holds no upstream-mod types; two CI leak
gates enforce both boundaries (see [Versioning and Breaking
Changes](Versioning-and-Breaking-Changes)).

## The four consumers

| Repo | Exact pin | Status |
|---|---|---|
| `ability-hotbar` | `org.bitwisemadness.abilitycore:ability_core:1.0.0-alpha.15` | live |
| `tensura-iss-integration` | `org.bitwisemadness.abilitycore:ability_core:1.0.0-alpha.9` | live |
| `ability-tensura` (formerly `ability-battlewills`) | `org.bitwisemadness.abilitycore:ability_core:1.0.0-alpha.9` | live |
| `tensura-better-spellcasting-bridge` | none yet | not a build-level consumer; adopts the same pattern when its core-dependent implementation starts |

## Dependency coordinates

```groovy
def abilityCore = 'org.bitwisemadness.abilitycore:ability_core:<version>'
compileOnly abilityCore
testImplementation abilityCore
```

Source: ability-core, docs/api-surface.md

`compileOnly`, not `implementation`: core ships as its own mod at runtime, so
consumers compile against the artifact but never shade it. The group is
`org.bitwisemadness.abilitycore`, the artifact id stays `ability_core`, and the
repository is `https://maven.pkg.github.com/HexaHexes/ability-core`. Full
repository block, credentials and secret scoping: [Getting
Started](Getting-Started) and the canonical [dependency
coordinates](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md#dependency-coordinates).
The packages those coordinates buy and the fourteen extension points they
carry: [Api Surface](Api-Surface).

## Pages

- [Home](Home)
- [Getting Started](Getting-Started)
- [Api Surface](Api-Surface)
- [Definitions and Datapack Overrides](Definitions-and-Datapack-Overrides)
- [Activation Pipeline](Activation-Pipeline)
- [Resources and Consumption](Resources-and-Consumption)
- [Cooldowns](Cooldowns)
- [Targeting and Eligibility](Targeting-and-Eligibility)
- [Availability and Projections](Availability-and-Projections)
- [Sync and Payloads](Sync-and-Payloads)
- [Configuration](Configuration)
- [Versioning and Breaking Changes](Versioning-and-Breaking-Changes)
- [_Sidebar](_Sidebar)

## Canonical repository docs

These are the source of truth; the wiki curates them and links back.

- [docs/api-surface.md](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md) - supported packages, extension points, contracts, breaking-change policy, coordinates
- [docs/datapack-overrides.md](https://github.com/HexaHexes/ability-core/blob/main/docs/datapack-overrides.md) - overlay file location, schema, merge rules, scope
- [docs/sync.md](https://github.com/HexaHexes/ability-core/blob/main/docs/sync.md) - channel discipline, payload inventory, version-bump checklist, manual checks
- [docs/config.md](https://github.com/HexaHexes/ability-core/blob/main/docs/config.md) - precedence ladder, sides, diagnostics, migration, adoption checklist
- [agents/REPO.md](https://github.com/HexaHexes/ability-core/blob/main/agents/REPO.md) and [README.md](https://github.com/HexaHexes/ability-core/blob/main/README.md) - repo framing and rules
- [docs/adr/](https://github.com/HexaHexes/ability-core/blob/main/docs/adr/README.md) - architecture decision records referenced throughout
