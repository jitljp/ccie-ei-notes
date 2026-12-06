# Parsing and Generating XML with Python

Python provides the `xml.etree.ElementTree` module for parsing, extracting, modifying, and generating XML data.

The module is included in the Python standard library, so no additional package installation is required.

It is commonly imported using the alias `ET`:

```python
import xml.etree.ElementTree as ET
```

Unlike the `json` module, which converts structured data into Python dictionaries and lists, ElementTree represents XML as a hierarchy of `Element` objects.

---

## Parsing XML

There are two primary methods of parsing XML data:

| Function | Purpose | Return Type |
|---|---|---|
| `ET.fromstring()` | Parse XML from a string | `Element` |
| `ET.parse()` | Parse XML from a file | `ElementTree` |

### Parsing XML Strings

The `ET.fromstring()` function parses an XML string and returns the root element.

For example:

```python
import xml.etree.ElementTree as ET

xml_data = """
<device>
  <hostname>R1</hostname>
  <management_ip>192.168.1.1</management_ip>
</device>
"""

root = ET.fromstring(xml_data)

print(root.tag)
print(type(root))
```

Output:

```text
device
<class 'xml.etree.ElementTree.Element'>
```

This method is particularly useful when parsing XML data returned by network APIs.

### Parsing XML Files

Assume a file named `device.xml` contains the following:

```xml
<device>
  <hostname>R1</hostname>
  <management_ip>192.168.1.1</management_ip>
</device>
```

The `ET.parse()` function parses the file and returns an `ElementTree` object.

The `getroot()` method returns the root element of the tree.

```python
import xml.etree.ElementTree as ET

tree = ET.parse("device.xml")
root = tree.getroot()

print(root.tag)
```

Output:

```text
device
```

The distinction between the two parsing functions is illustrated below:

```text
XML String
    |
    | ET.fromstring()
    v
Root Element
```

```text
XML File
    |
    | ET.parse()
    v
ElementTree
    |
    | getroot()
    v
Root Element
```

---

## Element Objects

An `Element` object represents an individual XML element.

Some important attributes of an `Element` object include:

| Attribute | Purpose |
|---|---|
| `.tag` | Element name, including its namespace if present |
| `.text` | Text content before the first child element, or `None` if absent |
| `.attrib` | Dictionary of XML attributes |

For example:

```python
import xml.etree.ElementTree as ET

xml_data = '<interface name="GigabitEthernet1">up</interface>'

element = ET.fromstring(xml_data)

print(element.tag)
print(element.text)
print(element.attrib)
```

Output:

```text
interface
up
{'name': 'GigabitEthernet1'}
```

### Accessing Attributes

Individual XML attributes can be accessed using the `get()` method.

```python
print(element.get("name"))
```

Output:

```text
GigabitEthernet1
```

Alternatively, the `attrib` dictionary can be accessed directly:

```python
print(element.attrib["name"])
```

The `get()` method returns `None` by default if the specified attribute does not exist.

A default value can also be specified:

```python
print(element.get("mtu", "1500"))
```

Output:

```text
1500
```

---

## Finding Elements

ElementTree provides several methods for locating elements.

| Method | Purpose |
|---|---|
| `find()` | Return the first matching element, or `None` |
| `findall()` | Return a list of all matching elements |
| `findtext()` | Return the text of the first matching element, or a default value if no element is found |
| `iter()` | Iterate over matching elements throughout a subtree, including the current element |

Consider the following XML document:

```python
import xml.etree.ElementTree as ET

xml_data = """
<device>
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
  </interfaces>
</device>
"""

root = ET.fromstring(xml_data)
```

The following examples use the `root` element created above.

### find()

The `find()` method returns the first matching element.

```python
hostname = root.find("hostname")

print(hostname.text)
```

Output:

```text
R1
```

Nested elements can be located using XPath-style expressions:

```python
interface = root.find("interfaces/interface")

print(interface.find("name").text)
```

Output:

```text
GigabitEthernet1
```

### findall()

The `findall()` method returns a list of matching elements.

