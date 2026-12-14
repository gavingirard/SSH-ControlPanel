# Customize the Control Panel

This page shows the various places where you can modify the control panel for your own project. The [Project Management Tracker](tutorial.md) takes you through one example of implementing a project from start to finish. For an overview of all provided constants, settings, or functions, please see the [reference](reference.md).

## Table of Contents

- [Where Custom Code Belongs](#where-custom-code-belongs)
- [Configure the Server and Interface](#configure-the-server-and-interface)
- [Define Commands, Aliases, and Permissions](#define-commands-aliases-and-permissions)
- [Collect User Input and Display Output](#collect-user-input-and-display-output)
- [Customize the Database](#customize-the-database)
- [Add Initialization Code](#add-initialization-code)

## Where Custom Code Belongs

Look for these markers inside of [`ControlPanel.py`](../ControlPanel.py), which indicate where modifications should be made:

| Section marker | What goes there |
| --- | --- |
| `START OF CONFIGURATION` | The panel's [settings](reference.md#configuration-settings) to configure the way it behaves |
| `START OF CUSTOM FUNCTIONS AND VARIABLES` | Shared functions and variables relating to your application that you'd like to use |
| `START OF CUSTOM DATABASE FUNCTIONS` | Functions to read from and write to the database in [`SSHPanelDatabase`](reference.md#database-methods-and-decorators) |
| `START OF CUSTOM COMMANDS` | Commands that you would like to be available to the user inside of [`main_loop()`](reference.md#command-registration) |
| `START OF CUSTOM INITIALIZATION CODE` | Initialization and startup code to run in [`main()`](reference.md#startup-functions) before users start connecting |

## Configure the Server and Interface

To change the port users connect with, update [`SSH_PORT`](reference.md#configuration-settings). The title displayed in supported terminals can be changed with [`TERMINAL_TITLE_BAR`](reference.md#terminal-title-and-messages), which includes placeholders for values such as the username and session ID. You can also change the message that shows up for [`COMMAND_UNKNOWN`](reference.md#terminal-title-and-messages) or [`COMMAND_PROHIBITED`](reference.md#terminal-title-and-messages).

You can add folder names to [`needed_folders`](reference.md#configuration-settings) and the panel will create them for you during startup. Updating [`DATABASE_LOCATION`](reference.md#configuration-settings) will cause the panel to use the file at that location and leave the old file in place without modifying it.

## Define Commands, Aliases, and Permissions

To create a command for your users, use [`@command`](reference.md#command-registration) in the custom commands section. Include a list of aliases or names you'd like the command to be called by, and keep the names lowercase. Double check that you are not unintentionally overwriting [built-in commands](reference.md#built-in-commands).

An optional third argument sets the permissions that can be used to run the command, and takes in a [`PermissionsLevel`](reference.md#constants). Use `PermissionsLevel.ROOT` when only root should be able to run the command. Below are some examples:


```py
@command("Show the project name", ["projectinfo"])
def _projectinfo():
	self.send(" Here is my project name, running v1.1.1\n")

@command("Show the database path", ["admininfo"], PermissionsLevel.ROOT)
def _admininfo():
	self.send(f" Database: {DATABASE_LOCATION}\n")
```

Commands take in a short description meant for organization. If you were to add a help menu to your application, it could programmatically organize these strings along with the names. At the moment, these strings are not used. These command functions are called from inside [`main_loop()`](reference.md#command-registration) without any arguments. If you want a command to log the user out, return [`CommandReturnAction.BREAK`](reference.md#constants). Otherwise you can just let the command finish or place a return statement in the middle to stop execution.

### Adding external application code

Below is an example of adding external application code, where we will rely on something outside of this file. This could be an API call or a connection of some kind, but in this case we will interact with a file. Say you'd like to read a message that a local tool puts inside of `data/status.txt`. To add a command that will let an external SSH user read the contents of this file, first add a function in the *CUSTOM FUNCTIONS AND VARIABLES* section:

```py
def read_status():
	try:
		with open("data/status.txt", encoding=ENCODING) as status_file:
			status = status_file.read().strip()
	except FileNotFoundError:
		return "No status has been published."
	return status or "The status file is empty."
```

Now, make a command that calls this application connector:

```py
@command("Show project status", ["status", "projectstatus"])
def _status():
	self.send(f" Project status: {read_status()}\n")
```

This is the model that should be used for fetching information from your project to display to SSH users, or the model to write data that your application will read and respond to. Always ensure that you are careful when opening up control of applications to external users, and make sure you trust everyone who has a login to the control panel. Simply add a function that does a task or pulls a piece of information, and then create a command for it.

## Collect User Input and Display Output

There are a number of available methods to take input and display output. For more information on usage and how to call them, follow their links to the documentation:

| Method | Usage |
| --- | --- |
| [`prompt()`](reference.md#client-methods) | Shows a question and then returns what the user typed. |
| [`yes_no_prompt()`](reference.md#client-methods) | Shows a question and then asks the user to either input y/yes or n/no. |
| [`send()`](reference.md#client-methods) | Sends a message to the user's terminal. |

Here is an example of these functions in action:

```py
@command("Greet a user", ["greet", "hello"])
def _greet():
	name = self.prompt("\r Your name: ").strip()
	if not name:
		self.send(" Please enter a name.\n")
		return
	self.send(f" Hello, {name}!\n")
```

## Customize the Database

While you are welcome to create your own database to handle application storage, you may find it helpful to extend the control panel's existing database as it will let you reference users in the database and keep everything in one place. New tables go in [`database_schemas`](reference.md#configuration-settings), where they are created automatically. The startup code only makes tables that aren't there yet. If you need to modify a table, for example by adding a column, you will need to do a migration or open the database with an SQLite viewing application.

Use the [`@database_access()`](reference.md#database-access) decorator above your database methods to acquire the read/write lock and get the cursor. For example:

```py
@database_access()
def get_events(self):
	return cursor.execute(
		"SELECT id, type, status FROM events WHERE user = ? ORDER BY id",
		(self.user,),
	).fetchall()
```

A function that has this [`@database_access()`](reference.md#database-access) decorator will hold on to the lock until it is completely done executing, where it will be released for the next database function to use. Avoid asking for input, reading files, performing network requests, or any complex operations that take time to run, as this can slow things down for other users. Please see [Database Access](reference.md#database-access) for more information on the decorator as well as a warning about how to avoid a state of deadlock in your application that can happen if you call a database access function from inside of another one.

## Add Initialization Code

If your project needs to connect to a server or initialize a module, a good place to do that is inside of [`main()`](reference.md#startup-functions) before the server begins accepting connections. This is a good place to load settings, read data from files, or generally start up your project. Try to avoid putting complex startup code in the *CUSTOM FUNCTIONS AND VARIABLES* section; it's better practice for it to go in *CUSTOM INITIALIZATION CODE*.