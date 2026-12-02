# Linux Shell, Filesystem, and File Management

Network automation involves working with various types of files, including:

- Python scripts.
- JSON, XML, and YAML data files.
- Jinja templates.
- Device configuration files.
- API responses.
- Diagnostic logs.

Before developing automation scripts, it is important to understand how to navigate the Linux filesystem and perform basic file management operations.

The commands introduced in this page are applicable to both the CCIE EI Host VM and most other Linux environments, including Cisco IOS XE Guest Shell.

---

## The Linux Filesystem Hierarchy

Linux organizes files and directories into a hierarchical tree structure.

The top of the hierarchy is the **root directory**, represented by a forward slash (`/`).

```text
/
├── bin/
├── dev/
├── etc/
│   ├── hosts
│   └── resolv.conf
├── home/
│   └── cisco/
│       └── ccie-automation/
│           ├── scripts/
│           ├── templates/
│           └── inventory.yaml
├── root/
├── tmp/
├── usr/
└── var/
```

Unlike Windows, Linux does not normally use drive letters such as `C:` or `D:`.

Additional storage devices and filesystems can be attached to locations within the existing directory hierarchy. This process is called **mounting**.

### Important Directories

| Directory | Purpose |
|---|---|
| `/` | Root of the entire filesystem hierarchy |
| `/home` | Home directories of regular users |
| `/home/cisco` | Typical home directory of the `cisco` user |
| `/root` | Home directory of the root user |
| `/etc` | System configuration files |
| `/bin` | Common executable programs |
| `/usr/bin` | Many installed executable programs |
| `/usr/local/bin` | Common location for locally installed executable programs |
| `/tmp` | Temporary files |
| `/var/log` | System and application log files |
| `/dev` | Device files |

The precise directory structure depends on the Linux distribution. For example, `/bin` may be a symbolic link to `/usr/bin`.

For most automation exercises, files will be stored within the current user's home directory.

---

## Files and Directories

A **file** contains data, such as text, Python source code, configuration information, or executable program instructions.

A **directory** contains entries for files and other directories.

Linux filenames are generally case-sensitive.

For example, the following are distinct filenames on a typical Linux filesystem:

```text
router.py
Router.py
ROUTER.py
```

Linux does not require files to have filename extensions.

However, extensions are commonly used to indicate a file's purpose.

| Extension | Common Purpose |
|---|---|
| `.py` | Python source code |
| `.json` | JSON data |
| `.xml` | XML data |
| `.yaml` or `.yml` | YAML data |
| `.j2` | Jinja2 template |
| `.cfg` | Configuration file |
| `.txt` | Plain-text file |
| `.log` | Log file |
| `.sh` | Shell script |

The extension is a naming convention rather than a guarantee of the file's actual contents.

For example, Linux does not automatically prevent a file named `inventory.json` from containing invalid JSON data.

---

## Absolute and Relative Paths

A **path** identifies the location of a file or directory within the filesystem.

Linux uses forward slashes (`/`) to separate path components.

There are two primary types of paths:

- **Absolute paths:** Specify a location relative to the root directory.
- **Relative paths:** Specify a location relative to the current working directory.

### Absolute Paths

An absolute path begins with `/`.

For example:

```text
/home/cisco/ccie-automation/scripts/hello.py
```

This path identifies the same file regardless of the current working directory.

For example:

```bash
python3 /home/cisco/ccie-automation/scripts/hello.py
```

Executes the specified Python script regardless of the shell's current working directory, assuming the file exists and is accessible.

### Relative Paths

A relative path does not begin with `/`.

For example, assume the current working directory is:

```text
/home/cisco/ccie-automation
```

The following relative path:

```text
scripts/hello.py
```

Refers to:

```text
/home/cisco/ccie-automation/scripts/hello.py
```

Therefore, the script can be executed using:

```bash
python3 scripts/hello.py
```

If the current working directory changes, the same relative path might refer to a different file or might no longer exist.

---

## Special Path Symbols

Several symbols are commonly used when working with Linux paths.

| Symbol | Meaning |
|---|---|
| `/` | Root directory or path separator |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory |
| `~username` | Specified user's home directory |

Assume the current working directory is:

```text
/home/cisco/ccie-automation/scripts
```

The following paths resolve to these locations:

| Path | Resulting Location |
|---|---|
| `.` | `/home/cisco/ccie-automation/scripts` |
| `..` | `/home/cisco/ccie-automation` |
| `../..` | `/home/cisco` |
| `~` | `/home/cisco` |
| `~/ccie-automation` | `/home/cisco/ccie-automation` |
| `../inventory.yaml` | `/home/cisco/ccie-automation/inventory.yaml` |

The `~` symbol is expanded by the shell before the command is executed.

For example:

```bash
ls ~/ccie-automation
```

Is effectively equivalent to:

```bash
ls /home/cisco/ccie-automation
```

Assuming the current user's home directory is `/home/cisco`.

Unlike `.` and `..`, the tilde is a shell expansion mechanism rather than a special filesystem directory entry.

---

## Current Working Directory

Each shell session has a **current working directory**.

Relative paths used by commands are generally interpreted relative to this directory.

### pwd

The `pwd` (print working directory) command displays the current working directory.

```bash
pwd
```

Example output:

```text
/home/cisco
```

The `pwd` command is particularly useful when troubleshooting errors involving files that cannot be found.

---

## Navigating Directories

### cd

