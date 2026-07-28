# UUID management

Each account can have a **forced UUID**. A forced UUID is a fixed UUID that EasyAuth uses for the
player instead of the default offline UUID or online UUID. A forced UUID preserves the player data
when an admin moves a player between an offline identity and an online identity. A forced UUID
also binds a cracked player to a specific UUID.

### Commands

| Command                           | Permission | Description                                                                                                    |
|-----------------------------------|------------|------------------------------------------------------------------------------------------------------------------|
| `/auth getUuid <username>`        | op 3       | Show the offline UUID, the forced UUID if set, and the current UUID if the player is online. All are click-to-copy. |
| `/auth setUuid <username> <uuid>` | op 4       | Force a UUID for the player.                                                                                      |
| `/auth clearUuid <username>`      | op 4       | Remove the forced UUID. The player returns to the default behavior.                                               |

The `<uuid>` argument must be a valid UUID, for example `069a79f4-44e9-4726-a5be-fca90e38aaf5`.

### Behavior

* EasyAuth kicks an online player when an admin sets or clears the forced UUID. The player rejoins
  with the new UUID.
* EasyAuth stores the forced UUID of each account in the [database](Databases) (`forced_uuid`).
* The forced UUID is separate from the server-wide `forced-offline-uuid` option, which rewrites
  **all** UUIDs to the offline style. See [AutoLogin](AutoLogin-Mojang-accounts).
