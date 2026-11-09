# Versioning and Breaking Changes
> **Audience:** developer

What counts as stable, what counts as breaking, and how consumers pin the
artifact. Canonical source: [docs/api-surface.md](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md)
(Supported packages, Breaking change definition, Dependency coordinates).

## Supported packages

The table below is the stability listing; [Api Surface](Api-Surface) restates it
with every extension point and its exact signatures.

| Package | Stability | Purpose |
|---|---|---|
| `org.bitwisemadness.abilitycore.api` | **Stable** - public API | the data types and registries this wiki documents: definitions, activation request/result types, `TargetContext`, resource pairs, strategies, pricing, overlay/icon/cooldown contracts, modes, unlocks, presentation |
| `org.bitwisemadness.abilitycore.registry` | **Stable** - public API | `AbilityRegistries` (registry key + `registry()` + `isReady()`) |
| `org.bitwisemadness.abilitycore.discovery` | **Stable** - public API | `AbilityDiscovery` (presence, enumeration, filtering) |
| `org.bitwisemadness.abilitycore.activation` | **Stable** - public API | `ActivationPipeline`, `ActivationHandler`, `ActivationHandlerRegistry`, `EligibilityChain`, `EligibilityRule`, `ExternalCooldownStep`, `ResourceChargeStep`, `TargetResolver`, `TargetValidationStep` |
| `org.bitwisemadness.abilitycore.sync` | **Stable** - public API | `ActivateAbilityPayload`, `NetworkRegistration`, `AbilitySyncNeededEvent`, `SyncEventWiring` |
| `org.bitwisemadness.abilitycore.interop` | **Supported (optional integration)** | `leylines.LeyLinesResources` - the only package allowed to reference an optional upstream mod, exclusively behind the `ModList` gate, with no public signature naming an upstream type |
| `org.bitwisemadness.abilitycore.config` | **Stable** - public API | `CoreConfig` (reference SERVER/CLIENT specs, `RefusalLogMode`), `ConfigDiagnostics` (loud-but-safe reads, notice hook) |

**Everything not listed above is internal and subject to change without
notice.**

Two CI leak gates enforce the boundary (both fail the build on a hit):

- `ApiLeakGateTest` - the *upstream* boundary: scans compiled class files of all
  supported packages for byte-level references to upstream mod types. `ModList`
  is forbidden in `discovery` and `registry`, allowed in `api` solely for
  declaration-time optional gates (`declare(..., requiredModId)`).

```java
private static final String[] UPSTREAM_FORBIDDEN = {
        "io/redspace/ironsspellbooks/",
        "io/github/manasmods/",
        "net/bettercombat/",
        "net/kayn/better_spellcasting/",
        "zone/moddev/mc/skysleylines/",
};

/** ModList - forbidden where the core#14 AC applies (see class javadoc). */
private static final String[] MODLIST_NEEDLE = {"net/neoforged/fml/ModList"};
```

Source: ability-core, src/test/java/org/bitwisemadness/abilitycore/ApiLeakGateTest.java

- `ApiSurfaceSignatureGateTest` - the *internal* boundary: walks every
  consumer-facing signature (public/protected members, supertypes, generics) in
  the supported packages and fails on any type outside the supported set.
  Signatures only, deliberately: internal types in method *bodies* are
  implementation, not surface.

## What is breaking

A change is **breaking** if it removes or changes the signature of any public
method, record component, enum constant, or field in the packages listed above;
or if it changes the wire format of any registered payload (version string must
be bumped and shipped to both sides together).

Breaking changes require:

1. The `breaking` label on the PR - CI's version-bump check forces a major or
  minor version bump, never a patch.
2. One minor cycle of `@Deprecated` with a replacement before removal (except
  for pre-1.0 alphas where direct removal is permitted).

Repo rule: patch releases must not move consumer-visible contracts. The same
discipline covers payload codecs - see the [version-bump
checklist](Sync-and-Payloads#version-bump-checklist).

## Dependency coordinates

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

Source: ability-core, docs/api-surface.md (dependency coordinates, verified 2026-11-05)

- Group `org.bitwisemadness.abilitycore` (core's `mod_group_id`), artifact id
  `ability_core`, repository path `HexaHexes/ability-core`.
- `compileOnly`, not `implementation`: core ships as its own mod at runtime, so
  consumers compile against the artifact but never shade it;
  `testImplementation` covers fixtures that reference contract types.
- `mavenLocal()` first is the template idiom for local-publish testing
  (`gpr.user`/`gpr.key` in `~/.gradle/gradle.properties`).
- **Secret scoping**: `GITHUB_TOKEN` must be injected scoped to the Gradle step
  only (never at job level - it silently changes what `actions/checkout` and
  `gh` authenticate as). The org secret `PACKAGE_READ_TOKEN` provides
  cross-repo read access. GitHub returns **404 (not 401)** when credentials are
  missing, so an unauthenticated consumer fails with a message that looks like a
  mistyped coordinate.
- **Version pinning**: consumers pin the exact alpha version they were verified
  against (e.g. `1.0.0-alpha.9`). Bumps are deliberate, never implicit.

### The four consumers (verified 2026-11-05)

| Repo | Exact pin | Status |
|---|---|---|
| `ability-hotbar` | `org.bitwisemadness.abilitycore:ability_core:1.0.0-alpha.15` | live |
| `tensura-iss-integration` | `org.bitwisemadness.abilitycore:ability_core:1.0.0-alpha.9` | live |
| `ability-tensura` (formerly `ability-battlewills`) | `org.bitwisemadness.abilitycore:ability_core:1.0.0-alpha.9` | live |
| `tensura-better-spellcasting-bridge` | none yet | not a build-level consumer; adopts the pattern verbatim when its core-dependent implementation starts |

## Related

- [Home](Home) - overview and canonical doc index
- [Api Surface](Api-Surface) - the packages this policy governs, with signatures
- [Sync and Payloads](Sync-and-Payloads) - wire-format changes and the version-bump checklist
- [Getting Started](Getting-Started) - the consumer-side wiring steps
