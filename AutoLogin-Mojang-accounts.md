## What does this do?

This feature allows players who have a Mojang account to bypass the authentication process. If a player is found with the Mojang API, they are treated as an online player. Thus their client gets the encryption request and so on. For more technical info, see [#23](https://github.com/samolego/SimpleAuth/issues/23).

## How to enable it?
Set `online-mode` to `true` in server.properties. Then set `premiumAutologin` to `true` in [EasyAuth's config file](https://github.com/NikitaCartes/EasyAuth/wiki/Config).

This creates a server with a "mixed" online mode. Players who have purchased Minecraft can skip the login process and have online-style UUIDs.  
On the other hand, players who do not own a Mojang account must register or log in every time they join the server. These players have offline-style UUIDs.

To force offline UUIDs for everyone anyway, enable `forcedOfflineUuids` in the config file.

Note: this option is useful only for a server that switched from offline mode to premiumAutologin, when the players already have, for example, villager discounts. The discounts are based on the UUID. The mod migrates other data (advancements, playerdata) automatically, so think before you enable this option. When an online-mode player changes their username, they lose all their data without a manual migration.

To mark a player who has a Mojang account as "force-offline" (the player must then log in every time), put their name (*lower case!*) in the `forcedOfflinePlayers` list in the config file.

## Offline player can't log in

The player probably has the same nickname as the Mojang account of another person. To allow the player to join, add them to the `forcedOfflinePlayers` list with the command `/auth addToForcedOffline <player>`.