---
source: 78f4869b2f9613f4073145c77659a2786351380b
---

# EasyAuth

### Добро пожаловать в вики EasyAuth!

Описание [файла конфигурации находится здесь](https://github.com/NikitaCartes/EasyAuth/wiki/Config).

### Команды

Также посмотрите [права](https://github.com/NikitaCartes/EasyAuth/wiki/Permissions) на эти команды

### Команды игроков:

* `/login <password>`, `/l <password>` — выполняет вход пользователя
* `/logout` — выполняет выход пользователя из аккаунта
* `/register <password> <password>` — регистрирует пользователя
* `/account` — управляет вашим аккаунтом
  * `unregister <password>` — удаляет ваш аккаунт
  * `changePassword <old password> <new password>` — меняет ваш пароль  
    **Примечание**: в качестве пароля можно использовать `singleWord`, `words_with_underscores`, `"quoted phrase"` или `"phrase with &$@#"`

### Административные команды (нужны права оператора):

* `/auth` — административная команда
  * `reload` — перезагружает конфигурацию
  * `setGlobalPassword <password>` — задаёт [общий пароль](https://github.com/NikitaCartes/EasyAuth/wiki/Global-password) для сервера
  * `setSpawn` `[<dimension id> <x> <y> <z>]` — задаёт [точку спавна](https://github.com/NikitaCartes/EasyAuth/wiki/Coordinate-Hiding), куда игроки временно телепортируются во время входа
  * `remove <uuid>` — удаляет аккаунт пользователя из базы данных
  * `update <uuid> <password>` — обновляет пароль пользователя
  * `register <uuid> <password>` — создаёт аккаунт пользователя
  * `uuid <player>` — выдаёт правильный offline-UUID для ника игрока в нижнем регистре
  * `addToForcedOffline <player>` — добавляет игрока в список [`forcedOfflinePlayers`](https://github.com/NikitaCartes/EasyAuth/wiki/AutoLogin-Mojang-accounts)
  * `list` — выводит всех зарегистрированных игроков
    * Примечание: сейчас показывает только игроков, которые входили с последнего запуска
