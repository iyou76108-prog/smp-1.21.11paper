# Simple Voice Chat + TAB

## Required server plugins

- Simple Voice Chat Bukkit/Paper plugin
- PlaceholderAPI
- TAB
- LuckPerms
- Vault (for prefixes with EssentialsX)

## Client requirement

Every player who wants to speak or hear proximity voice must install the Simple Voice Chat client mod matching Minecraft 1.21.11 and their client loader. Players without it can still join the server, but cannot use voice.

## UDP port

Simple Voice Chat uses UDP 24454 by default. In the Minely panel, allocate/open a UDP port and set the same port in `plugins/voicechat/voicechat-server.properties` (property: `port`). If the host assigns a different UDP port, use that assigned number, not 24454. Restart the server after changing it.

## TAB voice status

Simple Voice Chat provides PlaceholderAPI placeholders:
- `%voicechat_installed%` — player has the voice mod
- `%voicechat_not_installed%` — player does not have the mod
- `%voicechat_disabled%` — player's voice chat is disabled

These placeholders are documented by the Simple Voice Chat project and are not a third-party voice-status plugin. They may be empty until configured in the voicechat translations file. TAB supports PlaceholderAPI placeholders in player name formatting. Use a compact indicator, for example:
- voice available: green microphone icon
- not installed: grey dash
- disabled: yellow muted icon

Exact formatting should be tested in-game with one player who has the mod and one who does not. Do not rely on the separate vcPlaceholder plugin for this setup: its current listed requirement is Paper 26.2+, not Paper 1.21.11.

## TAB design

Use TAB for:
- header/footer with server name and online count
- LuckPerms group prefixes
- player sorting by staff rank
- voice status indicator next to each name

Keep animations subtle and avoid huge scoreboards to reduce clutter.
