# One-archive installation checklist

Download the whole repository as a ZIP from GitHub using **Code -> Download ZIP**. This archive contains the setup guides and configuration templates, not third-party plugin JARs or the Hoplite creator's resource pack.

## Install on Minely

1. Stop the server and make a backup.
2. Upload the Paper 1.21.11 plugin JARs to `/plugins/`.
3. Start once to let plugins generate their folders, then stop again.
4. Install the Hoplite Weapons datapack into `/world/datapacks/` (or the active world's datapacks folder). Keep its required resource pack as a separate client/server resource-pack ZIP; follow the creator's page for the matching release.
5. Put TAB and EssentialsX config files into their generated plugin folders only after checking the version-specific defaults.
6. Start the server and inspect the console for errors.
7. Run `/reload` is not recommended; restart instead.
8. Test voice with two clients and test every staff group with non-op accounts.

## Plugin checklist

- Simple Voice Chat (Paper/Bukkit)
- TAB
- PlaceholderAPI
- LuckPerms
- EssentialsX
- EssentialsXSpawn
- Vault
- CoreProtect (recommended for rollback/audit)
- spark (profiling)

## Licensing and downloads

Download each plugin from its official project page. Do not redistribute third-party JARs without permission. Hoplite Weapons is marked ARR by its creator, so download its datapack and required resource pack from the creator's official Modrinth page.

- Hoplite Weapons: https://modrinth.com/datapack/vreds-hoplite-weapons
- Simple Voice Chat: https://modrinth.com/plugin/simple-voice-chat
- TAB: https://modrinth.com/plugin/tab
- PlaceholderAPI: https://www.spigotmc.org/resources/placeholderapi.6245/
- LuckPerms: https://luckperms.net/download
- EssentialsX: https://modrinth.com/plugin/essentialsx
- Vault: https://www.spigotmc.org/resources/vault.34315/
