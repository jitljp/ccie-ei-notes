# Linux Fundamentals

Linux is widely used in network automation, network management, and software development.

Many network automation tools are designed to operate in a Linux environment. Linux also provides numerous command-line utilities for managing files, processing data, executing scripts, and troubleshooting network connectivity.

Two Linux environments are particularly relevant to CCIE Enterprise Infrastructure:

- **CCIE EI Host VM:** An external Linux workstation used for network management, troubleshooting, and automation.
- **Cisco IOS XE Guest Shell:** A Linux execution environment available on supported Cisco IOS XE devices.

Although extensive Linux system administration knowledge is not required for CCIE EI, candidates should be comfortable performing basic tasks in a Linux environment.

This section assumes no previous Linux experience and focuses on the practical skills required for the subsequent automation exercises.

---

## What Is Linux?

Strictly speaking, **Linux** is an operating system kernel.

The kernel is the core component of an operating system responsible for managing system resources and providing services to applications.

Its responsibilities include:

- Managing CPU resources.
- Managing memory.
- Managing processes.
- Interacting with hardware.
- Providing filesystem access.
- Providing networking functionality.

A complete Linux operating system combines the Linux kernel with additional software, including system utilities, libraries, shells, and applications.

```text
+---------------------------------------+
|             Applications              |
|                                       |
| Python, Postman, gedit, curl, etc.    |
+---------------------------------------+
|        System Utilities and Libraries |
+---------------------------------------+
|              Linux Kernel             |
+---------------------------------------+
|           Physical/Virtual Hardware   |
+---------------------------------------+
```

Users and applications generally interact with the operating system through utilities and libraries rather than directly interacting with the kernel.

---

## Linux Distributions

A **Linux distribution**, commonly called a **distro**, is an operating system built around the Linux kernel and packaged with additional software.

Different distributions can include different system utilities, package managers, desktop environments, and software versions.

Common Linux distributions include:

| Distribution | Description |
|---|---|
| Debian | General-purpose distribution emphasizing stability |
| Ubuntu | Debian-based distribution commonly used on desktops and servers |
| Fedora | Distribution closely associated with the Red Hat ecosystem |
| Red Hat Enterprise Linux (RHEL) | Commercial enterprise Linux distribution |
| Rocky Linux | Enterprise Linux distribution compatible with much of the RHEL ecosystem |
| Alpine Linux | Lightweight distribution commonly used in containers and minimal systems |

Although distributions differ in various ways, many fundamental Linux commands and concepts are shared.

For example, the following commands are available on most general-purpose Linux distributions:

```bash
pwd
ls
cd
mkdir
cat
```

However, software installation and certain system configuration procedures can differ between distributions.

### Identifying the Linux Distribution

The `/etc/os-release` file typically contains information about the installed Linux distribution.

Display its contents:

```bash
cat /etc/os-release
```

The output identifies the operating system name and version.

Display the Linux kernel version:

```bash
uname -r
```

The distribution version and kernel version are different concepts.

Multiple Linux distributions can use the same Linux kernel version while providing different applications and system utilities.

---

## Linux Environments for CCIE EI

### CCIE EI Host VM

The CCIE EI Host VM provides an external Linux environment in which network management and automation tasks can be performed.

It includes a graphical desktop and various applications used for network engineering.

Typical tasks performed on the Host VM include:

- Creating and editing Python scripts.
- Executing Python scripts.
- Creating JSON, XML, and YAML files.
- Rendering Jinja templates.
- Interacting with network controller APIs.
- Testing network connectivity.
- Capturing and analyzing network traffic.

The original publicly available CCIE EI Host VM is Debian-based.

The Host VM is the primary environment used throughout the Linux and Python fundamentals sections of this book.

For information about preparing the Host VM, refer to [Automation Lab Environment and Tool Setup](../lab-environment.md).

### Cisco IOS XE Guest Shell

**Guest Shell** provides a Linux execution environment directly on supported Cisco IOS XE devices.

