---
source: 0f269e0b3fdb21c3c18fd4148948ec215038ba2e
---

# EasyAuth

### Добро пожаловать в вики EasyAuth!

Описание [файла конфигурации находится здесь](https://github.com/NikitaCartes/EasyAuth/wiki/Config).

### Команды

Также посмотрите [права](https://github.com/NikitaCartes/EasyAuth/wiki/Permissions) для них

### Команды игроков:

* `/login <password>`, `/l <password>` — вход пользователя
* `/logout` — выход пользователя из аккаунта
* `/register <password> <password>` — регистрация пользователя
* `/account` — управление вашим аккаунтом
  * `unregister <password>` — удаляет ваш аккаунт
  * `changePassword <old password> <new password>` — меняет ваш пароль  
    **Примечание**: в качестве пароля можно использовать `singleWord`, `words_with_underscores`, `"quoted phrase"` или `"phrase with &$@#"`

### Административные команды (нужны права оператора):

* `/auth` — административная команда
  * `reload` — перезагружает конфигурацию
  * `setGlobalPassword <password>` — задаёт [общий пароль](https://github.com/NikitaCartes/EasyAuth/wiki/Global-password) для сервера
  * `setSpawn` `[<dimension id> <x> <y> <z>]` — задаёт [точку появления](https://github.com/NikitaCartes/EasyAuth/wiki/Coordinate-Hiding), куда игроки временно телепортируются во время входа
  * `remove <uuid>` — удаляет аккаунт пользователя из базы данных
  * `update <uuid> <password>` — обновляет пароль пользователя
  * `register <uuid> <password>` — создаёт аккаунт пользователя
  * `uuid <player>` — выдаёт правильный offline-UUID для ника игрока в нижнем регистре
  * `addToForcedOffline <player>` — добавляет игрока в список [`forcedOfflinePlayers`](https://github.com/NikitaCartes/EasyAuth/wiki/AutoLogin-Mojang-accounts)
  * `list` — выводит всех зарегистрированных игроков
    * Примечание: сейчас показывает только игроков, которые входили с последнего запуска
