# Python Debugging and Troubleshooting

**Debugging** is the process of identifying and correcting problems in a program.

Network automation scripts can fail for various reasons:

- Incorrect Python syntax.
- Incorrect data types.
- Unexpected data structures.
- Missing dictionary keys.
- Incorrect program logic.
- Missing files or packages.
- Network connectivity or API-related problems.

This page introduces basic troubleshooting techniques useful when developing and executing Python scripts.

---

## Types of Errors

Python errors can generally be divided into three categories.

| Category | Description |
|---|---|
| Syntax errors | Code violates Python's syntax rules |
| Runtime errors | An exception occurs during execution |
| Logical errors | Code executes but produces incorrect results |

### Syntax Errors

Syntax errors prevent the affected code from being executed.

For example, the following `if` statement is missing a colon:

```python
if status == "down"
    print("Interface failure")
```

Example error:

```text
SyntaxError: expected ':'
```

Corrected code:

```python
if status == "down":
    print("Interface failure")
```

Common syntax errors include missing colons, unmatched parentheses, missing quotation marks, and incorrect indentation.

### Runtime Errors

Runtime errors occur during program execution.

For example:

```python
vlan = int("abc")
```

Example error:

```text
ValueError: invalid literal for int() with base 10: 'abc'
```

The code is syntactically valid, but the operation cannot be completed.

Runtime errors can often be handled using `try` and `except`, as described in [Exceptions and Error Handling](exceptions.md).

### Logical Errors

Logical errors occur when a script executes successfully but does not produce the intended result.

For example:

```python
status_code = 404

if status_code >= 200:
    print("Request successful")
```

Output:

```text
Request successful
```

No exception occurs, but the condition incorrectly classifies an HTTP error response as successful.

Corrected code:

```python
if 200 <= status_code < 300:
    print("Request successful")
else:
    print("Request failed")
```

Logical errors must be identified by examining the program's behavior and comparing its results with the expected results.

---

## Reading Tracebacks

When an exception is not handled, Python normally displays a **traceback**.

A traceback identifies the sequence of function calls that led to the exception.

Consider the following script named `device.py`:

```python
def get_address(device):
    return device["address"]

device = {"hostname": "R1"}
print(get_address(device))
```

Example traceback:

```text
Traceback (most recent call last):
  File "/home/cisco/device.py", line 5, in <module>
    print(get_address(device))
  File "/home/cisco/device.py", line 2, in get_address
    return device["address"]
KeyError: 'address'
```

The traceback provides several useful pieces of information:

- The filename containing the code.
- The line numbers associated with the function calls.
- The statements that were being executed.
- The exception type.
- Additional information about the exception.

When troubleshooting, start by reading the traceback from the bottom.

In this example:

1. The exception is a `KeyError`.
2. The missing key is `"address"`.
3. The exception occurred on line 2, within `get_address()`.
4. The function was called on line 5.

The traceback identifies where the exception occurred, although the underlying cause might be elsewhere in the script.

---

## Common Python Errors

| Error | Common Cause |
|---|---|
| `SyntaxError` | Invalid Python syntax |
| `IndentationError` | Incorrect indentation |
| `NameError` | Referencing an undefined name |
| `TypeError` | Performing an operation on an inappropriate data type |
| `ValueError` | Providing an inappropriate value |
| `KeyError` | Accessing a nonexistent dictionary key |
| `IndexError` | Accessing an out-of-range sequence index |
| `AttributeError` | Accessing a nonexistent attribute or method |
| `ModuleNotFoundError` | Importing a module that cannot be found |
| `FileNotFoundError` | Attempting to access a nonexistent file or path |

For CCIE EI, it is particularly important to recognize errors related to data types, dictionaries, lists, and imported modules.

---

## Debugging with print()

The simplest debugging technique is to temporarily insert `print()` statements into a script.

For example:

```python
devices = [
    {"hostname": "R1", "status": "up"},
    {"hostname": "R2", "status": "down"},
    {"hostname": "R3", "status": "up"}
]

for device in devices:
    print(f"DEBUG: Processing {device}")

    if device["status"] == "down":
        print(f"{device['hostname']} is unreachable")
```

Output:

```text
DEBUG: Processing {'hostname': 'R1', 'status': 'up'}
DEBUG: Processing {'hostname': 'R2', 'status': 'down'}
R2 is unreachable
DEBUG: Processing {'hostname': 'R3', 'status': 'up'}
```

Temporary debugging statements are useful for:

- Identifying which statements are executed.
- Inspecting variable values.
- Verifying loop iterations.
- Examining function arguments and return values.
- Determining why a condition evaluates to `True` or `False`.

Remove unnecessary debugging statements after troubleshooting.

Avoid displaying sensitive information such as passwords, authentication tokens, and session cookies.

---

## Inspecting Data Types

A common cause of errors is assuming that a variable contains a particular data type.

Use the built-in `type()` function to verify the type of a variable.

For example:

```python
status_code = "200"

print(status_code)
print(type(status_code))
print(status_code == 200)
```

Output:

```text
200
<class 'str'>
False
```

