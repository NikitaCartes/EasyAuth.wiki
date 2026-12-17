## What does this do?

It allows players who have Mojang accounts to bypass the authentication process.
If a player is found with the Mojang API, they are treated as an online player, meaning that their client will get the encryption request etc.

For more technical information, see [#23](https://github.com/samolego/SimpleAuth/issues/23).

## How to enable it?
Set `online-mode` to `true` in server.properties.
Then, set the `premium-auto-login` to `true` in `main.conf`.

This creates a _mixed_ online mode server which allows players who have a Minecraft account to skip the login process. These players will have online-styled UUIDs as well.

On the other hand, players who don't own a Mojang account will be required to register/login every time they join the server, and will have offline-type UUIDs.

Enabling online mode prevents offline players with the same name as online players from joining the server.  
This can be prevented by enabling `offline-by-default` in `main.conf`. All players will be treated as offline, until they run command `/account markAsOnline <password>`.
The option `offline-players-with-premium-nicknames` in `extended.conf` sets what happens with these players, see [Premium nickname migration](https://github.com/NikitaCartes/EasyAuth/wiki/Premium-nickname-migration).  
  
Note: after marking themselves as online, they will lose villager discounts and pets, as they are based on UUID.

You can still force offline UUIDs for everyone by enabling `forced-offline-uuid` in `extended.conf`.

Note: this should be used only if you had your server running in offline mode, and you made the switch to use premiumAutoLogin AND your players already have e.g. villager discounts, pets, which are based on uuid.
Other things (advancements, playerdata) are migrated automatically, so think before enabling this.
In case an online-mode player changes username, they will lose all their stuff, unless you migrate it manually.

To force a player who has a Mojang account to being _offline_ (they will then be required to log in every time), you can run `/auth markAsOffline <username>` command.


## Invalid session
This happens when an offline player joins using an online username
You can fix that by. 
1) `auth markAsOffline <username>` will fix that for that one player
2) With `offline-by-default=true` all players will be treated offline until they run `account markAsOnline`