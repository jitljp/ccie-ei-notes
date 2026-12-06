# Extracting and Manipulating JSON Data

After JSON data has been decoded into Python objects, it can be processed using ordinary Python syntax.

There is no need to learn a separate set of JSON-specific operations for manipulating decoded data.

The dictionaries, lists, loops, conditional statements, and other concepts introduced in the Python fundamentals section can be used directly.

This page applies those concepts to JSON data commonly encountered in network automation.

---

## JSON Processing Workflow

A typical JSON processing workflow consists of the following steps:

1. Obtain JSON data from an API, file, or other source.
2. Decode the JSON into Python objects.
3. Extract or modify the required information.
4. Optionally, encode the resulting Python objects back into JSON.

```text
     JSON Data
         |
         | json.loads() / json.load()
         v
    Python Objects
         |
         | Extract, Filter, Modify
         v
 Modified Python Objects
         |
         | json.dumps() / json.dump()
         v
     JSON Data
```

If the objective is only to extract and display information, encoding the data back into JSON is unnecessary.

---

## Example JSON Data

The following simplified API response is used throughout this page.

```python
import json

response = """
{
  "data": [
    {
      "hostname": "R1",
      "system-ip": "1.1.1.1",
      "reachable": true,
      "interfaces": [
        {
          "name": "GigabitEthernet1",
          "status": "up",
          "mtu": 1500
        },
        {
          "name": "GigabitEthernet2",
          "status": "down",
          "mtu": 1500
        }
      ]
    },
    {
      "hostname": "R2",
      "system-ip": "2.2.2.2",
      "reachable": false,
      "interfaces": [
        {
          "name": "GigabitEthernet1",
          "status": "down",
          "mtu": 1500
        }
      ]
    }
  ]
}
"""

data = json.loads(response)
```

After decoding the JSON:

- `data` references a dictionary.
- `data["data"]` references a list of device dictionaries.
- Each device dictionary contains a list of interface dictionaries.

The original `response` variable still references a JSON string.

The subsequent examples assume that this JSON data has already been decoded.

---

## Extracting Individual Values

Individual values can be extracted using dictionary keys and list indexes.

Display the hostname of the first device:

```python
print(data["data"][0]["hostname"])
```

Output:

```text
R1
```

Display the system IP address of the second device:

```python
print(data["data"][1]["system-ip"])
```

Output:

```text
2.2.2.2
```

Display the status of the first device's second interface:

```python
print(data["data"][0]["interfaces"][1]["status"])
```

Output:

```text
down
```

Each level of the data structure is accessed according to its Python data type.

- Dictionaries are accessed using keys.
- Lists are accessed using indexes.

The structure of the original JSON determines the structure of the decoded Python objects.

---

## Extracting Multiple Values

A `for` loop can be used to extract information from multiple objects in a JSON array.

For example, display the hostname and system IP address of each device:

```python
for device in data["data"]:
    print(f"{device['hostname']}: {device['system-ip']}")
```

Output:

```text
R1: 1.1.1.1
R2: 2.2.2.2
```

A new list can also be created containing only the required information.

```python
hostnames = []

for device in data["data"]:
    hostnames.append(device["hostname"])

print(hostnames)
```

Output:

```text
['R1', 'R2']
```

Alternatively, use a list comprehension:

```python
hostnames = [device["hostname"] for device in data["data"]]

print(hostnames)
```

---

## Filtering JSON Data

Conditional statements can be used to select specific elements from decoded JSON data.

For example, display the hostnames of unreachable devices:

```python
for device in data["data"]:
    if not device["reachable"]:
        print(device["hostname"])
```

Output:

```text
R2
```

The JSON Boolean value `false` has already been converted into the Python Boolean value `False`.

Therefore, it can be evaluated directly in a conditional statement.

### Creating a Filtered Collection

Instead of displaying the results immediately, a script can create a new list containing matching devices.

```python
unreachable = []

for device in data["data"]:
    if not device["reachable"]:
        unreachable.append(device)

print(json.dumps(unreachable, indent=2))
```

Output:

```json
[
  {
    "hostname": "R2",
    "system-ip": "2.2.2.2",
    "reachable": false,
    "interfaces": [
      {
        "name": "GigabitEthernet1",
        "status": "down",
        "mtu": 1500
      }
    ]
  }
]
```

This is useful when generating reports or saving selected information to a JSON file.

---

## Processing Nested Collections

API responses frequently contain multiple levels of nested objects and arrays.

Nested loops can be used to process these collections.

For example, display all interfaces whose status is `down`, along with their associated hostnames:

```python
for device in data["data"]:
    for interface in device["interfaces"]:
        if interface["status"] == "down":
            print(f"{device['hostname']}: {interface['name']}")
```

Output:

```text
R1: GigabitEthernet2
R2: GigabitEthernet1
```

The outer loop iterates over the devices.

The inner loop iterates over the interfaces associated with each device.

This pattern is particularly useful when processing:

- Device inventories.
- Interface statistics.
- Routing protocol neighbors.
- BFD sessions.
- SD-WAN control connections.
- Network alarms.

---

## Transforming JSON Data

An automation script does not necessarily need to retain the original structure of an API response.

For example, create a dictionary mapping each hostname to its system IP address.

```python
system_ips = {}

for device in data["data"]:
    system_ips[device["hostname"]] = device["system-ip"]

print(json.dumps(system_ips, indent=2))
```

Output:

```json
{
  "R1": "1.1.1.1",
  "R2": "2.2.2.2"
}
```

Alternatively, use a dictionary comprehension:

```python
system_ips = {
    device["hostname"]: device["system-ip"]
    for device in data["data"]
}
```

Transforming data into a different structure can simplify subsequent processing.

For example, the system IP address of R2 can now be accessed directly using its hostname:

```python
print(system_ips["R2"])
```

Output:

```text
2.2.2.2
```

---

## Modifying JSON Data

To modify JSON data:

1. Decode the JSON into Python objects.
2. Modify the Python objects.
3. Encode the modified objects back into JSON.

### Modifying Existing Values

For example, change the MTU of R1's first interface to 9000:

```python
data["data"][0]["interfaces"][0]["mtu"] = 9000
```

Display the modified interface data:

```python
print(json.dumps(data["data"][0]["interfaces"][0], indent=2))
```

Output:

```json
{
  "name": "GigabitEthernet1",
  "status": "up",
  "mtu": 9000
}
```

### Adding Fields

Add a `description` field to the same interface:

```python
data["data"][0]["interfaces"][0]["description"] = "WAN Interface"
```

Display the modified interface:

```python
print(json.dumps(data["data"][0]["interfaces"][0], indent=2))
```

Output:

```json
{
  "name": "GigabitEthernet1",
  "status": "up",
  "mtu": 9000,
  "description": "WAN Interface"
}
```

### Removing Fields

Remove the `description` field:

```python
del data["data"][0]["interfaces"][0]["description"]
```

Alternatively, use the `pop()` method:

```python
data["data"][0]["interfaces"][0].pop("description", None)
```

Specifying a default value prevents `pop()` from raising a `KeyError` if the field is absent.

### Adding Objects to Arrays

Add another interface to R1's interface list:

```python
data["data"][0]["interfaces"].append({
    "name": "Loopback0",
    "status": "up",
    "mtu": 1500
})
```

When the Python data is encoded back into JSON, the new dictionary becomes another object in the `interfaces` array.

### Encoding Modified Data

After completing the required modifications, encode the entire data structure back into JSON:

```python
modified_json = json.dumps(data, indent=2)

print(modified_json)
```

Modifying the decoded Python objects does not modify the original JSON string.

Also, modifying locally stored API response data does not modify the actual network device or controller.

Applying configuration changes requires a separate operation, such as sending an appropriate API request.

---

## Handling Missing and Null Values

API responses might omit optional fields or include fields containing null values.

Consider the following JSON data:

```python
response = """
[
  {
    "hostname": "R1",
    "description": "Branch Router"
  },
  {
    "hostname": "R2",
    "description": null
  },
  {
    "hostname": "R3"
  }
]
"""

devices = json.loads(response)
```

There are three different conditions:

| Device | Description Field |
|---|---|
| R1 | Present and contains a string |
| R2 | Present but contains `null` |
| R3 | Absent |

After decoding, the JSON `null` value becomes Python `None`.

### Handling Missing Fields

The dictionary `get()` method can provide a default value when a key is absent.

```python
for device in devices:
    description = device.get("description", "UNKNOWN")

    print(f"{device['hostname']}: {description}")
```

Output:

```text
R1: Branch Router
R2: None
R3: UNKNOWN
```

The default value is used only when the key is absent.

It is not used when the key exists but contains `None`.

### Handling Missing and Null Fields

If both missing and null fields should be treated identically:

```python
for device in devices:
    description = device.get("description")

    if description is None:
        description = "UNKNOWN"

    print(f"{device['hostname']}: {description}")
```

Output:

```text
R1: Branch Router
R2: UNKNOWN
R3: UNKNOWN
```

### Distinguishing Missing and Null Fields

Use the `in` operator to check whether a key exists.

```python
for device in devices:
    if "description" not in device:
        print(f"{device['hostname']}: Field missing")
    elif device["description"] is None:
        print(f"{device['hostname']}: Null value")
    else:
        print(f"{device['hostname']}: {device['description']}")
```

Output:

```text
R1: Branch Router
R2: Null value
R3: Field missing
```

This distinction can be important when constructing configuration API requests, because an omitted field and an explicitly null field might have different effects.

The exact behavior depends on the API.

---

## Inspecting Unfamiliar JSON Data

When working with an unfamiliar API response, first inspect its structure before attempting to extract specific values.

Pretty-print the decoded response:

```python
print(json.dumps(data, indent=2))
```

Check the top-level data type:

```python
print(type(data))
```

Display the keys of the top-level dictionary:

```python
print(data.keys())
```

Output:

```text
dict_keys(['data'])
```

Check the type of the value associated with the `data` key:

```python
print(type(data["data"]))
```

Output:

```text
<class 'list'>
```

Inspect the first element of the list:

```python
print(json.dumps(data["data"][0], indent=2))
```

This approach allows the structure of an unfamiliar API response to be examined one level at a time.

Useful Python functions and methods include:

| Function or Method | Purpose |
|---|---|
| `type()` | Identify an object's data type |
| `len()` | Count elements in a collection |
| `dict.keys()` | Identify dictionary keys |
| `dict.get()` | Retrieve a potentially missing value |
| `json.dumps(obj, indent=2)` | Display formatted JSON |
| `isinstance()` | Check whether an object is of a specified type |

These tools are generally sufficient for examining the JSON responses encountered in CCIE EI automation tasks.

---

## Practice Exercises

### Exercise 1: Extract Information from a JSON API Response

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

1. Decode the JSON string.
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

</details>

### Exercise 2: Generate a Down Interface Report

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

Create a Python script that performs the following tasks:

1. Decode the JSON string.
2. Identify all interfaces whose status is `down`.
3. Create a list of dictionaries containing the hostname and interface name of each matching interface.
4. Encode the resulting list into formatted JSON.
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

</details>

### Exercise 3: Modify JSON Configuration Data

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

1. Decode the JSON string.
2. Change the hostname to `R2`.
3. Set the MTU of all interfaces to 9000.
4. Enable all interfaces.
5. Add a `description` field containing `UPLINK` to GigabitEthernet1 only.
6. Encode the modified data into formatted JSON.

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

</details>

---

## Summary

- JSON data is generally decoded into Python objects before being processed.
- JSON objects become Python dictionaries.
- JSON arrays become Python lists.
- Ordinary Python syntax is used to extract, filter, transform, and modify decoded JSON data.
- Nested loops can process nested collections.
- Missing fields and fields containing null values are distinct.
- `json.dumps()` can encode modified Python objects back into JSON.
- Modifying decoded API response data does not modify the actual network device.
- Inspect unfamiliar API responses using `json.dumps()`, `type()`, `keys()`, and `len()`.

---

## References

- [Python json Module](https://docs.python.org/3/library/json.html)
- [Nested Data Structures](../../foundations/python/nested-data.md)
- [JSON Encoding and Decoding with Python](python-json.md)