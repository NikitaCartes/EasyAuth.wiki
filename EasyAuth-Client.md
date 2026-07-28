# EasyAuth Client (client companion)

The EasyAuth jar is **universal**. On a server, the jar is the authentication mod. On a client,
the same jar is *EasyAuth Client*, an auto-login companion. CurseForge and Modrinth carry one
file, and there is nothing extra to download. A dedicated server loads only the server part, and a
client loads only the client part.

Supported versions, the same as the server: **Fabric 1.19.4 to 26.2**, **NeoForge 1.21 to 26.1**.

The companion does the following:

* **Auto-login and auto-register** on join. Chat commands work on *any* server with an auth mod,
  and direct packets work on an EasyAuth 4.0.0 server or newer
* **Passkeys** (Ed25519) and rotating **"remember me" session tokens** on an EasyAuth server
* **Automatic [2FA](Two-Factor-Auth) codes** from a stored TOTP secret
* **Encrypted credential storage** with an optional master password
* **[Auto-input rules](#auto-input-rules-rulesjson)**: chat messages or commands on join, on a
  chat message, on a timer, or on leave

## Getting started

1. Install the EasyAuth jar on the client.
2. Open the config screen. On Fabric, open **ModMenu** and select **EasyAuth**. On NeoForge, press
   the **Config** button in the mods list.
3. Add a server with **+ Add server**, then enter the address and the password. As an alternative,
   enable **Auto-register (new servers)** and join a new server. The mod then registers an account
   and remembers the password.

At the next join, the mod logs the player in automatically.

The mod matches a server address without case sensitivity and without the default port `:25565`,
exactly as typed in the multiplayer screen. The mod stores everything in
`config/easyauth-client/` (`credentials.json`, `rules.json`, `storage.properties`).

## How auto-login works

There are two paths, and the client selects between them automatically.

### On an EasyAuth 4.0.0 server or newer (packets)

The server announces its capabilities and the account state right after the join, and the client
answers on a dedicated channel. No command appears in the chat or in the server log. The client
tries the three methods below in order, and falls back one step after a rejection:

1. **Passkey**: The client signs a one-time server challenge with a per-server Ed25519 key
2. **Session token**: The client sends the rotating "remember me" token from the previous login
3. **Password**: The client sends the password, plus the current 2FA code from a stored TOTP
   secret

An unregistered account gets a direct registration instead, when auto-register is enabled on both
sides. The server routes the credentials by account state, so the client never guesses between
login and registration.

An admin controls all of this on the server with the
[`client-mod` section](Config#easyauth-client-companion-client-mod) of `extended.conf`. A
compliant client stops every action that the server disabled.

### On any other server (chat commands)

The client watches the command tree that the server sends after the join, for up to 60 seconds. As
soon as the configured login command or register command appears in the tree, the client sends the
command. The detection needs no chat message and depends on no language, so the detection works
with any auth mod:

* **Login command** template, the default is `/login {password}`
* **Register command** template, the default is `/register {password} {password}`

The client looks for the first word of a template in the command tree. The template `/l {password}`
makes the client wait for `/l`. With a stored TOTP secret, the client appends `{otp}` to the login
command automatically. The companion does not support a server with a global password.

## Credentials and settings

The config screen holds everything:

* **Per server**: The password, an optional TOTP secret, the *Auto-login* and *Auto-register*
  toggles, and a **Forget session token & passkey** button. After that button, the next login uses
  the password again. Press the button after `/account passkey revoke` on the server, or to force
  a fresh password login
* **Global settings**: The master switches for auto-login, auto-register, session tokens and
  passkeys, the command templates, and the **default password** for auto-register. An empty
  default password makes the mod generate a random 16-character password for each server and write
  the password back to `credentials.json`

> Auto-register **sets the account password** on the server, and the mod stores the generated
> password in `credentials.json`. Anyone who holds that file and its key file can log into the
> accounts.

## Session tokens and passkeys (EasyAuth servers)

* **Session tokens**, the "remember me" method: After every successful login, the server issues a
  random token, and the client sends the token instead of the password at the next join. The
  server rotates the token at every use. The token survives an IP change, unlike an
  [IP session](Sessions). The token expires on the server after `client-mod.session-token-ttl`,
  and the default is 30 days. A password change stops the token
* **Passkeys**: After a successful login, the client generates an Ed25519 key pair for that server
  and registers the public key. A later login signs a one-time challenge, so no secret leaves the
  computer. A server keeps up to 5 keys for each account, one key for each device.
  `/account passkey` counts the keys, and `/account passkey revoke` removes all of them

Both methods have a client-side switch in Global settings and a server-side switch in the
`client-mod` options.

## Automatic 2FA codes

For an account with [two-factor authentication](Two-Factor-Auth), store the TOTP secret in the
server entry. The client then computes the current 6-digit code and appends the code to the login,
on the packet path and through the `{otp}` placeholder.

> A stored secret makes this computer the second factor. Anyone who holds the `credentials.json`
> file **and** the key file gets both factors. A master password protects against that.

## Storage and security

The mod encrypts the stored secrets, the passwords, TOTP secrets, session tokens and passkey
private keys, at rest with AES-256-GCM. The key file lives **outside the instance**, by default at
`~/.easyauth-client.key`. An exported modpack, a synced instance and a zipped config folder
therefore contain only ciphertext. The key file itself has three protection methods:

* **Windows:** The mod also wraps the key with DPAPI, tied to the operating system account
* **Other platforms:** A plain key file with `0600` permissions
* **Any platform, optional:** A master password, wrapped with PBKDF2. The mod asks for the master
  password once for each game launch, at the multiplayer screen. A skipped prompt keeps the
  secrets locked and auto-login inactive, until an unlock in the config screen

The **Storage & security** screen inside Global settings controls all of it:

| Setting         | Default                      | Meaning                                                                                                                                                           |
|-----------------|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Data folder     | The config dir of this instance | The location of `credentials.json` and `rules.json`. Several instances can point at one folder and share the servers, rules and passwords. The mod adopts an existing store at the target without a change. |
| Key file        | `~/.easyauth-client.key`     | The encryption key. Keep the key file outside every shared folder and synced folder.                                                                                  |
| Master password | off                          | Set, change or remove the master password. A removal falls back to the automatic key protection.                                                                      |

The mod stores both locations for each instance in `config/easyauth-client/storage.properties`
(`data-dir`, `key-file`). The mod encrypts and migrates a plaintext file from an older version
automatically.

> **The limit:** no local method protects against malware that runs under the same user account.
> The same limit applies to an operating system keystore. The encryption protects the files at
> rest: backups, synced folders and shared modpacks.

## Auto-input rules (rules.json)

The rules automate chat messages and commands for each server. Edit
`config/easyauth-client/rules.json` by hand. The file is empty after the first run, and there is
no in-game editor:

```json
{
  "servers": {
    "mc.example.com": {
      "rules": [
        { "trigger": "join", "send": ["/lobby"], "delayMs": 2000 },
        { "trigger": "chat", "match": "please vote", "source": "system", "send": ["/vote"], "cooldownMs": 600000 },
        { "trigger": "timer", "send": ["/sethome backup"], "cooldownMs": 1800000 },
        { "trigger": "leave", "send": ["bye!"] }
      ]
    }
  }
}
```

| Field        | Values / default                       | Meaning                                                              |
|--------------|----------------------------------------|------------------------------------------------------------------------|
| `trigger`    | `join` \| `chat` \| `timer` \| `leave` | When the rule fires.                                                   |
| `match`      | A regex, for `chat` only               | The rule fires when an incoming message matches (find semantics).      |
| `source`     | `any` (default) \| `system` \| `player` | Which chat messages count, for `chat` only.                           |
| `send`       | A list of strings                      | The lines to send. A leading `/` sends a command.                      |
| `delayMs`    | `0`                                    | The delay before the send. For `timer`, the initial delay.             |
| `maxRuns`    | `-1` (unlimited)                       | The maximum number of fires in one session.                            |
| `cooldownMs` | `0`                                    | The minimum interval between two fires. For `timer`, the period, and the field is **required** there. |

The placeholders in a `send` line are `{username}`, `{server}`, `{password}` and `{otp}`. The mod
skips a line with an unresolvable placeholder and never sends the placeholder literally. An echo
of an own message never triggers a `chat` rule again.

> A `leave` rule fires at the **Disconnect** button in the pause menu, the only moment with an
> open connection. A kick, a crash and Alt+F4 give no send window.

## Server-side controls

For admins: the [`client-mod` block in `extended.conf`](Config#easyauth-client-companion-client-mod)
(`allow-auto-login`, `allow-auto-register`, `allow-session-token`, `session-token-ttl`,
`allow-passkey`) limits what a companion client may do on the packet channel. EasyAuth announces
the capabilities to the client on join, so a compliant client stops every disabled action. A packet
login of the companion respects `max-login-attempts-per-minute` from [IP limits](IP-Limits) and
the same failed-attempt kick as `/login`.
