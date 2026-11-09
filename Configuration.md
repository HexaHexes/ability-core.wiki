# Configuration
> **Audience:** developer

The shared configuration contract every repository in the ecosystem adopts, so
consumers implement one pattern instead of five (issue #9). Reference
implementation: `CoreConfig` + `ConfigDiagnostics` in core. Canonical source:
[docs/config.md](https://github.com/HexaHexes/ability-core/blob/main/docs/config.md).

## Precedence - the ladder

Values resolve in this order; the first layer that carries a *valid* value wins:

| # | Layer | Mechanism | Owner |
|---|---|---|---|
| 1 | Safety constraints | code-level clamps (never config) | the mod |
| 2 | Gamerules | `/gamerule` runtime toggles | server operator |
| 3 | World overrides | `<world>/serverconfig/<modid>-server.toml` | server operator, per world |
| 4 | Server config | `<modid>-server.toml` (auto-synced) | server operator |
| 5 | Datapack defaults | `data/<namespace>/<modid>_config/` | datapack authors |
| 6 | Built-in fallback | the spec's default | the mod |

A lower layer never widens a higher one: a datapack default cannot exceed the
server config's ceiling, and no layer can exceed a code clamp. Datapack ability
overlays sit at layer 5 too - see [Definitions and Datapack
Overrides](Definitions-and-Datapack-Overrides).

### The review rule: CLIENT never authorizes

**Client preferences can never widen a server restriction.** CLIENT values are
not on the ladder at all - they are display and layout only: bar position,
opacity, visibility, notices. A PR that reads a CLIENT value inside a server
decision is rejected on review. When a value exists on both sides (the hotbar's
slot count is the worked example), the CLIENT value is a *preference clamped
by* the SERVER ceiling - never a peer of it.

## Sides

- **SERVER** - `<modid>-server.toml`, auto-synced to clients (the **only**
  authority channel), per-world overridable via `<world>/serverconfig/`. Server
  policy and ceilings live here.
- **CLIENT** - `<modid>-client.toml`, never synced, never policy. Display and
  layout preferences only.
- **No gameplay value in COMMON or STARTUP sections**: policy that affects play
  must be SERVER so it syncs and re-validates server-side.
- The datapack layer stays mod-owned per repository:
  `data/<namespace>/<modid>_config/`.

Register both specs from the mod constructor - the CLIENT spec simply never
loads on a dedicated server:

```java
modContainer.registerConfig(ModConfig.Type.SERVER, SERVER_SPEC, "<modid>-server.toml");
modContainer.registerConfig(ModConfig.Type.CLIENT, CLIENT_SPEC, "<modid>-client.toml");
```

Core's own constructor is the reference - both specs registered from common
code:

```java
public AbilityCore(IEventBus modBus, ModContainer modContainer) {
    // Reference SERVER + CLIENT registration for the config contract
    // (issue #9; docs/config.md): SERVER is the authority channel, the
    // CLIENT spec simply never loads on a dedicated server.
    modContainer.registerConfig(ModConfig.Type.SERVER, CoreConfig.SERVER_SPEC, "ability_core-server.toml");
    modContainer.registerConfig(ModConfig.Type.CLIENT, CoreConfig.CLIENT_SPEC, "ability_core-client.toml");
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/AbilityCore.java

## Core's options

| File | Key | Type | Default | Reader |
|---|---|---|---|---|
| `ability_core-server.toml` | `diagnostics.refusalLog` | `once-per-key` / `every` / `off` | `once-per-key` | `EligibilityChain` (live, per refusal) |
| `ability_core-server.toml` | `diagnostics.malformedPayloadLog` | `once-per-key` / `every` / `off` | `once-per-key` | `ActivateAbilityPayload` (live, per dropped payload) |
| `ability_core-server.toml` | `gameplay.healthCostsCanKill` | boolean | `true` | `BuiltinResources.healthCheck` (live, per health check) |
| `ability_core-server.toml` | `gameplay.disabledResources` | list of ids | `[]` | `ResourceChargeStep` (live, per priced entry) |
| `ability_core-server.toml` | `gameplay.integralCostRounding` | `ceil` / `floor` / `nearest` | `ceil` | `BuiltinResources` integral helpers (live, per charge/refund) |
| `ability_core-server.toml` | `gameplay.persistExternalCooldowns` | boolean | `false` | `CooldownOwners.CoreCooldownTracker` (write at start, read at login) |
| `ability_core-server.toml` | `menu.undeclaredAbilities` | `visible` / `hidden` | `visible` | `VisibilityHandlers.visible` (live, per menu read) |
| `ability_core-server.toml` | `targeting.maxAreaRadius` | number, 1..4096 | `64` | `TargetValidationStep` (live, per area hint) |
| `ability_core-server.toml` | `network.activationRatePerSecond` | integer, 0..1000 | `0` (unlimited) | `ActivateAbilityPayload.handle` (live, per payload) |
| `ability_core-client.toml` | `diagnostics.playerNotices` | boolean | `true` | consumers' client code (core renders nothing; the reference CLIENT shape) |

**Layer-1 clamps (code, never config):** a target-hint param string over 512
characters is dropped before it is parsed, and every ranged key above carries
a spec range the platform clamps into - no layer can widen either. Keys
consumed *at registration* cannot be config at all: NeoForge loads configs
after `RegisterEvent`, so a value read while a definition is baked would
never apply (the precedence ladder's reason for keeping those in datapacks
or code).

`diagnostics.refusalLog` controls how eligibility refusals reach the debug log:
`once-per-key` (default; one line per key per chain instance, repeats suppressed
until a bounded 1024-key set clears on overflow), `every` (each press - for
debugging a stuck activation), `off`. Permitted requests are never logged.
The spec keys, verbatim:

```java
/** How eligibility refusals reach the debug log (server-set, synced). */
public static final ModConfigSpec.EnumValue<RefusalLogMode> REFUSAL_LOG =
        SERVER.comment("Eligibility refusal debug logging: once-per-key suppresses repeats "
                        + "(default), every logs each refusal, off logs none.")
                .defineEnum(REFUSAL_LOG_KEY, RefusalLogMode.ONCE_PER_KEY);

/** Client preference: surface diagnostics notices to the player. */
public static final ModConfigSpec.BooleanValue PLAYER_NOTICES =
        CLIENT.comment("Show diagnostics notices (e.g. an invalid config value) in-game. "
                        + "Client preference only - never feeds a server decision.")
                .define(PLAYER_NOTICES_KEY, true);
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/config/CoreConfig.java

`diagnostics.playerNotices` is the reference CLIENT shape: a consumer that
surfaces in-game notices reads this flag (or its own copy) client-side.

## Diagnostics - loud but safe

`ConfigDiagnostics.readOrDefault(key, read, default)` is the read shape: a
throwing or null value is reported at **WARN with the key and what came back**,
replaced by the default, and offered to the player-notice hook - never thrown,
never mutating the file. NeoForge's own load-time correction stays the
authority; the helper observes, it does not fight. The method, verbatim:

```java
public static <T> T readOrDefault(String key, Supplier<T> rawValue, T defaultValue) {
    T raw;
    try {
        raw = rawValue.get();
    } catch (RuntimeException e) {
        report(key, "unreadable (" + e + ")", defaultValue);
        return defaultValue;
    }
    if (raw == null) {
        report(key, "null", defaultValue);
        return defaultValue;
    }
    return raw;
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/config/ConfigDiagnostics.java

Core's own reader routes through it - the live-read reload demonstration:

```java
public static RefusalLogMode refusalLogMode() {
    return ConfigDiagnostics.readOrDefault(REFUSAL_LOG_KEY, () -> REFUSAL_LOG.get(),
            RefusalLogMode.ONCE_PER_KEY);
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/config/CoreConfig.java

**Player-notice hook**: consumers that surface in-game notices call
`ConfigDiagnostics.setNoticeSink(...)` once at client init with their own
renderer. Core renders nothing; without a sink the diagnostic is log-only. The
sink receives an English message - map it to a translation key on your side if
you display it.

### Loud file inspection (REQ-CFG-03)

`ConfigDiagnostics.inspectFile(spec, path, source)` re-reads the file
(parse-only - **never writes, never deletes**, unknown keys intact) and logs at
**WARN**:

- every key the spec does not define: `Config <file> contains unknown key <key> -
  ignored, never removed`;
- every value the spec corrects, with key and offending value: `Config <file>
  key <key> holds an invalid value (<bad>); corrected to (<value>) (<action>)`.
  Out-of-range values clamp into range (999 in a 1..18 spec becomes 18);
  unreadable values reset to the default.

Core wires this for its own specs from `ModConfigEvent.Loading` and
`ModConfigEvent.Reloading`; consumers copy the same one-liner for theirs.
Inspection never throws, and core ships **no config rewriter** - NeoForge is the
only writer of a config file. The two logging halves, verbatim:

```java
public static void reportUnknownKeys(ModConfigSpec spec, CommentedConfig raw, String source) {
    Set<String> defined = new HashSet<>();
    collectLeafPaths(spec.getValues(), List.of(), defined);
    for (String key : unknownKeys(raw, List.of(), defined)) {
        LOGGER.warn("Config {} contains unknown key {} - ignored, never removed", source, key);
    }
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/config/ConfigDiagnostics.java

```java
public static int correctAndLog(ModConfigSpec spec, CommentedConfig raw, String source) {
    return spec.correct(raw, (action, path, oldValue, newValue) -> {
        if (oldValue == null || newValue == null) {
            return; // missing key or removal - normal load behaviour
        }
        LOGGER.warn("Config {} key {} holds an invalid value ({}); corrected to {} ({})",
                source, String.join(".", path), oldValue, newValue, action);
    });
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/config/ConfigDiagnostics.java

## Reload handling

1. **Read live, never cache.** `ConfigValue.get()` is cheap; the next read after
  `ModConfigEvent.Reloading` returns the new value. Core's readers are all live
  (`CoreConfig.refusalLogMode()` reads the knob on every eligibility refusal).
2. **If you must cache** (a parsed structure, a derived index), re-derive it in
  a `ModConfigEvent.Reloading` handler for your spec. Never keep a stale
  derived value past a reload.

## Migration policy (REQ-CFG-03)

The hard rule: **never fatal, always per-value** - a config problem costs one
value (defaulted, logged), never a crash and never a silently mutated
preference; a wholly corrupt file falls back to full defaults with one loud
error.

- **TOML specs (what ships today)** need no `schema_version`: across a mod
  version bump NeoForge keeps every value whose key still exists, fills new keys
  with defaults, and leaves removed ("obsolete") keys untouched on disk - which
  `inspectFile` reports by key name instead of anyone deleting them.
- **Custom formats we own** (none ship today) must carry `schema_version`, a
  `migrate()` that preserves user-set values, obsolete-key reporting through the
  shared log format, and the same never-fatal rule.
- When a legacy custom file needs converting, use a one-shot command - never a
  silent in-place rewrite.
- Datapack-layer values are world-owned and replaced wholesale by design - out
  of migration scope.

## Adoption checklist

1. Register **both** specs from the mod constructor via
  `ModContainer.registerConfig(Type, SPEC, "<modid>-<side>.toml>")`.
2. SERVER keys are ceilings/policy; CLIENT keys are display/layout - nothing
  else.
3. Pass the review rule: no server decision reads a CLIENT value.
4. Route reads through `ConfigDiagnostics.readOrDefault`.
5. Read live, or re-derive on `Reloading` - never keep a stale cache.
6. If you surface notices, wire `ConfigDiagnostics.setNoticeSink` client-side.
7. Keep gameplay values out of COMMON/STARTUP sections.
8. Document every key, default and file in your README/config docs.
9. Manual check: hand-edit an invalid value into the TOML → default applied,
  WARN names the key, the game continues.

## Related

- [Api Surface](Api-Surface) - the `config` package's stability listing
- [Targeting and Eligibility](Targeting-and-Eligibility) - the refusal log this config tunes
- [Sync and Payloads](Sync-and-Payloads) - SERVER config is the only auto-synced authority
- [Definitions and Datapack Overrides](Definitions-and-Datapack-Overrides) - the datapack layer's place in the ladder
