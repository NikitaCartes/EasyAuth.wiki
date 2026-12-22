## What does this do?

This feature allows players who have Mojang accounts to bypass the authentication process.
If a player is found with the Mojang API, they are treated as an online player. Thus their client gets the encryption request and the Mojang session check.

For more technical information, see [#23](https://github.com/samolego/SimpleAuth/issues/23).

## How to enable it?
Set `online-mode` to `true` in server.properties.
The option `premium-auto-login` in `main.conf` is `true` by default.

This creates a server with a _mixed_ online mode. Players who have a Minecraft account can skip the login process. These players also have online-style UUIDs.

On the other hand, players who do not own a Mojang account must register or log in every time they join the server. These players have offline-style UUIDs.

The option `offline-players-with-premium-nicknames` in `extended.conf` sets what happens when an offline player uses the nickname of a premium account, see [Premium nickname migration](Premium-nickname-migration). Not released yet: available in the version after 3.5.3.  
With `offline-by-default=true` in `main.conf`, all new players are offline players until they run the command `/account online <password> true`.
  
Note: a player who marks the account as online loses villager discounts and pets, because discounts and pets are based on the UUID.

To force offline UUIDs for everyone anyway, enable `forced-offline-uuid` in `extended.conf`.

Note: this option is useful only for a server that switched from offline mode to `premium-auto-login`, when the players already have villager discounts or pets. Discounts and pets are based on the UUID.
The mod migrates other data (advancements, playerdata) automatically, so think before you enable this option.
When an online-mode player changes their username, they lose all their data without a manual migration.

To make a player who has a Mojang account _offline_, run the `/auth markAsOffline <username>` command. The player must then log in every time.


## Invalid session
This happens when an offline player joins with the nickname of a premium account, and EasyAuth expects the premium player.
For example, the premium player joined the server before, or the Mojang API does not answer and the nickname is not registered.
To fix the error, use one of these options:
1) `/auth markAsOffline <username>` fixes the error for one player
2) With `offline-by-default=true` EasyAuth treats all new players as offline players until they run `/account online <password> true`