Applications and scripts running within Guest Shell can perform local automation tasks, including interacting with the IOS XE CLI through Cisco-provided Python modules.

```text
+-----------------------------------+
|            IOS XE Device          |
|                                   |
|  +-----------------------------+  |
|  |         Guest Shell         |  |
|  |                             |  |
|  | Linux Utilities             |  |
|  | Python Scripts              |  |
|  | Cisco Python Modules        |  |
|  +--------------+--------------+  |
|                 |                 |
|            IOS XE CLI             |
+-----------------------------------+
```

Guest Shell is distinct from the IOS XE CLI.

For example, an IOS XE CLI command such as `show ip route` is not a native Linux shell command. Similarly, a Linux command such as `ls` is not a standard IOS XE EXEC command.

Cisco provides mechanisms for interacting between the two environments.

The Linux distribution, Python version, available utilities, and installed packages within Guest Shell can vary depending on the IOS XE platform and software release.

Guest Shell configuration and operation are covered in Section 5.2.b.

### Host VM vs. Guest Shell

| Characteristic | CCIE EI Host VM | Guest Shell |
|---|---|---|
| Execution location | External virtual machine | On an IOS XE device |
| Primary role | External management and automation | On-device automation |
| Graphical desktop | Available | Not normally provided |
| Linux shell | Available | Available |
| Python execution | Supported | Supported |
| Cisco IOS XE CLI Python module | Not normally available | Available on supported platforms |
| Controller API interaction | Supported | Possible with appropriate software and connectivity |
| Resource allocation | Defined by the VM configuration | Subject to platform and Guest Shell resource limits |

Although these environments serve different purposes, the fundamental Linux skills introduced in this section apply to both.

---

## GUI vs. CLI

Linux systems can provide both graphical and command-line interfaces.

### Graphical User Interface (GUI)

A **Graphical User Interface (GUI)** allows users to interact with applications through graphical elements such as windows, menus, and icons.

For example, the CCIE EI Host VM provides a graphical desktop that allows users to:

- Browse files using a file manager.
- Edit scripts using gedit.
- Interact with APIs using Postman.
- Access network controllers using a web browser.
- Analyze packet captures using Wireshark.

A graphical desktop is not an inherent requirement of Linux.

Many Linux servers and embedded Linux environments operate without a graphical desktop.

### Command-Line Interface (CLI)

A **Command-Line Interface (CLI)** allows users to interact with a system by entering text commands.

For example:

```bash
ls
```

This command displays directory contents.

Network engineers are already familiar with CLI-based interaction through network operating systems such as Cisco IOS XE.

The Linux CLI follows the same general concept but uses different commands, syntax, and mechanisms.

Linux command-line skills are particularly useful for automation because:

- Commands can be executed remotely through SSH.
- Commands can be combined to perform more complex operations.
- Commands can be incorporated into scripts.
- Many automation tools are designed for command-line operation.
- A graphical desktop is not required.

The subsequent Linux fundamentals pages focus primarily on command-line operation.

---

## Terminal and Shell

The terms **terminal** and **shell** are closely related but describe different components.

### Terminal

A terminal provides a text-based interface through which a user can enter commands and view output.

On a graphical Linux desktop, a **terminal emulator** provides this functionality within an application window.

A remote SSH client, such as SecureCRT, can also provide terminal access to a Linux system.

### Shell

A **shell** is a program that interprets commands entered by a user or supplied by a script.

Common Linux shells include:

| Shell | Description |
|---|---|
| `sh` | Traditional Unix-style shell interface |
| Bash | Bourne Again Shell |
| Zsh | Z shell |
| Dash | Lightweight shell implementing POSIX shell functionality |
| Ash | Lightweight shell commonly used in minimal Linux environments |

**Bash** is commonly used on general-purpose Linux distributions and is the primary shell used in the examples throughout this section.

```text
             User
               |
               v
       Terminal Emulator
               |
               v
             Shell
               |
               v
       Commands/Programs
               |
               v
         Linux Kernel
```

For example, when a user enters the following command:

```bash
python3 hello.py
```

