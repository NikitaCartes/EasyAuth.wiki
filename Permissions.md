###Permission

Basic rule for every command is: 
- `easyauth.commands.<command>` - permission only for `/command`
- `easyauth.commands.<command>.root` - permission for every subcommand in `/command <subcommand>`
- `easyauth.commands.<command>.<subcommand>` - permission only for `/command subcommand`

* `/login <password>`, `/l <password>`
  - `easyauth.commands.login`
  - **Default**: true
  <br>
  <br>
* `/logout`
  - `easyauth.commands.logout`
  - **Default**: true
    <br>
    <br>
* `/register <password> <password>`
  - `easyauth.commands.register`
  - **Default**: true
  <br>
  <br>
* `/account`
    - `easyauth.commands.account.root`
    - **Default**: true
    <br>
    <br>
    * `unregister <password>`
      - `easyauth.commands.account.unregister`
      - **Default**: true
      <br>
      <br>
    * `changePassword <old password> <new password>`
      - `easyauth.commands.account.changePassword`
      - **Default**: true

###Admin commands (require op privileges):

* `/auth` - admin command
  - `easyauth.commands.auth.root`
  - **Default**: op-level 4
  <br>
  <br>
    * `reload`
        - `easyauth.commands.auth.reload`
        - **Default**: op-level 4
      <br>
      <br>
    * `setGlobalPassword <password>`
        - `easyauth.commands.auth.setGlobalPassword`
        - **Default**: op-level 4
      <br>
      <br>
    * `setSpawn` `[<dimension id> <x> <y> <z>]`
        - `easyauth.commands.auth.setSpawn`
        - **Default**: op-level 4
      <br>
      <br>
    * `remove <uuid>`
        - `easyauth.commands.auth.remove`
        - **Default**: op-level 4
      <br>
      <br>
    * `update <uuid> <password>`
        - `easyauth.commands.auth.update`
        - **Default**: op-level 4
      <br>
      <br>
    * `register <uuid> <password>`
        - `easyauth.commands.auth.register`
        - **Default**: op-level 4
      <br>
      <br>
    * `uuid <player>`
        - `easyauth.commands.auth.uuid`
        - **Default**: op-level 4
      <br>
      <br>
    * `list`
        - `easyauth.commands.auth.list`
        - **Default**: op-level 4
