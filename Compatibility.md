# Compatibility
MineCordBot is compatible with most plugins. However, sometimes things need to be patched in for the general quality of life of another plugin - or as a feature request.

## Requesting Compatibility Patches
There is a dedicated channel on [The Discord](https://discord.gg/YnhQUbb) related to feature requests, simply mention it there and we'll see what is possible. Alternatively, you can fork the project and hack on the compatibility yourself - though we would love if you shared your changes with a Pull Request.

## Supported 3rd Party plugins
Here is a list of supported plugins. It's not complete, but these _have_ been confirmed to work, or have had a patch made just for them. If you find that any of these do not work, please [submit a bug report](https://github.com/CyR1en/Minecordbot/issues).

| Plugin | MCB Version | Notes |
|:---:|:---:|:---:|
| [Vault](https://www.spigotmc.org/resources/vault.41918/) | 1.6.1+ | Use Vault for prefixes etc. |
| [PermissionsEX](https://dev.bukkit.org/projects/permissionsex) | 2.0.0+ | Added ability to use {rank} in `message_prefix_minecraft` |
| [ChatWithStaff](https://www.spigotmc.org/resources/chatwithstaff-chat-with-your-staff-in-private.25182/) | 1.1.0 | Will not broadcast over Non-Moderator Discord Channels |
| [Multiverse](https://www.spigotmc.org/resources/multiverse-core.390/) | 2.0.5 | Added {world} prefix that grabs Multiverse alias |
| [SuperVanish](https://www.spigotmc.org/resources/supervanish-be-invisible.1331/) | 5.10.1+ | Hide join/quit. Configurable support |
| [mcMMO](www.spigotmc.org/resources/mcmmo.2445/) | 1.5.09-SNAPSHOT + | Added mcMMO admin/party chat support |
| [FactionChat](https://www.spigotmc.org/resources/factionchat.13562/) | 1.10.7+ | Hide private chats |
| [GriefPrevention](https://www.spigotmc.org/resources/griefprevention.1884/) | 16.7.1+ | Configurable visibility for soft-muted players |
| [Venture Chat](https://www.spigotmc.org/resources/venturechat.771/) | 2.2.1+ | <!--Note--> |

## Unsuported plugins
For various reasons, a plugin may remain unsupported for some time, or we may not have the means to make a patch. Either way, it's important to know what doesn't work. If you have the ability, please consider making a Pull Request!

| Plugin | Notes |
|:---:|:---:|
| [TownyChat](http://towny.palmergames.com/towny/townychat/) | Some text channels that should remain private are relayed to any bound channels. Support coming soon :tm: (Target: MCB 3.x). |
| [HeroChat 5](https://www.spigotmc.org/resources/herochat.19264/) ([and 6](https://www.spigotmc.org/resources/herochat-minecraft-chat-channels-50-off-for-1-12-release.34305/)) | Some text channels that should remain private are relayed to any bound channels. |
