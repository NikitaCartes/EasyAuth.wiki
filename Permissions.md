# Permissions

A permission node controls every command. Without a permission mod, the **Default** column
applies. In that column, "everyone" and "nobody" are boolean values, and a number is the required
op level.

The permission nodes work on both loaders, with identical names:

* **Fabric**: through [`fabric-permissions-api-v0`](https://github.com/lucko/fabric-permissions-api), which LuckPerms and other mods provide
* **NeoForge**: no permissions API exists there, so EasyAuth queries [LuckPerms](Integrations) directly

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

> EasyAuth registers `/premium` only with the [AuthMe proxy-bridge](Proxies) enabled in
> `proxy.conf`.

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
| `/auth migrate`, `/auth migrateUuid` | `easyauth.commands.auth.migrate` | op 4    |
| `/auth backup`            | `easyauth.commands.auth.backup`            | op 4    |

> The [admin panel Dialog](Dialogs) shows only the buttons for the actions that the player has a
> permission for.

### LuckPerms contexts

With [LuckPerms](Integrations) installed, EasyAuth also gives two contexts to permission rules and
condition rules:

* `easyauth:authenticated`: `true` or `false`
* `easyauth:online_account`: `true` or `false`
