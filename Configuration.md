# Configuration

#### Table of Contents
1. [Example File](https://github.com/CyR1en/Minecordbot/wiki/Configuration#example-file)
2. [Explaination of Fields and Values](https://github.com/CyR1en/Minecordbot/wiki/Configuration#explaination-of-fields-and-values)

## Example File
2.0.5 Default Generated File
```json
{
    "bot_token": "replace this with your bot token",
    "client_id": "replace this with your bot's client id",
    "owner_id": "replace this with your server owner id",
    "trigger": ",",
    "auto_delete_command_response": false,
    "auto_update": false,
    "localization": "en",
    "message_format": "&7",
    "text_channels": [
        "923823",
        "3232323"
    ],
    "blocked_bots": [
        "bot id's of",
        "bots you want to prevent from message relays"
    ],
    "blocked_command_prefix": [
        "bot command prefix",
        "that you want to prevent from message relay"
    ],
    "mod_channel": "place text channel id where you want to see messages with private message",
    "permissions": {
        "level_1": ["12332131231231"],
        "level_2": ["12332131231231"],
        "level_3": ["12332131231231"]
    },
    "message_prefix_discord": "Minecraft {sender}:",
    "message_prefix_minecraft": "Discord {sender}:",
    "broadcasts": {
        "allow_incognito": false,
        "death_event": true,
        "join_event": true,
        "leave_event": true,
        "hide_incognito_users": false
    },
    "command_text_channel": {
        "misc": [" "],
        "help": [" "],
        "fun": [" "],
        "info": [" "],
        "mod": [" "]
    }
}
```

## Explaination of Fields and Values
The configuration file is divided into fields and values.  
Values are separated into three different types: Array, Boolean, and String. Strings are the most basic and represent any form of alpha-numeric text. They are contained in quotation marks `""`. Booleans are either `true`, or `false` - they do not require being contained. An Array is a group of Strings separated by a coma `,`.

### Fields

#### bot_token: [String]
The API Token for the bot to use. (_Refer to [Installation](https://github.com/CyR1en/Minecordbot-v2/wiki/Installation)._)

#### client_id: [String]
The bot's Client ID. (_Refer to [Installation](https://github.com/CyR1en/Minecordbot-v2/wiki/Installation)._)

#### owner_id: [String]
The owner's client id string. Enable Discord's Developer Mode (User Settings > Appearance > Advanced), right click the User who's ID you need, and select "Copy ID" from the dropdown.

#### trigger: [String]
The character that starts all commands related to the bot. Choose something that isn't in use by another bot to prevent conflicts.

#### auto_delete_command_response: [Boolean]
The bot will try to delete it's responses from the Discord chat, providing a cleaner look for users. Disabled by default.

#### auto_update: [Boolean]
While 'true', the bot will try to check for updates against the latest released version. This is disabled in the default configuration.

#### localization: [String]
Defines the language used by the bot. Currently supported languages are: English (en) and Polish ("pl").

#### message_format: [String]
Defines how messages originating from discord will be displayed. Refer to [This Chart](http://ess.khhq.net/mc/) for formatting codes.

#### text_channels: [Array]
Channel IDs for which the bot attempts to bind itself to. Enable Discord's Developer Mode (User Settings > Appearance > Advanced), right click the channel you want, and select "Copy ID" from the dropdown.

#### blocked_bots: [Array]
Client IDs of bots that you don't want to have relayed to the Minecraft server. Commands will still execute. Enable Discord's Developer Mode (User Settings > Appearance > Advanced), right click the Bot for the ID you need, and select "Copy ID" from the dropdown.

#### blocked_command_prefix: [Array]
Executors for bots that you don't want to be broadcasted over to the Minecraft chat, for commands such as a music bot or a rank lookup.

#### mod_channel: [string]
Channel ID for a text channel that relays everything (such as commands and private messages). Enable Discord's Developer Mode (User Settings > Appearance > Advanced), right click the channel you want, and select "Copy ID" from the dropdown.

#### permissions: [Arrays]
_See [Permissions](https://github.com/CyR1en/Minecordbot-v2/wiki/Permissions) for an in-depth explaination._
Permission levels use a user's Client ID to assign levels. Enable Discord's Developer Mode (User Settings > Appearance > Advanced), right click the User who's ID you need, and select "Copy ID" from the dropdown.

#### message_prefix_discord: [String]
Defines the prefix used for messages originating from Minecraft will be displayed to the Discord server. You can add {rank} to display the PermissionsEX prefix, as well. (No other permission plugins supported at this time.)

#### message_prefix_minecraft: [String]
Defines the prefix used for messages originating from Discord will be displayed to the Minecraft server. Does not include color formatting (see `message_format`).

#### broadcasts
You can tell the bot if you want certain events broadcasted or not. These are all booleans.
* join_event, leave_event, death_event
  * Pretty self explainatory
* hide_incognito_users
  * enables or disables the join and leave event for players that have the permission `minecordbot.incognito.*`

#### command_text_channel
Allows you to bind certain command types to specific text channels. (Optional)