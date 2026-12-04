# Modules, Imports, and Packages

Python modules and packages provide reusable code that can be imported into scripts.

They allow network automation scripts to perform tasks such as sending HTTP requests, processing JSON data, and rendering configuration templates without implementing these capabilities from scratch.

---

## Modules, Packages, and Libraries

Although these terms are often used interchangeably, they have different meanings.

| Term | Description |
|---|---|
| Module | An importable unit of Python code, often a single `.py` file |
| Package | A type of module that can contain other modules and subpackages |
| Library | A general term for reusable code providing specific functionality |

For example, Python's `math` module provides mathematical functions, whereas the `requests` package provides functionality for sending HTTP requests.

A library can consist of one or more modules or packages.

---

## The Python Standard Library

The **Python standard library** is a collection of modules and packages distributed with Python.

Standard-library modules do not normally require separate installation using `pip`.

The following standard-library modules are useful in network automation:

| Module | Purpose |
|---|---|
| `json` | Encode and decode JSON data |
| `xml.etree.ElementTree` | Process XML data |
| `re` | Perform regular expression matching |
| `ipaddress` | Manipulate IPv4 and IPv6 addresses and networks |
| `pprint` | Display structured data in a readable format |
| `time` | Perform time-related operations, such as introducing delays |
| `sys` | Access interpreter-related information and command-line arguments |
| `os` | Interact with the operating system |

It is not necessary to memorize all the functions provided by these modules.

Relevant functions will be introduced throughout this book.

---

## Third-Party Packages

Third-party packages provide functionality that is not included in the Python standard library.

The following packages are particularly relevant to network automation:

| Package | Import Name | Purpose |
|---|---|---|
| Requests | `requests` | Send HTTP requests and interact with REST APIs |
| PyYAML | `yaml` | Encode and decode YAML data |
| Jinja2 | `jinja2` | Render text and configuration templates |
| ncclient | `ncclient` | Interact with NETCONF servers |
| Netmiko | `netmiko` | Interact with network devices through CLI connections |

Third-party packages must be installed in the Python environment before they can be imported.

Some of these packages may already be installed on the CCIE EI Host VM.

Note that the installation name and import name are not necessarily identical.

For example, the PyYAML package is imported using `import yaml`.

Package installation is covered in [pip and Virtual Environments](pip-venv.md).

---

## Importing Modules

The `import` statement makes a module available to a script.

Syntax:

```python
import module
```

For example, import the `json` module.

```python
import json
```

Functions provided by the module can then be accessed using dot notation.

```python
import json

data = '{"hostname": "R1", "reachable": true}'

device = json.loads(data)

print(device)
```

Output:

```text
{'hostname': 'R1', 'reachable': True}
```

In this example:

- `json` is the module.
- `loads()` is a function provided by the module.
- `json.loads()` calls the function.

JSON processing is covered in detail in [5.1.a JSON](../../data-encoding/json/overview.md).

---

## Importing Specific Objects

The `from ... import ...` syntax imports specific objects from a module or package.

Syntax:

```python
from module import object
```

For example:

```python
from pprint import pprint

device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "reachable": True
}

pprint(device)
```

Output:

```text
{'address': '192.168.1.1',
 'hostname': 'R1',
 'reachable': True}
```

The `pprint()` function can be called directly without specifying the module name.

Compare the following two approaches:

```python
import pprint

pprint.pprint(device)
```

```python
from pprint import pprint

pprint(device)
```

Both approaches call the same function.

Multiple objects can be imported in a single statement.

```python
from json import loads, dumps
```

Imported objects can include functions, classes, variables, and submodules.

---

## Import Aliases

The `as` keyword assigns an alternative name to an imported module or object.

For example:

```python
import xml.etree.ElementTree as ET
```

The module can then be accessed using the name `ET`.

```python
root = ET.fromstring("<hostname>R1</hostname>")

print(root.text)
```

