# File Permissions, Text Editors, and Package Installation

Network automation requires the ability to create and edit files, execute scripts, install software, and manage access to system resources.

This page introduces three fundamental Linux skill areas:

- Understanding and modifying file permissions.
- Creating and editing files using Linux text editors.
- Installing operating system packages and Python packages.

The objective is to develop the practical skills required for network automation rather than comprehensive Linux system administration knowledge.

---

## Linux Users and Groups

Linux uses users and groups to control access to files, directories, and system resources.

Each user account is associated with a numeric **User ID (UID)**.

Each group is associated with a numeric **Group ID (GID)**.

A user belongs to a primary group and can also belong to additional supplementary groups.

### Displaying the Current User

The `whoami` command displays the current effective username:

```bash
whoami
```

Example output:

```text
cisco
```

### Displaying User and Group Information

The `id` command displays information about the current user's identity and group membership:

```bash
id
```

Example output:

```text
uid=1000(cisco) gid=1000(cisco) groups=1000(cisco),27(sudo)
```

| Field | Description |
|---|---|
| `uid` | User ID |
| `gid` | Primary group ID |
| `groups` | Groups associated with the user |

The `groups` command provides a simpler display of group membership:

```bash
groups
```

Example output:

```text
cisco sudo
```

The exact user IDs and group memberships depend on the Linux environment.

---

## The Root User and sudo

The **root user** is the traditional Linux superuser and has a UID of 0.

Root normally has extensive administrative privileges, including the ability to:

- Modify protected system files.
- Install system software.
- Configure network interfaces.
- Modify the routing table.
- Manage system services.
- Change file ownership.

Regular users do not normally have these privileges.

### sudo

The `sudo` command allows an authorized user to execute a command as another user, which is root by default.

For example:

```bash
sudo ip link set dev eth0 up
```

This command administratively enables the `eth0` interface using elevated privileges.

Another example is:

```bash
sudo apt install curl
```

This installs the `curl` package using administrative privileges.

Depending on the system configuration, `sudo` might prompt the user for a password.

```text
[sudo] password for cisco:
```

When entering a password in a Linux terminal, characters are typically not displayed. This is normal.

### Regular User vs. Administrative Operations

| Operation | Normally Requires sudo? |
|---|---|
| Display interface information | No |
| Modify interface IP addresses | Yes |
| Display the routing table | No |
| Modify the routing table | Yes |
| Create files in the user's home directory | No |
| Modify protected system configuration files | Yes |
| Execute a normal Python script | No |
| Install operating system packages | Yes |
| Install Python packages in a virtual environment | No |

Only use `sudo` when elevated privileges are required.

For example, there is normally no reason to execute a basic Python script using:

```bash
sudo python3 script.py
```

Doing so gives the script administrative privileges and might result in files being created with root ownership.

---

## File Ownership

Linux files and directories have an associated owner and group.

Display detailed file information using:

```bash
ls -l
```

Example output:

```text
-rw-r--r-- 1 cisco cisco 240 Dec 1 10:00 inventory.yaml
```

The two occurrences of `cisco` identify:

- The user who owns the file.
- The group associated with the file.

File ownership is used in conjunction with file permissions to determine which users can access a file and what operations they can perform.

---

## File Permissions

Linux uses three fundamental permission types.

| Permission | Symbol | Meaning for a Regular File |
|---|---|---|
| Read | `r` | Read the file's contents |
| Write | `w` | Modify the file's contents |
| Execute | `x` | Execute the file as a program, if it has a suitable executable format |

Permissions are assigned to three categories of users:

- **User (u):** The file's owner.
- **Group (g):** Users belonging to the file's associated group.
- **Others (o):** Users who are neither the owner nor members of the associated group.

These categories are sometimes called **user, group, and other permissions**.

### Displaying File Permissions

Consider the following output:

```text
-rwxr-xr-- 1 cisco cisco 240 Dec 1 10:00 script.py
```

The first ten characters describe the file type and permissions.

```text
-  rwx  r-x  r--
|   |    |    |
|   |    |    +-- Others
|   |    +------- Group
|   +------------ Owner
+---------------- File type
```

The first character identifies the file type:

| Character | File Type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |

The remaining nine characters are divided into three sets of three permissions.

In this example:

| Category | Permissions | Meaning |
|---|---|---|
| Owner | `rwx` | Read, write, and execute |
| Group | `r-x` | Read and execute |
| Others | `r--` | Read only |

A hyphen indicates that the corresponding permission is not granted.

### Permission Selection

For ordinary file permission checks, Linux selects the applicable permission category.

For example:

- If the current user owns the file, the owner permissions apply.
- Otherwise, if the user belongs to the file's associated group, the group permissions apply.
- Otherwise, the other permissions apply.

The three permission sets are not simply combined to determine the user's access.

Additional access control mechanisms, such as ACLs, can affect this behavior but are outside the scope of this introductory page.

---

## Directory Permissions

The read, write, and execute permissions also apply to directories, but their meanings differ from those of regular files.

| Permission | Meaning for a Directory |
|---|---|
| Read (`r`) | List the names of entries within the directory |
| Write (`w`) | Create, delete, and rename directory entries, normally requiring execute permission as well |
| Execute (`x`) | Traverse the directory and access entries by name, subject to their permissions |

For example:

```text
drwxr-xr-x 2 cisco cisco 4096 Dec 1 10:00 scripts
```

