# Command-Line Arguments and User Input

Python scripts can accept input without requiring changes to their source code.

Two common methods are:

- **Command-line arguments:** Values provided when executing a script.
- **Interactive user input:** Values entered by the user while a script is running.

These mechanisms allow network automation scripts to accept information such as device IP addresses, hostnames, interface names, and filenames.

---

## Command-Line Arguments: sys.argv

The `sys` module provides access to command-line arguments through `sys.argv`.

`sys.argv` is a list of strings containing the arguments passed to the Python script.

For example, create a script named `arguments.py`:

```python
import sys

print(sys.argv)
```

Execute the script with two arguments:

```bash
python3 arguments.py R1 192.168.1.1
```

Output:

```text
['arguments.py', 'R1', '192.168.1.1']
```

Note that the script name itself is included in the list.

| Expression | Value |
|---|---|
| `sys.argv[0]` | Script name or path |
| `sys.argv[1]` | First user-supplied argument |
| `sys.argv[2]` | Second user-supplied argument |
| `sys.argv[1:]` | List of all user-supplied arguments |
| `len(sys.argv)` | Number of elements, including the script name |
| `len(sys.argv) - 1` | Number of user-supplied arguments |

The Python interpreter command (`python3`) is not included in `sys.argv`.

---

## Accessing Command-Line Arguments

Consider the following script named `device.py`:

```python
import sys

hostname = sys.argv[1]
address = sys.argv[2]

print(f"Hostname: {hostname}")
print(f"Address: {address}")
```

Execute the script:

```bash
python3 device.py R1 192.168.1.1
```

Output:

```text
Hostname: R1
Address: 192.168.1.1
```

The same script can be executed with different arguments without modifying its source code.

```bash
python3 device.py R2 192.168.1.2
```

Output:

```text
Hostname: R2
Address: 192.168.1.2
```

### Arguments Containing Spaces

The Linux shell normally separates arguments using whitespace.

Quotation marks can be used to pass a string containing spaces as a single argument.

```bash
python3 arguments.py R1 "WAN interface"
```

Output:

```text
['arguments.py', 'R1', 'WAN interface']
```

---

## Command-Line Argument Data Types

All elements of `sys.argv` are strings, even if the arguments appear to be numbers.

Consider the following script named `vlan.py`:

```python
import sys

vlan = sys.argv[1]

print(type(vlan))
```

Execute the script:

```bash
python3 vlan.py 100
```

Output:

```text
<class 'str'>
```

If a numeric value is required, explicitly convert the argument.

```python
vlan = int(sys.argv[1])
```

An invalid integer string raises a `ValueError`.

---

## Validating Command-Line Arguments

Attempting to access an argument that was not provided raises an `IndexError`.

Therefore, it is useful to check the number of arguments before accessing them.

```python
import sys

if len(sys.argv) != 3:
    print("Usage: python3 device.py <hostname> <address>")
    sys.exit(1)

hostname = sys.argv[1]
address = sys.argv[2]

print(f"Hostname: {hostname}")
print(f"Address: {address}")
```

The script expects exactly two user-supplied arguments.

If the required arguments are not provided:

```bash
python3 device.py R1
```

Output:

```text
Usage: python3 device.py <hostname> <address>
```

The `sys.exit(1)` function terminates the script with a nonzero exit status.

### Exit Status

Exit statuses indicate whether a program completed successfully.

| Statement | Meaning |
|---|---|
| `sys.exit()` | Exit successfully |
| `sys.exit(0)` | Exit successfully |
| `sys.exit(1)` | Exit with an error |

By convention, an exit status of `0` indicates success, whereas a nonzero exit status indicates failure.

In Linux, the exit status of the most recently executed command can be displayed using:

```bash
echo $?
```

Exit statuses are useful when Python scripts are invoked by other scripts or automation tools.

---

## Accepting Multiple Arguments

A script can accept a variable number of command-line arguments by iterating over `sys.argv[1:]`.

Consider the following script named `devices.py`:

```python
import sys

devices = sys.argv[1:]

for device in devices:
    print(f"Processing {device}")
```

Execute the script:

```bash
python3 devices.py R1 R2 R3
```

Output:

```text
Processing R1
Processing R2
Processing R3
```

The slice `[1:]` excludes the script name.

---

## Interactive User Input: input()

The built-in `input()` function allows a script to receive interactive input from the user.

An optional string argument specifies the prompt displayed to the user.

```python
hostname = input("Enter hostname: ")

print(f"Hostname: {hostname}")
```

Example execution:

```text
Enter hostname: R1
Hostname: R1
```

The script waits for the user to enter a value and press Enter.

The `input()` function returns the entered text as a string, excluding the trailing newline.

### Converting User Input

