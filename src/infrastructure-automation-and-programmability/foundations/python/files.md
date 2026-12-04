# Reading and Writing Files

Python can read data from files and write data to files.

In network automation, common use cases include:

- Reading device inventories.
- Reading JSON, XML, and YAML files.
- Reading configuration templates.
- Saving generated configurations.
- Saving API responses and verification results.

---

## Opening and Closing Files

The built-in `open()` function opens a file and returns a file object.

Syntax:

```python
open(filename, mode)
```

For example:

```python
file = open("devices.txt", "r")

content = file.read()

file.close()

print(content)
```

The `read()` method reads the contents of the file.

The `close()` method closes the file.

However, using a `with` statement is generally preferable because it automatically closes the file.

---

## The with Statement

The `with` statement is the recommended way to open files in Python.

```python
with open("devices.txt", "r") as file:
    content = file.read()

print(content)
```

In this example:

- `open()` opens the file.
- `as file` assigns the file object to the variable `file`.
- `file.read()` reads the file's contents.
- The file is automatically closed when execution leaves the `with` block, even if an exception occurs.

The variable `content` remains accessible after the file has been closed.

The variable name `file` is arbitrary. For example, `f` is also commonly used.

```python
with open("devices.txt", "r") as f:
    content = f.read()
```

---

## File Modes

The second argument of `open()` specifies the file mode.

The following modes are sufficient for most network automation tasks.

| Mode | Description | If File Does Not Exist | If File Exists |
|---|---|---|---|
| `r` | Read | Raises an error | Reads existing content |
| `w` | Write | Creates file | Erases existing content |
| `a` | Append | Creates file | Writes at the end |

The default mode is `r`.

Therefore, the following statements are equivalent:

```python
with open("devices.txt", "r") as f:
    content = f.read()
```

```python
with open("devices.txt") as f:
    content = f.read()
```

Be particularly careful with `w` mode because existing file contents are erased when the file is opened.

---

## Reading Files

Consider a file named `devices.txt` containing the following:

```text
R1
R2
R3
```

### read()

The `read()` method reads the remaining contents of a file as a single string when the file is opened in text mode.

```python
with open("devices.txt", "r") as f:
    content = f.read()

print(content)
```

Output:

```text
R1
R2
R3
```

String methods can then be used to process the contents.

```python
devices = content.splitlines()

print(devices)
```

Output:

```text
['R1', 'R2', 'R3']
```

This is particularly useful when reading configuration files or structured data files.

### readlines()

The `readlines()` method reads the remaining lines of a file into a list.

```python
with open("devices.txt", "r") as f:
    lines = f.readlines()

print(lines)
```

Example output:

```text
['R1\n', 'R2\n', 'R3\n']
```

Unlike `splitlines()`, `readlines()` normally retains the newline character at the end of each line, if present.

The `strip()` method can be used to remove surrounding whitespace.

```python
devices = []

for line in lines:
    devices.append(line.strip())

print(devices)
```

Output:

```text
['R1', 'R2', 'R3']
```

### Iterating over a File

A file object can be iterated over directly using a `for` loop.

```python
with open("devices.txt", "r") as f:
    for line in f:
        hostname = line.strip()
        print(f"Processing {hostname}")
```

Output:

```text
Processing R1
Processing R2
Processing R3
```

This approach avoids reading the entire file into memory at once.

### Reading Method Summary

| Method | Description |
|---|---|
| `read()` | Read the remaining contents as a string |
| `readline()` | Read the next line as a string |
| `readlines()` | Read the remaining lines into a list |
| `for line in f` | Iterate over the file one line at a time |

For CCIE EI, `read()` and direct iteration over a file are generally sufficient.

---

## Writing Files

The `write()` method writes a string to a file opened in write or append mode.

For example:

```python
config = """interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
"""

with open("R1-config.txt", "w") as f:
    f.write(config)
```

Contents of `R1-config.txt`:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

Unlike `print()`, the `write()` method does not automatically append a newline character.

For example:

```python
with open("devices.txt", "w") as f:
    f.write("R1")
    f.write("R2")
```

File contents:

```text
R1R2
```

Newline characters must be included explicitly.

```python
with open("devices.txt", "w") as f:
    f.write("R1\n")
    f.write("R2\n")
```

File contents:

```text
R1
R2
```

### Writing a List of Strings

A list of strings can be combined using `join()` before being written to a file.

```python
commands = [
    "router ospf 1",
    " router-id 1.1.1.1",
    " passive-interface default"
]

with open("ospf-config.txt", "w") as f:
    f.write("\n".join(commands) + "\n")
```

File contents:

```text
router ospf 1
 router-id 1.1.1.1
 passive-interface default
```

The `write()` method requires a string when the file is opened in text mode. It cannot directly write a list or dictionary.

---

## Appending to Files

The `a` mode allows additional content to be written without erasing existing content.

For example:

```python
with open("results.txt", "a") as f:
    f.write("R1: Reachable\n")
```

Execute another operation:

```python
with open("results.txt", "a") as f:
    f.write("R2: Unreachable\n")
```

Assuming the file was initially empty, its contents are now:

```text
R1: Reachable
R2: Unreachable
```

Append mode is useful for maintaining logs or accumulating verification results.

Note that append mode does not automatically insert a newline between the existing contents and the newly written string.

---

## File Paths

The `open()` function accepts absolute and relative file paths.

Absolute path:

```python
with open("/home/user/devices.txt", "r") as f:
    content = f.read()
```

Relative path:

```python
with open("data/devices.txt", "r") as f:
    content = f.read()
```

