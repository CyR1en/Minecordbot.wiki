# Permissions
## In Discord
MineCordBot uses a built-in permissions system to allow certain [commands](https://github.com/CyR1en/Minecordbot-v2/wiki/Commands) to execute in Discord. There are five main tiers (we've listed what we feel would be equivalent permissions inside Minecraft):
* level 0: Default - Everyone has this.
* level 1: "Moderator"
* level 2: "Admin"
* level 3: "Co-Owner"
* Owner: Can execute most all commands, defined by the `owner_id` in the config.
### Clearance Levels
Below is a list of current commands, and the permission levels required to run them.

|      Command     | Required Level |
|:----------------:|:--------------:|
|       help       |        0       |
|       info       |        0       |
|       list       |        0       |
|       ping       |        0       |
|     setavatar    |        2       |
|      setgame     |        2       |
|    setnickname   |        2       |
|    setusername   |        2       |
| minecraftcommand |        3       |
|    permission    |        3       |
|      reload      |        3       |
|    textchannel   |        3       |
|       eval       |      OWNER     |

You can issue the `help` command followed by another to see what permission level is required, as well as what permission level you have. eg. - `,help setavatar`

## In Game
Permission Nodes for the in-game commands are as follows:

| Node | Command |
|:---:|:---:|
| minecordbot.dme | /dme |
| minecordbot.reload | /minecordbot reload |
| minecordbot.dcmd | /dcmd |
| minecordbot.incognito | No Command; hides event messages (leave/join) from Discord about the player|