```python
interfaces = root.findall("interfaces/interface")

for interface in interfaces:
    print(interface.find("name").text)
```

Output:

```text
GigabitEthernet1
GigabitEthernet2
```

The `.//` syntax can be used to search descendants at any depth:

```python
interfaces = root.findall(".//interface")
```

Predicates can also be used:

```python
interfaces = root.findall(".//interface[enabled='true']")

for interface in interfaces:
    print(interface.find("name").text)
```

Output:

```text
GigabitEthernet1
```

### findtext()

The `findtext()` method returns the text directly, rather than returning an `Element` object.

For example:

```python
print(root.findtext("hostname"))
```

Output:

```text
R1
```

The following two statements produce the same result when the element exists and contains text:

```python
root.find("hostname").text
```

```python
root.findtext("hostname")
```

The `findtext()` method is convenient when only the text content is required.

### iter()

The `iter()` method iterates over elements within a subtree.

For example:

```python
for interface in root.iter("interface"):
    print(interface.findtext("name"))
```

Output:

```text
GigabitEthernet1
GigabitEthernet2
```

Unlike `findall("interface")`, which searches immediate children, `iter("interface")` searches throughout the subtree.

---

## Missing and Empty Elements

The `find()` method returns `None` if no matching element exists.

```python
description = root.find("description")

print(description)
```

Output:

```text
None
```

Attempting to access `.text` on `None` results in an `AttributeError`.

To avoid this, check whether the element exists:

```python
description = root.find("description")

if description is not None:
    print(description.text)
```

Use `is not None` rather than simply testing the element as a Boolean. In some Python versions, an existing element without child elements evaluates to `False`.

Alternatively, `findtext()` can provide a default value when an element is missing:

```python
description = root.findtext("description", default="N/A")

print(description)
```

Output:

```text
N/A
```

An empty element and a missing element are different.

| Operation | Empty Element (`<description/>`) | Missing Element |
|---|---|---|
| `find("description")` | `Element` object | `None` |
| `find("description").text` | `None` | `AttributeError` |
| `findtext("description")` | Empty string (`""`) | `None` |

---

## XML Values and Python Data Types

Unlike JSON decoding, XML parsing with ElementTree does not automatically convert element text into integers, floats, or Booleans.

For example:

```python
interface = root.find(".//interface")

mtu = interface.findtext("mtu")
enabled = interface.findtext("enabled")

print(type(mtu))
print(type(enabled))
```

Output:

```text
<class 'str'>
<class 'str'>
```

Values can be converted into appropriate Python data types when necessary:

```python
mtu = int(interface.findtext("mtu"))
enabled = interface.findtext("enabled") == "true"

print(mtu)
print(enabled)
```

Output:

```text
1500
True
```

Do not use `bool()` to convert XML text containing `true` or `false`.

For example:

```python
print(bool("false"))
```

Output:

```text
True
```

Any nonempty Python string evaluates to `True`.

---

## Parsing XML with Namespaces

As discussed in [XML Namespaces](namespaces.md), ElementTree includes namespace URIs in namespaced element names.

Consider the following simplified NETCONF reply:

```python
import xml.etree.ElementTree as ET

xml_data = """
<rpc-reply message-id="101"
           xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <data>
    <native xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-native">
      <hostname>R1</hostname>
    </native>
  </data>
</rpc-reply>
"""

root = ET.fromstring(xml_data)
```

A namespace dictionary can be used to locate elements:

```python
namespaces = {
    "nc": "urn:ietf:params:xml:ns:netconf:base:1.0",
    "ios": "http://cisco.com/ns/yang/Cisco-IOS-XE-native"
}

hostname = root.findtext(
    "nc:data/ios:native/ios:hostname",
    namespaces=namespaces
)

print(hostname)
```

Output:

```text
R1
```

The prefixes in the namespace dictionary are arbitrary aliases.

They do not need to appear in the original XML document.

Note that a namespace dictionary can be passed as the second positional argument to `find()` and `findall()`.

However, when using `findtext()`, specify the dictionary using the `namespaces` keyword argument because its second positional argument specifies the default return value.

---

## Modifying XML

Element objects can be modified directly.

