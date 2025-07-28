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
│               ├── VelocityLimboHandler.java        <-- Main plugin class
│               └── commands/       <-- Handles per-server queues
│                   ├── QueueManager.java        <-- Handles per-server queues
│               └── commands/       <-- Handles per-server queues
```

---

### 🔄 Core Flow

1. **Startup:**
   `LimboHandler` loads config and registers events/tasks.

2. **Join Event:**
   If a player joins the Limbo server and their original target was unavailable, the plugin queues them via `QueueManager`.

3. **Reconnect Loop:**
   `ReconnectTask` checks queues for each server and attempts to reconnect the first player if the backend is available.

4. **Command Handler:**
   If a player in Limbo runs a blocked command, `CommandBlocker` cancels it before Velocity passes it along.

---

### 🧰 Building From Source

1. Clone the repository:

   ```bash
   git clone https://github.com/AkselGlyholt/velocity-limbo-handler.git
   cd velocity-limbo-handler
   ```

2. Build with Gradle:

   ```bash
   ./gradlew build
   ```

3. The compiled `.jar` will be in:

   ```
   build/libs/
   ```

---

### 🧪 Testing Setup

To test the plugin locally:

* Use Velocity with 2–3 dummy backend servers (`lobby`, `main`, `limbo`)
* Simulate a backend outage by stopping the `main` server
* Observe how players are moved to Limbo and reconnected when it restarts

Recommended tools:

* [[Minestom](https://github.com/Minestom/Minestom)](https://github.com/Minestom/Minestom) or [[Paper](https://papermc.io/)](https://papermc.io) for backends
* [[LimboAPI](https://github.com/Elytrium/LimboAPI)](https://github.com/Elytrium/LimboAPI) for ultra-light Limbo servers

---

### 🤝 Contributing

Contributions are welcome!

If you'd like to submit improvements or fixes:

1. Fork the repo
2. Create a feature branch
3. Make your changes
4. Submit a pull request with a clear explanation

Make sure your code follows the project’s style and is well-commented. Clean PRs = fast approvals.

---

### 📢 Ideas for Contribution

* Config hot-reloading
* In-queue UI (titles, action bar)
* Webhook logging or player tracking
* Velocity command to view or manage the queue manually

---

Next:
→ [[Changelog](https://chatgpt.com/c/Changelog)](./Changelog)
Or return to [[Home](https://chatgpt.com/c/Home)](./Home)