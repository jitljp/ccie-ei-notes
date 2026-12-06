# 5.1.b XML

**XML (Extensible Markup Language)** is a text-based markup language used to represent, store, and exchange structured data.

XML represents data using named elements arranged in a hierarchical structure.

Unlike HTML, which uses predefined tags to describe web pages, XML allows applications to define their own tags according to the data being represented.

XML is particularly important in network automation because it is the data encoding format used by NETCONF. It is also supported by RESTCONF.

---

## XML Structure

XML represents data using elements, attributes, and text content.

For example, the following XML document represents information about a network device:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<device>
  <hostname>R1</hostname>
  <management_ip>192.168.1.1</management_ip>
  <platform>iosxe</platform>
  <reachable>true</reachable>
  <interfaces>
    <interface>
      <name>GigabitEthernet1</name>
      <mtu>1500</mtu>
      <enabled>true</enabled>
    </interface>
    <interface>
      <name>GigabitEthernet2</name>
      <mtu>1500</mtu>
      <enabled>false</enabled>
    </interface>
  </interfaces>
</device>
```

This example contains:

- An optional XML declaration specifying the XML version and character encoding.
- A root element named `device`.
- Child elements representing device information.
- An `interfaces` element containing multiple `interface` elements.
- Text content representing individual values.

XML elements typically consist of a start tag, content, and an end tag.

```xml
<hostname>R1</hostname>
```

- Start tag: `<hostname>`
- Text content: `R1`
- End tag: `</hostname>`

Elements can contain other elements, allowing complex hierarchical data structures to be represented.

---

## XML Characteristics

Some important characteristics of XML include:

- **Text-based:** XML represents information as text rather than as a binary format.
- **Language-independent:** XML can be generated and processed by applications written in different programming languages.
- **Human-readable:** Descriptive element names help identify the meaning of data.
- **Machine-readable:** Applications can parse XML using standardized syntax rules.
- **Hierarchical:** Elements can contain other elements.
- **Extensible:** Applications can define their own element and attribute names.
- **Case-sensitive:** Element and attribute names are case-sensitive.
- **Namespace support:** XML namespaces distinguish names defined by different applications and data models.
- **Comment support:** XML supports comments.

XML documents are commonly stored in files with the `.xml` filename extension.

XML can also be transmitted directly between applications without being stored in a file.

---

## XML Tree Structure

An XML document can be represented as a tree of elements.

For example:

```xml
<device>
  <hostname>R1</hostname>
  <interfaces>
    <interface>
      <name>GigabitEthernet1</name>
      <enabled>true</enabled>
    </interface>
    <interface>
      <name>GigabitEthernet2</name>
      <enabled>false</enabled>
    </interface>
  </interfaces>
</device>
```

The corresponding element tree is:

```text
device
├── hostname: R1
└── interfaces
    ├── interface
    │   ├── name: GigabitEthernet1
    │   └── enabled: true
    └── interface
        ├── name: GigabitEthernet2
        └── enabled: false
```

Some important terminology includes:

| Term | Description |
|---|---|
| Root element | The single outermost element of an XML document |
| Parent element | An element that directly contains another element |
| Child element | An element directly contained within another element |
| Sibling elements | Elements that share the same parent |
| Ancestor element | An element located above another element in the tree |
| Descendant element | An element located below another element in the tree |

Understanding this hierarchical structure is important when navigating XML documents using Python or XPath expressions.

---

## XML vs. JSON

Both XML and JSON can represent structured data.

However, they use different syntax and organize information differently.

### JSON Representation

```json
{
  "hostname": "R1",
  "interfaces": [
    {
      "name": "GigabitEthernet1",
      "mtu": 1500,
      "enabled": true
    },
    {
      "name": "GigabitEthernet2",
      "mtu": 1500,
      "enabled": false
    }
  ]
}
```

### XML Representation

```xml
<device>
  <hostname>R1</hostname>
  <interfaces>
    <interface>
      <name>GigabitEthernet1</name>
      <mtu>1500</mtu>
      <enabled>true</enabled>
    </interface>
    <interface>
      <name>GigabitEthernet2</name>
      <mtu>1500</mtu>
      <enabled>false</enabled>
    </interface>
  </interfaces>
