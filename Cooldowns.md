# Cooldowns
> **Audience:** developer

Exactly one cooldown owner per ability, declared once. Dual or malformed
declarations fail loudly at declaration time — the dual-owner state is
unconstructible. Canonical source: [docs/api-surface.md](https://github.com/HexaHexes/ability-core/blob/main/docs/api-surface.md)
(cooldown contract, REQ-CORE-05) and ADR-002.

## Ownership

Declare through `CooldownOwners` (stable `api` package):

| Owner | Declared by | Checked by | Reaching the client |
|---|---|---|---|
| `NATIVE` (default) | `declareNative(id)` (+ optional `NativeProjection`) | the provider's own pipeline | the provider's **own** sync; core sends nothing |
| `EXTERNAL` (the default fixed-cooldown handler for a whole ability) | `declareExternal(id, ticks[, tracker])` | `ExternalCooldownStep`, pre-activation (`REFUSED_COOLDOWN`), start post-activation | a consumer snapshot payload (ADR-003) or the overlay tuple — still no core packet |
| `HANDLER` | `declareHandler(id, handler)` | `ExternalCooldownStep` through the `CooldownHandler`, asked with the **whole request** (slot/mode context); **core never starts it** | the provider's own sync, like `NATIVE` (core sends nothing) |

Declaration rules enforced in the constructors:

- `EXTERNAL` requires a positive duration and a tracker; it forbids a projection
  (core's tracker is the answer source).
- `NATIVE` forbids a core tracker (the provider owns its state); a projection is
  optional and is a function, not state.
- `HANDLER` requires a handler and forbids a tracker, projection or duration —
  the handler answers alone.
- A second declaration for one id throws `IllegalStateException`.

```java
CooldownOwners.declareNative(id);                      // provider owns everything
CooldownOwners.declareNative(id, (abilityId, player) -> remainingTicks); // read-through
CooldownOwners.declareExternal(id, 100L);              // core-tracked, built-in store
CooldownOwners.declareExternal(id, 100L, tracker);     // provider-supplied tracker
CooldownOwners.declareHandler(id, handler);            // request-aware gate
```

`ownerOf(id)` fail-closes to `NATIVE` for undeclared ids (gates refuse first).

## Reads

Go through `CooldownContract` — never through a provider class:

- `remaining(abilityId, player)` → `Optional<Duration>`; one tick is 50 ms.
- `isOnCooldown(abilityId, player)` → true only while an affirmative answer says
  the ability is cooling; **unknown is never a cooldown claim**.

| Owner | Answer |
|---|---|
| `EXTERNAL` | the declared tracker — the same store the pipeline gate reads, so gate and query can never disagree |
| `NATIVE` with projection | the provider's own remaining *exactly* — core stores the function, never the state (nothing to re-sync) |
| `NATIVE` without projection | unknown (`Optional.empty()`): never a guessed "ready", never a claimed cooldown |
| `HANDLER` | unknown here too — the answer depends on the request; ask `CooldownOwners.handlerFor(id)` with the request instead |

## Start sites

- The contract has **no public `start`**. Core's single start site is the
  pipeline's post-activation `ExternalCooldownStep.startExternalCooldown` —
  never at initiation (ISS starts cooldowns inside `castSpell`).
- `HANDLER` cooldowns never start in core at all: the domain starts them at its
  native moment (the single-start rule extends to the handler).
- A second start site would break native start timing (AC2/AC4).

## Packets and persistence

- **No duplicate packets**: core's compiled payload inventory is serverbound
  intent only, pinned mechanically by `SyncContractTest`
  (`corePayloadInventoryIsServerboundIntentOnly`) and inventoried in
  [Sync and Payloads](Sync-and-Payloads). Client cooldown rendering reads the
  overlay tuple, never this facade.
- **Persistence** (core#16): core-owned `EXTERNAL` cooldowns are **not
  persisted** — the built-in store recomputes from runtime state and clears on
  restart (recorded in `CooldownTracker`'s javadoc). Tying them to persisted
  resource state, if ever required, is filed as its own issue.

## Related

- [Activation Pipeline](Activation-Pipeline) — where the COOLDOWN phase sits
- [Availability and Projections](Availability-and-Projections) — how remaining cooldown reaches the bar
- [Sync and Payloads](Sync-and-Payloads) — why no cooldown packet exists
