# Permissions
## In Discord
MineCordBot uses a built-in permissions system to allow certain commands to execute in Discord. There are five main tiers (we've listed what we feel would be equivalent permissions inside Minecraft):
* level 0: Default - Everyone has this.
* level 1: "Moderator"
* level 2: "Admin"
* level 3: "Co-Owner"
* Owner: Can execute most all commands, defined by the `owner_id` in the config.

You can issue the `help` command followed by another to see what permission level is required, as well as what permission level you have.
eg. - `,help setavatar`

## In Game
Permission Nodes for the in-game commands are as follows:

| Node | Command |
|:---:|:---:|
| minecordbot.dme | /dme |
| minecordbot.reload | /minecordbot reload |
| minecordbot.dcmd | /dcmd |
| minecordbot.incognito | No Command; hides event messages (leave/join) from Discord about the player|
