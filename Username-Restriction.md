---
source: 3fefa57ff2f7491194c77a0f587bbb3f2d30a30d
---

# Ограничение ников

## Исключение за недопустимые символы
Ники игроков Minecraft должны соответствовать определённым ограничениям. В них могут быть следующие символы: `abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_`

Чтобы не пускать игроков со странными никами, мод EasyAuth проверяет ник каждого заходящего игрока.

Чтобы проверить, допустим ли ник, можно использовать регулярное выражение, заданное в `extended.conf`:
`username-regexp` (значение по умолчанию: `^[a-zA-Z0-9_]{3,16}$`).
При `floodgate-bypass-regex=true` (по умолчанию) Bedrock-игроки из Floodgate пропускают эту проверку (только Fabric).
`/migrate` также проверяет новый ник по `username-regexp`.

Некоторые сайты помогают составлять регулярные выражения, например [debuggex.com](https://www.debuggex.com/r/xyvBEeM7LPnFlNit).
