---
source: 8302a3c5e3fd8928b72a88a03d0dbd992fac0513
---

# Права доступа

Право команды имеет вид `easyauth.commands.<command>`.
У команды с подкомандами (`/account`, `/auth`) два права:
- `easyauth.commands.<command>.root` — право для `/command`
- `easyauth.commands.<command>.<subcommand>` — право только для `/command subcommand`

EasyAuth получает права от следующих провайдеров:
- Fabric до 26.4: [fabric-permissions-api](https://github.com/lucko/fabric-permissions-api), например через LuckPerms
- Fabric 26.4 и новее: Fabric permission API, например через LuckPerms
- NeoForge до 26.4: LuckPerms
- NeoForge 26.4 и новее: провайдера нет. Команды проверяют только ванильный уровень оператора

Без провайдера команда использует значение по умолчанию из списка ниже.

На Fabric 26.4 и новее права — это идентификаторы в нижнем регистре, например `easyauth:commands/auth/root`.
LuckPerms читает такой идентификатор как `easyauth.commands.auth.root` и не учитывает регистр. Поэтому приведённые ниже названия по-прежнему действуют.

На NeoForge до 26.4 с LuckPerms консоль, командные блоки и RCON могут использовать все команды.

### Команды игроков
- `/login <password>`, `/l <password>`
  - `easyauth.commands.login`
  - **По умолчанию**: true
- `/logout`
  - `easyauth.commands.logout`
  - **По умолчанию**: true
- `/register <password> <password>`, `/reg <password> <password>`
  - `easyauth.commands.register`
  - **По умолчанию**: true
- `/account`
    - `easyauth.commands.account.root`
    - **По умолчанию**: true
    - `unregister <password>`
      - `easyauth.commands.account.unregister`
      - **По умолчанию**: true
    - `changePassword <old password> <new password>`
      - `easyauth.commands.account.changePassword`
      - **По умолчанию**: true
    - `online <password> [confirm]`
      - `easyauth.commands.account.online`
      - **По умолчанию**: true
- `/claim` (ещё не выпущено: доступно в версии после 3.5.3)
  - `easyauth.commands.claim`
  - **По умолчанию**: true
- `/migrate <new nickname> <password>` (ещё не выпущено: доступно в версии после 3.5.3)
  - `easyauth.commands.migrate`
  - **По умолчанию**: true

### Административные команды (нужны права оператора)

- `/auth` — административная команда
  - `easyauth.commands.auth.root`
  - **По умолчанию**: уровень оператора 3
    - `reload`
        - `easyauth.commands.auth.reload`
        - **По умолчанию**: уровень оператора 3
    * `setGlobalPassword <password> [singleUse]`
        - `easyauth.commands.auth.setGlobalPassword`
        - **По умолчанию**: уровень оператора 4
    * `setSpawn` `[<dimension id> <x> <y> <z> [<yaw> <pitch>]]`
        - `easyauth.commands.auth.setSpawn`
        - **По умолчанию**: уровень оператора 3
    * `remove <username>`
        - `easyauth.commands.auth.remove`
        - **По умолчанию**: уровень оператора 3
    * `update <username> <password>`
        - `easyauth.commands.auth.update`
        - **По умолчанию**: уровень оператора 3
    * `register <username> <password>`
        - `easyauth.commands.auth.register`
        - **По умолчанию**: уровень оператора 3
    * `list`
        - `easyauth.commands.auth.list`
        - **По умолчанию**: уровень оператора 3
    * `getPlayerInfo <username>`
        - `easyauth.commands.auth.getPlayerInfo`
        - **По умолчанию**: уровень оператора 3
    * `getOnlinePlayers`
        - `easyauth.commands.auth.getOnlinePlayers`
        - **По умолчанию**: уровень оператора 3
    * `markAsOffline <username>`
        - `easyauth.commands.auth.markAsOffline`
        - **По умолчанию**: уровень оператора 3
    * `markAsOnline <username>`
        - `easyauth.commands.auth.markAsOnline`
        - **По умолчанию**: уровень оператора 3
    * `setUuid <username> <uuid>`
        - `easyauth.commands.auth.setUuid`
        - **По умолчанию**: уровень оператора 4
    * `clearUuid <username>`
        - `easyauth.commands.auth.clearUuid`
        - **По умолчанию**: уровень оператора 4
    * `getUuid <username>`
        - `easyauth.commands.auth.getUuid`
        - **По умолчанию**: уровень оператора 3
