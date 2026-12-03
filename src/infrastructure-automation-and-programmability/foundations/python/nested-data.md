# Nested Data Structures

A **nested data structure** is a data structure that contains other data structures.

In Python, lists and dictionaries can contain other lists and dictionaries.

Nested data structures are particularly important in network automation because API responses, device inventories, and structured configuration data frequently contain multiple levels of information.

The most common structures encountered in network automation are:

- Dictionaries containing dictionaries.
- Dictionaries containing lists.
- Lists containing dictionaries.
- Combinations of the above.

---

## Dictionaries Containing Dictionaries

A dictionary can contain other dictionaries as values.

For example, the following dictionary represents a device inventory:

```python
devices = {
    "R1": {
        "address": "192.168.1.1",
        "platform": "iosxe"
    },
    "R2": {
        "address": "192.168.1.2",
        "platform": "iosxe"
    }
}
```

Accessing the key `"R1"` returns its associated dictionary.

```python
print(devices["R1"])
```

Output:

```text
{'address': '192.168.1.1', 'platform': 'iosxe'}
```

Additional keys can be specified to access values within the nested dictionary.

```python
print(devices["R1"]["address"])
print(devices["R2"]["platform"])
```

Output:

```text
192.168.1.1
iosxe
```

Each pair of square brackets accesses one level of the data structure.

```text
devices
 |
 +-- R1
 |    +-- address: 192.168.1.1
 |    +-- platform: iosxe
 |
 +-- R2
      +-- address: 192.168.1.2
      +-- platform: iosxe
```

Nested values can also be modified.

```python
devices["R1"]["address"] = "192.168.1.10"
```

New entries can be added to nested dictionaries.

```python
devices["R1"]["port"] = 443
```

---

## Dictionaries Containing Lists

Dictionary values can also be lists.

```python
device = {
    "hostname": "R1",
    "interfaces": [
        "GigabitEthernet1",
        "GigabitEthernet2",
        "Loopback0"
    ]
}
```

Accessing the key `"interfaces"` returns a list.

```python
print(device["interfaces"])
```

Output:

```text
['GigabitEthernet1', 'GigabitEthernet2', 'Loopback0']
```

Individual list elements can be accessed using indexes.

```python
print(device["interfaces"][0])
print(device["interfaces"][-1])
```

Output:

```text
GigabitEthernet1
Loopback0
```

The first pair of square brackets accesses a dictionary key.

The second pair of square brackets accesses a list index.

List methods can be called directly on the nested list.

```python
device["interfaces"].append("Loopback1")

print(device["interfaces"])
```

Output:

```text
['GigabitEthernet1', 'GigabitEthernet2', 'Loopback0', 'Loopback1']
```

---

## Lists Containing Dictionaries

Lists of dictionaries are one of the most common data structures encountered in network automation.

For example:

```python
interfaces = [
    {
        "name": "GigabitEthernet1",
        "address": "192.168.1.1",
        "status": "up"
    },
    {
        "name": "GigabitEthernet2",
        "address": "192.168.2.1",
        "status": "down"
    }
]
```

Accessing an individual list element returns a dictionary.

```python
print(interfaces[0])
```

Output:

```text
{'name': 'GigabitEthernet1', 'address': '192.168.1.1', 'status': 'up'}
```

A dictionary key can then be specified to retrieve an individual value.

```python
print(interfaces[0]["name"])
print(interfaces[1]["status"])
```

Output:

```text
GigabitEthernet1
down
```

Values can also be modified.

```python
interfaces[1]["status"] = "up"
```

Another dictionary can be appended to the list.

```python
interfaces.append({
    "name": "Loopback0",
    "address": "1.1.1.1",
    "status": "up"
})
```

---

## Navigating Nested Data Structures

Real API responses frequently combine multiple levels of dictionaries and lists.

Consider the following simplified API response, which has already been decoded into Python objects:

```python
response = {
    "data": [
        {
            "hostname": "R1",
            "system-ip": "1.1.1.1",
            "reachability": "reachable",
            "interfaces": [
                {
                    "name": "GigabitEthernet1",
                    "status": "up"
                },
                {
                    "name": "GigabitEthernet2",
                    "status": "down"
                }
            ]
        },
        {
            "hostname": "R2",
            "system-ip": "2.2.2.2",
            "reachability": "reachable",
            "interfaces": [
                {
                    "name": "GigabitEthernet1",
                    "status": "up"
                }
            ]
        }
    ]
}
```

