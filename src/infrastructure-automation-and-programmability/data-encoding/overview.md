# 5.1 Data Encoding Formats

Network automation frequently involves exchanging information between applications, network devices, and controllers.

Rather than relying exclusively on unstructured CLI output, modern network automation tools commonly use **structured data** that can be processed programmatically.

The CCIE Enterprise Infrastructure blueprint identifies four topics under Section 5.1:

- **5.1.a JSON**
- **5.1.b XML**
- **5.1.c YAML**
- **5.1.d Jinja**

JSON, XML, and YAML are formats used to represent structured data. Jinja, although included in this blueprint section, is a templating engine used to generate text from data.

---

## Why Data Encoding Formats Are Used

Python applications can represent information using variables, lists, dictionaries, and other data structures.

However, applications need standardized formats to exchange information with other systems or store information in files.

Data encoding formats allow information to be represented in a manner that can be understood by different applications, regardless of the programming language used.

Common applications in network automation include:

- Retrieving operational information from network devices.
- Sending configuration data to network devices.
- Exchanging information with network controller APIs.
- Storing device inventories and configuration parameters.
- Generating device configurations.
- Storing automation results.

For example, a Python script can retrieve JSON data from a network controller, convert it into Python data structures, and extract the required information.

```text
+--------------------+
| Network Controller |
+---------+----------+
          |
          | JSON Data
          |
+---------v----------+
|   Python Script    |
|                    |
| Dictionaries       |
| Lists              |
| Strings            |
| etc.               |
+--------------------+
```

---

## JSON

**JSON (JavaScript Object Notation)** is a text-based data interchange format commonly used by REST APIs.

Despite its name, JSON is programming-language independent and is widely used with Python and other programming languages.

JSON represents structured data using objects, arrays, strings, numbers, Boolean values, and null values.

Example:

```json
{
  "hostname": "R1",
  "interfaces": [
    {
      "name": "GigabitEthernet1",
      "address": "192.168.1.1",
      "enabled": true
    },
    {
      "name": "GigabitEthernet2",
      "address": "192.168.2.1",
      "enabled": false
    }
  ]
}
```

JSON is particularly relevant to:

- REST APIs.
- RESTCONF.
- Cisco Catalyst Center APIs.
- Cisco SD-WAN Manager APIs.

Python provides the `json` module in its standard library for encoding and decoding JSON data.

---

## XML

**XML (Extensible Markup Language)** is a text-based format that represents structured data using elements, tags, and attributes.

XML represents information hierarchically, allowing elements to contain other elements.

Example:

```xml
<device>
  <hostname>R1</hostname>
  <interfaces>
    <interface>
      <name>GigabitEthernet1</name>
      <address>192.168.1.1</address>
      <enabled>true</enabled>
    </interface>
    <interface>
      <name>GigabitEthernet2</name>
      <address>192.168.2.1</address>
      <enabled>false</enabled>
    </interface>
  </interfaces>
</device>
```

XML is generally more verbose than JSON because of its opening and closing tags.

XML is particularly relevant to:

- NETCONF.
- RESTCONF.
- YANG-modeled configuration and operational data.

Python provides the `xml.etree.ElementTree` module in its standard library for processing XML data.

---

## YAML

