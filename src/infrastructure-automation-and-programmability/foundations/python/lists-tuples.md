# Lists and Tuples

Python provides several data types for storing collections of values.

Two commonly used collection types are:

- **List (`list`):** An ordered, mutable collection.
- **Tuple (`tuple`):** An ordered, immutable sequence.

Both support indexing, slicing, iteration, and duplicate elements.

Lists are particularly important for network automation because collections of devices, interfaces, routes, and API results are frequently represented as lists.

---

## Creating Lists

A list is created by enclosing comma-separated elements in square brackets.

```python
devices = ["R1", "R2", "R3"]

print(devices)
```

Output:

```text
['R1', 'R2', 'R3']
```

Lists can contain elements of different data types.

```python
device = ["R1", "192.168.1.1", 443, True]
```

However, lists frequently contain elements of the same type.

Lists also allow duplicate elements.

```python
devices = ["R1", "R2", "R1"]
```

### Empty Lists

An empty list can be created using either of the following methods:

```python
devices = []
```

```python
devices = list()
```

Empty lists are useful when collecting information throughout a script.

For example, a script might begin with an empty list and add the hostname of each unreachable device.

---

## List Indexing

Like strings, lists use zero-based indexing.

```python
devices = ["R1", "R2", "R3", "R4"]
```

```text
Element:       R1    R2    R3    R4
             +-----+-----+-----+-----+
             | R1  | R2  | R3  | R4  |
             +-----+-----+-----+-----+
Index:          0     1     2     3
Negative:      -4    -3    -2    -1
```

Access individual elements:

```python
print(devices[0])
print(devices[2])
print(devices[-1])
```

Output:

```text
R1
R3
R4
```

Attempting to access a nonexistent index results in an `IndexError`.

---

## List Slicing

Lists support slicing using the same syntax as strings.

```python
list[start:stop:step]
```

The start index is inclusive, and the stop index is exclusive.

```python
devices = ["R1", "R2", "R3", "R4"]

print(devices[:2])
print(devices[1:3])
print(devices[2:])
print(devices[-2:])
```

Output:

```text
['R1', 'R2']
['R2', 'R3']
['R3', 'R4']
['R3', 'R4']
```

Indexing returns an individual element, whereas slicing returns a list.

```python
print(devices[0])
print(devices[:1])
```

Output:

```text
R1
['R1']
```

---

## List Length and Membership

The `len()` function returns the number of elements in a list.

```python
devices = ["R1", "R2", "R3"]

print(len(devices))
```

Output:

```text
3
```

The `in` and `not in` operators perform membership tests.

```python
print("R2" in devices)
print("R4" not in devices)
```

Output:

```text
True
True
```

List membership tests for complete elements, not substrings within elements.

```python
print("R" in devices)
```

Output:

```text
False
```

An empty list is falsy, whereas a nonempty list is truthy.

```python
print(bool([]))
print(bool(["R1"]))
```

Output:

```text
False
True
```

---

## List Mutability

Unlike strings, lists are **mutable**.

Individual elements can be modified after the list has been created.

```python
devices = ["R1", "R2", "R3"]

devices[1] = "R4"

print(devices)
```

Output:

```text
['R1', 'R4', 'R3']
```

The existing list object is modified.

Lists can also grow or shrink as elements are added or removed.

---

## Adding Elements

Python provides three commonly used methods for adding elements to a list.

| Method | Description |
|---|---|
| `append()` | Add one element to the end |
| `extend()` | Add all elements from an iterable |
| `insert()` | Insert an element at a specified index |

### append()

The `append()` method adds a single element to the end of a list.

```python
devices = ["R1", "R2"]

devices.append("R3")

print(devices)
```

Output:

```text
['R1', 'R2', 'R3']
```

This is particularly useful when collecting results throughout a script.

For example:

```python
unreachable_devices = []

unreachable_devices.append("R2")
unreachable_devices.append("R4")

print(unreachable_devices)
```

Output:

```text
['R2', 'R4']
```

### extend()

The `extend()` method adds each element from an iterable to the end of a list.

```python
devices = ["R1", "R2"]

devices.extend(["R3", "R4"])

print(devices)
```

Output:

```text
['R1', 'R2', 'R3', 'R4']
```

### append() vs. extend()

The distinction between `append()` and `extend()` is important.

```python
devices = ["R1", "R2"]

devices.append(["R3", "R4"])

print(devices)
```

Output:

```text
['R1', 'R2', ['R3', 'R4']]
```

The entire list is added as a single element.

In contrast:

```python
devices = ["R1", "R2"]

devices.extend(["R3", "R4"])

print(devices)
```