The owner can list, traverse, and modify entries in the directory.

Group members and other users can list and traverse the directory but cannot normally create or remove entries.

### Displaying Directory Permissions

The following command displays the contents of a directory:

```bash
ls -l scripts
```

To display the permissions of the directory itself, use the `-d` option:

```bash
ls -ld scripts
```

Example output:

```text
drwxr-xr-x 2 cisco cisco 4096 Dec 1 10:00 scripts
```

### Deleting Files

The ability to delete a file is primarily determined by the permissions of its parent directory, rather than the write permission of the file itself.

For example, a user might be able to delete a read-only file if they have the appropriate write and execute permissions on its parent directory.

Additional restrictions, such as the sticky bit, can affect this behavior.

---

## Modifying File Permissions

The `chmod` (change mode) command modifies file and directory permissions.

Linux supports two commonly used methods of specifying permissions:

- Symbolic notation.
- Numeric (octal) notation.

---

## Symbolic Permission Notation

Symbolic notation uses letters and operators to identify the permissions being modified.

### User Categories

| Symbol | Meaning |
|---|---|
| `u` | Owner (user) |
| `g` | Group |
| `o` | Others |
| `a` | All three categories |

### Operators

| Operator | Meaning |
|---|---|
| `+` | Add permissions |
| `-` | Remove permissions |
| `=` | Set permissions to the specified values |

### Permission Symbols

| Symbol | Permission |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

### Adding Execute Permission

Assume the following file permissions:

```text
-rw-r--r-- 1 cisco cisco 240 Dec 1 10:00 script.py
```

Grant execute permission to the owner:

```bash
chmod u+x script.py
```

Verify:

```bash
ls -l script.py
```

Result:

```text
-rwxr--r-- 1 cisco cisco 240 Dec 1 10:00 script.py
```

Grant execute permission to all user categories:

```bash
chmod a+x script.py
```

Result:

```text
-rwxr-xr-x 1 cisco cisco 240 Dec 1 10:00 script.py
```

The commonly used command `chmod +x script.py` also adds execute permission, but when the user category is omitted, the current umask can affect which permission bits are modified.

Explicitly specifying `u+x` or `a+x` avoids this ambiguity.

### Removing Permissions

Remove write permission from the group:

```bash
chmod g-w inventory.yaml
```

Remove all permissions from others:

```bash
chmod o-rwx inventory.yaml
```

Remove execute permission from all user categories:

```bash
chmod a-x script.py
```

### Setting Exact Permissions

The `=` operator replaces the permissions of the specified category.

For example:

```bash
chmod u=rw inventory.yaml
```

This sets the owner's permissions to read and write only.

Any existing execute permission is removed.

Multiple permission modifications can be combined using commas:

```bash
chmod u=rw,g=r,o= inventory.yaml
```

Result:

```text
-rw-r----- 1 cisco cisco 240 Dec 1 10:00 inventory.yaml
```

The owner has read and write permissions, the group has read permission, and others have no permissions.

---

## Numeric Permission Notation

Numeric notation represents permissions using octal digits.

Each permission has an associated numeric value.

| Permission | Symbol | Value |
|---|---|---:|
| Read | `r` | 4 |
| Write | `w` | 2 |
| Execute | `x` | 1 |

The values are added together to represent a combination of permissions.

| Value | Calculation | Permissions |
|---|---|---|
| 0 | 0 | `---` |
| 1 | 1 | `--x` |
| 2 | 2 | `-w-` |
| 3 | 2 + 1 | `-wx` |
| 4 | 4 | `r--` |
| 5 | 4 + 1 | `r-x` |
| 6 | 4 + 2 | `rw-` |
| 7 | 4 + 2 + 1 | `rwx` |

Numeric notation commonly uses three digits:

```text
  7    5    4
  |    |    |
  |    |    +-- Others
  |    +------- Group
  +------------ Owner
```

For example:

```bash
chmod 754 script.py
```

Results in:

```text
-rwxr-xr--
```

The permissions are:

- Owner: `7` = read, write, and execute.
- Group: `5` = read and execute.
- Others: `4` = read only.

### Common Numeric Permission Values

| Mode | Symbolic Representation | Typical Use |
|---|---|---|
| `600` | `rw-------` | Private files |
| `640` | `rw-r-----` | Files readable by the owner and group |
| `644` | `rw-r--r--` | Ordinary text and configuration files |
| `700` | `rwx------` | Private executable scripts or directories |
| `750` | `rwxr-x---` | Executables or directories accessible to the owner and group |
| `755` | `rwxr-xr-x` | Executable scripts and commonly accessible directories |
| `777` | `rwxrwxrwx` | Unrestricted permissions for all categories |

### Example: Protecting a Sensitive File

Suppose an automation script reads credentials from a file named `credentials.json`.

Restrict access to the file's owner:

```bash
chmod 600 credentials.json
```

Verify:

```bash
ls -l credentials.json
```

Result:

```text
-rw------- 1 cisco cisco 240 Dec 1 10:00 credentials.json
```

The owner can read and modify the file, but the group and others have no ordinary file permissions.

File permissions restrict access but do not encrypt the file's contents.

### Avoiding Excessive Permissions

The following command grants all permissions to all user categories:

```bash
chmod 777 script.py
```

Although this might resolve some permission-related errors, it grants unnecessarily broad access.

Do not use `chmod 777` as a general solution to permission problems.

