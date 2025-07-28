<h2>🛡️ Best Practices</h2>
<p>Setting up VelocityLimboHandler properly ensures your players always have a stable fallback experience, especially during server restarts or maintenance. This page outlines recommended setups, performance tips, and security practices based on real-world usage.</p>
<hr>
<h3>🧭 1. Set Up Your Velocity Routing Correctly</h3>
<p>In <code inline="">velocity.toml</code>, use the <code inline="">try</code> list or <code inline="">forced-hosts</code> to send players to the Limbo server when their target server is unavailable.</p>
<p>Example using <code inline="">try</code>:</p>
<pre><code class="language-toml">try = ["main", "limbo"]
</code></pre>
<p>Or use <code inline="">forced-hosts</code> if you want domain-based routing:</p>
<pre><code class="language-toml">[forced-hosts]
"play.example.com" = ["main", "limbo"]
</code></pre>
<blockquote>
<p>The name <code inline="">"limbo"</code> must match your <code inline="">limbo-name</code> in <code inline="">config.yml</code>.</p>
</blockquote>
<hr>
<h3>🔁 2. Keep <code inline="">task-interval</code> Reasonable</h3>
<ul>
<li>
<p>Default is <code inline="">3</code> seconds, which works well for most setups</p>
</li>
<li>
<p>Lower values (1–2 seconds) mean faster reconnects but slightly more load</p>
</li>
<li>
<p>Higher values (5–10 seconds) reduce load but delay reconnects</p>
</li>
</ul>
<p>Adjust based on your proxy size and how quickly your backend servers boot up.</p>
<hr>
<h3>🔔 3. Tweak <code inline="">queue-notify-interval</code> for Player Clarity</h3>
<p>Set to:</p>
<ul>
<li>
<p><code inline="">20–30</code> seconds to give players occasional updates without spam</p>
</li>
<li>
<p><code inline="">0</code> to disable queue messages entirely</p>
</li>
</ul>
<p>A good message rhythm helps reduce confusion, especially if the queue is long.</p>
<hr>
<h3>🚫 4. Always Block <code inline="">/server</code> in Limbo</h3>
<p>Add this to your config:</p>
<pre><code class="language-yaml">disabled-commands:
  - "server"
  - "lobby"
  - "hub"
</code></pre>
<p>This prevents players from bypassing the reconnect queue. Combine it with LuckPerms for even tighter control (see <a href="https://chatgpt.com/c/Command-Blocking">Command Blocking</a>).</p>
<hr>
<h3>🧪 5. Use Maintenance Mode When Restarting Servers</h3>
<p>If you're using <a href="https://hangar.papermc.io/KennyTV/Maintenance">KennyTV’s Maintenance plugin</a>, mark servers as under maintenance before restarting them.</p>
<p>This stops queue attempts until the backend is ready again — no spam, no wasted checks.</p>
<hr>
<h3>🧼 6. Keep the Limbo Server Clean</h3>
<p>The Limbo server should be:</p>
<ul>
<li>
<p>Lightweight (few/no plugins)</p>
</li>
<li>
<p>Empty or have minimal UI</p>
</li>
<li>
<p>Not your main lobby — treat it as a temporary holding zone</p>
</li>
</ul>
<blockquote>
<p>Some server owners use <a href="https://github.com/Elytrium/LimboAPI">LimboAPI</a> to create an ultra-fast, zero-resource Limbo server.</p>
</blockquote>
<hr>
<h3>🪛 7. Monitor Your Logs</h3>
<p>Keep an eye on the proxy logs for messages like:</p>
<pre><code>[VelocityLimboHandler] Player xyz reconnected to main-server
</code></pre>
<p>Or any repeated failures. This helps you spot:</p>
<ul>
<li>
<p>Broken backend names</p>
</li>
<li>
<p>Unreachable hosts</p>
</li>
<li>
<p>Excessive reconnect loops</p>
</li>
</ul>
<hr>
<h3>✅ Summary</h3>

