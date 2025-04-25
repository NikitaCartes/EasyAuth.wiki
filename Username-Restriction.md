## Invalid Character Kick
Minecraft player usernames must comply with certain restrictions when being set.
They can contain the following characters: `abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_`

To prevent players with strange usernames from connecting (in offline mode server), the EasyMod mod check username of a player.

To check whether a certain username is valid, you can use regex, set in `extened.conf`,
`username-regexp` (default value: `^[a-zA-Z0-9_]{3,16}$`).

Some websites can help with constructing regex, such as [debuggex.com](https://www.debuggex.com/r/xyvBEeM7LPnFlNit).