# Python Fundamentals

**Python** is a general-purpose programming language widely used in network automation, software development, data processing, and system administration.

Python is particularly popular among network engineers because of its relatively simple syntax, extensive collection of libraries, and support for interacting with network devices and controllers.

Although CCIE Enterprise Infrastructure candidates do not need to become professional software developers, they should be comfortable reading, writing, modifying, and troubleshooting basic Python scripts.

This section assumes no previous programming experience and introduces Python using networking-related examples.

---

## What Is Python?

Python is a high-level, general-purpose programming language.

Some of its characteristics include:

- **High-level:** Many low-level operations, such as memory management, are handled automatically.
- **Interpreted:** Python programs can be executed using a Python interpreter without a separate manual compilation step.
- **Dynamically typed:** Variable types do not need to be explicitly declared.
- **Cross-platform:** Python is available on Linux, Windows, macOS, and other operating systems.
- **Extensible:** Additional functionality can be provided through modules and packages.

Python emphasizes readability and uses relatively simple syntax.

For example, the following Python code displays a message:

```python
print("Hello, world!")
```

Output:

```text
Hello, world!
```

---

## Python 2 vs. Python 3

Python has two major historical versions:

| Version | Description |
|---|---|
| Python 2 | Legacy version that reached end of life on January 1, 2020 |
| Python 3 | Current major version of Python |

Python 3 introduced various changes that are not backward-compatible with Python 2.

For example, Python 2 supported the following syntax:

```python
print "Hello, world!"
```

In Python 3, `print()` is a function:

```python
print("Hello, world!")
```

All Python examples in this book use **Python 3**.

The specific Python 3 version available on a system can vary depending on the operating system, installed software, and execution environment.

Display the installed Python 3 version:

```bash
python3 --version
```

---

## Python Execution Environments

Two Python execution environments are particularly relevant to CCIE EI.

### CCIE EI Host VM

The CCIE EI Host VM provides an external Linux environment for executing Python scripts and interacting with network devices and controllers.

Typical tasks include:

- Processing JSON, XML, and YAML data.
- Generating network configurations using Jinja templates.
- Sending HTTP requests to network controller APIs.
- Processing API responses.
- Collecting and analyzing network information.

```text
+-------------------------+
|       CCIE EI Host VM   |
|                         |
|      Python Script      |
+------------+------------+
             |
             | Network Communication
             |
     +-------+-------+
     |               |
 Network Device   Controller
```

The Host VM is the primary environment used throughout the Python fundamentals section.

### Cisco IOS XE Guest Shell

**Guest Shell** provides a Linux execution environment directly on supported Cisco IOS XE devices.

Python scripts running within Guest Shell can interact with the local IOS XE device through Cisco-provided Python modules.

Typical tasks include:

- Executing IOS XE show commands.
- Processing CLI output.
- Applying configuration changes.
- Performing automated verification.
- Responding to network events through integration with EEM.

```text
+-----------------------------------+
|           IOS XE Device           |
|                                   |
|  +-----------------------------+  |
|  |         Guest Shell         |  |
|  |                             |  |
|  |        Python Script        |  |
|  +--------------+--------------+  |
|                 |                 |
|          Cisco CLI Module         |
|                 |                 |
|             IOS XE CLI            |
+-----------------------------------+
```

Guest Shell and its Python integration are covered in Section 5.2.b.

### Host VM vs. Guest Shell

| Characteristic | Host VM | Guest Shell |
|---|---|---|
| Execution location | External virtual machine | On an IOS XE device |
| Primary role | External network automation | On-device automation |
| Python fundamentals | Supported | Supported |
| Controller API interaction | Supported | Possible |
| Cisco IOS XE CLI Python module | Not normally available | Available on supported platforms |
| EEM integration | Not directly available | Supported |

Although these environments serve different purposes, the same fundamental Python programming concepts apply to both.

---

## Python Interpreter and Scripts

The **Python interpreter** is the program responsible for executing Python code.

Python code can be executed interactively or stored in a script file.

### Interactive Mode

Start the Python interpreter:

```bash
python3
```

The interpreter displays a `>>>` prompt:

```text
>>> print("R1")
R1
>>> 10 + 20
30
```

Interactive mode is useful for testing individual commands and experimenting with Python syntax.

Exit the interpreter:

```python
exit()
```

### Script Execution

Python code can also be stored in a text file, conventionally using the `.py` filename extension.

For example, consider the following file named `devices.py`:

