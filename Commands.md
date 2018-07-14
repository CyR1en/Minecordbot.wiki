# Commands
Bellow you will find a non-exhaustive list of commands you can issue to the bot from either Discord or Minecraft. For an explanation of permission levels, as well as a list of nodes, please refer to [Permissions](https://github.com/CyR1en/Minecordbot/wiki/Permissions).

## Discord Commands
Usage: command_executor (default: ,) + command.  
Arguments:
\<\> - Required Arguments
[] - Optional Argument

*   ,help
    *   Do \<Command\> help for a detailed help.
    *   Lists all the commands you can do from Discord
    *   Will show specific help for a given command.
*   ,setavatar \<URL\>
    *   Change the bot's avatar.
*   ,setgame \<string\>
    *   Tells the bot what to say that it's "playing" in the member's list.
*   ,setusername \<username\>
    *   Change the bot's Username (e.g.: MineCordBot \> McMessenger)
    *   Important: Limited to two changes/hr.
*   ,ping
    *   Test the responsiveness of the bot.
    *   The closer the Discord and Minecraft servers are to each other, the lower the latency (usually).
*   ,reload
    *   Reload config.json.
*   ,ls
    *   Lists online players in the Minecraft server.
*   ,mcmd \<command\>
    *   Pass a command to Minecraft.
*   ,info
    *   Print information about the bot.
*   ,textchannel \<list|add|remove\> \<textchannel id\>
    *   List bound channels or bind/unbind a text channel.
*   ,prefix \<discord:minecraft\> {replace} \<new prefix\>
    *   Check or edit prefixes of messages from Discord or Minecraft
*   ,purge \<number of message\>
    *   Delete a certain amount of previous messages.
*   ,poll \<question\> or \<question\>|\<option1\>|\<option2\>...
    *   Make a quick poll.
*   ,spoiler \<text\>
    *   Make a forum style spoiler.
*   ,eval \<script\>
    *   Nashorn JavaScript evaluation.
*   ,shutdown
    *   Shuts the bot down.

_More commands to come._

## Minecraft Commands
*   /dme \<description\>
    *   Just like /me, but connected to discord.
*   /minecordbot reload
    *   Reload botConfig.yml
*   /dcmd \<discord command\>
    *   Issue a discord command from in-game.
*   /mcbsync \<user id or user name\>
    *   First step on MCBSync.
*   /syncconfirm \<verification code\>
    *   Confirmation command for MCBSync.
