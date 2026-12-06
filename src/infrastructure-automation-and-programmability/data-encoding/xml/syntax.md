# XML Elements, Attributes, and Document Structure

XML represents structured data using elements, attributes, and text content organized into a hierarchical document structure.

Understanding XML syntax is important when constructing NETCONF requests, interpreting API responses, and processing XML data with Python.

---

## Elements

An XML **element** is a structural unit of an XML document.

An element typically consists of:

- A start tag.
- Content.
- An end tag.

For example:

```xml
<hostname>R1</hostname>
```

| Component | Example |
|---|---|
| Element name | `hostname` |
| Start tag | `<hostname>` |
| Content | `R1` |
| End tag | `</hostname>` |

The entire structure, including the tags and content, is referred to as an element.

An element can contain:

- Text content.
- Other elements.
- A combination of text and other elements.
- No content.

### Elements Containing Text

```xml
<hostname>R1</hostname>
<mtu>1500</mtu>
<enabled>true</enabled>
```

XML itself does not assign numeric or Boolean data types to element text.

For example, `1500` and `true` are both text content.

An external schema or data model, such as a YANG model, can define the intended data types of these values.

### Elements Containing Other Elements

An element can contain other elements:

```xml
<interface>
  <name>GigabitEthernet1</name>
  <description>WAN Interface</description>
  <mtu>1500</mtu>
  <enabled>true</enabled>
</interface>
```

The `interface` element contains four child elements.

Elements can be nested across multiple levels, allowing hierarchical data structures to be represented.

### Empty Elements

An element does not need to contain any content.

The following two representations are equivalent:

```xml
<description></description>
```

```xml
<description/>
```

The second representation uses an **empty-element tag**, also commonly referred to as a self-closing tag.

Empty elements are commonly encountered in NETCONF messages.

For example:

```xml
<source>
  <running/>
</source>
```

In this example, the presence of the `running` element indicates that the running configuration datastore is selected.

An empty element does not inherently represent a null value. Its meaning depends on the application or data model.

### Repeated Elements

Multiple elements with the same name can exist within a parent element.

For example:

```xml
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
```

Unlike JSON, XML does not provide an explicit array syntax.

Collections of related data are typically represented using repeated elements.

---

## Attributes

An XML **attribute** is a name-value pair specified within an element's start tag or empty-element tag.

For example:

```xml
<interface name="GigabitEthernet1" enabled="true">
  <mtu>1500</mtu>
</interface>
```

The `interface` element contains:

- An attribute named `name` with the value `GigabitEthernet1`.
- An attribute named `enabled` with the value `true`.
- A child element named `mtu` with the text content `1500`.

Attributes use the following syntax:

```text
attribute-name="value"
```

Multiple attributes are separated by whitespace.

### Attribute Syntax Rules

Attribute values must be enclosed in either single or double quotes.

Both of the following are valid:

```xml
<interface name="GigabitEthernet1"/>
```

```xml
<interface name='GigabitEthernet1'/>
```

The following is invalid because the attribute value is not quoted:

```xml
<interface name=GigabitEthernet1/>
```

Attribute names must be unique within an element.

The following is invalid:

```xml
<interface name="GigabitEthernet1" name="GigabitEthernet2"/>
```

The order of attributes within an element is not significant.

### Elements vs. Attributes

Information can often be represented using either child elements or attributes.

For example, the following representation uses child elements:

```xml
<interface>
  <name>GigabitEthernet1</name>
  <enabled>true</enabled>
</interface>
```

The following representation uses attributes:

```xml
<interface name="GigabitEthernet1" enabled="true"/>
```

Both representations convey similar information, but their XML structures are different.

| Characteristic | Child Elements | Attributes |
|---|---|---|
| Contain text values | Yes | Yes |
| Contain nested elements | Yes | No |
| Repeat the same name within a parent element | Yes | No |
| Represent complex hierarchical data | Yes | No |
| Preserve relative order | Yes | No |

Attributes are commonly used to provide identifiers, metadata, or additional information about an element.

Child elements are commonly used to represent the actual hierarchical data.

When working with an existing API or data model, the required structure determines whether information must be represented using elements or attributes.

For example, NETCONF typically uses attributes for protocol metadata and child elements for YANG-modeled data.

### Attributes in NETCONF

The following NETCONF request contains attributes:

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

- `message-id="101"` associates the RPC request with its corresponding reply.
- `xmlns="..."` declares the default XML namespace.

The `xmlns` declaration has a special purpose in XML and is covered in [XML Namespaces](namespaces.md).

Attributes can also specify NETCONF operations.

For example, the following XML fragment indicates that an interface's description should be deleted:

```xml
<description
  xmlns:nc="urn:ietf:params:xml:ns:netconf:base:1.0"
  nc:operation="delete"/>
```

The `nc:operation` attribute specifies the NETCONF configuration operation to perform.

---

## XML Document Structure

A complete XML document typically consists of:

- An optional XML declaration.
- A single root element.
- Elements nested within the root element.
- Optional comments.

For example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<device>
  <hostname>R1</hostname>
  <management_ip>192.168.1.1</management_ip>

  <!-- Device interfaces -->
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

### XML Declaration

An XML document can begin with an **XML declaration**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
```

The declaration provides information about the XML document.

| Field | Description |
|---|---|
| `version` | XML specification version |
| `encoding` | Character encoding used by the document |

The XML declaration is optional.

If included, it must appear at the beginning of the document.

XML fragments and XML documents exchanged through APIs frequently omit the declaration.

The XML declaration is not an XML element.

### Root Element

Every well-formed XML document must contain exactly one **root element**, also referred to as the document element.

All other elements must be contained within the root element.

For example:

```xml
<devices>
  <device>
    <hostname>R1</hostname>
  </device>
  <device>
    <hostname>R2</hostname>
  </device>
</devices>
```

The `devices` element is the root element.

The following is not a well-formed XML document because it contains two top-level elements:

```xml
<device>
  <hostname>R1</hostname>
</device>
<device>
  <hostname>R2</hostname>
</device>
```

Wrapping the two `device` elements in a single parent element resolves the problem.

### Element Relationships

Consider the following XML document:

```xml
<device>
  <hostname>R1</hostname>
  <interfaces>
    <interface>
      <name>GigabitEthernet1</name>
      <enabled>true</enabled>
    </interface>
  </interfaces>
</device>
```

The document can be represented as an element tree:

```text
device
 |
 +-- hostname: R1
 |
 +-- interfaces
      |
      +-- interface
           |
           +-- name: GigabitEthernet1
           |
           +-- enabled: true
```

Some important terminology includes:

| Term | Description |
|---|---|
| Root | The single outermost element |
| Parent | An element that directly contains another element |
| Child | An element directly contained within another element |
| Sibling | An element that shares the same parent as another element |
| Ancestor | A parent or other element higher in the hierarchy |
| Descendant | A child or other element lower in the hierarchy |

In this example:

- `device` is the root element.
- `device` is the parent of `hostname` and `interfaces`.
- `hostname` and `interfaces` are siblings.
- `interface` is a child of `interfaces`.
- `name` and `enabled` are descendants of `device`.

These relationships are important when navigating XML documents using XPath and Python.

---

## XML Syntax Rules

XML requires documents to follow specific syntax rules.

An XML document that follows these rules is referred to as **well-formed**.

### Matching Tags

Each start tag must have a corresponding end tag unless the element uses an empty-element tag.

Valid XML:

```xml
<hostname>R1</hostname>
```

Invalid XML:

```xml
<hostname>R1
```

Empty elements can use self-closing syntax:

```xml
<running/>
```

### Case Sensitivity

XML element and attribute names are case-sensitive.

The following are different element names:

```xml
<hostname>R1</hostname>
<Hostname>R1</Hostname>
<HOSTNAME>R1</HOSTNAME>
```

The following is invalid because the start and end tags do not match:

```xml
<hostname>R1</Hostname>
```

### Proper Nesting

XML elements must be properly nested.

Valid XML:

```xml
<device>
  <hostname>R1</hostname>
</device>
```

Invalid XML:

```xml
<device>
  <hostname>R1
</device>
</hostname>
```

An element must be closed before its parent element is closed.

### Element and Attribute Names

Some common rules for XML names include:

- Names are case-sensitive.
- Names cannot contain spaces.
- Names cannot begin with a digit.
- Names can contain letters, digits, underscores, hyphens, and periods, subject to XML naming rules.
- Colons are used to separate namespace prefixes from local names.

Examples:

| Valid Name | Invalid Name |
|---|---|
| `hostname` | `host name` |
| `interface-name` | `1interface` |
| `management_ip` | `management/ip` |
| `ipv6-address` | `ipv6 address` |

When working with network automation APIs, element names are typically defined by the API or its underlying YANG models.

---

## Whitespace and Formatting

Unlike YAML, XML does not use indentation to determine document hierarchy.

For example, the following compact XML:

```xml
<device><hostname>R1</hostname><mtu>1500</mtu></device>
```

Can be formatted for readability:

```xml
<device>
  <hostname>R1</hostname>
  <mtu>1500</mtu>
</device>
```

Both representations contain the same element hierarchy and data values.

However, unlike JSON, whitespace between and within XML elements can be preserved as text by an XML parser.

For example:

```xml
<description>WAN Interface</description>
```

And:

```xml
<description>  WAN Interface  </description>
```

Contain different text values.

Formatting XML using indentation and line breaks to improve readability is commonly referred to as **pretty-printing**.

---

## Special Characters and Entity References

Certain characters have special meanings in XML.

For example:

- `<` indicates the beginning of markup.
- `&` indicates the beginning of an entity or character reference.
- `"` and `'` can delimit attribute values.

These characters must be escaped when their literal use would conflict with XML syntax.

XML provides five predefined **entity references**:

| Entity Reference | Character |
|---|---|
| `&lt;` | `<` |
| `&gt;` | `>` |
| `&amp;` | `&` |
| `&quot;` | `"` |
| `&apos;` | `'` |

For example, the following XML is invalid:

```xml
<description>Research & Development</description>
```

The ampersand must be escaped:

```xml
<description>Research &amp; Development</description>
```

The decoded text content is:

```text
Research & Development
```

Another example:

```xml
<condition>utilization &lt; 80</condition>
```

The decoded text content is:

```text
utilization < 80
```

Entity references can also be used within attribute values:

```xml
<interface description="Connected to &quot;R2&quot;"/>
```

The decoded attribute value is:

```text
Connected to "R2"
```

When generating XML using an XML library, the library typically handles the necessary escaping automatically during serialization.

### CDATA Sections

A **CDATA (Character Data)** section allows text containing characters such as `<` and `&` to be included without escaping them individually.

For example:

```xml
<condition><![CDATA[utilization < 80 && enabled]]></condition>
```

The text content is:

```text
utilization < 80 && enabled
```

The equivalent representation using entity references is:

```xml
<condition>utilization &lt; 80 &amp;&amp; enabled</condition>
```

CDATA sections are not interpreted as nested XML markup.

They are primarily useful for representing text containing characters that would otherwise require escaping.

---

## Comments

Unlike JSON, XML supports comments.

XML comments use the following syntax:

```xml
<!-- Comment -->
```

For example:

```xml
<device>
  <!-- Management information -->
  <hostname>R1</hostname>
  <management_ip>192.168.1.1</management_ip>

  <!-- Interface configuration -->
  <interfaces>
    <interface>
      <name>GigabitEthernet1</name>
      <enabled>true</enabled>
    </interface>
  </interfaces>
</device>
```

Comments can span multiple lines:

```xml
<!--
This document contains
device configuration data.
-->
```

Comments are not part of the element text content.

Comments cannot contain the character sequence `--` and cannot be nested within other comments.

---

## Empty Elements vs. Missing Elements

An empty element is different from an element that does not exist.

For example:

```xml
<interface>
  <name>GigabitEthernet1</name>
  <description/>
</interface>
```

The `description` element exists but contains no text.

In the following example, the `description` element does not exist:

```xml
<interface>
  <name>GigabitEthernet1</name>
</interface>
```

This distinction can be important when working with network automation APIs.

Depending on the protocol, operation, and data model:

- An empty element might represent an empty string.
- An empty element might indicate the presence of a feature or option.
- An omitted element might indicate that no value was supplied or that an existing configuration should remain unchanged.

For example, YANG provides an `empty` data type that represents information through the presence or absence of a leaf.

A YANG leaf of type `empty` is represented in XML as an empty element when present.

The meaning of an empty element is therefore determined by the underlying data model rather than by XML itself.

---

## Well-Formed XML vs. Valid Data

A document can follow XML syntax rules without containing data that is acceptable to an application.

For example:

```xml
<interface>
  <name>GigabitEthernet1</name>
  <mtu>hello</mtu>
  <enabled>perhaps</enabled>
</interface>
```

This document is well-formed XML.

However, the values might violate the requirements of the underlying YANG model:

- `mtu` might be required to contain an unsigned integer.
- `enabled` might be required to contain a Boolean value.

There are two distinct types of requirements:

| Requirement | Description |
|---|---|
| XML syntax | Determines whether the document is well-formed XML |
| Data model constraints | Determine whether the represented data is acceptable to the application |

An XML parser can successfully parse the document even if its contents violate the requirements of a YANG model.

When troubleshooting NETCONF or RESTCONF requests, distinguish between malformed XML and data that violates model constraints.

---

## Practice Exercises

### Exercise 1: Identify XML Components

Consider the following XML document:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<devices>
  <device platform="iosxe">
    <hostname>R1</hostname>
    <management_ip>192.168.1.1</management_ip>
    <interfaces>
      <interface>
        <name>GigabitEthernet1</name>
        <enabled>true</enabled>
      </interface>
    </interfaces>
  </device>
</devices>
```

Identify:

1. The XML declaration.
2. The root element.
3. The attribute and its value.
4. The parent element of `name`.
5. The sibling element of `name`.
6. The immediate child elements of `device`.
7. The text content of `enabled`.

<details>
<summary>Solution</summary>

1. `<?xml version="1.0" encoding="UTF-8"?>`
2. `devices`
3. `platform="iosxe"` (attribute name: `platform`; value: `iosxe`).
4. `interface`
5. `enabled`
6. `hostname`, `management_ip`, and `interfaces`.
7. `true` (text content).

</details>

### Exercise 2: Convert JSON to XML

Represent the following JSON data as an XML document:

```json
{
  "hostname": "R1",
  "management_ip": "192.168.1.1",
  "interfaces": [
    {
      "name": "GigabitEthernet1",
      "mtu": 1500,
      "enabled": true
    },
    {
      "name": "GigabitEthernet2",
      "mtu": 9000,
      "enabled": false
    }
  ]
}
```

Requirements:

- Use `device` as the root element.
- Represent individual values using child elements.
- Represent the array of interfaces using repeated `interface` elements.

<details>
<summary>Solution</summary>

```xml
<device>
  <hostname>R1</hostname>
  <management_ip>192.168.1.1</management_ip>
  <interfaces>
    <interface>
      <name>GigabitEthernet1</name>
      <mtu>1500</mtu>
      <enabled>true</enabled>
    </interface>
    <interface>
      <name>GigabitEthernet2</name>
      <mtu>9000</mtu>
      <enabled>false</enabled>
    </interface>
  </interfaces>
</device>
```

</details>

### Exercise 3: Correct XML Syntax Errors

Correct all XML syntax errors in the following document:

```xml
<device platform=iosxe>
  <hostname>R1</Hostname>
  <interfaces>
    <interface>
      <name>GigabitEthernet1</name>
      <description>Research & Development</description>
      <enabled>true</enabled>
    </interfaces>
  </interface>
</device>
<device>
  <hostname>R2</hostname>
</device>
```

Preserve the information represented by the original document.

<details>
<summary>Solution</summary>

```xml
<devices>
  <device platform="iosxe">
    <hostname>R1</hostname>
    <interfaces>
      <interface>
        <name>GigabitEthernet1</name>
        <description>Research &amp; Development</description>
        <enabled>true</enabled>
      </interface>
    </interfaces>
  </device>
  <device>
    <hostname>R2</hostname>
  </device>
</devices>
```

The following errors were corrected:

- Enclosed the `platform` attribute value in quotes.
- Changed `</Hostname>` to `</hostname>` to match the start tag.
- Escaped the ampersand using `&amp;`.
- Corrected the order of the `</interface>` and `</interfaces>` end tags.
- Wrapped both `device` elements in a single root element named `devices`.

</details>

---

## References

- [W3C: Extensible Markup Language (XML) 1.0](https://www.w3.org/TR/xml/)
- [RFC 6241: Network Configuration Protocol (NETCONF)](https://www.rfc-editor.org/rfc/rfc6241)
- [RFC 7950: The YANG 1.1 Data Modeling Language](https://www.rfc-editor.org/rfc/rfc7950)