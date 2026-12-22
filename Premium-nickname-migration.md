# Premium nickname migration

This feature is not released yet. The version after 3.5.3 will include the feature.

This page explains what EasyAuth does when an offline player and a premium player use the same nickname.
The option `offline-players-with-premium-nicknames` in `extended.conf` controls this behavior.

The option applies only when `online-mode=true` in `server.properties`.
With `online-mode=false`, all players are offline players and the option has no effect.

## Terms

| Term             | Meaning                                                                                                                                                                                               |
|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Premium account  | A paid Minecraft account.                                                                                                                                                                             |
| Premium player   | A player with a premium account.                                                                                                                                                                      |
| Offline player   | A player without a premium account, or a player that joins from an offline launcher.                                                                                                                  |
| Premium nickname | A nickname of a premium account.<br/>Note: The Mojang API ignores the letter case. With `allow-case-insensitive-username=true`, a nickname is premium only in the letter case of the premium account. |
| Premium UUID     | The UUID of the premium account.                                                                                                                                                                      |
| Offline UUID     | The UUID that the server calculates from the nickname. A forced UUID (`/auth setUuid`) replaces the offline UUID.                                                                                     |
| Entry            | The EasyAuth record of a nickname. The entry keeps the password and a mark: online, offline or unknown.                                                                                               |
| Registered       | The entry has a password. When the global password is not single-use, an entry is registered after the first login.                                                                                   |
| Offline owner    | The offline player that registered the entry.                                                                                                                                                         |
| Premium owner    | The premium player whose account has the nickname.                                                                                                                                                    |

The player data of an account is in files with the UUID in the file name:
`playerdata/<uuid>.dat`, `advancements/<uuid>.json` and `stats/<uuid>.json` in the world folder.
Thus an offline account and a premium account with one nickname have different player data.

## The option

```hocon
# config/EasyAuth/extended.conf
offline-players-with-premium-nicknames = MIGRATE_ON_PREMIUM_JOIN
```

| Value                               | New offline player with a premium nickname | Registered offline player, before the premium player joins | Premium player joins when a registered offline account has the nickname |
|-------------------------------------|--------------------------------------------|------------------------------------------------------------|-------------------------------------------------------------------------|
| `ALLOW`                             | Joins and registers                        | Plays                                                      | Logs in to the offline account with its password                        |
| `MIGRATE_ON_PREMIUM_JOIN` (default) | Joins and registers                        | Plays                                                      | Uses `/login` to keep the progress or `/claim` to start over            |
| `BLOCK_REGISTRATION`                | Kicked                                     | Plays                                                      | Uses `/login` to keep the progress or `/claim` to start over            |
| `MIGRATE_ALWAYS`                    | Kicked                                     | Must use `/migrate`                                        | Uses `/login` to keep the progress or `/claim` to start over            |

After `/claim`, the offline owner must use `/migrate` for all values of the option.

The kicked player sees this message:

> This nickname belongs to a premium Minecraft account. Join with a different nickname.

Select the value for the server:

- `ALLOW`: The behavior of older EasyAuth versions. The offline player keeps the nickname
- `MIGRATE_ON_PREMIUM_JOIN`: Offline players can use any free nickname. The premium owner gets the nickname at their first join
- `BLOCK_REGISTRATION`: New offline players cannot register a premium nickname. Registered offline accounts keep the nickname until the premium owner joins
- `MIGRATE_ALWAYS`: All offline accounts with premium nicknames move to new nicknames, even when the premium owner never joins.

### Update from older versions

Older versions had two options: `prevent-offline-players-with-online-usernames` and `check-offline-players-with-online-usernames`.
At the first start of the new version, EasyAuth reads the two options and sets the new option:

| Old options                                                    | New value                 |
|----------------------------------------------------------------|---------------------------|
| `prevent-...=true` (the value of `check-...` is not important) | `BLOCK_REGISTRATION`      |
| `prevent-...=false`, `check-...=true`                          | `MIGRATE_ON_PREMIUM_JOIN` |
| Both `false`                                                   | `ALLOW`                   |

Both old options were `false` by default. Thus a server that did not change them keeps the old behavior with `ALLOW`.
A new installation uses `MIGRATE_ON_PREMIUM_JOIN`.

## Commands

| Command                              | Who uses it                           | Result                                                                |
|--------------------------------------|---------------------------------------|-----------------------------------------------------------------------|
| `/login <password>`                  | Premium player in a contested session | Links the offline account to the premium account. The progress stays. |
| `/claim`                             | Premium player in a contested session | Takes the nickname and starts over.                                   |
| `/migrate <new nickname> <password>` | Offline player in a displaced session | Moves the account and the progress to a new nickname.                 |

The permissions are `easyauth.commands.claim` and `easyauth.commands.migrate`. Both are `true` by default.
In other sessions, `/claim` and `/migrate <new nickname> <password>` reply with "You cannot use this command now."