Like command-line arguments, values returned by `input()` are always strings.

Explicit conversion is required if a numeric value is needed.

```python
vlan = int(input("Enter VLAN ID: "))

print(f"VLAN: {vlan}")
```

Example execution:

```text
Enter VLAN ID: 100
VLAN: 100
```

Invalid numeric input can be handled using exception handling.

```python
try:
    vlan = int(input("Enter VLAN ID: "))
except ValueError:
    print("Invalid VLAN ID")
else:
    print(f"VLAN: {vlan}")
```

### Confirming an Operation

Interactive input can also be used to request confirmation before performing an operation.

```python
answer = input("Apply configuration? (y/n): ")

if answer.strip().lower() == "y":
    print("Applying configuration")
else:
    print("Operation cancelled")
```

The `strip()` and `lower()` methods allow inputs such as `Y` and ` y ` to be accepted.

---

## Command-Line Arguments vs. Interactive Input

| Characteristic | Command-Line Arguments | Interactive Input |
|---|---|---|
| Mechanism | `sys.argv` | `input()` |
| When provided | Script execution | During execution |
| Data type | Strings in a list | String |
| Requires interaction during execution | No | Yes, when used interactively |
| Suitable for unattended automation | Yes | Generally no |

Command-line arguments are generally preferable for scripts that must execute automatically without user intervention.

For example, a Python script executed by an EEM applet should not depend on interactive user input.

---

## argparse

Python also provides the standard-library `argparse` module for more advanced command-line argument processing.

It supports features such as:

- Named arguments.
- Required and optional arguments.
- Default values.
- Automatic type conversion.
- Automatic help and usage messages.

For example, a script using `argparse` might be executed as follows:

```bash
python3 device.py --hostname R1 --address 192.168.1.1
```

For CCIE EI, basic knowledge of `sys.argv` should generally be sufficient. Detailed knowledge of `argparse` is not necessary for the exercises in this section.

---

## Practice Exercises

### Exercise 1: Generate a Loopback Configuration

Create a script named `loopback.py` that accepts two command-line arguments:

- Loopback interface number.
- IP address.

The script must:

1. Verify that exactly two user-supplied arguments were provided.
2. Display a usage message and exit if the argument count is incorrect.
3. Convert the interface number to an integer.
4. Handle invalid integer values.
5. Generate the corresponding loopback interface configuration.

Execute the script:

```bash
python3 loopback.py 0 1.1.1.1
```

Expected output:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

Also test the script with missing arguments and a nonnumeric interface number.

<details>
<summary>Show Solution</summary>

```python
import sys

if len(sys.argv) != 3:
    print("Usage: python3 loopback.py <number> <address>")
    sys.exit(1)

try:
    number = int(sys.argv[1])
except ValueError:
    print("Invalid interface number")
    sys.exit(1)

address = sys.argv[2]

print(f"""interface Loopback{number}
 ip address {address} 255.255.255.255
 no shutdown""")
```

</details>

### Exercise 2: Generate a VLAN Configuration

Write a script that performs the following tasks:

1. Prompt the user to enter a VLAN ID.
2. Convert the VLAN ID to an integer.
3. Handle invalid integer values.
4. Reject VLAN IDs outside the range 1 through 4094.
5. Prompt the user to enter a VLAN name.
6. Generate the corresponding VLAN configuration.

Example execution:

```text
Enter VLAN ID: 100
Enter VLAN name: USERS
vlan 100
 name USERS
```

<details>
<summary>Show Solution</summary>

```python
import sys

try:
    vlan = int(input("Enter VLAN ID: "))
except ValueError:
    print("Invalid VLAN ID")
    sys.exit(1)

if not 1 <= vlan <= 4094:
    print("VLAN ID out of range")
    sys.exit(1)

name = input("Enter VLAN name: ")

print(f"""vlan {vlan}
 name {name}""")
```

</details>

---

## Key Concepts

- `sys.argv` is a list of command-line arguments represented as strings.
- `sys.argv[0]` contains the script name or path.
- `sys.argv[1:]` contains all user-supplied arguments.
- `len(sys.argv) - 1` returns the number of user-supplied arguments.
- Accessing a nonexistent argument raises an `IndexError`.
- `input()` prompts the user for input and returns a string.
- Numeric arguments and user input require explicit type conversion.
- `sys.exit(0)` terminates a script successfully.
- `sys.exit(1)` terminates a script with an error status.
- Command-line arguments are generally preferable for unattended automation.

---

## References

- [Python Standard Library: sys.argv](https://docs.python.org/3/library/sys.html#sys.argv)
- [Python Standard Library: sys.exit()](https://docs.python.org/3/library/sys.html#sys.exit)
- [Python Built-in Functions: input()](https://docs.python.org/3/library/functions.html#input)