# Staff roles and LuckPerms

Target: Paper 1.21.11. Install LuckPerms (Bukkit/Paper), EssentialsX, EssentialsXSpawn, Vault, TAB and PlaceholderAPI.

## Groups

Create groups:
```
/lp creategroup owner
/lp creategroup admin
/lp creategroup moderator
/lp creategroup helper
/lp creategroup media
/lp group default parent add default
/lp group owner parent add admin
```

Suggested inheritance (set parents in this order):
- owner: inherits admin
- admin: inherits moderator
- moderator: inherits helper
- helper: inherits default
- media: inherits default

Use the LuckPerms web editor for safe permission assignment:
`/lp editor`

Do not give wildcard permissions (`*`) to helpers, moderators or media.

## Suggested permission policy

- default: basic homes/warps/teleport requests only if desired.
- helper: chat moderation and player assistance; no ban, op, gamemode, world edit or permission management.
- moderator: kick, mute, temporary ban and inspect tools; no LuckPerms administration.
- media: cosmetic/social permissions only; no moderation powers by default.
- admin: server management.
- owner: full access.

EssentialsX permission nodes should be granted individually. Examples:
- `essentials.home`, `essentials.sethome`, `essentials.delhome`
- `essentials.spawn`
- `essentials.tpa`, `essentials.tpahere`, `essentials.tpaccept`, `essentials.tpdeny`
- `essentials.msg`, `essentials.reply`
- `essentials.kick`, `essentials.mute`, `essentials.tempmute`, `essentials.tempban`

Check exact nodes against the installed EssentialsX version before granting. Avoid broad `essentials.*`.

## Important

Run commands in console or as an operator. Remove temporary OP after LuckPerms is configured. Test every group with a non-op test account before opening the server.