Instead, determine which user requires access and grant only the necessary permissions.

---

## Modifying File Ownership

The `chown` (change owner) command modifies the owner and optionally the group associated with a file.

Changing a file's owner generally requires administrative privileges.

### Changing the Owner

```bash
sudo chown cisco script.py
```

This changes the owner of `script.py` to `cisco`.

The associated group is unchanged.

### Changing the Owner and Group

The owner and group can be specified together using a colon:

```bash
sudo chown cisco:cisco script.py
```

This sets both the owner and group to `cisco`, assuming the specified user and group exist.

### Changing Only the Group

The `chgrp` command changes the group associated with a file:

```bash
chgrp cisco script.py
```

Alternatively:

```bash
chown :cisco script.py
```

An ordinary user can generally change the group of a file they own to a group of which they are a member.

Administrative privileges might be required in other situations.

### Recursive Ownership Changes

The `-R` option recursively changes ownership within a directory:

```bash
sudo chown -R cisco:cisco ~/ccie-automation
```

This can be useful if automation files were accidentally created with root ownership.

However, recursive ownership changes should only be performed when the entire directory hierarchy is intended to have the specified ownership.

Do not recursively change the ownership of system directories.

---

## Default File Permissions and umask

New files and directories are created with default permissions determined by the creating application and the current **umask**.

The `umask` specifies permission bits that should be removed when new filesystem entries are created.

Display the current umask:

```bash
umask
```

Example output:

```text
0022
```

A common starting mode requested by applications is:

- Regular files: `666`
- Directories: `777`

With a umask of `022`, the resulting permissions are normally:

| Entry Type | Requested Mode | umask | Result |
|---|---|---|---|
| Regular file | `666` | `022` | `644` |
| Directory | `777` | `022` | `755` |

This explains why newly created text files commonly have the following permissions:

```text
-rw-r--r--
```

Whereas newly created directories commonly have:

```text
drwxr-xr-x
```

The umask masks permission bits rather than performing ordinary arithmetic subtraction.

It affects newly created files and directories, not existing ones.

Detailed umask configuration is not necessary for the automation exercises in this book.

---

## Executing Python Scripts

There are two common methods of executing Python scripts on Linux.

### Method 1: Using the Python Interpreter

Consider a file named `hello.py`:

```python
print("Hello, network automation!")
```

Execute the script using:

```bash
python3 hello.py
```

Output:

```text
Hello, network automation!
```

In this case, the Python interpreter opens and executes the contents of the file.

The script itself does not require execute permission.

For example, the following permissions are sufficient for the file's owner:

```text
-rw-r--r--
```

The Python interpreter must be executable, and the user must be able to read the script and access its containing directory.

This is the primary method used throughout the Python fundamentals section.

### Method 2: Direct Execution

A Python script can also be executed directly:

```bash
./hello.py
```

For this method, two additional requirements normally apply:

1. The script must identify its interpreter using a shebang.
2. The script must have execute permission.

### Shebang

A **shebang** is a special line at the beginning of a script that identifies the interpreter used to execute it.

A commonly used Python shebang is:

```python
#!/usr/bin/env python3

print("Hello, network automation!")
```

The shebang begins with `#!`.

The `/usr/bin/env` program locates `python3` using the execution environment's `PATH`.

Alternatively, an absolute interpreter path can be specified:

```python
#!/usr/bin/python3

print("Hello, network automation!")
```

The second example explicitly selects the Python interpreter located at `/usr/bin/python3`.

### Granting Execute Permission

Grant execute permission to the script's owner:

```bash
chmod u+x hello.py
```

Execute the script directly:

```bash
./hello.py
```

Output:

```text
Hello, network automation!
```

### Execution Method Comparison

| Requirement | `python3 hello.py` | `./hello.py` |
|---|---|---|
| Python installed | Yes | Yes |
| Script readable by the user | Yes | Yes |
| Script execute permission | No | Yes |
| Shebang | No | Normally required |
| Interpreter selection | Specified in command | Specified by shebang |

For CCIE automation exercises, executing scripts with `python3 script.py` is generally sufficient.

However, understanding execute permissions and shebangs is useful when troubleshooting script execution.

---

## Text Editors

Automation scripts, configuration templates, and structured data files are normally stored as plain text.

A text editor allows these files to be created and modified.

Several editors are relevant to the CCIE EI automation curriculum.

| Editor | Interface | Recommended Use |
|---|---|---|
| gedit | Graphical | Primary editor on the CCIE EI Host VM |
| nano | Terminal | Simple terminal-based editing |
| vi / Vim | Terminal | Editing within minimal Linux environments, including Guest Shell |
| IDLE | Graphical | Optional Python development environment |

It is not necessary to master multiple advanced text editors.

The recommended approach is to become comfortable with gedit and nano, and learn the basic operations of vi.

---

## gedit

**gedit** is a graphical text editor available on the original CCIE EI Host VM.

It provides useful features such as:

- Syntax highlighting.
- Line numbers.
- Automatic indentation.
- Multiple open files.
- Search and replace.

### Opening a File

Launch gedit from a terminal within the graphical desktop:

```bash
gedit hello.py
```

If the specified file does not exist, gedit can create it when the document is saved.

### Running gedit in the Background

Normally, launching an application from the shell can occupy the terminal until the application exits.

Appending `&` instructs the shell to launch the command asynchronously in the background:

