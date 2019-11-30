Welcome to the SimpleAuth wiki!

Commands:

* /login <pass> - logins the user
* /register <pass> <pass> - registers the user
* /unregister <pass> - deletes user's account
* /changepw <old pass> <new pass> - changes user's password

Admin commands (require op privilegies):
* /auth
*   ->remove - removes user's account from database
*   ->update - updates user's password
*     ->byUsername - change the data by username
*     ->byUuid change player data by uuid