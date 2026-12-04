# For Loops and While Loops

A **loop** allows a block of code to be executed repeatedly.

Python provides two types of loops:

- **for loop:** Iterates over the elements of an iterable.
- **while loop:** Repeatedly executes a block of code while a condition is truthy.

Loops are essential in network automation because scripts frequently perform the same operation on multiple devices, interfaces, routes, or API results.

---

## for Loops

A `for` loop iterates over the elements of an iterable, assigning each element to a variable.

Syntax:

```python
for variable in iterable:
    statements
```

For example:

```python
devices = ["R1", "R2", "R3"]

for device in devices:
    print(device)
```

Output:

```text
R1
R2
R3
```

During each iteration, the variable `device` references the next element in the list.

The indented block is executed once for each element.

If the iterable is empty, the loop body is not executed.

### Iterables

An **iterable** is an object whose elements can be accessed sequentially through iteration.

Common iterable types include:

- Strings
- Lists
- Tuples
- Dictionaries
- Sets
- Range objects

For example, iterating over a string processes its individual characters.

```python
for character in "R123":
    print(character)
```

Output:

```text
R
1
2
3
```

---

## Iterating over Dictionaries

As introduced in [Dictionaries and Sets](dictionaries-sets.md), dictionaries can be iterated over in several ways.

```python
devices = {
    "R1": "192.168.1.1",
    "R2": "192.168.1.2"
}
```

Iterate over the keys:

```python
for hostname in devices:
    print(hostname)
```

Output:

```text
R1
R2
```

Iterate over the values:

```python
for address in devices.values():
    print(address)
```

Output:

```text
192.168.1.1
192.168.1.2
```

Iterate over both keys and values:

```python
for hostname, address in devices.items():
    print(f"{hostname}: {address}")
```

Output:

```text
R1: 192.168.1.1
R2: 192.168.1.2
```

The `items()` method is particularly useful in network automation.

---

## range()

The built-in `range()` function creates a range object representing a sequence of integers.

It is commonly used when a loop must execute a specified number of times.

The general syntax is:

```python
range(start, stop, step)
```

| Argument | Description |
|---|---|
| `start` | Starting integer (inclusive); defaults to `0` |
| `stop` | Ending boundary (exclusive) |
| `step` | Interval between integers; defaults to `1` |

### Specifying a Stop Value

If only one argument is specified, it represents the stop value.

```python
for i in range(3):
    print(i)
```

Output:

```text
0
1
2
```

The stop value is excluded.

### Specifying Start and Stop Values

```python
for i in range(1, 4):
    print(f"R{i}")
```

Output:

```text
R1
R2
R3
```

### Specifying a Step

```python
for vlan in range(10, 51, 10):
    print(vlan)
```

Output:

```text
10
20
30
40
50
```

A negative step can be used to count backward.

```python
for i in range(3, 0, -1):
    print(i)
```

Output:

```text
3
2
1
```

### Converting a Range to a List

The `range()` function does not return a list.

Use `list()` if a list of integers is required.

```python
vlans = list(range(10, 51, 10))

print(vlans)
```

Output:

```text
[10, 20, 30, 40, 50]
```

---

## Example: Generating VLAN Configurations

Loops are particularly useful for generating repetitive configuration commands.

```python
for vlan in range(100, 104):
    print(f"vlan {vlan}")
    print(f" name VLAN{vlan}")
```

Output:

```text
vlan 100
 name VLAN100
vlan 101
 name VLAN101
vlan 102
 name VLAN102
vlan 103
 name VLAN103
```

The same approach can be used to generate interface configurations, ACL entries, and other repetitive configuration commands.

---

## enumerate()

The built-in `enumerate()` function allows iteration over both the index and value of each element in an iterable.

```python
devices = ["R1", "R2", "R3"]

for index, device in enumerate(devices):
    print(index, device)
```

Output:

```text
0 R1
1 R2
2 R3
```

By default, the counter starts at `0`.

The optional `start` argument specifies a different starting value.

```python
for number, device in enumerate(devices, start=1):
    print(f"{number}. {device}")
```

Output:

```text
1. R1
2. R2
3. R3
```

When both an element and its index are required, `enumerate()` is generally preferable to manually maintaining a counter.

---

## zip()

