# UUID management

Each account can have a **forced UUID**, a fixed UUID EasyAuth uses for that player instead of
the default offline or online one. It preserves player data when switching a player between
offline and online identities, or binds a cracked player to a specific UUID.

### Commands

| Command                           | Permission  | Description                                                                                                |
|-----------------------------------|-------------|------------------------------------------------------------------------------------------------------------|
| `/auth getUuid <username>`        | op 3        | Show the player's offline UUID, forced UUID (if any), and current UUID (if online). All are click-to-copy. |
| `/auth setUuid <username> <uuid>` | op 4        | Force a UUID for the player.                                                                               |
| `/auth clearUuid <username>`      | op 4        | Remove the forced UUID, reverting to default behaviour.                                                    |

The `<uuid>` must be a valid UUID (e.g. `069a79f4-44e9-4726-a5be-fca90e38aaf5`).

### Behaviour

* When you set or clear a forced UUID for an **online** player, EasyAuth kicks them so they rejoin
  with the new UUID.
* EasyAuth stores the forced UUID per account in the [database](Databases) (`forced_uuid`).
* This is separate from the server-wide `forced-offline-uuid` option (see
  [AutoLogin](AutoLogin-Mojang-accounts)), which rewrites *all* UUIDs to offline style.
