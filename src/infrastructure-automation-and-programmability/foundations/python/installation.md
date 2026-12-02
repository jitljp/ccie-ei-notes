# Python Installation and Script Execution

Python programs require a Python interpreter in order to execute.

This page covers verifying and installing Python, executing Python code interactively, and creating and executing Python scripts from a Linux environment.

The CCIE EI Host VM is used as the primary execution environment throughout this section, but the same procedures apply to most Linux distributions.

---

## Verifying Python Installation

Python 3 is already installed on the CCIE EI Host VM and many general-purpose Linux distributions.

Display the installed Python version:

```bash
python3 --version
```

Example output:

```text
Python 3.11.2
```

The actual version depends on the operating system and installed software.

Identify the location of the Python interpreter:

```bash
which python3
```

Example output:

```text
/usr/bin/python3
```

Some systems also provide a `python` command.

```bash
python --version
```

Depending on the system, `python` might execute Python 2, execute Python 3, or not be available.

Unless otherwise specified, this book uses `python3` to explicitly select Python 3.

---

## Installing Python

If Python 3 is not installed, it can be installed using the operating system's package manager.

On Debian-based distributions, including Ubuntu:

```bash
sudo apt update
sudo apt install python3
```

Verify the installation:

```bash
python3 --version
```

It is also useful to have the following packages available:

```bash
sudo apt install python3-pip python3-venv
```

| Package | Purpose |
|---|---|
| `python3` | Python 3 interpreter |
| `python3-pip` | Python package installer |
| `python3-venv` | Support for creating Python virtual environments |

Python packages and virtual environments are covered in [pip and Virtual Environments](pip-venv.md).

There is generally no need to reinstall or upgrade Python on the CCIE EI Host VM if the existing interpreter supports the required scripts.

Avoid unnecessarily replacing the system Python installation, because operating system utilities might depend on it.

---

## Python Interactive Mode

Python provides an interactive execution environment commonly called a **REPL** (Read-Evaluate-Print Loop).

The REPL allows Python code to be entered and executed directly.

Start the Python interpreter without specifying a script:

```bash
python3
```

Example output:

```text
Python 3.11.2
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

The `>>>` prompt indicates that the Python interpreter is ready to accept Python code.

For example:

```text
>>> print("Hello, world!")
Hello, world!
>>> 10 + 20
30
>>> hostname = "R1"
>>> print(hostname)
R1
```

Interactive mode maintains the current state of the Python session.

For example, after assigning a value to the variable `hostname`, the variable remains available until the session ends or the variable is deleted.

### Multiline Code

Some Python statements require multiple lines.

For example:

```text
>>> for device in ["R1", "R2", "R3"]:
...     print(device)
...
R1
R2
R3
```

The `...` prompt indicates that the interpreter is waiting for additional input.

Enter a blank line to complete the multiline statement.

The syntax of `for` loops is covered later in this section.

### Exiting Interactive Mode

To exit the Python interpreter:

```python
exit()
```

Alternatively, press **Ctrl+D** at the Python prompt on Linux.

The Linux shell prompt is displayed again.

Interactive mode is particularly useful for:

- Testing Python expressions.
- Experimenting with unfamiliar syntax.
- Testing string methods.
- Examining data structures.
- Testing individual portions of a script.

Code entered interactively is not automatically saved as a reusable Python script.

---

## Executing Python Scripts

A **Python script** is a text file containing Python code.

Python script filenames conventionally use the `.py` extension.

Create a directory for Python practice exercises:

```bash
mkdir -p ~/ccie-automation/foundations/python
cd ~/ccie-automation/foundations/python
```

Create a file named `hello.py` using a text editor:

```bash
nano hello.py
```

Enter the following code:

```python
print("Hello, network automation!")
```

Save and close the file.

Execute the script:

```bash
python3 hello.py
```

Output:

```text
Hello, network automation!
```

The Python interpreter reads and executes the code contained in `hello.py`.

After the script finishes executing, control returns to the Linux shell.

### Script Execution Order

Consider the following script:

```python
print("Starting script")
print("Checking R1")
print("Checking R2")
print("Script completed")
```

Output:

```text
Starting script
Checking R1
Checking R2
Script completed
```

In a simple script, statements execute sequentially from top to bottom.

However, programming constructs such as conditional statements, loops, and functions can modify the flow of execution.

### Specifying the Script Location

If the script is located in the current directory, its filename is sufficient:

```bash
python3 hello.py
```

A relative path can also be specified:

```bash
python3 scripts/hello.py
```

Alternatively, specify an absolute path:

```bash
python3 /home/cisco/ccie-automation/foundations/python/hello.py
```

The path must identify an existing, readable Python script.

Note that executing a script using an absolute path does not change the current working directory.

This distinction becomes important when scripts read or write files using relative paths.

---

## Executing Python Code from the Linux Shell

The `-c` option executes Python code supplied directly on the command line.

```bash
python3 -c "print('Hello, world!')"
```

Output:

```text
Hello, world!
```

Multiple statements can be separated by semicolons:

```bash
python3 -c "hostname = 'R1'; print(hostname)"
```

Output:

```text
R1
```

The `-c` option is useful for quickly testing Python functionality without creating a script or entering interactive mode.

For example, verify that the `requests` package can be imported and display its version:

```bash
python3 -c "import requests; print(requests.__version__)"
```

If the package is unavailable to the selected interpreter, Python reports a `ModuleNotFoundError`.

---

## Executing Python Modules

The `-m` option executes a Python module as a program.

For example:

```bash
python3 -m pip --version
```

This executes the `pip` module using the specified Python interpreter.

Using `python3 -m pip` rather than simply `pip` helps ensure that the package installer is associated with the intended Python interpreter.

Another useful example is starting a simple HTTP server:

```bash
python3 -m http.server 8000
```

This starts an HTTP server listening on TCP port 8000 and serves files from the current working directory.

By default, the server listens on all available interfaces. Only use it from a directory containing files that are appropriate to share, and in a trusted lab environment.

Press **Ctrl+C** to terminate the server.

Not all Python modules are designed to be executed directly using `-m`.

Modules and packages are covered in more detail in [Modules, Imports, and Packages](modules.md).

---

## Direct Script Execution

As introduced in [File Permissions, Text Editors, and Package Installation](../linux/system-basics.md), Python scripts can also be executed directly from the Linux shell.

Add a **shebang** as the first line of the script:

```python
#!/usr/bin/env python3

print("Hello, network automation!")
```

The shebang instructs Linux to use the Python 3 interpreter located through the environment's `PATH`.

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

Both execution methods are now supported:

```bash
python3 hello.py
./hello.py
```

| Requirement | `python3 hello.py` | `./hello.py` |
|---|---|---|
| Python interpreter | Required | Required |
| Read permission | Required | Required |
| Execute permission on the script | Not required | Required |
| Shebang | Not required | Normally required |

Executing scripts using `python3 script.py` is generally sufficient for CCIE EI automation tasks and is the primary method used throughout this book.

---

## Terminating Python Programs

A Python script might continue running until a particular operation completes.

For example, a script might:

- Wait for an API response.
- Execute a loop repeatedly.
- Monitor a network device.
- Run an HTTP server.

To interrupt a Python program running in the foreground, press **Ctrl+C**.

Python normally responds by raising a `KeyboardInterrupt` exception.

Example output:

```text
KeyboardInterrupt
```

Unless the program handles the exception, execution terminates and control returns to the Linux shell.

Exceptions are covered later in this section.

---

## Basic Troubleshooting

### Python Interpreter Not Found

```text
bash: python3: command not found
```

The Python interpreter might not be installed or might not be available through the shell's `PATH`.

Verify:

```bash
which python3
```

Install Python if necessary:

```bash
sudo apt install python3
```

### Script Not Found

```text
python3: can't open file 'hello.py': [Errno 2] No such file or directory
```

Verify the current working directory and directory contents:

```bash
pwd
ls
```

Navigate to the appropriate directory or specify the correct path to the script.

### Permission Denied

```text
bash: ./hello.py: Permission denied
```

When executing a script directly, verify its permissions:

```bash
ls -l hello.py
```

Grant execute permission if necessary:

```bash
chmod u+x hello.py
```

Alternatively, execute the readable script through the Python interpreter:

```bash
python3 hello.py
```

### Incorrect Execution Environment

Python code and Linux shell commands must be entered in the appropriate execution environment.

For example, the following is a Linux shell command:

```bash
python3 hello.py
```

Entering it at the Python `>>>` prompt results in a syntax error.

Similarly, the following is Python code:

```python
print("R1")
```

It should be entered into the Python interpreter or a Python script, not directly into the Linux shell.

| Prompt | Environment |
|---|---|
| `$` | Linux shell (typically a non-root user) |
| `#` | Linux shell (typically the root user) |
| `>>>` | Python interactive interpreter |
| `...` | Python interactive interpreter awaiting additional input |