The built-in `zip()` function allows simultaneous iteration over multiple iterables.

For example:

```python
hostnames = ["R1", "R2", "R3"]
addresses = ["192.168.1.1", "192.168.1.2", "192.168.1.3"]

for hostname, address in zip(hostnames, addresses):
    print(f"{hostname}: {address}")
```

Output:

```text
R1: 192.168.1.1
R2: 192.168.1.2
R3: 192.168.1.3
```

Each iteration produces a tuple containing one element from each iterable.

The tuple is then unpacked into separate variables.

By default, iteration stops when the shortest iterable is exhausted.

### Creating a Dictionary Using zip()

The `dict()` function can convert the key-value pairs produced by `zip()` into a dictionary.

```python
hostnames = ["R1", "R2"]
addresses = ["192.168.1.1", "192.168.1.2"]

devices = dict(zip(hostnames, addresses))

print(devices)
```

Output:

```text
{'R1': '192.168.1.1', 'R2': '192.168.1.2'}
```

---

## while Loops

A `while` loop repeatedly executes a block of code as long as its condition is truthy.

Syntax:

```python
while condition:
    statements
```

For example:

```python
attempt = 1

while attempt <= 3:
    print(f"Attempt {attempt}")
    attempt += 1
```

Output:

```text
Attempt 1
Attempt 2
Attempt 3
```

The condition is evaluated before each iteration.

If the condition is initially false, the loop body is not executed.

Unlike a `for` loop, a `while` loop does not automatically advance through an iterable.

The script must ensure that the condition eventually becomes false, or use a mechanism such as `break` to terminate the loop.

### Infinite Loops

A loop whose condition never becomes false and that is never otherwise terminated is an **infinite loop**.

```python
while True:
    print("Running")
```

Infinite loops can be useful for continuously monitoring network information, but they must be designed carefully.

An unintended infinite loop can occur if a variable used in the condition is not updated.

```python
attempt = 1

while attempt <= 3:
    print(attempt)
```

In this example, `attempt` never changes.

Press `Ctrl+C` in the terminal to interrupt an unintended infinite loop.

---

## for vs. while

| Characteristic | for | while |
|---|---|---|
| Execution | Iterates over an iterable | Repeats while a condition is truthy |
| Typical use | Process collections or repeat a fixed number of times | Retry an operation or wait for a condition |
| Example | Iterate over device inventory | Wait for a device to become reachable |

Use a `for` loop when iterating over a collection or performing a known number of iterations.

Use a `while` loop when execution depends primarily on a changing condition.

---

## break

The `break` statement immediately terminates the innermost enclosing loop.

It can be used in both `for` and `while` loops.

For example, search for a particular interface and stop once it is found.

```python
interfaces = [
    "GigabitEthernet1",
    "GigabitEthernet2",
    "Loopback0"
]

for interface in interfaces:
    if interface == "GigabitEthernet2":
        print(f"Found: {interface}")
        break

    print(f"Checking: {interface}")
```

Output:

```text
Checking: GigabitEthernet1
Found: GigabitEthernet2
```

The loop terminates without processing `Loopback0`.

---

## continue

The `continue` statement skips the remainder of the current iteration and proceeds to the next iteration.

For example, skip interfaces that are administratively disabled.

```python
interfaces = [
    {"name": "GigabitEthernet1", "enabled": True},
    {"name": "GigabitEthernet2", "enabled": False},
    {"name": "Loopback0", "enabled": True}
]

for interface in interfaces:
    if not interface["enabled"]:
        continue

    print(f"Checking {interface['name']}")
```

Output:

```text
Checking GigabitEthernet1
Checking Loopback0
```

Unlike `break`, `continue` does not terminate the entire loop.

| Statement | Behavior |
|---|---|
| `break` | Terminate the current loop |
| `continue` | Skip the remainder of the current iteration |
| `pass` | Do nothing; execution continues normally |

Be careful when using `continue` in a `while` loop. It can skip statements that are necessary to update the loop condition.

---

## else Blocks in Loops

Both `for` and `while` loops can optionally have an `else` block.

The `else` block executes when the loop finishes normally, without executing a `break`.

For example:

```python
devices = ["R1", "R2", "R3"]
target = "R4"

for device in devices:
    if device == target:
        print("Device found")
        break
else:
    print("Device not found")
```

