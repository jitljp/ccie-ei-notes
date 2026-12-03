# Dictionaries and Sets

Python provides two additional collection types that are useful for network automation:

- **Dictionary (`dict`):** A mutable mapping of unique keys to values.
- **Set (`set`):** An unordered, mutable collection of unique elements.

Dictionaries are particularly important when processing structured data, such as JSON and YAML documents and API responses.

Sets are useful when removing duplicate values and comparing collections of network information.

---

## Creating Dictionaries

A **dictionary** stores information as key-value pairs.

Dictionaries can be created by enclosing comma-separated key-value pairs in curly braces.

A colon separates each key from its associated value.

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 443,
    "enabled": True
}
```

In this example:

- `"hostname"` is a key, and `"R1"` is its value.
- `"address"` is a key, and `"192.168.1.1"` is its value.
- `"port"` is a key, and `443` is its value.
- `"enabled"` is a key, and `True` is its value.

Dictionary values can be of any data type, including other dictionaries and lists.

### Dictionary Keys

Dictionary keys must be unique and **hashable**.

Common types that can be used as dictionary keys include strings, integers, and tuples containing only hashable elements.

Mutable types such as lists, dictionaries, and sets cannot be used as dictionary keys.

Strings are the most commonly used dictionary keys in network automation.

If the same key is specified multiple times, the last value is retained.

```python
device = {
    "hostname": "R1",
    "hostname": "R2"
}

print(device)
```

Output:

```text
{'hostname': 'R2'}
```

Although keys must be unique, multiple keys can have the same value.

### Dictionary Order

Starting with Python 3.7, dictionaries are guaranteed to preserve insertion order.

However, dictionaries are **mappings**, not sequences.

Their elements are normally accessed using keys rather than positional indexes.

### Empty Dictionaries

An empty dictionary can be created using either of the following methods:

```python
device = {}
```

```python
device = dict()
```

---

## Accessing Dictionary Values

Individual values can be accessed by specifying their associated keys in square brackets.

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 443
}

print(device["hostname"])
print(device["address"])
print(device["port"])
```

Output:

```text
R1
192.168.1.1
443
```

Unlike lists and tuples, dictionaries do not use positional indexes.

For example, `device[0]` attempts to retrieve the value associated with the integer key `0`, not the first element.

### Missing Keys

Attempting to access a key that does not exist results in a `KeyError`.

```python
print(device["serial_number"])
```

Example error:

```text
KeyError: 'serial_number'
```

This is particularly relevant when processing API responses because some fields might be optional.

### get()

The `get()` method retrieves the value associated with a key without raising a `KeyError` if the key is absent.

```python
print(device.get("hostname"))
print(device.get("serial_number"))
```

Output:

```text
R1
None
```

An optional second argument specifies a default value to return if the key is absent.

```python
print(device.get("serial_number", "UNKNOWN"))
```

Output:

```text
UNKNOWN
```

The default value is only returned if the key is absent.

If the key exists and its value is `None`, `get()` returns `None` rather than the specified default.

| Operation | Key Exists | Key Is Absent |
|---|---|---|
| `device[key]` | Associated value | `KeyError` |
| `device.get(key)` | Associated value | `None` |
| `device.get(key, default)` | Associated value | Default value |

The `get()` method is particularly useful when processing optional fields in structured data.

---

## Adding and Modifying Dictionary Entries

Dictionaries are mutable.

A new key-value pair can be added by assigning a value to a key that does not already exist.

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1"
}

device["port"] = 443

print(device)
```

Output:

```text
{'hostname': 'R1', 'address': '192.168.1.1', 'port': 443}
```

If the key already exists, its associated value is replaced.

```python
device["hostname"] = "R2"

print(device)
```

Output:

```text
{'hostname': 'R2', 'address': '192.168.1.1', 'port': 443}
```

### update()

The `update()` method adds or modifies multiple key-value pairs.

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1"
}

device.update({
    "address": "192.168.1.2",
    "port": 443,
    "enabled": True
})

print(device)
```

Output:

```text
{'hostname': 'R1', 'address': '192.168.1.2', 'port': 443, 'enabled': True}
```

Existing keys are updated, and new keys are added.

The `update()` method modifies the original dictionary and returns `None`.