Although the value displayed is `200`, it is a string rather than an integer.

Correct the comparison by converting the value:

```python
status_code = int(status_code)

print(status_code == 200)
```

Output:

```text
True
```

This is particularly relevant when processing command-line arguments, user input, file contents, and API responses.

---

## Inspecting Strings with repr()

The built-in `repr()` function returns a printable representation of an object.

It is particularly useful when troubleshooting strings containing whitespace or newline characters that are difficult to see with `print()`.

For example:

```python
status = "up\n"

print(status)
print(status == "up")
```

Output:

```text
up

False
```

Use `repr()` to inspect the actual string:

```python
print(repr(status))
```

Output:

```text
'up\n'
```

The newline character explains why the comparison failed.

Use `strip()` to remove surrounding whitespace:

```python
print(status.strip() == "up")
```

Output:

```text
True
```

This technique is particularly useful when processing CLI output and reading text files.

---

## Inspecting Structured Data

The `pprint()` function from the standard-library `pprint` module displays Python data structures in a readable format.

For example:

```python
from pprint import pprint

response = {
    "data": [
        {"hostname": "R1", "address": "192.168.1.1"},
        {"hostname": "R2", "address": "192.168.1.2"},
        {"hostname": "R3", "address": "192.168.1.3"}
    ]
}

pprint(response)
```

Example output:

```text
{'data': [{'address': '192.168.1.1', 'hostname': 'R1'},
          {'address': '192.168.1.2', 'hostname': 'R2'},
          {'address': '192.168.1.3', 'hostname': 'R3'}]}
```

Before attempting to extract information from an unfamiliar API response, inspect its structure.

Useful operations include:

```python
print(type(response))
print(response.keys())

print(type(response["data"]))
print(len(response["data"]))

pprint(response["data"][0])
```

Output:

```text
<class 'dict'>
dict_keys(['data'])
<class 'list'>
3
{'address': '192.168.1.1', 'hostname': 'R1'}
```

This confirms that:

- The response is a dictionary.
- The `"data"` key contains a list.
- The list contains three elements.
- Each element represents a device as a dictionary.

Inspecting data structures is particularly important when working with JSON API responses.

---

## Discovering Attributes and Methods

As introduced in [Objects, Attributes, and Methods](objects.md), Python provides built-in functions for inspecting unfamiliar objects.

| Function | Purpose |
|---|---|
| `type(obj)` | Identify the object's type |
| `dir(obj)` | List attribute and method names |
| `help(obj)` | Display documentation |

For example:

```python
import ipaddress

network = ipaddress.ip_network("192.168.1.0/24")

print(type(network))
print(dir(network))
```

The output of `dir()` can help identify useful attributes and methods.

Use `help()` to inspect a particular method:

```python
help(network.hosts)
```

Do not include parentheses after `hosts`, because the objective is to inspect the method rather than execute it.

These functions are particularly useful when working with unfamiliar Python libraries.

---

## Troubleshooting Module Imports

A `ModuleNotFoundError` indicates that Python cannot find the specified module.

For example:

```python
import requests
```

Example error:

```text
ModuleNotFoundError: No module named 'requests'
```

Check whether the package is installed for the selected Python interpreter:

```bash
python3 -m pip show requests
```

If necessary, install the package in the appropriate Python environment:

```bash
python3 -m pip install requests
```

Verify that the module can be imported:

```bash
python3 -c "import requests; print(requests.__version__)"
```

If a package is installed but cannot be imported, verify that the script is being executed using the correct Python interpreter or virtual environment.

Display the interpreter's path:

```bash
python3 -c "import sys; print(sys.executable)"
```

Also avoid naming scripts after modules or packages that they import.

For example, naming a script `requests.py` or `json.py` can interfere with importing the intended module.

See [pip and Virtual Environments](pip-venv.md) for additional information.

---

## Troubleshooting File Access

Relative file paths are interpreted relative to the current working directory.

For example:

```python
with open("devices.txt", "r") as f:
    devices = f.read()
```

If the file cannot be found, verify the current working directory and its contents.

From Linux:

```bash
pwd
ls
```

From Python:

```python
import os

print(os.getcwd())
```

The `os.getcwd()` function returns the current working directory as a string.

Remember that the current working directory is not necessarily the directory containing the Python script.

---

## Troubleshooting HTTP Requests

When an API request fails, distinguish between:

- Network connectivity failures.
- Connection or read timeouts.
- TLS certificate verification failures.
- HTTP error responses.
- Unexpected response contents.

For example:

```python
import requests

response = requests.get("https://example.com", timeout=5)

print(response.status_code)
print(response.headers)
print(response.text)
```

Examining the status code, headers, and response body can help identify the problem.

Common HTTP status codes include:

| Status Code | Description |
|---|---|
| `200` | OK |
| `400` | Bad Request |
| `401` | Unauthorized |
| `403` | Forbidden |
| `404` | Not Found |
| `500` | Internal Server Error |
| `503` | Service Unavailable |

Remember that receiving a 4xx or 5xx HTTP response does not normally cause `requests.get()` to raise an exception.