The structure can be visualized as follows:

```text
response (dict)
 |
 +-- "data" (list)
      |
      +-- [0] (dict)
      |    +-- "hostname": R1
      |    +-- "system-ip": 1.1.1.1
      |    +-- "reachability": reachable
      |    +-- "interfaces" (list)
      |         +-- [0] (dict)
      |         |    +-- "name": GigabitEthernet1
      |         |    +-- "status": up
      |         |
      |         +-- [1] (dict)
      |              +-- "name": GigabitEthernet2
      |              +-- "status": down
      |
      +-- [1] (dict)
           +-- "hostname": R2
           +-- ...
```

To access R1's system IP address:

```python
print(response["data"][0]["system-ip"])
```

Output:

```text
1.1.1.1
```

To access the status of R1's second interface:

```python
print(response["data"][0]["interfaces"][1]["status"])
```

Output:

```text
down
```

The expression is evaluated from left to right.

| Expression | Result |
|---|---|
| `response` | Dictionary |
| `response["data"]` | List of device dictionaries |
| `response["data"][0]` | R1 dictionary |
| `response["data"][0]["interfaces"]` | List of interface dictionaries |
| `response["data"][0]["interfaces"][1]` | Second interface dictionary |
| `response["data"][0]["interfaces"][1]["status"]` | `"down"` |

When navigating nested data structures, use:

- A key to access a dictionary value.
- An index to access a list element.

The type of object at each level determines how the next level is accessed.

### Using Intermediate Variables

Long expressions can be divided into multiple statements to improve readability.

```python
devices = response["data"]
device = devices[0]
interfaces = device["interfaces"]
interface = interfaces[1]

print(interface["status"])
```

Output:

```text
down
```

This approach is also useful when troubleshooting errors in nested expressions.

---

## Iterating over Nested Data Structures

Nested data structures are frequently processed using `for` loops.

Detailed loop syntax is covered in [For Loops and While Loops](loops.md).

### Iterating over a List of Dictionaries

Consider the following device inventory:

```python
devices = [
    {
        "hostname": "R1",
        "address": "192.168.1.1"
    },
    {
        "hostname": "R2",
        "address": "192.168.1.2"
    },
    {
        "hostname": "R3",
        "address": "192.168.1.3"
    }
]
```

Each element in the list is a dictionary.

```python
for device in devices:
    print(device["hostname"])
```

Output:

```text
R1
R2
R3
```

Multiple values can be extracted from each dictionary.

```python
for device in devices:
    print(f"{device['hostname']}: {device['address']}")
```

Output:

```text
R1: 192.168.1.1
R2: 192.168.1.2
R3: 192.168.1.3
```

### Iterating over a Dictionary of Dictionaries

Consider an alternative inventory structure:

```python
devices = {
    "R1": {
        "address": "192.168.1.1",
        "platform": "iosxe"
    },
    "R2": {
        "address": "192.168.1.2",
        "platform": "iosxe"
    }
}
```

The `items()` method allows iteration over both the hostname keys and their associated dictionaries.

```python
for hostname, device in devices.items():
    print(f"{hostname}: {device['address']}")
```

Output:

```text
R1: 192.168.1.1
R2: 192.168.1.2
```

### Nested Loops

When a collection contains other collections, multiple loops might be required.

Consider the following inventory:

```python
devices = [
    {
        "hostname": "R1",
        "interfaces": ["GigabitEthernet1", "Loopback0"]
    },
    {
        "hostname": "R2",
        "interfaces": ["GigabitEthernet1", "GigabitEthernet2"]
    }
]
```

An outer loop iterates over the devices.

An inner loop iterates over the interfaces of each device.

```python
for device in devices:
    print(device["hostname"])

    for interface in device["interfaces"]:
        print(f"  {interface}")
```

Output:

```text
R1
  GigabitEthernet1
  Loopback0
R2
  GigabitEthernet1
  GigabitEthernet2
```

This pattern is commonly used when processing API responses containing multiple devices, each with multiple interfaces or other resources.

---

## Filtering Nested Data

A common automation task is to extract specific information from a larger data structure.

For example, consider the following list of interface dictionaries:

```python
interfaces = [
    {"name": "GigabitEthernet1", "status": "up"},
    {"name": "GigabitEthernet2", "status": "down"},
    {"name": "Loopback0", "status": "up"},
    {"name": "Loopback1", "status": "down"}
]
```

