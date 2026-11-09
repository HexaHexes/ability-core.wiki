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
  **version skew** - a mismatched version disconnects at negotiation
  (`NetworkComponentNegotiator`); it never misparses.
- Client→server payloads are **requests only**; the server answers state
  mutations with a snapshot (accepted: the mutated state; rejected: the current
  state - "rejection re-sends the snapshot").
- Core itself sends no game data: it fires `AbilitySyncNeededEvent`
  (`SyncEventWiring`: LOGIN, RESPAWN, DIMENSION_CHANGE) and consumers answer it
  with a full snapshot.

```java
// one registrar per mod, same idiom
event.registrar(modid).versioned(N).optional();
```

Core's own registrar, verbatim - one channel, `versioned("3").optional()`, and
the single payload registered playToServer:

```java
@SubscribeEvent
public static void onRegisterPayloads(RegisterPayloadHandlersEvent event) {
    PayloadRegistrar registrar = event.registrar(AbilityCore.MOD_ID)
            // 2 (core#69): target hint. 3 (issue #113): ActivateAbilityPayload
            // carries the slot's mode context.
            .versioned("3")
            .optional();

    registrar.playToServer(
            ActivateAbilityPayload.TYPE,
            ActivateAbilityPayload.STREAM_CODEC,
            ActivateAbilityPayload::handle
    );
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/sync/NetworkRegistration.java

`AbilitySyncNeededEvent` is fired server-side on the NeoForge game bus with
`player()` and `reason()` accessors (`Reason.LOGIN`, `RESPAWN`,
`DIMENSION_CHANGE`); listen for it there and send your state payloads:

```java
public class AbilitySyncNeededEvent extends Event {

    private final net.minecraft.server.level.ServerPlayer player;
    private final Reason reason;

    public enum Reason {
        /** Player joined the server. */
        LOGIN,
        /** Player respawned (death or end-portal return). */
        RESPAWN,
        /** Player changed dimension (client caches are unreliable across dimensions). */
        DIMENSION_CHANGE
    }

    public AbilitySyncNeededEvent(net.minecraft.server.level.ServerPlayer player, Reason reason) {
        this.player = player;
        this.reason = reason;
    }

    public net.minecraft.server.level.ServerPlayer player() {
        return player;
    }