```bash
gedit hello.py &
```

The terminal remains available for additional commands.

This allows a script to be edited in gedit and executed from the terminal without closing the editor.

A graphical display must be available. Launching gedit from an ordinary SSH session without graphical forwarding will not normally work.

### Recommended Editor Settings

In gedit's preferences, enable the following options where available:

- Display line numbers.
- Enable automatic indentation.
- Set the tab width to four.
- Insert spaces instead of tab characters.

Python uses indentation to define blocks of code.

Four spaces per indentation level is the standard Python convention.

Configuring the editor to insert spaces helps avoid errors caused by inconsistent indentation.

### Creating a Python Script

Create a practice directory:

```bash
mkdir -p ~/ccie-automation/foundations/editors
cd ~/ccie-automation/foundations/editors
```

Open a new file:

```bash
gedit hello.py &
```

Enter the following code:

```python
hostname = "R1"
print(hostname)
```

Save the file and return to the terminal.

Execute:

```bash
python3 hello.py
```

Output:

```text
R1
```

The Python syntax will be explained in the subsequent Python fundamentals section.

### Common gedit Shortcuts

| Shortcut | Function |
|---|---|
| `Ctrl+N` | Create a new document |
| `Ctrl+O` | Open a file |
| `Ctrl+S` | Save the current file |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+F` | Find text |
| `Ctrl+H` | Find and replace text |
| `Ctrl+Z` | Undo |
| `Ctrl+W` | Close the current document |

---

## nano

**nano** is a simple terminal-based text editor.

Unlike gedit, nano does not require a graphical desktop.

It can therefore be used through:

- A local Linux terminal.
- An SSH session.
- A serial console.
- Guest Shell, if installed.

### Opening a File

```bash
nano inventory.yaml
```

If the file exists, nano opens its contents.

If the file does not exist, nano opens an empty buffer and creates the file when it is saved.

### Editing a File

For example, enter the following YAML data:

```yaml
hostname: R1
management_ip: 192.0.2.1
```

The syntax of YAML will be explained in Section 5.1.c.

### Saving a File

Press:

```text
Ctrl+O
```

Nano refers to this operation as **Write Out**.

The editor prompts for the filename:

```text
File Name to Write: inventory.yaml
```

Press Enter to confirm.

### Exiting nano

Press:

```text
Ctrl+X
```

If the file contains unsaved changes, nano prompts whether to save them.

- Press `Y` to save.
- Press `N` to exit without saving.

If saving, confirm the filename when prompted.

### Searching for Text

Press:

```text
Ctrl+W
```

Enter the text to search for and press Enter.

### Common nano Shortcuts

| Shortcut | Function |
|---|---|
| `Ctrl+O` | Save the file |
| `Ctrl+X` | Exit |
| `Ctrl+W` | Search for text |
| `Ctrl+K` | Cut the current line or selected text |
| `Ctrl+U` | Paste previously cut text |
| `Ctrl+G` | Display help |

Nano displays shortcuts at the bottom of the terminal.

For example:

```text
^G Get Help    ^O Write Out    ^W Where Is
^X Exit        ^R Read File    ^\ Replace
```

The `^` symbol represents the Ctrl key.

For example, `^X` means `Ctrl+X`.

### Editing Protected System Files

Some system files require administrative privileges to modify.

For example:

```bash
sudo nano /etc/resolv.conf
```

This opens the DNS resolver configuration file with elevated privileges.

Only use this method when the file must be modified and the consequences of the change are understood.

Some system configuration files are automatically managed by operating system services, so manual changes might not persist.

---

## vi and Vim

**vi** is a traditional Unix text editor available in many Linux environments.

**Vim** (Vi Improved) is an enhanced implementation of vi.

On some systems, the `vi` command launches Vim.

Although vi is less intuitive for beginners than nano, it is useful because a vi-compatible editor is commonly available in minimal Linux environments.

For CCIE EI, only basic vi operation is necessary.

### Opening a File

```bash
vi hello.py
```

### Editing Modes

Unlike gedit and nano, vi is a **modal editor**.

The same keyboard keys perform different functions depending on the current mode.

Three modes are particularly relevant:

| Mode | Purpose |
|---|---|
| Normal mode | Navigation and editing commands |
| Insert mode | Entering and modifying text |
| Command-line mode | Saving, quitting, and other colon-prefixed commands |

```text
                 Normal Mode
                 /         \
              i /           \ :
               v             v
          Insert Mode    Command-Line Mode
               |             |
               +-------------+
                    Esc