Output:

```text
R1
```

Aliases can also be used when importing individual objects.

```python
from pprint import pprint as pp

pp({"hostname": "R1"})
```

Output:

```text
{'hostname': 'R1'}
```

Aliases are commonly used to shorten long module names or avoid naming conflicts.

---

## Wildcard Imports

The following syntax imports the public names exported by a module.

```python
from json import *
```

Functions such as `loads()` and `dumps()` can then be called directly.

However, wildcard imports are generally discouraged because they make it difficult to determine where imported names originate and can cause naming conflicts.

Prefer explicit imports.

```python
import json
```

Or:

```python
from json import loads
```

---

## Import Syntax Summary

| Syntax | Example Usage |
|---|---|
| `import json` | `json.loads(data)` |
| `from json import loads` | `loads(data)` |
| `import json as j` | `j.loads(data)` |
| `from json import loads as decode` | `decode(data)` |
| `from json import *` | `loads(data)` (discouraged) |

Imports are conventionally placed at the beginning of a script.

---

## Creating and Importing a Custom Module

A Python script can import functions defined in another Python file.

Consider the following two files in the same directory:

```text
automation/
├── main.py
└── helpers.py
```

Contents of `helpers.py`:

```python
def generate_loopback(number, address):
    return f"""interface Loopback{number}
 ip address {address} 255.255.255.255
 no shutdown"""
```

Contents of `main.py`:

```python
from helpers import generate_loopback

config = generate_loopback(0, "1.1.1.1")

print(config)
```

Execute `main.py`:

```bash
python3 main.py
```

Output:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

The `.py` extension is not included in the import statement.

Alternatively, import the entire module.

```python
import helpers

config = helpers.generate_loopback(0, "1.1.1.1")

print(config)
```

This approach allows commonly used functions to be shared between multiple scripts.

---

## The __name__ Variable

Python provides a special variable named `__name__`.

When a Python file is executed directly, its `__name__` variable is set to `"__main__"`.

When a module is imported, its `__name__` variable is set to its module name.

Consider the following `helpers.py` file:

```python
print(__name__)
```

Execute the file directly:

```bash
python3 helpers.py
```

Output:

```text
__main__
```

Import the module from another script:

```python
import helpers
```

Output:

```text
helpers
```

Note that importing a module executes its top-level code when the module is first loaded.

### The __main__ Guard

The following conditional statement is commonly encountered in Python scripts:

```python
if __name__ == "__main__":
```

It allows code to be executed only when the file is executed directly, not when it is imported as a module.

For example:

```python
def valid_vlan(vlan_id):
    return 1 <= vlan_id <= 4094


if __name__ == "__main__":
    print(valid_vlan(100))
```

Executing the file directly displays `True`.

Importing the file makes the function available without displaying `True`.

This pattern is useful when a file contains both reusable functions and executable code.

For CCIE EI, it is sufficient to recognize and understand this pattern.

---

## Exploring Modules

As with other Python objects, the built-in `dir()` and `help()` functions can be used to explore modules.

### dir()

Display the names available within a module.

```python
import json

print(dir(json))
```

The output includes names such as `load`, `loads`, `dump`, and `dumps`.

### help()

Display documentation for a module.

```python
help(json)
```

Display documentation for a specific function.

```python
help(json.loads)
```

Do not include parentheses after the function name when passing the function itself to `help()`.

These commands are particularly useful when Internet access or external documentation is unavailable.

---

## Troubleshooting Imports

### ModuleNotFoundError

The following error indicates that Python could not locate the specified module.

```text
ModuleNotFoundError: No module named 'requests'
```

Common causes include:

- The required package is not installed.
- The package is installed in a different Python environment.
- The module name is incorrect.

Verify that a module can be imported using the intended Python interpreter.

```bash
python3 -c "import requests"
```

If the command completes without an error, the import was successful.

### ImportError

