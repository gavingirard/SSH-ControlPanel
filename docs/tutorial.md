# Build a Project Management Tracker

## What You'll Build

SSH-ControlPanel can support a variety of projects including managing servers, monitoring a home automation project, or in this case tracking work being done with a team. In this tutorial, you'll create a small project management tracker that team members can access using SSH using the control panel framework.

Users who are authenticated will be able to add tasks and view current tasks in a table. There will also be a root-only command that clears the current list of tasks. We will implement the following commands:

| Command Name | Command Alias | Purpose | Permissions |
| --- | --- | --- | --- |
| `addtask` | `newtask` | Create a new task in the tracker | All users |
| `tasks` | `listtasks` | List the currently saved tasks in the tracker | All users |
| `cleartasks` | - | Delete all tasks in the tracker | Root only |

Tasks will have an ID number, a description, and the username of the user who created it. The tasks will be stored in the control panel's database and will be available even after the control panel is turned off and restarted.

Before starting, make sure you have already:

- Completed the [quick start guide](/README.md#quick-start) and can log in to the control panel
- Have familiarity with basic Python syntax and functions
- Stopped the server so you can modify it

All of the changes for this tutorial will be in `ControlPanel.py`. After you are done editing, restart the control panel to load your changes and start it, following the quick start guide. Make sure the control panel is run from the root of the project repository.

## 1. Customize the Terminal Title

Start by customizing the title of the terminal for users using your project management tracker. Find the `TERMINAL_TITLE_BAR` configuration setting and update it:

```py
TERMINAL_TITLE_BAR = "Project Management Tracker - [$user]"
```

The control panel will replace `$user` with the username of the person who is currently logged in, and this will be shown in the top bar of the terminal window if supported. 

*The control panel also supports `$ip` for the IP where the user is connecting from, or `$sid` for the session ID that they have within the control panel system.*

When you restart the server and log in, you should see this title at the top of your terminal if it's supported.

## 2. Add Your First Command

Commands are registered within `main_loop()` within the `SSHControlPanelClient` class. Find the section marked *START OF CUSTOM COMMANDS* and add the following code inside of the section (matching the indentation of the current commands):

```py
@command("Add a task", ["addtask", "newtask"])
def _addtask():
    name = self.prompt("\r Please enter a task name: ").strip()
    if not name:
        self.send(" Task name cannot be empty.\r\n")
        return
    self.send(f" Creating a task with the name \"{name}\".\r\n")
```

The decorator `@command` registers the command with the control panel:

- The first argument is the description of the command.
- The second argument is a list of names that can be used to invoke the command.
- The third (optional) argument says what users can run this command; by default, any user can create a new project task.

The built in function `self.prompt()` shows a question and then returns the answer that the user gave. The command checks that a name was given, and then tells the user that it was saved by sending a message with `self.send()`. Note the use of line breaks (`\n`) and carriage returns (`\r`) to shape the output.

Restart the server and enter the `addtask` command. If you typed it in correctly, it should let you enter a name and then echo the name back to you. You will also see that `newtask` runs the same flow.

## 3. Store Tasks in the Database

### Add the Database Table

To store tasks that you create, you'll need to add a new table to the database. Find the `database_schemas` configuration setting and change add a new *tasks* table:

```py
database_schemas = {
    "users": "CREATE TABLE users (username VARCHAR(255), password VARCHAR(255))",
    "tasks": "CREATE TABLE tasks (id INTEGER PRIMARY KEY, name TEXT NOT NULL, created_by TEXT NOT NULL)"
}
```

The new table contains `id` which will represent the task's internal ID number, `name` which is provided by the command you just made, and `created_by` which is the username of whoever created the task.

When the control panel starts it will look for tables that do not already exist, and create them. Once they are created, they will not be updated; to add new columns or properties you will need to open the database with an external tool to edit it.

### Add the Database Method

Next, you'll need to create the database method to add tasks to the database. Inside of `SSHPanelDatabase`, find the section marked *START OF CUSTOM DATABASE FUNCTIONS* and add the following method to add a new task to the database:

```py
@database_access()
def add_task(self, name):
    cursor.execute(
        "INSERT INTO tasks (name, created_by) VALUES (?, ?)",
        (name, self.user)
    )
    return cursor.lastrowid
```

This function inserts the task along with the username of the person who created it into the database. `@database_access()` is used to coordinate synchronization between different users to simultaneously access the database and is required for each database method. Database methods should strictly do database operations; do not try to get user input or run complex tasks within these functions as they can slow down the control panel.

When creating custom database functions, familiarity with SQL syntax will be very helpful; there are many online guides that provide an excellent background.

*An important note: Do not ever call a function annotated with `@database_access()` from inside of another function annotated with `@database_access()`. This can put the control panel into a state of deadlock and it will freeze.*

### Connect the Command to the Database

Finally, connect the database function to the command you made earlier. Replace the earlier `addtask` command with this, which uses `self.database` to call the function we just created:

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

[Command to use this function along with the built in show table function]

## 5. Create a Root-Only Command

[Add a root only command that will execute "DELETE FROM tasks"]

## 6. Try the Completed Tracker

[Walkthrough of all features]

[Troubleshooting or issues that may come up (forgot @command, indentation error, etc.)]

[Takeaways and link to configuration docs page to learn even more]