The `cd` (change directory) command changes the shell's current working directory.

Navigate to a directory using an absolute path:

```bash
cd /home/cisco/ccie-automation
```

Navigate to a subdirectory using a relative path:

```bash
cd scripts
```

Navigate to the parent directory:

```bash
cd ..
```

Navigate two levels upward:

```bash
cd ../..
```

Navigate to the root directory:

```bash
cd /
```

### Returning to the Home Directory

The following commands both navigate to the current user's home directory:

```bash
cd ~
```

```bash
cd
```

### Returning to the Previous Directory

The `cd -` command changes to the previous working directory.

For example:

```bash
cd /etc
cd /var/log
cd -
```

Output:

```text
/etc
```

Executing `cd -` again returns to `/var/log`.

### Directory Navigation Summary

| Command | Purpose |
|---|---|
| `pwd` | Display the current working directory |
| `cd /etc` | Navigate to `/etc` |
| `cd scripts` | Navigate to the `scripts` subdirectory |
| `cd ..` | Navigate to the parent directory |
| `cd ../..` | Navigate two levels upward |
| `cd /` | Navigate to the root directory |
| `cd ~` | Navigate to the home directory |
| `cd` | Navigate to the home directory |
| `cd -` | Navigate to the previous working directory |

---

## Listing Directory Contents

### ls

The `ls` command displays directory contents.

Display the contents of the current directory:

```bash
ls
```

Example output:

```text
inventory.yaml  scripts  templates
```

Display the contents of another directory:

```bash
ls /etc
```

The command does not change the current working directory.

### Long Listing Format

The `-l` option displays additional information about files and directories.

```bash
ls -l
```

Example output:

```text
-rw-r--r-- 1 cisco cisco  240 Dec  1 10:00 inventory.yaml
drwxr-xr-x 2 cisco cisco 4096 Dec  1 10:01 scripts
drwxr-xr-x 2 cisco cisco 4096 Dec  1 10:02 templates
```

Each entry includes information such as:

- File type and permissions.
- Number of hard links.
- Owner.
- Group.
- Size in bytes.
- Last modification time.
- Name.

The first character identifies the file type.

| Character | File Type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |

For example:

```text
-rw-r--r--
```

Identifies a regular file.

```text
drwxr-xr-x
```

Identifies a directory.

File permissions are explained in [File Permissions, Text Editors, and Package Installation](system-basics.md).

### Hidden Files

Files and directories whose names begin with a period (`.`) are conventionally treated as hidden.

Examples include:

```text
.bashrc
.profile
.ssh
```

The standard `ls` command does not display these entries by default.

Use the `-a` option to display all entries, including hidden entries:

```bash
ls -a
```

Example output:

```text
.  ..  .bashrc  .profile  .ssh  ccie-automation
```

The `.` and `..` entries represent the current directory and parent directory, respectively.

### Combining Options

Multiple short options can often be combined.

For example:

```bash
ls -l -a
```

Is equivalent to:

```bash
ls -la
```

### Human-Readable File Sizes

The `-h` option displays human-readable sizes when used with options such as `-l`.

```bash
ls -lh
```

Example output:

```text
-rw-r--r-- 1 cisco cisco 2.5K Dec  1 10:00 inventory.yaml
-rw-r--r-- 1 cisco cisco  12M Dec  1 10:01 capture.pcap
```

The sizes displayed by `ls -lh` are easier to interpret than raw byte counts.

Note that the size displayed for a directory does not represent the total size of all files contained within it.

### Sorting by Modification Time

The `-t` option sorts entries by modification time, newest first.

```bash
ls -lt
```

The `-r` option reverses the sorting order.

```bash
ls -ltr
```

This displays files in modification-time order, with the most recently modified entries at the bottom.

This can be useful when identifying recently generated configuration files or diagnostic logs.

### Common ls Options

| Command | Purpose |
|---|---|
| `ls` | Display directory contents |
| `ls -l` | Display detailed information |
| `ls -a` | Include hidden entries |
| `ls -la` | Detailed listing including hidden entries |
| `ls -lh` | Detailed listing with human-readable sizes |
| `ls -lt` | Sort by modification time, newest first |
| `ls -ltr` | Sort by modification time, oldest first |
| `ls -R` | Recursively list subdirectories |

---

## Creating Directories

### mkdir

The `mkdir` (make directory) command creates directories.

For example:

```bash
mkdir scripts
```

Creates a directory named `scripts` within the current working directory.

Multiple directories can be created using a single command:

```bash
mkdir scripts templates output
```

### Creating Parent Directories

By default, the parent directory must already exist.

For example:

```bash
mkdir automation/python/exercises
```

Fails if the required parent directories do not exist.

The `-p` option creates missing parent directories as necessary.

```bash
mkdir -p automation/python/exercises
```

This creates the following hierarchy:

```text
automation/
└── python/
    └── exercises/
```

The `-p` option also prevents an error if the specified directory already exists as a directory.

For this reason, `mkdir -p` is particularly useful in automation scripts that prepare directory structures.

---

## Creating Files

### touch

The `touch` command updates a file's access and modification timestamps.

If the specified file does not exist, `touch` normally creates an empty file.

For example:

```bash
touch inventory.yaml
```

Creates an empty file named `inventory.yaml`, assuming it does not already exist.

Multiple files can be created using a single command:

```bash
touch script.py inventory.yaml router.j2
```

Verify the files:

```bash
ls -l
```

Example output:

```text
-rw-r--r-- 1 cisco cisco 0 Dec  1 10:00 inventory.yaml
-rw-r--r-- 1 cisco cisco 0 Dec  1 10:00 router.j2
-rw-r--r-- 1 cisco cisco 0 Dec  1 10:00 script.py
```

The size of each newly created file is zero bytes.

If the file already exists, `touch` updates its timestamps without deleting its existing contents.

Files can also be created using text editors such as gedit, nano, and vi, which are introduced on the next page.

---

## Displaying File Contents

Linux provides several commands for examining file contents.

### cat

The `cat` command concatenates files and writes their contents to standard output.

It is commonly used to display the contents of a text file.

For example:

```bash
cat /etc/hostname
```

Example output:

```text
host11
```

Display a system configuration file:

```bash
cat /etc/resolv.conf
```

Example output:

```text
nameserver 8.8.8.8
nameserver 1.1.1.1
```

Multiple files can be displayed sequentially:

```bash
cat R1.cfg R2.cfg
```

The contents of `R1.cfg` are displayed, followed by the contents of `R2.cfg`.

The `-n` option displays line numbers:

```bash
cat -n script.py
```

Example output:

```text
     1  hostname = "R1"
     2  print(hostname)
```

This can be useful when troubleshooting Python errors that reference specific line numbers.

### less

The `less` command displays file contents interactively, allowing the user to scroll through the file.

```bash
less R1.cfg
```

Unlike `cat`, `less` does not immediately print the entire file to the terminal.

This makes it useful for examining large configuration files, logs, and API responses.

| Key | Function |
|---|---|
| Up/Down arrow | Scroll through the file |
| Space | Move forward one page |
| `b` | Move backward one page |
| `g` | Move to the beginning of the file |
| `G` | Move to the end of the file |
| `/pattern` | Search forward for a pattern |
| `n` | Move to the next search result |
| `N` | Move to the previous search result |
| `q` | Exit |

For example, while viewing an IOS XE configuration file, enter:

```text
/router ospf
```

Then press Enter to search for the specified text pattern.

### head

The `head` command displays the beginning of a file.

By default, it displays the first 10 lines.

```bash
head R1.cfg
```

Display the first five lines:

```bash
head -n 5 R1.cfg
```

This is useful for quickly examining the beginning of large data files.

### tail

The `tail` command displays the end of a file.

By default, it displays the last 10 lines.

```bash
tail automation.log
```

Display the last 20 lines:

```bash
tail -n 20 automation.log
```

### Monitoring a File in Real Time

The `-f` (follow) option instructs `tail` to continue monitoring a file for newly appended data.

```bash
tail -f automation.log
```

New lines are displayed as they are written to the file.

This is particularly useful for monitoring:

- Automation script logs.
- Application logs.
- Diagnostic output.
- Telemetry collector logs.

Press `Ctrl+C` to stop monitoring the file.

### File Inspection Summary

| Command | Purpose |
|---|---|
| `cat file.txt` | Display the entire file |
| `cat -n file.txt` | Display contents with line numbers |
| `less file.txt` | View the file interactively |
| `head file.txt` | Display the first 10 lines |
| `head -n 5 file.txt` | Display the first five lines |
| `tail file.txt` | Display the last 10 lines |
| `tail -n 20 file.txt` | Display the last 20 lines |
| `tail -f file.txt` | Monitor newly appended data |

---

## Copying Files and Directories

### cp

The `cp` (copy) command copies files and directories.

The general syntax is:

```text
cp [options] source destination
```

### Copying a File

Create a copy of a configuration file:

```bash
cp R1.cfg R1-backup.cfg
```

The original file remains unchanged.

```text
R1.cfg
R1-backup.cfg
```

This is useful when preserving a configuration file before modifying it.

### Copying a File to a Directory

Assume the `backups` directory already exists.

```bash
cp R1.cfg backups/
```

Creates the following copy:

```text
backups/R1.cfg
```

The original `R1.cfg` remains in the current directory.

The filename can also be changed as part of the operation:

```bash
cp R1.cfg backups/R1-original.cfg
```

### Copying Multiple Files

Multiple source files can be copied into an existing destination directory:

```bash
cp R1.cfg R2.cfg R3.cfg backups/
```

### Copying Directories

The `-r` or `-R` option enables recursive copying.

For example, assuming `templates-backup` does not exist:

```bash
cp -r templates templates-backup
```

The directory and its contents are copied:

```text
templates/
├── router.j2
└── switch.j2

templates-backup/
├── router.j2
└── switch.j2
```

If the destination directory already exists, the source directory is normally copied into it instead.

### Preventing Unintentional Overwrites

By default, `cp` can overwrite an existing destination file.

The `-i` (interactive) option prompts for confirmation before overwriting a file:

```bash
cp -i R1.cfg R1-backup.cfg
```

Example prompt:

```text
cp: overwrite 'R1-backup.cfg'?
```

Enter `y` to confirm or `n` to decline.

The `-n` option prevents overwriting existing destination files:

```bash
cp -n R1.cfg R1-backup.cfg
```

### Common cp Options

| Option | Purpose |
|---|---|
| `-r` or `-R` | Recursively copy directories |
| `-i` | Prompt before overwriting |
| `-n` | Do not overwrite existing destination files |
| `-v` | Display information about copied files |
| `-p` | Preserve specified file attributes where possible |

