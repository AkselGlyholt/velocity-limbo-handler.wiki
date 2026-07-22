# Developer API v1

VelocityLimboHandler 1.9.0 provides a Java 21 API for Velocity plugins. It supports atomic limbo entry, owner-scoped player and server holds, destination changes, immutable state snapshots, and lifecycle events.

The API is in-memory and supports plugins running in the same Velocity proxy process. A backend or Paper bridge is not part of API v1.

## Add the API dependency

Consumer plugins must compile against the API artifact and must not shade or relocate it. The installed VLH plugin already embeds the API classes.

### Gradle Kotlin DSL

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("com.github.AkselGlyholt.velocity-limbo-handler:velocity-limbo-handler-api:v1.9.0")
}
```

### Maven

```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>com.github.AkselGlyholt.velocity-limbo-handler</groupId>
    <artifactId>velocity-limbo-handler-api</artifactId>
    <version>v1.9.0</version>
    <scope>provided</scope>
  </dependency>
</dependencies>
```

Sources and Javadocs are published with the API artifact.

## Package layout

The root package contains only the two API entry points:

- `com.akselglyholt.velocitylimbohandler.api.VelocityLimboApi`
- `com.akselglyholt.velocitylimbohandler.api.LimboController`

Supporting contracts are grouped by purpose:

- `api.entry`: limbo-entry requests and results
- `api.events`: immutable lifecycle events
- `api.hold`: leases, hold requests, statuses, results, and snapshots
- `api.lifecycle`: API availability and player lifecycle outcomes
- `api.player`: managed-player snapshots and retarget results
- `api.queue`: queue snapshots, summaries, entries, and tiers

## Declare the Velocity dependency

VLH must load before your plugin. Declare it as a required Velocity dependency:

```java
@Plugin(
    id = "my-plugin",
    dependencies = @Dependency(id = "velocity-limbo-handler")
)
public final class MyPlugin {
}
```

Do not make this dependency optional if your plugin calls the API during startup.

## Obtain the API and a controller

```java
import com.akselglyholt.velocitylimbohandler.api.LimboController;
import com.akselglyholt.velocitylimbohandler.api.VelocityLimboApi;
import com.akselglyholt.velocitylimbohandler.api.lifecycle.Availability;

VelocityLimboApi api = VelocityLimboApi.get(proxyServer);
LimboController controller = api.controllerFor(this);
```

`VelocityLimboApi.get` locates the loaded VLH plugin through Velocity's plugin manager. `controllerFor` also uses the plugin manager to validate the supplied plugin instance. Arbitrary owner strings are not accepted.

Each controller is scoped to one plugin owner. It can release only leases created by that owner.

Check lifecycle availability before optional work:

```java
if (api.availability() != Availability.READY) {
    return;
}
```

Availability is `STARTING`, `READY`, or `STOPPING`. Mutation methods also return explicit not-ready results, so callers must still handle those results.

## Enter a player into limbo

Use the player's current server as the later destination:

```java
controller.enterLimbo(player, EnterRequest.currentServer())
    .thenAccept(result -> logger.info("Limbo entry result: " + result));
```

Or supply a registered Velocity server name:

```java
controller.enterLimbo(player, EnterRequest.destination("survival"));
```

An initial hold can be committed as part of the entry request:

```java
EnterRequest request = EnterRequest.destination("survival")
    .withInitialHold(new HoldRequest("Loading player profile"));

controller.enterLimbo(player, request);
```

VLH stores the destination and initial hold intent before requesting movement to limbo. If movement fails, it cleans up that intent and hold. The returned `CompletionStage<EnterResult>` completes with one of:

- `SUCCESS`
- `NOT_READY`
- `INACTIVE_PLAYER`
- `ALREADY_MANAGED`
- `CONNECTION_IN_PROGRESS`
- `INVALID_TARGET`
- `UNKNOWN_SERVER`
- `CONNECTION_FAILURE`

## Hold a player

A hold keeps a managed player in limbo and outside the queue. The first player hold removes the player from their destination queue. Holds from additional owners are independent.

```java
HoldResult result = controller.holdPlayer(
    player.getUniqueId(),
    new HoldRequest("Waiting for profile data")
);

