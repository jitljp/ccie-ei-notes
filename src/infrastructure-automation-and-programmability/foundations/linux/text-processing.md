# Pipes, Redirection, and Text Processing

Linux allows commands to be combined and their input and output to be redirected.

These capabilities are useful for network automation tasks such as:

- Saving the output of Python scripts.
- Filtering command output.
- Searching configuration files and logs.
- Troubleshooting automation scripts.

Advanced Linux text processing and shell scripting are not the focus of CCIE EI. This page introduces the fundamental commands and concepts that are useful when working in a Linux automation environment.

---

## Standard Input, Output, and Error

Linux processes commonly use three standard data streams.

| Stream | Abbreviation | File Descriptor | Default Source/Destination |
|---|---|---:|---|
| Standard input | stdin | 0 | Terminal input |
| Standard output | stdout | 1 | Terminal display |
| Standard error | stderr | 2 | Terminal display |

```text
              +---------+
stdin (0) --->|         |---> stdout (1)
              | Process |
              |         |---> stderr (2)
              +---------+
```

- **stdin:** Provides input to a command.
- **stdout:** Carries normal command output.
- **stderr:** Typically carries error messages and diagnostic information.

Although stdout and stderr are normally displayed in the same terminal, they are separate streams and can be redirected independently.

---

## echo

The `echo` command displays text.

```bash
echo "Hello, network automation!"
```

Output:

```text
Hello, network automation!
```

It can also display the value of a variable.

For example:

```bash
echo "$HOME"
```

Example output:

```text
/home/cisco
```

By default, `echo` appends a newline to its output.

---

## Output Redirection

Output redirection allows command output to be written to a file instead of being displayed in the terminal.

### Overwriting a File

The `>` operator redirects stdout to a file.

```bash
echo "hostname R1" > R1.cfg
```

Verify:

```bash
cat R1.cfg
```

Output:

```text
hostname R1
```

If the destination file does not exist, it is created.

If the destination file already exists, its contents are overwritten.

For example:

```bash
echo "hostname R1" > device.cfg
echo "hostname R2" > device.cfg
cat device.cfg
```

Output:

```text
hostname R2
```

### Appending to a File

The `>>` operator appends stdout to a file without overwriting its existing contents.

```bash
echo "R1" > devices.txt
echo "R2" >> devices.txt
echo "R3" >> devices.txt
```

Verify:

```bash
cat devices.txt
```

Output:

```text
R1
R2
R3
```

If the destination file does not exist, it is created.

### Saving Python Script Output

Redirect the output of a Python script to a file:

```bash
python3 script.py > output.txt
```

Alternatively, append the output to an existing file:

```bash
python3 script.py >> output.txt
```

### Important Consideration

The shell normally truncates the destination file before executing the command.

Therefore, do not redirect a command's output to its own input file.

For example, the following command destroys the existing contents of `R1.cfg`:

```bash
cat R1.cfg > R1.cfg
```

---

## Standard Error Redirection

The `>` and `>>` operators redirect stdout, not stderr.

To redirect stderr, explicitly specify file descriptor 2.

### Redirecting stderr

```bash
python3 script.py 2> errors.txt
```

Normal output is displayed in the terminal, but stderr is written to `errors.txt`.

To append stderr instead of overwriting the file:

```bash
python3 script.py 2>> errors.txt
```

### Separating stdout and stderr

```bash
python3 script.py > output.txt 2> errors.txt
```

This redirects:

- stdout to `output.txt`.
- stderr to `errors.txt`.

### Combining stdout and stderr

```bash
python3 script.py > output.log 2>&1
```

The redirections are processed from left to right.

1. `> output.log` redirects stdout to `output.log`.
2. `2>&1` redirects stderr to the destination currently associated with stdout.

Both streams are therefore written to the same file.

Bash also supports the following shorthand:

```bash
python3 script.py &> output.log
```

To append both streams:

```bash
python3 script.py >> output.log 2>&1
```

---

## Discarding Output

The `/dev/null` special device discards all data written to it.

For example, discard stdout:

```bash
python3 script.py > /dev/null
```

Discard stderr:

```bash
python3 script.py 2> /dev/null
```

Discard both stdout and stderr:

```bash
python3 script.py > /dev/null 2>&1
```

Alternatively, in Bash:

```bash
python3 script.py &> /dev/null
```

Avoid unnecessarily discarding error messages when troubleshooting automation scripts.

---

## Input Redirection

The `<` operator redirects stdin from a file.

For example:

```bash
cat < devices.txt
```

Output:

```text
R1
R2
R3
```

Compare the following commands:

```bash
cat devices.txt
```

```bash
cat < devices.txt
```

Both display the file's contents, but they operate differently.

- In the first command, the filename is passed to `cat` as an argument.
- In the second command, the shell provides the file's contents to `cat` through stdin.

---

## Redirection Summary

| Operator | Function |
|---|---|
| `>` | Redirect stdout (overwrite) |
| `>>` | Redirect stdout (append) |
| `2>` | Redirect stderr (overwrite) |
| `2>>` | Redirect stderr (append) |
| `2>&1` | Redirect stderr to the current stdout destination |
| `&>` | Redirect both stdout and stderr (Bash) |
| `<` | Redirect stdin from a file |

---

## Pipes

The pipe operator (`|`) connects the stdout of one command to the stdin of another command.

```bash
command1 | command2
```

```text
+----------+                  +----------+
| command1 |----------------->| command2 |
+----------+  stdout / stdin  +----------+
```

This allows commands to be combined to process data.

### Example: Paging Command Output

```bash
ls -l /etc | less
```

The output of `ls -l /etc` is passed to `less`, allowing it to be viewed interactively.

Press `q` to exit.

### Example: Filtering Command Output

```bash
ip route | grep default
```

Example output:

```text
default via 192.0.2.1 dev eth0
```

The output of `ip route` is passed to `grep`, which displays only matching lines.

### Pipes and Redirection

Pipes and redirection can be combined.

```bash
ip route | grep default > default-route.txt
```

The routing table is filtered, and the resulting output is saved to a file.

### Pipes and stderr

A normal pipe transfers stdout, not stderr.

To pass both stdout and stderr through a pipe:

```bash
python3 script.py 2>&1 | less
```

Bash also supports the following shorthand:

```bash
python3 script.py |& less
```

---

## grep

The `grep` command displays lines of text matching a specified pattern.

It is particularly useful for searching configuration files, logs, and command output.

### Basic Usage

Consider the following configuration file (`R1.cfg`):

```text
hostname R1
!
interface GigabitEthernet1
 description WAN
 ip address 192.0.2.1 255.255.255.0
!
interface GigabitEthernet2
 description LAN
 ip address 10.1.1.1 255.255.255.0
!
router ospf 1
 router-id 1.1.1.1
!
```

Display all lines containing `interface`:

```bash
grep "interface" R1.cfg
```

Output:

```text
interface GigabitEthernet1
interface GigabitEthernet2
```

### Filtering Command Output

The grep command can also receive input through a pipe.

```bash
ip address | grep inet
```

This is conceptually similar to the Cisco IOS XE `| include` output modifier.

### Case-Insensitive Matching

By default, grep performs case-sensitive matching.

Use the `-i` option to ignore case:

```bash
grep -i "wan" R1.cfg
```

Output:

```text
 description WAN
```

### Inverting Matches

The `-v` option displays lines that do not match the specified pattern.

```bash
grep -v "^!" R1.cfg
```

This displays the configuration without lines beginning with `!`.

It is conceptually similar to the Cisco IOS XE `| exclude` output modifier.

### Displaying Line Numbers

The `-n` option displays the line number associated with each matching line.

```bash
grep -n "interface" R1.cfg
```

Output:

```text
3:interface GigabitEthernet1
7:interface GigabitEthernet2
```

### Counting Matching Lines

The `-c` option counts matching lines.

```bash
grep -c "interface" R1.cfg
```

Output:

```text
2
```

### Recursive Searching

The `-r` option searches files recursively within a directory.

```bash
grep -r "router ospf" .
```

This searches files in the current directory and its subdirectories.

Combine `-r` and `-n` to also display line numbers:

```bash
grep -rn "router ospf" .
```

### Displaying Surrounding Lines

The following options display additional lines surrounding each match.

| Option | Function |
|---|---|
| `-A N` | Display N lines after the match |
| `-B N` | Display N lines before the match |
| `-C N` | Display N lines before and after the match |

For example:

```bash
grep -A 2 "^interface GigabitEthernet1" R1.cfg
```

Output:

```text
interface GigabitEthernet1
 description WAN
 ip address 192.0.2.1 255.255.255.0
```

Unlike the Cisco IOS XE `| section` modifier, grep does not understand the configuration hierarchy.

It simply displays the specified number of surrounding lines.

---

## grep Patterns

By default, grep interprets patterns as regular expressions.

Two particularly useful regular expression anchors are:

| Symbol | Meaning |
|---|---|
| `^` | Beginning of a line |
| `$` | End of a line |

