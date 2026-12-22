## Invalid Character Kick
Minecraft usernames must follow certain rules.
They can contain these characters: `abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_`

To prevent players with strange usernames from connecting, the EasyAuth mod checks the username of each player that joins.

The regular expression `username-regexp` in `extended.conf` sets which usernames are valid
(default value: `^[a-zA-Z0-9_]{3,16}$`).
With `floodgate-bypass-regex=true` (default), Bedrock players from Floodgate skip this check (Fabric only).
`/migrate` also checks the new nickname with `username-regexp`.

Some websites help to build a regular expression, for example [debuggex.com](https://www.debuggex.com/r/xyvBEeM7LPnFlNit).
