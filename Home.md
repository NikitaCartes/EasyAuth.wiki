---
source: c78d35cb895aaccf1b7fb208e83e8ecc77a52a6f
---

# EasyAuth

Мод аутентификации для серверов в offline- и online-режимах. Игроки регистрируются и входят по паролю.
До аутентификации игрок не может двигаться, писать в чат, использовать команды и инвентарь.
Игроки с платным аккаунтом Minecraft могут пропустить аутентификацию. Только для сервера.

## Страницы

- [Конфигурация](Config)
- [Права доступа](Permissions)
- [Автовход для аккаунтов Mojang](AutoLogin-Mojang-accounts)
- [Миграция премиум-ников](Premium-nickname-migration)
- [Сессии](Sessions)
- [Общий пароль](Global-password)
- [Скрытие координат](Coordinate-Hiding)
- [Спасение из портала](Portal-Rescue)
- [Переводы](Translations)
- [Ограничение ников](Username-Restriction)
- [Список изменений](Changelog)

## Интеграция с LuckPerms

- Контексты LuckPerms:
    - `easyauth:authenticated`: `true`, если игрок аутентифицирован
    - `easyauth:online_account`: `true`, если игрок использует аккаунт Mojang
- [Права доступа](Permissions)

## Команды игроков

* `/login <password>`, `/l <password>` — выполняет вход игрока
* `/logout` — завершает сеанс игрока и закрывает [сессию](Sessions). Недоступно для игроков, пропускающих аутентификацию, например премиум-игроков с `premium-auto-login`
* `/register <password> <password>`, `/reg <password> <password>` — регистрирует игрока
  * С одноразовым [общим паролем](Global-password): `/register <общий пароль> <password> <password>`
  * С общим паролем, который не является одноразовым, `/register` недоступна
* `/account` — управление аккаунтом
  * `unregister <password>` — удаляет аккаунт
  * `changePassword <old password> <new password>` — меняет пароль  
    **Примечание**: в качестве пароля можно использовать `singleWord`, `words_with_underscores`, `"quoted phrase"` или `"phrase with &$@#"`
  * `online <password> [confirm]` — отмечает аккаунт как online. Без `true` в качестве `confirm` команда показывает предупреждение
* `/claim` — забирает ник у offline-аккаунта и начинает с новым игроком, см. [Миграция премиум-ников](Premium-nickname-migration). Ещё не выпущено: доступно в версии после 3.5.3.
* `/migrate <new nickname> <password>` — переносит offline-аккаунт, потерявший ник, на новый ник, см. [Миграция премиум-ников](Premium-nickname-migration). Ещё не выпущено: доступно в версии после 3.5.3.

## Административные команды (нужны права оператора)

* `/auth` — административная команда
    * `reload` — перезагружает конфигурацию
    * `setGlobalPassword <password> [singleUse]` — задаёт [общий пароль](Global-password) для сервера. `singleUse` задаёт `single-use-global-password`, по умолчанию `false`
    * `setSpawn` `[<dimension id> <x> <y> <z> [<yaw> <pitch>]]` — задаёт [точку появления](Coordinate-Hiding), куда игроки временно телепортируются во время входа. Команда также устанавливает `hide-player-coords` в `true`
    * `remove <username>` — удаляет аккаунт игрока из базы данных. Если игрок на сервере, сервер выгоняет его
    * `update <username> <password>` — обновляет пароль игрока
    * `register <username> <password>` — создаёт аккаунт игрока
    * `list` — выводит всех зарегистрированных игроков
    * `getPlayerInfo <username>` — выводит информацию об игроке
    * `getOnlinePlayers` — выводит информацию об игроках на сервере
    * `markAsOffline <username>` — отмечает игрока как offline-игрока
    * `markAsOnline <username>` — отмечает игрока как online-игрока
    * `setUuid <username> <uuid>` — задаёт принудительный UUID. Игрок получает этот UUID вместо offline- или премиум-UUID. Если игрок на сервере, сервер выгоняет его
    * `clearUuid <username>` — удаляет принудительный UUID. Если игрок на сервере, сервер выгоняет его
    * `getUuid <username>` — выводит offline-UUID, принудительный UUID и UUID игрока на сервере

## Настройки

Файлы конфигурации находятся в `config/EasyAuth/`. См. [Конфигурация](Config).

## Поддерживаемые версии

- Fabric: 1.19.4, 1.20 - 1.20.1, 1.20.2, 1.20.3 - 1.20.4, 1.20.5 - 1.20.6, 1.21 - 1.21.1, 1.21.2 - 1.21.3, 1.21.4, 1.21.5, 1.21.6 - 1.21.8, 1.21.9 - 1.21.10, 1.21.11, 26.1, 26.2, 26.3, 26.4+
- NeoForge: 1.21 - 1.21.1, 1.21.2 - 1.21.3, 1.21.4, 1.21.5, 1.21.6 - 1.21.8, 1.21.9 - 1.21.10, 1.21.11, 26.1, 26.2, 26.3, 26.4+
- Fabric требует [Fabric API](https://modrinth.com/mod/fabric-api).
- Интеграции с Floodgate и Vanish доступны только на Fabric.

## Ссылки

- [GitHub](https://github.com/NikitaCartes/EasyAuth)
- [Modrinth](https://modrinth.com/mod/easyauth)
- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/easyauth)
- [Discord](https://discord.gg/UY4nhvUzaK)