For example, match lines beginning with `interface`:

```bash
grep "^interface" R1.cfg
```

Match lines ending with `LAN`:

```bash
grep "LAN$" R1.cfg
```

Match empty lines:

```bash
grep "^$" R1.cfg
```

More advanced regular expressions are covered in [Regular Expressions](../python/regex.md).

### Fixed-String Matching

The `-F` option interprets the pattern as literal text rather than a regular expression.

This is useful when searching for IP addresses because the period (`.`) has a special meaning in regular expressions.

```bash
grep -F "192.0.2.1" R1.cfg
```

Fixed-string matching still permits substring matches.

### Matching Multiple Patterns

The `-E` option enables extended regular expressions.

For example, display lines containing either `ERROR` or `WARNING`:

```bash
grep -E "ERROR|WARNING" events.log
```

The pipe symbol within the quoted pattern represents alternation (OR), not a shell pipeline.

### grep Summary

| Option | Function |
|---|---|
| `-i` | Ignore case |
| `-v` | Display nonmatching lines |
| `-n` | Display line numbers |
| `-c` | Count matching lines |
| `-r` | Search recursively |
| `-A N` | Display N lines after the match |
| `-B N` | Display N lines before the match |
| `-C N` | Display N surrounding lines |
| `-F` | Match literal text |
| `-E` | Use extended regular expressions |

---

## tee

The `tee` command copies its stdin to both stdout and one or more files.

For example:

```bash
ip route | tee routes.txt
```

The routing table is displayed in the terminal and simultaneously saved to `routes.txt`.

```text
              +-----+----> Terminal
ip route ---->| tee |
              +-----+----> routes.txt
```

By default, tee overwrites the destination file.

Use the `-a` option to append instead:

```bash
ip route | tee -a routes.txt
```

### Saving Python Script Output

The tee command is useful when monitoring an automation script while simultaneously saving its output.

```bash
python3 script.py | tee output.log
```

To also save error messages:

```bash
python3 script.py 2>&1 | tee output.log
```

---

## Command Exit Status

Linux commands return a numeric **exit status** when they terminate.

By convention:

- `0` indicates success.
- A nonzero value indicates failure or another command-specific result.

The `$?` shell variable contains the exit status of the most recently completed foreground command or pipeline.

For example:

```bash
ls R1.cfg
echo $?
```

Example output:

```text
R1.cfg
0
```

Attempt to display a nonexistent file:

```bash
ls nonexistent.txt
echo $?
```

Example output:

```text
ls: cannot access 'nonexistent.txt': No such file or directory
2
```

The exact meaning of a nonzero exit status depends on the command.

For example, grep returns 1 when no matching lines are found.

---

## Combining Commands

The shell supports several operators for executing multiple commands.

### Sequential Execution

The semicolon (`;`) separates commands.

```bash
command1; command2
```

The second command executes after the first command finishes, regardless of its exit status.

For example:

```bash
echo "R1"; echo "R2"
```

Output:

```text
R1
R2
```

### Conditional Execution with &&

The `&&` operator executes the second command only if the first command succeeds (returns 0).

```bash
command1 && command2
```

For example:

```bash
mkdir -p backups && cp R1.cfg backups/
```

The file is copied only if the directory creation command succeeds.

### Conditional Execution with ||

The `||` operator executes the second command only if the first command returns a nonzero exit status.

```bash
command1 || command2
```

For example:

```bash
ping -c 1 192.0.2.1 || echo "Ping failed"
```

The message is displayed only if the ping command fails.

### Operator Summary

| Operator | Function |
|---|---|
| `;` | Execute commands sequentially |
| `&&` | Execute the next command only after success |
| `\|\|` | Execute the next command only after a nonzero exit status |
| `\|` | Connect the stdout of one command to the stdin of another |
| `&` | Execute a command asynchronously (in the background) |

---

## Text Processing and Structured Data

Linux text-processing utilities are useful for examining plain text files and command output.

However, structured data formats such as JSON, XML, and YAML should generally be processed using appropriate parsers.

For example, Python provides a built-in utility for validating and formatting JSON files:

```bash
python3 -m json.tool inventory.json
```

Save the formatted JSON to a separate file:

```bash
python3 -m json.tool inventory.json > formatted.json
```

More complex data extraction and manipulation will be performed using Python throughout this curriculum.

---

## Command Reference

