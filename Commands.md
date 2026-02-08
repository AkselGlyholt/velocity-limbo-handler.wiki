## 🛠️ Commands

As of 1.8.2 VelocityLimboHandler includes an admin command for operational tasks:

### `/vlh`

Base admin command for plugin management.

#### Subcommands

- `/vlh reload`  
  Reloads the plugin configuration and message files without restarting the proxy.

- `/vlh status`  
  Shows current plugin status and useful counts.

- `/vlh queue [server]`  
  Shows queue status:
  - Without `server`: lists all servers with queued players and the queue size for each.
  - With `server`: lists queued players for that server in queue order.

#### Permissions

- `vlh.admin` — Access to `/vlh`
- `vlh.admin.reload` — Access to `/vlh reload`
- `vlh.admin.status` — Access to `/vlh status`
- `vlh.admin.queue` — Access to `/vlh queue`

> Tip: grant only the subcommand permissions where possible to follow least-privilege access.