```python
devices = ["R1", "R2", "R3"]

for device in devices:
    print(device)
```

Execute the script from the Linux shell:

```bash
python3 devices.py
```

Output:

```text
R1
R2
R3
```

Unlike interactive mode, script files allow Python code to be saved, modified, and executed repeatedly.

Most network automation tasks are implemented using scripts or larger Python applications.

---

## Python Libraries

A major advantage of Python is the availability of libraries that provide reusable functionality.

Python includes a **standard library**, which provides functionality without requiring additional package installation.

Third-party packages can be installed to extend Python's capabilities.

Some libraries relevant to network automation include:

| Module or Package | Purpose | Availability |
|---|---|---|
| `json` | Encoding and decoding JSON data | Standard library |
| `xml.etree.ElementTree` | Processing XML data | Standard library |
| `re` | Regular expressions and text processing | Standard library |
| `ipaddress` | Working with IPv4 and IPv6 addresses and networks | Standard library |
| `sys` | Accessing interpreter-related functionality, including command-line arguments | Standard library |
| `requests` | Sending HTTP requests and processing responses | Third-party |
| `PyYAML` | Reading and writing YAML data | Third-party |
| `Jinja2` | Rendering text and configuration templates | Third-party |
| `cli` | Interacting with the IOS XE CLI | Cisco-provided in Guest Shell |

For example, the following Python code uses the `ipaddress` module to determine whether an IPv4 address belongs to a particular network:

```python
import ipaddress

address = ipaddress.ip_address("192.168.1.10")
network = ipaddress.ip_network("192.168.1.0/24")

print(address in network)
```

Output:

```text
True
```

Libraries allow network engineers to perform relatively complex operations without implementing all of the underlying functionality themselves.

Modules, imports, packages, and package installation are covered later in this section.

---

## Example Network Automation Script

Consider the following Python script, which identifies interfaces that are operationally down:

```python
interfaces = [
    {"name": "GigabitEthernet1", "status": "up"},
    {"name": "GigabitEthernet2", "status": "down"},
    {"name": "GigabitEthernet3", "status": "up"},
    {"name": "GigabitEthernet4", "status": "down"}
]

for interface in interfaces:
    if interface["status"] == "down":
        print(f'{interface["name"]} is down')
```

Output:

```text
GigabitEthernet2 is down
GigabitEthernet4 is down
```

This script demonstrates several fundamental Python concepts:

| Concept | Example |
|---|---|
| Variable | `interfaces` |
| List | Collection of interfaces |
| Dictionary | Individual interface information |
| String | `"GigabitEthernet1"` |
| For loop | `for interface in interfaces:` |
| Conditional statement | `if interface["status"] == "down":` |
| Comparison operator | `==` |
| Function | `print()` |
| Formatted string | `f'...'` |

In this example, the interface information is manually defined within the script.

In a real automation workflow, similar information could be retrieved from a network device, controller API, or external data file.

The same Python concepts can then be used to process the retrieved information.

Each of these concepts is introduced individually in the subsequent pages.

---

## Python Learning Objectives for CCIE EI

The objective of this section is to develop practical Python programming skills for network automation rather than general-purpose software development.

Candidates should be comfortable performing the following tasks:

- Executing Python scripts from a Linux shell.
- Creating and manipulating variables.
- Working with strings, lists, dictionaries, and nested data structures.
- Using conditional statements and loops.
- Defining and calling functions.
- Importing modules and installing packages.
- Reading and writing files.
- Handling exceptions.
- Extracting information from text using string methods and basic regular expressions.
- Interpreting Python error messages and troubleshooting scripts.
- Reading and modifying existing Python code.

These skills provide the foundation for subsequent CCIE EI automation topics, including:

- Processing JSON, XML, and YAML data.
- Rendering Jinja templates.
- Executing Python scripts within Guest Shell.
- Integrating Python scripts with EEM.
- Interacting with Cisco SD-WAN and Cisco SD-Access controller APIs.

Advanced programming topics such as complex object-oriented programming, asynchronous programming, multithreading, graphical application development, and algorithm design are outside the scope of this section.

---

## Learning Resources

- [Official Python Tutorial](https://docs.python.org/3/tutorial/)
- [Python Standard Library](https://docs.python.org/3/library/)
- [Python Package Index (PyPI)](https://pypi.org/)

Although reading and understanding Python code is important, practical experience is essential.

Readers are encouraged to execute the examples throughout this section, modify the code, observe the results, and experiment with different inputs.