Relative paths are interpreted relative to the current working directory, not necessarily the directory containing the Python script.

Use the Linux `pwd` command to identify the current working directory before executing a script.

Also note that `open()` can create a file in `w` or `a` mode, but it cannot create missing parent directories.

---

## Text Encoding

The optional `encoding` argument specifies the character encoding used when reading or writing a text file.

UTF-8 is commonly used for text files.

```python
with open("devices.txt", "r", encoding="utf-8") as f:
    content = f.read()
```

If `encoding` is omitted, Python uses the environment's default encoding.

Explicitly specifying UTF-8 helps ensure consistent behavior across different environments.

---

## Reading and Writing Structured Data

Structured data files can be processed using Python modules and packages.

For example, the standard-library `json` module provides functions for reading and writing JSON data.

Consider a file named `device.json`:

```json
{
    "hostname": "R1",
    "address": "192.168.1.1"
}
```

Read the JSON file into a Python dictionary:

```python
import json

with open("device.json", "r") as f:
    device = json.load(f)

print(device["hostname"])
```

Output:

```text
R1
```

Modify the dictionary and write it to another JSON file:

```python
device["reachable"] = True

with open("result.json", "w") as f:
    json.dump(device, f, indent=4)
```

Contents of `result.json`:

```json
{
    "hostname": "R1",
    "address": "192.168.1.1",
    "reachable": true
}
```

The JSON module is covered in detail in [5.1.a JSON](../../data-encoding/json/overview.md).

Similar patterns are used when processing YAML files and configuration templates.

---

## Common File Errors

| Exception | Common Cause |
|---|---|
| `FileNotFoundError` | The file or its parent directory does not exist |
| `PermissionError` | Insufficient permissions to access the file |
| `IsADirectoryError` | A directory was specified instead of a file |
| `UnicodeDecodeError` | The file cannot be decoded using the specified encoding |

Exception handling is covered in [Exceptions and Error Handling](exceptions.md).

---

## Practice Exercises

### Exercise 1: Read a Device Inventory

Create a file named `devices.txt` containing the following:

```text
R1
R2
R3
R4
```

Write a Python script that performs the following tasks:

1. Open the file using a `with` statement.
2. Read the hostnames into a list.
3. Display the list.
4. Display the total number of devices.

Expected output:

```text
['R1', 'R2', 'R3', 'R4']
4
```

<details>
<summary>Show Solution</summary>

```python
with open("devices.txt", "r") as f:
    devices = f.read().splitlines()

print(devices)
print(len(devices))
```

</details>

### Exercise 2: Generate and Save Configurations

Given the following dictionary:

```python
loopbacks = {
    0: "1.1.1.1",
    1: "2.2.2.2",
    2: "3.3.3.3"
}
```

Write a script that performs the following tasks:

1. Define a function that accepts a loopback interface number and IP address.
2. Return the corresponding interface configuration as a string.
3. Generate a configuration for each dictionary entry.
4. Save all configurations to a file named `loopbacks.txt`.

Expected file contents:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
interface Loopback1
 ip address 2.2.2.2 255.255.255.255
 no shutdown
interface Loopback2
 ip address 3.3.3.3 255.255.255.255
 no shutdown
```

<details>
<summary>Show Solution</summary>

```python
def generate_loopback(number, address):
    return f"""interface Loopback{number}
 ip address {address} 255.255.255.255
 no shutdown"""


with open("loopbacks.txt", "w") as f:
    for number, address in loopbacks.items():
        config = generate_loopback(number, address)
        f.write(config + "\n")
```

Alternatively, generate all configuration strings before opening the file:

```python
configs = []

for number, address in loopbacks.items():
    configs.append(generate_loopback(number, address))

with open("loopbacks.txt", "w") as f:
    f.write("\n".join(configs) + "\n")
```

</details>

### Exercise 3: Process CLI Output from a File

Create a file named `interfaces.txt` containing the following simplified CLI output:

```text
Interface          Status
GigabitEthernet1   up
GigabitEthernet2   down
GigabitEthernet3   up
Loopback0          down
```

Write a script that performs the following tasks:

1. Read the contents of `interfaces.txt`.
2. Skip the header line.
3. Identify interfaces whose status is `down`.
4. Write the names of those interfaces to a file named `failed-interfaces.txt`, one per line.

Expected contents of `failed-interfaces.txt`:

```text
GigabitEthernet2
Loopback0
```

<details>
<summary>Show Solution</summary>

```python
with open("interfaces.txt", "r") as f:
    lines = f.read().splitlines()

failed = []

for line in lines[1:]:
    interface, status = line.split()

    if status == "down":
        failed.append(interface)

with open("failed-interfaces.txt", "w") as f:
    for interface in failed:
        f.write(interface + "\n")
```

Alternatively, write the results using `join()`:

```python
with open("failed-interfaces.txt", "w") as f:
    if failed:
        f.write("\n".join(failed) + "\n")
```

</details>

---

## Key Concepts

- `open()` opens a file and returns a file object.
- The `with` statement automatically closes the file.
- `r` mode opens a file for reading.
- `w` mode opens a file for writing, erasing existing contents.
- `a` mode opens a file for appending.
- `read()` reads the remaining file contents as a string in text mode.
- `readlines()` reads the remaining lines into a list.
- A file object can be iterated over directly.
- `write()` writes a string and does not automatically append a newline.
- Relative file paths are interpreted relative to the current working directory.
- Modules such as `json` provide functions for reading and writing structured data.

---

## References

- [Python Tutorial: Reading and Writing Files](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)
- [Python Built-in Functions: open()](https://docs.python.org/3/library/functions.html#open)