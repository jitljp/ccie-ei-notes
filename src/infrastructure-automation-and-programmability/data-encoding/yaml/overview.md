# 5.1.c YAML

**YAML (YAML Ain't Markup Language)** is a human-readable data serialization format used to represent and store structured data.

YAML is particularly common in automation because it is easy to read, write, and modify manually.

Unlike JSON and XML, YAML commonly uses indentation to represent hierarchical relationships between data elements.

YAML files typically use the `.yaml` or `.yml` filename extension.

---

## YAML Structure

YAML represents data using three primary structures:

- **Scalars:** Individual values, such as strings, numbers, and booleans.
- **Sequences:** Ordered collections of values, equivalent to Python lists.
- **Mappings:** Collections of key-value pairs, equivalent to Python dictionaries.

For example, the following YAML document represents information about a network device:

```yaml
hostname: R1
management_ip: 192.168.1.1
platform: iosxe
reachable: true
interfaces:
  - name: GigabitEthernet1
    mtu: 1500
    enabled: true
  - name: GigabitEthernet2
    mtu: 1500
    enabled: false
```

This example contains:

- A mapping containing device information.
- Scalars representing individual values.
- A sequence containing two interfaces.
- Nested mappings containing the properties of each interface.

Indentation defines the hierarchical structure of block-style YAML data.

---

## YAML vs. JSON and XML

YAML, JSON, and XML can represent equivalent structured data using different syntax.

### YAML

```yaml
hostname: R1
mtu: 1500
enabled: true
```

### JSON

```json
{
  "hostname": "R1",
  "mtu": 1500,
  "enabled": true
}
```

### XML

```xml
<device>
  <hostname>R1</hostname>
  <mtu>1500</mtu>
  <enabled>true</enabled>
</device>
```

Some important differences between the three formats are summarized below.

| Characteristic | YAML | JSON | XML |
|---|---|---|---|
| Human readability | High | High | Moderate |
| Significant indentation | Yes (block style) | No | No |
| Comments | Supported | Not supported | Supported |
| Native scalar data types | Yes | Yes | Text by default |
| Common applications | Automation input and configuration files | REST APIs | NETCONF |

YAML 1.2 was designed to be a superset of JSON. However, differences between YAML versions and parser implementations can affect compatibility.

---

## YAML in Network Automation

YAML is commonly used to store information that automation scripts and tools consume.

Some examples include:

| Application | Purpose |
|---|---|
| Device inventories | Store device names, addresses, and platforms |
| Configuration parameters | Store interface, VLAN, and routing information |
| Jinja2 template input | Provide values used to generate configurations |
| Ansible | Define inventories, variables, and playbooks |
| Python automation scripts | Store structured input and configuration data |

Unlike JSON and XML, YAML is not a standard encoding format used by NETCONF or RESTCONF.

Its primary application in network automation is storing human-editable structured data for use by automation tools.

### Device Inventory Example

The following YAML document represents a simple device inventory:

```yaml
devices:
  - hostname: R1
    management_ip: 192.168.1.1
    platform: iosxe

  - hostname: R2
    management_ip: 192.168.1.2
    platform: iosxe

  - hostname: SW1
    management_ip: 192.168.1.3
    platform: iosxe
```

A Python automation script could read this file, iterate over the devices, and connect to each device to perform configuration or verification tasks.

Separating device information from the script allows the inventory to be modified without changing the script itself.

---

## YAML and Python

Unlike JSON and XML, Python does not provide a YAML parser in its standard library.

A commonly used third-party package for processing YAML data is **PyYAML**.

Install PyYAML using `pip`:

```bash
python3 -m pip install pyyaml
```

Although the package is named `PyYAML`, it is imported using the name `yaml`.

```python
import yaml
```

PyYAML provides functionality for:

- Deserializing YAML data into Python objects.
- Serializing Python objects into YAML.
- Reading and writing YAML files.

YAML data structures correspond closely to Python data structures.

| YAML | Python |
|---|---|
| Mapping | `dict` |
| Sequence | `list` |
| String | `str` |
| Integer | `int` |
| Floating-point number | `float` |
| Boolean | `bool` |
| Null | `None` |

For example:

```python
import yaml

yaml_data = """
hostname: R1
mtu: 1500
enabled: true
"""

device = yaml.safe_load(yaml_data)

print(device)
print(device["hostname"])
```

Output:

```text
{'hostname': 'R1', 'mtu': 1500, 'enabled': True}
R1
```

After deserialization, the YAML data can be processed using standard Python dictionaries, lists, and other data types.

---

## YAML and Jinja2

YAML is frequently used together with Jinja2 to generate network device configurations.

The two technologies serve different purposes:

- **YAML:** Stores configuration parameters.
- **Jinja2:** Defines templates used to generate configuration text.

For example, consider the following YAML data:

```yaml
hostname: R1
interface: GigabitEthernet1
ip_address: 192.168.1.1
subnet_mask: 255.255.255.0
```

The following Jinja2 template defines the structure of an IOS XE configuration:

```jinja2
hostname {{ hostname }}
!
interface {{ interface }}
 ip address {{ ip_address }} {{ subnet_mask }}
 no shutdown
```

After rendering the template using the YAML data, the resulting configuration is:

```text
hostname R1
!
interface GigabitEthernet1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

The overall process can be represented as follows:

```text
+------------------+
|    YAML File     |
| Configuration    |
| Parameters       |
+--------+---------+
         |
         | PyYAML
         v
+------------------+
|  Python Objects  |
+--------+---------+
         |
         v
+------------------+     +------------------+
| Jinja2 Template  |<----|  Template File   |
| Rendering        |     +------------------+
+--------+---------+
         |
         v
+------------------+
|     IOS XE       |
|  Configuration   |
+------------------+
```

This approach allows the same template to generate configurations for multiple devices using different input data.

Jinja2 and configuration generation are covered in subsequent sections.

---

## CCIE EI Learning Objectives

CCIE EI candidates should be comfortable performing the following tasks:

- Reading and interpreting YAML documents.
- Identifying scalars, sequences, and mappings.
- Writing and modifying syntactically valid YAML data.
- Recognizing and correcting common YAML syntax errors.
- Converting between YAML and Python data structures.
- Reading and writing YAML files using PyYAML.
- Extracting and modifying nested YAML data using Python.
- Using YAML data as input to Jinja2 templates.

Advanced YAML features are a lower study priority than proficiency in basic YAML syntax and practical automation tasks.

The following pages develop these skills:

- [YAML Syntax and Data Structures](syntax.md)
- [Reading and Writing YAML with PyYAML](python-yaml.md)

---

## References

- [Official YAML Website](https://yaml.org/)
- [YAML 1.2.2 Specification](https://yaml.org/spec/1.2.2/)
- [PyYAML Documentation](https://pyyaml.org/wiki/PyYAMLDocumentation)
- [Jinja Documentation](https://jinja.palletsprojects.com/)