```

When vi starts, it normally enters Normal mode.

Typing ordinary text in Normal mode does not insert it into the file.

### Entering Insert Mode

Press:

```text
i
```

The editor enters Insert mode.

Text can now be entered normally.

For example:

```python
print("Hello from vi")
```

### Returning to Normal Mode

Press:

```text
Esc
```

This exits Insert mode and returns to Normal mode.

### Saving and Exiting

From Normal mode, enter:

```text
:wq
```

Then press Enter.

The command consists of:

- `w`: Write the file.
- `q`: Quit the editor.

### Exiting Without Saving

From Normal mode:

```text
:q!
```

Then press Enter.

The `!` forces the editor to quit despite unsaved changes.

### Saving Without Exiting

```text
:w
```

### Quitting

```text
:q
```

If unsaved changes exist, vi normally refuses to quit.

Use `:wq` to save and quit, or `:q!` to discard changes and quit.

### Basic Editing Commands

The following commands are entered in Normal mode.

| Command | Function |
|---|---|
| `i` | Insert text before the cursor |
| `a` | Insert text after the cursor |
| `o` | Open a new line below the current line |
| `dd` | Delete the current line |
| `yy` | Copy (yank) the current line |
| `p` | Paste previously deleted or copied text |
| `u` | Undo the previous change |
| `/pattern` | Search forward for a pattern |
| `n` | Move to the next search result |

### Basic Navigation

The arrow keys normally work in modern vi implementations.

Traditional vi navigation keys are:

| Key | Movement |
|---|---|
| `h` | Left |
| `j` | Down |
| `k` | Up |
| `l` | Right |

It is not necessary to memorize advanced vi navigation commands for this curriculum.

### Minimal vi Workflow

To create a file using vi:

1. Execute `vi filename`.
2. Press `i`.
3. Enter the desired text.
4. Press `Esc`.
5. Enter `:wq`.
6. Press Enter.

This workflow is sufficient for creating and modifying simple Python scripts, configuration files, and data files.

### Text Editor Comparison

| Operation | gedit | nano | vi |
|---|---|---|---|
| Open a file | `gedit file` | `nano file` | `vi file` |
| Insert text | Type normally | Type normally | Press `i` |
| Save | `Ctrl+S` | `Ctrl+O`, Enter | `Esc`, `:w`, Enter |
| Save and exit | Save, then close | `Ctrl+O`, Enter, `Ctrl+X` | `Esc`, `:wq`, Enter |
| Exit without saving | Close and discard | `Ctrl+X`, `N` | `Esc`, `:q!`, Enter |
| Graphical desktop required | Yes | No | No |

---

## Linux Software Packages

Linux applications are commonly distributed as **software packages**.

A software package can contain:

- Executable programs.
- Libraries.
- Configuration files.
- Documentation.
- Metadata describing dependencies and installation requirements.

A **package manager** installs, updates, removes, and manages software packages.

Package managers commonly obtain software from repositories containing packages intended for a particular Linux distribution.

Different Linux distributions use different package management systems.

| Distribution Family | Common Package Manager |
|---|---|
| Debian / Ubuntu | `apt` |
| Fedora / modern RHEL-compatible systems | `dnf` |
| Older RHEL / CentOS environments | `yum` |
| Alpine Linux | `apk` |

The package manager available within Cisco IOS XE Guest Shell depends on the platform and software release.

Before installing packages, identify the Linux distribution:

```bash
cat /etc/os-release
```

---

## apt Package Management

The `apt` command is commonly used on Debian-based and Ubuntu-based Linux distributions.

It is relevant to the CCIE EI Host VM and Ubuntu automation workstations.

### Updating Package Information

Before installing software, it is generally useful to update the local package index:

```bash
sudo apt update
```

This retrieves current package information from the configured repositories.

It does not install newer versions of existing packages.

### Installing a Package

For example, install the `curl` utility:

```bash
sudo apt install curl
```

APT determines which additional packages are required and installs them as necessary.

These additional packages are called **dependencies**.

The installation might prompt for confirmation:

```text
Do you want to continue? [Y/n]
```

Press Enter or enter `Y` to continue.

### Installing Multiple Packages

Multiple packages can be installed using a single command:

```bash
sudo apt install curl nano
```

### Automatic Confirmation

The `-y` option automatically answers yes to ordinary confirmation prompts:

```bash
sudo apt install -y curl
```

This is useful in automated installation workflows.

However, when manually installing unfamiliar software, it is generally preferable to review the proposed changes before confirming.

### Searching for Packages

Search the available package information:

```bash
apt search curl
```

Display information about a specific package:

```bash
apt show curl
```

The information can include:

- Package version.
- Description.
- Dependencies.
- Download size.
- Installed size.

### Displaying Installed Packages

```bash
apt list --installed
```

Check whether a specific package is installed:

```bash
dpkg -s curl
```

An installed package should include a status similar to:

```text
Status: install ok installed
```

### Removing Packages

Remove a package:

```bash
sudo apt remove curl
```

This removes the package but can preserve certain system configuration files.

The `purge` operation also removes configuration files tracked by the package management system:

```bash
sudo apt purge curl
```

It does not necessarily remove files created by users or all data generated by the application.

Do not remove preinstalled software from the CCIE EI Host VM unnecessarily.

### apt update vs. apt upgrade

These two commands perform different operations:

```bash
sudo apt update
```

```bash
sudo apt upgrade
```

| Command | Purpose |
|---|---|
| `apt update` | Update local package information |
| `apt upgrade` | Install available upgrades for installed packages |
| `apt install` | Install specified packages |

The original CCIE EI Host VM contains older software.

A general system upgrade is not necessary for the automation exercises and could introduce compatibility problems.

Preserve the existing Host VM environment where practical.

---

## yum, dnf, and apk

Other Linux distributions provide different package managers.

### yum

The `yum` command is commonly encountered on older Red Hat-based Linux distributions.

Install a package:

```bash
sudo yum install curl
```

Search for a package:

```bash
yum search curl
```

Some IOS XE Guest Shell environments use `yum` for package management.

### dnf

The `dnf` command is used on modern Fedora and many RHEL-compatible Linux distributions.

Install a package:

```bash
sudo dnf install curl
```

Search for a package:

```bash
dnf search curl
```

### apk

The `apk` command is used by Alpine Linux.

Update package information:

```bash
sudo apk update
```

Install a package:

```bash
sudo apk add curl
```

On minimal Alpine systems, `sudo` might not be installed. Administrative commands can instead be executed through an authorized root session.

### Package Manager Comparison

| Task | apt | yum / dnf | apk |
|---|---|---|---|
| Install | `apt install` | `yum install` / `dnf install` | `apk add` |
| Remove | `apt remove` | `yum remove` / `dnf remove` | `apk del` |
| Search | `apt search` | `yum search` / `dnf search` | `apk search` |

It is not necessary to memorize every package manager.

The important skill is recognizing which package manager is available and understanding how to install required software.

---

## Operating System Packages vs. Python Packages

Network automation frequently requires both operating system software and Python-specific packages.

These are related but distinct concepts.

### Operating System Packages

Operating system package managers install software intended for the Linux distribution.

For example:

```bash
sudo apt install curl
```

This installs the `curl` command-line program.

Another example:

```bash
sudo apt install python3
```

This installs Python through the operating system's package management system.

### Python Packages

Python packages provide additional functionality to Python programs.

Python packages are commonly installed using **pip**, the Python package installer.

For example, the `requests` package enables Python programs to send HTTP requests.

The following packages are particularly relevant to this curriculum:

| Package | Purpose |
|---|---|
| `requests` | Interact with HTTP-based APIs |
| `PyYAML` | Read and write YAML data |
| `Jinja2` | Render templates |
| `lxml` | Advanced XML processing, when required |

Some Python packages are also available through operating system package managers.

For example, on certain Debian-based distributions:

```bash
sudo apt install python3-requests
```

This installs a distribution-maintained version of the Python `requests` package.

Alternatively, pip can install the package into an appropriate Python environment.

The versions provided by operating system repositories and Python package repositories might differ.

### Verifying pip

Verify the availability of pip:

```bash
python3 -m pip --version
```

Example output:

```text
pip 20.0.2 from /usr/lib/python3/dist-packages/pip (python 3.8)
```

Using `python3 -m pip` ensures that pip is invoked through the specified Python interpreter.

### Displaying Installed Python Packages

```bash
python3 -m pip list
```

Display information about a specific package:

```bash
python3 -m pip show requests
```

Verify that Python can import the package:

```bash
python3 -c "import requests; print(requests.__version__)"
```

If the package is available to the selected interpreter, its version is displayed.

### Installing Python Packages

A common approach on the original CCIE EI Host VM is to install additional Python packages for the current user:

```bash
python3 -m pip install --user PyYAML Jinja2
```

The `--user` option installs packages into the user's Python package directory rather than the system-wide package directory.

However, this method is not supported in all Python environments. Some modern distributions restrict package installation outside virtual environments.

A **Python virtual environment** provides an isolated environment for installing Python packages without modifying the system Python installation.

Virtual environments are generally preferable for new automation projects.

Python package installation, package versions, and virtual environments are covered in detail in [pip and Virtual Environments](../python/pip-venv.md).

### Python Version Compatibility

The original CCIE EI Host VM uses older software, and its Python version might not be supported by the newest versions of some packages.

Verify the installed interpreter version:

```bash
python3 --version
```

When installing additional packages, ensure that their versions support the installed Python interpreter.

Avoid replacing or upgrading the system Python installation solely to obtain a newer package version.

### Package Management Summary

| Characteristic | Operating System Package Manager | pip |
|---|---|---|
| Examples | `apt`, `yum`, `dnf`, `apk` | `python3 -m pip` |
| Primary purpose | Manage Linux software packages | Manage Python packages |
| Installs command-line applications | Yes | Some Python-based applications |
| Installs the Python interpreter | Yes | No |
| Installs Python libraries | Yes, when packaged by the distribution | Yes |
| Administrative privileges | Commonly required | Not normally required in a virtual environment |

---

## Package Installation Troubleshooting

### Command Not Found

For example:

```text
bash: curl: command not found
```

Determine whether the program is available through the current command search path:

```bash
command -v curl
```

If the required program is not installed, use the appropriate package manager to install it.

On an APT-based distribution:

```bash
sudo apt install curl
```

### Unable to Locate Package

For example:

```text
E: Unable to locate package curl
```

Possible causes include:

- The package index has not been updated.
- The package name is incorrect.
- The required repository is not configured.
- The distribution's repositories are no longer available at their original locations.

Update the package index:

```bash
sudo apt update
```

Then search for the package:

```bash
apt search curl
```

### DNS Resolution Failure

For example:

```text
Temporary failure resolving 'deb.debian.org'
```

This indicates that the package manager cannot resolve the repository's hostname.

Verify IP connectivity independently of DNS:

```bash
ping -c 4 8.8.8.8
```

Verify DNS configuration:

```bash
cat /etc/resolv.conf
```

Test name resolution:

```bash
getent hosts deb.debian.org
```

Linux network connectivity and DNS troubleshooting are covered in [Linux Networking and Troubleshooting Tools](networking.md).

### Package Manager Lock

An APT operation might report that the package management system is locked by another process.

For example:

```text
Could not get lock /var/lib/dpkg/lock-frontend
```

This can occur when another package installation or automatic update process is running.

Allow the active package management operation to complete before attempting another installation.

Do not immediately delete package manager lock files, because doing so does not necessarily stop the process holding the lock and can damage package management state.

### Python Module Not Found

For example:

```text
ModuleNotFoundError: No module named 'yaml'
```

Verify which Python interpreter is being used:

```bash
which python3
python3 --version
```

Check the installed Python packages:

```bash
python3 -m pip list
```

The package might not be installed, or it might have been installed into a different Python environment.

Also note that Python package names and import names are not always identical.

For example:

| Package Name | Import Name |
|---|---|
| `PyYAML` | `yaml` |
| `Jinja2` | `jinja2` |
| `requests` | `requests` |

---

## Practical Example: Creating and Executing an Automation Script

The following exercise combines text editing, file permissions, and Python execution.

### Step 1: Create a Practice Directory

```bash
mkdir -p ~/ccie-automation/foundations/system-basics
cd ~/ccie-automation/foundations/system-basics
```

### Step 2: Create a Python Script

Open a new file using gedit:

```bash
gedit inventory.py &
```

Alternatively, use nano:

```bash
nano inventory.py
```

Enter the following code:

```python
#!/usr/bin/env python3