---

## Moving and Renaming Files

### mv

The `mv` (move) command moves or renames files and directories.

The general syntax is:

```text
mv [options] source destination
```

### Renaming a File

```bash
mv script.py backup-config.py
```

The original filename no longer exists.

The file is now named:

```text
backup-config.py
```

Unlike `cp`, `mv` does not create an additional copy of the source file.

### Moving a File

Move a configuration file into an existing directory:

```bash
mv R1.cfg backups/
```

The file is now located at:

```text
backups/R1.cfg
```

It is no longer located in the original directory.

### Moving and Renaming Simultaneously

```bash
mv R1.cfg backups/R1-original.cfg
```

This moves the file into the `backups` directory and changes its name.

### Moving Directories

Directories can also be moved or renamed using `mv`.

For example, assuming `old-scripts` does not exist:

```bash
mv scripts old-scripts
```

Unlike `cp`, the `mv` command does not require a recursive option to move directories.

### Preventing Overwrites

As with `cp`, the `-i` option prompts before overwriting an existing destination file:

```bash
mv -i script.py backup-config.py
```

The `-n` option prevents overwriting an existing destination file:

```bash
mv -n script.py backup-config.py
```

### cp vs. mv

| Characteristic | cp | mv |
|---|---|---|
| Primary function | Copy | Move or rename |
| Original file remains | Yes | No, after a successful move |
| Can change filename | Yes | Yes |
| Can operate on directories | Yes | Yes |
| Recursive option required for directories | Yes | No |

---

## Deleting Files and Directories

### rm

The `rm` (remove) command deletes files.

For example:

```bash
rm R1-backup.cfg
```

Multiple files can be deleted using a single command:

```bash
rm R1.cfg R2.cfg R3.cfg
```

**Important:** Files deleted using `rm` are not normally moved to a graphical desktop's trash or recycle bin.

There is no standard undo operation.

### Interactive Deletion

The `-i` option prompts before removing each file:

```bash
rm -i R1.cfg
```

Example prompt:

```text
rm: remove regular file 'R1.cfg'?
```

### rmdir

The `rmdir` (remove directory) command deletes empty directories.

```bash
rmdir backups
```

If the directory contains files or subdirectories, the operation fails.

Example error:

```text
rmdir: failed to remove 'backups': Directory not empty
```

This makes `rmdir` a relatively safe way to remove directories that should be empty.

### Recursive Deletion

The `-r` option allows `rm` to remove directories and their contents recursively.

```bash
rm -r backups
```

This deletes the directory and everything within it.

For example:

```text
backups/
├── R1.cfg
├── R2.cfg
└── archive/
    └── R3.cfg
```

All of these entries are removed.

### Forced Deletion

The `-f` (force) option suppresses confirmation prompts and ignores nonexistent files.

```bash
rm -f R1.cfg
```

The `-r` and `-f` options are commonly combined:

```bash
rm -rf backups
```

This recursively removes the specified directory without confirmation prompts.

The command is useful in some automation workflows, but it must be used carefully.

For routine interactive file management, prefer `rm -i` or `rm -ri` when the consequences of deletion are uncertain.

### Deletion Summary

| Command | Purpose |
|---|---|
| `rm file.txt` | Delete a file |
| `rm -i file.txt` | Delete with confirmation |
| `rmdir directory` | Delete an empty directory |
| `rm -r directory` | Recursively delete a directory |
| `rm -ri directory` | Recursively delete with confirmation |
| `rm -f file.txt` | Delete without prompting |
| `rm -rf directory` | Recursively delete without prompting |

---

## Wildcards and Filename Expansion

The Linux shell supports **wildcards** that match filename patterns.

This functionality is commonly called **globbing** or **pathname expansion**.

Consider the following directory:

```text
R1.cfg
R2.cfg
R3.cfg
R10.cfg
SW1.cfg
inventory.yaml
script.py
```

### Asterisk (*)

The asterisk matches zero or more characters within a path component.

For example:

```bash
ls *.cfg
```

Output:

```text
R1.cfg  R10.cfg  R2.cfg  R3.cfg  SW1.cfg
```

Display configuration files whose names begin with `R`:

```bash
ls R*.cfg
```

Output:

```text
R1.cfg  R10.cfg  R2.cfg  R3.cfg
```

Copy all configuration files into an existing directory:

```bash
cp *.cfg backups/
```

### Question Mark (?)

The question mark matches exactly one character within a path component.

```bash
ls R?.cfg
```

Output:

```text
R1.cfg  R2.cfg  R3.cfg
```

`R10.cfg` does not match because there are two characters between `R` and `.cfg`.

### Character Sets ([])

Square brackets match one character from a specified set or range.

```bash
ls R[12].cfg
```

Output:

```text
R1.cfg  R2.cfg
```

A range can also be specified:

```bash
ls R[1-3].cfg
```

Output:

```text
R1.cfg  R2.cfg  R3.cfg
```

### How Wildcard Expansion Works

When the following command is entered:

```bash
cp R*.cfg backups/
```

The shell expands the wildcard before executing `cp`.

The resulting command is effectively:

```bash
cp R1.cfg R10.cfg R2.cfg R3.cfg backups/
```

The `cp` command receives the expanded filenames rather than the original wildcard expression.

If no filenames match, Bash normally leaves the unmatched pattern unchanged. The resulting command might then report that the specified file does not exist.

