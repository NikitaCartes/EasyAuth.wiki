# EasyAuth Client (client companion)

The EasyAuth jar is **universal**: on a server it is the authentication mod, installed on a
client it becomes *EasyAuth Client* — an auto-login companion. It is the same file on
CurseForge/Modrinth; nothing extra to download. A dedicated server loads only the server part,
a client only the client part.

Supported like the server: **Fabric 1.19.4 – 26.2**, **NeoForge 1.21 – 26.1**.

What it does:

* **Auto-login / auto-register** on join — on *any* server with an auth mod (via chat commands),
  or over direct packets on EasyAuth 4.0.0+ servers.
* **Passkeys** (Ed25519) and rotating **"remember me" session tokens** on EasyAuth servers.
* **Automatic [2FA](Two-Factor-Auth) codes** if you store the TOTP secret.
* **Encrypted credential storage** with an optional master password.
* **[Auto-input rules](#auto-input-rules-rulesjson)** — send chat/commands on join, on a chat
  message, on a timer, or on leave.

## Getting started

1. Install the EasyAuth jar on the client.
2. Open the config screen: **ModMenu → EasyAuth** on Fabric, or the **Config** button in the
   mods list on NeoForge.
3. Add a server (**+ Add server**) with its address and password — or just join a new server
   with **Auto-register (new servers)** enabled and let the mod register and remember a
   password for you.

That's it: on the next join the mod logs you in automatically.

Server addresses are matched case-insensitively and without the default `:25565` port, exactly
as typed in the multiplayer screen. Everything is stored in `config/easyauth-client/`
(`credentials.json`, `rules.json`, `storage.properties`).

## How auto-login works

There are two paths; the client picks automatically:

### On EasyAuth 4.0.0+ servers — packets

The server announces its capabilities and your account state right after join, and the client
answers over a dedicated channel — no commands appear in chat or in the server log. Login is
attempted in this order, falling back one step on rejection:

1. **Passkey** — sign a one-time server challenge with a per-server Ed25519 key.
2. **Session token** — the rotating "remember me" token from the previous login.
3. **Password** (+ current 2FA code if a TOTP secret is stored).

If the account is not registered yet and auto-register is enabled (on both sides), the client
registers directly. The server routes credentials by account state, so the client never guesses
between login and register.

Admins control all of this server-side with the [`client-mod` section](Config#easyauth-client-companion-client-mod)
of `extended.conf` — a compliant client stops doing whatever the server has disabled.

### On any other server — chat commands

The client watches the command tree the server sends after join (for up to 60 seconds). As soon
as the configured login/register command appears there, it sends it — no dependency on chat
messages or their language, and it works with any auth mod:

* **Login command** template, default `/login {password}`
* **Register command** template, default `/register {password} {password}`

The first word of a template is what is looked for in the command tree (e.g. set
`/l {password}` to wait for `/l`). `{otp}` is appended to the login command automatically when
a TOTP secret is stored. Servers with a global password are not supported.

## Credentials & settings

Everything lives in the config screen:

* **Per server:** password, optional TOTP secret, *Auto-login* and *Auto-register* toggles, and
  a **Forget session token & passkey** button (next login uses the password again — use it
  after `/account passkey revoke` on the server, or to force a fresh password login).
* **Global settings:** master switches for auto-login / auto-register, session tokens and
  passkeys, the command templates, and the **default password** used by auto-register (leave
  empty to generate a random 16-character password per server — it is saved back to
  `credentials.json`).

> Auto-register **sets the account password** on the server. The generated password is stored in
> `credentials.json`; treat that file (and its key file) as the keys to your accounts.

## Session tokens & passkeys (EasyAuth servers)

* **Session tokens** — "remember me". After every successful login the server issues a random
  token and the client uses it instead of the password on the next join. Rotated on every use,
  survives IP changes (unlike [IP sessions](Sessions)), expires server-side after
  `client-mod.session-token-ttl` (default 30 days), and dies when the password changes.
* **Passkeys** — after a successful login the client generates an Ed25519 key pair for that
  server and registers the public key. Later logins sign a one-time challenge, so no secret
  ever leaves your computer. A server keeps up to 5 keys per account (one per device);
  `/account passkey` lists them, `/account passkey revoke` removes them all.

Both can be disabled client-side (Global settings) or server-side (`client-mod` options).

## Automatic 2FA codes

If an account uses [two-factor authentication](Two-Factor-Auth), store its TOTP secret in the
server entry — the client then computes the current 6-digit code itself and appends it to the
login (both the packet path and the `{otp}` placeholder).

> Storing the secret makes this computer the second factor: anyone with your
> `credentials.json` **and** key file gets both factors. Keep the master password on if that
> matters to you.

## Storage & security

Stored secrets (passwords, TOTP secrets, session tokens, passkey private keys) are encrypted at
rest with AES-256-GCM. The key file lives **outside the instance** — `~/.easyauth-client.key`
by default — so an exported modpack, a synced instance or a zipped config folder contains only
ciphertext. Protection of the key file itself:

* **Windows:** additionally wrapped with DPAPI (tied to your OS account).
* **Other platforms:** a plain key file with `0600` permissions.
* **Any platform, opt-in:** a **master password** (PBKDF2-wrapped). You are asked for it once
  per game launch, at the multiplayer screen; skipping keeps the secrets locked and auto-login
  off until you unlock in the config screen.

The **Storage & security** screen (inside Global settings) manages all of it:

| Setting         | Default                     | Meaning                                                                                                     |
|-----------------|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Data folder     | this instance's config dir  | Where `credentials.json` / `rules.json` live. Point several instances at one folder to share servers, rules and passwords; an existing store at the target is adopted as-is. |
| Key file        | `~/.easyauth-client.key`    | The encryption key. Keep it outside anything you share or sync.                                             |
| Master password | off                         | Set / change / remove. Removing falls back to the automatic key protection.                                 |

The locations are persisted per instance in `config/easyauth-client/storage.properties`
(`data-dir`, `key-file`). Plaintext files from older versions are migrated (encrypted) automatically.

> **The honest ceiling:** nothing local protects against malware running as your user — that
> applies to OS keystores too. The encryption protects files at rest: backups, synced folders,
> shared modpacks.

## Auto-input rules (rules.json)

Per-server chat/command automation, edited by hand in `config/easyauth-client/rules.json`
(created empty on first run; there is no in-game editor):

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

| Field        | Values / default                 | Meaning                                                                    |
|--------------|----------------------------------|-----------------------------------------------------------------------------|
| `trigger`    | `join` \| `chat` \| `timer` \| `leave` | When the rule fires.                                                   |
| `match`      | regex (chat only)                | Fires when an incoming message matches (find semantics).                    |
| `source`     | `any` (default) \| `system` \| `player` | Which chat messages count (chat only).                              |
| `send`       | list of strings                  | Lines to send; a leading `/` sends a command.                               |
| `delayMs`    | `0`                              | Delay before sending; for `timer` — the initial delay.                      |
| `maxRuns`    | `-1` (unlimited)                 | Max fires per session.                                                      |
| `cooldownMs` | `0`                              | Min interval between fires; for `timer` — the period (**required** there).  |

Placeholders in `send` lines: `{username}`, `{server}`, `{password}`, `{otp}` (a line with an
unresolvable placeholder is skipped, never sent literally). Your own message echoes never
re-trigger `chat` rules.

> `leave` rules fire when you click **Disconnect** in the pause menu — the only moment the
> connection is still open. Kicks, crashes and Alt+F4 give no send window.

## Server-side controls

For admins: the [`client-mod` block in `extended.conf`](Config#easyauth-client-companion-client-mod)
(`allow-auto-login`, `allow-auto-register`, `allow-session-token`, `session-token-ttl`,
`allow-passkey`) limits what companion clients may do over the packet channel. The capabilities
are announced to the client on join, so compliant clients stop doing what you disabled. The
companion's packet logins respect `max-login-attempts-per-minute` from [IP limits](IP-Limits)
and the same failed-attempt kick as `/login`.
