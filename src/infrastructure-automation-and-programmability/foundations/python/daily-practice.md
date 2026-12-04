# Daily Python Practice

This page contains a cumulative collection of practical Python exercises covering previously studied topics.

The objective is to maintain proficiency in the Python skills required for CCIE EI while continuing to study new topics.

## Practice Guidelines

- Spend approximately 15–25 minutes per day on these exercises.
- Complete several exercises per session, rotating through the collection.
- Write and execute the scripts without referringto  solutions.
- Use Python's built-in `help()` and `dir()` functions when necessary.
- Prioritize exercises that you find difficult.
- Occasionally modify the input data to test your understanding rather than simply memorizing solutions.

---

## Syntax and Data Types

### Exercise 1: Correct Syntax Errors

Identify and correct the errors in the following script:

```python
hostname = "R1
status = "down"

if status == "down"
print(hostname)
    print("Interface is down")
```

Expected output:

```text
R1
Interface is down
```

<details>
<summary>Show Solution</summary>

```python
hostname = "R1"
status = "down"

if status == "down":
    print(hostname)
    print("Interface is down")
```

</details>

### Exercise 2: Type Conversion

Correct the following script so that it displays `101`.

```python
vlan_id = "100"

print(vlan_id + 1)
```

<details>
<summary>Show Solution</summary>

```python
vlan_id = "100"

print(int(vlan_id) + 1)
```

The `int()` function converts the string to an integer before performing addition.

</details>

### Exercise 3: Missing Values

Given the following variables:

```python
description = None
packet_loss = 0
```

Write expressions that determine:

1. Whether `description` is `None`.
2. Whether `packet_loss` is not `None`.
3. Whether `packet_loss` is truthy or falsy.

Expected output:

```text
True
True
False
```

<details>
<summary>Show Solution</summary>

```python
print(description is None)
print(packet_loss is not None)
print(bool(packet_loss))
```

Although `0` is falsy, it is not `None`.

</details>

---

## Operators and Boolean Logic

### Exercise 1: HTTP Status Code Validation

Given the following variable:

```python
status_code = 201
```

Write an expression that evaluates to `True` if the status code belongs to the successful HTTP 2xx category.

Test the expression with the following status codes:

- 200
- 201
- 299
- 300
- 404
- 500

<details>
<summary>Show Solution</summary>

```python
print(200 <= status_code < 300)
```

Alternatively:

```python
print(status_code >= 200 and status_code < 300)
```

Test all status codes:

```python
for status_code in [200, 201, 299, 300, 404, 500]:
    print(status_code, 200 <= status_code < 300)
```

Output:

```text
200 True
201 True
299 True
300 False
404 False
500 False
```

</details>

### Exercise 2: Correct a Logical Expression

The following script is intended to determine whether the hostname is `R1` or `R2`.

```python
hostname = "R3"

if hostname == "R1" or "R2":
    print("Target device")
```

Correct the conditional expression.

Try to produce two different valid solutions.

<details>
<summary>Show Solution</summary>

Solution 1:

```python
if hostname == "R1" or hostname == "R2":
    print("Target device")
```

Solution 2:

```python
if hostname in ("R1", "R2"):
    print("Target device")
```

The original expression is always truthy because `"R2"` is a nonempty string.

</details>

### Exercise 3: Interface Verification

Given the following variables:

```python
admin_status = "up"
oper_status = "down"
maintenance_mode = False
```

Write an expression that evaluates to `True` only if all of the following conditions are satisfied:

- The interface is administratively up.
- The interface is operationally down.
- The device is not in maintenance mode.

<details>
<summary>Show Solution</summary>

```python
failure = (
    admin_status == "up"
    and oper_status == "down"
    and not maintenance_mode
)

print(failure)
```

Output:

```text
True
```

</details>

---

## Strings

### Exercise 1: Normalize a MAC Address

Given the following variable:

```python
mac = "00:AA:BB:CC:DD:EE"
```

Convert the MAC address to lowercase and remove the colons.

Expected output:

```text
00aabbccddee
```

<details>
<summary>Show Solution</summary>

```python
mac = mac.lower().replace(":", "")

print(mac)
```

</details>

### Exercise 2: Extract Interface Information

Given the following string:

```python
line = "GigabitEthernet1    192.168.1.1    up    up"
```

Extract the interface name and IP address.

Expected output:

```text
Interface: GigabitEthernet1
Address: 192.168.1.1
```

<details>
<summary>Show Solution</summary>

```python
fields = line.split()

print(f"Interface: {fields[0]}")
print(f"Address: {fields[1]}")
```

Alternatively, use unpacking:

```python
interface, address, status, protocol = line.split()

print(f"Interface: {interface}")
print(f"Address: {address}")
```

</details>

### Exercise 3: Generate a Configuration

Given the following variables:

```python
interface = "Loopback0"
address = "1.1.1.1"
mask = "255.255.255.255"
```

Generate the following configuration using an f-string:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

<details>
<summary>Show Solution</summary>

```python
config = f"""interface {interface}
 ip address {address} {mask}
 no shutdown"""

print(config)
```

</details>

### Exercise 4: Join Configuration Commands

Given the following list:

```python
commands = [
    "router ospf 1",
    " router-id 1.1.1.1",
    " passive-interface default"
]
```

Convert the list into a single multiline configuration string.

Expected output:

```text
router ospf 1
 router-id 1.1.1.1
 passive-interface default
```

<details>
<summary>Show Solution</summary>

```python
config = "\n".join(commands)

print(config)
```

</details>

### Exercise 5: Parse Multiline CLI Output

Given the following simplified CLI output:

```python
output = """Interface          Status
GigabitEthernet1   up
GigabitEthernet2   down
GigabitEthernet3   up
Loopback0          down"""
```

Display the names of interfaces whose status is `down`.

Do not process the header line.

Expected output:

```text
GigabitEthernet2
Loopback0
```

<details>
<summary>Show Solution</summary>

```python
for line in output.splitlines()[1:]:
    interface, status = line.split()

    if status == "down":
        print(interface)
```

The `[1:]` slice excludes the header line.

</details>

---

## Lists and Tuples

### Exercise 1: Adding and Removing Elements

Given the following list:

```python
devices = ["R1", "R2"]
```

Perform the following tasks:

1. Append `R3`.
2. Add `R4` and `R5` using a single method call.
3. Remove `R2`.
4. Remove the final element and assign it to a variable named `removed_device`.
5. Display the resulting list.
6. Display `removed_device`.

Expected output:

```text
['R1', 'R3', 'R4']
R5
```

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

</details>

### Exercise 2: List Copying

Predict the output of the following script before executing it.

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

Explain why modifying the list through `b` affects the list referenced by `a`, whereas modifying the list through `c` does not.

<details>
<summary>Show Solution</summary>

Output:

```text
['R1', 'R2', 'R3']
['R1', 'R2', 'R3']
['R1', 'R2', 'R4']
```

The assignment `b = a` causes both variables to reference the same list object.

The `copy()` method creates a separate, shallow copy of the original list.

```text
a ----+
      |
      +----> ["R1", "R2", "R3"]
      |
b ----+

c ---------> ["R1", "R2", "R4"]
```

</details>

### Exercise 3: Sorting and Removing Duplicates

Given the following list:

```python
vlans = [300, 100, 200, 100, 400, 300]
```

Create a new sorted list containing only unique VLAN IDs.

Do not modify the original list.

Expected output:

```text
[100, 200, 300, 400]
```

<details>
<summary>Show Solution</summary>

```python
unique_vlans = sorted(set(vlans))

print(unique_vlans)
```

The `set()` function removes duplicate elements.

The `sorted()` function returns a new sorted list.

</details>

### Exercise 4: Collect Unreachable Devices

Given the following data:

```python
output = """R1 up
R2 down
R3 up
R4 down"""
```

Create a list containing only the hostnames of devices whose status is `down`.

Use unpacking to assign each hostname and status to separate variables.

Expected output:

```text
['R2', 'R4']
```

<details>
<summary>Show Solution</summary>

```python
unreachable = []

for line in output.splitlines():
    hostname, status = line.split()

    if status == "down":
        unreachable.append(hostname)

print(unreachable)
```

</details>

---

## Dictionaries and Sets

### Exercise 1: Generate Interface Configurations

Given the following dictionary:

```python
interfaces = {
    "Loopback0": "1.1.1.1",
    "Loopback1": "2.2.2.2",
    "Loopback2": "3.3.3.3"
}
```

Iterate over the dictionary and generate the following configuration:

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

The `items()` method allows iteration over both dictionary keys and their associated values.

</details>

### Exercise 2: Compare BGP Prefixes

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
4. Whether all expected prefixes were received.

Display the prefixes as sorted lists.

Expected output:

```text
Missing: ['10.1.2.0/24']
Unexpected: ['10.1.4.0/24']
Common: ['10.1.1.0/24', '10.1.3.0/24']
All expected prefixes received: False
```

<details>
<summary>Show Solution</summary>

```python
missing = expected - received
unexpected = received - expected
common = expected & received
all_received = expected.issubset(received)

print(f"Missing: {sorted(missing)}")
print(f"Unexpected: {sorted(unexpected)}")
print(f"Common: {sorted(common)}")
print(f"All expected prefixes received: {all_received}")
```

Alternatively, the subset test can be performed using the `<=` operator:

```python
all_received = expected <= received
```

</details>

---

## Nested Data Structures

### Exercise 1: Process Nested Interface Data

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

Display the hostname and interface name of each interface whose status is `down`.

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

The outer loop iterates over the devices.

The inner loop iterates over the interfaces of each device.

</details>

### Exercise 2: Handle Missing Fields

Given the following dictionary:

```python
device = {
    "hostname": "R1"
}
```

Retrieve and display the value of the `"address"` key within the `"management"` dictionary.

Use `"UNKNOWN"` as the default value if either key is absent.

Assume that `"management"`, if present, contains a dictionary.

Expected output:

```text
UNKNOWN
```

Test your solution again using the following dictionary:

```python
device = {
    "hostname": "R1",
    "management": {
        "address": "192.168.1.1"
    }
}
```

Expected output:

```text
192.168.1.1
```

<details>
<summary>Show Solution</summary>

```python
address = device.get("management", {}).get("address", "UNKNOWN")

print(address)
```

If `"management"` is absent, the first `get()` returns an empty dictionary.

If `"address"` is absent from the resulting dictionary, the second `get()` returns `"UNKNOWN"`.

</details>

### Exercise 3: Extract Information from an API Response

Given the following simplified API response, which has already been decoded into Python objects:

```python
response = {
    "data": [
        {
            "hostname": "R1",
            "system-ip": "1.1.1.1",
            "reachability": "reachable"
        },
        {
            "hostname": "R2",
            "system-ip": "2.2.2.2",
            "reachability": "unreachable"
        },
        {
            "hostname": "R3",
            "system-ip": "3.3.3.3",
            "reachability": "reachable"
        }
    ]
}
```

Perform the following tasks:

1. Display the entire response using `pprint()`.
2. Display R2's system IP address using dictionary keys and list indexes.
3. Display the total number of devices.
4. Create a list containing the hostnames of reachable devices.
5. Create a dictionary mapping each hostname to its system IP address.

Expected results for tasks 2 through 5:

```text
2.2.2.2
3
['R1', 'R3']
{'R1': '1.1.1.1', 'R2': '2.2.2.2', 'R3': '3.3.3.3'}
```

<details>
<summary>Show Solution</summary>

```python
from pprint import pprint

pprint(response)

print(response["data"][1]["system-ip"])

devices = response["data"]

print(len(devices))

reachable = []
system_ips = {}

for device in devices:
    hostname = device["hostname"]

    if device["reachability"] == "reachable":
        reachable.append(hostname)

    system_ips[hostname] = device["system-ip"]

print(reachable)
print(system_ips)
```

</details>

---

## Conditional Statements

### Exercise 1: Verify Interface State

Given the following dictionary:

```python
interface = {
    "name": "GigabitEthernet1",
    "admin_status": "up",
    "oper_status": "down"
}
```

Classify the interface according to the following rules:

- If the administrative status is `down`, display `Administratively down`.
- Otherwise, if the operational status is `down`, display `Interface failure`.
- Otherwise, if the operational status is `up`, display `Operational`.
- Otherwise, display `Unknown status`.

Expected output:

```text
GigabitEthernet1: Interface failure
```

Test your solution again using different combinations of administrative and operational status values.

<details>
<summary>Show Solution</summary>

```python
if interface["admin_status"] == "down":
    status = "Administratively down"
elif interface["oper_status"] == "down":
    status = "Interface failure"
elif interface["oper_status"] == "up":
    status = "Operational"
else:
    status = "Unknown status"

print(f"{interface['name']}: {status}")
```

The administrative status is checked first so that an intentionally disabled interface is not classified as a failure.

</details>

### Exercise 2: Generate an Interface Configuration

Given the following dictionary:

```python
interface = {
    "name": "GigabitEthernet1",
    "description": "WAN",
    "enabled": False
}
```

Generate an interface configuration according to the following requirements:

1. Always include the interface declaration.
2. Include a description command only if the description exists and is nonempty.
3. Include `no shutdown` if the interface is enabled, or `shutdown` otherwise.
4. Store the commands in a list before joining them into a multiline string.

Expected output:

```text
interface GigabitEthernet1
 description WAN
 shutdown
```

Test your solution again using the following dictionary:

```python
interface = {
    "name": "GigabitEthernet1",
    "enabled": True
}
```

Expected output:

```text
interface GigabitEthernet1
 no shutdown
```

<details>
<summary>Show Solution</summary>

```python
commands = [f"interface {interface['name']}"]

if interface.get("description"):
    commands.append(f" description {interface['description']}")

if interface["enabled"]:
    commands.append(" no shutdown")
else:
    commands.append(" shutdown")

config = "\n".join(commands)

print(config)
```

Alternatively, use a conditional expression to select the final command:

```python
commands = [f"interface {interface['name']}"]

if interface.get("description"):
    commands.append(f" description {interface['description']}")

commands.append(
    " no shutdown" if interface["enabled"] else " shutdown"
)

print("\n".join(commands))
```

The `get()` method allows the optional description field to be checked without raising a `KeyError`.

</details>
---

## For Loops and While Loops

### Exercise 1: Generate Configurations for Enabled Interfaces

Given the following data:

```python
interfaces = [
    {"name": "Loopback0", "address": "1.1.1.1", "enabled": True},
    {"name": "Loopback1", "address": "2.2.2.2", "enabled": False},
    {"name": "Loopback2", "address": "3.3.3.3", "enabled": True}
]
```

Generate configurations for enabled interfaces only.

Use a `for` loop and `continue` to skip disabled interfaces.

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

### Exercise 2: Retry a Failed Operation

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

Expected output:

```text
Attempt 1: 503
Attempt 2: 503
Attempt 3: 503
Request failed
```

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

The loop terminates immediately upon success. The `else` block executes if the loop finishes without executing `break`.

</details>

---

## Functions, Arguments, and Return Values

### Exercise 1: Default Parameter Values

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

### Exercise 2: Generate Interface Configurations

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

### Exercise 3: Compare BGP Prefixes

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
