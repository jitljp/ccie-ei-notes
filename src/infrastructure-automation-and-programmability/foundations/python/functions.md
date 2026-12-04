# Functions, Arguments, and Return Values

A **function** is a reusable block of code that performs a specific operation.

Functions allow scripts to be organized into smaller, reusable components, reducing code duplication and improving readability.

In network automation, functions can be used to:

- Generate device configurations.
- Retrieve information from network devices.
- Process API responses.
- Validate network information.
- Perform the same operation on multiple devices.

Python provides built-in functions, such as `print()`, `len()`, and `type()`, and also allows users to define their own functions.

---

## Defining and Calling Functions

A function is defined using the `def` keyword.

Syntax:

```python
def function_name():
    statements
```

For example:

```python
def display_message():
    print("Starting network verification")
```

Defining a function does not execute its body.

The function must be **called** using its name followed by parentheses.

```python
display_message()
```

Output:

```text
Starting network verification
```

A function can be called multiple times.

```python
display_message()
display_message()
```

Output:

```text
Starting network verification
Starting network verification
```

The function definition must be executed before the function can be called.

---

## Parameters and Arguments

Functions can accept input values.

- A **parameter** is a variable specified in a function definition.
- An **argument** is a value supplied when calling a function.

For example:

```python
def connect(hostname):
    print(f"Connecting to {hostname}")

connect("R1")
connect("R2")
```

Output:

```text
Connecting to R1
Connecting to R2
```

In this example:

- `hostname` is a parameter.
- `"R1"` and `"R2"` are arguments.

The parameter receives the argument supplied during the function call.

Note that this example only displays a message; it does not establish an actual network connection.

### Multiple Parameters

A function can define multiple parameters.

```python
def connect(hostname, address):
    print(f"Connecting to {hostname} at {address}")

connect("R1", "192.168.1.1")
```

Output:

```text
Connecting to R1 at 192.168.1.1
```

Arguments can be supplied using positional or keyword notation.

---

## Positional Arguments

**Positional arguments** are assigned to parameters according to their order.

```python
def connect(hostname, address):
    print(f"{hostname}: {address}")

connect("R1", "192.168.1.1")
```

Output:

```text
R1: 192.168.1.1
```

The first argument is assigned to `hostname`, and the second argument is assigned to `address`.

Changing the argument order changes the parameter assignments.

```python
connect("192.168.1.1", "R1")
```

Output:

```text
192.168.1.1: R1
```

---

## Keyword Arguments

**Keyword arguments** explicitly specify the parameter names.

```python
connect(hostname="R1", address="192.168.1.1")
```

Keyword arguments do not need to follow the parameter order.

```python
connect(address="192.168.1.1", hostname="R1")
```

Both calls produce the following output:

```text
R1: 192.168.1.1
```

Positional and keyword arguments can also be combined.

```python
connect("R1", address="192.168.1.1")
```

In ordinary function calls, positional arguments must precede keyword arguments.

The following is invalid:

```python
connect(hostname="R1", "192.168.1.1")
```

Keyword arguments are frequently used when calling functions and methods provided by network automation libraries.

They make the purpose of each argument more explicit.

---

## Default Parameter Values

A function parameter can have a default value.

If the corresponding argument is omitted, the default value is used.

```python
def connect(hostname, port=443):
    print(f"Connecting to {hostname} on port {port}")
```

Call the function without specifying a port:

```python
connect("R1")
```

Output:

```text
Connecting to R1 on port 443
```

Call the function with an explicit port:

```python
connect("R1", port=22)
```

Output:

```text
Connecting to R1 on port 22
```

Parameters without default values are normally specified before parameters with default values.

For example:

```python
def connect(hostname, port=443, timeout=10):
    print(f"{hostname}: port {port}, timeout {timeout}")
```

Keyword arguments allow individual default values to be overridden without specifying all preceding optional arguments.