---

## Command Reference

| Operation | Command |
|---|---|
| Display the Python version | `python3 --version` |
| Locate the Python interpreter | `which python3` |
| Install Python on Debian/Ubuntu | `sudo apt install python3` |
| Start interactive mode | `python3` |
| Execute a Python script | `python3 script.py` |
| Execute Python code directly | `python3 -c "code"` |
| Execute a Python module | `python3 -m module` |
| Verify pip availability | `python3 -m pip --version` |
| Grant execute permission | `chmod u+x script.py` |
| Execute a script directly | `./script.py` |
| Exit interactive mode | `exit()` or Ctrl+D |
| Interrupt a running program | Ctrl+C |

---

## Practice Exercises

### Exercise 1: Verify Python

Perform the following tasks:

1. Identify the installed Python 3 version.
2. Identify the location of the Python 3 interpreter.
3. Verify whether pip is available.

<details>
<summary>Show Solution</summary>

```bash
python3 --version
which python3
python3 -m pip --version
```

</details>

### Exercise 2: Interactive Mode

Start the Python interactive interpreter and perform the following tasks:

1. Display the hostname `R1`.
2. Calculate the result of `100 + 200`.
3. Exit the interpreter.

<details>
<summary>Show Solution</summary>

```text
$ python3
>>> print("R1")
R1
>>> 100 + 200
300
>>> exit()
```

</details>

### Exercise 3: Script Execution

Create a Python script named `router.py` that produces the following output:

```text
Hostname: R1
IP address: 192.168.1.1
```

Execute the script using the Python interpreter.

Then modify the script so that it can also be executed directly.

<details>
<summary>Show Solution</summary>

Create `router.py`:

```python
print("Hostname: R1")
print("IP address: 192.168.1.1")
```

Execute:

```bash
python3 router.py
```

Add a shebang:

```python
#!/usr/bin/env python3

print("Hostname: R1")
print("IP address: 192.168.1.1")
```

Grant execute permission and execute directly:

```bash
chmod u+x router.py
./router.py
```

</details>

### Exercise 4: Command-Line Execution

Without creating a script or entering interactive mode, execute Python code that produces the following output:

```text
CCIE EI
```

<details>
<summary>Show Solution</summary>

```bash
python3 -c "print('CCIE EI')"
```

</details>

---

## Key Concepts

- Python 3 is used throughout this book.
- Python can execute code interactively or from a script.
- Python scripts conventionally use the `.py` filename extension.
- The `>>>` prompt identifies the Python interactive interpreter.
- The `-c` option executes Python code supplied on the command line.
- The `-m` option executes a Python module as a program.
- Scripts executed through the Python interpreter do not require execute permission.
- Direct script execution normally requires a shebang and execute permission.
- Executing a Python script does not automatically change the current working directory.
- Ctrl+C normally interrupts a running Python program.
- Ctrl+D exits the Python interactive interpreter on Linux.