An `ImportError` can occur when a module exists but a requested object cannot be imported.

For example:

```python
from json import invalid_function
```

Example error:

```text
ImportError: cannot import name 'invalid_function' from 'json'
```

Use `dir()` or `help()` to verify which objects are available.

### Module Naming Conflicts

Avoid naming your scripts after existing modules or packages.

For example, do not name a script:

```text
json.py
requests.py
yaml.py
```

A local file can be imported instead of the intended module, causing unexpected errors.

To identify the location of an imported module, use its `__file__` attribute, if available.

```python
import json

print(json.__file__)
```

Example output:

```text
/usr/lib/python3.11/json/__init__.py
```

The exact path depends on the Python environment.

---

## Practice Exercises

### Exercise 1: Import Syntax

Given the following JSON string:

```python
data = '{"hostname": "R1", "site-id": 100}'
```

Decode the JSON string into a Python dictionary using the `loads()` function provided by the `json` module.

Perform the operation using three different import methods:

1. Import the entire module.
2. Import only the `loads()` function.
3. Import the module using an alias.

Expected output for each approach:

```text
{'hostname': 'R1', 'site-id': 100}
```

<details>
<summary>Show Solution</summary>

Import the entire module:

```python
import json

print(json.loads(data))
```

Import the function:

```python
from json import loads

print(loads(data))
```

Import the module using an alias:

```python
import json as j

print(j.loads(data))
```

</details>

### Exercise 2: Create a Custom Module

Create a file named `helpers.py` containing a function named `is_successful()`.

The function must accept an HTTP status code and return `True` if the code belongs to the successful HTTP 2xx category.

Create a second file named `main.py` in the same directory.

Import the function and test the following status codes:

```python
status_codes = [200, 201, 404, 503]
```

Expected output:

```text
200: True
201: True
404: False
503: False
```

<details>
<summary>Show Solution</summary>

`helpers.py`:

```python
def is_successful(status_code):
    return 200 <= status_code < 300
```

`main.py`:

```python
from helpers import is_successful

status_codes = [200, 201, 404, 503]

for status_code in status_codes:
    print(f"{status_code}: {is_successful(status_code)}")
```

Execute the script:

```bash
python3 main.py
```

</details>

### Exercise 3: Explore a Module

Import the `ipaddress` module.

Use `dir()` and `help()` to identify how to create an IPv4 network object representing `192.168.1.0/24`.

Display the following information:

- Network address.
- Broadcast address.
- Prefix length.
- Total number of addresses.

Expected output:

```text
192.168.1.0
192.168.1.255
24
256
```

<details>
<summary>Show Solution</summary>

```python
import ipaddress

print(dir(ipaddress))
help(ipaddress.IPv4Network)
```

Create and inspect the network object:

```python
network = ipaddress.IPv4Network("192.168.1.0/24")

print(network.network_address)
print(network.broadcast_address)
print(network.prefixlen)
print(network.num_addresses)
```

The objective of this exercise is to practice discovering module functionality using Python's built-in documentation, rather than memorizing the contents of the `ipaddress` module.

</details>

---

## Key Concepts

- A module is an importable unit of Python code.
- A package is a module that can contain other modules and subpackages.
- Standard-library modules are distributed with Python.
- Third-party packages must be available in the current Python environment.
- `import module` imports a module.
- `from module import object` imports a specific object.
- The `as` keyword assigns an alias to an imported module or object.
- Python files can be imported as custom modules.
- `if __name__ == "__main__":` identifies code that should execute only when a file is run as the main program.
- Use `dir()` and `help()` to discover available functionality.
- Avoid naming scripts after existing modules and packages.

---

## References

- [Python Tutorial: Modules](https://docs.python.org/3/tutorial/modules.html)
- [Python Standard Library](https://docs.python.org/3/library/)
- [Python Standard Library: ipaddress](https://docs.python.org/3/library/ipaddress.html)