<h2>🔁 How the Queue System Works</h2>
<p>When a player tries to connect to a backend server that's <strong>offline</strong>, <strong>crashed</strong>, or <strong>under maintenance</strong>, VelocityLimboHandler places them in a reconnect <strong>queue</strong> instead of disconnecting them or leaving them stuck.</p>
<p>This queue system is designed to be <strong>per server</strong>, meaning <strong>each backend server has its own separate queue</strong>. Players waiting to reconnect to <code>server-a</code> won't be affected by players queued for <code>server-b</code>.</p>
<hr>
<h3>🚨 When Does the Queue Start?</h3>
<p>Players are added to the queue when:</p>
<ul>
<li>They attempt to connect to a backend server that's unavailable</li>
<li>Velocity routes them to the <code>limbo-name</code> server defined in <code>config.yml</code></li>
<li>The plugin detects that their intended destination is <strong>not currently connectable</strong></li>
</ul>
<hr>
<h3>📦 How Per-Server Queues Work</h3>
<ul>
<li>Each server has its own independent queue</li>
<li>Players are only queued for the specific backend they originally tried to connect to</li>
<li>The plugin keeps track of these separately, so if one server recovers, it doesn't affect queues for other servers</li>
</ul>
<p>This avoids bottlenecks and ensures fair reconnection handling across a multi-server network.</p>
<hr>
<h3>🏷️ Queue Tiers &amp; Priority Permissions</h3>
<p>The queue supports <strong>three tiers</strong> that determine reconnect order. Players are reconnected in tier order, with ties broken by join time.</p>

Tier | Permission | Description
-- | -- | --
BYPASS | vlh.queue.bypass / vlh.queue.bypass.<server> | Skips the queue entirely and reconnects first
PRIORITY | vlh.queue.priority / vlh.queue.priority.<server> | Moves ahead of normal players but behind bypass
NORMAL | (default) | Standard queue order, first-come first-served


<p><strong>Server-specific permissions</strong> (<code>vlh.queue.bypass.&lt;server&gt;</code>, <code>vlh.queue.priority.&lt;server&gt;</code>) apply only to the named backend server. The global variants (<code>vlh.queue.bypass</code>, <code>vlh.queue.priority</code>) apply across all servers.</p>
<blockquote>
<p>Example: A player with <code>vlh.queue.priority.survival</code> will be prioritised in <code>survival</code>'s queue but join the normal tier for any other server.</p>
</blockquote>
<hr>
<h3>🔄 Reconnect Process</h3>
<p>Once in the queue for a specific server:</p>
<ol>
<li>The player stays in Limbo.</li>
<li>Every <code>task-interval</code> seconds (default: <code>3</code>), the plugin:
<ul>
<li>Checks if their target server is online</li>
<li>If available, reconnects players <strong>in tier order</strong>, then by the order they joined that server's queue</li>
</ul>
</li>
<li>Every <code>queue-notify-interval</code> seconds (default: <code>30</code>), the player sees a message like:
<blockquote>
<p>"You're in queue position #2 for <code>server-a</code>. Reconnecting when possible..."</p>
</blockquote>
</li>
</ol>
<hr>
<h3>🛠 Maintenance-Aware Behavior</h3>
<p>If a backend is marked as <strong>under maintenance</strong>, the plugin will <strong>pause</strong> reconnection attempts for that server's queue until it's back online.</p>
<blockquote>
<p>This prevents spam and pointless retries while you're intentionally keeping a server offline.</p>
</blockquote>
<p>See <a>Maintenance Mode</a> for more.</p>
<hr>
<h3>🧼 When a Player Leaves the Queue</h3>
<p>Players are removed from the queue if:</p>
<ul>
<li>They successfully reconnect</li>
<li>They disconnect from the proxy</li>
<li>They're kicked or moved from Limbo by another plugin</li>
<li>The plugin times them out and sends them to the <code>direct-connect-server</code> (if configured)</li>
</ul>
<hr>
<h3>💡 Tips</h3>
<ul>
<li>Each backend has an isolated queue: fast recovery for one won't affect the others</li>
<li>Queue processing continues in the background even if players don't see queue messages</li>
<li>Velocity proxy restarts will reset the queues (they are stored in memory)</li>
<li>Grant <code>vlh.queue.bypass</code> sparingly — bypass players always reconnect before anyone else regardless of wait time</li>
</ul>