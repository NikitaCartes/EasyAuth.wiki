# Password hashing

EasyAuth never stores a plaintext password. EasyAuth hashes every password with **BCrypt** before
it writes the password to the [database](Databases). There is nothing to configure. BCrypt works
on every platform and operating system.

### Accounts that still hold an Argon2 hash

EasyAuth used Argon2 before version **3.1.6**. Argon2 needed `GLIBC`, which caused the historical
"GLIBC not found" error on some hosts. See [GLIBC problems](GLIBC-problems).

Version **3.1.6** changed the algorithm to BCrypt. Versions **3.1.6 to 3.4.3** rehashed an Argon2
password to BCrypt at the next successful login of that player. Version **4.0.0** removed the
migration.

An account keeps an Argon2 hash when the player never logged in between version 3.1.6 and version
3.4.3. On version 4.0.0 and newer, EasyAuth cannot verify such a hash, and the player cannot log
in. EasyAuth writes a clear error to the log for a leftover Argon2 hash.

To repair the account, an admin resets the password:

```
/auth update <username> <newPassword>
```

The new hash is a BCrypt hash, and the account works again. An automatic conversion is not
possible, because a hash does not reveal the original password.
