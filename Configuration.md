Here you go — the **Configuration** wiki page in clean Markdown. This explains every option in `config.yml` with clear examples and tips:

---

## 📄 Configuration

VelocityLimboHandler generates a `config.yml` file on first run. This file controls how the plugin behaves — everything from queue timing to what commands are blocked in Limbo.

Here’s a breakdown of each option and what it does.

---

### 📁 Default `config.yml`

```yaml
limbo-name: "limbo"
direct-connect-server: "lobby"
task-interval: 3
queue-notify-interval: 30
disabled-commands:
  - "server"
  - "lobby"
  - "hub"
```

---

### 🔍 Option Breakdown

#### `limbo-name`

**Type:** string
**Default:** `"limbo"`
**What it does:**
The name of the Limbo server in your Velocity proxy config. This is where players will be sent if their target server is unavailable.

> Must match the ID in your `velocity.toml` under `[servers]`.

---

#### `direct-connect-server`

**Type:** string
**Default:** `"lobby"`
**What it does:**
The fallback server to send players to after Limbo. If the plugin can't determine which server the player originally joined, they’ll be sent here instead.

> You can set this to your main hub/lobby or another fallback backend.

---

#### `task-interval`

**Type:** number (seconds)
**Default:** `3`
**What it does:**
How often (in seconds) the plugin checks if the player’s original server is available and tries to reconnect them.

> Lower values = faster reconnection, but more load on the proxy.

---

#### `queue-notify-interval`

**Type:** number (seconds)
**Default:** `30`
**What it does:**
How often players in Limbo are told their current queue position.

> Set to 0 to disable queue messages entirely.

---

#### `disabled-commands`

**Type:** list of strings
**Default:**

```yaml
- "server"
- "lobby"
- "hub"
```

**What it does:**
Blocks certain commands while the player is in the Limbo server. Prevents them from bypassing the queue by manually switching servers.

> This only affects players in Limbo. All other players can still use these commands.

---

### 🧠 Example Use Case

Say your Velocity proxy setup looks like this:

```toml
[servers]
main = "127.0.0.1:25566"
lobby = "127.0.0.1:25567"
limbo = "127.0.0.1:25568"
```

You want players to:

* Join the `main` server normally
* Get sent to `limbo` if `main` goes down
* Then be auto-queued back to `main`
* Or sent to `lobby` if `main` is unavailable too long

You would configure `config.yml` like:

```yaml
limbo-name: "limbo"
direct-connect-server: "lobby"
task-interval: 5
queue-notify-interval: 20
disabled-commands:
  - "server"
  - "lobby"
  - "main"
```

---

### 💡 Tips

* Avoid setting `task-interval` too low (like 1s) on large servers
* If you want to disable command blocking, just remove the entire `disabled-commands` section or leave it empty
* `queue-notify-interval` only affects chat messages — the reconnect logic runs independently

---

Ready to dive deeper?
→ [[How the Queue Works](https://chatgpt.com/c/Queue-System)](./Queue-System)

Want to add this config info as a sample YAML block or downloadable file in your repo too? Let me know if you want help formatting that.