devices = ["R1", "R2", "R3"]

for device in devices:
    print(device)
```

Save the file.

The Python programming concepts used in this script will be explained in later pages.

### Step 3: Verify the File

```bash
ls -l inventory.py
```

Example output:

```text
-rw-r--r-- 1 cisco cisco 83 Dec 1 10:00 inventory.py
```

### Step 4: Execute the Script Using Python

```bash
python3 inventory.py
```

Expected output:

```text
R1
R2
R3
```

The script does not require execute permission when invoked through the Python interpreter.

### Step 5: Grant Execute Permission

```bash
chmod u+x inventory.py
```

Verify:

```bash
ls -l inventory.py
```

Example output:

```text
-rwxr--r-- 1 cisco cisco 83 Dec 1 10:00 inventory.py
```

### Step 6: Execute the Script Directly

```bash
./inventory.py
```

Expected output:

```text
R1
R2
R3
```

The shebang identifies the Python interpreter, and the execute permission allows the script to be launched directly.

### Step 7: Restrict File Permissions

Set the file's permissions so that only the owner can read, modify, or execute it:

```bash
chmod 700 inventory.py
```

Verify:

```bash
ls -l inventory.py
```

Expected permission bits:

```text
-rwx------
```

Both execution methods should still work when performed by the file's owner:

```bash
python3 inventory.py
./inventory.py
```

---

## Command Reference

| Task | Command |
|---|---|
| Display current username | `whoami` |
| Display user and group information | `id` |
| Display group membership | `groups` |
| Execute a command with elevated privileges | `sudo command` |
| Display file permissions | `ls -l filename` |
| Display directory permissions | `ls -ld directory` |
| Grant owner execute permission | `chmod u+x filename` |
| Grant everyone execute permission | `chmod a+x filename` |
| Remove group write permission | `chmod g-w filename` |
| Remove all permissions from others | `chmod o-rwx filename` |
| Set numeric permissions | `chmod 755 filename` |
| Change file owner | `sudo chown user filename` |
| Change owner and group | `sudo chown user:group filename` |
| Change file group | `chgrp group filename` |
| Display current umask | `umask` |
| Open a file in gedit | `gedit filename` |
| Open gedit in the background | `gedit filename &` |
| Open a file in nano | `nano filename` |
| Open a file in vi | `vi filename` |
| Update APT package information | `sudo apt update` |
| Install an APT package | `sudo apt install package` |
| Search for an APT package | `apt search package` |
| Display APT package information | `apt show package` |
| Remove an APT package | `sudo apt remove package` |
| Verify pip | `python3 -m pip --version` |
| List installed Python packages | `python3 -m pip list` |
| Display Python package information | `python3 -m pip show package` |

---

## Practice Exercises

Perform the following exercises on the CCIE EI Host VM or another Linux workstation.

Use a dedicated practice directory.

```bash
mkdir -p ~/permissions-practice
cd ~/permissions-practice
```

### Exercise 1: Interpreting File Permissions

Consider the following output:

```text
-rwxr-x--- 1 cisco cisco 512 Dec 1 10:00 backup.py
```

Determine:

1. The file's owner.
2. The file's associated group.
3. The owner's permissions.
4. The group's permissions.
5. The permissions granted to others.
6. The equivalent numeric permission value.

<details>
<summary>Show Solution</summary>

| Parameter | Value |
|---|---|
| Owner | `cisco` |
| Group | `cisco` |
| Owner permissions | Read, write, execute |
| Group permissions | Read, execute |
| Other permissions | None |
| Numeric mode | `750` |

</details>

### Exercise 2: Numeric Permission Notation

Convert the following numeric permission values to symbolic notation:

```text
644
755
600
700
640
```

<details>
<summary>Show Solution</summary>

| Numeric Mode | Symbolic Permissions |
|---|---|
| `644` | `rw-r--r--` |
| `755` | `rwxr-xr-x` |
| `600` | `rw-------` |
| `700` | `rwx------` |
| `640` | `rw-r-----` |

</details>

### Exercise 3: Modifying Permissions

Create a file named `inventory.yaml`.

Set its permissions so that:

- The owner can read and write the file.
- The group can read the file.
- Others have no permissions.

Use numeric notation.

Then add write permission for the group using symbolic notation.

<details>
<summary>Show Solution</summary>

```bash
touch inventory.yaml
chmod 640 inventory.yaml
ls -l inventory.yaml
```

Expected permission bits:

```text
-rw-r-----
```

Add group write permission:

```bash
chmod g+w inventory.yaml
ls -l inventory.yaml
```

Expected permission bits:

```text
-rw-rw----
```

The resulting numeric mode is `660`.

</details>

### Exercise 4: Creating a Private File

Create a file named `credentials.txt` and configure its permissions so that only its owner can read and modify it.

<details>
<summary>Show Solution</summary>

```bash
touch credentials.txt
chmod 600 credentials.txt
ls -l credentials.txt
```

Expected permission bits:

```text
-rw-------
```

Do not enter real credentials into the practice file.

</details>

### Exercise 5: Editing a File with nano

Using nano, create a file named `R1.cfg` containing the following text:

```text
hostname R1
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
```

Save the file, exit nano, and verify its contents.

<details>
<summary>Show Solution</summary>

Open the file:

```bash
nano R1.cfg
```

Enter the specified configuration.

Press `Ctrl+O`, followed by Enter, to save the file.

Press `Ctrl+X` to exit nano.

Verify:

```bash
cat R1.cfg
```

</details>

### Exercise 6: Editing a File with vi

Using vi, create a file named `R2.cfg` containing:

```text
hostname R2
```

Save the file and exit.

Then reopen the file, make an arbitrary change, and exit without saving.

Verify that the original contents remain unchanged.

<details>
<summary>Show Solution</summary>

Open the file:

```bash
vi R2.cfg
```

Press `i` and enter:

```text
hostname R2
```

Press `Esc`, enter `:wq`, and press Enter.

Reopen the file:

```bash
vi R2.cfg
```

Press `i` and make an arbitrary change.

Press `Esc`, enter `:q!`, and press Enter.

Verify:

```bash
cat R2.cfg
```

Expected output:

```text
hostname R2
```

</details>

### Exercise 7: Python Script Execution

Create a file named `test.py` with the following contents:

```python
print("R1")
```

Set the file's permissions to `644`.

Determine whether the following command works:

```bash
python3 test.py
```

Then determine whether the following command works:

```bash
./test.py
```

Modify the file and its permissions so that both methods work.

<details>
<summary>Show Solution</summary>

Set the permissions:

```bash
chmod 644 test.py
```

Execute the script through Python:

```bash
python3 test.py
```

Expected output:

```text
R1
```

Direct execution fails because the script does not have execute permission.

Modify the script to include a shebang:

```python
#!/usr/bin/env python3

