# Password hashing

EasyAuth never stores plaintext passwords. It hashes passwords with **BCrypt** before writing
them to the [database](Databases). Nothing to configure. It works on every platform and OS.

### Migrating from Argon2 (pre-3.4.3)

Old EasyAuth versions used Argon2, which required `GLIBC` and caused the historical
"GLIBC not found" error on some hosts. EasyAuth removed Argon2 support after **3.4.3**.

If you upgrade from such a version, EasyAuth can no longer verify the old Argon2 hashes, so
affected players cannot log in. To fix an account, an admin resets its password:

```
/auth update <username> <newPassword>
```

The new hash is BCrypt and works normally. (EasyAuth logs a clear error when it encounters a
leftover Argon2 hash.)

There is no automatic Argon2-to-BCrypt conversion, because a hash does not reveal the original
password.
