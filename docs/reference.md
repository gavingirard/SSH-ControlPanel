# Configuration and API Reference

Use this page to view detailed information on settings, commands, and functions in [`ControlPanel.py`](../ControlPanel.py). To see an example of how to use these features, follow the [tutorial](tutorial.md). For a breakdown on how to modify the panel and adapt it to your project, view the [customization guide](customization.md).

## Table of Contents

- [Configuration Settings](#configuration-settings)
- [Built-in Commands](#built-in-commands)
- [Constants](#constants)
- [Command Registration](#command-registration)
- [General Utility Functions](#general-utility-functions)
- [Client Methods](#client-methods)
- [Database Methods and Decorators](#database-methods-and-decorators)
- [Startup and Runtime Files](#startup-and-runtime-files)

## Configuration Settings

Configuration settings are at the top of the python file, and the panel needs to be restarted to apply changes. Any paths entered should be from the main directory of the program (where you run the control panel from). See [Configure the Server and Interface](customization.md#configure-the-server-and-interface) for examples of how to configure these.

| Setting | Default | Behavior |
| --- | --- | --- |
| `SSH_PORT` | `13333` | Listening port for the control panel. On non-windows devices, the control panel will terminate other processes running on this port during startup. |
| `MAX_CONNECTIONS` | `50` | Maximum connections that can be listened for at once. |
| `PUBLIC_SSH_BANNER` | `"SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.1"` | Internal SSH banner that is advertised by Paramiko which describes the capabilities of the server. It's not recommended to change this without good reason. |
| `DEBUG_RAISE_ERRORS` | `False` | Set to `True` to help debug errors normally suppressed by certain input, output, and client thread paths. Unexplained issues or errors may benefit from enabling this. It's not recommended to use this in a final deployment of a panel. |
| `DATABASE_LOCATION` | `"database/Data.db"` | Path to the SQLite file for the panel's database. The panel creates the default `database` folder if it doesn't exist on startup, then opens the file. If the file is missing, it is created by SQLite. If you choose to use a folder other than `database`, you will need to add it to `needed_folders` below. |
| `database_schemas` | Standard `users` table with `username VARCHAR(255)` and `password VARCHAR(255)` | Standard creation statements for SQL. Any tables not present during startup are created, and ones that already exist are left untouched. Adding columns to existing tables requires dropping the table, regenerating the database, or manually updating it using an SQLite editing software. |
| `needed_folders` | `[]` | Folders that the control panel should create during startup. The program creates `database`, `logs`, and `keys` by default. Additional folders for your project can be created by placing their name in this list. If you are creating nested folders, you will need to create the parent first and then create the subfolders. Folders are created in the order that they come in this list. |

### Terminal Title and Messages

| Setting | Behavior |
| --- | --- |
| `TERMINAL_TITLE_BAR` | Default value is `"Project Name >> [$user] - Connected from [$ip] - Session ID [$sid]"`. This title is sent so that it changes the title at the top of the window or tab. The panel replaces `$user` with the username, `$ip` with the IP address and source port where the user is connected from, and `$sid` with the internal session ID. |
| `LOGIN_FAILED` | Message for incorrect credentials during login. |
| `COMMAND_UNKNOWN` | Message for when a command was not found with that name. The control panel replaces `$command` with the command that was not found. |
| `COMMAND_PROHIBITED` | Message for when a user is not allowed to run a command. The control panel replaces `$command` with the command that was prohibited. |
| `COMMAND_FAILED` | Message for when a command failed to run and threw an exception.  |
| `FATAL_ERROR` | Message for when something internal goes wrong and the session is abruptly terminated. |

## Constants

The panel comes with the following enums and constants used throughout:

| Name | Meaning |
| --- | --- |
| `PermissionsLevel` | `PermissionsLevel.NORMAL` (`0`) is the standard access level for all accounts. `PermissionsLevel.ROOT` (`1`) is assigned to the account named `root`. For advanced applications, these constants could be extended to allow more permissions levels by adding new values to the class. |
| `CommandReturnAction` | `CommandReturnAction.BREAK` (`0`) ends the command loop and logs a user out. Using a standard return statement in a command will simply end the execution of that command; returning this is the only way to exit the session gracefully.
| `LogType` | `LogType.INFO`, `LogType.WARNING`, and `LogType.ERROR` correspond to traditional log severities and will show as different colors when used by [`log()`](#general-utility-functions). |
| `ENCODING` | `ENCODING` is set to `"UTF-8"` by default and should only be changed if you encounter unsupported characters or terminal clients. |

## Built-in Commands

The control panel comes with the following commands ready to use:

| Command | Aliases | Access | Behavior |
| --- | --- | --- | --- |
| `clear` | `cls`, `c` | All authenticated users | Calls [`clear_terminal()`](#client-methods). |
| `adduser` | `useradd`, `newuser` | Root | Asks for a username and password and creates a new non-root account. |
| `removeuser` | `userremove`, `remove`, `deluser` | Root | Deletes an account given their username. Cannot be used to delete root. |
| `rootpassword` | `rootpass`, `rootregen` | Root | Rotates the password for the root user after confirmation, records the new password in the [root password log](#runtime-files), and logs the root user out. |
| `updatepassword` | `userpassword` | Root | Updates the password for a user if the passwords given match. Use `rootpassword` for the root account instead of this command. |
| `logout` | `exit`, `disconnect`, `dc` | All authenticated users | Ends the user's current session and logs them out. |

## Command Registration

Use `@command(description, names, permissions_level)` to create a function in the custom commands section of `SSHControlPanelClient.main_loop()`. The panel builds a command registry for each session out of each use of `@command()`.

- `description` describes what the command does.
- `names` is a list of one or more fully lowercase names. Each name in the list will run the command the same way, and the optional permissions argument applies to all aliases in this list.
- `permissions_level` is an optional argument and defaults to `PermissionsLevel.NORMAL`, which lets any authenticated user run the command. Use `PermissionsLevel.ROOT` here to make a command root only.

For example, the built-in `clear` command has three names and does not have a permissions level, leaving it available to all users.

```py
@command("Clear the terminal window", ["clear", "cls", "c"])
def _clear():
	self.clear_terminal()
```

When a command is submitted to the program, the first word is made lowercase and looked up in the registry. If the user is allowed to run it, it is executed without any arguments. Input should be collected using [`prompt()`](#client-methods) or similar functions. To end the session, return [`CommandReturnAction.BREAK`](#constants), or let the function finish (or just use a plain return statement) and the panel will return to the command line for the user to enter a new command.

## General Utility Functions

| Signature | Behavior |
| --- | --- |
| `log(message, user, ip, type)` | Write a message to the console where the panel is being run. Only the message is required; all other arguments are optional. If user and IP are available (within the `main_loop()`) then include those values for extra context; they default to `None`. `type` defaults to [`LogType.INFO`](#constants). Returns `None`. |
| `log_to_file(text, path)` | Adds a log item to a file in the `logs/` folder. Provide either the name of a log file or a path within that directory; subfolders must be created first. Returns `None` |
| `create_password_hash(password)` | Generate a SHA-512 hash of a string to use for storing passwords. This is used by the [account methods](#existing-database-methods) for handling login passwords. |
| `get_display_table(headings, data)` | Create a pretty display table with ANSI boxes. The headings should be a list of strings for the title of each column, and the data should be a list of rows. The rows can be tuples or lists, and they must match the size of the headings. |
| `format_to_string(item)` | Turns a value into a table compatible string, where `None` becomes `N/A` and all other items are delegated to `str(item)`. |
| `format_seconds_to_time(time_int)` | Formats an integer number of seconds into a consistent time format for the application like `1d 2h 3m 4s`. Intended to be used for durations. |
| `ctime()` | Create a current unix timestamp in seconds. |
| `format_time(time_int)` | Format a unix timestamp in seconds using the server's local date and time settings. Places brackets around the result. Use `format_time_no_brackets()` to get just the formatted result. |
| `format_time_no_brackets(time_int)` | Same behavior as `format_time()`, using the format `%I:%M:%S %p - %m/%d/%Y`, but without brackets or spaces. |

## Client Methods

The following methods are available to use within commands and within the `SSHControlPanelClient`, where `self` represents the client for the person who is running the command. The client exposes the following methods:

| Signature | Behavior |
| --- | --- |
| `prompt(prompt_text, auto_complete_options)` | Shows the user a prompt with the text given, and returns the string they entered. A list of strings passed to the optional `auto_complete_options` argument is shown as suggestions but no validation is done that the user's response matches these strings. For yes/no inputs use `yes_no_prompt()`. |
| `yes_no_prompt(prompt_text)` | Shows the user a prompt to enter yes or no. Returns `True` for `y` and `yes`, returns `False` for `n` or `no`. Uppercase answers are accepted. Anything other than those answers, including a missing response, raises an exception. |
| `send(message)` | Send text to the user's terminal. Use `\n` for a new line. This method already adds a carriage return of `\r`. Returns `None` on success, closes the connection if the send fails (client disconnected), or shows the underlying error if [`DEBUG_RAISE_ERRORS`](#configuration-settings) is on. |
| `clear_terminal()` | Resets and clears the user's terminal. |
| `get_input(scroll_history, auto_complete_options, return_updated_history, empty_response_allowed)` | Reads a line of input and updates the history that was passed in. `scroll_history` and `autocomplete_options` are required, the other arguments are optional and default to `False`. It is not recommended to call this function manually. |

The client also handles the SSH connection, starting the session, login and authentication, and closing the session. The username and password a user uses for their SSH command are checked against the SQLite database before the user is allowed to enter the command loop where the commands live. To log a user out during a command within the client, return [`CommandReturnAction.BREAK`](#constants). If you need to close a connection, there are two options:

| Signature | Behavior |
| --- | --- |
| `abort_connection()` | Gracefully end the current session and remove them from the list of active connections. This should be used for authenticated sessions that are being shut down. |
| `kill_connection()` | Immediately terminate the SSH connection to the client with no cleanup. This is for unauthenticated sessions that have not been registered. |

## Database Methods and Decorators

`SSHPanelDatabase` is created during authentication and is given the username of the person logging in, stored within it as `self.user`. The database is accessible in all commands using `self.database`, which calls that authenticated user's specific database instance. 

### Database Access

Despite each user having their own `SSHPanelDatabase` object, the control panel only maintains one connection to the local database at [`DATABASE_LOCATION`](#configuration-settings). Because of this, there is a global lock on database operations so that only one user at a time can modify the database, acquired by adding [`database_access()`](#database-access) above the database function. Use this decorator for all database entry points. Do not put any computation or complex logic inside of the database functions. Since only one database function can run at a time for the entire control panel, it's imperative that these run quickly so they can release their lock to the next caller. 

If you would like to create helper functions like the already written `__user_exists()`, they must be written in this format so that they are not accessible to outside callers, and they must not have the [`database_access()`](#database-access) decorator. If a function tagged with [`database_access()`](#database-access) calls another function that is also tagged with [`database_access()`](#database-access), the control panel can enter a state of deadlock and can crash.

See [Customize the Database](customization.md#customize-the-database) for an example of how to use it.

### Existing Database Methods

The following methods are available on `SSHPanelDatabase`, all using [`database_access()`](#database-access) except `log_login()` which only writes to a file:

| Signature | Behavior |
| --- | --- |
| `check_login_credentials(username, password)` | Looks up the given username and verifies that the hash of the given password matches the one on record. Returns `True` if the login is valid, else `False`. |
| `regenerate_root_password()` | Creates a replacement root password and writes it to the [root password log](#runtime-files). |
| `set_user_password(username, password)` | Update the password hash stored for a given username, for a user that exists. |
| `add_new_user(username, password)` | Create a new user with the given username and password. Does not check for uniqueness before creating the user. |
| `remove_user(username)` | Removes the login record with the given username, deleting the user's account. |
| `user_exists(username)` | Returns `True` if the user exists, else returns `False`. Calls the private `__user_exists(username)` which is an internal database function only that can not be called externally. |
| `log_login(username, ip, port)` | Adds to the log file that the given IP and port attempted to log in with the given username. |

These functions do not check permissions before performing actions, ask the user for input, or have safeguards for destructive actions. Those things need to be taken care of by your commands to ensure that users are not able to do things they shouldn't be allowed to do. Remember that database functions should be kept very minimal and only perform the SQL action without additional logic or computation.

## Startup and Runtime Files

### Startup Functions

| Function | Behavior |
| --- | --- |
| `main()` | Runs `check_and_create_files()`, loads the host key for the SSH server to use, and runs your custom startup code. Then, it begins listening for incoming connections and the server is running. |
| `check_and_create_files()` | Goes through the list of folders you request, plus the ones the control panel needs to operate, and creates any that are missing. It also populates the database with tables that have not previously been created from the list of requested tables. When the `users` table is created, it will also bootstrap the root account. |

### Runtime Files

| Path | Purpose |
| --- | --- |
| `database/Data.db` | The default [SQLite file](#configuration-settings) used by the control panel to persist data. |
| `keys/private.key` | The private RSA key that the SSH server uses to identify itself. Generate it as shown in the [Quick Start](../README.md#3-generate-an-ssh-host-key). Do not share this file with anyone. |
| `logs/root_passwords.log` | Log file that contains generated root passwords. Do not share this file with anyone. |
| `logs/logins.log` | Log file with a record of login events and if they were successful or not. |
| `logs/commands.log` | Log file with a copy of the commands that users submit. May contain credentials or secrets. |