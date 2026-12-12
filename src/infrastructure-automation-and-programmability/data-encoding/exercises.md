# Data Encoding and Templating Practice Exercises

This page contains a cumulative collection of practical exercises covering JSON, XML, YAML, and Jinja.

The objective is to maintain proficiency in the data encoding and templating skills required for CCIE EI while continuing to study new topics.

## Practice Guidelines

- Spend approximately 15–25 minutes per day on these exercises.
- Complete several exercises per session, rotating through the collection.
- Write and execute the scripts without referring to solutions.
- Use Python's built-in `help()` and `dir()` functions when necessary.
- Prioritize exercises that you find difficult.
- Occasionally modify the input data to test your understanding rather than simply memorizing solutions.
- Combine these exercises with those in [Daily Python Practice](../foundations/python/daily-practice.md).

---

## JSON

### Exercise 1: Encode and Decode a Python Dictionary

Create a Python script containing a dictionary with the following device information:

| Key | Value |
|---|---|
| `hostname` | R1 |
| `address` | 192.168.1.1 |
| `port` | 22 |
| `reachable` | True |
| `description` | None |

Perform the following tasks:

1. Encode the dictionary into a JSON string using four-space indentation.
2. Display the JSON string.
3. Display the type of the encoded object.
4. Decode the JSON string into a new Python object.
5. Display the type of the decoded object.

Expected output:

```text
{
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 22,
    "reachable": true,
    "description": null
}
<class 'str'>
<class 'dict'>
```

<details>
<summary>Show Solution</summary>

```python
import json

device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 22,
    "reachable": True,
    "description": None
}

encoded = json.dumps(device, indent=4)

print(encoded)
print(type(encoded))

decoded = json.loads(encoded)

print(type(decoded))
```

The `json.dumps()` function encodes a Python object into a JSON string.

The `json.loads()` function decodes a JSON string into a Python object.

</details>

### Exercise 2: Pretty-Print a JSON API Response

Given the following compact JSON string representing a simplified API response:

```python
response = '{"data":[{"hostname":"R1","reachable":true},{"hostname":"R2","reachable":false}]}'
```

Perform the following tasks:

1. Decode the JSON string into a Python object.
2. Display the type of the resulting object.
3. Encode the object into formatted JSON using two-space indentation and sorted keys.
4. Display the formatted JSON.

Expected output:

```text
<class 'dict'>
{
  "data": [
    {
      "hostname": "R1",
      "reachable": true
    },
    {
      "hostname": "R2",
      "reachable": false
    }
  ]
}
```

<details>
<summary>Show Solution</summary>

```python
import json

data = json.loads(response)

print(type(data))
print(json.dumps(data, indent=2, sort_keys=True))
```

The `indent` argument controls indentation.

The `sort_keys=True` argument sorts the keys within each JSON object.

Alternatively, the JSON string can be decoded and formatted in a single statement:

```python
print(json.dumps(json.loads(response), indent=2, sort_keys=True))
```

</details>

### Exercise 3: Write and Read a JSON Device Inventory

Given the following list of dictionaries:

```python
devices = [
    {
        "hostname": "R1",
        "address": "192.168.1.1"
    },
    {
        "hostname": "R2",
        "address": "192.168.1.2"
    }
]
```

Perform the following tasks:

1. Write the list to a file named `devices.json` using `json.dump()`.
2. Format the JSON file using two-space indentation.
3. Open the file and decode its contents using `json.load()`.
4. Display the resulting Python object and its type.

Expected contents of `devices.json`:

```json
[
  {
    "hostname": "R1",
    "address": "192.168.1.1"
  },
  {
    "hostname": "R2",
    "address": "192.168.1.2"
  }
]
```

Expected script output:

```text
[{'hostname': 'R1', 'address': '192.168.1.1'}, {'hostname': 'R2', 'address': '192.168.1.2'}]
<class 'list'>
```

<details>
<summary>Show Solution</summary>

```python
import json

with open("devices.json", "w") as f:
    json.dump(devices, f, indent=2)

with open("devices.json", "r") as f:
    decoded = json.load(f)

print(decoded)
print(type(decoded))
```

The `json.dump()` function encodes a Python object and writes the resulting JSON to a file.

The `json.load()` function reads JSON from a file and decodes it into a Python object.

Unlike `json.dumps()` and `json.loads()`, these functions operate directly on file objects.

</details>

### Exercise 4: Extract Information from a JSON API Response

Given the following JSON string:

