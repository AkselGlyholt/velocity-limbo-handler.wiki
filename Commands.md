## 🛠️ Commands

As of 1.8.2 VelocityLimboHandler includes an admin command for operational tasks:

### `/vlh`

Base admin command for plugin management.

#### Subcommands

- `/vlh reload`  
  Reloads the plugin configuration and message files without restarting the proxy.

- `/vlh status`  
  Shows current plugin status and useful counts.

- `/vlh queue [page]`  
  Shows queued servers (10 per page) with clickable **[Previous]** and **[Next]** navigation.

- `/vlh queue <server> [page]`  
  Shows queued players for a specific server in queue order (10 per page), also with clickable page navigation.

#### Permissions

- `vlh.admin` — Access to `/vlh`
- `vlh.admin.reload` — Access to `/vlh reload`
- `vlh.admin.status` — Access to `/vlh status`
- `vlh.admin.queue` — Access to `/vlh queue`

> Tip: grant only the subcommand permissions where possible to follow least-privilege access.
