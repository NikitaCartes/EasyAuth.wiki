# Databases (storage)

EasyAuth stores player data in a database, configured in `storage.conf`. Pick the backend with
`database-type` and fill in the matching block. The default is **SQLite**, which needs no setup.

```hocon
database-type=sqlite   # sqlite | mysql | mongodb | postgresql
```

> If a value contains special characters, wrap it in double quotes.

### SQLite (default)

A single local file, recommended for most servers.

```hocon
sqlite {
    sqlite-path="EasyAuth/easyauth.db"   # relative to the server/config folder
    sqlite-table=easyauth
}
```

### MySQL

```hocon
mysql {
    mysql-host=localhost
    mysql-user=root
    mysql-password=password
    mysql-database=easyauth
    mysql-table=easyauth
}
```

### PostgreSQL

```hocon
postgresql {
    pg-host="localhost:5432"
    pg-user=postgres
    pg-password=password
    pg-database=easyauth
    pg-table=easyauth
}
```

### MongoDB

You must install MongoDB yourself and create a user for EasyAuth.

```hocon
mongodb {
    mongodb-connection-string="mongodb://username:password@host:port/?options"
    mongodb-database=easyauth
}
```

See the [connection-string docs](https://www.mongodb.com/docs/manual/reference/connection-string/)
for the format.

### Backups (SQLite only)

EasyAuth writes snapshots to a `backups` folder next to the database file, timestamped, and never
auto-deleted:

* `/auth backup`: take a snapshot on demand.
* `backup-on-start` / `backup-on-stop` (`storage.conf`, default `false`): snapshot automatically
  when the server starts or stops.

Remote backends (MySQL, PostgreSQL, MongoDB) have their own backup tooling. Use that instead.

### Notes

* You don't need to pre-create tables. EasyAuth creates them on first start.
* Switching backends does **not** migrate existing data automatically. Move it yourself.
* EasyAuth stores passwords hashed. See [Password hashing](Password-hashing).
