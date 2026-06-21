# Password hashing

EasyAuth never stores plaintext passwords. Passwords are hashed with **BCrypt** before being
written to the [database](Databases). There is nothing to configure — it works out of the box on
every platform and OS.

### Migrating from Argon2 (pre-3.4.3)

Old EasyAuth versions used Argon2, which required `GLIBC` and caused the historical
"GLIBC not found" error on some hosts. Argon2 support was **removed after 3.4.3**.

If you upgrade from such a version, the old Argon2 hashes can no longer be verified — affected
players cannot log in. To fix an account, an admin resets its password:

```
/auth update <username> <newPassword>
```

The new hash is BCrypt and works normally afterwards. (EasyAuth logs a clear error when it
encounters a leftover Argon2 hash.)

There is no automatic Argon2 → BCrypt conversion, because the original passwords can't be
recovered from a hash.