---

## Removing Dictionary Entries

### del

The `del` statement removes a key and its associated value.

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 443
}

del device["port"]

print(device)
```

Output:

```text
{'hostname': 'R1', 'address': '192.168.1.1'}
```

If the key does not exist, a `KeyError` occurs.

### pop()

The `pop()` method removes a key-value pair and returns its associated value.

```python
device = {
    "hostname": "R1",
    "port": 443
}

port = device.pop("port")

print(port)
print(device)
```

Output:

```text
443
{'hostname': 'R1'}
```

Unlike the list `pop()` method, the dictionary `pop()` method takes a key rather than an index.

An optional default value can be specified to avoid a `KeyError` if the key is absent.

```python
print(device.pop("serial_number", None))
```

Output:

```text
None
```

### clear()

The `clear()` method removes all entries from a dictionary.

```python
device.clear()

print(device)
```

Output:

```text
{}
```

---

## Dictionary Length and Membership

The `len()` function returns the number of key-value pairs in a dictionary.

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 443
}

print(len(device))
```

Output:

```text
3
```

The `in` and `not in` operators test for dictionary **keys**, not values.

```python
print("hostname" in device)
print("R1" in device)
print("serial_number" not in device)
```

Output:

```text
True
False
True
```

Membership testing is useful when determining whether an expected field exists before accessing it.

```python
if "hostname" in device:
    print(device["hostname"])
```

Output:

```text
R1
```

Like lists, empty dictionaries are falsy, whereas nonempty dictionaries are truthy.

---

## Dictionary Keys, Values, and Items

Python provides three important dictionary methods for accessing collections of keys and values.

| Method | Description |
|---|---|
| `keys()` | Return a view of the dictionary's keys |
| `values()` | Return a view of the dictionary's values |
| `items()` | Return a view of the dictionary's key-value pairs |

Consider the following dictionary:

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 443
}
```

### keys()

```python
print(device.keys())
```

Output:

```text
dict_keys(['hostname', 'address', 'port'])
```

### values()

```python
print(device.values())
```

Output:

```text
dict_values(['R1', '192.168.1.1', 443])
```

The `values()` method can be used to test whether a dictionary contains a particular value.

```python
print("R1" in device.values())
```

Output:

```text
True
```

### items()

```python
print(device.items())
```

Output:

```text
dict_items([('hostname', 'R1'), ('address', '192.168.1.1'), ('port', 443)])
```

Each key-value pair is represented as a two-element tuple.

The `items()` method is particularly useful when iterating over dictionaries.

### Dictionary Views

The objects returned by `keys()`, `values()`, and `items()` are dictionary views, not lists.

A view reflects changes made to the underlying dictionary.

If a list is required, use the `list()` function.

```python
keys = list(device.keys())

print(keys)
```

Output:

```text
['hostname', 'address', 'port']
```

---

## Iterating over Dictionaries

A `for` loop can be used to process dictionary entries.

Consider a dictionary mapping router hostnames to management IP addresses:

```python
devices = {
    "R1": "192.168.1.1",
    "R2": "192.168.1.2",
    "R3": "192.168.1.3"
}
```

### Iterating over Keys

By default, iterating over a dictionary returns its keys.

```python
for hostname in devices:
    print(hostname)
```

Output:

```text
R1
R2
R3
```

This is equivalent to:

```python
for hostname in devices.keys():
    print(hostname)
```

The associated values can be accessed using the keys.

```python
for hostname in devices:
    print(devices[hostname])
```

Output:

```text
192.168.1.1
192.168.1.2
192.168.1.3
```

### Iterating over Values

Use the `values()` method to iterate directly over the values.

```python
for address in devices.values():
    print(address)
```

Output:

```text
192.168.1.1
192.168.1.2
192.168.1.3
```

### Iterating over Keys and Values

Use the `items()` method to iterate over both keys and values.

```python
for hostname, address in devices.items():
    print(f"Connecting to {hostname} at {address}")
```

Output:

```text
Connecting to R1 at 192.168.1.1
Connecting to R2 at 192.168.1.2
Connecting to R3 at 192.168.1.3
```

Each key-value tuple is unpacked into two variables.

This is one of the most common dictionary iteration patterns in network automation.

---

## Dictionary Assignment and Copying

Like lists, dictionaries are mutable objects.

Assigning a dictionary to another variable does not create an independent copy.

```python
device1 = {"hostname": "R1"}
device2 = device1