By default, shell wildcards do not match leading periods in filenames. For example, `*` does not normally include `.bashrc`.

### Wildcards vs. Regular Expressions

Shell wildcards should not be confused with regular expressions.

For example:

| Pattern | Shell Wildcard Meaning |
|---|---|
| `*` | Match zero or more characters |
| `?` | Match exactly one character |
| `[abc]` | Match one character from the specified set |

Regular expressions use some of the same symbols but assign different meanings to them.

Regular expressions are covered later in the Python and EEM sections.

### Safe Use of Wildcards

Before using a wildcard with a destructive command, verify which files match.

For example:

```bash
ls R*.cfg
```

After verifying the matching files, delete them if appropriate:

```bash
rm R*.cfg
```

This reduces the risk of accidentally deleting unintended files.

---

## Quoting Filenames and Paths

Linux filenames can contain spaces.

For example:

```text
router configuration.txt
```

However, the shell normally uses whitespace to separate command arguments.

The following command does not correctly identify the filename:

```bash
cat router configuration.txt
```

The shell interprets `router` and `configuration.txt` as separate arguments.

### Double Quotes

Enclose the filename in double quotes:

```bash
cat "router configuration.txt"
```

### Single Quotes

Single quotes can also be used:

```bash
cat 'router configuration.txt'
```

### Escape Characters

A backslash can escape the space:

```bash
cat router\ configuration.txt
```

All three commands identify the same file.

### Quoting and Shell Expansion

Single and double quotes both prevent wildcard expansion.

For example:

```bash
ls "*.cfg"
```

Attempts to list a file literally named `*.cfg`, rather than expanding the wildcard.

Double quotes allow variable expansion:

```bash
echo "$HOME"
```

Example output:

```text
/home/cisco
```

Single quotes prevent variable expansion:

```bash
echo '$HOME'
```

Output:

```text
$HOME
```

Quoting can also prevent tilde expansion. For example:

```bash
ls "~/ccie-automation"
```

Does not normally expand `~` to the home directory.

A suitable alternative is:

```bash
ls "$HOME/ccie-automation"
```

For automation files, it is generally convenient to avoid spaces in filenames and directory names.

For example:

```text
router-config.txt
router_config.txt
```

---

## Locating Files and Directories

### find

The `find` command searches a directory hierarchy for entries matching specified criteria.

The general syntax is:

```text
find starting-path expression
```

### Searching by Filename

Search the current directory and its subdirectories for a file named `inventory.yaml`:

```bash
find . -name "inventory.yaml"
```

Example output:

```text
./data-encoding/inventory.yaml
./labs/inventory.yaml
```

The `.` specifies the current directory as the starting location.

### Searching with Wildcards

Find all Python files within the current directory and its subdirectories:

```bash
find . -name "*.py"
```

Example output:

```text
./foundations/hello.py
./foundations/devices.py
./vmanage/get-inventory.py
```

The wildcard expression is quoted so that the shell does not expand it before passing it to `find`.

The `find` command performs the pattern matching itself.

### Searching the Home Directory

```bash
find ~ -name "*.yaml"
```

Searches the current user's home directory and its subdirectories.

### Searching by File Type

The `-type` option restricts results to a particular type of filesystem entry.

| Option | Type |
|---|---|
| `-type f` | Regular file |
| `-type d` | Directory |
| `-type l` | Symbolic link |

For example:

```bash
find . -type f -name "*.cfg"
```

Finds regular files ending in `.cfg`.

Find directories named `backups`:

```bash
find ~ -type d -name "backups"
```

### Case-Insensitive Searches

The `-iname` option performs case-insensitive filename matching.

```bash
find . -iname "*.yaml"
```

This can match filenames such as:

```text
inventory.yaml
INVENTORY.YAML
Inventory.Yaml
```

The `find` command is particularly useful when locating scripts, templates, and configuration files within a large lab directory.

---

## Locating Commands and Programs

The shell must determine where a command or executable program is located before executing it.

### PATH

The `PATH` environment variable contains a colon-separated list of directories searched for executable commands.

Display its current value:

```bash
echo "$PATH"
```

Example output:

```text
/usr/local/bin:/usr/bin:/bin
```

When the user enters:

```bash
python3
```

The shell can search the directories specified in `PATH` to locate the executable.

The shell may also recognize the command as a built-in command, alias, or function before searching for an executable file.

### which

The `which` command commonly displays the path of an executable found through `PATH`.

```bash
which python3
```

Example output:

```text
/usr/bin/python3
```

Other useful examples include:

```bash
which pip3
which curl
which nano
which gedit
```

### command -v

The shell's `command -v` mechanism can determine how a command is resolved.

```bash
command -v python3
```

Example output:

```text
/usr/bin/python3
```

It can also identify shell built-in commands:

```bash
command -v cd
```

Output:

```text
cd
```

Unlike `which`, `command -v` can recognize shell built-ins and other command types that are not ordinary executable files.

### type

In Bash, the `type` command describes how a command is interpreted.

For example:

```bash
type cd
```

Output:

```text
cd is a shell builtin
```

Another example:

```bash
type python3
```

Possible output:

```text
python3 is /usr/bin/python3
```

These commands are useful when troubleshooting missing programs or determining which Python installation is being used.

### Executing a File in the Current Directory

The current working directory is not normally included in `PATH` by default.

For example, if an executable named `backup.sh` exists within the current directory, entering:

```bash
backup.sh
```

Might produce a command-not-found error.

The following command explicitly specifies its location:

```bash
./backup.sh
```

The `./` prefix identifies the current directory.

The file must have the necessary execute permissions and be in a format that can be executed.

Python scripts can instead be passed directly to the Python interpreter:

```bash
python3 backup.py
```

In this case, the script does not need its own execute permission because Python opens and interprets the file.

Executable file permissions are covered on the next page.

---

## Identifying File Types

### file

The `file` command examines a file and attempts to identify its type.

For example:

```bash
file script.py
```

Possible output:

```text
script.py: Python script, ASCII text executable
```

Other examples:

```bash
file inventory.json
file capture.pcap
file router.cfg
```

The exact output depends on the file's contents and the installed version of the `file` utility.

This command is useful when the purpose or format of a file is unclear.

---

## Checking Disk Usage

Automation tasks can generate large numbers of configuration backups, diagnostic logs, and telemetry files.

Two useful commands are `df` and `du`.

### df

The `df` command displays filesystem storage usage and available space.

```bash
df -h
```

Example output:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        15G   11G  3.2G  78% /
tmpfs           1.9G     0  1.9G   0% /dev/shm
```

The `-h` option displays human-readable sizes.

This command is particularly useful when checking whether sufficient space remains on the Host VM or Guest Shell filesystem.

### du

The `du` command estimates storage usage by files and directories.

Display the total disk usage of a directory:

```bash
du -sh ~/ccie-automation
```

Example output:

```text
24M     /home/cisco/ccie-automation
```

The options perform the following functions:

- `-s`: Display a summary total.
- `-h`: Display human-readable sizes.

### df vs. du

| Command | Purpose |
|---|---|
| `df -h` | Display filesystem capacity, usage, and available space |
| `du -sh directory` | Display the estimated disk usage of a directory and its contents |

---

## Practical Example: Organizing Automation Files

Consider an automation workflow that generates router configurations from a YAML inventory and a Jinja template.

A suitable directory structure is:

```text
ccie-automation/
└── file-management-lab/
    ├── inventory/
    │   └── devices.yaml
    ├── templates/
    │   └── router.j2
    ├── scripts/
    │   └── generate.py
    ├── output/
    │   ├── R1.cfg
    │   └── R2.cfg
    └── backups/