print("R1")
```

Grant execute permission:

```bash
chmod u+x test.py
```

Both execution methods should now work:

```bash
python3 test.py
./test.py
```

</details>

### Exercise 8: Inspecting Installed Software

Perform the following tasks:

1. Identify the location of the Python 3 interpreter.
2. Identify the installed Python version.
3. Verify whether pip is available.
4. Display the installed Python packages.
5. Verify whether the `requests`, `PyYAML`, and `Jinja2` packages are available.

<details>
<summary>Show Solution</summary>

```bash
which python3
python3 --version
python3 -m pip --version
python3 -m pip list
```

Verify the individual packages:

```bash
python3 -c "import requests; print(requests.__version__)"
python3 -c "import yaml; print(yaml.__version__)"
python3 -c "import jinja2; print(jinja2.__version__)"
```

The results depend on the installed software.

If a package is unavailable, Python reports an import error.

It is not necessary to install missing packages to complete this exercise.

</details>

### Exercise 9: Package Management Concepts

Identify the appropriate command for each operation on an APT-based Linux system:

1. Update the local package index.
2. Install curl.
3. Display information about the curl package.
4. Search for packages related to Python.
5. Remove curl.

<details>
<summary>Show Solution</summary>

```bash
sudo apt update
sudo apt install curl
apt show curl
apt search python
sudo apt remove curl
```

These commands are provided for reference. Do not unnecessarily remove existing software from the CCIE EI Host VM.

</details>

---

## Key Concepts

- Linux uses users, groups, and file permissions to control access to filesystem resources.
- The root user normally has extensive administrative privileges.
- The `sudo` command allows authorized users to execute commands with elevated privileges.
- The three fundamental permission types are read (`r`), write (`w`), and execute (`x`).
- Permissions are assigned to the owner, group, and others.
- Directory execute permission allows traversal and access to entries by name.
- The `chmod` command modifies file and directory permissions.
- Symbolic notation uses user categories, operators, and permission symbols.
- Numeric notation assigns values of 4, 2, and 1 to read, write, and execute permissions, respectively.
- The `chown` command modifies file ownership.
- The `chgrp` command modifies the group associated with a file.
- The umask determines which permission bits are removed when files and directories are created.
- A Python script executed using `python3 script.py` does not require its own execute permission.
- Direct script execution normally requires execute permission and an appropriate shebang.
- gedit provides a convenient graphical editing environment on the CCIE EI Host VM.
- nano provides simple terminal-based editing.
- vi uses different modes for entering text, navigating, and saving files.
- Linux distributions use package managers such as apt, yum, dnf, and apk.
- `apt update` updates package information, while `apt upgrade` upgrades installed packages.
- pip manages Python packages rather than general operating system software.
- Python packages must be compatible with the interpreter version and execution environment.
- Unnecessary administrative privileges, excessive file permissions, and unnecessary software upgrades should be avoided.