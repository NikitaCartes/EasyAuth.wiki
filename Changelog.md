---
source: 629da47e1df546754c7e7d888bc19fa458bb041a
---

# Список изменений EasyAuth

[EasyAuth](Home)

На этой странице перечислены все версии EasyAuth, опубликованные на Modrinth или GitHub, от новых к старым. Указана дата первой публикации. Параметры конфигурации описаны на странице [«Конфигурация»](Config).

EasyAuth — форк [SimpleAuth](https://github.com/samolego/SimpleAuth) от samolego. Версии до 1.8.0 — релизы SimpleAuth, и на этой странице они не перечислены. Версии 1.8.0 - 1.8.2 ещё носят название SimpleAuth.

## [3.5.3] - 2026-12-11

### Добавлено

- Поддержка Minecraft 26.4 на Fabric и NeoForge.

### Изменено

- На NeoForge 26.4 команды EasyAuth проверяют только ванильный уровень оператора. Узлы LuckPerms `easyauth.commands.*` там не действуют.

## [3.5.2] - 2026-11-23

### Исправлено

- Игрок, вышедший с сервера мёртвым и зашедший снова, не видел экран смерти до входа ([#292](https://github.com/NikitaCartes/EasyAuth/issues/292)).
- Кик «Internal server error» когда заходит offline-игрок.

## [3.5.1] - 2026-11-16

### Добавлено

- Поддержка NeoForge для Minecraft 1.21 - 26.3. Версии для NeoForge не требуют других модов.

### Исправлено

- Ошибки в работе `hide-player-coords` ([#289](https://github.com/NikitaCartes/EasyAuth/issues/289)): перемещение на спавн мира после краша, копии транспорта после `/logout` и неверные точки возрождения до входа.
- Сообщения без текста при первом запуске сервера.

## [3.4.4] - 2026-07-27

### Добавлено

- Поддержка Minecraft 26.3 (2026-09-19).

### Исправлено

- `player-invulnerable`: до входа игроки получали урон от других игроков, взрывов и зелий.
- При включённом `vanish-until-auth` игроки после входа навсегда оставались в vanish ([#278](https://github.com/NikitaCartes/EasyAuth/issues/278)).
- Ошибка при отключении клиента во время входа ([#276](https://github.com/NikitaCartes/EasyAuth/issues/276)).

## [3.4.3] - 2026-04-07

### Добавлено

- Раздел `ip-limit` в `extended.conf`: ограничения числа аккаунтов и сессий для каждого IP-адреса ([#200](https://github.com/NikitaCartes/EasyAuth/issues/200)).
- Поддержка PostgreSQL и команды `auth setUuid`, `auth clearUuid` и `auth getUuid` ([#249](https://github.com/NikitaCartes/EasyAuth/issues/249)).
- Параметры `skip-all-auth-checks-not-for-operators`, `skip-all-auth-checks-not-for-registered-players`, `allow-custom-packets-for-non-op` и `allowed-custom-packets`.
- Поддержка Minecraft 26.1 (как 3.4.3-SNAPSHOT.48, 2026-03-31) и Minecraft 26.2 (как 3.4.3-SNAPSHOT.49, 2026-06-19).

### Исправлено

- Работа `auth update` для игроков онлайн ([#244](https://github.com/NikitaCartes/EasyAuth/issues/244)), загрузка файлов конфигурации ([#225](https://github.com/NikitaCartes/EasyAuth/issues/225)), и перемещение игроков до входа ([#261](https://github.com/NikitaCartes/EasyAuth/issues/261)).

## [3.4.2] - 2026-02-18

### Добавлено

- `allow-custom-packets` и `allow-all-packets`: неаутентифицированные игроки могут отправлять пакеты других модов или все пакеты.

### Исправлено

- Сервер обрабатывал пакеты неаутентифицированных игроков ([#230](https://github.com/NikitaCartes/EasyAuth/issues/230)).
- При включённом `forced-offline-uuid` игроки с online-аккаунтом не могли зайти.
- Работа `hide-player-coords` для игроков с online-аккаунтом на серверах `online-mode` ([#251](https://github.com/NikitaCartes/EasyAuth/issues/251)).

## [3.4.1] - 2025-12-12

### Добавлено

- Поддержка Minecraft 1.21.11. Возвращены сборки для 1.19.4 - 1.21.8.

### Исправлено

- После обновления в конфигурации не появлялись новые параметры ([#239](https://github.com/NikitaCartes/EasyAuth/issues/239)).
- Краш при перезагрузке конфигурации ([#248](https://github.com/NikitaCartes/EasyAuth/issues/248)), ошибка подключения к MongoDB ([#247](https://github.com/NikitaCartes/EasyAuth/issues/247)) и конфликт с QuickBackupMulti ([#232](https://github.com/NikitaCartes/EasyAuth/issues/232)).
- Неверные сообщения, когда администратор удаляет или обновляет несуществующий аккаунт.

## [3.4.0] - 2025-10-08

### Добавлено

- Поддержка Minecraft 1.21.9 и 1.21.10. Первая сборка, 3.4.0-SNAPSHOT.1, опубликована 2025-10-03.

### Исправлено

- При выключенном `hide-player-coords` игроки не получали подсказку о регистрации ([#237](https://github.com/NikitaCartes/EasyAuth/issues/237)).
- Ложное несовпадение UUID.
- Параметр `prevent-another-location-kick` не предотвращал кик.

## [3.3.6] - 2025-08-20

### Добавлено

- `prevent-offline-players-with-online-usernames`: offline-игроки не могут заходить с ником премиум-аккаунта.
- `check-offline-players-with-online-usernames`: при каждом входе EasyAuth проверяет, не принадлежит ли ник offline-игрока премиум-аккаунту.
- Поддержка Minecraft 1.21.7 и 1.21.8 и сборка для 1.19.4.

### Исправлено

- Работа команды reload и обнаружение offline-игроков, заходящих с online-аккаунтом.

## [3.3.5] - 2025-06-27

### Изменено

- Перевод на мексиканский испанский.

### Исправлено

- EasyAuth не запускался на Java 17 ([#199](https://github.com/NikitaCartes/EasyAuth/issues/199)).

## [3.3.4] - 2025-06-24

### Добавлено

- Сборки для Minecraft 1.20 - 1.20.2.

### Изменено

- При включённом `enable-global-password` и выключенном `single-use-global-password` команда `/register` отключена.

### Исправлено

- Изменение `single-use-global-password` не обновляло `/register`.
- Неверное сообщение о входе и сообщение «требуется вход», которое показывалось два раза.

## [3.3.3] - 2025-06-21

### Добавлено

- Сборки для Minecraft 1.20.3 - 1.21.1.
- Вьетнамский перевод.

### Исправлено

- При включённом `vanish-until-auth` и действующей сессии игроки заходили невидимыми.

## [3.3.2] - 2025-06-16

### Добавлено

- Поддержка Minecraft 1.21.6 и сборки для 1.21.2 - 1.21.4.
- `auth setSpawn` только с координатами, без yaw и pitch.

### Исправлено

- До входа игроки не были ни неуязвимыми, ни невидимыми.
- Работа `auth markAsOnline` для игрока, который находится на сервере ([#216](https://github.com/NikitaCartes/EasyAuth/issues/216)). Теперь команда проверяет, что аккаунт существует.
- Загрузка новой языковой конфигурации.

## [3.3.0] - 2025-06-01

### Добавлено

- `vanish-until-auth`: с модом [Vanish](https://github.com/DrexHD/Vanish) игроки остаются невидимыми до входа ([#166](https://github.com/NikitaCartes/EasyAuth/issues/166)).
- `default-language` для сообщений, когда серверный перевод выключен.

### Удалено

- `hide-players-from-player-list`.

### Исправлено

- Сообщения о минимальной и максимальной длине пароля ([#205](https://github.com/NikitaCartes/EasyAuth/issues/205)), обнаружение фейковых игроков ([#207](https://github.com/NikitaCartes/EasyAuth/issues/207)) и спавн вне высоты мира.
- Конфликты библиотек с другими модами. EasyAuth больше не содержит `fabric-permissions-api-v0`.

## [3.2.1] - 2025-04-20

### Добавлено

- Сборки для всех версий Minecraft от 1.20 до 1.21.5.

### Исправлено

- Сообщения об отключении показывали ключ перевода вместо текста.

## [3.2.0] - 2025-04-05

### Добавлено

- Контексты LuckPerms `easyauth:authenticated` и `easyauth:online_account` ([#197](https://github.com/NikitaCartes/EasyAuth/issues/197)).
- `log-player-login`, `log-player-registration` и команда `auth getOnlinePlayers` ([#171](https://github.com/NikitaCartes/EasyAuth/issues/171)).

### Удалено

- `use-simpleauth-db`.

### Исправлено

- EasyAuth не запускался на Java 17 ([#199](https://github.com/NikitaCartes/EasyAuth/issues/199)).
- Дублирование файлов конфигурации ([#196](https://github.com/NikitaCartes/EasyAuth/issues/196)) и конфликты с другими модами ([#198](https://github.com/NikitaCartes/EasyAuth/issues/198)).

## [3.1.11] - 2025-03-25

### Добавлено

- Поддержка Minecraft 1.21.5.

### Исправлено

- Серверный перевод ([#163](https://github.com/NikitaCartes/EasyAuth/issues/163)).
- При включённом `hide-player-coords` транспорт исчезал, когда игрок выходил в другом измерении ([#141](https://github.com/NikitaCartes/EasyAuth/issues/141)).

## [3.1.10] - 2025-03-19

### Добавлено

- Сборки для Minecraft 1.17 - 1.18.2 (2025-03-22).

### Исправлено

- Возможный краш при миграции паролей.

## [3.1.9] - 2025-03-19

### Исправлено

- Пароли, которые EasyAuth хешировал неправильным алгоритмом.

## [3.1.8] - 2025-03-16

### Добавлено

- Сборки для Minecraft 1.19 - 1.20.2.

## [3.1.7] - 2025-03-15

### Добавлено

- Сборки для Minecraft 1.20.3 - 1.20.6.

### Исправлено

- Конфигурация, которая не загружалась, и миграция паролей.

## [3.1.6] - 2025-03-15

### Добавлено

- Перед перезаписью каждого файла конфигурации EasyAuth сохраняет его резервную копию в `config/EasyAuth/backup`.

### Изменено

- Алгоритм хеширования паролей — BCrypt. EasyAuth автоматически переводит пароли Argon2 в BCrypt.

### Удалено

- `confirmed-online-players`, `forced-offline-players` и `check-unmigrated-argon2`.

## [3.1.5] - 2025-03-08

### Исправлено

- Ошибка в работе общего пароля.
- Неверное экранирование `'` в файлах конфигурации и отсутствующий ключ перевода.

## [3.1.4] - 2025-03-04

### Исправлено

- Ошибка с фейковыми игроками Carpet ([#188](https://github.com/NikitaCartes/EasyAuth/issues/188)).

## [3.1.3] - 2025-03-02

### Исправлено

- Ошибка в миграции MySQL.

## [3.1.2] - 2025-03-02

### Исправлено

- Ошибка со связанными игроками Floodgate ([#186](https://github.com/NikitaCartes/EasyAuth/issues/186)) и отсутствующий ключ перевода.

## [3.1.1] - 2025-03-01

### Исправлено

- Сообщения не показывали `min-password-chars` и `max-password-chars` ([#178](https://github.com/NikitaCartes/EasyAuth/issues/178)).
- Ошибки подключения к MySQL.

## [3.1.0] - 2025-03-01

### Добавлено

- `single-use-global-password`, `offline-by-default`, `hide-inventory`, `allow-case-insensitive-username`, `authentication-prompt-interval` и `mojang-api-settings`.
- Команды `account online`, `auth markAsOffline`, `auth markAsOnline` и `auth getPlayerInfo`.

### Изменено

- База данных по умолчанию — SQLite с именем пользователя в качестве ключа. EasyAuth автоматически переносит данные LevelDB в SQLite.
- Алгоритм хеширования паролей — Argon2, а значение `teleportation-timeout-ms` по умолчанию изменено с 5 на 20.
- Игрок может зайти, если тот же ник уже онлайн с того же IP-адреса.

### Удалено

- LevelDB.
- `auth addToForcedOffline`.

### Исправлено

- `hide-player-coords` с C2ME ([#164](https://github.com/NikitaCartes/EasyAuth/issues/164)).

## [3.0.27] - 2024-10-27

### Добавлено

- Поддержка Minecraft 1.21.4.

### Исправлено

- Сессии на Minecraft 1.21.2 и новее.

## [3.0.26] - 2024-10-27

### Добавлено

- Поддержка Minecraft 1.21.2 и 1.21.3.

### Изменено

- Переводы на упрощённый китайский, французский и украинский.

### Исправлено

- Ошибка подключения и UUID в чате, по которым в некоторых языках нельзя было кликнуть.
- Обработка ников на серверах с турецкой системной локалью.

## [3.0.25] - 2024-05-20

### Добавлено

- Поддержка Minecraft 1.21 и 1.21.1 (2024-06-16) и сборка для 1.21.2 (2024-10-27).

### Исправлено

- Премиум-игроки оставались неуязвимыми после `/logout`.

## [3.0.24] - 2024-05-05

### Исправлено

- При включённом `hide-player-coords` игроки спавнились в неверном измерении.

## [3.0.23] - 2024-05-05

### Добавлено

- Поддержка Minecraft 1.20.5 и 1.20.6.

### Исправлено

- `auth list` ([#120](https://github.com/NikitaCartes/EasyAuth/issues/120)).

## [3.0.21] - 2023-12-24

### Добавлено

- `/reg` как псевдоним `/register` и сообщения `text.easyauth.validSession` и `text.easyauth.onlinePlayerLogin`.
- Переводы на итальянский и традиционный китайский.

### Изменено

- Система конфигурации: теперь настройки лежат в папке `config/EasyAuth/`, в файлах `main.conf`, `extended.conf`, `storage.conf`, `technical.conf` и `translation.conf`.
- Игрок, вышедший с сервера на экране смерти, снова умирает после входа, чтобы координаты не раскрылись ([#116](https://github.com/NikitaCartes/EasyAuth/issues/116)).

### Исправлено

- Бесконечный экран «Загрузка территории» ([#58](https://github.com/NikitaCartes/EasyAuth/issues/58)) и скрытие игроков в списке игроков (Tab).

## [3.0.20] - 2023-12-05

### Добавлено

- Поддержка Minecraft 1.20.3 и 1.20.4.

## [3.0.19] - 2023-07-29

### Добавлено

- `skipAllAuthChecks` для серверов, где аутентификацию выполняет другой мод или прокси.
- Поддержка Minecraft 1.20.2 (2023-09-21) и сборки для 1.19.1 - 1.19.4 (2023-10-09).

### Изменено

- `premiumAutologin`: теперь избавляет от ввода пароля только online-игроков.
- При включённом `spawnOnJoin` игрок, сидевший на транспорте, после входа снова садится на него.

### Исправлено

- Конфликт с LuckPerms при включённом `forcedOfflineUuids`.

## [3.0.18] - 2023-07-04

### Добавлено

- `allowCommands` и `allowedCommands`, чтобы разрешить до входа все или только некоторые команды.

### Исправлено

- Ошибка при запуске сервера, когда в `server.properties` нет строки `enforce-secure-profile` ([#97](https://github.com/NikitaCartes/EasyAuth/issues/97)).

## [3.0.0-17] - 2023-06-12

### Изменено

- `forcedOfflinePlayers` имеет приоритет над `verifiedOnlinePlayer`, а `auth addToForcedOffline` удаляет игрока из `verifiedOnlinePlayer`.
- Значение `premiumAutologin` по умолчанию — `true`, и EasyAuth показывает предупреждение, когда `online-mode` включён, а `premiumAutologin` выключен.
- Более подробное отладочное логирование.

## [3.0.0-16] - 2023-06-07

### Добавлено

- Поддержка Minecraft 1.20.
- Список `verifiedOnlinePlayer` ([#51](https://github.com/NikitaCartes/EasyAuth/issues/51)).
- Предупреждение об `enforce-secure-profile` ([#68](https://github.com/NikitaCartes/EasyAuth/issues/68)).
- Польский перевод.

### Исправлено

- Online-игроков иногда считали offline-игроками ([#51](https://github.com/NikitaCartes/EasyAuth/issues/51)).
- Пустой UUID в логе консоли ([#88](https://github.com/NikitaCartes/EasyAuth/issues/88)).
- Переподключение к MySQL и форматирование Placeholder API в сообщениях об offline-UUID и зарегистрированных игроках.

## [3.0.0-15] - 2023-03-17

### Добавлено

- Поддержка Minecraft 1.19.4.

### Исправлено

- Несколько ошибок с null.

## [3.0.0-14] - 2023-02-06

### Добавлено

- `floodgateBypassUsernameRegex`: игроки Floodgate могут заходить, даже если их ник не соответствует регулярному выражению для ников.
- Автосохранение базы данных.
- Украинский перевод.
- Сборки для Minecraft 1.17 - 1.18.2.

### Изменено

- Обнаружение фейковых игроков переработано.

### Исправлено

- Игроки проваливались сквозь плиты при входе. Исправлена и проверка Mojang API ([#83](https://github.com/NikitaCartes/EasyAuth/issues/83)).

## [3.0.0-11] - 2022-12-12

### Добавлено

- Поддержка Minecraft 1.19.3.
- Сохранение базы данных по `save-all` и переподключение к базе данных по `auth reload`.

### Изменено

- Улучшен кик после слишком большого числа попыток входа.
- Китайский упрощённый перевод.

### Исправлено

- Скрытие неаутентифицированных игроков в списке игроков (Tab).
- Проверка команд до входа: она пропускала команды, начинающиеся с `login`, `register` или `l` ([#56](https://github.com/NikitaCartes/EasyAuth/issues/56)).

## [3.0.0-8] - 2022-07-27

### Добавлено

- Поддержка Minecraft 1.19.1 и 1.19.2.

### Изменено

- EasyAuth создаёт папку `levelDBStore`, только если используется LevelDB.
- Чешский перевод.

### Исправлено

- Строка подключения MongoDB.

## [3.0.0-7] - 2022-06-24

### Исправлено

- Команды до входа ([#52](https://github.com/NikitaCartes/EasyAuth/issues/52)).
- Серверный перевод ([#36](https://github.com/NikitaCartes/EasyAuth/issues/36)).

## [3.0.0-6] - 2022-06-07

### Добавлено

- Поддержка Minecraft 1.19.
- Поддержка Floodgate с `floodgateAutologin`.
- Поддержка форматирования [Text Placeholder API](https://modrinth.com/mod/placeholder-api) в сообщениях.

### Изменено

- Параметры MySQL переименованы в `MySQLHost`, `MySQLUser` и `MySQLPassword`.

### Исправлено

- Подключение к MySQL ([#37](https://github.com/NikitaCartes/EasyAuth/issues/37)).
- Застревание в порталах ([#48](https://github.com/NikitaCartes/EasyAuth/issues/48)) и краши с фейковыми игроками ([#46](https://github.com/NikitaCartes/EasyAuth/issues/46)).

## [2.2.2] - 2022-03-01

### Добавлено

- Поддержка Minecraft 1.18.2.
- Поддержка MySQL: `databaseType` заменил `useMongoDB`, а параметры `MySQLConnectionString`, `MySQLDatabase` и `MySQLTableName` появились впервые.
- `resetLoginAttemptsTime` (по умолчанию 120 секунд): время, через которое игрок может снова зайти после кика за слишком большое число попыток входа.

### Исправлено

- Несколько ошибок с попытками входа.

## [2.1.0] - 2022-01-30

### Изменено

- `hideUnauthenticatedPLayersFromPlayerList` пока не действует.

### Исправлено

- EasyAuth создавал две папки базы данных, `levelDBStore` и `leveldbStore` ([#29](https://github.com/NikitaCartes/EasyAuth/issues/29)).
- Лаг при первом входе игрока ([#31](https://github.com/NikitaCartes/EasyAuth/issues/31)).
- Турецкий перевод.

## [2.0.6] - 2022-01-10

### Добавлено

- `auth addToForcedOffline <player>` для добавления игрока в `forcedOfflinePlayers`.
- `enableServerSideTranslation` для отключения серверного перевода.
- Турецкий перевод.

### Изменено

- Уровень оператора по умолчанию для команд `auth` — 3 вместо 4, кроме `auth setGlobalPassword`.

### Исправлено

- Игроки иногда оставались неуязвимыми после входа ([#23](https://github.com/NikitaCartes/EasyAuth/issues/23)).

## [2.0.5] - 2021-11-30

### Добавлено

- Поддержка Minecraft 1.18 со сборками для 1.17 и 1.17.1.
- [Права доступа](Permissions) для команд.
- `auth uuid <player>` и `auth list`.
- Чешский перевод.

### Изменено

- Значение `hideUnauthenticatedPLayersFromPlayerList` по умолчанию — `false`.

### Исправлено

- `auth update`.

## [2.0.4] - 2021-11-11

### Добавлено

- Поддержка Minecraft 1.18-pre1.
- `hideUnauthenticatedPLayersFromPlayerList` для скрытия неаутентифицированных игроков в списке игроков (Tab). Премиум-игроки и фейковые игроки из Carpet остаются видимыми.

### Изменено

- Если задан общий пароль, игрок может войти с ним или с паролем, заданным через `auth register`.
- `MongoDBConnectionString` и `MongoDBDatabase` заменили `mongoDBCredentials`.

### Исправлено

- Подключение к MongoDB ([#15](https://github.com/NikitaCartes/EasyAuth/issues/15)).
- Регистрация ([#14](https://github.com/NikitaCartes/EasyAuth/issues/14)).

## [1.9.7] - 2021-08-21

### Добавлено

- `/l` как псевдоним `/login` и `enableAliases` для отключения псевдонима.

### Изменено

- Пароли могут содержать особые символы, такие как `@`, `#` и `!`. Такой пароль нужно брать в кавычки.

### Исправлено

- Краш, когда игрок отменяет регистрацию аккаунта.

## [1.9.6] - 2021-08-20

### Добавлено

- Сборки для Minecraft 1.17 и 1.17.1.

### Исправлено

- Команда `account unregister <password>` не удаляла аккаунт ([#11](https://github.com/NikitaCartes/EasyAuth/issues/11)).
- Краш при остановке сервера после `auth remove <uuid>`.

## [1.9.5] - 2021-08-01

### Добавлено

- `teleportationTimeoutInMs`: минимальное время между двумя телепортациями неаутентифицированных игроков, чтобы отправлять меньше пакетов ([#8](https://github.com/NikitaCartes/EasyAuth/issues/8)).

### Изменено

- EasyAuth стал только серверным модом.

## [1.9.3] - 2021-07-17

### Добавлено

- Серверный перевод: игроки видят сообщения на языке своей игры.
- Сборки для Minecraft 1.17 и 1.17.1.

## [1.9.2] - 2021-07-16

### Изменено

- EasyAuth читает базу данных SimpleAuth иначе. Параметр теперь называется `useSimpleAuthDatabase`.

## [1.9.1] - 2021-07-15

### Добавлено

- Параметр для использования существующей базы данных SimpleAuth.

### Изменено

- Мод переименован из SimpleAuth в EasyAuth.

## [1.9.0] - 2021-07-11

### Добавлено

- Поддержка Minecraft 1.17.1.

### Исправлено

- Искажённые символы («B§») в сообщениях.

## [1.8.2] - 2021-06-24

### Исправлено

- Ошибка с `forceoOfflineUuids`.

## [1.8.1] - 2021-06-23

### Исправлено

- Ошибки в Minecraft 1.17. Версия 1.8.0 была собрана для старого снапшота 1.17.

## [1.8.0] - 2021-06-23

### Добавлено

- Поддержка Minecraft 1.17. Первый релиз форка всё ещё называется SimpleAuth.
- Перевод на бразильский португальский.

### Удалено

- Поддержка Forge. Мод работает только на Fabric.