Consider the following example:

```python
import xml.etree.ElementTree as ET

xml_data = """
<interface name="GigabitEthernet1">
  <description>Old Description</description>
  <mtu>1500</mtu>
  <enabled>true</enabled>
</interface>
"""

root = ET.fromstring(xml_data)
```

### Modifying Element Text

Assign a new value to the `.text` attribute:

```python
root.find("description").text = "WAN Interface"
root.find("mtu").text = "9000"
```

Element text should be assigned as a string.

For example, when assigning a numeric Python value:

```python
root.find("mtu").text = str(9000)
```

### Modifying Attributes

Use the `set()` method to add or modify an XML attribute.

```python
root.set("name", "GigabitEthernet2")
```

Alternatively, modify the `attrib` dictionary:

```python
root.attrib["name"] = "GigabitEthernet2"
```

### Adding Child Elements

The `ET.SubElement()` function creates a new child element and returns it.

```python
address = ET.SubElement(root, "ip-address")

address.text = "192.168.1.1"
```

### Removing Child Elements

The `remove()` method removes a specified direct child element.

```python
root.remove(root.find("enabled"))
```

After performing the modifications above, the XML structure is equivalent to the following:

```xml
<interface name="GigabitEthernet2">
  <description>WAN Interface</description>
  <mtu>9000</mtu>
  <ip-address>192.168.1.1</ip-address>
</interface>
```

These operations modify the in-memory element tree.

They do not automatically modify the original XML file or network device configuration.

---

## Generating XML

ElementTree can generate XML documents from scratch.

Two particularly important functions are:

| Function | Purpose |
|---|---|
| `ET.Element()` | Create a new element |
| `ET.SubElement()` | Create a new element and append it to a parent |

For example:

```python
import xml.etree.ElementTree as ET

root = ET.Element("device")

hostname = ET.SubElement(root, "hostname")
hostname.text = "R1"

management_ip = ET.SubElement(root, "management_ip")
management_ip.text = "192.168.1.1"

interfaces = ET.SubElement(root, "interfaces")

interface = ET.SubElement(interfaces, "interface")
interface.set("name", "GigabitEthernet1")

ET.SubElement(interface, "enabled").text = "true"
ET.SubElement(interface, "mtu").text = "1500"
```

This creates the following element tree in memory:

```text
device
 |
 +-- hostname: R1
 |
 +-- management_ip: 192.168.1.1
 |
 +-- interfaces
      |
      +-- interface [name="GigabitEthernet1"]
           |
           +-- enabled: true
           |
           +-- mtu: 1500
```

Attributes can also be specified when creating an element:

```python
interface = ET.SubElement(
    interfaces,
    "interface",
    {"name": "GigabitEthernet1"}
)
```

### Serializing XML to a String

The `ET.tostring()` function serializes an element and its descendants into XML.

```python
xml_data = ET.tostring(root, encoding="unicode")

print(xml_data)
print(type(xml_data))
```

Output:

```text
<device><hostname>R1</hostname><management_ip>192.168.1.1</management_ip><interfaces><interface name="GigabitEthernet1"><enabled>true</enabled><mtu>1500</mtu></interface></interfaces></device>
<class 'str'>
```

By default, `ET.tostring()` returns a `bytes` object.

Specifying `encoding="unicode"` returns a Python string instead.

### Formatting XML Output

The `ET.indent()` function formats an XML element tree using indentation and line breaks.

```python
ET.indent(root, space="  ")

print(ET.tostring(root, encoding="unicode"))
```

Output:

```xml
<device>
  <hostname>R1</hostname>
  <management_ip>192.168.1.1</management_ip>
  <interfaces>
    <interface name="GigabitEthernet1">
      <enabled>true</enabled>
      <mtu>1500</mtu>
    </interface>
  </interfaces>
</device>
```

The `ET.indent()` function modifies whitespace in the element tree itself.

It was introduced in Python 3.9.

### Writing XML to a File

To write an element tree to a file, create an `ElementTree` object and use its `write()` method.