device2["hostname"] = "R2"

print(device1)
print(device2)
```

Output:

```text
{'hostname': 'R2'}
{'hostname': 'R2'}
```

Both variables reference the same dictionary object.

The `copy()` method creates a separate dictionary.

```python
device1 = {"hostname": "R1"}
device2 = device1.copy()

device2["hostname"] = "R2"

print(device1)
print(device2)
```

Output:

```text
{'hostname': 'R1'}
{'hostname': 'R2'}
```

The `copy()` method creates a **shallow copy**, just like the list `copy()` method.

Nested mutable objects are not independently copied.

This behavior is covered further in [Nested Data Structures](nested-data.md).

---

## Dictionaries in Network Automation

Dictionaries are particularly important when processing structured data.

For example, consider the following JSON document:

```json
{
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 443,
    "enabled": true,
    "description": null
}
```

When decoded using Python's `json` module, the JSON object becomes a Python dictionary.

```python
{
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 443,
    "enabled": True,
    "description": None
}
```

Individual fields can then be accessed using dictionary keys.

| JSON Type | Python Type |
|---|---|
| Object | `dict` |
| Array | `list` |
| String | `str` |
| Number | `int` or `float` |
| Boolean | `bool` |
| Null | `NoneType` |

JSON objects use string keys, whereas Python dictionaries support other hashable key types.

API responses frequently contain dictionaries nested within lists and other dictionaries.

These structures are covered in the next page and are used extensively throughout the subsequent automation exercises.

---

## Dictionary Method Reference

The following methods are sufficient for most basic network automation tasks.

| Method | Purpose | Return Value |
|---|---|---|
| `get(key, default)` | Retrieve a value safely | Associated or default value |
| `keys()` | Access keys | Dictionary view |
| `values()` | Access values | Dictionary view |
| `items()` | Access key-value pairs | Dictionary view |
| `update(mapping)` | Add or modify entries | `None` |
| `pop(key)` | Remove and return a value | Removed value |
| `clear()` | Remove all entries | `None` |
| `copy()` | Create a shallow copy | Dictionary |

For CCIE EI, prioritize `get()`, `keys()`, `values()`, and `items()`, as well as ordinary key-based access and assignment.

---

## Sets

A **set** is an unordered, mutable collection of unique elements.

Sets are useful when:

- Removing duplicate values.
- Testing membership.
- Comparing expected and actual network information.
- Identifying common or missing elements between collections.

Unlike lists and tuples, sets do not support indexing or slicing.

Set elements must be hashable.

---

## Creating Sets

A set can be created by enclosing comma-separated elements in curly braces.

```python
vlans = {10, 20, 30}
```

Duplicate elements are automatically eliminated.

```python
vlans = {10, 20, 20, 30}

print(len(vlans))
```

Output:

```text
3
```

Sets do not guarantee a particular element order.

### Empty Sets

An empty set must be created using `set()`.

```python
vlans = set()
```

The following creates an empty dictionary, not an empty set:

```python
vlans = {}
```

### Creating Sets from Lists

The `set()` function can convert a list into a set.

```python
vlans = [10, 20, 10, 30, 20]

unique_vlans = set(vlans)

print(len(unique_vlans))
```

Output:

```text
3
```

If a sorted list of unique values is required, combine `set()` and `sorted()`.

```python
unique_vlans = sorted(set(vlans))

print(unique_vlans)
```

Output:

```text
[10, 20, 30]
```

Converting a list to a set removes duplicates but does not preserve the original list order.

---

## Adding and Removing Set Elements

### add()

The `add()` method adds an element to a set.

```python
vlans = {10, 20}

vlans.add(30)
```

Adding an element that already exists has no effect.

```python
vlans.add(20)

print(sorted(vlans))
```

Output:

```text
[10, 20, 30]
```

### update()

The `update()` method adds multiple elements from an iterable.

```python
vlans = {10, 20}

vlans.update([20, 30, 40])

print(sorted(vlans))
```

Output:

```text
[10, 20, 30, 40]
```

### remove() and discard()

Both methods remove a specified element from a set.

```python
vlans = {10, 20, 30}

