This page is for developers who want to dive into the internals of **VelocityLimboHandler** — whether you're contributing, debugging, or just curious about how it works under the hood.

---

### Project Structure

The plugin is written in **Java** and built for the **Velocity** Minecraft proxy.

Here’s a simplified structure of the main components:

```
velocity-limbo-handler/
├── src/
│   └── main/
│       └── java/
│           └── com/akselglyholt/velocityLimboHandler/
│               ├── VelocityLimboHandler.java        <-- Main plugin class (Bootstrap)
│
│               ├── auth/
│               │   ├── AuthManager.java             <-- Manages authentication logic
│               │   └── AuthHandler.java             <-- Interface for auth systems
│
│               ├── commands/
│               │   ├── CommandBlocker.java          <-- Stores blocked commands
│               │   └── CommandBlockRule.java        <-- Command blocking logic
│
│               ├── config/
│               │   └── ConfigManager.java           <-- Handles config loading & caching
│
│               ├── listeners/
│               │   ├── CommandExecuteEventListener.java   <-- Handles command blocking events
│               │   └── ConnectionListener.java            <-- Manages player join/leave in the reconnect queue
│
│               ├── managers/
│               │   └── ReconnectHandler.java        <-- Logic for reconnecting players
│
│               ├── misc/
│               │   ├── MessageFormatter.java        <-- Formats messages (e.g. [queue-position])
│               │   └── Utility.java                 <-- Helper methods like isServerInMaintenance()
│
│               ├── storage/
│               │   └── PlayerManager.java           <-- Manages player queue data and state
│
│               └── tasks/
│                   ├── ReconnectionTask.java        <-- Scheduled task for reconnect loop
│                   └── QueueNotifierTask.java       <-- Scheduled task for queue position messages
```

---

### Core Flow

1. **Startup**
   `VelocityLimboHandler` initializes the `ConfigManager` and `PlayerManager`, sets up Metrics, and registers event listeners.

2. **Join Event**
   When a player connects to the Limbo server (detected by `ConnectionListener`), they are registered in `PlayerManager` and added to the appropriate reconnection queue.

3. **Reconnect Loop**
   The `ReconnectionTask` runs periodically. It delegates to `ReconnectHandler` to check if the target backend server is available and if the next player in the queue is eligible (e.g., authenticated, whitelisted) to be moved.

4. **Authentication Check**
   Before moving a player, `AuthManager` verifies if the player is authenticated (integrating with plugins like nLogin or LibreLogin) to prevent bypassing auth screens.

5. **Command Handling**
   If a player in Limbo runs a blocked command, `CommandExecuteEventListener` checks it against `CommandBlocker` and cancels it if matched.

---

### Building From Source (Maven)

1. Clone the repository:

   ```bash
   git clone https://github.com/AkselGlyholt/velocity-limbo-handler.git
   cd velocity-limbo-handler
   ```

2. Build with Maven:

   ```bash
   mvn clean package
   ```

3. The compiled `.jar` will be in:

   ```
   target/
   ```

> Make sure you have Java 17+ and Maven installed.

---

### Running Tests

This project uses **JUnit 5** and **Mockito** for unit testing. To run the test suite:

```bash
mvn test
```

Tests cover core components like `Utility`, `ConnectionListener`, and `PlayerManager` using static mocking to isolate Velocity dependencies.

---

### Testing Setup (Manual)

To test the plugin locally:

* Use Velocity with 2–3 dummy backend servers (`lobby`, `main`, `limbo`)
* Simulate a backend outage by stopping `main`
* Observe how players are queued in Limbo and reconnected automatically

---

### Contributing

Contributions are welcome!

To contribute:

1. Fork the repo
2. Create a feature branch
3. Make your changes (and add tests!)
4. Open a pull request with a clear explanation

> Keep your code clean, documented, and aligned with the existing style.
