## What does this do?

It allows players that have Mojang account to bypass the authentication process.
If player founded with the Mojang API, they are treated as online player,
meaning that client will get the encryption request etc. For more technical information,
see [#23](https://github.com/samolego/SimpleAuth/issues/23).

## How to enable it?
You have to set `online-mode` to `true` in server.properties.
Then set the `premium-auto-login` to `true` in `main.conf`.

This will create a "mixed" online mode server—players that have purchased Minecraft will be able to skip the login process and will have online-styled UUIDs as well.  
On the other hand, players that don't own the Mojang account will have to register / login every time they join the server and will have offline-type UUIDs.  
Enabling online mode will prevent offline players with the same name as online players from joining the server.  
You can prevent this by enabling `offline-by-default` in `main.conf`. All players will be treated as offline, until they run command `/account markAsOnline <password>`.  
Note: after marking themselves as online, they will lose villager discounts and pets, as they are based on UUID.

You can still force offline UUIDs for everyone by enabling `forced-offline-uuid` in `extened.conf`.

Note: this should be used only if you had your server running in offline mode,
and you made the switch to use premiumAutoLogin AND your players already have e.g. villager discounts,
pets, which are based on uuid.
Other things (advancements, playerdata) are migrated automatically, so think before enabling this.
In case an online-mode player changes username, they will lose all their stuff, unless you migrate it manually.

If you want to mark a player who has a Mojang account as "force-offline" (they will still have to log in every time), you can run `/auth markAsOffline <username>` command.


## Invalid session
This happens when an offline player joins using an online username
You can fix that by. 
1) `auth markAsOffline <username>` will fix that for that one player
2) With `offline-by-default=true` all players will be treated offline until they run `account markAsOnline`