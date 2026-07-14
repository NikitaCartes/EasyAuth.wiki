## Two-factor authentication (2FA)

EasyAuth can protect accounts with a second factor on top of the password: a
time-based one-time code (TOTP, [RFC 6238](https://datatracker.ietf.org/doc/html/rfc6238))
from any standard authenticator app — Google Authenticator, Aegis, FreeOTP, 1Password, etc.

When 2FA is enabled for an account, logging in requires **both** the password and a
current 6-digit code.

The feature is controlled server-wide by `enable-otp` in [`main.conf`](Config)
(default `true`). Turning it off hides the setup commands/buttons; accounts that
already have 2FA can still log in and disable it.

### Setting it up (player)

1. Run `/account otp enable`. EasyAuth generates a secret and shows a
   **setup link** (`otpauth://…`) and the **secret**, both click-to-copy.
2. Add it to your authenticator app — paste the setup link, or enter the secret
   by hand (choose "time-based"). On Minecraft 1.21.6+ the [account window](Dialogs)
   has an **Enable 2FA** button that shows the same link and secret.
3. Confirm with `/account otp enable <code>` using the 6-digit code the app shows.
   Until you confirm, 2FA is not active.

### Logging in

* **Chat:** `/login <password> <code>`. If you omit the code, EasyAuth tells you it
  is required.
* **Window (1.21.6+):** the login window automatically shows a second field for the
  code when your account has 2FA.
* **[Client companion](EasyAuth-Client):** store the TOTP secret in the server entry and the
  code is computed and filled automatically on auto-login.

### Turning it off

Run `/account otp disable <code>` (a current code is required), or use the
**Disable 2FA** button in the account window. `/account otp` shows your current status.

### Admin reset

If a player loses their authenticator device, an admin can clear their 2FA so they
can log in with just their password again:

```
/auth resetOtp <username>
```

### Commands & permissions

| Command                      | Node                                | Default  |
|------------------------------|-------------------------------------|----------|
| `/account otp`               | `easyauth.commands.account.otp`     | everyone |
| `/auth resetOtp <username>`  | `easyauth.commands.auth.resetOtp`   | op 3     |

See [Permissions](Permissions) for the full list.