if (result.status() == HoldStatus.ACQUIRED) {
    UUID leaseId = result.lease().orElseThrow().id();
    // Store leaseId and release it when your work is complete.
}
```

An indefinite hold uses `new HoldRequest(reason)`. A timed hold requires a positive duration:

```java
HoldRequest timed = new HoldRequest(
    "Waiting for matchmaking",
    Duration.ofSeconds(30)
);
```

Release an individual lease through the controller that acquired it:

```java
HoldReleaseResult result = controller.releaseHold(leaseId);
```

`releaseHold` returns `RELEASED`, `NOT_READY`, `NOT_FOUND`, or `NOT_OWNER`. It never releases another plugin's lease. To release every player and server lease owned by your plugin:

```java
int releasedCount = controller.releaseAllHolds();
```

When the final player hold is released or expires, VLH checks that the player is still active, respects any connection issue, reevaluates queue permissions, and appends the player to the back of the appropriate tier. Held players have no queue position.

New player holds are rejected after VLH has atomically claimed the player for a connection attempt. `HoldStatus` values are:

- `ACQUIRED`
- `NOT_READY`
- `INACTIVE_OR_UNMANAGED_PLAYER`
- `CONNECTION_IN_PROGRESS`
- `INVALID_TARGET`
- `UNKNOWN_SERVER`

## Hold a destination server

A server hold pauses new connection attempts for a registered Velocity server:

```java
HoldResult result = controller.holdServer(
    "survival",
    new HoldRequest("Rolling deployment", Duration.ofMinutes(5))
);
```

Server holds are multi-owner leases. Queue membership and positions remain unchanged while the server is held. New attempts are routed into limbo and blocked for every player, including players with bypass permission. A hold does not reverse an already completed connection or cancel an in-flight backend connection.

Connection attempts resume after the final server hold is released or expires. Server leases also end on owner release or proxy shutdown; player disconnects do not remove server leases.

## Retarget a managed player

```java
RetargetResult result = controller.retargetPlayer(
    player.getUniqueId(),
    "minigames"
);
```

Retargeting a queued player removes them from the old queue and appends them to the back of the permission-derived tier for the new destination. Retargeting a held player changes only the stored destination because held players are outside the queue.

A retarget is rejected once a connection attempt has been claimed. Results are `SUCCESS`, `NOT_READY`, `INACTIVE_OR_UNMANAGED_PLAYER`, `CONNECTION_IN_PROGRESS`, `INVALID_TARGET`, or `UNKNOWN_SERVER`.

## Read immutable state

Snapshot queries are available directly on `VelocityLimboApi`:

```java
Optional<ManagedPlayerSnapshot> playerState = api.player(playerId);
QueueSnapshot survivalQueue = api.queue("survival");
List<QueueSummary> allQueues = api.queues();
```

The API exposes these immutable views:

- `ManagedPlayerSnapshot`: phase, destination, optional position and tier, connection issue, player holds, server holds, and revision.
- `QueueSnapshot`: ordered queued players, server holds, and revision for one destination.
- `QueueSummary`: total size, counts by tier, server-held state, and revision.
- `QueuedPlayerSnapshot`: player identity, position, permission-derived tier, and revision.
- `HoldSnapshot`: opaque lease ID, owner ID, target, reason, acquisition time, optional expiry, and revision.

Managed player phases are `ENTERING`, `ADMITTING`, `WAITING`, `HELD`, `CONNECTING`, and `CONNECTION_ISSUE`.

Queue tiers are read-only. VLH derives `BYPASS`, `PRIORITY`, or `NORMAL` from its existing permissions. The API does not allow callers to assign a tier or insert a player at an arbitrary position.

Use snapshot revisions to detect whether state changed between reads. VLH deliberately does not emit an event for every queue position movement.

## Observe lifecycle events

Register listeners with Velocity in the normal way. API v1 exposes:

- `PlayerEnteredLimboEvent`
- `PlayerLimboStateChangedEvent`
- `PlayerReconnectAttemptEvent`
- `PlayerReconnectResultEvent`
- `PlayerLeftLimboEvent`
- `ServerHoldChangedEvent`

Events are immutable and non-cancellable. They report committed transitions; they do not let a listener rewrite VLH state.

`PlayerEnteredLimboEvent` is a special admission barrier. VLH registers the destination, fires the event, waits for its handlers, and only then decides whether to admit the player to the queue. A handler can acquire a hold without racing queue admission:

```java
@Subscribe
public void onPlayerEnteredLimbo(PlayerEnteredLimboEvent event) {
    HoldResult result = controller.holdPlayer(
        event.player().getUniqueId(),
        new HoldRequest("Checking session")
    );

    result.lease().ifPresent(lease -> sessionHolds.put(
        event.player().getUniqueId(),
        lease.id()
    ));
}
```

If an event handler fails, VLH logs the error and continues admission based on the holds that were successfully committed.

## Operational rules

- Player holds also work when queueing is disabled. The final release makes the player eligible for the normal reconnect loop.
- Authentication blocking uses an internal owner lease. Authentication completion cannot clear a plugin's API hold.
- Disconnecting a player removes that player's leases and any pending entry intent.
- VLH does not send queue-position messages while a player is held. The plugin that owns the hold should send any player-facing explanation.
- Call `releaseAllHolds()` during your plugin's shutdown so its indefinite server leases do not remain active.
- Use `/vlh status` and debug logs to inspect held-player and held-server counts, owners, reasons, acquisition, release, and expiry.

## Compatibility

API v1 starts with VLH 1.9.0 and follows semantic versioning. Compile against the API artifact that matches the minimum VLH version your plugin supports. Do not use the deprecated implementation accessors `getPlayerManager()` or `getReconnectBlocker()` for new integrations.
