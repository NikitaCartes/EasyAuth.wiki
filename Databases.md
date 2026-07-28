# Databases (storage)

EasyAuth stores the player data in a database. `storage.conf` holds the configuration. Select the
backend with `database-type`, then complete the matching block. The default backend is **SQLite**,
which needs no preparation.

```hocon
database-type=sqlite   # sqlite | mysql | mongodb | postgresql
```

> When a value contains a special character, put the value in double quotes.

### SQLite (default)

SQLite keeps one local file. Use SQLite for most servers.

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

MongoDB needs a manual installation and a user account for EasyAuth.

```hocon
mongodb {
    mongodb-connection-string="mongodb://username:password@host:port/?options"
    mongodb-database=easyauth
}
```

See the [connection-string docs](https://www.mongodb.com/docs/manual/reference/connection-string/)
for the format.

### Backups (SQLite only)

EasyAuth writes a timestamped snapshot to a `backups` folder next to the database file. EasyAuth
never deletes a snapshot.

* `/auth backup`: Take a snapshot on demand
* `backup-on-start` and `backup-on-stop` (`storage.conf`, the default is `false`): Take a snapshot
  when the server starts or stops

A remote backend (MySQL, PostgreSQL or MongoDB) has its own backup tools. Use those tools instead.

### Notes

* EasyAuth creates the tables at the first start. A manual table is not necessary.
* A change of the backend does not migrate the existing data. Move the data by hand.
* EasyAuth stores a hashed password. See [Password hashing](Password-hashing).
