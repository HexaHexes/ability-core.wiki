# Sync and Payloads
> **Audience:** developer

Core owns the channel discipline and the lifecycle signal; consumers own their
payloads and answer the signal with state (ADR-003, ADR-011). Canonical source:
[docs/sync.md](https://github.com/HexaHexes/ability-core/blob/main/docs/sync.md).

## Channel discipline

One registrar per mod: `event.registrar(modid).versioned(N).optional()`.
Core's channel is at version **3** (1: baseline; 2: target hint, core#69;
3: mode context, issue #113).

- `optional()` tolerates channel **absence** (one side lacks the mod) but never
  **version skew** — a mismatched version disconnects at negotiation
  (`NetworkComponentNegotiator`); it never misparses.
- Client→server payloads are **requests only**; the server answers state
  mutations with a snapshot (accepted: the mutated state; rejected: the current
  state — "rejection re-sends the snapshot").
- Core itself sends no game data: it fires `AbilitySyncNeededEvent`
  (`SyncEventWiring`: LOGIN, RESPAWN, DIMENSION_CHANGE) and consumers answer it
  with a full snapshot.

```java
// one registrar per mod, same idiom
event.registrar(modid).versioned(N).optional();
```

`AbilitySyncNeededEvent` is fired server-side on the NeoForge game bus with
`player()` and `reason()` accessors (`Reason.LOGIN`, `RESPAWN`,
`DIMENSION_CHANGE`); listen for it there and send your state payloads.

## Payload inventory

| Payload | Direction | Answered/fired when | Owner | Size notes |
|---|---|---|---|---|
| `BarStateSnapshotPayload` | playToClient | `AbilitySyncNeededEvent` (login/respawn/dimension) **and** after every assignment/selection/switch request — accepted *or* rejected | `tensura-ability-hotbar` | `BarState` codec: schema version + bar ids + assignments (max 18 slots/bar) + selection; a few hundred bytes |
| `SelectSlotPayload` | playToServer | Ctrl+wheel slot intent | `tensura-ability-hotbar` | one var-int |
| `SwitchBarPayload` | playToServer | Alt+wheel / Alt+digit bar intent | `tensura-ability-hotbar` | one resource location |
| `AssignAbilityPayload` | playToServer | menu assign / replace / clear | `tensura-ability-hotbar` | slot + ability id + bar id |
| `ActivateAbilityPayload` | playToServer | slot activation (Ctrl+digit / G), carrying the optional target hint and the slot's mode | **core** | id + source + slot + stamp + hint + mode; ~60-100 B typical |
| delta payloads | — | **deferred** | — | snapshot echo instead; see below |

### Serverbound budget

Serverbound requests are intent-only and must encode **under 32 KiB**.
`SyncContractTest.activatePayloadStaysWithinTheServerboundBudget` enforces this
for core's payload with a generous worst case. Requests carry no game state: an
id, an enum name, an int, a long, and an optional target hint.

### Amendment: "deltas on mutation" → snapshot echo

The shipped design answers **every** mutation with a full snapshot echo instead
of deltas — the optimistic-switch flow (accept echoes the mutated state,
rejection reverts the optimistic render). The state is a few hundred bytes, so a
delta protocol buys nothing today; delta payloads stay **deferred** until state
size warrants them (recorded on core#19).

## Core's own payload

`ActivateAbilityPayload(abilityId, source, slotContext, clientStamp,
targetKind, targetParams, mode)` — a pre-mode six-field constructor exists with
blank mode. Its handler builds the pipeline request through
`ActivateAbilityPayload.toRequest(payload)`:

- absent (blank) target kind → exactly the behaviour before core#69;
- a declared but unparseable hint (bad params, unknown kind) → **null request**,
  silently dropped: no activation, no state change, no error sent;
- a non-blank mode becomes `ActivationRequest.modeContext()`.

Then `AbilityCore.PIPELINE.run(request, serverPlayer)` runs server-side.

## Version-bump checklist

When a registered codec changes:

1. Change the codec **and** the `versioned("N")` string in the same PR.
2. Label the PR `breaking` — CI's version-bump check forces a major/minor
   version (never a patch).
3. Ship both sides together: bump every consumer's exact version pin (see
   [Versioning and Breaking Changes](Versioning-and-Breaking-Changes)) in the
   same release train.
4. Never deploy mismatched sides — a skew disconnects players instead of
   degrading; the bump is cheap, the disconnect is not.

## Manual checks

1. **Login** — join a server: one snapshot shortly after spawn, the bar layout
   renders with no empty flash.
2. **Respawn** — die and respawn: a fresh snapshot, layout correct without
   reopening anything.
3. **Dimension change** — travel: another snapshot, layout correct on arrival.
4. **Mutation echo** — assign an ability in the menu: expect an echo; send a
   malformed request (modified client): the *current* state echoed back and the
   client view unchanged.

At every step the client's view matches the server's; no relog, reload or menu
reopen is ever needed to converge. Dedicated-server boot and vanilla-mod-absent
connection rows are deferred to the combination matrix (core#27).

## Related

- [Availability and Projections](Availability-and-Projections) — what consumers render from synced state
- [Activation Pipeline](Activation-Pipeline) — where `ActivateAbilityPayload` lands
- [Cooldowns](Cooldowns) — why no cooldown packet exists
- [Versioning and Breaking Changes](Versioning-and-Breaking-Changes) — the breaking rule for codec changes