```python
connect("R1", timeout=30)
```

Output:

```text
R1: port 443, timeout 30
```

### Mutable Default Values

Avoid using mutable objects, such as lists and dictionaries, as default parameter values.

For example:

```python
def add_device(hostname, devices=[]):
    devices.append(hostname)
    return devices
```

The default list is created when the function is defined, not each time the function is called.

Consequently, repeated calls can modify the same list.

```python
print(add_device("R1"))
print(add_device("R2"))
```

Output:

```text
['R1']
['R1', 'R2']
```

A safer approach is to use `None` as the default value and create a new list inside the function.

```python
def add_device(hostname, devices=None):
    if devices is None:
        devices = []

    devices.append(hostname)
    return devices
```

```python
print(add_device("R1"))
print(add_device("R2"))
```

Output:

```text
['R1']
['R2']
```

---

## Return Values

The `return` statement terminates a function and returns a value to the caller.

For example:

```python
def generate_vlan(vlan_id):
    return f"vlan {vlan_id}"
```

The returned value can be assigned to a variable.

```python
command = generate_vlan(100)

print(command)
```

Output:

```text
vlan 100
```

Alternatively, the returned value can be used directly.

```python
print(generate_vlan(200))
```

Output:

```text
vlan 200
```

Functions can return objects of any data type, including strings, integers, Booleans, lists, and dictionaries.

### Returning Boolean Values

Functions that validate information frequently return Boolean values.

```python
def valid_vlan(vlan_id):
    return 1 <= vlan_id <= 4094
```

```python
print(valid_vlan(100))
print(valid_vlan(5000))
```

Output:

```text
True
False
```

The returned Boolean value can be used in a conditional statement.

```python
if valid_vlan(100):
    print("Valid VLAN ID")
```

### Returning Collections

A function can return a list or dictionary.

For example, generate a list of interface configuration commands:

```python
def generate_loopback(interface, address):
    return [
        f"interface {interface}",
        f" ip address {address} 255.255.255.255",
        " no shutdown"
    ]
```

```python
commands = generate_loopback("Loopback0", "1.1.1.1")

print("\n".join(commands))
```

Output:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

Returning a collection allows the caller to process, modify, or combine the returned information.

---

## print() vs. return

Displaying a value using `print()` is different from returning a value using `return`.

Consider the following function:

```python
def generate_vlan(vlan_id):
    print(f"vlan {vlan_id}")
```

```python
command = generate_vlan(100)

print(command)
```

Output:

```text
vlan 100
None
```

The function displays the configuration command but does not explicitly return a value.

A function that finishes without returning a value implicitly returns `None`.

Now consider the following implementation:

```python
def generate_vlan(vlan_id):
    return f"vlan {vlan_id}"
```

```python
command = generate_vlan(100)

print(command)
```

Output:

```text
vlan 100
```

| Operation | Purpose |
|---|---|
| `print()` | Display information |
| `return` | Terminate a function and provide a value to the caller |

Returning information is generally preferable when the result needs to be processed elsewhere in the script.

---

## Returning Multiple Values

Python functions can return multiple values using tuple packing.

```python
def parse_interface(line):
    fields = line.split()

    return fields[0], fields[1]
```

```python
line = "GigabitEthernet1 192.168.1.1 up up"

result = parse_interface(line)

print(result)
```

Output:

```text
('GigabitEthernet1', '192.168.1.1')
```

Although the function appears to return multiple values, it actually returns a single tuple.

The returned tuple can be unpacked directly.

```python
interface, address = parse_interface(line)

print(interface)
print(address)
```

Output:

```text
GigabitEthernet1
192.168.1.1
```

---

## Early Returns

The `return` statement immediately terminates the function.

Statements after an executed `return` are not executed.

This behavior is useful when validating input or checking for error conditions.

```python
def generate_vlan(vlan_id):
    if not 1 <= vlan_id <= 4094:
        return None

    return f"vlan {vlan_id}"
```