## Sessions with a conflict

### Contested session

A contested session starts when a premium player joins with the nickname of a registered offline account.
The premium player passes the Mojang session check. Then EasyAuth puts the player into the offline account.
The player gets the offline UUID and the offline player data, then must authenticate. The player sees this message:

> An offline player already uses this nickname.
> Use `/login <password>` with the password of that account to keep its progress,
> or use `/claim` to take the nickname and start over.

`/register` is not available in a contested session.
With `allow-case-insensitive-username=false`, the player uses the letter case of the offline account during the contested session.

### Displaced session

A displaced session starts when an offline player joins with a nickname that now belongs to a premium player.
The offline player gets the offline UUID and the old player data, but cannot log in.
`/login` and `/register` are not available. The player sees this message:

> This nickname now belongs to a premium Minecraft account.
> Use `/migrate <new nickname> <password>` to move your account and progress to a new nickname.

EasyAuth never authenticates a contested session or a displaced session automatically.
IP sessions (`session-timeout`), `premium-auto-login`, `floodgate-auto-login` and `skip-all-auth-checks` do not apply to these sessions.

### /login in a contested session

1. EasyAuth checks the password of the offline account. `max-login-tries` applies, as for a normal `/login`.
2. EasyAuth marks the entry as online and saves the premium UUID in the entry. The player stays in the offline account until they leave.
3. At the next join, the player passes the Mojang session check and gets the premium UUID.
   EasyAuth copies the player data, advancements and statistics from the offline account to the premium UUID.
   The files of the offline account have the forced UUID of the entry.
   Without a forced UUID, the files have the offline UUID of the nickname in the letter case of the entry.
   EasyAuth does the same for every premium player without files of their own.
4. The password stays. With `premium-auto-login=false`, the player logs in with the same password.

After EasyAuth links the accounts, an offline client cannot join with this nickname, because the Mojang session check fails.

### /claim in a contested session

1. EasyAuth marks the entry as online and saves the premium UUID in the entry.
   The entry keeps the old password separately for the `/migrate` command of the offline owner.
2. The server disconnects the player with the message "The nickname is now yours. Rejoin."
3. At the next join, the player gets the premium UUID and starts over. EasyAuth does not copy the offline files.
4. The account has no password. With `premium-auto-login=false`, the player must register a new password with `/register`.

### /migrate in a displaced session

EasyAuth checks the command in this sequence:

1. The server did not kick the player for wrong passwords in the last `reset-login-attempts-timeout` seconds.
   Otherwise, `/migrate` kicks the player again.
2. The new nickname matches `username-regexp`.
3. The new nickname is not the old nickname in a different letter case.
4. The password is the password of the offline account.
   A wrong password counts toward `max-login-tries`. After the last try, the server kicks the player.
   These counters are in memory. A server restart resets them.
5. The new nickname is not a premium nickname.
   When the Mojang API does not answer, the player sees the message "Could not check the nickname. Try again later."
6. The new nickname is free.

A nickname is taken when one of these conditions is true:

- The entry has a password
- The entry is marked online
- The entry has a forced UUID
- A player with this nickname is on the server.

An entry of an offline player that did not register is free.
`/migrate` replaces the player files of that entry.

When all checks pass, EasyAuth does these steps:

1. EasyAuth creates the account for the new nickname with the same password and registration date.
   EasyAuth reserves the new nickname at once.
2. The server disconnects the player with the message "Your account moved to `<new nickname>`. Join with this nickname."
3. The server saves the player. Then EasyAuth moves the files from the old UUID to the offline UUID of the new nickname:
   `playerdata/<uuid>.dat`, `playerdata/<uuid>.dat_old`, `advancements/<uuid>.json` and `stats/<uuid>.json`.
4. After all files move, EasyAuth removes the offline password from the old entry.
   With `MIGRATE_ALWAYS`, when the premium owner did not use `/login` or `/claim` yet, the old entry also loses the password and the mark.
   The premium owner then gets the nickname at the next join.
5. The player joins with the new nickname and logs in with the old password.

When a file move fails, EasyAuth moves the files back.
The old entry keeps the files and the offline password, and the server log shows the error.
EasyAuth also removes the password from the new nickname. The new nickname is then free again.
The player can join with the old nickname and use `/migrate` again.
When a file does not move back, the new nickname keeps the password, and the server log names the files to move back manually.

`/migrate` moves only the four files above. This data does not move:

- Scoreboard scores and teams
- Whitelist, operator and ban entries
- Pets, villager prices and other world data that uses the old UUID
- Data of other mods.

When the server uses a whitelist, add the new nickname to the whitelist before the player joins.

## Diagrams

### Login decision

EasyAuth makes this decision when a player joins, before the Mojang session check.