```

### Step 1: Create the Directory Structure

Navigate to the home directory:

```bash
cd ~
```

Create the lab directory:

```bash
mkdir -p ccie-automation/file-management-lab
```

Navigate to the lab directory:

```bash
cd ccie-automation/file-management-lab
```

Create the required subdirectories:

```bash
mkdir -p inventory templates scripts output backups
```

Verify:

```bash
ls
```

Expected output:

```text
backups  inventory  output  scripts  templates
```

### Step 2: Create the Files

Create an inventory file:

```bash
touch inventory/devices.yaml
```

Create a Jinja template:

```bash
touch templates/router.j2
```

Create a Python script:

```bash
touch scripts/generate.py
```

Create two placeholder configuration files:

```bash
touch output/R1.cfg output/R2.cfg
```

These files are currently empty. Their contents will be introduced during subsequent automation tutorials.

### Step 3: Verify the Directory Structure

Use `ls -R` to recursively list the directory contents:

```bash
ls -R
```

Alternatively, locate all regular files:

```bash
find . -type f
```

Expected results, in an order that may vary:

```text
./inventory/devices.yaml
./templates/router.j2
./scripts/generate.py
./output/R1.cfg
./output/R2.cfg
```

### Step 4: Back Up Configuration Files

Copy both configuration files into the backup directory:

```bash
cp output/*.cfg backups/
```

Verify:

```bash
ls backups/
```

Expected output:

```text
R1.cfg  R2.cfg
```

### Step 5: Rename a Script

Rename the Python script:

```bash
mv scripts/generate.py scripts/generate-configs.py
```

Verify:

```bash
ls scripts/
```

Expected output:

```text
generate-configs.py
```

### Step 6: Remove Generated Files

Delete the placeholder configuration files from the output directory:

```bash
rm output/*.cfg
```

Verify:

```bash
ls output/
```

The output directory should now be empty.

Verify that the backup copies still exist:

```bash
ls backups/
```

Expected output:

```text
R1.cfg  R2.cfg
```

This example demonstrates how basic Linux file management commands can support a network automation workflow.

---

## Common Errors and Troubleshooting

### No Such File or Directory

Example:

```bash
cat inventory.yaml
```

Output:

```text
cat: inventory.yaml: No such file or directory
```

Possible causes include:

- The file does not exist.
- The current working directory is incorrect.
- The filename is misspelled.
- The filename capitalization is incorrect.
- The relative path is incorrect.

Verify the current working directory:

```bash
pwd
```

Display the directory contents:

```bash
ls -la
```

Search for the file:

```bash
find ~ -name "inventory.yaml"
```

### Permission Denied

Example:

```text
Permission denied
```

The current user might not have the required permissions to access or modify the file or directory.

Verify its permissions:

```bash
ls -l filename
```

For directory permissions:

```bash
ls -ld directory
```

The `-d` option displays information about the directory itself rather than its contents.

File permissions are explained on the next page.

Do not automatically use `sudo` whenever a permission error occurs. First determine why the operation is not permitted.

### Not a Directory

Example:

```bash
cd inventory.yaml
```

Output:

```text
bash: cd: inventory.yaml: Not a directory
```

The specified path refers to a file rather than a directory.

Use `ls -l` to identify the entry type.

### Is a Directory

Example:

```bash
cat scripts
```

Possible output:

```text
cat: scripts: Is a directory
```

The specified operation expects a file but was provided with a directory.

Use `ls` to display the directory contents instead.

### Directory Not Empty

Example:

```bash
rmdir backups
```

Output:

```text
rmdir: failed to remove 'backups': Directory not empty
```

Inspect the directory contents:

```bash
ls -la backups/
```

If the directory and its contents are no longer required, they can be removed using `rm -r`.

### Command Not Found

Example:

```text
bash: python3: command not found
```

Possible causes include:

- The program is not installed.
- The command is misspelled.
- The executable is not located in a directory included in `PATH`.

Use the following commands to investigate:

```bash
command -v python3
echo "$PATH"
```

### No Space Left on Device

This error can occur when there is insufficient available storage.

Check filesystem usage:

```bash
df -h
```

Check the storage usage of the automation directory:

```bash
du -sh ~/ccie-automation
```

If sufficient storage appears to be available, inode exhaustion is another possible cause. Inode availability can be checked with `df -i`.

---

## Command Reference

The following commands cover the primary Linux filesystem and file management operations required throughout this curriculum.

| Task | Command |
|---|---|
| Display current directory | `pwd` |
| Change directory | `cd directory` |
| Navigate to the parent directory | `cd ..` |
| Navigate to the home directory | `cd` |
| Navigate to the previous directory | `cd -` |
| List directory contents | `ls` |
| Display detailed directory contents | `ls -l` |
| Include hidden files | `ls -a` |
| Display detailed contents and hidden files | `ls -la` |
| Display human-readable file sizes | `ls -lh` |
| Create a directory | `mkdir directory` |
| Create missing parent directories | `mkdir -p path` |
| Create an empty file | `touch file` |
| Display file contents | `cat file` |
| View a file interactively | `less file` |
| Display the first N lines | `head -n N file` |
| Display the last N lines | `tail -n N file` |
| Monitor appended file contents | `tail -f file` |
| Copy a file | `cp source destination` |
| Recursively copy a directory | `cp -r source destination` |
| Move or rename a file | `mv source destination` |
| Delete a file | `rm file` |
| Delete an empty directory | `rmdir directory` |
| Recursively delete a directory | `rm -r directory` |
| Search for files | `find . -name "pattern"` |
| Locate an executable | `which command` |
| Determine how a command is resolved | `command -v command` |
| Display command search paths | `echo "$PATH"` |
| Identify file type | `file filename` |
| Display filesystem storage usage | `df -h` |
| Display directory storage usage | `du -sh directory` |

---

## Practice Exercises

Perform the following exercises on the CCIE EI Host VM or another Linux workstation.

Use a dedicated practice directory so that existing automation files are not modified or deleted.

### Exercise 1: Directory Navigation

Perform the following tasks:

1. Navigate to the home directory.
2. Display the current working directory.
3. Navigate to `/etc`.
4. Display the current working directory.
5. Return to the previous directory without specifying its path.

<details>
<summary>Show Solution</summary>

```bash
cd ~
pwd
cd /etc
pwd
cd -
```

</details>

### Exercise 2: Absolute and Relative Paths

Assume the current working directory is:

```text
/home/cisco/ccie-automation/scripts
```

Identify the absolute path represented by each of the following relative paths:

```text
./generate.py
../inventory/devices.yaml
../../notes.txt
~/backup.cfg
```

Assume the current user's home directory is `/home/cisco`.

<details>
<summary>Show Solution</summary>

| Relative or Home-Based Path | Absolute Path |
|---|---|
| `./generate.py` | `/home/cisco/ccie-automation/scripts/generate.py` |
| `../inventory/devices.yaml` | `/home/cisco/ccie-automation/inventory/devices.yaml` |
| `../../notes.txt` | `/home/cisco/notes.txt` |
| `~/backup.cfg` | `/home/cisco/backup.cfg` |

</details>

### Exercise 3: Directory and File Creation

Create the following directory structure within the home directory:

```text
filesystem-practice/
├── configs/
│   ├── R1.cfg
│   ├── R2.cfg
│   └── R3.cfg
├── scripts/
│   └── backup.py
└── backups/
```

Use Linux commands rather than the graphical file manager.

<details>
<summary>Show Solution</summary>

```bash
cd ~
mkdir -p filesystem-practice
cd filesystem-practice

mkdir -p configs scripts backups

touch configs/R1.cfg configs/R2.cfg configs/R3.cfg
touch scripts/backup.py

ls -R
```

</details>

### Exercise 4: File Copying and Renaming

Using the directory structure from Exercise 3:

1. Copy all `.cfg` files into the `backups` directory using a single command.
2. Rename `backup.py` to `backup-configs.py`.
3. Display the contents of the `backups` and `scripts` directories.

<details>
<summary>Show Solution</summary>

```bash
cd ~/filesystem-practice

cp configs/*.cfg backups/
mv scripts/backup.py scripts/backup-configs.py

ls backups/
ls scripts/
```

Expected output:

```text
R1.cfg  R2.cfg  R3.cfg
backup-configs.py
```

</details>

### Exercise 5: File Inspection

Perform the following tasks:

1. Display the entire contents of `/etc/os-release`.
2. Display the first five lines of `/etc/os-release`.
3. Display the last three lines of `/etc/os-release`.
4. Open `/etc/os-release` in an interactive file viewer.
5. Exit the file viewer.

<details>
<summary>Show Solution</summary>

```bash
cat /etc/os-release
head -n 5 /etc/os-release
tail -n 3 /etc/os-release
less /etc/os-release
```

Press `q` to exit `less`.

</details>

### Exercise 6: Finding Files

Using the directory structure from Exercises 3 and 4:

1. Find all `.cfg` files, including those in subdirectories.
2. Find all `.py` files.
3. Find all directories named `backups`.

<details>
<summary>Show Solution</summary>

```bash
cd ~/filesystem-practice

find . -type f -name "*.cfg"
find . -type f -name "*.py"
find . -type d -name "backups"
```

</details>

### Exercise 7: Wildcard Matching

Assume a directory contains the following files:

```text
R1.cfg
R2.cfg
R10.cfg
SW1.cfg
inventory.yaml
script.py
```

Identify which filenames match each pattern:

```text
*.cfg
R*.cfg
R?.cfg
R[12].cfg
*.py
```

<details>
<summary>Show Solution</summary>

| Pattern | Matching Files |
|---|---|
| `*.cfg` | `R1.cfg`, `R2.cfg`, `R10.cfg`, `SW1.cfg` |
| `R*.cfg` | `R1.cfg`, `R2.cfg`, `R10.cfg` |
| `R?.cfg` | `R1.cfg`, `R2.cfg` |
| `R[12].cfg` | `R1.cfg`, `R2.cfg` |
| `*.py` | `script.py` |

</details>

### Exercise 8: Locating Programs

Determine the locations of the following executable programs:

- Python 3.
- curl.
- nano.
- gedit.

Also display the directories searched by the shell when locating executable programs.

<details>
<summary>Show Solution</summary>

```bash
command -v python3
command -v curl
command -v nano
command -v gedit

echo "$PATH"
```

The exact executable paths depend on the Linux environment.

A missing result might indicate that the specified program is not installed or is not accessible through the current command search path.

</details>

### Exercise 9: File and Directory Removal

Using the `filesystem-practice` directory created in the previous exercises:

1. Delete `R1.cfg` from the `configs` directory without deleting its backup.
2. Verify that the backup still exists.
3. Delete the remaining configuration files from `configs`.
4. Remove the now-empty `configs` directory.

<details>
<summary>Show Solution</summary>

```bash
cd ~/filesystem-practice

rm configs/R1.cfg
ls backups/R1.cfg

rm configs/*.cfg
rmdir configs
```

The files within `backups` remain unchanged.

</details>

### Exercise 10: Comprehensive File Management

Perform the following tasks:

1. Create a directory named `network-lab` within your home directory.
2. Create three subdirectories named `scripts`, `data`, and `output`.
3. Create an empty Python script named `inventory.py` within `scripts`.
4. Create an empty JSON file named `devices.json` within `data`.
5. Create two empty configuration files named `R1.cfg` and `R2.cfg` within `output`.
6. Copy the `output` directory to a new directory named `output-backup`.
7. Find all `.cfg` files within `network-lab`.
8. Display the total disk usage of `network-lab`.

<details>
<summary>Show Solution</summary>

```bash
mkdir -p ~/network-lab
cd ~/network-lab

mkdir -p scripts data output

touch scripts/inventory.py
touch data/devices.json
touch output/R1.cfg output/R2.cfg

cp -r output output-backup

find . -type f -name "*.cfg"
du -sh .
```

Assuming `output-backup` did not already exist, the resulting directory structure is:

```text
network-lab/
├── data/
│   └── devices.json
├── scripts/
│   └── inventory.py
├── output/
│   ├── R1.cfg
│   └── R2.cfg
└── output-backup/
    ├── R1.cfg
    └── R2.cfg
```

</details>

---

## Key Concepts

- The Linux filesystem hierarchy begins at the root directory (`/`).
- Absolute paths begin with `/` and identify locations independently of the current working directory.
- Relative paths are interpreted relative to the current working directory.
- `.` represents the current directory, while `..` represents the parent directory.
- The shell expands `~` to the current user's home directory.
- `pwd` displays the current working directory.
- `cd` changes the current working directory.
- `ls` displays directory contents.
- `ls -l` displays additional file information.
- `ls -a` includes hidden entries.
- `mkdir` creates directories, and `mkdir -p` creates missing parent directories.
- `touch` updates file timestamps and normally creates an empty file if the specified file does not exist.
- `cat`, `less`, `head`, and `tail` display file contents in different ways.
- `tail -f` monitors newly appended file contents.
- `cp` copies files and directories.
- `mv` moves or renames files and directories.
- `rm` deletes files, while `rmdir` removes empty directories.
- `rm -r` recursively deletes directories and their contents.
- Files deleted using `rm` are not normally moved to a trash directory.
- Shell wildcards allow multiple filenames to be matched using patterns.
- Quoting prevents the shell from interpreting spaces as argument separators.
- `find` searches directory hierarchies for matching filesystem entries.
- The `PATH` environment variable defines directories searched for executable commands.
- `which` and `command -v` can help locate executable programs.
- `df` displays filesystem storage usage, while `du` estimates file and directory storage usage.
- Organizing automation scripts, input data, templates, and generated configurations into directories simplifies development and troubleshooting.