| Task | Command |
|---|---|
| Display text | `echo "text"` |
| Redirect stdout | `command > file` |
| Append stdout | `command >> file` |
| Redirect stderr | `command 2> file` |
| Redirect stdout and stderr | `command > file 2>&1` |
| Discard stdout | `command > /dev/null` |
| Discard stderr | `command 2> /dev/null` |
| Redirect stdin from a file | `command < file` |
| Connect two commands | `command1 \| command2` |
| Display and save output | `command \| tee file` |
| Display and append output | `command \| tee -a file` |
| Search for matching lines | `grep "pattern" file` |
| Exclude matching lines | `grep -v "pattern" file` |
| Count matching lines | `grep -c "pattern" file` |
| Search recursively | `grep -r "pattern" directory` |
| Display previous exit status | `echo $?` |
| Execute after success | `command1 && command2` |
| Execute after failure | `command1 \|\| command2` |

---

## Practice Exercises

Create a practice directory:

```bash
mkdir -p ~/ccie-automation/foundations/text-processing
cd ~/ccie-automation/foundations/text-processing
```

### Exercise 1: Output Redirection

Using separate echo commands, create a file named `devices.txt` containing:

```text
R1
R2
R3
```

<details>
<summary>Show Solution</summary>

```bash
echo "R1" > devices.txt
echo "R2" >> devices.txt
echo "R3" >> devices.txt
```

Verify:

```bash
cat devices.txt
```

</details>

### Exercise 2: Standard Error Redirection

Attempt to display a nonexistent file using cat.

Redirect the error message to `errors.txt`.

<details>
<summary>Show Solution</summary>

```bash
cat nonexistent.txt 2> errors.txt
```

Verify:

```bash
cat errors.txt
```

</details>

### Exercise 3: Filtering Command Output

Display only lines containing `inet` in the output of `ip address`.

<details>
<summary>Show Solution</summary>

```bash
ip address | grep inet
```

</details>

### Exercise 4: Filtering a Configuration File

Create a file named `R1.cfg` containing:

```text
hostname R1
!
interface GigabitEthernet1
 description WAN
!
interface GigabitEthernet2
 description LAN
!
router ospf 1
```

Perform the following tasks:

1. Display lines beginning with `interface`.
2. Count the number of interface declarations.
3. Display lines that do not begin with `!`.
4. Display the GigabitEthernet1 interface declaration and the following line.

<details>
<summary>Show Solution</summary>

```bash
grep "^interface" R1.cfg
grep -c "^interface" R1.cfg
grep -v "^!" R1.cfg
grep -A 1 "^interface GigabitEthernet1" R1.cfg
```

</details>

### Exercise 5: Saving and Displaying Output

Display the Linux routing table and simultaneously save it to `routes.txt`.

<details>
<summary>Show Solution</summary>

```bash
ip route | tee routes.txt
```

Verify:

```bash
cat routes.txt
```

</details>

### Exercise 6: Python Script Output

Create a Python script named `test.py` containing:

```python
print("Hello, network automation!")
```

Perform the following tasks:

1. Execute the script and redirect stdout to `output.txt`.
2. Execute the script and append stdout to `output.txt`.
3. Execute the script and redirect both stdout and stderr to `output.log`.
4. Execute the script, displaying and saving both stdout and stderr.

<details>
<summary>Show Solution</summary>

```bash
python3 test.py > output.txt
python3 test.py >> output.txt
python3 test.py > output.log 2>&1
python3 test.py 2>&1 | tee output.log
```

</details>

### Exercise 7: Conditional Execution

Create a directory named `backups` and copy `R1.cfg` into it using a single command line.

The copy operation should only execute if the directory creation operation succeeds.

<details>
<summary>Show Solution</summary>

```bash
mkdir -p backups && cp R1.cfg backups/
```

</details>

---

## Key Concepts

- stdin, stdout, and stderr use file descriptors 0, 1, and 2, respectively.
- The `>` operator redirects stdout and overwrites the destination file.
- The `>>` operator redirects stdout and appends to the destination file.
- The `2>` operator redirects stderr.
- The `2>&1` expression redirects stderr to the current stdout destination.
- The `/dev/null` device discards data written to it.
- The `<` operator redirects stdin from a file.
- The pipe operator (`|`) connects stdout of one command to stdin of another.
- A normal pipe does not transfer stderr.
- The `grep` command displays lines matching a specified pattern.
- The `tee` command copies input to stdout and one or more files.
- Commands return an exit status, which can be examined using `$?`.
- The `&&` operator executes the next command only after success.
- The `||` operator executes the next command only after a nonzero exit status.
- Complex data extraction and manipulation can be performed using Python instead of advanced Linux text-processing utilities.