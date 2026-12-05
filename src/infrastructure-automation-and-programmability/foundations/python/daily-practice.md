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

---

## Reading and Writing Files

### Exercise 1: Generate and Save Configurations

Given the following dictionary:

```python
loopbacks = {
    0: "1.1.1.1",
    1: "2.2.2.2",
    2: "3.3.3.3"
}
```

Write a script that performs the following tasks:

1. Define a function that accepts a loopback interface number and IP address.
2. Return the corresponding interface configuration as a string.
3. Generate a configuration for each dictionary entry.
4. Save all configurations to a file named `loopbacks.txt`.

Expected file contents:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
interface Loopback1
 ip address 2.2.2.2 255.255.255.255
 no shutdown
interface Loopback2
 ip address 3.3.3.3 255.255.255.255
 no shutdown
```

<details>
<summary>Show Solution</summary>

```python
def generate_loopback(number, address):
    return f"""interface Loopback{number}
 ip address {address} 255.255.255.255
 no shutdown"""


with open("loopbacks.txt", "w") as f:
    for number, address in loopbacks.items():
        config = generate_loopback(number, address)
        f.write(config + "\n")
```

Alternatively, generate all configuration strings before opening the file:

```python
configs = []

for number, address in loopbacks.items():
    configs.append(generate_loopback(number, address))

with open("loopbacks.txt", "w") as f:
    f.write("\n".join(configs) + "\n")
```

</details>

### Exercise 2: Process CLI Output from a File

Create a file named `interfaces.txt` containing the following simplified CLI output:

```text
Interface          Status
GigabitEthernet1   up
GigabitEthernet2   down
GigabitEthernet3   up
Loopback0          down
```

Write a script that performs the following tasks:

1. Read the contents of `interfaces.txt`.
2. Skip the header line.
3. Identify interfaces whose status is `down`.
4. Write the names of those interfaces to a file named `failed-interfaces.txt`, one per line.

Expected contents of `failed-interfaces.txt`:

```text
GigabitEthernet2
Loopback0
```

<details>
<summary>Show Solution</summary>

```python
with open("interfaces.txt", "r") as f:
    lines = f.read().splitlines()

failed = []

for line in lines[1:]:
    interface, status = line.split()

    if status == "down":
        failed.append(interface)

with open("failed-interfaces.txt", "w") as f:
    for interface in failed:
        f.write(interface + "\n")
```

Alternatively, write the results using `join()`:

```python
with open("failed-interfaces.txt", "w") as f:
    if failed:
        f.write("\n".join(failed) + "\n")
```

</details>

---

## Exceptions and Error Handling

### Exercise 1: Validate VLAN IDs

Given the following list:

```python
vlans = ["10", "20", "abc", "5000", "30"]
```

Write a script that performs the following tasks:

1. Iterate over the list.
2. Attempt to convert each VLAN ID to an integer.
3. Handle any `ValueError` exceptions.
4. Reject VLAN IDs outside the range 1 through 4094.
5. Continue processing the remaining VLAN IDs if an invalid value is encountered.

Expected output:

```text
VLAN 10: Valid
VLAN 20: Valid
VLAN abc: Invalid format
VLAN 5000: Out of range
VLAN 30: Valid
```

<details>
<summary>Show Solution</summary>

```python
for vlan in vlans:
    try:
        vlan_id = int(vlan)
    except ValueError:
        print(f"VLAN {vlan}: Invalid format")
        continue

    if 1 <= vlan_id <= 4094:
        print(f"VLAN {vlan_id}: Valid")
    else:
        print(f"VLAN {vlan_id}: Out of range")