Tip | Why It Matters
-- | --
Use try or forced-hosts | Sends players to Limbo correctly
Tune task-interval | Balances speed and performance
Block escape commands | Keeps queue logic reliable
Use maintenance detection | Prevents reconnect spam
Keep Limbo simple | Reduces bugs and load


<hr>
<p>Next up:<br>
→ <a href="https://chatgpt.com/c/Troubleshooting">Troubleshooting</a><br>
Or go back to <a href="https://chatgpt.com/c/Installation">Installation</a></p>
<hr>
<p>Want to jump ahead and do the <strong>Troubleshooting</strong> page now?</p></body></html>Nice — here’s the **Best Practices** page to help users get the most reliable and smooth experience from VelocityLimboHandler:

---

## 🛡️ Best Practices

Setting up VelocityLimboHandler properly ensures your players always have a stable fallback experience, especially during server restarts or maintenance. This page outlines recommended setups, performance tips, and security practices based on real-world usage.

---

### 🧭 1. Set Up Your Velocity Routing Correctly

In `velocity.toml`, use the `try` list or `forced-hosts` to send players to the Limbo server when their target server is unavailable.

Example using `try`:

```toml
try = ["main", "limbo"]
```

Or use `forced-hosts` if you want domain-based routing:

```toml
[forced-hosts]
"play.example.com" = ["main", "limbo"]
```

> The name `"limbo"` must match your `limbo-name` in `config.yml`.

---

### 🔁 2. Keep `task-interval` Reasonable

* Default is `3` seconds, which works well for most setups
* Lower values (1–2 seconds) mean faster reconnects but slightly more load
* Higher values (5–10 seconds) reduce load but delay reconnects

Adjust based on your proxy size and how quickly your backend servers boot up.

---

### 🔔 3. Tweak `queue-notify-interval` for Player Clarity

Set to:

* `20–30` seconds to give players occasional updates without spam
* `0` to disable queue messages entirely

A good message rhythm helps reduce confusion, especially if the queue is long.

---

### 🚫 4. Always Block `/server` in Limbo

Add this to your config:

```yaml
disabled-commands:
  - "server"
  - "lobby"
  - "hub"
```

This prevents players from bypassing the reconnect queue. Combine it with LuckPerms for even tighter control (see [[Command Blocking](https://chatgpt.com/c/Command-Blocking)](./Command-Blocking)).

---

### 🧪 5. Use Maintenance Mode When Restarting Servers

If you're using [[KennyTV’s Maintenance plugin](https://hangar.papermc.io/KennyTV/Maintenance)](https://hangar.papermc.io/KennyTV/Maintenance), mark servers as under maintenance before restarting them.

This stops queue attempts until the backend is ready again — no spam, no wasted checks.

---

### 🧼 6. Keep the Limbo Server Clean

The Limbo server should be:

* Lightweight (few/no plugins)
* Empty or have minimal UI
* Not your main lobby — treat it as a temporary holding zone

> Some server owners use [[LimboAPI](https://github.com/Elytrium/LimboAPI)](https://github.com/Elytrium/LimboAPI) to create an ultra-fast, zero-resource Limbo server.

---

### 🪛 7. Monitor Your Logs

Keep an eye on the proxy logs for messages like:

```
[VelocityLimboHandler] Player xyz reconnected to main-server
```

Or any repeated failures. This helps you spot:

* Broken backend names
* Unreachable hosts
* Excessive reconnect loops

---

### ✅ Summary

| Tip                         | Why It Matters                   |
| --------------------------- | -------------------------------- |
| Use `try` or `forced-hosts` | Sends players to Limbo correctly |
| Tune `task-interval`        | Balances speed and performance   |
| Block escape commands       | Keeps queue logic reliable       |
| Use maintenance detection   | Prevents reconnect spam          |
| Keep Limbo simple           | Reduces bugs and load            |

---

Next up:
→ [[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](./Troubleshooting)
Or go back to [[Installation](https://chatgpt.com/c/Installation)](./Installation)