</device>
```

Although the two documents use different syntax, they represent equivalent device information.

Some important differences include:

| Characteristic | JSON | XML |
|---|---|---|
| Primary structure | Objects and arrays | Elements and attributes |
| Hierarchical data | Supported | Supported |
| Explicit arrays | Supported | Not supported |
| Native numeric values | Supported | Not supported |
| Native Boolean values | Supported | Not supported |
| Native null values | Supported | Not supported |
| Comments | Not supported | Supported |
| Namespaces | No native namespace mechanism | Supported |
| Verbosity | Generally lower | Generally higher |

XML typically represents collections using repeated elements rather than explicit arrays.

XML itself does not distinguish between strings, integers, and Boolean values in element text.

For example:

```xml
<mtu>1500</mtu>
<enabled>true</enabled>
```

The values `1500` and `true` are text content.

An XML parser such as Python's `xml.etree.ElementTree` returns these values as strings.

An external schema or data model, such as a YANG model, can define the intended data types of these values.

---

## XML in Network Automation

XML is particularly relevant to model-driven network automation.

Some examples include:

| Technology | Application of XML |
|---|---|
| NETCONF | Encoding RPC requests, replies, configuration data, and notifications |
| RESTCONF | Representing YANG-modeled configuration and operational data |
| YANG | Providing an XML encoding of data defined by YANG models |
| XPath | Selecting elements and other nodes within XML documents |
| Python automation scripts | Generating XML requests and processing XML responses |

### XML and NETCONF

**NETCONF (Network Configuration Protocol)** uses XML to encode protocol messages and the data exchanged between clients and network devices.

For example, the following NETCONF RPC requests the contents of a device's running configuration datastore:

```xml
<rpc message-id="101"
     xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <get-config>
    <source>
      <running/>
    </source>
  </get-config>
</rpc>
```

The device returns an XML-encoded RPC reply.

The following is a simplified, illustrative response containing hostname configuration:

```xml
<rpc-reply message-id="101"
           xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <data>
    <native xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-native">
      <hostname>R1</hostname>
    </native>
  </data>
</rpc-reply>
```

An automation script can parse the response and extract the hostname.

```text
+--------------------+
|   Python Script    |
+---------+----------+
          |
          | XML RPC Request
          v
+--------------------+
|   Network Device   |
+---------+----------+
          |
          | XML RPC Reply
          v
+--------------------+
|   Python Script    |
|   Hostname: R1     |
+--------------------+
```

NETCONF operations and Python-based NETCONF automation are covered in subsequent sections.

### XML and RESTCONF

Unlike NETCONF, RESTCONF supports both XML and JSON encodings of YANG-modeled data.

For example, RESTCONF might return the following XML data:

```xml
<hostname xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-native">
  R1
</hostname>
```

Or the equivalent JSON data:

```json
{
  "Cisco-IOS-XE-native:hostname": "R1"
}
```

When XML data is exchanged through HTTP, a commonly used media type is:

```text
application/xml
```

RESTCONF defines a more specific media type for XML-encoded YANG data:

```text
application/yang-data+xml
```

For example, a RESTCONF client can request XML-encoded data using the following HTTP header:

```text
Accept: application/yang-data+xml
```

When sending an XML-encoded RESTCONF request body, the client can specify:

```text
Content-Type: application/yang-data+xml
```

---

## XML and YANG

XML and YANG serve different purposes.

- **YANG** is a data modeling language that defines the structure, data types, relationships, and constraints of data.
- **XML** is a format used to encode and exchange that data.

For example, a YANG model might define a leaf named `mtu` with an unsigned integer data type.

The corresponding XML representation might be:

```xml
<mtu>1500</mtu>
```

XML defines how the value is represented.

YANG defines what the value represents and which values are permitted.

```text
+----------------------+
|      YANG Model      |
| Defines the data     |
+----------+-----------+
           |
           v