vlans.remove(20)
vlans.discard(30)

print(sorted(vlans))
```

Output:

```text
[10]
```

The difference is their behavior when the element does not exist.

| Method | Element Is Absent |
|---|---|
| `remove()` | Raises a `KeyError` |
| `discard()` | Does nothing |

These methods modify the original set.

---

## Set Membership

The `in` and `not in` operators perform membership tests.

```python
allowed_vlans = {10, 20, 30}

print(20 in allowed_vlans)
print(40 not in allowed_vlans)
```

Output:

```text
True
True
```

Sets are particularly efficient for membership testing.

However, for small collections, lists are also sufficient.

---

## Set Operations

One of the most useful features of sets is the ability to compare collections using mathematical set operations.

Consider two sets of VLAN IDs:

```python
expected = {10, 20, 30}
actual = {20, 30, 40}
```

```text
          Expected       Actual

        +---------+---------+---------+
        |         |         |         |
        |   10    |  20, 30 |   40    |
        |         |         |         |
        +---------+---------+---------+
```

### Union

The **union** contains all elements present in either set.

Use the `|` operator or the `union()` method.

```python
print(sorted(expected | actual))
```

Output:

```text
[10, 20, 30, 40]
```

Equivalent:

```python
expected.union(actual)
```

### Intersection

The **intersection** contains only elements present in both sets.

Use the `&` operator or the `intersection()` method.

```python
print(sorted(expected & actual))
```

Output:

```text
[20, 30]
```

Equivalent:

```python
expected.intersection(actual)
```

### Difference

The **difference** contains elements present in the first set but absent from the second set.

Use the `-` operator or the `difference()` method.

```python
print(sorted(expected - actual))
```

Output:

```text
[10]
```

Equivalent:

```python
expected.difference(actual)
```

This operation is directional.

Reversing the operands produces a different result.

```python
print(sorted(actual - expected))
```

Output:

```text
[40]
```

### Symmetric Difference

The **symmetric difference** contains elements present in either set, but not both.

Use the `^` operator or the `symmetric_difference()` method.

```python
print(sorted(expected ^ actual))
```

Output:

```text
[10, 40]
```

### Set Operation Summary

| Operation | Operator | Result |
|---|---|---|
| Union | `A \| B` | Elements in either set |
| Intersection | `A & B` | Elements in both sets |
| Difference | `A - B` | Elements in A but not B |
| Symmetric difference | `A ^ B` | Elements in either set but not both |

These operations return new sets without modifying the original sets.

The examples above use `sorted()` only to ensure predictable display order.

### Subset Testing

The `issubset()` method determines whether every element of one set exists in another set.

For example, determine whether all required VLANs are present:

```python
required = {10, 20}
configured = {10, 20, 30}

print(required.issubset(configured))
```

Output:

```text
True
```

The `<=` operator performs the equivalent subset test when both operands are sets.

```python
print(required <= configured)
```

Output:

```text
True
```

---

## Example: VLAN Verification

Consider the following lists representing the expected and actual VLAN configurations of a switch:

```python
expected_vlans = [10, 20, 30, 40]
actual_vlans = [10, 20, 40, 50]
```

Convert the lists into sets:

```python
expected = set(expected_vlans)
actual = set(actual_vlans)
```

Identify missing and unexpected VLANs:

```python
missing = expected - actual
unexpected = actual - expected

print("Missing VLANs:", sorted(missing))
print("Unexpected VLANs:", sorted(unexpected))
```

Output:

```text
Missing VLANs: [30]
Unexpected VLANs: [50]
```

Determine whether all expected VLANs are configured:

```python
print(expected.issubset(actual))
```

Output:

```text
False
```

Set operations can be used for similar verification tasks involving:

- Configured and expected VLANs.
- Advertised and received network prefixes.
- Discovered and expected neighbors.
- Configured and expected interface names.

---

## Collection Type Comparison

The following table summarizes the four collection types introduced so far.

| Characteristic | List | Tuple | Dictionary | Set |
|---|---|---|---|---|
| Type | `list` | `tuple` | `dict` | `set` |
| Example | `[1, 2]` | `(1, 2)` | `{"a": 1}` | `{1, 2}` |
| Ordered | Yes | Yes | Yes (Python 3.7+) | No |
| Mutable | Yes | No | Yes | Yes |
| Duplicate elements | Yes | Yes | Unique keys | No |
| Positional indexing | Yes | Yes | No | No |
| Membership testing | Elements | Elements | Keys | Elements |

For network automation, lists and dictionaries are particularly important because they are used extensively to represent structured data.

Sets and tuples are useful in specific situations but are encountered less frequently.

---

## Practice Exercises

### Exercise 1: Dictionary Access and Modification

Given the following dictionary:

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1"
}
```

