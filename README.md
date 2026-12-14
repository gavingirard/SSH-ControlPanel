# SSH-ControlPanel

[Quick Start](#quick-start) · [Example](docs/tutorial.md) · [Create your own panel](docs/customization.md) · [Reference](docs/reference.md)

![Project Management Tracker in SSH-ControlPanel showing a task table and the confirmation prompt for clearing tasks](docs/assets/6-completed-3.png)

## What is SSH-ControlPanel?

SSH-ControlPanel is a Python framework for creating custom control panels that can be accessed through a Secure Shell (SSH) terminal. Its goal is to make it easy for you to take a project running locally and open it up for remote management, use, or monitoring supported by the security of SSH. Access can be granted to just you, or to lower level authenticated users of your project through commands with Role-based Access Controls. 

Creating your own control panel for your project assumes basic competency with Python but does not require a low-level understanding of how it works or advanced configuration.

The control panel can operate a huge variety of projects, such as managing servers or monitoring home automation projects. As an example of how to configure the control panel for a project, you can follow along with the [example](docs/tutorial.md) to see how to implement a project management tracker project using the panel.

## Why SSH-ControlPanel?

Use SSH-ControlPanel when you want to have an easy way to connect a specific project to a terminal and make it accessible either locally or anywhere on earth. You could let your team check the status of a service, or perform an operation remotely without needing to build and host a web interface. Users simply log in over SSH and use the commands that you define when you configure the control panel to work with your project.

The framework handles [input](docs/reference.md#client-methods), [commands](docs/reference.md#command-registration), and access control. You decide what each command does, and you connect it to your project. An example of it in action can be found in the [Project Management Tracker](docs/tutorial.md) which demonstrates common patterns used to adapt a project to this framework.

## Features and Capabilities

- Log in to manage/use your project from any terminal that supports SSH.
- Rich, interactive input with [command autocomplete, suggestion previews, and command history](docs/reference.md#client-methods) from earlier in your session.
- Custom commands supporting [aliases and per-command permission restrictions](docs/reference.md#command-registration).
- Individual user accounts with their own roles and permission level (including a default root account).
- [Built-in account creation, deletion, management, and password commands](docs/reference.md#built-in-commands).
- SQLite storage with space for [custom database tables and operations](docs/reference.md#database-methods-and-decorators).
- [Configurable user messages and UI](docs/reference.md#terminal-title-and-messages).
- Dedicated space for [custom initialization code](docs/reference.md#startup-functions) to connect to or initialize the project being managed.

## Quick Start

### 1. Prerequisites

- Have Git and a modern version of Python 3 installed.
- Have the `ssh-keygen` command available to generate a host key for the SSH server.
- Have a modern SSH client and terminal installed.

### 2. Download and Install

Clone the repository and enter the new directory:

```sh
git clone https://github.com/gavingirard/SSH-ControlPanel.git
cd SSH-ControlPanel
```

Create and activate a Python virtual environment (recommended method; you may also use your global environment if desired):

```sh
python3 -m venv .venv
source .venv/bin/activate
```

Install Paramiko, which is an external dependency that lets the control panel host a local SSH server:

```sh
python3 -m pip install paramiko
```

### 3. Generate an SSH Host Key

Generate the host key, which will give the SSH server for your project its identity. This is separate from authentication that you or your users will use and should not ever be shared. Create a new key at [`keys/private.key`](docs/reference.md#runtime-files):

```sh
mkdir keys
ssh-keygen -t rsa -m PEM -f keys/private.key
```

If asked for a passphrase, leave the field empty and skip it; it is not used by the control panel.

*Keep [`keys/private.key`](docs/reference.md#runtime-files) private and **do not share it with anyone**.

### 4. Start the Control Panel

To start the server, run:

```sh
python3 ControlPanel.py
```

On the first startup with default settings:

- The SSH server will run on port `13333` by default. To change this, update [`SSH_PORT`](docs/reference.md#configuration-settings) in `ControlPanel.py`.
- The program will create its database, the database's tables, and log files.
- The program will generate a password for the [`root`](docs/reference.md#constants) account which is the account that has permission to do all actions including creating and modifying other users.

A successful startup will print "Listening for connections from clients" to the terminal. Keep this terminal window/tab open while running the server or the process may be stopped. You can stop the control panel from this console at any time with `Ctrl + C`.

### 5. Log in to the Control Panel

To log in to a new instance of the panel, fetch the automatically generated root credentials:

- Open [`logs/root_passwords.log`](docs/reference.md#runtime-files) on the device hosting the panel.
- Find the latest credentials (the last line of the file; there may be multiple if you've regenerated the credentials or deleted the database) which will be stored as `root:<your-root-password>`.
- This is the control panel's root administrative account; this is *not* root access to your device.
- *Keep [`logs/root_passwords.log`](docs/reference.md#runtime-files) private as it contains privileged credentials which are available in plaintext.*

In a second terminal window, run:

```sh
ssh root@localhost -p 13333
```

If your project server is exposed to the open internet, connect from any device with:

```sh
ssh root@<server-ip> -p 13333
```

You may need to verify the server's host-key fingerprint the first time you connect. Enter the latest root password that was generated and you will be brought to the interactive terminal for the control panel.

### 6. Try the Default Interface

A few commands are provided by default to the root user:

- Clear the terminal by entering [`clear`](docs/reference.md#built-in-commands).
- Add a new user by entering [`adduser`](docs/reference.md#built-in-commands) and following the prompts to create additional accounts.
- Delete an existing user by entering [`removeuser`](docs/reference.md#built-in-commands) and following the prompts.
- Regenerate the root password by entering [`rootpassword`](docs/reference.md#built-in-commands). This does *not* impact the server key, only your control panel account.
- Update the password for an account by entering [`updatepassword`](docs/reference.md#built-in-commands) and following the prompts.

Only [`clear`](docs/reference.md#built-in-commands) and [`logout`](docs/reference.md#built-in-commands) are available to non-privileged users, but standard users can use your custom commands that are not restricted to the root user.

### 7. Stop the Server

- Log out of your current session with [`logout`](docs/reference.md#built-in-commands).
- Return to the original terminal running `ControlPanel.py`.
- Stop the server by pressing `Ctrl + C`.

## What's next?

- [See how to build a sample control panel](docs/tutorial.md): See an example of customizing SSH-ControlPanel to work with a sample project.
- [Customize the control panel](docs/customization.md): Documentation on how to add your own commands, database operations, and startup code to support your project.
- [Configuration and API Reference](docs/reference.md): Full reference of configuration settings, provided constants, built-in commands, and functions.