Output:

```text
Device not found
```

If `target` were `"R2"`, the loop would execute `break` and skip the `else` block.

This syntax is useful for recognizing existing Python scripts, but it is less important than ordinary loop syntax for CCIE EI.

---

## Nested Loops

A loop can contain another loop.

As introduced in [Nested Data Structures](nested-data.md), nested loops are useful when processing multiple devices, each containing multiple interfaces.

```python
devices = {
    "R1": ["GigabitEthernet1", "Loopback0"],
    "R2": ["GigabitEthernet1", "GigabitEthernet2"]
}

for hostname, interfaces in devices.items():
    for interface in interfaces:
        print(f"{hostname}: {interface}")
```

Output:

```text
R1: GigabitEthernet1
R1: Loopback0
R2: GigabitEthernet1
R2: GigabitEthernet2
```

The inner loop executes for each iteration of the outer loop.

A `break` or `continue` statement affects only the innermost loop containing it.

---

## Collecting Results

A common network automation pattern is to create an empty collection and populate it during a loop.

For example, consider the following simplified API response:

```python
response = {
    "data": [
        {"hostname": "R1", "status": "reachable"},
        {"hostname": "R2", "status": "unreachable"},
        {"hostname": "R3", "status": "reachable"}
    ]
}
```

Create a list containing only reachable devices.

```python
reachable = []

for device in response["data"]:
    if device["status"] == "reachable":
        reachable.append(device["hostname"])

print(reachable)
```

Output:

```text
['R1', 'R3']
```

Similarly, a dictionary can be populated during a loop.

```python
statuses = {}

for device in response["data"]:
    statuses[device["hostname"]] = device["status"]

print(statuses)
```

Output:

```text
{'R1': 'reachable', 'R2': 'unreachable', 'R3': 'reachable'}
```

List and dictionary comprehensions provide more concise alternatives for some of these operations.

They are covered in [List and Dictionary Comprehensions](comprehensions.md).

---

## Modifying Collections During Iteration

Avoid adding or removing elements from a collection while iterating directly over that collection.

For example:

```python
devices = ["R1", "R2", "R2", "R3"]

for device in devices:
    if device == "R2":
        devices.remove(device)

print(devices)
```

Output:

```text
['R1', 'R2', 'R3']
```

Removing an element shifts subsequent list elements, potentially causing the loop to skip an element.

Instead, create a new list containing only the required elements.

```python
devices = ["R1", "R2", "R2", "R3"]
filtered = []

for device in devices:
    if device != "R2":
        filtered.append(device)

print(filtered)
```

Output:

```text
['R1', 'R3']
```

Adding or removing dictionary keys during iteration can also raise a `RuntimeError`.

---

## Example: Retrying an Operation

Network automation scripts sometimes need to retry failed operations.

The following example simulates a device becoming reachable on the third attempt.

```python
results = [False, False, True]
attempt = 0

while attempt < len(results):
    reachable = results[attempt]
    attempt += 1

    print(f"Attempt {attempt}")

    if reachable:
        print("Device is reachable")
        break
else:
    print("All attempts failed")
```

Output:

```text
Attempt 1
Attempt 2
Attempt 3
Device is reachable
```

In a real automation script, the reachability result might be obtained from an API request or another network operation.

Retry mechanisms should generally have a maximum number of attempts or a timeout to prevent indefinite execution.

---

## Practice Exercises

### Exercise 1: Generate VLAN Configurations

Use a `for` loop and `range()` to generate VLAN configurations for VLANs 10, 20, 30, 40, and 50.

Expected output:

```text
vlan 10
 name VLAN10
vlan 20
 name VLAN20
vlan 30
 name VLAN30
vlan 40
 name VLAN40
vlan 50
 name VLAN50
```

<details>
<summary>Show Solution</summary>

```python
for vlan in range(10, 51, 10):
    print(f"vlan {vlan}")
    print(f" name VLAN{vlan}")
```

</details>

### Exercise 2: Number a Device Inventory

Given the following list:

```python
devices = ["R1", "R2", "R3"]
```

Use `enumerate()` to generate the following output:

```text
1. R1
2. R2
3. R3
```

<details>
<summary>Show Solution</summary>

