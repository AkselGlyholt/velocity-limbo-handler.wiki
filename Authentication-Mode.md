Velocity Limbo Handler now includes an **authentication-aware queue system**.
This system ensures that players are only placed into the reconnect queue **after they have successfully authenticated**, preventing authentication delays from holding up other players.

The system is **designed to be plugin-agnostic** and easily expandable.
Right now, the only supported authentication plugin is **[LibreLogin](https://github.com/kyngs/LibreLogin)**, but support for additional plugins can be added in the future.

---

## 📌 How It Works

When a supported authentication plugin is installed:

1. The plugin is detected at runtime using reflection (no hard dependencies).
2. Authentication events are hooked into automatically — no manual config needed.
3. Players who haven’t finished logging in are **blocked from the reconnect queue**.
4. Once authenticated, they are restored to their correct per-server queue position.

If **no supported authentication plugin** is installed, Velocity Limbo Handler behaves exactly as before.

---

## ✨ LibreLogin Support

LibreLogin is currently the only supported authentication plugin.

* Auto-detects at runtime — **zero configuration required**.
* Hooks into `getLibreLogin().getEventProvider()` to listen for the `authenticated` event.
* Immediately unblocks players from Limbo once authentication completes.

Configurable timeout in `config.yml`:

```yaml
# The time a player has to authenticate, if an Authentication plugin is installed, in seconds
auth-timeout-seconds: 120 # Default 120
```

To make it work you need to enable LibreLogin’s own fallback and make sure it points to your limbo server.
In your LibreLogin config, update these lines:

```hocon
fallback = true

lobby {
  root = [
    limbo
  ]
}
```

Then restart the proxy.
As long as `limbo` is registered as a valid server in `velocity.toml`, players will now be redirected there instead of being kicked when the backend restarts.

---

## ⚡ Benefits

* Prevents unauthenticated players from clogging the reconnect queue.
* Seamless re-queuing after authentication — no admin action needed.
* No impact on performance when no supported plugin is present.
