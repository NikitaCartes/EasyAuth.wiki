## Permissions

Every command is gated by a permission node. If no permission mod is installed, the
**Default** column applies (a boolean means "everyone"/"nobody"; a number is the required op level).

Permission nodes work on both loaders:
* **Fabric** — via [`fabric-permissions-api-v0`](https://github.com/lucko/fabric-permissions-api) (e.g. LuckPerms).
* **NeoForge** — there is no permissions API, so EasyAuth queries [LuckPerms](Integrations) directly when it is installed. The node names are identical.

Without a permissions mod, nodes fall back to the vanilla op level shown below.

### Player commands

| Command                   | Node                                       | Default  |
|---------------------------|--------------------------------------------|----------|
| `/login`, `/l`            | `easyauth.commands.login`                  | everyone |
| `/logout`                 | `easyauth.commands.logout`                 | everyone |
| `/register`, `/reg`       | `easyauth.commands.register`               | everyone |
| `/account`                | `easyauth.commands.account.root`           | everyone |
| `/account unregister`     | `easyauth.commands.account.unregister`     | everyone |
| `/account changePassword` | `easyauth.commands.account.changePassword` | everyone |
| `/account online`         | `easyauth.commands.account.online`         | everyone |
| `/account session`        | `easyauth.commands.account.session`        | everyone |
| `/account dialog`         | `easyauth.commands.account.dialog`         | everyone |
| `/account otp`            | `easyauth.commands.account.otp`            | everyone |
| `/account passkey`        | `easyauth.commands.account.passkey`        | everyone |
| `/premium`                | `easyauth.commands.premium`                | everyone |

> `/premium` is only registered when the [AuthMe proxy-bridge](Proxies) is enabled in `proxy.conf`.

### Admin commands

| Command                   | Node                                       | Default |
|---------------------------|--------------------------------------------|---------|
| `/auth` (admin panel)     | `easyauth.commands.auth.root`              | op 3    |
| `/auth reload`            | `easyauth.commands.auth.reload`            | op 3    |
| `/auth setSpawn`          | `easyauth.commands.auth.setSpawn`          | op 3    |
| `/auth remove`            | `easyauth.commands.auth.remove`            | op 3    |
| `/auth register`          | `easyauth.commands.auth.register`          | op 3    |
| `/auth update`            | `easyauth.commands.auth.update`            | op 3    |
| `/auth list`              | `easyauth.commands.auth.list`              | op 3    |
| `/auth getPlayerInfo`     | `easyauth.commands.auth.getPlayerInfo`     | op 3    |
| `/auth getOnlinePlayers`  | `easyauth.commands.auth.getOnlinePlayers`  | op 3    |
| `/auth markAsOffline`     | `easyauth.commands.auth.markAsOffline`     | op 3    |
| `/auth markAsOnline`      | `easyauth.commands.auth.markAsOnline`      | op 3    |
| `/auth getUuid`           | `easyauth.commands.auth.getUuid`           | op 3    |
| `/auth accounts`          | `easyauth.commands.auth.accounts`          | op 3    |
| `/auth resetOtp`          | `easyauth.commands.auth.resetOtp`          | op 3    |
| `/auth forceLogin`        | `easyauth.commands.auth.forceLogin`        | op 3    |
| `/auth setGlobalPassword` | `easyauth.commands.auth.setGlobalPassword` | op 4    |
| `/auth setUuid`           | `easyauth.commands.auth.setUuid`           | op 4    |
| `/auth clearUuid`         | `easyauth.commands.auth.clearUuid`         | op 4    |
| `/auth migrate`, `/auth migrateUuid` | `easyauth.commands.auth.migrate`| op 4    |
| `/auth backup`            | `easyauth.commands.auth.backup`            | op 4    |

> The [admin panel Dialog](Dialogs) only shows buttons for actions the player actually has
> permission to run.

### LuckPerms contexts

When [LuckPerms](Integrations) is installed, EasyAuth also exposes two contexts you can use in
permission/condition rules:

* `easyauth:authenticated` — `true`/`false`
* `easyauth:online_account` — `true`/`false`
