# GLIBC problems
## Outdated since 3.1.7

This page is obsolete. The `GLIBC not found` error came from the old Argon2 hashing library,
which EasyAuth removed after **3.4.3**. EasyAuth now uses BCrypt, which has no GLIBC requirement.

See [Password hashing](Password-hashing) for current information and how to migrate old Argon2
accounts.

Read this page only if you got the `GLIBC not found` error.

### What is the problem?
The mod hashes passwords before storing them in a database, using a password-hashing library.
The recommended algorithm is `argon2`, which needs `libc6` (`GLIBC`) on the OS. Most systems
have it preinstalled.

If you own the server, try updating its software.
```bash
apt-get update
apt-get upgrade
```

If that does not help, try running
```bash
apt-get install libc6
```

That usually fixes it.

## But I am using a hosting service! (or above does not help)
For those cases the mod provides another hashing library (EasyAuth `1.5.0` or higher).


Set the option `useBCryptLibrary` to `true` in the experimental part of EasyAuth's config.


If you bring database files from a previous server that did **not** use the `useBCryptLibrary`
option, **nobody will be able to log in**: the new hashing method makes every stored password
"wrong". You cannot move a database between `Argon2` and `BCrypt` password hashing in either
direction.