Output:

```text
['R1', 'R2', 'R3', 'R4']
```

Each element is added individually.

### insert()

The `insert()` method inserts an element at a specified index.

```python
devices = ["R1", "R3"]

devices.insert(1, "R2")

print(devices)
```

Output:

```text
['R1', 'R2', 'R3']
```

Existing elements are shifted to accommodate the inserted element.

---

## Removing Elements

Python provides several mechanisms for removing elements from a list.

| Operation | Description |
|---|---|
| `remove()` | Remove the first occurrence of a specified value |
| `pop()` | Remove and return an element at a specified index |
| `del` | Delete an element or slice |
| `clear()` | Remove all elements |

### remove()

The `remove()` method removes the first occurrence of a specified value.

```python
devices = ["R1", "R2", "R3"]

devices.remove("R2")

print(devices)
```

Output:

```text
['R1', 'R3']
```

If the value is absent, `remove()` raises a `ValueError`.

If duplicate values exist, only the first occurrence is removed.

### pop()

The `pop()` method removes and returns an element at a specified index.

```python
devices = ["R1", "R2", "R3"]

removed_device = devices.pop(1)

print(removed_device)
print(devices)
```

Output:

```text
R2
['R1', 'R3']
```

If no index is specified, `pop()` removes and returns the last element.

```python
devices = ["R1", "R2", "R3"]

print(devices.pop())
print(devices)
```

Output:

```text
R3
['R1', 'R2']
```

Attempting to pop an element from an empty list results in an `IndexError`.

### del

The `del` statement can delete an element by index.

```python
devices = ["R1", "R2", "R3"]

del devices[1]

print(devices)
```

Output:

```text
['R1', 'R3']
```

Unlike `pop()`, `del` does not return the removed element.

### clear()

The `clear()` method removes all elements.

```python
devices = ["R1", "R2", "R3"]

devices.clear()

print(devices)
```

Output:

```text
[]
```

---

## Searching Lists

The `index()` method returns the index of the first occurrence of a specified value.

```python
devices = ["R1", "R2", "R3"]

print(devices.index("R2"))
```

Output:

```text
1
```

If the value is absent, `index()` raises a `ValueError`.

The `count()` method counts occurrences of a specified value.

```python
statuses = ["up", "down", "up", "down"]

print(statuses.count("down"))
```

Output:

```text
2
```

If only the presence or absence of a value is required, use the `in` operator.

---

## Combining Lists

The `+` operator concatenates lists.

```python
routers = ["R1", "R2"]
switches = ["SW1", "SW2"]

devices = routers + switches

print(devices)
```

Output:

```text
['R1', 'R2', 'SW1', 'SW2']
```

The original lists are not modified.

The `*` operator repeats the elements of a list.

```python
print(["down"] * 3)
```

Output:

```text
['down', 'down', 'down']
```

---

## Sorting and Reversing Lists

### sort()

The `sort()` method sorts a list in place.

```python
vlans = [300, 100, 200]

vlans.sort()

print(vlans)
```

Output:

```text
[100, 200, 300]
```

To sort in descending order:

```python
vlans.sort(reverse=True)

print(vlans)
```

Output:

```text
[300, 200, 100]
```

Strings can also be sorted.

```python
devices = ["R3", "R1", "R2"]

devices.sort()

print(devices)
```

Output:

```text
['R1', 'R2', 'R3']
```

Note that strings are sorted lexicographically, not according to any numeric values contained within them.

For example, `R10` sorts before `R2`.

### sorted()

The built-in `sorted()` function returns a new sorted list without modifying the original collection.

```python
vlans = [300, 100, 200]

sorted_vlans = sorted(vlans)

print(vlans)
print(sorted_vlans)
```

Output:

```text
[300, 100, 200]
[100, 200, 300]
```

| Operation | Modifies Original List? | Return Value |
|---|---|---|
| `list.sort()` | Yes | `None` |
| `sorted(list)` | No | New sorted list |

### reverse()

The `reverse()` method reverses the current order of the elements in a list.

```python
devices = ["R1", "R2", "R3"]

devices.reverse()

print(devices)
```

Output:

```text
['R3', 'R2', 'R1']
```

Unlike `sort(reverse=True)`, `reverse()` does not sort the elements.

---

## In-Place List Methods

Many list methods modify the original list and return `None`.

These include:

- `append()`
- `extend()`
- `insert()`
- `remove()`
- `clear()`
- `sort()`
- `reverse()`

For example, the following is incorrect:

```python
devices = ["R1", "R2"]

devices = devices.append("R3")

print(devices)
```

Output:

```text
None
```

The `append()` method modifies the original list but returns `None`.

Assigning its return value to `devices` causes the variable to reference `None`.

Correct:

```python
devices = ["R1", "R2"]

devices.append("R3")

print(devices)
```

Output:

```text
['R1', 'R2', 'R3']
```

This differs from string transformation methods, which return a resulting string because strings are immutable.

---

## List Assignment and Copying

Assigning a list to another variable does not create an independent list.

```python
devices1 = ["R1", "R2"]

devices2 = devices1
```

Both variables reference the same list object.

```text
devices1 ----+
             |
             v
       ["R1", "R2"]
             ^
             |
devices2 ----+
```

Modifying the list through either variable affects the object referenced by both variables.

```python
devices2.append("R3")

print(devices1)
print(devices2)
```

Output:

```text
['R1', 'R2', 'R3']
['R1', 'R2', 'R3']
```

### copy()

To create a separate list, use the `copy()` method.

```python
devices1 = ["R1", "R2"]

devices2 = devices1.copy()

devices2.append("R3")

print(devices1)
print(devices2)
```

Output:

```text
['R1', 'R2']
['R1', 'R2', 'R3']
```

The variables now reference separate list objects.

```text
devices1 ----> ["R1", "R2"]

devices2 ----> ["R1", "R2", "R3"]
```

Other common methods of copying a list include:

```python
devices2 = devices1[:]
```

```python
devices2 = list(devices1)
```

These methods create **shallow copies**.

The outer list is copied, but its elements still reference the original element objects.

This distinction becomes important when working with lists containing other mutable objects, such as dictionaries or nested lists.

Nested data structures are covered in a subsequent page.

---

## Iterating over Lists

A `for` loop can process each element in a list.

```python
devices = ["R1", "R2", "R3"]

for device in devices:
    print(f"Connecting to {device}")
```

Output:

```text
Connecting to R1
Connecting to R2
Connecting to R3
```

Lists and loops are frequently used together in network automation.

For example, a script might iterate over a list of device IP addresses and perform an operation on each device.

The `for` loop syntax is covered in detail in [For Loops and While Loops](loops.md).

### Collecting Results

A common automation pattern is to create an empty list and append selected values to it.

```python
vlans = [10, 100, 200, 300]

selected_vlans = []

for vlan in vlans:
    if vlan >= 100:
        selected_vlans.append(vlan)

print(selected_vlans)
```

Output:

```text
[100, 200, 300]
```

This pattern is useful when filtering information retrieved from network devices or controllers.

---

## Useful Built-In Functions

Several built-in Python functions are useful when working with lists.

| Function | Description |
|---|---|
| `len()` | Return the number of elements |
| `min()` | Return the smallest element |
| `max()` | Return the largest element |
| `sum()` | Return the sum of numeric elements |
| `sorted()` | Return a new sorted list |

For example:

```python
latencies = [10, 15, 20]

print(len(latencies))
print(min(latencies))
print(max(latencies))
print(sum(latencies))
```

Output:

```text
3
10
20
45
```

Calculate the average latency:

```python
average = sum(latencies) / len(latencies)

print(average)
```

Output:

```text
15.0
```

The list must not be empty when calculating an average using this expression.

---

## Tuples

A **tuple** is an ordered, immutable sequence of elements.

Tuples are commonly created using parentheses.

```python
device = ("R1", "192.168.1.1")

print(device)
```

Output:

```text
('R1', '192.168.1.1')
```

Like lists, tuples:

- Maintain element order.
- Support duplicate elements.
- Support indexing and slicing.
- Can contain elements of different data types.
- Can be iterated over.

However, tuple elements cannot be added, removed, or replaced after the tuple has been created.

### Creating Tuples

```python
ports = (22, 80, 443)
```

An empty tuple:

```python
ports = ()
```

A tuple containing only one element requires a trailing comma.

```python
ports = (443,)
```

Without the comma, Python interprets the parentheses as grouping an expression.

```python
print(type((443)))
print(type((443,)))
```

Output:

```text
<class 'int'>
<class 'tuple'>
```

Strictly speaking, the comma is what creates a nonempty tuple.

Parentheses are not always required.

```python
device = "R1", "192.168.1.1"
```

However, explicit parentheses can improve readability.

### Accessing Tuple Elements

Tuples support the same indexing and slicing syntax as lists.

```python
ports = (22, 80, 443)

print(ports[0])
print(ports[-1])
print(ports[:2])
```

Output:

```text
22
443
(22, 80)
```