Create a list containing the names of interfaces whose status is `"down"`.

```python
down_interfaces = []

for interface in interfaces:
    if interface["status"] == "down":
        down_interfaces.append(interface["name"])

print(down_interfaces)
```

Output:

```text
['GigabitEthernet2', 'Loopback1']
```

This pattern combines several fundamental Python concepts:

1. Iterate over a collection.
2. Access a value within each element.
3. Test a condition.
4. Append selected information to a new list.

This pattern is useful for identifying unreachable devices, failed interfaces, missing routes, and other network conditions.

---

## Handling Missing Data

API responses might omit optional fields.

Consider the following dictionary:

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1"
}
```

Attempting to access a nonexistent key results in a `KeyError`.

```python
print(device["serial_number"])
```

Use `get()` to retrieve optional values safely.

```python
print(device.get("serial_number", "UNKNOWN"))
```

Output:

```text
UNKNOWN
```

### Missing Nested Dictionaries

Consider the following expression:

```python
device["management"]["address"]
```

A `KeyError` occurs if either `"management"` or `"address"` is absent from its respective dictionary.

The `get()` method can be chained to handle missing dictionary keys.

```python
address = device.get("management", {}).get("address", "UNKNOWN")

print(address)
```

Output:

```text
UNKNOWN
```

If `"management"` is absent, the first `get()` returns an empty dictionary.

The second `get()` then returns `"UNKNOWN"` because the empty dictionary does not contain the key `"address"`.

This expression assumes that `"management"`, if present, contains a dictionary. If its value is `None` or another incompatible type, an error can still occur.

### Missing Nested Lists

An empty list can be specified as the default value when retrieving an optional list.

```python
for interface in device.get("interfaces", []):
    print(interface)
```

If `"interfaces"` is absent, the loop iterates over an empty list and performs no operations.

This is a useful pattern when processing optional collections in API responses.

---

## Copying Nested Data Structures

As introduced in the previous pages, the `copy()` methods of lists and dictionaries create **shallow copies**.

A shallow copy creates a separate outer collection, but nested objects remain shared.

Consider the following example:

```python
device1 = {
    "hostname": "R1",
    "interfaces": ["GigabitEthernet1"]
}

device2 = device1.copy()
```

The two dictionaries are separate objects, but both reference the same nested list.

```text
device1 --> dict 1 ----+
                       |
                       v
              ["GigabitEthernet1"]
                       ^
                       |
device2 --> dict 2 ----+
```

Modifying the nested list through either dictionary affects both dictionaries.

```python
device2["interfaces"].append("Loopback0")

print(device1["interfaces"])
print(device2["interfaces"])
```

Output:

```text
['GigabitEthernet1', 'Loopback0']
['GigabitEthernet1', 'Loopback0']
```

### Deep Copies

The `deepcopy()` function from Python's standard `copy` module can create an independent copy of nested lists and dictionaries.

```python
from copy import deepcopy

device1 = {
    "hostname": "R1",
    "interfaces": ["GigabitEthernet1"]
}

device2 = deepcopy(device1)

device2["interfaces"].append("Loopback0")

print(device1["interfaces"])
print(device2["interfaces"])
```

Output:

```text
['GigabitEthernet1']
['GigabitEthernet1', 'Loopback0']
```

| Operation | Behavior |
|---|---|
| `device2 = device1` | References the same object |
| `device2 = device1.copy()` | Creates a shallow copy |
| `device2 = deepcopy(device1)` | Creates a deep copy |

Deep copies can be useful when creating multiple device configurations from a common data structure.

---

## Inspecting Nested Data Structures

Large nested data structures can be difficult to read using `print()`.

Python's standard `pprint` module provides functionality for displaying data structures in a more readable format.

```python
from pprint import pprint

devices = [
    {
        "hostname": "R1",
        "address": "192.168.1.1",
        "interfaces": ["GigabitEthernet1", "Loopback0"]
    },
    {
        "hostname": "R2",
        "address": "192.168.1.2",
        "interfaces": ["GigabitEthernet1"]
    }
]

pprint(devices)
```

Example output:

```text
[{'address': '192.168.1.1',
  'hostname': 'R1',
  'interfaces': ['GigabitEthernet1', 'Loopback0']},
 {'address': '192.168.1.2',
  'hostname': 'R2',
  'interfaces': ['GigabitEthernet1']}]
