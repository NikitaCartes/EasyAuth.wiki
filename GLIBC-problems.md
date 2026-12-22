You don't need to read this page unless you got the `GLIBC not found` error.

### What's the problem?
The mod hashes passwords to store them securely in a database. To do that, it uses a password hashing library. The recommended hashing algorithm is `argon2` which needs `libc6` (`GLIBC`) in the operating system. Most systems already have this library.

If you own the server, try updating its software.
```bash
apt-get update
apt-get upgrade
```

If that doesn't help, try running
```bash
apt-get install libc6
```

That should take care of the problem.

## But I'm using a hosting service! (or the steps above do not help)
For such cases, the mod also provides a different hashing library (EasyAuth `1.5.0` or higher).


Set the option `useBCryptLibrary` to `true` in the experimental part of the EasyAuth config.


And that's it. If there are database files from a previous server that **did not** use the `useBCryptLibrary` option, be warned that **no one will be able to log in**. The hashing method is different, so all passwords will be "wrong".
In other words, a database with `Argon2` passwords cannot be transferred to `BCrypt` passwords, and vice versa.