```python
print(generate_vlan(100))
print(generate_vlan(5000))
```

Output:

```text
vlan 100
None
```

If the VLAN ID is invalid, the function terminates before generating a configuration command.

An early return can also simplify conditional logic by avoiding unnecessary nesting.

---

## Variable Scope

A variable's **scope** determines where it can be accessed.

### Local Variables

Variables assigned within a function are normally local to that function.

```python
def generate_vlan(vlan_id):
    command = f"vlan {vlan_id}"
    return command
```

The variables `vlan_id` and `command` are local to the function.

```python
generate_vlan(100)

print(command)
```

The final statement raises a `NameError` because `command` is not defined outside the function.

To access the generated command outside the function, return it and assign it to a variable.

```python
command = generate_vlan(100)

print(command)
```

### Global Variables

Variables defined at the module level are referred to as global variables within that module.

Functions can access global variables.

```python
hostname = "R1"

def display_hostname():
    print(hostname)

display_hostname()
```

Output:

```text
R1
```

However, assigning a value to a variable inside a function normally creates a local variable.

```python
hostname = "R1"

def change_hostname():
    hostname = "R2"

change_hostname()

print(hostname)
```

Output:

```text
R1
```

The assignment inside the function does not modify the global variable.

The `global` keyword allows a function to assign to a global variable, but relying on global variables is generally discouraged.

Prefer passing information as arguments and returning results.

```python
def change_hostname(hostname):
    return hostname.upper()

hostname = change_hostname("r1")

print(hostname)
```

Output:

```text
R1
```

---

## Mutable Objects as Arguments

Passing a list or dictionary to a function does not automatically create a copy.

The function receives a reference to the same object.

For example:

```python
def add_device(devices, hostname):
    devices.append(hostname)

devices = ["R1", "R2"]

add_device(devices, "R3")

print(devices)
```

Output:

```text
['R1', 'R2', 'R3']
```

The original list is modified even though the function does not explicitly return it.

However, reassigning a parameter does not reassign the caller's variable.

```python
def replace_devices(devices):
    devices = ["R3"]

devices = ["R1", "R2"]

replace_devices(devices)

print(devices)
```

Output:

```text
['R1', 'R2']
```

To modify a separate list without affecting the original list, create a copy.

```python
def add_device(devices, hostname):
    new_devices = devices.copy()
    new_devices.append(hostname)

    return new_devices
```

```python
devices = ["R1", "R2"]
updated = add_device(devices, "R3")

print(devices)
print(updated)
```

Output:

```text
['R1', 'R2']
['R1', 'R2', 'R3']
```

Remember that `copy()` creates a shallow copy.

Nested mutable objects can still be shared between the original and copied collections.

---

## Variable-Length Arguments

Some functions accept a variable number of arguments.

Python provides two common mechanisms:

| Syntax | Purpose |
|---|---|
| `*args` | Collect additional positional arguments into a tuple |
| `**kwargs` | Collect additional keyword arguments into a dictionary |

### *args

```python
def display_devices(*args):
    print(args)

display_devices("R1", "R2", "R3")
```

Output:

```text
('R1', 'R2', 'R3')
```

The function can accept any number of positional arguments.

### **kwargs

```python
def display_device(**kwargs):
    print(kwargs)

display_device(hostname="R1", port=443)
```

Output:

```text
{'hostname': 'R1', 'port': 443}
```

The function can accept arbitrary keyword arguments, which are collected into a dictionary.

The names `args` and `kwargs` are conventions. The `*` and `**` prefixes determine the behavior.

### Argument Unpacking

The `*` and `**` prefixes can also be used when calling functions.

For example, unpack a list into positional arguments:

```python
def connect(hostname, address):
    print(f"{hostname}: {address}")

device = ["R1", "192.168.1.1"]

connect(*device)
```

Output:

```text
R1: 192.168.1.1
```