**YAML (YAML Ain't Markup Language)** is a human-readable data serialization format commonly used in configuration files and automation tools.

YAML uses indentation to represent hierarchical relationships between data elements.

Example:

```yaml
hostname: R1
interfaces:
  - name: GigabitEthernet1
    address: 192.168.1.1
    enabled: true
  - name: GigabitEthernet2
    address: 192.168.2.1
    enabled: false
```

The JSON, XML, and YAML examples above represent essentially the same information using different syntax.

YAML is particularly relevant to:

- Device inventories.
- Automation configuration files.
- Ansible inventories and playbooks.
- Input data for configuration templates.

Python does not include a YAML parser in its standard library. The third-party **PyYAML** package is commonly used to process YAML data.

---

## Jinja

**Jinja**, commonly referred to as Jinja2, is a templating engine for generating text dynamically.

Unlike JSON, XML, and YAML, Jinja is not a data serialization format.

A Jinja template contains static text and dynamic elements, such as:

- Variables.
- Conditional statements.
- Loops.
- Filters.

For example, consider the following Jinja template:

```jinja2
hostname {{ hostname }}

{% for interface in interfaces %}
interface {{ interface.name }}
 ip address {{ interface.address }} 255.255.255.0
{% if interface.enabled %}
 no shutdown
{% else %}
 shutdown
{% endif %}
{% endfor %}
```

When rendered using the data from the previous YAML example, the template generates the following configuration (extra blank lines omitted):

```text
hostname R1

interface GigabitEthernet1
 ip address 192.168.1.1 255.255.255.0
 no shutdown

interface GigabitEthernet2
 ip address 192.168.2.1 255.255.255.0
 shutdown
```

Jinja allows a single reusable template to generate configurations for multiple network devices.

The third-party **Jinja2** Python package provides the functionality required to render Jinja templates.

---

## Comparison

| Characteristic | JSON | XML | YAML | Jinja |
|---|---|---|---|---|
| Primary purpose | Data interchange | Data interchange | Data serialization and configuration files | Text generation |
| Syntax | Objects and arrays | Elements and tags | Indentation-based | Template expressions and statements |
| Supports nested data | Yes | Yes | Yes | Can process nested input data |
| Supports comments | No | Yes | Yes | Yes |
| Common networking application | REST APIs | NETCONF | Inventories and configuration variables | Configuration generation |
| Typical file extension | `.json` | `.xml` | `.yaml`, `.yml` | `.j2` |
| Python module | `json` | `xml.etree.ElementTree` | `yaml` | `jinja2` |
| Included in Python standard library | Yes | Yes | No | No |

---

## Combining Data Encoding Formats and Jinja

Network automation workflows frequently combine multiple data encoding formats and tools.

For example, a Python script can:

1. Read device configuration parameters from a YAML file.
2. Convert the YAML data into Python dictionaries and lists.
3. Pass the Python data structures to a Jinja template.
4. Render the template to generate an IOS XE configuration.
5. Save the generated configuration to a file or apply it to a network device.

```text
+-------------------+
|     YAML File     |
+---------+---------+
          |
          | PyYAML
          v
+-------------------+     +-------------------+
|    Python Data    |     |  Jinja Template   |
+---------+---------+     +---------+---------+
          |                         |
          +------------+------------+
                       |
                       v
             +-------------------+
             |   Jinja Renderer  |
             +---------+---------+
                       |
                       v
             +-------------------+
             |      IOS XE       |
             |   Configuration   |
             +-------------------+
```

Separating configuration data from configuration templates makes automation scripts more reusable and easier to maintain.

---

## CCIE EI Learning Objectives

CCIE EI candidates should be comfortable performing the following tasks:

### JSON

- Reading and writing valid JSON data.
- Converting between JSON and Python data structures.
- Extracting and modifying information in nested JSON data.
- Reading and writing JSON files.

### XML

- Reading and writing basic XML documents.
- Understanding elements, attributes, and namespaces.
- Extracting information using XPath expressions.
- Parsing and generating XML using Python.

### YAML

- Reading and writing valid YAML data.
- Understanding scalars, sequences, and mappings.
- Recognizing indentation and data type errors.
- Loading and saving YAML data using Python.

### Jinja

- Creating templates containing variables.
- Using conditional statements and loops.
- Applying common filters and tests.
- Rendering templates using Python.
- Generating IOS XE configurations from structured data.

The objective is to develop practical skills for network automation rather than to master every feature of each format.

---

## Learning Resources

- [JSON](https://www.json.org/)
- [Python json Module](https://docs.python.org/3/library/json.html)
- [Python XML ElementTree Module](https://docs.python.org/3/library/xml.etree.elementtree.html)
- [YAML](https://yaml.org/)
- [PyYAML Documentation](https://pyyaml.org/wiki/PyYAMLDocumentation)
- [Jinja Documentation](https://jinja.palletsprojects.com/)