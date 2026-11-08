# Availability and Projections
> **Audience:** developer

Everything a consumer renders about an ability without asking a provider class:
the overlay tuple, icons, unlocks, modes, menu presentation. One discipline
holds them all - **never guess**: an absent metric is reported as unknown, and
unknown renders as *nothing to show*, never as a fabricated value.

## Overlay contract (REQ-HOT-08)

The bar renders an ability's cooldown/cost/availability overlay from one
provider-neutral tuple, `AbilityAvailability`, and never from a provider class:

| Metric | Type | Meaning |
|---|---|---|
| `cooldown` | `Metric<Double>` | cooldown progress `0..1` (0 = ready), or `Metric.unknown()` |
| `cost` | `Metric<ResourceCost>` | declarative resource cost, or `Metric.unknown()` - for multi-cost abilities the provider's single representative entry, or unknown |
| `availability` | `AvailabilityState` | `Available` / `Unavailable(reason)` / `Unknown` |

- **Option-typed, never a wrong value.** A provider that does not expose a
  metric returns `Metric.unknown()` (or `AvailabilityState.Unknown`) and the
  overlay renders *no overlay* for it - never a guessed grey-out or a zeroed
  cooldown. `Metric.known(0.0)` means "ready"; `Metric.unknown()` means "we
  cannot tell" - deliberately distinct. `AbilityAvailability.allUnknown()` is
  the synthetic no-metric tuple.
- **Providers** map their *already-synced* native state into the tuple once, at
  `AvailabilityProvider.availabilityFor(...)`. Read only synced or
  contract-synced values (the client never holds authority); return `unknown`
  for any metric you do not expose.
- **Consumers** look up `AvailabilityProviders.availabilityFor(player, id)`.
  `Optional.empty()` (no provider declared) means render no overlay - never
  crash. A provider returning `null` is logged and degraded to `allUnknown()`.
- **Side discipline**: the tuple is client-renderable but server-authoritative
  in origin; providers must not mutate state or derive authority the client was
  not given.

Declaration: `AvailabilityProviders.declare(...)` per ability - extension
point 5. `Affordability.toAvailability()` maps a resource verdict into the
availability slot (`SUFFICIENT` → available, `INSUFFICIENT` → unavailable with
reason `insufficient_<resourceId>`, `UNKNOWN` → unknown).

## Icon projection (core#62)

`AbilityDefinition.iconId` is static per definition - one texture for every
player. A provider whose icon varies with *player* state projects it through
`IconProviders`: `declare(id, provider)` / `iconFor(player, id)` / `has` /
`remove`, one provider per id (duplicates fail loudly).

Resolution order - deterministic, never null, never throws:

1. a provider is present and returns a value → that value;
2. else the definition's static `icon`;
3. else the consumer's own placeholder.

Client render-time and client-state only: `iconFor` reads already-synced state;
declaring a provider never triggers or requires a server sync. Icons are
display-only - no payload, no server trust. A provider that throws or returns
null is caught, logged **once per ability** (render time calls it every frame),
and resolution continues at step 2.

## Unlock contract (issues #116/#117)

"Does this player have this ability?" is a provider-declared, option-typed
query - the `AvailabilityProviders` mirror with a boolean answer:

| Piece | Shape |
|---|---|
| Declaration | `AbilityUnlocks.declare(abilityId, provider)` at mod setup - exactly one provider per id, duplicates fail loudly |
| Query | `AbilityUnlocks.isLearned(player, abilityId)` → `Optional<Boolean>`: `true` learned, `false` not, **empty = unknown** (undeclared id, abstaining provider, or a null-returning violation - logged once) |
| Provider | `UnlockProvider.learnedFor(player, id)` - upstream types live inside implementations only; no signature names another mod |

**Unknown stays unknown**: consumers render and validate `empty` as unknown,
never a guessed boolean. Providers answer *live* (the query never caches), act
on their upstream's own learn/unlock events as the side-effect half, and
reconcile at login so event-less mutation paths (commands, datapack resets) are
corrected. Core stores the provider function, never learned state - no payload
in v1: upstream learned state is client-readable today, so a provider that
cannot answer client-side abstains to unknown rather than core syncing a second
copy.

**Scope**: learned/unlearned only; the locked-list read is deferred until its
semantics are pinned.

## Ability modes (issue #113)

Three layers own three different mode facts: the provider owns the
authoritative live mode (transitions, learned sets, effects), the consumer owns
the per-slot mode *setting* and keybind UX, and core owns the provider-neutral
contract - declaration, projection, request/intent shapes.

- **Declaration**: `AbilityModes.declare(abilityId, List<Mode>)` at setup - `Mode(id, nameKey)`, ordered, first = default, one declaration per id.
- **Live state**: `ModeOwners.declareNative(id[, projection])` read through
  `ModeContract.currentMode(player, id)` - core stores the function, never the
  state; undeclared or projection-less abilities answer empty (unknown, never a
  guessed mode).
- **Activation context**: `ActivationRequest.modeContext()` - advisory, like
  the target hint - travels on the wire as `ActivateAbilityPayload`'s mode field
  (channel version 3). Providers validate it against their own declared modes.
- **Mode-change intent**: `ModeChangeRequest(abilityId, slotContext[, barId])` routed
  through `ModeChangeHandlers.run(...)` - a mode change never charges, cools
  down or casts, and an unclaimed id refuses `REFUSED_NO_ADAPTER`. Core routes,
  consumers send, and the sender applies its state update only on ACTED. The
  optional `barId` names the hotbar bar the cycling slot lives on (the menu's
  row pill sends its tab's bar); **null = the player's active bar**, the mode
  keybind's own target, and the shape every pre-bar producer keeps.
- **Client sync**: declarations run at mod construction on both sides, so client
  reads need no payload; core sends no game data today and no dedicated modes
  payload exists by design.

## Menu presentation (core#122)

- `PresentationProviders.declare(id, provider)` - exactly one provider per
  ability; `present(player, id)` answers an `AbilityPresentation` or **empty**
  ("render the base row unchanged"). Undeclared ids and null-degrading providers
  never guess and never crash.
- Fields: ordered `PresentationField(labelKey, Kind, value, progress)` with
  `Kind { TEXT, PROGRESS }` - provider-owned label keys, display-only values,
  progress validated to 0..1; declaration order is presentation order.
- `Toggle(enabled)` present = the ability is togglable; the consumer's
  Enable/Disable control executes through the **existing activation pipeline**
  (`ActivateAbilityPayload`, `source = menu`, `NO_SLOT`) - no new intent type,
  every gate stays the authority.
- Stats and description: `AbilityDefinition.stats` is the ordered menu list
  (labels are provider-owned translation keys, values are literal display text
  and never parsed into anything authoritative); `description()` reads the
  formal `data.description` slot - there is deliberately no second source.

## Related

- [Sync and Payloads](Sync-and-Payloads) - why declarations need no payload and how state reaches the client
- [Cooldowns](Cooldowns) - what the cooldown metric reads
- [Resources and Consumption](Resources-and-Consumption) - what the cost metric reads
- [Targeting and Eligibility](Targeting-and-Eligibility) - refusals that surface as unavailable