Unpack a dictionary into keyword arguments:

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1"
}

connect(**device)
```

Output:

```text
R1: 192.168.1.1
```

This is equivalent to:

```python
connect(hostname="R1", address="192.168.1.1")
```

Dictionary keys must be strings and must be compatible with the function's accepted keyword arguments.

This syntax is sometimes used to pass connection parameters stored in dictionaries to network automation libraries.

For CCIE EI, recognizing these patterns is more important than defining complex functions with variable-length arguments.

---

## Type Hints

Python supports optional **type hints** that indicate the expected types of parameters and return values.

For example:

```python
def valid_vlan(vlan_id: int) -> bool:
    return 1 <= vlan_id <= 4094
```

In this example:

- `vlan_id: int` indicates that the parameter is expected to be an integer.
- `-> bool` indicates that the function is expected to return a Boolean.

Type hints are not automatically enforced by Python at runtime.

They are primarily used for documentation and static analysis.

It is sufficient to recognize basic type hints when reading existing automation scripts.

---

## Function Documentation

A function can include a **docstring** describing its purpose.

A docstring is a string literal placed at the beginning of the function body.

```python
def valid_vlan(vlan_id):
    """Return True if the VLAN ID is valid."""
    return 1 <= vlan_id <= 4094
```

The built-in `help()` function displays the function's signature and documentation.

```python
help(valid_vlan)
```

Example output:

```text
valid_vlan(vlan_id)
    Return True if the VLAN ID is valid.
```

Remember to specify the function itself, without calling it.

```python
help(valid_vlan)
```

---

## Example: Processing Network Device Information

Consider the following simplified API response:

```python
response = {
    "data": [
        {"hostname": "R1", "status": "reachable"},
        {"hostname": "R2", "status": "unreachable"},
        {"hostname": "R3", "status": "reachable"},
        {"hostname": "R4", "status": "unreachable"}
    ]
}
```

Define a function that extracts the hostnames of unreachable devices.

```python
def get_unreachable_devices(response):
    unreachable = []

    for device in response["data"]:
        if device["status"] == "unreachable":
            unreachable.append(device["hostname"])

    return unreachable
```

Call the function and process its returned value.

```python
failed = get_unreachable_devices(response)

if failed:
    print("Unreachable devices:", ", ".join(failed))
else:
    print("All devices are reachable")
```

Output:

```text
Unreachable devices: R2, R4
```

Separating data processing from display makes the function reusable.

For example, the returned list could instead be written to a file or used to generate a report.

---

## Practice Exercises

### Exercise 1: Validate HTTP Status Codes

Define a function named `is_successful()` that accepts an HTTP status code and returns `True` if the code belongs to the successful HTTP 2xx category.

Test the function:

```python
print(is_successful(200))
print(is_successful(201))
print(is_successful(404))
print(is_successful(503))
```

Expected output:

```text
True
True
False
False
```

<details>
<summary>Show Solution</summary>

```python
def is_successful(status_code):
    return 200 <= status_code < 300
```

</details>

### Exercise 2: Default Parameter Values

Define a function named `generate_loopback()` that accepts the following parameters:

- Interface number.
- IP address.
- Subnet mask, defaulting to `255.255.255.255`.

The function must return a multiline configuration string.

Test the function:

```python
print(generate_loopback(0, "1.1.1.1"))
print(generate_loopback(1, "2.2.2.2", mask="255.255.255.0"))
```

Expected output:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
interface Loopback1
 ip address 2.2.2.2 255.255.255.0
 no shutdown
```

<details>
<summary>Show Solution</summary>

```python
def generate_loopback(number, address, mask="255.255.255.255"):
    return f"""interface Loopback{number}
 ip address {address} {mask}
 no shutdown"""
```

</details>

### Exercise 3: Generate Interface Configurations

Given the following data:

```python
interfaces = [
    {
        "name": "Loopback0",
        "address": "1.1.1.1",
        "enabled": True
    },
    {
        "name": "Loopback1",
        "address": "2.2.2.2",
        "enabled": False
    }
]
```

Define a function named `generate_interface()` that accepts an interface dictionary and returns a multiline configuration string.

The function must include:

- The interface declaration.
- The IP address with a /32 subnet mask.
- `no shutdown` if the interface is enabled.
- `shutdown` otherwise.

Use a `for` loop to call the function for each interface.

Expected output:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
interface Loopback1
 ip address 2.2.2.2 255.255.255.255
 shutdown
```

<details>
<summary>Show Solution</summary>

```python
def generate_interface(interface):
    commands = [
        f"interface {interface['name']}",
        f" ip address {interface['address']} 255.255.255.255"
    ]

    if interface["enabled"]:
        commands.append(" no shutdown")
    else:
        commands.append(" shutdown")

    return "\n".join(commands)


for interface in interfaces:
    print(generate_interface(interface))
```

</details>

### Exercise 4: Compare BGP Prefixes

Define a function named `compare_prefixes()` that accepts two collections of prefixes.

The function must return a dictionary containing:

- `missing`: Expected prefixes that were not received.
- `unexpected`: Received prefixes that were not expected.
- `common`: Expected prefixes that were received.

Store the prefixes as sorted lists in the returned dictionary.

Use the following data:

```python
expected = [
    "10.1.1.0/24",
    "10.1.2.0/24",
    "10.1.3.0/24"
]

received = [
    "10.1.1.0/24",
    "10.1.3.0/24",
    "10.1.4.0/24"
]
```

Call the function:

```python
from pprint import pprint

pprint(compare_prefixes(expected, received))
```

Expected output:

```text
{'common': ['10.1.1.0/24', '10.1.3.0/24'],
 'missing': ['10.1.2.0/24'],
 'unexpected': ['10.1.4.0/24']}
```

<details>
<summary>Show Solution</summary>

```python
def compare_prefixes(expected, received):
    expected = set(expected)
    received = set(received)

    return {
        "missing": sorted(expected - received),
        "unexpected": sorted(received - expected),
        "common": sorted(expected & received)
    }
```

</details>

### Exercise 5: Argument Unpacking

Given the following function:

```python
def connect(hostname, address, port=443):
    print(f"{hostname}: {address}:{port}")
```

And the following dictionary:

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 22
}
```

Call the function by unpacking the dictionary into keyword arguments.

Expected output:

```text
R1: 192.168.1.1:22
```

<details>
<summary>Show Solution</summary>

```python
connect(**device)
```

</details>

---

## Key Concepts

- Functions are defined using the `def` keyword.
- Defining a function does not execute its body.
- Parameters are specified in function definitions, whereas arguments are supplied in function calls.
- Positional arguments are assigned according to their order.
- Keyword arguments explicitly specify parameter names.
- Default parameter values are used when the corresponding arguments are omitted.
- Avoid mutable default parameter values unless shared state is intentional.
- The `return` statement terminates a function and provides a value to the caller.
- A function without an explicit return value returns `None`.
- Returning multiple comma-separated values produces a tuple.
- Variables assigned inside a function are normally local to that function.
- Functions can modify mutable objects passed as arguments.
- `*args` collects additional positional arguments into a tuple.
- `**kwargs` collects additional keyword arguments into a dictionary.
- `*` and `**` can also unpack arguments when calling functions.
- Type hints indicate expected types but are not automatically enforced at runtime.

---

## References

- [Python Tutorial: Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)
- [Python Tutorial: More on Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#more-on-defining-functions)
- [Python Tutorial: Arbitrary Argument Lists](https://docs.python.org/3/tutorial/controlflow.html#arbitrary-argument-lists)
- [Python Tutorial: Unpacking Argument Lists](https://docs.python.org/3/tutorial/controlflow.html#unpacking-argument-lists)