```python
response = """
{
  "data": [
    {
      "hostname": "R1",
      "system-ip": "1.1.1.1",
      "reachable": true
    },
    {
      "hostname": "R2",
      "system-ip": "2.2.2.2",
      "reachable": false
    },
    {
      "hostname": "R3",
      "system-ip": "3.3.3.3",
      "reachable": true
    }
  ]
}
"""
```

Perform the following tasks:

1. Decode the JSON string into a Python object.
2. Display the total number of devices.
3. Display the hostname and system IP address of each reachable device.
4. Create a list containing the hostnames of unreachable devices.
5. Encode the list into JSON and display it.

Expected output:

```text
Total devices: 3
R1: 1.1.1.1
R3: 3.3.3.3
["R2"]
```

<details>
<summary>Show Solution</summary>

```python
import json

data = json.loads(response)
devices = data["data"]

print(f"Total devices: {len(devices)}")

unreachable = []

for device in devices:
    if device["reachable"]:
        print(f"{device['hostname']}: {device['system-ip']}")
    else:
        unreachable.append(device["hostname"])

print(json.dumps(unreachable))
```

The `json.loads()` function decodes the JSON object into a Python dictionary.

The JSON Boolean values `true` and `false` are converted into Python Boolean values `True` and `False`.

The resulting Python objects can be processed using ordinary Python syntax.

</details>

### Exercise 5: Generate a Down Interface Report

Given the following JSON string:

```python
response = """
{
  "devices": [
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
}
"""
```

Perform the following tasks:

1. Decode the JSON string into a Python object.
2. Identify all interfaces whose status is `down`.
3. Create a list of dictionaries containing the hostname and interface name of each matching interface.
4. Encode the resulting list into JSON using two-space indentation.
5. Display the JSON.

Expected output:

```json
[
  {
    "hostname": "R1",
    "interface": "GigabitEthernet2"
  },
  {
    "hostname": "R2",
    "interface": "GigabitEthernet1"
  }
]
```

<details>
<summary>Show Solution</summary>

```python
import json

data = json.loads(response)

down_interfaces = []

for device in data["devices"]:
    for interface in device["interfaces"]:
        if interface["status"] == "down":
            down_interfaces.append({
                "hostname": device["hostname"],
                "interface": interface["name"]
            })

print(json.dumps(down_interfaces, indent=2))
```

The outer loop iterates over the devices.

The inner loop iterates over the interfaces associated with each device.

A new dictionary is appended to the `down_interfaces` list whenever a matching interface is identified.

The resulting list of dictionaries is encoded into a JSON array of objects.

</details>

### Exercise 6: Modify JSON Configuration Data

Given the following JSON string:

```python
config = """
{
  "hostname": "R1",
  "interfaces": [
    {
      "name": "GigabitEthernet1",
      "mtu": 1500,
      "enabled": false
    },
    {
      "name": "GigabitEthernet2",
      "mtu": 1500,
      "enabled": false
    }
  ]
}
"""
```

Perform the following tasks:

1. Decode the JSON string into a Python object.
2. Change the hostname to `R2`.
3. Set the MTU of all interfaces to 9000.
4. Enable all interfaces.
5. Add a `description` field containing `UPLINK` to GigabitEthernet1 only.
6. Encode the modified data into JSON using two-space indentation.
7. Display the JSON.

Expected output:

```json
{
  "hostname": "R2",
  "interfaces": [
    {
      "name": "GigabitEthernet1",
      "mtu": 9000,
      "enabled": true,
      "description": "UPLINK"
    },
    {
      "name": "GigabitEthernet2",
      "mtu": 9000,
      "enabled": true
    }
  ]
}
```

<details>
<summary>Show Solution</summary>

```python
import json

data = json.loads(config)

data["hostname"] = "R2"

for interface in data["interfaces"]:
    interface["mtu"] = 9000
    interface["enabled"] = True

    if interface["name"] == "GigabitEthernet1":
        interface["description"] = "UPLINK"

print(json.dumps(data, indent=2))
```

After decoding the JSON string, the resulting dictionaries and lists can be modified directly.

Assigning a value to an existing dictionary key replaces its previous value.

Assigning a value to a nonexistent dictionary key creates a new key-value pair.

Modifying the decoded Python objects does not modify the original JSON string.

The modified Python objects must be encoded back into JSON to obtain an updated JSON string.

</details>

### Exercise 7: Update a JSON Inventory File

Create a file named `devices.json` containing the following data:

```json
[
  {
    "hostname": "R1",
    "address": "192.168.1.1",
    "reachable": true
  },
  {
    "hostname": "R2",
    "address": "192.168.1.2",
    "reachable": false
  }
]
```

Write a Python script that performs the following tasks:

1. Read and decode the JSON file.
2. Set the `reachable` field of every device to `True`.
3. Add R3 with address `192.168.1.3` and a `reachable` value of `True`.
4. Write the modified data to `devices-updated.json` using two-space indentation.
5. Preserve the original file.
6. Validate the updated file using `json.tool`.

Expected contents of `devices-updated.json`:

```json
[
  {
    "hostname": "R1",
    "address": "192.168.1.1",
    "reachable": true
  },
  {
    "hostname": "R2",
    "address": "192.168.1.2",
    "reachable": true
  },
  {
    "hostname": "R3",
    "address": "192.168.1.3",
    "reachable": true
  }
]
```

<details>
<summary>Show Solution</summary>

```python
import json

with open("devices.json", "r") as f:
    devices = json.load(f)

for device in devices:
    device["reachable"] = True

devices.append({
    "hostname": "R3",
    "address": "192.168.1.3",
    "reachable": True
})

with open("devices-updated.json", "w") as f:
    json.dump(devices, f, indent=2)
```

Validate the resulting file:

```bash
python3 -m json.tool devices-updated.json
```

Verify the exit status:

```bash
echo $?
```

Expected output:

```text
0
```

The `json.load()` function reads and decodes the original JSON file into Python objects in memory.

Modifying these objects does not modify the original file.

The `json.dump()` function encodes the entire modified list and writes it to a new file.

This demonstrates the read, modify, and write workflow commonly used when manipulating JSON files.

The `json.tool` utility verifies that Python can successfully decode the resulting JSON document.

</details>

---

## XML

### Exercise 1: Extract Interface Information

Given the following XML data:

```python
xml_data = """
<device platform="iosxe">
  <hostname>R1</hostname>
  <interfaces>
    <interface>
      <name>GigabitEthernet1</name>
      <enabled>true</enabled>
      <mtu>1500</mtu>
    </interface>
    <interface>
      <name>GigabitEthernet2</name>
      <enabled>false</enabled>
      <mtu>9000</mtu>
    </interface>
    <interface>
      <name>GigabitEthernet3</name>
      <enabled>true</enabled>
      <mtu>9000</mtu>
    </interface>
  </interfaces>
</device>
"""
```

Perform the following tasks:

1. Parse the XML string.
2. Display the hostname.
3. Display the platform attribute.
4. Display the name and MTU of each enabled interface.
5. Count the number of enabled interfaces.

Expected output:

```text
Hostname: R1
Platform: iosxe

Enabled interfaces:
GigabitEthernet1: 1500
GigabitEthernet3: 9000

Total enabled interfaces: 2
```

<details>
<summary>Show Solution</summary>

```python
import xml.etree.ElementTree as ET

root = ET.fromstring(xml_data)

print(f"Hostname: {root.findtext('hostname')}")
print(f"Platform: {root.get('platform')}")

interfaces = root.findall(".//interface[enabled='true']")

print("\nEnabled interfaces:")

for interface in interfaces:
    name = interface.findtext("name")
    mtu = interface.findtext("mtu")

    print(f"{name}: {mtu}")

print(f"\nTotal enabled interfaces: {len(interfaces)}")
```

</details>

### Exercise 2: Parse a NETCONF Reply

Given the following simplified NETCONF reply:

```python
xml_data = """
<rpc-reply xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <data>
    <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
      <interface>
        <name>GigabitEthernet1</name>
        <enabled>true</enabled>
      </interface>
      <interface>
        <name>GigabitEthernet2</name>
        <enabled>false</enabled>
      </interface>
    </interfaces>
  </data>
</rpc-reply>
"""
```

Perform the following tasks:

1. Parse the XML string.
2. Create a namespace dictionary containing both namespaces.
3. Locate all interface elements.
4. Display the name and administrative state of each interface.

Expected output:

```text
GigabitEthernet1: true
GigabitEthernet2: false
```

<details>
<summary>Show Solution</summary>

```python
import xml.etree.ElementTree as ET

root = ET.fromstring(xml_data)

namespaces = {
    "nc": "urn:ietf:params:xml:ns:netconf:base:1.0",
    "if": "urn:ietf:params:xml:ns:yang:ietf-interfaces"
}

interfaces = root.findall(
    "nc:data/if:interfaces/if:interface",
    namespaces=namespaces
)

for interface in interfaces:
    name = interface.findtext(
        "if:name", namespaces=namespaces
    )

    enabled = interface.findtext(
        "if:enabled", namespaces=namespaces
    )

    print(f"{name}: {enabled}")
```

</details>

### Exercise 3: Generate an XML Payload

Given the following Python variables:

```python
interface = "GigabitEthernet1"
description = "WAN Interface"
```

