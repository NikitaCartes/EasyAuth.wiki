# GLIBC problems

## Obsolete since version 3.1.6

The `GLIBC not found` error came from the Argon2 hashing library. Version **3.1.6** changed the
hash algorithm to BCrypt, which needs no `GLIBC`. A current version cannot produce this error.

See [Password hashing](Password-hashing) for the current algorithm, and for the accounts that
still hold an Argon2 hash.

The rest of this page describes the old behavior. Read the rest only for a version older than
3.1.6.

### The cause

A version older than 3.1.6 hashed passwords with `argon2`. The Argon2 library needed `libc6`
(`GLIBC`) on the operating system. Most systems have `libc6` preinstalled.

### The fix on an owned server

Update the system software:

```bash
apt-get update
apt-get upgrade
```

When the update does not help, install the library directly:

```bash
apt-get install libc6
```

### The fix on a hosting service

**Warning: do not move a database between the two hash algorithms.** A database written with
`argon2` makes every stored password wrong after `useBCryptLibrary` becomes `true`, and nobody can
log in. The move fails in both directions.

Version `1.5.0` and newer contained a second hashing library. Set the option `useBCryptLibrary` to
`true` in the experimental part of the config.