```

The `pprint()` function is particularly useful when inspecting unfamiliar API responses.

The `type()` function can also be used to determine the type of object at a specific level.

```python
print(type(devices))
print(type(devices[0]))
print(type(devices[0]["interfaces"]))
print(type(devices[0]["interfaces"][0]))
```

Output:

```text
<class 'list'>
<class 'dict'>
<class 'list'>
<class 'str'>
```

Understanding the structure of returned data is often the first step in writing a script to process it.

---

## Practice Exercises

### Exercise 1: Access Nested Values

Given the following dictionary:

```python
device = {
    "hostname": "R1",
    "management": {
        "address": "192.168.1.1",
        "port": 443
    },
    "interfaces": [
        "GigabitEthernet1",
        "GigabitEthernet2",
        "Loopback0"
    ]
}
```

Display:

1. The management IP address.
2. The management port.
3. The last interface.

<details>
<summary>Show Solution</summary>

```python
print(device["management"]["address"])
print(device["management"]["port"])
print(device["interfaces"][-1])
```

Output:

```text
192.168.1.1
443
Loopback0
```

</details>

### Exercise 2: Process an API Response

Given the following simplified API response:

```python
response = {
    "data": [
        {"hostname": "R1", "system-ip": "1.1.1.1"},
        {"hostname": "R2", "system-ip": "2.2.2.2"},
        {"hostname": "R3", "system-ip": "3.3.3.3"}
    ]
}
```

Generate the following output:

```text
R1: 1.1.1.1
R2: 2.2.2.2
R3: 3.3.3.3
```

<details>
<summary>Show Solution</summary>

```python
for device in response["data"]:
    print(f"{device['hostname']}: {device['system-ip']}")
```

</details>

### Exercise 3: Identify Unreachable Devices

Given the following data:

```python
response = {
    "data": [
        {"hostname": "R1", "reachability": "reachable"},
        {"hostname": "R2", "reachability": "unreachable"},
        {"hostname": "R3", "reachability": "reachable"},
        {"hostname": "R4", "reachability": "unreachable"}
    ]
}
```

Create a list containing the hostnames of unreachable devices.

Expected output:

```text
['R2', 'R4']
```

<details>
<summary>Show Solution</summary>

```python
unreachable = []

for device in response["data"]:
    if device["reachability"] == "unreachable":
        unreachable.append(device["hostname"])

print(unreachable)
```

</details>

### Exercise 4: Process Nested Interface Data

Given the following data:

```python
devices = [
    {
        "hostname": "R1",
        "interfaces": [
            {"name": "GigabitEthernet1", "status": "up"},
            {"name": "GigabitEthernet2", "status": "down"}
        ]
    },
    {
        "hostname": "R2",
        "interfaces": [
            {"name": "GigabitEthernet1", "status": "down"},
            {"name": "Loopback0", "status": "up"}
        ]
    }
]
```

Display the hostname and interface name of each interface whose status is `"down"`.

Expected output:

```text
R1: GigabitEthernet2
R2: GigabitEthernet1
```

<details>
<summary>Show Solution</summary>

```python
for device in devices:
    for interface in device["interfaces"]:
        if interface["status"] == "down":
            print(f"{device['hostname']}: {interface['name']}")
```

</details>

### Exercise 5: Handle Missing Fields

Given the following dictionary:

```python
device = {
    "hostname": "R1"
}
```

Retrieve the value of the `"address"` key within the `"management"` dictionary, returning `"UNKNOWN"` if either key is absent.

<details>
<summary>Show Solution</summary>

```python
print(device.get("management", {}).get("address", "UNKNOWN"))
```

Output:

```text
UNKNOWN
```

</details>

---

## Key Concepts

- Lists and dictionaries can contain other lists and dictionaries.
- Lists of dictionaries are particularly common in API responses.
- Navigate nested dictionaries using keys and nested lists using indexes.
- Nested expressions are evaluated from left to right.
- Intermediate variables can simplify complex expressions.
- Nested loops can process collections within collections.
- The `get()` method is useful when processing optional dictionary fields.
- Shallow copies share references to nested objects.
- The `deepcopy()` function can create independent copies of nested lists and dictionaries.
- The `pprint()` and `type()` functions are useful when inspecting unfamiliar data structures.

---

## References

- [Python Tutorial: Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Python Standard Library: pprint](https://docs.python.org/3/library/pprint.html)
- [Python Standard Library: Shallow and Deep Copy Operations](https://docs.python.org/3/library/copy.html)