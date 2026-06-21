# GLIBC problems
## Outdated since 3.1.7

This page is obsolete. The `GLIBC not found` error came from the old Argon2 hashing library,
which was removed after **3.4.3**. EasyAuth now uses BCrypt, which has no GLIBC requirement.

See [Password hashing](Password-hashing) for current information and how to migrate old Argon2
accounts.

You do not need to read this page unless you got the `GLIBC not found` error.

### What is the problem?
Mod hashes passwords to store them securely in a database.
To do that, it uses a password hashing library.
The recommended hashing algorithm is `argon2` which requires `libc6` (`GLIBC`) to be installed on OS.
This is usually preinstalled on most systems.

If you own the server, try updating its software.
```bash
apt-get update
apt-get upgrade
```

If that does not help, try running
```bash
apt-get install libc6
```

That should take care of the problem.

## But I am using a hosting service! (or above does not help)
For such cases, mod also provides a different hashing library (EasyAuth `1.5.0` or higher).


Set the option `useBCryptLibrary` to `true` in EasyAuth's experimental part of the config.


And that is it.
If you have database files from previous server (which **was not** using the `useBCryptLibrary` option),
be warned that no **one will be able to log in**
(since now you're using a different hashing method, which means that all passwords will be "wrong").
With other words, you cannot transfer a database with `Argon2` passwords to `BCrypt` passwords and vice versa.
