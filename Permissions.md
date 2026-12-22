---
source: 449bf333f8334a5acc3d595be3762fe63977ee55
---

# Права доступа

### Основное правило

Для каждой команды действуют такие права:
- `easyauth.commands.<command>.root` — право для `/command`
- `easyauth.commands.<command>.<subcommand>` — право только для `/command subcommand`

### Команды игроков
- `/login <password>`, `/l <password>`
  - `easyauth.commands.login`
  - **По умолчанию**: true
- `/logout`
  - `easyauth.commands.logout`
  - **По умолчанию**: true
- `/register <password> <password>`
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

### Административные команды (нужны права оператора):

- `/auth` — административная команда
  - `easyauth.commands.auth.root`
  - **По умолчанию**: уровень оператора 3
    - `reload`
        - `easyauth.commands.auth.reload`
        - **По умолчанию**: уровень оператора 3
    * `setGlobalPassword <password>`
        - `easyauth.commands.auth.setGlobalPassword`
        - **По умолчанию**: уровень оператора 4
    * `setSpawn` `[<dimension id> <x> <y> <z>]`
        - `easyauth.commands.auth.setSpawn`
        - **По умолчанию**: уровень оператора 3
    * `remove <uuid>`
        - `easyauth.commands.auth.remove`
        - **По умолчанию**: уровень оператора 3
    * `update <uuid> <password>`
        - `easyauth.commands.auth.update`
        - **По умолчанию**: уровень оператора 3
    * `register <uuid> <password>`
        - `easyauth.commands.auth.register`
        - **По умолчанию**: уровень оператора 3
    * `uuid <player>`
        - `easyauth.commands.auth.uuid`
        - **По умолчанию**: уровень оператора 3
    * `list`
        - `easyauth.commands.auth.list`
        - **По умолчанию**: уровень оператора 3