```mermaid
flowchart TD
    join([A player joins]) --> markedOnline{Entry marked online?}
    markedOnline -- yes --> claimed{"Offline password kept by /claim<br/>and the client is not the premium player?"}
    claimed -- yes --> displaced[["Displaced session<br/>only /migrate"]]
    claimed -- no --> mojang["Mojang session check<br/>premium UUID"]
    markedOnline -- no --> valid{Valid Mojang nickname?}
    valid -- no --> offlineMark["Offline login<br/>entry marked offline"]
    valid -- yes --> skip{"Entry marked offline<br/>and no check necessary?"}
    skip -- yes --> offline["Offline login<br/>offline UUID"]
    skip -- no --> api{"Mojang API:<br/>premium nickname?"}
    api -- no answer --> registered1{Registered?}
    registered1 -- yes --> offline
    registered1 -- no --> mojang
    api -- no --> offlineMark
    api -- "yes, the client is<br/>the premium player" --> registered2{Registered?}
    registered2 -- no --> mojangMark["Mojang session check<br/>entry marked online"]
    registered2 -- yes --> allow{"ALLOW?"}
    allow -- yes --> offlineMark
    allow -- no --> contested[["Contested session<br/>/login or /claim"]]
    api -- "yes, the client is<br/>another player" --> value{Value of the option}
    value -- "ALLOW or<br/>MIGRATE_ON_PREMIUM_JOIN" --> offlineMark
    value -- BLOCK_REGISTRATION --> registered3{Registered?}
    registered3 -- yes --> offlineMark
    registered3 -- no --> kick(["Kick"])
    value -- MIGRATE_ALWAYS --> registered4{Registered?}
    registered4 -- yes --> displaced
    registered4 -- no --> kick
```

The client is the premium player when the UUID that the client sends is the premium UUID.
The Mojang session check then proves the UUID. An offline client sends its offline UUID.

When `/claim` and `/migrate` are not available, EasyAuth uses the offline login in place of the contested session.
See "Interaction with other options".

An entry marked offline needs no check in these cases:

- The value is `ALLOW`
- The value is `MIGRATE_ON_PREMIUM_JOIN` and the client sends the offline UUID
- The value is `BLOCK_REGISTRATION`, the entry is registered, and the client sends the offline UUID
- An administrator marked the entry offline with `/auth markAsOffline`.

### Owner of a nickname

| State            | Entry                                                           | Who plays with the nickname                                                         |
|------------------|-----------------------------------------------------------------|-------------------------------------------------------------------------------------|
| Offline account  | Password, marked offline                                        | The offline player, with the offline UUID                                           |
| Linked account   | Password of the offline account, marked online, premium UUID    | The premium player, with the progress of the offline account                        |
| Claimed nickname | No password, marked online, premium UUID, offline password kept | The premium player, with empty progress. The offline owner can only use `/migrate`. |
| Free nickname    | No password, not marked                                         | Nobody until the premium player joins                                               |
| Premium account  | Marked online                                                   | The premium player                                                                  |

With `ALLOW`, the premium player never gets a contested session. Thus an offline account stays an offline account.
`/migrate` also creates a new offline account with the new nickname.

### Example: MIGRATE_ON_PREMIUM_JOIN

```mermaid
sequenceDiagram
    actor O as Offline player Steve
    actor P as Premium player Steve
    participant S as Server

    O->>S: Joins and registers
    Note over S: Offline account Steve, offline UUID
    P->>S: Joins
    Note over S: Mojang session check passes
    Note over S: Contested session in the offline account
    alt The premium player knows the password
        P->>S: /login with the password
        Note over S: Entry linked to the premium UUID
        P->>S: Joins again
        Note over S: Premium UUID, player data copied from the offline UUID
    else The premium player does not know the password
        P->>S: /claim
        S-->>P: Disconnect: the nickname is yours
        P->>S: Joins again
        Note over S: Premium UUID, player starts over
        O->>S: Joins
        Note over S: Displaced session
        O->>S: /migrate Steve2 with the password
        S-->>O: Disconnect: the account moved to Steve2
        Note over S: Files move from the offline UUID of Steve to the offline UUID of Steve2
        O->>S: Joins as Steve2 and logs in
    end
```

## Two players with one nickname

During a conflict, two players can use the same nickname with two different UUIDs.
EasyAuth does not let the two players play at the same time:

- When the premium player is on the server with the premium UUID, the server rejects the offline player with the "already online" message
- When the offline player is on the server and the premium owner joins an entry that is marked online, the server kicks the offline player with the vanilla "You logged in from another location" message.

With `allow-case-insensitive-username=false` (default), this check ignores the letter case, because all letter cases belong to one account.
With `true`, this check compares the nicknames including the letter case. The check does not depend on `prevent-another-location-kick`.

