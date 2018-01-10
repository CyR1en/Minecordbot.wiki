## Discord Commands Permissions
MineCordBot now uses Discord's permissions system to allow certain [commands](https://github.com/CyR1en/Minecordbot-v2/wiki/Commands) to be executed. There are two main permissions that a command will check and that is ADMINISTRATOR and SERVER OWNER.

### Clearance Levels
Below is a list of current commands, and the permission that is required to run them.

|      Command     | Required Level |
|:----------------:|:--------------:|
|       help       |      none      |
|       info       |      none      |
|       list       |      none      |
|       ping       |      none      |
|     setavatar    |      Owner     |
|      setgame     |      Owner     |
|    setnickname   |      Owner     |
|    setusername   |      Owner     |
|      shutdown    |      Owner     |
|       eval       |      Owner     |
| minecraftcommand | None, but Admin if not synced |
|      reload      |      Admin     |
|    textchannel   |      Admin (except when listing) |
|       purge      |      Admin     |
|      spoiler     |      Admin     |
|       poll       |      Admin     |

You can issue the `<command> help` to see what permission level is required.

## Minecraft Commands Permissions
Permission Nodes for the in-game commands are as follows:

| Node | Command |
|:---:|:---:|
| minecordbot.dme | /dme |
| minecordbot.reload | /minecordbot reload |
| minecordbot.dcmd | /dcmd |
| minecordbot.discordsync | allows players to use /mcbsync and /syncconfirm |
| minecordbot.incognito | No Command; hides event messages (leave/join) from Discord about the player |
