### Permission

The Basic rule for every command is: 
- `easyauth.commands.<command>.root` - permission for `/command`
- `easyauth.commands.<command>.<subcommand>` - permission only for `/command subcommand`

### Player commands
- `/login <password>`, `/l <password>`
  - `easyauth.commands.login`
  - **Default**: true
- `/logout`
  - `easyauth.commands.logout`
  - **Default**: true
- `/register <password> <password>`, `/reg <password> <password>`
  - `easyauth.commands.register`
  - **Default**: true
- `/account`
    - `easyauth.commands.account.root`
    - **Default**: true
    - `unregister <password>`
      - `easyauth.commands.account.unregister`
      - **Default**: true
    - `changePassword <old password> <new password>`
      - `easyauth.commands.account.changePassword`
      - **Default**: true
    - `online <password> [confirm]`
      - `easyauth.commands.account.online`
      - **Default**: true
- `/claim`
  - `easyauth.commands.claim`
  - **Default**: true
- `/migrate <new nickname> <password>`
  - `easyauth.commands.migrate`
  - **Default**: true

### Admin commands (require op privileges):

- `/auth` - admin command
  - `easyauth.commands.auth.root`
  - **Default**: op-level 3
    - `reload`
        - `easyauth.commands.auth.reload`
        - **Default**: op-level 3
    * `setGlobalPassword <password>`
        - `easyauth.commands.auth.setGlobalPassword`
        - **Default**: op-level 4
    * `setSpawn` `[<dimension id> <x> <y> <z> <yaw> <pitch>]`
        - `easyauth.commands.auth.setSpawn`
        - **Default**: op-level 3
    * `remove <username>`
        - `easyauth.commands.auth.remove`
        - **Default**: op-level 3
    * `update <username> <password>`
        - `easyauth.commands.auth.update`
        - **Default**: op-level 3
    * `register <username> <password>`
        - `easyauth.commands.auth.register`
        - **Default**: op-level 3
    * `list`
        - `easyauth.commands.auth.list`
        - **Default**: op-level 3
    * `getPlayerInfo <username>`
        - `easyauth.commands.auth.getPlayerInfo`
        - **Default**: op-level 3
    * `markAsOffline <username>`
        - `easyauth.commands.auth.markAsOffline`
        - **Default**: op-level 3
    * `markAsOnline <username>`
        - `easyauth.commands.auth.markAsOnline`
        - **Default**: op-level 3