When the premium player logs in to the offline account (in a contested session, with `ALLOW` or after `/auth markAsOffline`), both players have the offline UUID.
Then the usual rules for two logins to one account apply.
With `prevent-another-location-kick=true` (default), the server rejects the premium player when the offline player is logged in from a different IP address.
In other cases, the server kicks the offline player.

## Mojang API errors

When the Mojang API does not answer, EasyAuth does not change the entry. EasyAuth checks the nickname again at the next join.
Until the Mojang API answers, EasyAuth lets players join as follows:

- A registered player joins as an offline player and logs in with their password
- Other players must pass the Mojang session check. Thus a new offline player cannot join until the Mojang API answers.

## Interaction with other options

| Option                                                               | Effect                                                                                                                                                                                                                                                                                                                                                                             |
|----------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `online-mode=false`                                                  | The option has no effect. All players are offline players.                                                                                                                                                                                                                                                                                                                         |
| `offline-by-default=true`                                            | EasyAuth uses `ALLOW`. Premium players are offline players until they use `/account online`. For an entry with an earlier `/claim`, the offline owner still gets the displaced session and must use `/migrate`.                                                                                                                                                                                           |
| `forced-offline-uuid=true`                                           | `/claim` is not available, because a premium player would get the files of the offline player. Thus no new player has to use `/migrate`. `MIGRATE_ON_PREMIUM_JOIN` works as `ALLOW`. `MIGRATE_ALWAYS` works as `BLOCK_REGISTRATION`. A premium player logs in to a registered offline account with its password. For an entry with an earlier `/claim`, the offline owner still gets the displaced session and must use `/migrate`. |
| `enable-global-password=true` and `single-use-global-password=false` | The same as `forced-offline-uuid=true`, because the accounts have no passwords of their own.                                                                                                                                                                                                                                                                                       |
| `enable-global-password=true` and `single-use-global-password=true`  | No effect. Players register their own passwords.                                                                                                                                                                                                                                                                                                                                   |
| `premium-auto-login`                                                 | No effect in contested and displaced sessions. After `/login`, see "/login in a contested session". After `/claim`, see "/claim in a contested session".                                                                                                                                                                                                                           |
| `session-timeout`, `skip-all-auth-checks`, `floodgate-auto-login`    | No effect in contested and displaced sessions.                                                                                                                                                                                                                                                                                                                                     |
| `max-login-tries`, `reset-login-attempts-timeout`                    | `/login` uses the counters of the entry. `/migrate` uses separate counters in memory.                                                                                                                                                                                                                                                                                              |
| `username-regexp`                                                    | Applies to the new nickname in `/migrate`.                                                                                                                                                                                                                                                                                                                                         |
| `prevent-another-location-kick`                                      | See "Two players with one nickname".                                                                                                                                                                                                                                                                                                                                               |
| `/auth setUuid` (forced UUID)                                        | Contested and displaced sessions use the forced UUID. `/migrate` moves the files of the forced UUID. A nickname with a forced UUID is taken for `/migrate`. After `/login`, the premium player gets a copy of the files of the forced UUID.                                                                                                                                        |
| `/auth markAsOnline`                                                 | EasyAuth marks the entry as a premium account without a contested session. At the first join, the premium player gets a copy of the files of the offline UUID. The offline player cannot join.                                                                                                                                                                                     |
| `/auth markAsOffline`                                                | A premium player logs in to the offline account with its password for all values of the option. There is no contested session. `/auth markAsOnline` removes this mark.                                                                                                                                                                                                             |
| `allow-case-insensitive-username=false` (default)                    | One entry applies to all letter cases of a nickname. An offline player must use the letter case of the entry, and the "different case" message shows that letter case. A premium player always logs in to the offline account in the letter case of the entry. After `/login` or `/claim`, the entry keeps that letter case.                                                           |
| `allow-case-insensitive-username=true`                               | `steve` and `Steve` are different accounts. A nickname is premium only in the letter case of the premium account. When the premium account is `Steve`, `steve` is a free offline nickname for all values of the option.                                                                                                                                                            |

## Limits

EasyAuth does not handle these cases automatically:

- **New owner of a premium nickname.** When a nickname moves to a different premium account after `/claim`, the new owner gets a displaced session until the offline owner uses `/migrate`.
  Do not remove the entry with `/auth remove` before `/migrate`. Without the entry, the offline owner cannot use `/migrate`, and the new owner gets a copy of the files of the offline owner.
  When the offline owner does not come back, move the files of the offline UUID out of the world folder first. Then remove the entry.
- **`forced-offline-uuid` after `/claim`.** When an administrator sets `forced-offline-uuid=true` after a `/claim`, the premium player gets the offline UUID and the files of the offline owner.
- **Server stop during `/migrate`.** EasyAuth keeps the pending file move in memory until the player disconnects.
  When the server stops before the disconnect completes, the files stay with the old account and the new account has no player data.