Use `raise_for_status()` to raise an exception for such responses.

```python
response.raise_for_status()
```

Also note that not every HTTP response contains JSON data.

Calling `response.json()` on a response containing HTML or other non-JSON data results in a decoding exception.

The `requests` library and API troubleshooting are covered in detail in the programmability section.

---

## Interactive Debugging with breakpoint()

Python 3.7 introduced the built-in `breakpoint()` function.

By default, it pauses program execution and enters Python's interactive debugger (`pdb`).

For example:

```python
devices = ["R1", "R2", "R3"]

for device in devices:
    breakpoint()
    print(f"Processing {device}")
```

When execution reaches `breakpoint()`, the debugger displays a `(Pdb)` prompt.

Common debugger commands include:

| Command | Description |
|---|---|
| `p expression` | Evaluate and display an expression |
| `n` | Execute the current line and advance to the next line |
| `s` | Step into a function call if possible |
| `c` | Continue execution |
| `l` | List nearby source code |
| `q` | Quit the debugger and terminate execution |

For example:

```text
(Pdb) p device
'R1'
(Pdb) p devices
['R1', 'R2', 'R3']
```

This allows variable values and program behavior to be inspected without inserting numerous `print()` statements.

Remove `breakpoint()` statements when debugging is complete.

For CCIE EI, basic debugging using `print()`, `type()`, `pprint()`, and tracebacks should generally be sufficient.

---

## Practice Exercises

### Exercise 1: Troubleshoot a Device Inventory Script

The following script is intended to display the management IP address of each reachable device.

However, it contains several errors.

```python
devices = [
    {
        "hostname": "R1",
        "management": {
            "address": "192.168.1.1"
        },
        "reachable": True
    },
    {
        "hostname": "R2",
        "management": {
            "address": "192.168.1.2"
        },
        "reachable": False
    },
    {
        "hostname": "R3",
        "management": {
            "address": "192.168.1.3"
        },
        "reachable": True
    }
]

for device in devices:
    if device["reachable"] == "True":
        address = device["management"]["ip_address"]
        print(f"{device['hostname']}: {address}")
```

Execute the script and troubleshoot its behavior.

Use `print()`, `type()`, and `pprint()` as necessary.

Expected output:

```text
R1: 192.168.1.1
R3: 192.168.1.3
```

<details>
<summary>Show Solution</summary>

There are two errors.

First, the `"reachable"` field contains a Boolean value rather than a string.

Therefore, the comparison with `"True"` always evaluates to `False` for the supplied data.

Second, the management IP address is stored under the `"address"` key rather than the `"ip_address"` key.

Corrected script:

```python
for device in devices:
    if device["reachable"]:
        address = device["management"]["address"]
        print(f"{device['hostname']}: {address}")
```

The first error is a logical error that prevents the second error from being encountered.

After correcting the first error, executing the original dictionary access results in a `KeyError`.

</details>

### Exercise 2: Troubleshoot CLI Output Processing

The following script is intended to count the number of operational interfaces.

```python
output = """GigabitEthernet1,up
GigabitEthernet2, down
GigabitEthernet3, up
Loopback0, up"""

count = 0

for line in output.splitlines():
    interface, status = line.split(",")

    if status == "up":
        count += 1

print(f"Operational interfaces: {count}")
```

However, the script does not produce the expected result.

Use `repr()` to identify the problem and correct the script.

Expected output:

```text
Operational interfaces: 3
```

<details>
<summary>Show Solution</summary>

The `split(",")` method separates the strings at commas but does not remove surrounding whitespace.

Temporarily inspect the status values:

```python
for line in output.splitlines():
    interface, status = line.split(",")

    print(repr(status))
```

Output:

```text
'up'
' down'
' up'
' up'
```

Some status values contain leading spaces.

Corrected script:

```python
count = 0

for line in output.splitlines():
    interface, status = line.split(",")

    if status.strip() == "up":
        count += 1

print(f"Operational interfaces: {count}")
```

The `strip()` method removes surrounding whitespace before the comparison is performed.

</details>

---

## Key Concepts

- Syntax errors prevent the affected code from being executed.
- Runtime errors occur during program execution.
- Logical errors produce incorrect results without necessarily raising an exception.
- Read tracebacks from the bottom to identify the exception type and the location where it occurred.
- `print()` is useful for inspecting variables and verifying execution flow.
- `type()` identifies an object's type.
- `repr()` helps identify whitespace and other special characters in strings.
- `pprint()` displays structured data in a readable format.
- `dir()` and `help()` help identify available attributes and methods.
- Verify the Python environment when troubleshooting missing packages.
- Verify the current working directory when troubleshooting relative file paths.
- `breakpoint()` enters an interactive debugger by default.

---

## References

- [Python Tutorial: Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html)
- [Python Built-in Functions](https://docs.python.org/3/library/functions.html)
- [Python Standard Library: pprint](https://docs.python.org/3/library/pprint.html)
- [Python Standard Library: pdb](https://docs.python.org/3/library/pdb.html)