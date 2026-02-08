## 🛠️ Commands

As of 1.8.2 VelocityLimboHandler includes an admin command for operational tasks:

### `/vlh`

Base admin command for plugin management.

#### Subcommands

- `/vlh reload`  
  Reloads the plugin configuration and message files without restarting the proxy, and reschedules background reconnection and queue-notification tasks using the updated intervals from the config.

- `/vlh status`  
  Shows current plugin status and useful counts.

- `/vlh queue [server] [page]`  
  Shows queue status with pagination:
  - Without `server`: lists queued servers (10 per page).
  - With `server`: lists queued players for that server in queue order (10 per page).
  - `page` defaults to `1` if omitted.
  - Includes clickable `[Previous]` and `[Next]` buttons and a `Page X of Y` indicator.

#### Permissions

- `vlh.admin` — Access to `/vlh`
- `vlh.admin.reload` — Access to `/vlh reload`
- `vlh.admin.status` — Access to `/vlh status`
- `vlh.admin.queue` — Access to `/vlh queue`

> Tip: grant only the subcommand permissions where possible to follow least-privilege access.
