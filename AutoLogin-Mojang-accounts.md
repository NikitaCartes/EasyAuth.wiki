# AutoLogin for Mojang (premium) accounts

AutoLogin lets a player who owns Minecraft skip the login. A cracked (offline) player still
registers and logs in. A server with both groups is a "mixed" server.

## How AutoLogin works

EasyAuth looks up a joining player in the Mojang API. When the API knows the player, EasyAuth
treats the player as **online**. The client then gets the normal encryption request and an
online-style UUID, and EasyAuth authenticates the player automatically.

An offline player keeps an offline-style UUID and logs in on every join.

## Enabling AutoLogin

1. Set `online-mode=true` in `server.properties`.
2. Set `premium-auto-login=true` in `main.conf`. `true` is the **default**.

A Bedrock player from [Floodgate](Integrations) can also log in automatically. The option
`floodgate-auto-login` controls the Bedrock login, and the default is `true`.

## The same-name problem

With online mode active, EasyAuth normally rejects an offline player whose name matches a real
Mojang account. Two options answer this problem:

* **`offline-by-default=true`**: EasyAuth treats every player as offline until the player runs
  `/account online <password>`. The option prevents "invalid session" errors. After the command,
  EasyAuth verifies the player against the Mojang API and gives the player an online UUID
* **`prevent-offline-players-with-online-usernames=true`**: EasyAuth blocks an offline player who
  uses a name that belongs to a Mojang account

> A switch to an online account changes the UUID of the player, so the player loses every
> UUID-based item of data, such as villager discounts and tamed pets. EasyAuth migrates
> advancements and player data automatically.

## Admin control

* `/auth markAsOnline <username>`: Verify the player against Mojang and flag the account as online
* `/auth markAsOffline <username>`: Treat the player as offline and always require a login

## `forced-offline-uuid`

**Caution: `forced-offline-uuid` rewrites the UUID of every player to the offline style.** An
online player who then changes username loses all world data, unless an admin migrates the data
by hand.

The option lives in `extended.conf`, and the default is `false`. Set the option to `true` only
when all three conditions are true:

* The server ran in offline mode
* The server now moves to `premium-auto-login`
* The players already have UUID-based data, such as villager discounts and tamed pets

Other data, advancements and player data, migrates automatically.

For UUID control per player, see [UUID management](UUID-Management).
