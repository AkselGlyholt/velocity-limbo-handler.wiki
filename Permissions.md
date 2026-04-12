<h2>🔐 Permissions</h2>
<p>VelocityLimboHandler uses a small set of permission nodes to control queue behaviour. These can be assigned through any Velocity-compatible permissions plugin (e.g. LuckPerms).</p>
<hr>
<h3>📋 Permission Nodes</h3>

Permission | Description
-- | --
vlh.queue.bypass | Skip the queue entirely on all servers — reconnects before all other players
vlh.queue.bypass.<server> | Same as above, but only for the specified server
vlh.queue.priority | Move ahead of normal players in the queue on all servers
vlh.queue.priority.<server> | Same as above, but only for the specified server


<p>Replace <code>&lt;server&gt;</code> with the backend server name as defined in your Velocity config, e.g. <code>vlh.queue.priority.survival</code>.</p>
<hr>
<h3>🏷️ Queue Tiers</h3>
<p>Permissions map to three internal tiers. When a server becomes available, players are reconnected in this order:</p>
<ol>
<li><strong>BYPASS</strong> — reconnected first, regardless of how long others have waited</li>
<li><strong>PRIORITY</strong> — reconnected after all bypass players, but before normal players</li>
<li><strong>NORMAL</strong> — default tier, first-come first-served</li>
</ol>
<p>Within each tier, players are ordered by how long they've been waiting.</p>
<hr>
<h3>🌐 Global vs. Server-Specific</h3>
<p>Each permission has both a global and a server-specific variant:</p>
<ul>
<li><strong>Global</strong> (<code>vlh.queue.bypass</code>, <code>vlh.queue.priority</code>) — applies to every server's queue</li>
<li><strong>Server-specific</strong> (<code>vlh.queue.bypass.&lt;server&gt;</code>, <code>vlh.queue.priority.&lt;server&gt;</code>) — applies only to that server's queue</li>
</ul>
<p>Server-specific permissions take precedence if both are assigned. For example, a player with <code>vlh.queue.bypass.survival</code> gets bypass on <code>survival</code> even if they don't have the global <code>vlh.queue.bypass</code>.</p>
<hr>
<h3>⚠️ Notes</h3>
<ul>
<li>Players with no permission node default to the <strong>NORMAL</strong> tier automatically — no explicit permission is needed</li>
<li><code>BYPASS</code> should be granted sparingly; a large number of bypass players will consistently push normal players further back</li>
<li>There is no permission to restrict players <em>from</em> being queued — the queue applies to everyone who connects to an unavailable server</li>
</ul>