```python
tree = ET.ElementTree(root)

tree.write(
    "device.xml",
    encoding="utf-8",
    xml_declaration=True
)
```

The resulting file contains:

```xml
<?xml version='1.0' encoding='utf-8'?>
<device>
  <hostname>R1</hostname>
  <management_ip>192.168.1.1</management_ip>
  <interfaces>
    <interface name="GigabitEthernet1">
      <enabled>true</enabled>
      <mtu>1500</mtu>
    </interface>
  </interfaces>
</device>
```

---

## Generating XML with Namespaces

For simple NETCONF and RESTCONF requests, XML can be constructed directly using multiline Python strings.

For example:

```python
hostname = "R1"

payload = f"""
<native xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-native">
  <hostname>{hostname}</hostname>
</native>
"""

print(payload)
```

This approach is convenient when the required XML structure is known in advance.

However, inserting arbitrary text directly into XML can result in malformed XML if the text contains special characters such as `&` or `<`.

ElementTree automatically escapes these characters when serializing element text.

For example:

```python
import xml.etree.ElementTree as ET

uri = "http://cisco.com/ns/yang/Cisco-IOS-XE-native"

ET.register_namespace("", uri)

root = ET.Element(f"{{{uri}}}native")

ET.SubElement(root, f"{{{uri}}}hostname").text = "R1"

ET.indent(root, space="  ")

print(ET.tostring(root, encoding="unicode"))
```

Output:

```xml
<native xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-native">
  <hostname>R1</hostname>
</native>
```

The namespace URI is specified using Clark notation:

```text
{namespace-uri}local-name
```

The `ET.register_namespace()` function controls the prefix used when serializing namespaced elements.

An empty prefix (`""`) specifies the default namespace.

For CCIE EI, focus primarily on interpreting and parsing namespaced XML. Constructing complex namespaced element trees programmatically is a lower priority.

---

## Handling XML Parsing Errors

Malformed XML causes ElementTree to raise a `ParseError` exception.

For example:

```python
import xml.etree.ElementTree as ET

xml_data = "<hostname>R1</Hostname>"

try:
    root = ET.fromstring(xml_data)
except ET.ParseError as error:
    print(f"XML parsing failed: {error}")
```

A parsing error occurs because the start and end tags do not match.

Note that successfully parsing an XML document does not guarantee that its contents conform to the requirements of a YANG model.

---

## ElementTree Reference

The following table summarizes the most important ElementTree functions, methods, and attributes for CCIE EI.

| Function, Method, or Attribute | Purpose |
|---|---|
| `ET.fromstring()` | Parse an XML string |
| `ET.parse()` | Parse an XML file |
| `tree.getroot()` | Return the root element |
| `element.tag` | Access the element name |
| `element.text` | Access element text |
| `element.attrib` | Access the attribute dictionary |
| `element.get()` | Retrieve an attribute value |
| `element.set()` | Add or modify an attribute |
| `element.find()` | Find the first matching element |
| `element.findall()` | Find all matching elements |
| `element.findtext()` | Retrieve the text of the first matching element |
| `element.iter()` | Iterate over elements throughout a subtree |
| `element.remove()` | Remove a child element |
| `ET.Element()` | Create an element |
| `ET.SubElement()` | Create and append a child element |
| `ET.tostring()` | Serialize an element tree |
| `ET.indent()` | Pretty-print an element tree |
| `ET.ElementTree()` | Create an ElementTree object |
| `tree.write()` | Write XML to a file |
| `ET.ParseError` | Exception raised when XML parsing fails |

---

## Practice Exercises

### Exercise 1: Parse and Extract XML Data

Create a Python script containing the following XML data:

```xml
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
      <name>Loopback0</name>
      <enabled>true</enabled>
      <mtu>1514</mtu>
    </interface>
  </interfaces>
</device>
```

Perform the following tasks:

1. Parse the XML string.
2. Display the hostname.
3. Display the platform attribute.
4. Iterate over all interface elements.
5. Display the name and MTU of each enabled interface.
6. Calculate the combined MTU of all enabled interfaces.

Expected output:

```text
Hostname: R1
Platform: iosxe

Enabled interfaces:
GigabitEthernet1: 1500
Loopback0: 1514

Combined MTU: 3014
```

<details>
<summary>Show Solution</summary>

```python
import xml.etree.ElementTree as ET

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
      <name>Loopback0</name>
      <enabled>true</enabled>
      <mtu>1514</mtu>
    </interface>
  </interfaces>
</device>
"""

root = ET.fromstring(xml_data)

print(f"Hostname: {root.findtext('hostname')}")
print(f"Platform: {root.get('platform')}")

total_mtu = 0

print("\nEnabled interfaces:")

for interface in root.findall(".//interface"):
    if interface.findtext("enabled") == "true":
        name = interface.findtext("name")
        mtu = int(interface.findtext("mtu"))

        print(f"{name}: {mtu}")
        total_mtu += mtu

print(f"\nCombined MTU: {total_mtu}")
```

</details>

### Exercise 2: Modify and Serialize XML

Create a Python script containing the following XML data:

```xml
<interface name="GigabitEthernet1">
  <description>Old Description</description>
  <mtu>1500</mtu>
  <enabled>true</enabled>
</interface>
```

Perform the following tasks:

1. Parse the XML string.
2. Change the `name` attribute to `GigabitEthernet2`.
3. Change the description to `WAN Interface`.
4. Change the MTU to `9000`.
5. Add an `ip-address` child element containing `192.168.1.1`.
6. Remove the `enabled` element.
7. Display the modified XML using two-space indentation.

Expected output:

```xml
<interface name="GigabitEthernet2">
  <description>WAN Interface</description>
  <mtu>9000</mtu>
  <ip-address>192.168.1.1</ip-address>
</interface>
```

<details>
<summary>Show Solution</summary>

```python
import xml.etree.ElementTree as ET

xml_data = """
<interface name="GigabitEthernet1">
  <description>Old Description</description>
  <mtu>1500</mtu>
  <enabled>true</enabled>
</interface>
"""

root = ET.fromstring(xml_data)

root.set("name", "GigabitEthernet2")

root.find("description").text = "WAN Interface"
root.find("mtu").text = "9000"

ET.SubElement(root, "ip-address").text = "192.168.1.1"

root.remove(root.find("enabled"))

ET.indent(root, space="  ")

print(ET.tostring(root, encoding="unicode"))
```

</details>

### Exercise 3: Generate XML from Python Data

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

1. Create a root element named `devices`.
2. Iterate over the list of dictionaries.
3. Create a `device` child element for each dictionary.
4. Create `hostname` and `address` child elements for each device.
5. Format and display the generated XML.
6. Write the XML to a file named `devices.xml`, including an XML declaration.
7. Parse the generated file and display the hostnames.

Expected XML output:

```xml
<devices>
  <device>
    <hostname>R1</hostname>
    <address>192.168.1.1</address>
  </device>
  <device>
    <hostname>R2</hostname>
    <address>192.168.1.2</address>
  </device>
</devices>
```

Expected hostname output:

```text
R1
R2
```

<details>
<summary>Show Solution</summary>

```python
import xml.etree.ElementTree as ET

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

root = ET.Element("devices")

for device in devices:
    element = ET.SubElement(root, "device")

    ET.SubElement(element, "hostname").text = device["hostname"]
    ET.SubElement(element, "address").text = device["address"]

ET.indent(root, space="  ")

print(ET.tostring(root, encoding="unicode"))

tree = ET.ElementTree(root)

tree.write(
    "devices.xml",
    encoding="utf-8",
    xml_declaration=True
)

tree = ET.parse("devices.xml")
root = tree.getroot()

for hostname in root.findall("device/hostname"):
    print(hostname.text)
```

</details>

---

## References

- [Python xml.etree.ElementTree Module](https://docs.python.org/3/library/xml.etree.elementtree.html)
- [Python ElementTree: XPath Support](https://docs.python.org/3/library/xml.etree.elementtree.html#xpath-support)
- [Python ElementTree: Parsing XML with Namespaces](https://docs.python.org/3/library/xml.etree.elementtree.html#parsing-xml-with-namespaces)