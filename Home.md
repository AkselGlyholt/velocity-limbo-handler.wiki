## Welcome to VelocityLimboHandler

**VelocityLimboHandler** is a lightweight plugin for the [Velocity](https://velocitypowered.com/) Minecraft proxy that handles player fallback and reconnection in a smooth, queue-based system.

Whenever a backend server goes offline, crashes, or enters maintenance mode, this plugin automatically moves players to a designated **Limbo** server. From there, it intelligently queues them and sends them back to their original or fallback destination — without flooding the server or breaking the user experience.

### Why Use It?

* Prevents players from getting stuck when a backend server goes down
* Queues reconnect attempts to avoid spam or overload
* Supports maintenance mode (optional integration with KennyTV’s plugin)
* Lets you block specific commands while players are in Limbo
* Fully configurable reconnect and notification intervals

> No more chaos when a game server restarts. Players wait safely in Limbo and are auto-reconnected when it's ready.

---

### Features

* Queue-based reconnect logic
* Reconnects players to their last server or a fallback
* Maintenance mode support
* Command blocking while in Limbo
* Customizable queue messages and intervals

---

### Getting Started

Ready to set it up?

Start here:

* [[Installation](https://chatgpt.com/c/Installation)](./Installation)
* [[Configuration](https://chatgpt.com/c/Configuration)](./Configuration)
* [[How the Queue Works](https://chatgpt.com/c/Queue-System)](./Queue-System)

Need help? Check the [[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](./Troubleshooting) section.

---

### Links

* [Releases on Modrinth](https://modrinth.com/plugin/velocity-limbo-handler)
* [Hangar Page](https://hangar.papermc.io/AkselGlyholt/VelocityLimboHandler)
* [Velocity Proxy (official site)(https://velocitypowered.com/)