```

Placing the `try`/`except` structure inside the loop allows processing to continue when an invalid value is encountered.

The `continue` statement skips the remaining statements in the current iteration.

</details>

### Exercise 2: Process an Incomplete Device Inventory

Given the following list of dictionaries:

```python
devices = [
    {"hostname": "R1", "address": "192.168.1.1"},
    {"hostname": "R2"},
    {"hostname": "R3", "address": "192.168.1.3"},
    {"hostname": "R4"},
    {"hostname": "R5", "address": "192.168.1.5"}
]
```

Write a script that performs the following tasks:

1. Iterate over the devices.
2. Attempt to access each device's address.
3. Handle any `KeyError` exceptions.
4. Display an appropriate error message if the address is missing.
5. Continue processing the remaining devices.
6. Display the total number of devices with missing addresses.

Expected output:

```text
R1: 192.168.1.1
R2: Address missing
R3: 192.168.1.3
R4: Address missing
R5: 192.168.1.5
Missing addresses: 2
```

<details>
<summary>Show Solution</summary>

```python
missing = 0

for device in devices:
    hostname = device["hostname"]

    try:
        address = device["address"]
    except KeyError:
        print(f"{hostname}: Address missing")
        missing += 1
        continue

    print(f"{hostname}: {address}")

print(f"Missing addresses: {missing}")
```

Alternatively, use an `else` block instead of `continue`:

```python
missing = 0

for device in devices:
    hostname = device["hostname"]

    try:
        address = device["address"]
    except KeyError:
        print(f"{hostname}: Address missing")
        missing += 1
    else:
        print(f"{hostname}: {address}")

print(f"Missing addresses: {missing}")
```

The `else` block executes only if the `try` block completes normally.

This particular problem could also be solved using the dictionary `get()` method or the `in` operator without exception handling.

</details>

---

## Command-Line Arguments and User Input

### Exercise 1: Generate a Loopback Configuration

Create a script named `loopback.py` that accepts two command-line arguments:

- Loopback interface number.
- IP address.

The script must:

1. Verify that exactly two user-supplied arguments were provided.
2. Display a usage message and exit with status 1 if the argument count is incorrect.
3. Convert the interface number to an integer.
4. Handle invalid integer values.
5. Generate the corresponding loopback interface configuration.

Execute the script:

```bash
python3 loopback.py 0 1.1.1.1
```

Expected output:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

Also test the script using the following commands:

```bash
python3 loopback.py 0
python3 loopback.py abc 1.1.1.1
```

Verify the exit status after each execution:

```bash
echo $?
```

<details>
<summary>Show Solution</summary>

```python
import sys

if len(sys.argv) != 3:
    print("Usage: python3 loopback.py <number> <address>")
    sys.exit(1)

try:
    number = int(sys.argv[1])
except ValueError:
    print("Invalid interface number")
    sys.exit(1)

address = sys.argv[2]

print(f"""interface Loopback{number}
 ip address {address} 255.255.255.255
 no shutdown""")
```

The script name is included in `sys.argv`, so exactly two user-supplied arguments result in a list containing three elements.

All command-line arguments are strings.

The `sys.exit(1)` function terminates the script with a nonzero exit status.

</details>

### Exercise 2: Generate a VLAN Configuration

Write a script that performs the following tasks:

1. Prompt the user to enter a VLAN ID.
2. Convert the VLAN ID to an integer.
3. Handle invalid integer values.
4. Reject VLAN IDs outside the range 1 through 4094.
5. Prompt the user to enter a VLAN name.
6. Generate the corresponding VLAN configuration.

Example execution:

```text
Enter VLAN ID: 100
Enter VLAN name: USERS
vlan 100
 name USERS
```

Test your solution again using the following VLAN IDs:

- `abc`
- `0`
- `4095`
- `200`

The script should terminate with exit status 1 if an invalid VLAN ID is entered.

<details>
<summary>Show Solution</summary>

```python
import sys

try:
    vlan = int(input("Enter VLAN ID: "))
except ValueError:
    print("Invalid VLAN ID")
    sys.exit(1)

if not 1 <= vlan <= 4094:
    print("VLAN ID out of range")
    sys.exit(1)

name = input("Enter VLAN name: ")

print(f"""vlan {vlan}
 name {name}""")
```

The `input()` function always returns a string.

The `int()` function converts the string to an integer, raising a `ValueError` if the conversion fails.

The chained comparison `1 <= vlan <= 4094` verifies that the VLAN ID is within the required range.

</details>