The shell interprets the command and launches the Python interpreter, which executes the specified Python script.

The resulting output is displayed in the terminal.

### Identifying the Shell

Display the shell configured for the current user:

```bash
echo $SHELL
```

Example output:

```text
/bin/bash
```

This indicates that Bash is the user's configured login shell.

The value of `$SHELL` does not necessarily identify the shell process currently running, because a user can launch a different shell after logging in.

---

## The Shell Prompt

An interactive Linux shell displays a **prompt** indicating that it is ready to accept commands.

A typical prompt on the CCIE EI Host VM resembles the following:

```text
cisco@host11:~$
```

The prompt contains several pieces of information:

| Component | Meaning |
|---|---|
| `cisco` | Current username |
| `host11` | Hostname |
| `~` | Current user's home directory |
| `$` | Conventional prompt symbol for a non-root user |

If the current directory changes, the prompt may also change:

```text
cisco@host11:~/ccie-automation$
```

The user is now working within the `ccie-automation` directory in their home directory.

A root user's shell prompt commonly ends with `#`:

```text
root@host11:~#
```

The prompt format is configurable. Therefore, `$` and `#` are conventions rather than reliable security indicators.

### Entering Commands

Consider the following terminal interaction:

```text
cisco@host11:~$ whoami
cisco
cisco@host11:~$
```

The command entered by the user is:

```bash
whoami
```

The output is:

```text
cisco
```

The shell then displays another prompt, indicating that it is ready to accept another command.

Throughout this book, Linux commands are generally displayed without the shell prompt so that they can be copied directly into the terminal.

---

## Linux Command Structure

Linux commands commonly follow this general structure:

```text
command [options] [arguments]
```

The square brackets indicate that the options and arguments may be optional. They are not entered literally.

### Command

The command identifies the operation to perform or the program to execute.

For example:

```bash
ls
```

The `ls` command lists directory contents.

### Options

Options modify the behavior of a command.

For example:

```bash
ls -l
```

The `-l` option instructs `ls` to display directory contents using a long listing format.

Many commands support both short and long options.

For example:

```bash
ls -a
```

```bash
ls --all
```

Both commands display directory entries including hidden entries.

Short options commonly begin with a single hyphen, while long options commonly begin with two hyphens.

However, option syntax varies between commands.

### Arguments

Arguments provide information used by the command.

For example:

```bash
ls /etc
```

The `/etc` argument identifies the directory whose contents should be displayed.

Options and arguments can be combined:

```bash
ls -l /etc
```

| Component | Meaning |
|---|---|
| `ls` | Command |
| `-l` | Display a long listing |
| `/etc` | Directory to list |

Another example is:

```bash
ping -c 4 192.0.2.1
```

| Component | Meaning |
|---|---|
| `ping` | Command |
| `-c` | Specify the number of Echo Requests |
| `4` | Value associated with the `-c` option |
| `192.0.2.1` | Destination IP address |

The specific options and arguments supported by each command are defined by that command.

Unlike Cisco IOS XE, Linux does not provide a single standardized command syntax across all utilities.

---

## Case Sensitivity

Linux commands, filenames, and directory names are generally **case-sensitive**.

For example:

```bash
ls
```

Executes the standard directory listing command.

However:

```bash
LS
```

Typically produces an error:

```text
bash: LS: command not found
```

Similarly, the following filenames are distinct on a typical Linux filesystem:

```text
router.py
Router.py
ROUTER.py
```

This is also relevant when working with Python scripts and imported modules.

For example:

```python
import requests
```

And:

```python
import Requests
```

Are not equivalent.

Linux command and filename capitalization should therefore be entered carefully.

---

## The Linux Filesystem

Linux organizes files and directories into a hierarchical filesystem.

The top of the filesystem hierarchy is the **root directory**, represented by a forward slash (`/`).

```text
/
├── bin/
├── dev/
├── etc/
├── home/
│   └── cisco/
├── root/
├── tmp/
├── usr/
└── var/
```

Some commonly encountered directories are:

| Directory | Purpose |
|---|---|
| `/` | Root of the filesystem hierarchy |
| `/home` | Home directories of regular users |
| `/root` | Home directory of the root user |
| `/etc` | System configuration files |
| `/bin` | Common command executables |
| `/usr` | System software, libraries, and other resources |
| `/tmp` | Temporary files |
| `/var` | Variable data, including many log files |
| `/dev` | Device files |

Modern distributions may implement some directories as symbolic links to other locations.

Linux uses forward slashes (`/`) to separate directory names in a path.

For example:

```text
/home/cisco/ccie-automation/hello.py
```

This path identifies a Python script named `hello.py` within the `ccie-automation` directory in the `cisco` user's home directory.

Filesystem navigation and file management are covered in [Linux Shell, Filesystem, and File Management](filesystem.md).

---

## Linux Users and Privileges

Linux supports multiple user accounts and mechanisms for controlling access to system resources.

### Regular Users

A regular user can perform operations permitted by their account's privileges and file permissions.

For example, the `cisco` user on the CCIE EI Host VM can create Python scripts within their home directory.

Display the current effective username:

```bash
whoami
```

Example output:

```text
cisco
```

### Root User

The **root user** is the traditional Linux superuser.

The root user normally has extensive privileges for managing the operating system.

Administrative privileges are commonly required for operations such as:

- Installing system software.
- Modifying protected system configuration files.
- Configuring network interfaces.
- Changing the routing table.
- Managing system services.

The root user should not be confused with the root directory (`/`).

### sudo

The `sudo` command allows an authorized user to execute a command as another user, commonly the root user.

For example:

```bash
sudo ip link set dev eth0 up
```

This command administratively enables the `eth0` network interface using elevated privileges.

Without `sudo`, an ordinary user might receive a permission error.

Depending on the system configuration, `sudo` may prompt the user to enter a password.

Not every command requires administrative privileges.

For example, displaying interface information can normally be performed as a regular user:

```bash
ip address
```

Modifying interface configuration generally requires elevated privileges.

Users, file permissions, and administrative operations are covered in [File Permissions, Text Editors, and Package Installation](system-basics.md).

---

## Getting Help

Linux provides several mechanisms for obtaining information about commands.

Knowing how to locate command syntax is particularly useful when working in an environment without Internet access.

### The --help Option

Many Linux commands support the `--help` option.

For example:

```bash
ls --help
```

This displays information about the command's supported options and usage.

Similarly:

```bash
ping --help
```

The exact help syntax depends on the command. Some commands use `-h` or a dedicated `help` argument instead.

### Manual Pages

The `man` command displays documentation called **manual pages** (man pages).

For example:

```bash
man ls
```

This displays documentation for the `ls` command.

Manual pages commonly include:

- Command syntax.
- Supported options.
- Descriptions of command behavior.
- Examples.
- References to related commands.

Common navigation controls within the default manual page viewer include:

| Key | Function |
|---|---|
| Up/Down arrow | Scroll through the page |
| Space | Move forward one page |
| `b` | Move backward one page |
| `/` | Search for text |
| `n` | Move to the next search result |
| `q` | Quit |

Manual pages might not be installed in minimal Linux environments, including some Guest Shell environments.

### Bash Built-In Help

Some commands are implemented directly within the shell rather than as separate executable programs.

These are called **shell built-in commands**.

Bash provides the `help` command to display information about its built-in commands.

For example:

```bash
help cd
```

This displays information about the `cd` command.

### Linux Help vs. IOS XE Context-Sensitive Help

Cisco IOS XE provides context-sensitive help through the `?` character.

For example:

```text
R1# show ip ?
```

Linux does not provide a universal equivalent to IOS XE context-sensitive help.

Instead, the available help mechanisms depend on the command.

| IOS XE | Linux |
|---|---|
| `?` | Often `--help` or a command-specific help option |
| Command reference | `man` pages and other documentation |
| Tab completion | Shell tab completion |
| Command history | Shell command history |

---

