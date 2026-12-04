# List and Dictionary Comprehensions

A **comprehension** is a concise way to create a new collection by iterating over an iterable.

Comprehensions are particularly useful for extracting, filtering, and transforming structured data, such as API responses.

They are not strictly necessary: conventional `for` loops can accomplish the same tasks.

However, it is useful to understand comprehensions because they are commonly encountered in Python automation scripts.

---

## List Comprehensions

A **list comprehension** creates a new list.

Syntax:

```python
[expression for variable in iterable]
```

Consider the following list:

```python
devices = ["r1", "r2", "r3"]
```

Using a conventional loop:

```python
hostnames = []

for device in devices:
    hostnames.append(device.upper())
```

Using a list comprehension:

```python
hostnames = [device.upper() for device in devices]
```

Both approaches produce the same list:

```text
['R1', 'R2', 'R3']
```

The expression before the `for` clause determines the value added to the new list.

### Filtering Elements

An optional `if` condition can be used to filter elements.

Syntax:

```python
[expression for variable in iterable if condition]
```

For example:

```python
interfaces = [
    {"name": "GigabitEthernet1", "status": "up"},
    {"name": "GigabitEthernet2", "status": "down"},
    {"name": "Loopback0", "status": "up"}
]
```

Using a conventional loop:

```python
up_interfaces = []

for interface in interfaces:
    if interface["status"] == "up":
        up_interfaces.append(interface["name"])
```

Using a list comprehension:

```python
up_interfaces = [
    interface["name"]
    for interface in interfaces
    if interface["status"] == "up"
]
```

Both approaches produce the following list:

```text
['GigabitEthernet1', 'Loopback0']
```

Comprehensions can span multiple lines to improve readability.

---

## Dictionary Comprehensions

A **dictionary comprehension** creates a new dictionary.

Syntax:

```python
{key_expression: value_expression for variable in iterable}
```

Consider the following device inventory:

```python
devices = [
    {"hostname": "R1", "address": "192.168.1.1"},
    {"hostname": "R2", "address": "192.168.1.2"}
]
```

Using a conventional loop:

```python
addresses = {}

for device in devices:
    addresses[device["hostname"]] = device["address"]
```

Using a dictionary comprehension:

```python
addresses = {
    device["hostname"]: device["address"]
    for device in devices
}
```

Both approaches produce the following dictionary:

```text
{'R1': '192.168.1.1', 'R2': '192.168.1.2'}
```

Like list comprehensions, dictionary comprehensions can include an optional filtering condition.

```python
{key_expression: value_expression for variable in iterable if condition}
```

If multiple iterations produce the same key, the last associated value is retained.

---

## Set Comprehensions

A **set comprehension** creates a new set.

Syntax:

```python
{expression for variable in iterable}
```

For example:

```python
interfaces = [
    {"name": "GigabitEthernet1", "vlan": 100},
    {"name": "GigabitEthernet2", "vlan": 200},
    {"name": "GigabitEthernet3", "vlan": 100}
]

vlans = {interface["vlan"] for interface in interfaces}

print(sorted(vlans))
```

Output:

```text
[100, 200]
```

Because sets contain only unique elements, duplicate VLAN IDs are eliminated.

---

## Filtering vs. Conditional Expressions

An `if` condition after the `for` clause filters elements.

```python
statuses = ["up", "down", "up"]

results = [status for status in statuses if status == "up"]

print(results)
```

Output:

```text
['up', 'up']
```

An `if-else` expression before the `for` clause determines the value produced for each element.

```python
results = [
    "Operational" if status == "up" else "Failed"
    for status in statuses
]

print(results)
```

Output:

```text
['Operational', 'Failed', 'Operational']
```

Unlike filtering, a conditional expression does not exclude elements.

---

## Syntax Summary

| Type | Syntax |
|---|---|
| List | `[expression for x in iterable]` |
| Filtered list | `[expression for x in iterable if condition]` |
| Dictionary | `{key: value for x in iterable}` |
| Filtered dictionary | `{key: value for x in iterable if condition}` |
| Set | `{expression for x in iterable}` |

---

## Practice Exercise

### Exercise 1: Process an API Response

Given the following simplified API response:

```python
response = {
    "data": [
        {
            "hostname": "R1",
            "system-ip": "1.1.1.1",
            "site-id": 100,
            "reachable": True
        },
        {
            "hostname": "R2",
            "system-ip": "2.2.2.2",
            "site-id": 100,
            "reachable": False
        },
        {
            "hostname": "R3",
            "system-ip": "3.3.3.3",
            "site-id": 200,
            "reachable": True
        }
    ]
}
```

Perform the following tasks using comprehensions:

1. Create a list containing all device hostnames.
2. Create a list containing only the hostnames of unreachable devices.
3. Create a dictionary mapping reachable device hostnames to their system IP addresses.
4. Create a sorted list containing all unique site IDs.

Expected output:

```text
['R1', 'R2', 'R3']
['R2']
{'R1': '1.1.1.1', 'R3': '3.3.3.3'}
[100, 200]
```

<details>
<summary>Show Solution</summary>

```python
devices = response["data"]

hostnames = [
    device["hostname"]
    for device in devices
]

unreachable = [
    device["hostname"]
    for device in devices
    if not device["reachable"]
]

system_ips = {
    device["hostname"]: device["system-ip"]
    for device in devices
    if device["reachable"]
}

site_ids = sorted({
    device["site-id"]
    for device in devices
})

print(hostnames)
print(unreachable)
print(system_ips)
print(site_ids)
```

</details>

---

## Key Concepts

- Comprehensions provide a concise alternative to loops that construct collections.
- List comprehensions use square brackets (`[]`).
- Dictionary comprehensions use curly braces (`{}`) and key-value expressions.
- Set comprehensions use curly braces (`{}`) without key-value expressions.
- An `if` condition after the `for` clause filters elements.
- An `if-else` expression before the `for` clause conditionally transforms elements.
- Conventional loops can be used instead of comprehensions.

For CCIE EI, understanding basic comprehensions is sufficient. Use conventional loops whenever they are easier to write, understand, or troubleshoot.

---

## References

- [Python Tutorial: List Comprehensions](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions)
- [Python Tutorial: Dictionaries](https://docs.python.org/3/tutorial/datastructures.html#dictionaries)
- [Python Tutorial: Sets](https://docs.python.org/3/tutorial/datastructures.html#sets)