# Reading and Writing YAML with PyYAML

Python does not provide a YAML parser in its standard library. **PyYAML** is a third-party package used to convert between YAML data and Python objects.

Install PyYAML if it is not already available in your Python environment:

```bash
python3 -m pip install pyyaml
```

If necessary, install it in a [virtual environment](../../foundations/python/pip-venv.md).

Although the package is named `PyYAML`, it is imported as `yaml`:

```python
import yaml
```

Two functions are particularly important:

| Function | Purpose |
|---|---|
| `yaml.safe_load()` | Deserialize YAML into Python objects |
| `yaml.safe_dump()` | Serialize Python objects into YAML |

Unlike Python's `json` module, PyYAML uses the same functions for working with strings and files.

---

## Deserializing YAML: yaml.safe_load()

The `yaml.safe_load()` function accepts a YAML string or an open file object and returns the corresponding Python object.

For example:

```python
import yaml

yaml_data = """
hostname: R1
management_ip: 192.168.1.1
port: 22
reachable: true
description: null
"""

device = yaml.safe_load(yaml_data)

print(device)
print(type(device))
```

Output:

```text
{'hostname': 'R1', 'management_ip': '192.168.1.1', 'port': 22, 'reachable': True, 'description': None}
<class 'dict'>
```

The YAML mapping is converted into a Python dictionary. Its scalar values are automatically converted to the corresponding Python data types.

```text
YAML String
     |
     | yaml.safe_load()
     v
Python Object
```

The return type depends on the YAML data. A mapping becomes a dictionary, a sequence becomes a list, and a scalar becomes an individual Python value.

Use `yaml.safe_load()` rather than unsafe loaders when working with ordinary YAML data. Unsafe loaders can construct arbitrary Python objects and may execute code when processing untrusted data.

---

## Serializing YAML: yaml.safe_dump()

The `yaml.safe_dump()` function serializes a Python object into YAML.

If no output file is specified, it returns a string.

```python
import yaml

device = {
    "hostname": "R1",
    "management_ip": "192.168.1.1",
    "port": 22,
    "reachable": True,
    "description": None
}

encoded = yaml.safe_dump(device, sort_keys=False)

print(encoded, end="")
print(type(encoded))
```

Output:

```text
hostname: R1
management_ip: 192.168.1.1
port: 22
reachable: true
description: null
<class 'str'>
```

```text
Python Object
     |
     | yaml.safe_dump()
     v
YAML String
```

The original Python object is not modified.

### Formatting YAML Output

The following optional arguments can be used with `yaml.safe_dump()`:

| Argument | Purpose |
|---|---|
| `sort_keys=False` | Preserve the insertion order of dictionary keys rather than sorting them |
| `default_flow_style=False` | Use block style for mappings and sequences |
| `default_flow_style=True` | Use flow style for mappings and sequences |
| `indent=4` | Set the indentation width for nested structures (subject to PyYAML's sequence formatting) |

For example:

```python
import yaml

device = {"hostname": "R1", "mtu": 1500}

print(yaml.safe_dump(device, sort_keys=False, default_flow_style=True), end="")
```

Output:

```text
{hostname: R1, mtu: 1500}
```

For human-editable configuration files, block style and `sort_keys=False` are generally useful. Modern PyYAML versions use block style by default.

---

## Reading and Writing YAML Files

### Reading a YAML File

Create a file named `devices.yaml` in the same directory from which you run your script:

```yaml
devices:
  - hostname: R1
    management_ip: 192.168.1.1
    reachable: true
  - hostname: R2
    management_ip: 192.168.1.2
    reachable: false
```

Read and deserialize the file:

```python
import yaml

with open("devices.yaml", "r", encoding="utf-8") as f:
    data = yaml.safe_load(f)

for device in data["devices"]:
    print(device["hostname"], device["management_ip"])
```

Output:

```text
R1 192.168.1.1
R2 192.168.1.2
```

The `with` statement automatically closes the file. There is no need to call `f.read()` before passing the file to `yaml.safe_load()`.

### Writing a YAML File

Pass an open file object as the second argument to `yaml.safe_dump()`:

```python
import yaml

data = {
    "hostname": "R1",
    "management_ip": "192.168.1.1",
    "reachable": True
}

with open("device.yaml", "w", encoding="utf-8") as f:
    yaml.safe_dump(data, f, sort_keys=False)
```

Contents of `device.yaml`:

```yaml
hostname: R1
management_ip: 192.168.1.1
reachable: true
```

Opening a file in `"w"` mode overwrites its existing contents. When a file object is supplied, `yaml.safe_dump()` writes to the file and returns `None`.

### Comparison with the json Module

| Operation | JSON | YAML |
|---|---|---|
| Deserialize a string | `json.loads(s)` | `yaml.safe_load(s)` |
| Deserialize a file | `json.load(f)` | `yaml.safe_load(f)` |
| Serialize to a string | `json.dumps(data)` | `yaml.safe_dump(data)` |
| Serialize to a file | `json.dump(data, f)` | `yaml.safe_dump(data, f)` |

In these examples, `s` is a string and `f` is an open file object.

---

## Extracting and Modifying YAML Data

Once YAML has been deserialized, it can be processed using ordinary Python operations. The same skills used to process JSON data apply to YAML.

Consider the `devices.yaml` file from the previous section. The following script loads the inventory, displays unreachable devices, updates R2's reachability, and writes the modified inventory to a new file:

```python
import yaml

with open("devices.yaml", "r", encoding="utf-8") as f:
    data = yaml.safe_load(f)

for device in data["devices"]:
    if not device["reachable"]:
        print(f"Unreachable: {device['hostname']}")

    if device["hostname"] == "R2":
        device["reachable"] = True

with open("updated-devices.yaml", "w", encoding="utf-8") as f:
    yaml.safe_dump(data, f, sort_keys=False)
```

Output:

```text
Unreachable: R2
```

Contents of `updated-devices.yaml`:

```yaml
devices:
- hostname: R1
  management_ip: 192.168.1.1
  reachable: true
- hostname: R2
  management_ip: 192.168.1.2
  reachable: true
```

PyYAML may format the output differently from the original document. For example, it normally writes block sequences within mappings without additional indentation, as shown above.

PyYAML does not preserve comments or the original formatting when loading and dumping a document. It preserves the represented data for ordinary dictionaries, lists, and scalars, rather than the original text.

This load, modify, and dump workflow is useful when updating device inventories and preparing data for configuration generation. Updating a YAML file does not change the configuration or operational state of an actual network device.

---

## Common Errors and Troubleshooting

### Invalid YAML Syntax

PyYAML raises an exception derived from `yaml.YAMLError` when it encounters invalid YAML syntax.

```python
import yaml

yaml_data = "interfaces: [GigabitEthernet1, GigabitEthernet2"

try:
    data = yaml.safe_load(yaml_data)
except yaml.YAMLError as e:
    print(f"Invalid YAML: {e}")
```

The error message typically identifies the approximate location of the problem.

Check for incorrect indentation, missing delimiters, and invalid quotation marks.

### Unexpected Data Types

As discussed in [YAML Syntax and Data Structures](syntax.md), PyYAML can interpret some unquoted values in unexpected ways.

```python
import yaml

data = yaml.safe_load("feature: on\nsite_code: 010")

print(data)
```

Output:

```text
{'feature': True, 'site_code': 8}
```

If the values are intended to be strings, quote them in the YAML document:

```yaml
feature: "on"
site_code: "010"
```

### Empty Files and Missing Keys

An empty YAML file is deserialized into `None`, not an empty dictionary.

```python
import yaml

print(yaml.safe_load(""))
```

Output:

```text
None
```

If a file is expected to contain a mapping, check that the resulting Python object is a dictionary before accessing its keys. Also remember that accessing a nonexistent dictionary key using square brackets raises a `KeyError`.

A successful call to `yaml.safe_load()` does not guarantee that the data has the structure required by your script. For example, valid YAML might be missing a required key or contain a value of the wrong type.

---

## Practice Exercises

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

---

## Summary

| Function or Argument | Purpose |
|---|---|
| `import yaml` | Import the PyYAML module |
| `yaml.safe_load(s)` | Deserialize a YAML string |
| `yaml.safe_load(f)` | Read and deserialize a YAML file |
| `yaml.safe_dump(data)` | Serialize a Python object into a YAML string |
| `yaml.safe_dump(data, f)` | Serialize a Python object and write YAML to a file |
| `sort_keys=False` | Preserve dictionary key insertion order in the output |
| `yaml.YAMLError` | Base exception for PyYAML processing errors |

For CCIE EI, prioritize loading YAML files, manipulating the resulting Python dictionaries and lists, and writing YAML data. These skills are also used in [Generating IOS XE Configurations with YAML and Jinja2](../jinja/configuration-generation.md).

Advanced loader customization, custom YAML tags, and preserving document formatting are not necessary for the workflows covered here.

---

## References

- [PyYAML Documentation](https://pyyaml.org/wiki/PyYAMLDocumentation)
- [PyYAML on PyPI](https://pypi.org/project/PyYAML/)
