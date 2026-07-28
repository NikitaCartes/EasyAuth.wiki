# AutoLogin for Mojang (premium) accounts

EasyAuth can let players who own Minecraft skip the login process entirely, while cracked
(offline) players still register and log in. This creates a "mixed" server.

## How it works

When EasyAuth finds a joining player in the Mojang API, it treats that player as **online**:
the client gets the normal encryption request and an online-style UUID, and EasyAuth
authenticates them automatically. Offline players keep offline-style UUIDs and must log in every time.

## Enabling it

1. Set `online-mode=true` in `server.properties`.
2. Set `premium-auto-login=true` in `main.conf` (this is the **default**).

Bedrock players via [Floodgate](Integrations) can auto-login too, controlled by
`floodgate-auto-login` (default `true`).

## The same-name problem

With online mode on, EasyAuth normally rejects an offline player whose name matches a real Mojang
account. Two options handle this:

* **`offline-by-default=true`**: EasyAuth treats every player as offline until they opt in with
  `/account online <password>`. This prevents "invalid session" errors. After opting in, EasyAuth
  verifies them against the Mojang API and switches them to an online UUID.
* **`prevent-offline-players-with-online-usernames=true`**: block offline players from using a
  name that belongs to a Mojang account.

> Switching a player to online changes their UUID, so the player loses anything UUID-based
> (villager discounts, tamed pets). EasyAuth migrates advancements and player data automatically.

## Admin control

* `/auth markAsOnline <username>`: verify against Mojang and flag the account as online.
* `/auth markAsOffline <username>`: force a player to always log in (treated as offline).

## `forced-offline-uuid`

`forced-offline-uuid` (in `extended.conf`, default `false`) rewrites **all** player UUIDs to offline
style. Only use this if you previously ran an offline server and are switching to
`premium-auto-login` **and** your players already have UUID-based data (villager discounts, pets).
Other data (advancements, player data) migrates automatically. If an online player later changes
their username they lose everything unless you migrate it manually. Think before enabling.

For per-player UUID control, see [UUID management](UUID-Management).
