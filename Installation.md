## ⚙️ Installation

Setting up **VelocityLimboHandler** is simple and only takes a few steps. This guide assumes you're already running a [Velocity](https://velocitypowered.com/) proxy.

---

### 📥 1. Download the Plugin

Get the latest version of VelocityLimboHandler from one of these sources:

* [Modrinth](https://modrinth.com/plugin/velocity-limbo-handler)
* [Hangar (PaperMC)](https://hangar.papermc.io/AkselGlyholt/VelocityLimboHandler)
* [GitHub Releases](https://github.com/AkselGlyholt/velocity-limbo-handler/releases)

Make sure the version is compatible with your current Velocity version.

---

### 📂 2. Install the Plugin

1. Stop your Velocity proxy if it's running.
2. Drop the downloaded `.jar` file into your `plugins` folder:

   ```
   /your-velocity-server/plugins/
   ```
3. Start the proxy again.

The plugin will generate a default `config.yml` on first launch.

---

### 🧾 3. Configure Limbo Behavior

After first startup:

* Open `plugins/VelocityLimboHandler/config.yml`
* Adjust settings like:

  * `limbo-name` (the Velocity server name of your Limbo server)
  * `direct-connect-server`
  * `task-interval`
  * `queue-notify-interval`
  * `disabled-commands`

You can learn more about these settings on the [[Configuration](https://chatgpt.com/c/Configuration)](./Configuration) page.

---

### 🔁 4. Setup Limbo Routing in Velocity

Make sure players are sent to Limbo when a backend is unavailable. You can configure this in your `velocity.toml`:

```toml
try = ["main-server", "limbo"]
```

Or use forced hosts like:

```toml
[forced-hosts]
"play.example.com" = ["main-server", "limbo"]
```

> 📝 Important: Your `limbo-name` in the config must match the server ID in `velocity.toml`.

---

### 🔐 5. (Optional) Secure the Limbo Server

It’s recommended to:

* Block `/server`, `/lobby`, etc. while in Limbo to prevent escaping the queue
* Use [[LuckPerms](https://luckperms.net/)](https://luckperms.net/) with context-based permissions to limit commands in the Limbo server

More info in the [[Command Blocking](https://chatgpt.com/c/Command-Blocking)](./Command-Blocking) page.

---

### ✅ Done!

Once installed and configured:

* Players will be sent to Limbo when their target server is down
* They'll automatically be queued and reconnected when it’s back
* You can monitor behavior in the Velocity logs

---

Next up:
→ [[Configuration](https://chatgpt.com/c/Configuration)](./Configuration)

Let me know if you want the **Configuration** page next!