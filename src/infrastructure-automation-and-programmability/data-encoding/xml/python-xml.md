# Parsing and Generating XML with Python

Python provides the `xml.etree.ElementTree` module for processing XML data.

The module is part of the Python standard library and is commonly imported using the alias `ET`:

```python
import xml.etree.ElementTree as ET
```

Unlike the `json` module, which converts structured data into Python dictionaries and lists, ElementTree represents XML as a hierarchy of `Element` objects.

---

## Parsing XML

| Function | Purpose | Return Type |
|---|---|---|
| `ET.fromstring()` | Parse XML from a string | `Element` |
| `ET.parse()` | Parse XML from a file | `ElementTree` |

### Parsing XML Strings

```python
import xml.etree.ElementTree as ET

xml_data = """
<device>
  <hostname>R1</hostname>
  <management_ip>192.168.1.1</management_ip>
</device>
"""

root = ET.fromstring(xml_data)
```

The `ET.fromstring()` function returns an `Element` object representing the root element and containing its descendants.

### Parsing XML Files

```python
import xml.etree.ElementTree as ET

tree = ET.parse("device.xml")
root = tree.getroot()
```

The `ET.parse()` function returns an `ElementTree` object.

The `getroot()` method returns the root element as an `Element` object.

Unlike `json.load()`, `ET.parse()` can accept a filename directly without requiring the file to be explicitly opened using `open()`.

---

## Element Objects

Some important attributes and methods of an `Element` object include:

| Attribute or Method | Purpose |
|---|---|
| `.tag` | Stores the element's name |
| `.text` | Stores the element's text before its first child, or `None` |
| `.attrib` | Stores a dictionary of XML attributes |
| `get()` | Retrieves an individual XML attribute |

For example:

```python
element = ET.fromstring(
    '<interface name="GigabitEthernet1">up</interface>'
)

print(element.tag)
print(element.text)
print(element.attrib)
print(element.get("name"))
```

Output:

```text
interface
up
{'name': 'GigabitEthernet1'}
GigabitEthernet1
```

---

## Finding Elements

The following methods locate elements using XPath-style expressions:

| Method | Purpose |
|---|---|
| `find()` | Returns the first matching element, or `None` |
| `findall()` | Returns a list of all matching elements |
| `findtext()` | Returns the text of the first matching element |

Consider the following XML data:

```python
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

### find()

Find the `hostname` element and display its text:

```python
hostname = root.find("hostname")

print(hostname.text)
```

Output:

```text
R1
```

### findtext()

If only the text content is required, use `findtext()`:

```python
print(root.findtext("hostname"))
```

Output:

```text
R1
```

### findall()

Find all `interface` elements and iterate over them:

```python
for interface in root.findall("interfaces/interface"):
    print(interface.findtext("name"))
```

Output:

```text
GigabitEthernet1
GigabitEthernet2
```

Descendant searches and predicates can also be used.

For example, display the names of enabled interfaces:

```python
for interface in root.findall(".//interface[enabled='true']"):
    print(interface.findtext("name"))
```

Output:

```text
GigabitEthernet1
```

ElementTree supports a limited subset of XPath syntax.

Search paths are relative to the current element, so the name of the current element should not be included at the beginning of the path.

See [XPath Expressions](xpath.md) for more information.

---

## Missing Elements

If `find()` cannot locate a matching element, it returns `None`.

Attempting to access `.text` on `None` raises an `AttributeError`.

Check whether the element exists before accessing it:

```python
description = root.find("description")

if description is not None:
    print(description.text)
```

Alternatively, specify a default return value using `findtext()`:

```python
print(root.findtext("description", default="N/A"))
```

Output:

```text
N/A
```

---

## XML Values and Python Data Types

Unlike JSON decoding, XML parsing does not automatically convert text into numeric or Boolean values.

For example, the text of the following XML elements is represented as Python strings:

```xml
<mtu>1500</mtu>
<enabled>true</enabled>
```

Convert the values when necessary:

```python
interface = root.find(".//interface")

mtu = int(interface.findtext("mtu"))
enabled = interface.findtext("enabled") == "true"
```

Do not use `bool()` to convert XML text containing `true` or `false`.

For example:

```python
bool("false")
```

Returns `True` because the string is not empty.

---

## Parsing XML with Namespaces

When parsing namespaced XML, the namespace of each element must be accounted for in search expressions.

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

Create a namespace dictionary mapping prefixes to namespace URIs:

```python
namespaces = {
    "nc": "urn:ietf:params:xml:ns:netconf:base:1.0",
    "ios": "http://cisco.com/ns/yang/Cisco-IOS-XE-native"
}
```

Use the prefixes in the search expression and pass the dictionary using the `namespaces` keyword argument:

```python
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

The prefixes in the namespace dictionary are arbitrary aliases. They do not need to appear in the original XML document.

The `namespaces` keyword argument can be used with `find()`, `findall()`, and `findtext()`.

```python
root.find("nc:data", namespaces=namespaces)

root.findall(".//ios:hostname", namespaces=namespaces)

root.findtext(".//ios:hostname", namespaces=namespaces)
```

If a search unexpectedly returns `None`, check whether the XML elements belong to a namespace.

---

## Generating XML Payloads

For simple NETCONF and RESTCONF requests, XML payloads can be constructed directly using multiline Python strings.

Use an f-string to insert variable values into the XML.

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

Output:

```xml
<native xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-native">
  <hostname>R1</hostname>
</native>
```

The resulting string can be used as an XML payload in an API request.

This approach is particularly convenient when the required XML structure is known in advance.

Be aware that values containing special XML characters, such as `&` and `<`, must be escaped before being inserted into XML text.

---

## Handling XML Parsing Errors

If an XML document is not well-formed, ElementTree raises an `ET.ParseError` exception.

For example:

```python
xml_data = "<hostname>R1</Hostname>"

try:
    root = ET.fromstring(xml_data)
except ET.ParseError as error:
    print(f"XML parsing failed: {error}")
```

Successfully parsing XML does not guarantee that its contents conform to the requirements of the underlying YANG model.

---

## Practice Exercises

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

## References

- [Python xml.etree.ElementTree Module](https://docs.python.org/3/library/xml.etree.elementtree.html)
- [Python ElementTree: XPath Support](https://docs.python.org/3/library/xml.etree.elementtree.html#xpath-support)
- [Python ElementTree: Parsing XML with Namespaces](https://docs.python.org/3/library/xml.etree.elementtree.html#parsing-xml-with-namespaces)