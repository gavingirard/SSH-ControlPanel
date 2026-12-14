# Build a Project Management Tracker

## What You'll Build

SSH-ControlPanel can support a variety of projects including managing servers, monitoring a home automation project, or in this case tracking work being done with a team. In this tutorial, you'll create a small project management tracker that team members can access through SSH.

Users who are authenticated will be able to add tasks and view current tasks in a table. There will also be a root-only command that clears the current list of tasks. We will implement the following commands:

| Command Name | Command Alias | Purpose | Permissions |
| --- | --- | --- | --- |
| `addtask` | `newtask` | Create a new task in the tracker | All users |
| `tasks` | `listtasks` | List the currently saved tasks in the tracker | All users |
| `cleartasks` | - | Delete all tasks in the tracker | Root only |

Each task will have an ID number, a description, and the username of the user who created it. The tasks will be stored in the control panel's database and will be available even after the control panel is turned off and restarted.

Before starting:

- Complete the [Quick Start](../README.md#quick-start) and make sure you can log in to the control panel
- Be familiar with basic Python syntax and functions
- Stop the server so you can modify it

All of the changes for this tutorial will be in `ControlPanel.py`. After you are done editing, restart the control panel to load your changes and start it, following the quick start guide. Make sure the control panel is run from the root of the project repository.

## 1. Customize the Terminal Title

Start by customizing the title of the terminal for users using your project management tracker. Find the [`TERMINAL_TITLE_BAR`](reference.md#terminal-title-and-messages) configuration setting and update it:

```py
TERMINAL_TITLE_BAR = "Project Management Tracker - [$user]"
```

The control panel will replace [`$user`](reference.md#terminal-title-and-messages) with the username of the person who is currently logged in, and this will be shown in the top bar of the terminal window if supported. 

*The control panel also supports [`$ip`](reference.md#terminal-title-and-messages) for the IP where the user is connecting from, or [`$sid`](reference.md#terminal-title-and-messages) for the session ID that they have within the control panel system.*

When you restart the server and log in, you should see this title at the top of your terminal if it's supported.

## 2. Add Your First Command

Commands are registered within [`main_loop()`](reference.md#command-registration) within the [`SSHControlPanelClient`](reference.md#client-methods) class. Find the section marked *START OF CUSTOM COMMANDS* and add the following code inside of the section (matching the indentation of the current commands):

```py
@command("Add a task", ["addtask", "newtask"])
def _add_task():
	name = self.prompt("\r Please enter a task name: ").strip()
	if not name:
		self.send(" Task name cannot be empty.\r\n")
		return
	self.send(f" Creating a task with the name \"{name}\".\r\n")
```

Note that this command claims to create a task but only echoes the user's task name for testing. We will integrate this with the database later.

The decorator [`@command`](reference.md#command-registration) registers the command with the control panel:

- The first argument is the description of the command.
- The second argument is a list of names that can be used to invoke the command.
- The third (optional) argument says what users can run this command; by default, any user can create a new project task.

The built in function [`self.prompt()`](reference.md#client-methods) shows a question and then returns the answer that the user gave. The command checks that a name was given, and then tells the user that it was saved by sending a message with [`self.send()`](reference.md#client-methods). Note the use of line breaks (`\n`) and carriage returns (`\r`) to shape the output.

Restart the server and enter the `addtask` command. If you typed it in correctly, it should let you enter a name and then echo the name back to you. You will also see that `newtask` runs the same flow.

## 3. Store Tasks in the Database

### Add the Database Table

To store tasks that you create, you'll need to add a new table to the database. Find the [`database_schemas`](reference.md#configuration-settings) configuration setting and add a new `tasks` table:

```py
database_schemas = {
	"users": "CREATE TABLE users (username VARCHAR(255), password VARCHAR(255))",
	"tasks": "CREATE TABLE tasks (id INTEGER PRIMARY KEY, name TEXT NOT NULL, created_by TEXT NOT NULL)"
}
```

The new table contains `id` which will represent the task's internal ID number, `name` which is provided by the command you just made, and `created_by` which is the username of whoever created the task.

When the control panel starts it will look for tables that do not already exist, and create them. Once they are created, they will not be updated; to add new columns or properties you will need to open the database with an external tool to edit it.

### Add the Database Method

Next, you'll need to create the database method to add tasks to the database. Inside of [`SSHPanelDatabase`](reference.md#database-methods-and-decorators), find the section marked *START OF CUSTOM DATABASE FUNCTIONS* and add the following method to add a new task to the database:

```py
@database_access()
def add_task(self, name):
	cursor.execute(
		"INSERT INTO tasks (name, created_by) VALUES (?, ?)",
		(name, self.user)
	)
	return cursor.lastrowid
```

This function inserts the task along with the username of the person who created it into the database. [`@database_access()`](reference.md#database-access) is used to coordinate database access across user sessions and is required for each database method. Database methods should strictly do database operations; do not try to get user input or run complex tasks within these functions as they can slow down the control panel.

When creating custom database functions, familiarity with SQL syntax will be very helpful; there are many online guides that provide an excellent background.

*An important note: Do not ever call a function annotated with [`@database_access()`](reference.md#database-access) from inside of another function annotated with [`@database_access()`](reference.md#database-access). This can put the control panel into a state of deadlock and it will freeze.* 

### Connect the Command to the Database

Finally, connect the database function to the command you made earlier. Replace the earlier `addtask` command with this, which uses [`self.database`](reference.md#database-methods-and-decorators) to call the function we just created:

```py
@command("Add a task", ["addtask", "newtask"])
def _addtask():
	name = self.prompt("\r Please enter a task name: ").strip()
	if not name:
		self.send(" Task name cannot be empty.\r\n")
		return
	new_task_id = self.database.add_task(name)
	self.send(f" Created task #{new_task_id}: \"{name}\".\r\n")
```

Restart the server and add a task using `addtask`, and you should see that it echoes an ID for the task as well as the name that you entered. Tasks are now saved to the database.

## 4. Display Saved Tasks

Now that tasks are saved to the database, we need a way to read them. We will add a command that lets standard users see a list of the tasks that currently exist for the project. First, add a new database method below the first one to fetch all of the tasks:

```py
@database_access()
def get_tasks(self):
	return cursor.execute(
		"SELECT id, name, created_by FROM tasks ORDER BY id"
	).fetchall()
```

Next, beneath the `addtask` command made earlier, register a new command to show a table of tasks to the user:

```py
@command("List saved tasks", ["tasks", "listtasks"])
def _tasks():
	rows = self.database.get_tasks()
	if not rows:
		self.send(" No tasks have been created. Use the 'addtask' command to make some.\n")
		return
	table = get_display_table(["ID", "Task", "Created by"], rows)
	self.send(table + "\n")
```

The command first calls the database function that we just created to get a list of task objects, which is returned as a list of lists. This format is directly compatible with the built-in function [`get_display_table()`](reference.md#general-utility-functions), which takes in the headings along with a list of rows you'd like the table to contain. If `rows` came back empty, it tells the user that no tasks exist. If not, it calls [`get_display_table()`](reference.md#general-utility-functions) using the headings *ID*, *Task*, and *Created by* and sends it to the user with a newline added so it looks nice.

Restart the control panel and run the `tasks` command. If you have tasks saved from the previous section, they will appear in the table. If you run `listtasks` you will see that it will run the exact same flow because it is an alias of `tasks`.

![The addtask command creates a task and tasks displays its ID, name, and creator](assets/4-display-tasks.png)

## 5. Create a Root-Only Command

Anyone who can log in with a valid account can add and view tasks, but we may want to restrict commands that are considered destructive like clearing all tasks. We can mark a command as root only to restrict it to the root admin user. Create a database function to clear all tasks under `get_tasks()`:

```py
@database_access()
def clear_tasks(self):
	cursor.execute("DELETE FROM tasks")
	return cursor.rowcount
```

This function will clear the tasks table and return how many rows were impacted (how many tasks were deleted). Now, use this database function in a new command, being sure to add [`PermissionsLevel.ROOT`](reference.md#constants) to the end of the [`@command(...)`](reference.md#command-registration) decorator:

```py
@command("Delete all tasks", ["cleartasks"], PermissionsLevel.ROOT)
def _clear_tasks():
	try:
		confirmation = self.yes_no_prompt("\r Permanently delete all saved tasks? (y/n): ")
	except Exception:
		self.send(" Please enter 'y' or 'n'.\n")
		return
	if not confirmation:
		self.send(" Operation cancelled.\n")
		return
	deleted_count = self.database.clear_tasks()
	self.send(f" {deleted_count} task(s) deleted.\n")
```

Adding [`PermissionsLevel.ROOT`](reference.md#constants) makes the control panel check who is running the command before it can be executed. Once a root user runs this command, it asks for confirmation using [`yes_no_prompt()`](reference.md#client-methods), checks that the operation was confirmed, and then calls the database function we made to destroy all tasks. After, it tells the user how many tasks were deleted from the table.

## 6. Try the Completed Tracker

You now have built a project management tracker in the control panel that uses a database to persist data, requests and responds to user input, and correctly handles roles and security. Congratulations! Try the following flow to make sure your implementation works:

1. Start the panel and connect to it as the root user. Enter `addtask` and enter a name of a task to add. Use `newtask` and enter another task. Run `tasks` and verify that both of your tasks show in the table, with `root` in the *Created by* column.

   ![The addtask and newtask commands create two tasks that appear in the table](assets/6-completed-1.png)

2. Log in with a non-root account (or create one from the root account using [`adduser`](reference.md#built-in-commands)) and try to run the `cleartasks` command. Verify that permission was denied, and check that `tasks` shows that no changes were made to the list of tasks.

   ![A regular user is denied access to cleartasks and can still view both saved tasks](assets/6-completed-2.png)

3. Run [`logout`](reference.md#built-in-commands) in any open sessions, and then stop the server from the console. Restart the server, log back in as root, and run `tasks`. You should see that all of your tasks are still present and persisted during the restart.

4. Run `cleartasks` as root and enter `n` to cancel the action. You should see that no changes in the list when you run `tasks`. Now, run it again and answer `y`. It should say that two tasks (or however many you created) were deleted, and `tasks` will indicate that there are no items to show.

   ![Root cancels clearing the tasks, then confirms it and sees an empty task list](assets/6-completed-3.png)

## What's next?

- [Final code](assets/project_management_tracker.py): See the complete code/solution from this tutorial.
- [Further customization](customization.md): View full documentation on how to customize the panel further, use advanced features, and implement logic for your specific project.
- [Configuration and API Reference](reference.md): Full reference of configuration settings, provided constants, built-in commands, and functions.

## Troubleshooting / Common Issues

| Issue | Solution |
| --- | --- |
| A command doesn't exist or is unknown | Make sure that the [`@command(...)`](reference.md#command-registration) and your command function are inside of the custom command portion of [`main_loop()`](reference.md#command-registration). |
| A change isn't showing up when I use the panel | Make sure that you restart the panel after you make a change so it can take effect. |
| An error about indentation | Make sure that your code is indented the same way that the code around it is. Check the [solution file](assets/project_management_tracker.py) and make sure your code is indented the same way. |
| The `tasks` table is missing | Ensure that [`database_schemas`](reference.md#configuration-settings) has the command to create `tasks` and restart the server to build the database. |
| Tasks seem to disappear or fail to be created | Check that you are starting the server from the same directory, and make sure that [`DATABASE_LOCATION`](reference.md#configuration-settings) has not changed. |