+----------------------+
|    XML or JSON       |
| Represents the data  |
+----------+-----------+
           |
           v
+----------------------+
|   NETCONF/RESTCONF   |
| Exchanges the data   |
+----------------------+
```

NETCONF uses XML, whereas RESTCONF supports both XML and JSON.

---

## XML Namespaces

XML namespaces distinguish element and attribute names defined by different applications or data models.

For example, two different YANG modules might define an element named `interfaces`.

Without namespaces, it could be difficult to determine which module an element belongs to.

Namespaces can be declared using the `xmlns` attribute:

```xml
<interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
</interfaces>
```

Namespaces are especially important when working with NETCONF and YANG-modeled XML data.

They also affect how elements are located when parsing XML documents with Python.

XML namespaces are covered in greater detail in [XML Namespaces](namespaces.md).

---

## XPath

**XPath (XML Path Language)** is an expression language used to select nodes within XML documents.

For example, consider the following XML document:

```xml
<device>
  <hostname>R1</hostname>
  <interfaces>
    <interface>
      <name>GigabitEthernet1</name>
    </interface>
    <interface>
      <name>GigabitEthernet2</name>
    </interface>
  </interfaces>
</device>
```

The following XPath expression selects the `hostname` element:

```text
/device/hostname
```

The following XPath expression selects the `name` elements of all interfaces:

```text
/device/interfaces/interface/name
```

XPath is relevant to network automation because it can be used to:

- Locate specific elements within XML documents.
- Extract information from XML responses.
- Select specific data using NETCONF XPath filters, if supported by the server.

XPath expressions are covered in greater detail in [XPath Expressions](xpath.md).

---

## XML and Python

Python provides the `xml.etree.ElementTree` module as part of its standard library.

No additional package installation is required.

```python
import xml.etree.ElementTree as ET
```

The module provides functionality for:

- Parsing XML strings.
- Reading XML files.
- Navigating XML element trees.
- Extracting element text and attributes.
- Creating and modifying XML elements.
- Generating XML strings and files.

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

print(root.find("hostname").text)
print(root.find("management_ip").text)
```

Output:

```text
R1
192.168.1.1
```

Unlike Python's `json` module, `ElementTree` does not automatically convert structured data into dictionaries and lists.

Instead, it represents XML data as a hierarchy of `Element` objects.

```text
JSON Document
      |
      v
Python Dictionaries and Lists
```

```text
XML Document
      |
      v
Tree of Element Objects
```

Python-based XML processing is covered in greater detail in [Parsing and Generating XML with Python](python-xml.md).

---

## CCIE EI Learning Objectives

CCIE EI candidates should be comfortable performing the following tasks:

- Reading and interpreting XML documents.
- Identifying elements, attributes, and text content.
- Understanding XML document hierarchy.
- Writing syntactically valid XML documents.
- Recognizing and correcting common XML syntax errors.
- Understanding default and prefixed XML namespaces.
- Reading and writing basic XPath expressions.
- Parsing XML strings and files using Python.
- Extracting information from XML element trees.
- Generating and modifying XML data.
- Interpreting XML-encoded NETCONF and RESTCONF messages.

The following pages develop these skills:

- [XML Elements, Attributes, and Document Structure](syntax.md)
- [XML Namespaces](namespaces.md)
- [XPath Expressions](xpath.md)
- [Parsing and Generating XML with Python](python-xml.md)

---

## References

- [W3C: Extensible Markup Language (XML) 1.0](https://www.w3.org/TR/xml/)
- [W3C: Namespaces in XML 1.0](https://www.w3.org/TR/xml-names/)
- [RFC 6241: Network Configuration Protocol (NETCONF)](https://www.rfc-editor.org/rfc/rfc6241)
- [RFC 7950: The YANG 1.1 Data Modeling Language](https://www.rfc-editor.org/rfc/rfc7950)
- [RFC 8040: RESTCONF Protocol](https://www.rfc-editor.org/rfc/rfc8040)
- [Python xml.etree.ElementTree Module](https://docs.python.org/3/library/xml.etree.elementtree.html)