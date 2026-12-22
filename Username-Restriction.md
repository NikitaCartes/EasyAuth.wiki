---
source: 737be7eb109cd7f49d2101dedba010aca1177465
---

# Ограничение ников

## Кик за недопустимые символы
На ники игроков Minecraft накладываются ограничения. В них могут быть следующие символы: `abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_`

Чтобы не пускать игроков со странными никами, мод EasyAuth проверяет ник каждого заходящего игрока.

Какие ники допустимы, определяет регулярное выражение `username-regexp` из `extended.conf`
(значение по умолчанию: `^[a-zA-Z0-9_]{3,16}$`).
При `floodgate-bypass-regex=true` (по умолчанию) Bedrock-игроки из Floodgate пропускают эту проверку (только Fabric).
`/migrate` также проверяет новый ник по `username-regexp`.

Некоторые сайты помогают составлять регулярные выражения, например [debuggex.com](https://www.debuggex.com/r/xyvBEeM7LPnFlNit).
