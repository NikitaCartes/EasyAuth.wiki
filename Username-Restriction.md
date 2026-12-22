## Invalid Character Kick
Minecraft player usernames must follow certain rules. They can contain these characters: `abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_`

To prevent players with strange usernames from connecting to an offline-mode server, the mod checks the username of each player.

To check whether a certain username is valid, use the regex that is set in the config (default value: `^[a-zA-Z0-9_]{3,16}$`). Or use the website [debuggex.com](https://www.debuggex.com/r/xyvBEeM7LPnFlNit)