Perform the following tasks:

1. Display the hostname.
2. Change the management IP address to `192.168.1.2`.
3. Add a key named `port` with a value of `443`.
4. Retrieve the value of `serial_number`, returning `"UNKNOWN"` if the key is absent.

<details>
<summary>Show Solution</summary>

```python
print(device["hostname"])

device["address"] = "192.168.1.2"
device["port"] = 443

print(device.get("serial_number", "UNKNOWN"))
```

</details>

### Exercise 2: Dictionary Membership

Determine the output of the following script:

```python
device = {
    "hostname": "R1",
    "port": 443
}

print("hostname" in device)
print("R1" in device)
print("R1" in device.values())
print(device.get("address"))
```

<details>
<summary>Show Solution</summary>

```text
True
False
True
None
```

Dictionary membership tests for keys by default.

</details>

### Exercise 3: Generate Interface Configurations

Given the following dictionary:

```python
interfaces = {
    "Loopback0": "1.1.1.1",
    "Loopback1": "2.2.2.2",
    "Loopback2": "3.3.3.3"
}
```

Generate the following configuration:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
interface Loopback1
 ip address 2.2.2.2 255.255.255.255
interface Loopback2
 ip address 3.3.3.3 255.255.255.255
```

<details>
<summary>Show Solution</summary>

```python
for interface, address in interfaces.items():
    print(f"interface {interface}")
    print(f" ip address {address} 255.255.255.255")
```

</details>

### Exercise 4: Remove Duplicate VLAN IDs

Given the following list:

```python
vlans = [30, 10, 20, 10, 30, 40]
```

Create a sorted list containing only unique VLAN IDs.

Expected output:

```text
[10, 20, 30, 40]
```

<details>
<summary>Show Solution</summary>

```python
unique_vlans = sorted(set(vlans))

print(unique_vlans)
```

</details>

### Exercise 5: Compare BGP Prefixes

Given the following sets:

```python
expected = {
    "10.1.1.0/24",
    "10.1.2.0/24",
    "10.1.3.0/24"
}

received = {
    "10.1.1.0/24",
    "10.1.3.0/24",
    "10.1.4.0/24"
}
```

Identify:

1. Expected prefixes that were not received.
2. Received prefixes that were not expected.
3. Expected prefixes that were received.

<details>
<summary>Show Solution</summary>

```python
print(sorted(expected - received))
print(sorted(received - expected))
print(sorted(expected & received))
```

Output:

```text
['10.1.2.0/24']
['10.1.4.0/24']
['10.1.1.0/24', '10.1.3.0/24']
```

</details>

---

## Key Concepts

- Dictionaries are mutable mappings of unique keys to values.
- Dictionary keys must be hashable.
- Dictionary values are accessed using keys rather than positional indexes.
- Accessing a nonexistent dictionary key using square brackets raises a `KeyError`.
- The `get()` method returns a default value instead of raising a `KeyError`.
- Dictionary membership tests for keys by default.
- The `keys()`, `values()`, and `items()` methods return dictionary views.
- The `items()` method is particularly useful for iterating over key-value pairs.
- JSON objects are decoded into Python dictionaries.
- Sets are unordered, mutable collections of unique elements.
- `{}` creates an empty dictionary, whereas `set()` creates an empty set.
- Converting a list to a set removes duplicate elements.
- Set operations include union, intersection, difference, and symmetric difference.
- Sets are useful for comparing expected and actual network information.

---

## References

- [Python Tutorial: Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Python Standard Library: Mapping Types - dict](https://docs.python.org/3/library/stdtypes.html#mapping-types-dict)
- [Python Standard Library: Set Types](https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset)