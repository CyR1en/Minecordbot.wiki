# Commands
Bellow you will find a non-exhaustive list of commands you can issue to the bot from either Discord or Minecraft. For an explanation of permission levels, as well as a list of nodes, please refer to [Permissions](https://github.com/CyR1en/Minecordbot-v2/wiki/Permissions).

## Discord Commands
Usage: command_executor (default: ,) + command.  
Arguments:
<> - Required Arguments
[] - Optional Argument

* ,help [command]
  * Lists all the commands you can do from Discord
  * Will show specific help for a given command.
* ,setavatar <URL>
  * Change the bot's avatar.
* ,setgame <string>
  * Tells the bot what to say that it's "playing" in the member's list.
* ,setusername <username>
  * Change the bot's Username (e.g.: MineCordBot > McMessenger)
  * Important: Limited to two changes/hr.
* ,setstreaming <title(can be anything)> <stream link - only streaming links>
  * Let the bot stream something for the server.
* ,ping
  * Test the responsiveness of the bot.
  * The closer the Discord and Minecraft servers are to each other, the lower the latency (usually).
* ,reload
  * Reload config.json.
* ,ls
  * Lists online players in the Minecraft server.
* ,mcmd <command>
  * Pass a command to Minecraft.
* ,info
  * Print information about the bot.
* ,shutdown
  * Shuts down the bot.
* ,setexecutor <executor>
  * Sets the executor for the bot. Useful if it's conflicting with another bot's commands.
  * E.g.: `!setexecutor ^` -> `^setavatar <url>`
* ,invite
  * Sends you the Oauth2 link to add the bot easily to another server.
* ,textchannel <list|add|remove> <textchannel id>
  * List bound channels or bind/unbind a text channel.
* ,prefix <discord:minecraft> [replace] <new prefix>
  * Check or edit prefixes of messages from Discord or Minecraft

_More commands to come._

## Minecraft Commands
* /dme <description>
  * Just like /me, but connected to discord.
* /minecordbot reload
  * Reload botConfig.yml
* /dcmd <discord command>
  * Issue a discord command from in-game.