    public Reason reason() {
        return reason;
    }
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/sync/AbilitySyncNeededEvent.java (abridged - the `fire`, `isServerSide` and `side` helpers continue in the class)

Core's own wiring fires the signal on the three lifecycle transitions - it
sends no state itself:

```java
@SubscribeEvent
public static void onPlayerLoggedIn(PlayerEvent.PlayerLoggedInEvent event) {
    if (event.getEntity() instanceof ServerPlayer player) {
        LOGGER.debug("Firing AbilitySyncNeededEvent (LOGIN) for {}", player.getName().getString());
        AbilitySyncNeededEvent.fire(player, AbilitySyncNeededEvent.Reason.LOGIN);
    }
}
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/sync/SyncEventWiring.java (RESPAWN and DIMENSION_CHANGE follow the same shape)

The consumer half answers the signal with its snapshot - one listener, one
send:

```java
private static void onSyncNeeded(AbilitySyncNeededEvent event) {
    BarStateSync.sendSnapshot(event.player());
}
```

Source: ability-hotbar, src/main/java/org/bitwisemadness/abilityhotbar/compat/CoreSyncCompat.java

## Payload inventory

| Payload | Direction | Answered/fired when | Owner | Size notes |
|---|---|---|---|---|
| `BarStateSnapshotPayload` | playToClient | `AbilitySyncNeededEvent` (login/respawn/dimension) **and** after every assignment/selection/switch request - accepted *or* rejected | `tensura-ability-hotbar` | `BarState` codec: schema version + bar ids + assignments (max 18 slots/bar) + selection; a few hundred bytes |
| `SelectSlotPayload` | playToServer | Ctrl+wheel slot intent | `tensura-ability-hotbar` | one var-int |
| `SwitchBarPayload` | playToServer | Alt+wheel / Alt+digit bar intent | `tensura-ability-hotbar` | one resource location |
| `AssignAbilityPayload` | playToServer | menu assign / replace / clear | `tensura-ability-hotbar` | slot + ability id + bar id |
| `ActivateAbilityPayload` | playToServer | slot activation (Ctrl+digit / G), carrying the optional target hint and the slot's mode | **core** | id + source + slot + stamp + hint + mode; ~60-100 B typical |
| delta payloads | - | **deferred** | - | snapshot echo instead; see below |

### Serverbound budget

Serverbound requests are intent-only and must encode **under 32 KiB**.
`SyncContractTest.activatePayloadStaysWithinTheServerboundBudget` enforces this
for core's payload with a generous worst case. Requests carry no game state: an
id, an enum name, an int, a long, and an optional target hint:

```java
@Test
void activatePayloadStaysWithinTheServerboundBudget() {
    // docs/sync.md: serverbound requests encode under 32 KiB. A generous
    // worst case (a 4 000-char id, far past any real ResourceLocation)
    // still fits with room to spare; transport frame limits bound the rest.
    var payload = new ActivateAbilityPayload(
            "tensura:" + "x".repeat(4000), "direct_slot", 18, Long.MAX_VALUE,
            "entity", "entity=069c2a2d-6f5a-4a4b-8f42-5f4e5a5b6c7d");
    var buf = io.netty.buffer.Unpooled.buffer();
    try {
        ActivateAbilityPayload.STREAM_CODEC.encode(buf, payload);
        assertTrue(buf.readableBytes() < 32768,
                "encoded " + buf.readableBytes() + " bytes - over the 32 KiB budget");
    } finally {
        buf.release();
    }
}
```

Source: ability-core, src/test/java/org/bitwisemadness/abilitycore/sync/SyncContractTest.java

### Amendment: "deltas on mutation" → snapshot echo

The shipped design answers **every** mutation with a full snapshot echo instead
of deltas - the optimistic-switch flow (accept echoes the mutated state,
rejection reverts the optimistic render). The state is a few hundred bytes, so a
delta protocol buys nothing today; delta payloads stay **deferred** until state
size warrants them (recorded on core#19).

## Core's own payload

`ActivateAbilityPayload(abilityId, source, slotContext, clientStamp,
targetKind, targetParams, mode)` - a pre-mode six-field constructor exists with
blank mode. The record, verbatim:

```java
public record ActivateAbilityPayload(
        String abilityId,
        String source,
        int slotContext,
        long clientStamp,
        String targetKind,
        String targetParams,
        String mode) implements CustomPacketPayload {

    public static final Type<ActivateAbilityPayload> TYPE =
            new Type<>(ResourceLocation.fromNamespaceAndPath(AbilityCore.MOD_ID, "activate_ability"));
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/sync/ActivateAbilityPayload.java

Its handler builds the pipeline request through
`ActivateAbilityPayload.toRequest(payload)`:

- absent (blank) target kind → exactly the behaviour before core#69;
- a declared but unparseable hint (bad params, unknown kind) → **null request**,
  silently dropped: no activation, no state change, no error sent;
- a non-blank mode becomes `ActivationRequest.modeContext()`.

```java
public static ActivationRequest toRequest(ActivateAbilityPayload payload) {
    ActivationRequest request;
    if (payload.targetKind() == null || payload.targetKind().isBlank()) {
        // Absent hint: byte-for-byte the behaviour before core#69.
        request = ActivationRequest.fromWire(payload.abilityId(), payload.source(),
                payload.slotContext(), payload.clientStamp());
    } else {
        Map<String, String> params = parseParams(payload.targetParams());
        if (params == null) {
            return null; // structurally malformed params: declared but unparseable
        }
        Optional<TargetContext> target = TargetContext.fromWire(payload.targetKind(), params);
        if (target.isEmpty()) {
            return null; // declared-but-unparseable target never becomes a default
        }
        request = ActivationRequest.fromWire(payload.abilityId(), payload.source(),
                payload.slotContext(), payload.clientStamp(), target.get());
```

Source: ability-core, src/main/java/org/bitwisemadness/abilitycore/sync/ActivateAbilityPayload.java

The null-request rows are pinned by core's wire fixtures:

```java
// structurally malformed params: a pair without '='
assertNull(ActivateAbilityPayload.toRequest(new ActivateAbilityPayload(
        "tensura:fireball", "direct_slot", 3, 12345L, "entity", "not-a-pair")));
// known kind, missing required param: fromWire refuses, never guesses
assertNull(ActivateAbilityPayload.toRequest(new ActivateAbilityPayload(
        "tensura:fireball", "direct_slot", 3, 12345L, "entity", "")));
```

Source: ability-core, src/test/java/org/bitwisemadness/abilitycore/sync/SyncContractTest.java

Then `AbilityCore.PIPELINE.run(request, serverPlayer)` runs server-side.

## Version-bump checklist

When a registered codec changes:

1. Change the codec **and** the `versioned("N")` string in the same PR.
2. Label the PR `breaking` - CI's version-bump check forces a major/minor
  version (never a patch).
3. Ship both sides together: bump every consumer's exact version pin (see
  [Versioning and Breaking Changes](Versioning-and-Breaking-Changes)) in the
  same release train.
4. Never deploy mismatched sides - a skew disconnects players instead of
  degrading; the bump is cheap, the disconnect is not.

## Manual checks

1. **Login** - join a server: one snapshot shortly after spawn, the bar layout
  renders with no empty flash.
2. **Respawn** - die and respawn: a fresh snapshot, layout correct without
  reopening anything.
3. **Dimension change** - travel: another snapshot, layout correct on arrival.
4. **Mutation echo** - assign an ability in the menu: expect an echo; send a
  malformed request (modified client): the *current* state echoed back and the
  client view unchanged.

At every step the client's view matches the server's; no relog, reload or menu
reopen is ever needed to converge. Dedicated-server boot and vanilla-mod-absent
connection rows are deferred to the combination matrix (core#27).

## Related

- [Api Surface](Api-Surface) - the sync package signatures in context
- [Availability and Projections](Availability-and-Projections) - what consumers render from synced state
- [Activation Pipeline](Activation-Pipeline) - where `ActivateAbilityPayload` lands
- [Cooldowns](Cooldowns) - why no cooldown packet exists
- [Versioning and Breaking Changes](Versioning-and-Breaking-Changes) - the breaking rule for codec changes
