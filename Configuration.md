# Configuration

#### Table of Contents
1. [Example File](#)
1. [Explaination of Fields and Values](#)

## Example File
```json
{
 "localization": "en",
 "message_prefix_discord": "{world} | {sender}",
 "owner_id": "193970511615623168",
 "broadcasts": {
 "join_event": true,
 "leave_event": true,
 "hide_incognito_users": true,
 "death_event": true
 },
 "trigger": ",",
 "auto_delete_command_response": false,
 "client_id": "212766387960152066",
 "message_prefix_minecraft": "&a&l{guid}-{text channel} &r| &6&l{sender}",
 "auto_update": false,
 "permissions": {
 "level_3": [
 "12332131231231",
 "193970511615623168"
 ],
 "level_1": ["12332131231231"],
 "level_2": ["12332131231231"]
 },
 "bot_token": "MjEyNzY2Mzg3OTYwMTUyMDY2.C4p3BA.daeJPDaAU6cgDwRSiOcbUnAk5uY",
 "text_channels": [
 "212411288091885568",
 "3232323"
 ],
 "command_text_channel": {
 "help": [" "],
 "mod": [
 "289597207269736449",
 "289597291940020225",
 "2312321"
 ],
 "fun": [" "],
 "misc": [" "],
 "info": [" "]
 }
}
```

## Explaination of Fields and Values
The configuration file is divided into fields and values.  
Values are separated into three different types: Array, Boolean, and String. Strings are the most basic and represent any form of alpha-numeric text. They are contained in quotation marks `""`. Booleans are either `true`, or `false` - they do not require being contained. An Array is a group of Strings separated by a coma `,`.

### Fields
#### localization: [String Value]
Defines the bot's localization (or the language it associates and uses). Currently, only English ("en") and Polish ("pl") are fully implemented. If you would like to help with localization, contact @CyR1en on [the Discord](https://discord.gg/bETVHje)

#### bot_token: [String ]
The Bot Token for the plugin to associate with. You can grab the token from the the App you created during the installation process. If you need to grab it, go back to your [Discord Developers](https://discordapp.com/developers/docs/intro) hub, click *My Apps*, then select the bot's app. The plugin will not function without it.

#### client_id: [String ]


#### owner_id: [String ]


#### trigger: [String]


#### auto_delete_command_response: [Boolean]


#### auto_update: [Boolean]


#### text_channels: [Array]


#### message_prefix_discord: [String]


#### message_prefix_minecraft: [String]
Defines the prefix used for messages originating from Discord will be displayed to the Minecraft server.

#### broadcasts
You can tell the bot if you want certain events broadcasted or not. These are all booleans.
* join_event, leave_event, death_event
  * Pretty self explainatory
* hide_incognito_users
  * enables or disables the join and leave event for players that have the permission `minecordbot.incognito.*`
