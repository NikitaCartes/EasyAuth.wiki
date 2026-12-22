---
source: 9fca7257fa01e1e48cccdda2002394191883b656
---

# Конфигурация

В `config/EasyAuth/` находятся пять файлов конфигурации:
- `main.conf`: настройки, которые чаще всего меняют на серверах
- `extended.conf`: остальные настройки
- `storage.conf`: база данных (SQLite, MySQL, MongoDB или PostgreSQL)
- `translation.conf`: сообщения, см. [Переводы](Translations)
- `technical.conf`: данные мода. Не изменяйте этот файл.

В каждом файле есть комментарии с описанием настроек.
Описания также есть в [репозитории](https://github.com/NikitaCartes/EasyAuth/tree/HEAD/src/main/java/xyz/nikitacartes/easyauth/config).

Чтобы применить изменения во время работы сервера, используйте `/auth reload` или ванильную команду `/reload`.
Ванильная команда `/reload` также перезагружает датапаки.
На NeoForge до 26.1 ванильная команда `/reload` не перезагружает EasyAuth. Используйте `/auth reload`.

Некоторые параметры влияют на команды: `aliases`, `enable-global-password` и `single-use-global-password`.
До 26.4 `/auth reload` заново создаёт команды `/login` и `/register` с новыми значениями.
На 26.4 и новее чтобы изменения этих параметров вступили в силу, перезапустите сервер.

## main.conf

| Параметр | По умолчанию | Описание |
|----------|--------------|----------|
| [`premium-auto-login`](AutoLogin-Mojang-accounts) | `true` | Премиум-игроки пропускают аутентификацию. Нужен `online-mode=true` в `server.properties`. |
| [`offline-by-default`](AutoLogin-Mojang-accounts) | `false` | Все игроки считаются offline-игроками, пока не выполнят `/account online`. |
| `floodgate-auto-login` | `true` | Bedrock-игроки (Floodgate) пропускают аутентификацию. Только Fabric. |
| [`session-timeout`](Sessions) | `86400` | Время сессии в секундах. `-1` отключает сессии. |
| `max-login-tries` | `3` | После стольких неверных паролей сервер кикает игрока. `-1` — без ограничения. |
| `kick-timeout` | `60` | Время в секундах на аутентификацию. По его истечении сервер кикает игрока. |
| `reset-login-attempts-timeout` | `120` | Время в секундах, через которое игрок может снова зайти после кика за неверные пароли. |
| [`enable-global-password`](Global-password) | `false` | Игроки входят или регистрируются с общим паролем. |
| [`single-use-global-password`](Global-password) | `false` | Игроки используют общий пароль только для регистрации. |
| [`hide-player-coords`](Coordinate-Hiding) | `false` | До аутентификации сервер телепортирует игрока в `world-spawn`. |
| `vanish-until-auth` | `true` | Другие игроки не видят игрока до аутентификации. Нужен мод [Vanish](https://github.com/DrexHD/Vanish). Только Fabric. |
| [`world-spawn`](Coordinate-Hiding) | `minecraft:overworld`, `0 64 0` | Место для `hide-player-coords`: `dimension`, `x`, `y`, `z`, `yaw` и `pitch`. `/auth setSpawn` задаёт это место. |
| `debug` | `false` | EasyAuth пишет больше информации в лог сервера. |
| `config-version` | | Используется для автоматической миграции файлов конфигурации. Не меняйте это значение. |

## extended.conf

### До аутентификации

| Параметр | По умолчанию | Описание |
|----------|--------------|----------|
| `allow-chat` | `false` | Разрешить сообщения в чате. |
| `allow-commands` | `false` | Разрешить все команды. |
| `allowed-commands` | `[]` | Команды, которые могут использовать игроки. Команда разрешена, если начинается с элемента списка. `/login`, `/register`, `/claim`, `/migrate` и их псевдонимы всегда разрешены. |
| `allow-movement` | `false` | Разрешить передвижение. |
| `allow-block-interaction` | `false` | Разрешить использование блоков, например открытие сундука. |
| `allow-entity-interaction` | `false` | Разрешить ПКМ по сущностям, например по жителям. |
| `allow-block-breaking` | `false` | Разрешить игрокам бить блоки. |
| `allow-entity-attacking` | `false` | Разрешить атаковать сущности. |
| `allow-item-dropping` | `false` | Разрешить игрокам выбрасывать предметы. |
| `allow-item-moving` | `false` | Разрешить перемещать предметы в инвентаре. |
| `allow-item-using` | `false` | Разрешить использование предметов, например лука. |
| `allow-custom-packets-for-non-op` | `false` | Обрабатывать пакеты custom payload и пользовательские действия клика игроков с уровнем оператора 0 или 1. |
| `allow-custom-packets` | `false` | Обрабатывать пакеты custom payload и пользовательские действия клика всех игроков. Переопределяет `allow-custom-packets-for-non-op`. |
| `allowed-custom-packets` | `[]` | Идентификаторы пакетов custom payload для обработки, например `voicechat:request_secret`. Идентификатор должен совпадать точно. При `debug=true` в лог пишутся идентификаторы отклонённых пакетов. |
| `allow-all-packets` | `false` | Обрабатывать все пакеты. Переопределяет `allow-custom-packets`. |
| `hide-inventory` | `true` | Игрок не видит инвентарь. |
| `player-invulnerable` | `true` | Игрок не получает урон. |
| `player-ignored` | `true` | Мобы не замечают игрока. |
| `teleportation-timeout-ms` | `20` | Минимальное время в миллисекундах между двумя телепортациями одного игрока обратно на позицию. `0` телепортирует игрока после каждого пакета движения. |
| `authentication-prompt-interval` | `10` | Время в секундах между двумя сообщениями с просьбой аутентифицироваться. |

### Пароли и ники

| Параметр | По умолчанию | Описание |
|----------|--------------|----------|
| `aliases` | `login=true`, `register=true` | Включает `/l` для `/login` и `/reg` для `/register`. |
| `min-password-length` | `4` | Минимальная длина пароля. |
| `max-password-length` | `-1` | Максимальная длина пароля. `-1` — без ограничения. |
| [`username-regexp`](Username-Restriction) | `^[a-zA-Z0-9_]{3,16}$` | Регулярное выражение для допустимых ников. |
| `floodgate-bypass-regex` | `true` | Игроки Floodgate пропускают проверку `username-regexp`. Только Fabric. |
| `allow-case-insensitive-username` | `false` | При `false` все варианты ника в разном регистре относятся к одному аккаунту, и игрок должен заходить с тем же регистром, что у аккаунта. При `true` `steve` и `Steve` — разные аккаунты. |
| `prevent-another-location-kick` | `true` | Когда игрок с ником аутентифицированного игрока заходит с другого IP-адреса, сервер отклоняет нового игрока. При `false` сервер кикает аутентифицированного игрока. |
| [`offline-players-with-premium-nicknames`](Premium-nickname-migration) | `MIGRATE_ON_PREMIUM_JOIN` | См. «Премиум-ники» ниже. Ещё не выпущено: доступно в версии после 3.5.3. |

### Премиум-ники
 - [offline-players-with-premium-nicknames](Premium-nickname-migration)
   - Ещё не выпущено: доступно в версии после 3.5.3
   - Определяет, что происходит, когда offline-игрок использует ник премиум-аккаунта Minecraft. Нужен `online-mode=true`
   - `ALLOW`: offline-игрок сохраняет ник. Премиум-игрок с тем же ником входит по паролю offline-аккаунта
   - `MIGRATE_ON_PREMIUM_JOIN`: когда премиум-игрок заходит, он использует `/login` с паролем offline-аккаунта, чтобы сохранить прогресс, или `/claim`, чтобы начать заново. После `/claim` offline-игрок должен использовать `/migrate`
   - `BLOCK_REGISTRATION`: сервер кикает новых offline-игроков с премиум-никами. Зарегистрированный offline-игрок сохраняет ник, пока не зайдёт премиум-игрок, затем действует правило `MIGRATE_ON_PREMIUM_JOIN`
   - `MIGRATE_ALWAYS`: то же, что `BLOCK_REGISTRATION`, но зарегистрированный offline-игрок должен использовать `/migrate`, даже если премиум-игрок не заходил
   - Заменяет `prevent-offline-players-with-online-usernames` и `check-offline-players-with-online-usernames`
   - **По умолчанию**: `MIGRATE_ON_PREMIUM_JOIN`
 - В версии 3.5.3 и старше вместо `offline-players-with-premium-nicknames` действуют два старых параметра:
   - `prevent-offline-players-with-online-usernames` (по умолчанию `false`): запрещать offline-игрокам заходить с никами премиум-аккаунтов
   - `check-offline-players-with-online-usernames` (по умолчанию `false`): проверять при каждом входе, принадлежит ли ник offline-игрока премиум-аккаунту
   - Как перейти на новый параметр, см. [Миграция премиум-ников](Premium-nickname-migration)

### Остальные настройки

| Параметр | По умолчанию | Описание |
|----------|--------------|----------|
| [`try-portal-rescue`](Portal-Rescue) | `true` | Спасать игрока, который при входе находится в портале. |
| [`forced-offline-uuid`](AutoLogin-Mojang-accounts) | `false` | Все игроки получают offline-UUID, в том числе премиум-игроки. |
| `skip-all-auth-checks` | `false` | Все игроки пропускают аутентификацию. Для прокси, которые аутентифицируют игроков. |
| `skip-all-auth-checks-not-for-registered-players` | `true` | `skip-all-auth-checks` не применяется к зарегистрированным игрокам. |
| `skip-all-auth-checks-not-for-operators` | `true` | `skip-all-auth-checks` не применяется к операторам с уровнем 2 или выше. |
| `mojang-api-settings` | | Подключение к Mojang API: `url` (`https://api.minecraftservices.com/minecraft/profile/lookup/name/`), `connection-timeout` (`5000` мс) и `read-timeout` (`5000` мс). |
| `log-player-registration` | `false` | Записывать регистрации в лог на уровне info. |
| `log-player-login` | `false` | Записывать входы в лог на уровне info. |

### ip-limit

Раздел `ip-limit` ограничивает число аккаунтов и игроков для одного IP-адреса.

| Параметр | По умолчанию | Описание |
|----------|--------------|----------|
| `enabled` | `false` | Включить ограничения этого раздела. |
| `max-accounts-per-ip` | `2` | Максимальное число аккаунтов, которые игроки могут зарегистрировать с одного IP-адреса. Зарегистрированные игроки всегда могут войти. `-1` — без ограничения. |
| `block-excess-registration` | `true` | Блокировать регистрацию сверх лимита. При `false` игрок регистрируется, а операторы получают сообщение. |
| `notify-admins` | `true` | Отправлять сообщение операторам уровня 3 и выше, когда IP-адрес превышает лимит. |
| `exempt-ips` | `["127.0.0.1", "localhost"]` | IP-адреса без ограничений. |
| `cache-expiry-seconds` | `300` | Время в секундах, в течение которого число аккаунтов IP-адреса хранится в памяти. |
| `max-concurrent-sessions-per-ip` | `-1` | Максимальное число игроков на сервере с одного IP-адреса. Сервер проверяет лимит при входе. `-1` — без ограничения. |
| `exempt-online-players` | `false` | Ограничение `max-concurrent-sessions-per-ip` не распространяется на премиум-игроков с `premium-auto-login`. |

## storage.conf

| Параметр | По умолчанию | Описание |
|----------|--------------|----------|
| `database-type` | `sqlite` | `sqlite`, `mysql`, `mongodb` или `postgresql`. |
| `sqlite` | `sqlite-path="EasyAuth/easyauth.db"`, `sqlite-table=easyauth` | Путь указан относительно папки сервера. |
| `mysql` | `mysql-host=localhost`, `mysql-user=root`, `mysql-password=password`, `mysql-database=easyauth`, `mysql-table=easyauth` | |
| `mongodb` | `mongodb-connection-string="mongodb://username:password@host:port/?options"`, `mongodb-database=easyauth` | См. [документацию по строке подключения](https://www.mongodb.com/docs/manual/reference/connection-string/). |
| `postgresql` | `pg-host="localhost:5432"`, `pg-user=postgres`, `pg-password=password`, `pg-database=easyauth`, `pg-table=easyauth` | |

Если значение содержит особые символы, заключите его в двойные кавычки.

## translation.conf

См. [Переводы](Translations).

## technical.conf

В файле хранится хеш общего пароля (`global-password`). Значение задаёт `/auth setGlobalPassword`.