## Useful Terminal Keyboard Shortcuts

Several keyboard shortcuts make Linux command-line operation more efficient.

The following shortcuts apply to typical graphical terminals and interactive Bash sessions using the default keyboard bindings.

| Shortcut | Function |
|---|---|
| Up arrow | Recall the previous command |
| Down arrow | Recall the next command in history |
| Tab | Attempt command or filename completion |
| Ctrl+C | Interrupt the foreground command |
| Ctrl+D | Signal end-of-file; can exit an idle shell |
| Ctrl+L | Clear the visible terminal screen |
| Ctrl+A | Move to the beginning of the command line |
| Ctrl+E | Move to the end of the command line |
| Ctrl+U | Delete text from the cursor to the beginning of the line |
| Ctrl+K | Delete text from the cursor to the end of the line |
| Ctrl+R | Search command history |

### Copying and Pasting Text

Graphical Linux terminal applications commonly use:

| Shortcut | Function |
|---|---|
| Ctrl+Shift+C | Copy selected text |
| Ctrl+Shift+V | Paste clipboard contents |
| Shift+Insert | Paste, where supported |

Unlike many graphical applications, `Ctrl+C` normally interrupts a running command in a Linux terminal rather than copying text.

When accessing the Host VM through a virtual machine console such as CML's VNC interface, clipboard synchronization between the local computer and the VM may not be available.

SSH access through a terminal client can provide a more convenient environment for copying and pasting commands.

---

## Linux Commands vs. IOS XE Commands

The following table compares some common operational tasks on Linux and Cisco IOS XE.

The commands are approximate functional equivalents. Their output and behavior are not necessarily identical.

| Task | Cisco IOS XE | Linux |
|---|---|---|
| Display current directory | `pwd` | `pwd` |
| Display directory contents | `dir` | `ls` |
| Change current directory | `cd` | `cd` |
| Display file contents | `more` | `cat` or `less` |
| Copy a file | `copy` | `cp` |
| Delete a file | `delete` | `rm` |
| Display software information | `show version` | `cat /etc/os-release` |
| Display interface IP addresses | `show ip interface brief` | `ip -br addr` |
| Display detailed interface information | `show interfaces` | `ip -s link` |
| Display IPv4 routing table | `show ip route` | `ip route` |
| Display neighbor information | `show ip arp` | `ip neigh` |
| Test reachability | `ping` | `ping` |
| Trace a network path | `traceroute` | `traceroute` |
| Enable an interface | `no shutdown` | `sudo ip link set dev eth0 up` |
| Disable an interface | `shutdown` | `sudo ip link set dev eth0 down` |

Many concepts familiar to network engineers have corresponding operations in Linux.

The primary challenge is learning the Linux command syntax and understanding how Linux represents files, processes, interfaces, and other system resources.

---

## Linux Skills Required for CCIE EI

CCIE Enterprise Infrastructure is not a Linux system administration certification.

The purpose of studying Linux in this section is to develop sufficient familiarity to perform network automation tasks efficiently.

The subsequent pages focus on four main skill areas.

### Linux Shell, Filesystem, and File Management

The reader should be able to:

- Navigate between directories.
- Understand absolute and relative paths.
- Create files and directories.
- Copy, move, rename, and delete files.
- Display file contents.
- Locate files and executable programs.

These skills are covered in [Linux Shell, Filesystem, and File Management](filesystem.md).

### File Permissions, Text Editors, and Package Installation

The reader should be able to:

- Understand basic Linux file permissions.
- Execute commands with administrative privileges.
- Create and edit scripts using gedit and nano.
- Perform basic editing using vi when necessary.
- Install required software packages.
- Understand the difference between operating system packages and Python packages.

These skills are covered in [File Permissions, Text Editors, and Package Installation](system-basics.md).

### Pipes, Redirection, and Text Processing

The reader should be able to:

- Redirect command output to files.
- Append output to existing files.
- Understand standard input, standard output, and standard error.
- Pass the output of one command to another command.
- Filter command output using `grep`.