### Tuple Immutability

Attempting to replace a tuple element results in a `TypeError`.

```python
ports = (22, 80, 443)

ports[0] = 23
```

Tuples do not provide list modification methods such as `append()`, `remove()`, or `sort()`.

They do provide `count()` and `index()`.

Note that tuple immutability does not prevent a mutable object contained within a tuple from being modified.

---

## Packing and Unpacking

**Packing** combines multiple values into a collection.

```python
device = ("R1", "192.168.1.1", 443)
```

**Unpacking** assigns individual collection elements to separate variables.

```python
hostname, address, port = device

print(hostname)
print(address)
print(port)
```

Output:

```text
R1
192.168.1.1
443
```

Unpacking also works with lists.

```python
device = ["R1", "192.168.1.1"]

hostname, address = device

print(hostname)
print(address)
```

Output:

```text
R1
192.168.1.1
```

Ordinary unpacking requires the number of variables to match the number of elements.

For example:

```python
hostname, address = ["R1", "192.168.1.1", 443]
```

This results in a `ValueError` because there are too many values to unpack.

### Unpacking CLI Output

Unpacking is particularly useful when processing text with a known structure.

```python
line = "R1 192.168.1.1 up"

hostname, address, status = line.split()

print(f"{hostname} ({address}): {status}")
```

Output:

```text
R1 (192.168.1.1): up
```

The `split()` method returns a list containing three strings, which are unpacked into three variables.

### Unpacking in Loops

Collections containing tuples can be processed using unpacking within a loop.

```python
devices = [
    ("R1", "192.168.1.1"),
    ("R2", "192.168.1.2"),
    ("R3", "192.168.1.3")
]

for hostname, address in devices:
    print(f"Connecting to {hostname} at {address}")
```

Output:

```text
Connecting to R1 at 192.168.1.1
Connecting to R2 at 192.168.1.2
Connecting to R3 at 192.168.1.3
```

This pattern is commonly encountered when processing collections of related values.

---

## Converting Between Lists and Tuples

The `list()` and `tuple()` functions convert compatible iterables into lists and tuples, respectively.

Convert a tuple to a list:

```python
ports = (22, 80, 443)

ports = list(ports)

print(ports)
```

Output:

```text
[22, 80, 443]
```

Convert a list to a tuple:

```python
devices = ["R1", "R2", "R3"]

devices = tuple(devices)

print(devices)
```

Output:

```text
('R1', 'R2', 'R3')
```

Converting a string to a list creates a list of individual characters.

```python
print(list("R1"))
```

Output:

```text
['R', '1']
```

To divide a string into fields using a separator, use the `split()` method instead.

---

## Lists vs. Tuples

| Characteristic | List | Tuple |
|---|---|---|
| Data type | `list` | `tuple` |
| Common syntax | `[1, 2, 3]` | `(1, 2, 3)` |
| Ordered | Yes | Yes |
| Mutable | Yes | No |
| Allows duplicates | Yes | Yes |
| Supports indexing | Yes | Yes |
| Supports slicing | Yes | Yes |
| Supports iteration | Yes | Yes |
| Supports unpacking | Yes | Yes |

Use lists when the collection might need to change.

Use tuples when representing a fixed sequence of values that should not need to change.

For network automation, lists are generally encountered more frequently than tuples.

---

## Lists in Network Automation

Lists are particularly important when processing structured data.

For example, consider the following JSON document:

```json
{
    "devices": ["R1", "R2", "R3"]
}
```

When decoded into Python using the `json` module, the JSON array becomes a Python list.

A more realistic API response might contain an array of objects:

```json
{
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
}
```

After decoding, the interface collection becomes a Python list containing dictionaries.

Lists of dictionaries are one of the most common data structures encountered in network automation.

Dictionaries, nested data structures, and JSON processing are covered in subsequent pages.

---

## List Method Reference

The following methods are sufficient for most basic network automation tasks.

| Method | Purpose | Return Value |
|---|---|---|
| `append(value)` | Add one element | `None` |
| `extend(iterable)` | Add multiple elements | `None` |
| `insert(index, value)` | Insert an element | `None` |
| `remove(value)` | Remove the first matching element | `None` |
| `pop(index)` | Remove and return an element | Removed element |
| `clear()` | Remove all elements | `None` |
| `index(value)` | Find the first matching element | Index |
| `count(value)` | Count matching elements | Integer |
| `sort()` | Sort the list in place | `None` |
| `reverse()` | Reverse the list in place | `None` |
| `copy()` | Create a shallow copy | List |

For CCIE EI, prioritize the following methods:

- `append()`
- `extend()`
- `remove()`
- `pop()`
- `sort()`
- `copy()`

If the arguments of a method are unclear, use Python's built-in documentation.

```python
help(list.append)
help(list.sort)
```

Display the available list methods:

```python
dir(list)
```

---

## Practice Exercises

### Exercise 1: List Indexing and Slicing

Given the following list:

```python
devices = ["R1", "R2", "R3", "R4", "R5"]
```

Display:

1. The first device.
2. The last device.
3. The first three devices.
4. The last two devices.

<details>
<summary>Show Solution</summary>

```python
print(devices[0])
print(devices[-1])
print(devices[:3])
print(devices[-2:])
```

Output:

```text
R1
R5
['R1', 'R2', 'R3']
['R4', 'R5']
```

</details>

### Exercise 2: Adding and Removing Elements

Given the following list:

```python
devices = ["R1", "R2"]
```

Perform the following tasks:

1. Append `R3`.
2. Add `R4` and `R5` using a single method call.
3. Remove `R2`.
4. Remove and return the final element.

<details>
<summary>Show Solution</summary>

```python
devices.append("R3")
devices.extend(["R4", "R5"])
devices.remove("R2")

removed_device = devices.pop()

print(devices)
print(removed_device)
```

Output:

```text
['R1', 'R3', 'R4']
R5
```

</details>

### Exercise 3: append() vs. extend()

Determine the output of the following script:

```python
a = ["R1", "R2"]
b = ["R1", "R2"]

a.append(["R3", "R4"])
b.extend(["R3", "R4"])

print(len(a))
print(len(b))
```

<details>
<summary>Show Solution</summary>

```text
3
4
```

The `append()` method adds a single element containing a list.

The `extend()` method adds each element individually.

</details>

### Exercise 4: List Copying

Determine the output of the following script:

```python
a = ["R1", "R2"]
b = a
c = a.copy()

b.append("R3")
c.append("R4")

print(a)
print(b)
print(c)
```

<details>
<summary>Show Solution</summary>

```text
['R1', 'R2', 'R3']
['R1', 'R2', 'R3']
['R1', 'R2', 'R4']
```

The variables `a` and `b` reference the same list.

The variable `c` references a separate list created using `copy()`.

</details>

### Exercise 5: Sort VLAN IDs

Given the following list:

```python
vlans = [300, 10, 200, 100]
```

Create a sorted list without modifying the original list.

<details>
<summary>Show Solution</summary>

```python
sorted_vlans = sorted(vlans)

print(vlans)
print(sorted_vlans)
```

Output:

```text
[300, 10, 200, 100]
[10, 100, 200, 300]
```

</details>

### Exercise 6: Tuple Unpacking

Given the following tuple:

```python
device = ("R1", "192.168.1.1", 443)
```

Unpack the tuple into three variables and generate the following output:

```text
Connecting to R1 at 192.168.1.1:443
```

<details>
<summary>Show Solution</summary>

```python
hostname, address, port = device

print(f"Connecting to {hostname} at {address}:{port}")
```

</details>

### Exercise 7: Collect Unreachable Devices

Given the following simplified CLI output:

```python
output = """R1 up
R2 down
R3 up
R4 down"""
```

Create a list containing only the hostnames of devices whose status is `down`.

Expected output:

```text
['R2', 'R4']
```

<details>
<summary>Show Solution</summary>

```python
unreachable_devices = []

for line in output.splitlines():
    hostname, status = line.split()

    if status == "down":
        unreachable_devices.append(hostname)

print(unreachable_devices)
```

This example combines string methods, unpacking, iteration, conditional execution, and list manipulation.

</details>

---

## Key Concepts

- Lists are ordered, mutable collections.
- Tuples are ordered, immutable sequences.
- Both support indexing, slicing, membership tests, and iteration.
- `append()` adds a single element, whereas `extend()` adds elements individually.
- `remove()` removes an element by value.
- `pop()` removes and returns an element by index.
- Most in-place list modification methods return `None`.
- `sort()` modifies the original list, whereas `sorted()` returns a new list.
- Assigning a list to another variable does not copy the list.
- The `copy()` method creates a shallow copy.
- A single-element tuple requires a trailing comma.
- Unpacking assigns individual collection elements to separate variables.
- JSON arrays are decoded into Python lists.

---

## References

- [Python Tutorial: Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Python Standard Library: Sequence Types](https://docs.python.org/3/library/stdtypes.html#sequence-types-list-tuple-range)
- [Python Standard Library: Built-in Functions](https://docs.python.org/3/library/functions.html)