Generate the following XML payload using a multiline f-string:

```xml
<interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
  <interface>
    <name>GigabitEthernet1</name>
    <description>WAN Interface</description>
  </interface>
</interfaces>
```

<details>
<summary>Show Solution</summary>

```python
payload = f"""
<interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
  <interface>
    <name>{interface}</name>
    <description>{description}</description>
  </interface>
</interfaces>
"""

print(payload)
```

</details>

---

## YAML

### Exercise 1: Deserialize and Extract YAML Data

Given the following YAML string:

```python
yaml_data = """
hostname: R1
interfaces:
  - name: GigabitEthernet1
    mtu: 1500
    enabled: true
  - name: GigabitEthernet2
    mtu: 1500
    enabled: false
  - name: GigabitEthernet3
    mtu: 9000
    enabled: true
"""
```

Perform the following tasks:

1. Deserialize the YAML string into a Python object.
2. Display the hostname.
3. Display the name and MTU of each enabled interface.
4. Display the total number of enabled interfaces.

Expected output:

```text
Hostname: R1
GigabitEthernet1: 1500
GigabitEthernet3: 9000
Total enabled interfaces: 2
```

<details>
<summary>Show Solution</summary>

```python
import yaml

device = yaml.safe_load(yaml_data)

print(f"Hostname: {device['hostname']}")

count = 0

for interface in device["interfaces"]:
    if interface["enabled"]:
        print(f"{interface['name']}: {interface['mtu']}")
        count += 1

print(f"Total enabled interfaces: {count}")
```

</details>

### Exercise 2: Serialize Configuration Parameters

Create a Python dictionary containing the following configuration parameters:

| Key | Value |
|---|---|
| `hostname` | R1 |
| `loopback_ip` | 1.1.1.1 |
| `ospf_process_id` | 1 (integer) |
| `ospf_enabled` | True (Boolean) |
| `networks` | A list containing `10.0.12.0/24` and `10.0.13.0/24` |

Perform the following tasks:

1. Serialize the dictionary into a YAML string, preserving the insertion order of keys.
2. Display the YAML string.
3. Deserialize the string into a new Python object.
4. Compare the new object to the original dictionary and display the result.

Expected output:

```text
hostname: R1
loopback_ip: 1.1.1.1
ospf_process_id: 1
ospf_enabled: true
networks:
- 10.0.12.0/24
- 10.0.13.0/24
True
```

<details>
<summary>Show Solution</summary>

```python
import yaml

data = {
    "hostname": "R1",
    "loopback_ip": "1.1.1.1",
    "ospf_process_id": 1,
    "ospf_enabled": True,
    "networks": ["10.0.12.0/24", "10.0.13.0/24"]
}

encoded = yaml.safe_dump(data, sort_keys=False)
print(encoded, end="")

decoded = yaml.safe_load(encoded)
print(decoded == data)
```

</details>

### Exercise 3: Update a YAML Inventory File

Create a file named `inventory.yaml` containing the following data:

```yaml
devices:
  - hostname: R1
    management_ip: 192.168.1.1
    site: HQ
  - hostname: R2
    management_ip: 192.168.1.2
    site: HQ
```

Perform the following tasks:

1. Load the YAML file into a Python object.
2. Change R2's site to `Branch`.
3. Add a device named `R3` with management IP `192.168.1.3` and site `Branch`.
4. Write the modified data to `updated-inventory.yaml`, preserving the insertion order of keys.
5. Read the new file and display the hostname of each device at the Branch site.

Expected contents of `updated-inventory.yaml`:

```yaml
devices:
- hostname: R1
  management_ip: 192.168.1.1
  site: HQ
- hostname: R2
  management_ip: 192.168.1.2
  site: Branch
- hostname: R3
  management_ip: 192.168.1.3
  site: Branch
```

Expected script output:

```text
R2
R3
```

<details>
<summary>Show Solution</summary>

```python
import yaml

with open("inventory.yaml", "r", encoding="utf-8") as f:
    inventory = yaml.safe_load(f)

for device in inventory["devices"]:
    if device["hostname"] == "R2":
        device["site"] = "Branch"

inventory["devices"].append({
    "hostname": "R3",
    "management_ip": "192.168.1.3",
    "site": "Branch"
})

with open("updated-inventory.yaml", "w", encoding="utf-8") as f:
    yaml.safe_dump(inventory, f, sort_keys=False)

with open("updated-inventory.yaml", "r", encoding="utf-8") as f:
    updated = yaml.safe_load(f)

for device in updated["devices"]:
    if device["site"] == "Branch":
        print(device["hostname"])
```

</details>