```python
for number, device in enumerate(devices, start=1):
    print(f"{number}. {device}")
```

</details>

### Exercise 3: Combine Device Information

Given the following lists:

```python
hostnames = ["R1", "R2", "R3"]
addresses = ["1.1.1.1", "2.2.2.2", "3.3.3.3"]
```

Create a dictionary mapping each hostname to its corresponding IP address.

Expected output:

```text
{'R1': '1.1.1.1', 'R2': '2.2.2.2', 'R3': '3.3.3.3'}
```

<details>
<summary>Show Solution</summary>

```python
devices = dict(zip(hostnames, addresses))

print(devices)
```

Alternatively:

```python
devices = {}

for hostname, address in zip(hostnames, addresses):
    devices[hostname] = address

print(devices)
```

</details>

### Exercise 4: Generate Configurations for Enabled Interfaces

Given the following data:

```python
interfaces = [
    {"name": "Loopback0", "address": "1.1.1.1", "enabled": True},
    {"name": "Loopback1", "address": "2.2.2.2", "enabled": False},
    {"name": "Loopback2", "address": "3.3.3.3", "enabled": True}
]
```

Generate configurations for enabled interfaces only.

Use `continue` to skip disabled interfaces.

Expected output:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
interface Loopback2
 ip address 3.3.3.3 255.255.255.255
 no shutdown
```

<details>
<summary>Show Solution</summary>

```python
for interface in interfaces:
    if not interface["enabled"]:
        continue

    print(f"interface {interface['name']}")
    print(f" ip address {interface['address']} 255.255.255.255")
    print(" no shutdown")
```

</details>

### Exercise 5: Identify the First Failed Device

Given the following data:

```python
devices = [
    {"hostname": "R1", "status": "up"},
    {"hostname": "R2", "status": "down"},
    {"hostname": "R3", "status": "down"}
]
```

Display the hostname of the first device whose status is `down`, and terminate the loop.

If no failed devices are found, display `All devices are operational`.

Expected output:

```text
Failed device: R2
```

<details>
<summary>Show Solution</summary>

```python
for device in devices:
    if device["status"] == "down":
        print(f"Failed device: {device['hostname']}")
        break
else:
    print("All devices are operational")
```

</details>

### Exercise 6: Retry a Failed Operation

Given the following list of simulated HTTP response status codes:

```python
responses = [503, 503, 200, 200]
```

Use a `while` loop to simulate retrying an API request.

Requirements:

1. Process one response per iteration.
2. Display the attempt number and status code.
3. Stop immediately upon receiving a successful HTTP 2xx response.
4. Make no more than three attempts.
5. Display whether the request succeeded or failed.

Expected output:

```text
Attempt 1: 503
Attempt 2: 503
Attempt 3: 200
Request successful
```

Test your solution again using the following list:

```python
responses = [503, 503, 503, 200]
```

The script should report failure after the third attempt.

<details>
<summary>Show Solution</summary>

```python
attempt = 0

while attempt < 3 and attempt < len(responses):
    status_code = responses[attempt]
    attempt += 1

    print(f"Attempt {attempt}: {status_code}")

    if 200 <= status_code < 300:
        print("Request successful")
        break
else:
    print("Request failed")
```

</details>

---

## Key Concepts

- A `for` loop iterates over the elements of an iterable.
- A `while` loop executes repeatedly while its condition is truthy.
- `range()` represents a sequence of integers with an exclusive stop value.
- `enumerate()` provides a counter and an element during iteration.
- `zip()` allows simultaneous iteration over multiple iterables.
- `break` terminates the innermost enclosing loop.
- `continue` skips the remainder of the current iteration.
- A loop's `else` block executes if the loop finishes normally without `break`.
- Nested loops allow iteration over multiple levels of a data structure.
- Avoid adding or removing elements from a collection while iterating directly over it.
- Retry mechanisms should have a maximum number of attempts or a timeout.

---

## References

- [Python Tutorial: More Control Flow Tools](https://docs.python.org/3/tutorial/controlflow.html)
- [Python Tutorial: Looping Techniques](https://docs.python.org/3/tutorial/datastructures.html#looping-techniques)
- [Python Standard Library: Built-in Functions](https://docs.python.org/3/library/functions.html)