# XPath Expressions

**XPath (XML Path Language)** is an expression language used to select nodes within XML documents.

XPath is relevant to network automation for two primary reasons:

- Selecting and extracting information from XML documents using Python.
- Filtering configuration and operational data in NETCONF requests.

---

## Basic XPath Syntax

XPath uses path expressions to navigate the hierarchical structure of XML documents.

Consider the following XML document, which is used in the examples throughout this page:

```xml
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
```

Some common XPath syntax includes:

| Syntax | Description |
|---|---|
| `/` | Separates elements in a path; at the beginning, starts from the document root |
| `//` | Selects matching nodes at any depth within the specified scope |
| `.` | Selects the current node |
| `..` | Selects the parent of the current node |
| `*` | Matches any element name |
| `@` | Selects an attribute |
| `[]` | Specifies a predicate used to filter matching nodes |

---

## Absolute and Relative Paths

An XPath expression can specify an absolute or relative path.

### Absolute Paths

An **absolute path** begins with `/` and starts from the root of the XML document.

For example:

```xpath
/device/hostname
```

Selects:

```xml
<hostname>R1</hostname>
```

The following expression selects the `name` elements of all interfaces:

```xpath
/device/interfaces/interface/name
```

Selected elements:

```xml
<name>GigabitEthernet1</name>
<name>GigabitEthernet2</name>
```

### Relative Paths

A **relative path** does not begin with `/` and is evaluated relative to the current context node.

For example, if the current node is the `device` element:

```xpath
interfaces/interface/name
```

Selects the same two `name` elements.

Relative paths are particularly common when processing XML with Python's `xml.etree.ElementTree` module.

---

## Descendant Selection

The `//` syntax can be used to locate matching elements without specifying every intermediate element in the hierarchy.

For example:

```xpath
//name
```

Selects all `name` elements in the document.

The following expression selects all `interface` elements in the document:

```xpath
//interface
```

When searching relative to the current element, use `.//`.

For example:

```xpath
.//name
```

Selects all descendant `name` elements of the current element.

Although descendant searches are convenient, specifying the complete path can avoid unintentionally selecting unrelated elements with the same name.

---

## Wildcards

The `*` wildcard matches any element name.

For example:

```xpath
/device/*
```

Selects all immediate child elements of `device`:

- `hostname`
- `interfaces`

The following expression selects all immediate child elements of every `interface` element:

```xpath
//interface/*
```

---

## Predicates

A **predicate** filters the nodes selected by an XPath expression.

Predicates are enclosed in square brackets (`[]`).

### Filtering by Child Element Value

The following expression selects the `interface` element whose `name` child element contains `GigabitEthernet1`:

```xpath
/device/interfaces/interface[name='GigabitEthernet1']
```

Selected element:

```xml
<interface>
  <name>GigabitEthernet1</name>
  <enabled>true</enabled>
  <mtu>1500</mtu>
</interface>
```

The following expression selects the names of all enabled interfaces:

```xpath
/device/interfaces/interface[enabled='true']/name
```

Selected element:

```xml
<name>GigabitEthernet1</name>
```

### Filtering by Position

Predicates can select elements according to their position.

For example:

```xpath
/device/interfaces/interface[1]
```

Selects the first `interface` element.

```xpath
/device/interfaces/interface[2]
```

Selects the second `interface` element.

Unlike Python lists, XPath positions start at **1**, not 0.

---

## Attributes

The `@` symbol selects an attribute.

Consider the following XML document:

```xml
<interfaces>
  <interface name="GigabitEthernet1" enabled="true"/>
  <interface name="GigabitEthernet2" enabled="false"/>
</interfaces>
```

The following expression selects the `name` attributes of all interfaces:

```xpath
/interfaces/interface/@name
```

Selected attribute values:

```text
GigabitEthernet1
GigabitEthernet2
```

Attributes can also be used in predicates.

For example:

```xpath
/interfaces/interface[@enabled='true']
```

Selects:

```xml
<interface name="GigabitEthernet1" enabled="true"/>
```

Note that Python's ElementTree supports attribute-based predicates, but does not support directly selecting attributes using `/@attribute`. Instead, attributes are accessed using the `get()` method or the `attrib` dictionary.

---

## XPath and XML Namespaces

XPath expressions must account for the namespaces of XML elements.

Consider the following XML document:

```xml
<interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
  <interface>
    <name>GigabitEthernet1</name>
    <enabled>true</enabled>
  </interface>
</interfaces>
```

An unprefixed XPath 1.0 expression such as the following does not select the namespaced elements:

```xpath
/interfaces/interface/name
```

Instead, a namespace prefix can be associated with the namespace URI and used in the expression.

For example, assuming `if` is associated with `urn:ietf:params:xml:ns:yang:ietf-interfaces`:

```xpath
/if:interfaces/if:interface/if:name
```

The prefix used in the XPath expression does not need to match a prefix used in the XML document.

It must be associated with the correct namespace URI in the XPath evaluation context.

---

## XPath in Python

Python's `xml.etree.ElementTree` module supports a limited subset of XPath syntax.

Two commonly used methods are:

| Method | Description |
|---|---|
| `find()` | Returns the first matching element, or `None` if no match exists |
| `findall()` | Returns a list of all matching elements |

For example:

```python
import xml.etree.ElementTree as ET

xml_data = """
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
"""

root = ET.fromstring(xml_data)

hostname = root.find("hostname")
print(hostname.text)

for name in root.findall("interfaces/interface/name"):
    print(name.text)
```

Output:

```text
R1
GigabitEthernet1
GigabitEthernet2
```

Predicates can also be used:

```python
for name in root.findall(".//interface[enabled='true']/name"):
    print(name.text)
```

Output:

```text
GigabitEthernet1
```

### Full XPath vs. ElementTree

ElementTree does not implement the complete XPath language.

Some differences include:

| Operation | XPath 1.0 | ElementTree |
|---|---|---|
| Absolute path | `/device/hostname` | Not supported by `Element.find()` |
| Relative path | `interfaces/interface` | Supported |
| Descendant search | `.//interface` | Supported |
| Attribute predicate | `interface[@enabled='true']` | Supported |
| Child value predicate | `interface[enabled='true']` | Supported |
| Position predicate | `interface[1]` | Supported |
| Attribute selection | `interface/@name` | Not supported |
| Text selection | `hostname/text()` | Not supported |

When using ElementTree, the root element returned by `ET.fromstring()` is already the current element.

Therefore, do not include the root element's name at the beginning of a relative search path.

For example:

```python
root.find("hostname")
```

Rather than:

```python
root.find("device/hostname")
```

Python-based XML processing is covered in greater detail in [Parsing and Generating XML with Python](python-xml.md).

---

## XPath in NETCONF

NETCONF supports two types of filters for retrieving configuration and operational data:

- **Subtree filtering:** Uses an XML structure to specify the requested data.
- **XPath filtering:** Uses an XPath expression to specify the requested data.

Subtree filtering is supported by all NETCONF servers.

XPath filtering requires the server to advertise the `:xpath` capability.

For example, the following NETCONF request retrieves the configuration of `GigabitEthernet1` using an XPath filter:

```xml
<rpc message-id="101"
     xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <get-config>
    <source>
      <running/>
    </source>
    <filter
      xmlns:if="urn:ietf:params:xml:ns:yang:ietf-interfaces"
      type="xpath"
      select="/if:interfaces/if:interface[if:name='GigabitEthernet1']"/>
  </get-config>
</rpc>
```

The following attributes define the filter:

| Attribute | Purpose |
|---|---|
| `type="xpath"` | Specifies XPath filtering |
| `select="..."` | Specifies the XPath expression |

The corresponding subtree filter is:

```xml
<filter type="subtree"
        xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
    <interface>
      <name>GigabitEthernet1</name>
    </interface>
  </interfaces>
</filter>
```

NETCONF filtering is covered in greater detail in subsequent sections.

---

## Practice Exercises

### Exercise 1: Write XPath Expressions

Consider the following XML document:

```xml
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
```

Write XPath expressions that select:

1. The `hostname` element.
2. All `interface` elements.
3. The `name` elements of all interfaces.
4. The first `interface` element.
5. The `interface` element whose name is `GigabitEthernet2`.
6. The `name` elements of all enabled interfaces.
7. The `mtu` element of `GigabitEthernet2`.

<details>
<summary>Solution</summary>

```xpath
/device/hostname
```

```xpath
/device/interfaces/interface
```

```xpath
/device/interfaces/interface/name
```

```xpath
/device/interfaces/interface[1]
```

```xpath
/device/interfaces/interface[name='GigabitEthernet2']
```

```xpath
/device/interfaces/interface[enabled='true']/name
```

```xpath
/device/interfaces/interface[name='GigabitEthernet2']/mtu
```

Other equivalent XPath expressions are also possible.

</details>

### Exercise 2: Extract XML Data with Python

Create a Python script containing the XML document from Exercise 1.

Use ElementTree and XPath-style expressions to print the following:

- The device hostname.
- The names of all interfaces.
- The names of enabled interfaces.
- The MTU of `GigabitEthernet2`.

Expected output:

```text
Hostname: R1
Interfaces:
GigabitEthernet1
GigabitEthernet2
Enabled interfaces:
GigabitEthernet1
GigabitEthernet2 MTU: 9000
```

<details>
<summary>Solution</summary>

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

print(f"Hostname: {root.find('hostname').text}")

print("Interfaces:")

for name in root.findall(".//interface/name"):
    print(name.text)

print("Enabled interfaces:")

for name in root.findall(".//interface[enabled='true']/name"):
    print(name.text)

mtu = root.find(".//interface[name='GigabitEthernet2']/mtu")

print(f"GigabitEthernet2 MTU: {mtu.text}")
```

</details>

---

## References

- [W3C: XML Path Language (XPath) Version 1.0](https://www.w3.org/TR/1999/REC-xpath-19991116/)
- [RFC 6241: Network Configuration Protocol (NETCONF)](https://www.rfc-editor.org/rfc/rfc6241)
- [Python ElementTree: XPath Support](https://docs.python.org/3/library/xml.etree.elementtree.html#xpath-support)