These skills are covered in [Pipes, Redirection, and Text Processing](text-processing.md).

### Linux Networking and Troubleshooting Tools

The reader should be able to:

- Display network interfaces and IP addresses.
- Administratively enable and disable interfaces.
- Temporarily configure interface IP addresses.
- Display and modify basic IP routes.
- Configure and verify DNS resolution.
- Test network connectivity.
- Display listening TCP and UDP sockets.
- Access remote systems using SSH.
- Transfer files using SCP.

These skills are covered in [Linux Networking and Troubleshooting Tools](networking.md).

Advanced Linux topics such as kernel compilation, storage administration, advanced firewall configuration, Linux bridging, and complex shell scripting are outside the scope of this curriculum.

---

## Initial Practice Exercises

Perform the following exercises on the CCIE EI Host VM or an alternative Linux workstation.

These exercises are intended to establish familiarity with the Linux environment before introducing file management and other operations.

### Exercise 1: Identify the Environment

Open a terminal and determine:

1. The current username.
2. The system hostname.
3. The installed Linux distribution.
4. The Linux kernel version.
5. The configured login shell.

<details>
<summary>Show Solution</summary>

Display the current username:

```bash
whoami
```

Display the hostname:

```bash
hostname
```

Display the Linux distribution:

```bash
cat /etc/os-release
```

Display the kernel version:

```bash
uname -r
```

Display the configured login shell:

```bash
echo $SHELL
```

The exact output depends on the Linux environment.

</details>

### Exercise 2: Interpret a Linux Command

Identify the command, option, option value, and destination argument in the following example:

```bash
ping -c 5 192.0.2.1
```

<details>
<summary>Show Solution</summary>

| Component | Meaning |
|---|---|
| `ping` | Command |
| `-c` | Specify the number of Echo Requests |
| `5` | Number of Echo Requests |
| `192.0.2.1` | Destination IP address |

The command sends five ICMP Echo Requests to `192.0.2.1`.

</details>

### Exercise 3: Obtain Command Help

Use the available help mechanisms to determine what the `-a` and `-l` options of the `ls` command do.

<details>
<summary>Show Solution</summary>

Use either:

```bash
ls --help
```

Or:

```bash
man ls
```

The options perform the following functions:

- `-a`: Display all directory entries, including hidden entries.
- `-l`: Display directory entries using a long listing format.

The options can also be combined:

```bash
ls -al
```

</details>

### Exercise 4: Command History and Completion

Perform the following tasks:

1. Execute the `hostname` command.
2. Recall the command using the Up arrow key.
3. Execute the command again.
4. Begin typing `hostna` and press Tab.
5. Clear the terminal screen.

<details>
<summary>Show Solution</summary>

Execute:

```bash
hostname
```

Press the Up arrow key and then Enter to execute the command again.

Type:

```text
hostna
```

Press Tab to attempt command completion.

If the command is unambiguous, the shell should complete it to `hostname`.

Clear the screen using:

```bash
clear
```

Alternatively, press `Ctrl+L`.

</details>

---

## Key Concepts

- Linux is an operating system kernel used by various Linux distributions.
- A Linux distribution combines the Linux kernel with additional utilities, libraries, and applications.
- The CCIE EI Host VM provides an external Linux automation workstation.
- Guest Shell provides an on-device Linux execution environment on supported IOS XE platforms.
- A terminal provides an interface for entering commands and displaying output.
- A shell interprets commands and executes programs.
- Bash is a commonly used Linux shell.
- Linux commands commonly consist of a command name, options, and arguments.
- Linux commands and filenames are generally case-sensitive.
- The Linux filesystem hierarchy begins at the root directory (`/`).
- Regular users operate with limited privileges, while the root user normally has extensive administrative privileges.
- The `sudo` command allows authorized users to execute commands with elevated privileges.
- Linux command documentation can often be accessed through `--help`, `man`, or shell built-in help.
- Basic Linux skills are sufficient for most CCIE EI automation tasks.
- Extensive Linux system administration knowledge is not required for this curriculum.