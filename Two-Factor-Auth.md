# Two-factor authentication (2FA)

EasyAuth can protect an account with a second factor besides the password. The second factor is a
time-based one-time code (TOTP, [RFC 6238](https://datatracker.ietf.org/doc/html/rfc6238)) from a
standard authenticator app, such as Google Authenticator, Aegis, FreeOTP or 1Password.

When an account has 2FA, a login needs **both** the password and a current 6-digit code.

`enable-otp` in [`main.conf`](Config) controls the feature for the whole server, and the default
is `true`. `false` hides the setup commands and the setup buttons. An account that already has 2FA
can still log in and disable 2FA.

### Setting up 2FA (player)

1. Run `/account otp enable`. EasyAuth generates a secret and shows a **setup link**
   (`otpauth://…`) and the **secret**. Both are click-to-copy.
2. Add the secret to an authenticator app. Paste the setup link, or type the secret by hand and
   select "time-based". On Minecraft 1.21.6 and newer, the [account window](Dialogs) has an
   **Enable 2FA** button with the same link and secret.
3. Confirm with `/account otp enable <code>`, where `<code>` is the 6-digit code from the app.
   2FA stays inactive until the confirmation.

### Logging in

* **Chat:** `/login <password> <code>`. Without the code, EasyAuth answers that the code is
  required
* **Window (1.21.6 and newer):** the login window shows a second field for the code when the
  account has 2FA
* **[Client companion](EasyAuth-Client):** the TOTP secret in the server entry lets the client
  compute the code and send it on auto-login

### Disabling 2FA

Run `/account otp disable <code>` with a current code, or press the **Disable 2FA** button in the
account window. `/account otp` shows the current status.

### Admin reset

When a player loses the authenticator device, an admin clears the 2FA of that account. The player
can then log in with the password alone:

```
/auth resetOtp <username>
```

### Commands and permissions

| Command                     | Node                              | Default  |
|-----------------------------|-----------------------------------|----------|
| `/account otp`              | `easyauth.commands.account.otp`   | everyone |
| `/auth resetOtp <username>` | `easyauth.commands.auth.resetOtp` | op 3     |

See [Permissions](Permissions) for the full list.
