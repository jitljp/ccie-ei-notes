# XML Namespaces

XML namespaces provide a mechanism for distinguishing element and attribute names defined by different applications, protocols, and data models.

Namespaces are particularly important in network automation because NETCONF messages frequently contain XML elements defined by multiple YANG modules.

Understanding XML namespaces is also essential when extracting data from NETCONF and RESTCONF responses using Python.

---

## Purpose of XML Namespaces

Different applications and data models can define elements with the same name.

For example, two different YANG modules might define an element named `interfaces`.

One module might define a standardized interface data model, while another might define a vendor-specific interface data model.

Without namespaces, it would be difficult to distinguish between elements belonging to different data models.

XML namespaces solve this problem by associating element and attribute names with namespace identifiers.

For example:

```xml
<interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces"/>
```

```xml
<interfaces xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-interfaces"/>
```

Although both elements have the local name `interfaces`, they belong to different namespaces and therefore have different expanded names.

---

## Namespace Identifiers

An XML namespace is identified by a **URI (Uniform Resource Identifier)**.

Namespace URIs commonly take one of two forms:

- URL-style identifiers.
- URN-style identifiers.

For example:

| Namespace URI | Purpose |
|---|---|
| `urn:ietf:params:xml:ns:netconf:base:1.0` | NETCONF base protocol |
| `urn:ietf:params:xml:ns:yang:ietf-interfaces` | IETF interfaces YANG module |
| `urn:ietf:params:xml:ns:yang:ietf-ip` | IETF IP YANG module |
| `http://cisco.com/ns/yang/Cisco-IOS-XE-native` | Cisco IOS XE native YANG module |
| `http://cisco.com/ns/yang/Cisco-IOS-XE-interfaces` | Cisco IOS XE interfaces YANG module |

Although some namespace URIs resemble website addresses, their primary purpose is identification.

An XML parser does not need to access a website to process an XML namespace.

Namespace URIs are case-sensitive and are compared as strings.

---

## Default Namespaces

A **default namespace** is declared using `xmlns` without a prefix.

For example:

```xml
<interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
  <interface>
    <name>GigabitEthernet1</name>
    <enabled>true</enabled>
  </interface>
</interfaces>
```

The default namespace applies to the element on which it is declared and its unprefixed descendant elements, unless overridden.

Therefore, all of the following elements belong to the `urn:ietf:params:xml:ns:yang:ietf-interfaces` namespace:

- `interfaces`
- `interface`
- `name`
- `enabled`

The namespace does not need to be declared individually on each element.

### Overriding the Default Namespace

A descendant element can declare a different default namespace.

For example:

```xml
<interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
  <interface>
    <name>GigabitEthernet1</name>
    <enabled>true</enabled>
    <ipv4 xmlns="urn:ietf:params:xml:ns:yang:ietf-ip">
      <address>
        <ip>192.168.1.1</ip>
        <prefix-length>24</prefix-length>
      </address>
    </ipv4>
  </interface>
</interfaces>
```

This example contains elements belonging to two namespaces.

| Element | Namespace |
|---|---|
| `interfaces` | IETF interfaces |
| `interface` | IETF interfaces |
| `name` | IETF interfaces |
| `enabled` | IETF interfaces |
| `ipv4` | IETF IP |
| `address` | IETF IP |
| `ip` | IETF IP |
| `prefix-length` | IETF IP |

This structure is commonly encountered when one YANG module augments another YANG module.

### Removing the Default Namespace

An empty default namespace declaration removes the inherited default namespace.

For example:

```xml
<device xmlns="urn:example:device">
  <hostname>R1</hostname>
  <description xmlns="">WAN Router</description>
</device>
```

The `device` and `hostname` elements belong to the `urn:example:device` namespace.

The `description` element does not belong to a namespace.

---

## Namespace Prefixes

Instead of using a default namespace, XML can associate a namespace with a **prefix**.

A namespace prefix is declared using the following syntax:

```text
xmlns:prefix="namespace-uri"
```

For example:

```xml
<if:interfaces xmlns:if="urn:ietf:params:xml:ns:yang:ietf-interfaces">
  <if:interface>
    <if:name>GigabitEthernet1</if:name>
    <if:enabled>true</if:enabled>
  </if:interface>
</if:interfaces>
```

The declaration associates the prefix `if` with the namespace URI:

```text
urn:ietf:params:xml:ns:yang:ietf-interfaces
```

Each element using the `if:` prefix belongs to that namespace.

Unlike a default namespace, a prefixed namespace declaration does not automatically associate unprefixed descendant elements with the namespace.

### Qualified Names

An XML **qualified name (QName)** can consist of a namespace prefix and a local name separated by a colon.

For example:

```text
if:interfaces
```

| Component | Value |
|---|---|
| Prefix | `if` |
| Local name | `interfaces` |
| Namespace URI | `urn:ietf:params:xml:ns:yang:ietf-interfaces` |

The namespace prefix is a shorthand identifier for the namespace URI.

The prefix itself does not determine the identity of the element.

### Prefixes Are Arbitrary

Different prefixes can be associated with the same namespace URI.

For example:

```xml
<if:interfaces
  xmlns:if="urn:ietf:params:xml:ns:yang:ietf-interfaces"/>
```

```xml
<intf:interfaces
  xmlns:intf="urn:ietf:params:xml:ns:yang:ietf-interfaces"/>
```

Both elements have the same namespace URI and local name.

Therefore, both have the same expanded name.

The prefixes `if` and `intf` are simply different aliases for the same namespace.

The prefixes used in an XML document do not need to match the prefixes defined in the corresponding YANG modules.

---

## Default Namespaces vs. Namespace Prefixes

Default namespaces and namespace prefixes are two different mechanisms for associating XML names with namespaces.

Consider the following XML document using a default namespace:

```xml
<interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
  <interface>
    <name>GigabitEthernet1</name>
  </interface>
</interfaces>
```

The following document uses a namespace prefix instead:

```xml
<if:interfaces xmlns:if="urn:ietf:params:xml:ns:yang:ietf-interfaces">
  <if:interface>
    <if:name>GigabitEthernet1</if:name>
  </if:interface>
</if:interfaces>
```

Both representations contain elements with the same expanded names and hierarchical relationships.

| Characteristic | Default Namespace | Prefixed Namespace |
|---|---|---|
| Declaration | `xmlns="URI"` | `xmlns:prefix="URI"` |
| Element example | `<interfaces>` | `<if:interfaces>` |
| Applies to unprefixed elements | Yes | No |
| Applies to unprefixed attributes | No | No |
| Multiple different namespaces can be declared simultaneously on one element | No | Yes |

Default and prefixed namespaces can also be used together in the same document.

---

## Multiple Namespaces

An XML document can contain elements belonging to multiple namespaces.

Multiple namespace prefixes can be declared on a single element.

For example:

```xml
<if:interfaces
  xmlns:if="urn:ietf:params:xml:ns:yang:ietf-interfaces"
  xmlns:ip="urn:ietf:params:xml:ns:yang:ietf-ip">

  <if:interface>
    <if:name>GigabitEthernet1</if:name>
    <if:enabled>true</if:enabled>

    <ip:ipv4>
      <ip:address>
        <ip:ip>192.168.1.1</ip:ip>
        <ip:prefix-length>24</ip:prefix-length>
      </ip:address>
    </ip:ipv4>

  </if:interface>
</if:interfaces>
```

This document declares two namespace prefixes:

| Prefix | Namespace URI |
|---|---|
| `if` | `urn:ietf:params:xml:ns:yang:ietf-interfaces` |
| `ip` | `urn:ietf:params:xml:ns:yang:ietf-ip` |

The prefixes identify which namespace each element belongs to.

Namespace prefixes are particularly useful when elements belonging to different data models are mixed within the same document.

### Namespace Scope

A namespace declaration is in scope on the element on which it is declared and its descendants, unless overridden.

For example:

```xml
<device>
  <interfaces xmlns:if="urn:example:interfaces">
    <if:interface>
      <if:name>GigabitEthernet1</if:name>
    </if:interface>
  </interfaces>
</device>
```

The `if` prefix is available on the `interfaces` element and its descendants.

It is not available on the parent `device` element or other elements outside that subtree.

A namespace prefix must be declared within the scope in which it is used.

---

## Namespaces and Attributes

Default namespaces apply to unprefixed element names, but they do not apply to unprefixed attribute names.

For example:

```xml
<interface xmlns="urn:example:interfaces" name="GigabitEthernet1">
  <enabled>true</enabled>
</interface>
```

| XML Component | Namespace |
|---|---|
| `interface` element | `urn:example:interfaces` |
| `enabled` element | `urn:example:interfaces` |
| `name` attribute | No namespace |

An ordinary attribute must use a declared namespace prefix to belong to a namespace.

For example:

```xml
<interface
  xmlns="urn:example:interfaces"
  xmlns:nc="urn:ietf:params:xml:ns:netconf:base:1.0"
  nc:operation="delete">

  <name>GigabitEthernet1</name>
</interface>
```

In this example:

- The `interface` and `name` elements belong to the `urn:example:interfaces` namespace.
- The `operation` attribute belongs to the NETCONF base namespace.

The `nc:operation` attribute specifies a NETCONF configuration operation.

This distinction is particularly important when constructing NETCONF `edit-config` requests.

### Namespace Declarations vs. Ordinary Attributes

Namespace declarations use attribute-like syntax.

For example:

```xml
<interface xmlns="urn:example:interfaces" name="GigabitEthernet1"/>
```

However, `xmlns` is a namespace declaration rather than an ordinary application data attribute.

XML parsers typically process namespace declarations separately from ordinary attributes.

---

## Namespaces in NETCONF

NETCONF messages commonly contain elements belonging to multiple namespaces.

The NETCONF protocol elements belong to the NETCONF base namespace.

Configuration and operational data elements belong to the namespaces defined by their corresponding YANG modules.

### NETCONF Request Example

Consider the following NETCONF request using a subtree filter:

```xml
<rpc message-id="101"
     xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <get-config>
    <source>
      <running/>
    </source>
    <filter type="subtree">
      <native xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-native">
        <hostname/>
      </native>
    </filter>
  </get-config>
</rpc>
```

This request retrieves the hostname from the running configuration datastore.

The document contains two default namespace declarations.

| Element | Namespace |
|---|---|
| `rpc` | NETCONF base |
| `get-config` | NETCONF base |
| `source` | NETCONF base |
| `running` | NETCONF base |
| `filter` | NETCONF base |
| `native` | Cisco IOS XE native |
| `hostname` | Cisco IOS XE native |

The `message-id` and `type` attributes are unprefixed and do not belong to a namespace.

### NETCONF Reply Example

The corresponding NETCONF reply might contain:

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

The element hierarchy can be represented as follows:

```text
rpc-reply [NETCONF base]
 |
 +-- data [NETCONF base]
      |
      +-- native [Cisco IOS XE native]
           |
           +-- hostname [Cisco IOS XE native]: R1
```

Even though none of the elements use namespace prefixes, every element belongs to a namespace.

This is an important consideration when parsing NETCONF responses.

---

## Namespaces and YANG

Each YANG module declares a namespace and a prefix.

For example, the following is a simplified excerpt illustrating the namespace and prefix of the `ietf-interfaces` YANG module:

```yang
module ietf-interfaces {
    namespace "urn:ietf:params:xml:ns:yang:ietf-interfaces";
    prefix if;

    // Additional module definitions
}
```

| YANG Statement | Purpose |
|---|---|
| `module` | Identifies the YANG module |
| `namespace` | Defines the module's XML namespace URI |
| `prefix` | Defines the prefix used to reference the module within YANG |

When data defined by this module is encoded in XML, its elements are associated with the module's namespace.

For example:

```xml
<interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
  <interface>
    <name>GigabitEthernet1</name>
  </interface>
</interfaces>
```

The namespace URI is defined by the YANG module.

However, the XML namespace prefix, if used, can be chosen independently.

YANG models and their relationship to NETCONF and RESTCONF are covered in greater detail in subsequent sections.

---

## Namespaces and Python ElementTree

XML namespaces affect how elements are identified when parsing XML using Python.

Consider the following XML document without a namespace:

```xml
<device>
  <hostname>R1</hostname>
</device>
```

The `hostname` element can be located using `find()`:

```python
import xml.etree.ElementTree as ET

xml_data = """
<device>
  <hostname>R1</hostname>
</device>
"""

root = ET.fromstring(xml_data)

print(root.find("hostname").text)
```

Output:

```text
R1
```

However, consider the following document containing a default namespace:

```xml
<device xmlns="urn:example:device">
  <hostname>R1</hostname>
</device>
```

The same search no longer finds the `hostname` element:

```python
import xml.etree.ElementTree as ET

xml_data = """
<device xmlns="urn:example:device">
  <hostname>R1</hostname>
</device>
"""

root = ET.fromstring(xml_data)

print(root.find("hostname"))
```

Output:

```text
None
```

The search fails because `hostname` belongs to a namespace, but the search expression does not specify a namespace.

### Inspecting Element Names

ElementTree represents namespaced element names using the following notation:

```text
{namespace-uri}local-name
```

This notation is commonly referred to as **Clark notation**.

For example:

```python
print(root.tag)

for child in root:
    print(child.tag)
```

Output:

```text
{urn:example:device}device
{urn:example:device}hostname
```

Printing element names is a useful troubleshooting technique when XML searches fail unexpectedly.

### Searching Using Clark Notation

A namespaced element can be located by including its namespace URI in the search expression.

```python
hostname = root.find("{urn:example:device}hostname")

print(hostname.text)
```

Output:

```text
R1
```

Although this method is straightforward, repeating long namespace URIs can make scripts difficult to read.

### Searching Using a Namespace Dictionary

A more convenient method is to create a dictionary mapping prefixes to namespace URIs.

```python
namespaces = {
    "dev": "urn:example:device"
}

hostname = root.find("dev:hostname", namespaces)

print(hostname.text)
```

Output:

```text
R1
```

The dictionary associates the prefix `dev` with the namespace URI.

The prefix used in the search expression is defined by the Python script.

It does not need to appear in the original XML document.

This method also works with XML documents that use default namespaces.

### Searching Across Multiple Namespaces

Consider the following NETCONF reply:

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

The following Python script extracts the hostname:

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

namespaces = {
    "nc": "urn:ietf:params:xml:ns:netconf:base:1.0",
    "ios": "http://cisco.com/ns/yang/Cisco-IOS-XE-native"
}

root = ET.fromstring(xml_data)

hostname = root.find("nc:data/ios:native/ios:hostname", namespaces)

print(hostname.text)
```

Output:

```text
R1
```

The search expression uses different namespace prefixes according to the namespace of each element.

```text
nc:data/ios:native/ios:hostname
```

Namespace dictionaries are particularly useful when processing real NETCONF responses containing data from multiple YANG modules.

ElementTree supports a limited subset of XPath syntax, rather than the complete XPath language.

XPath expressions and Python-based XML processing are covered in greater detail in the following pages:

- [XPath Expressions](xpath.md)
- [Parsing and Generating XML with Python](python-xml.md)

---

## Common Namespace Errors

### Undeclared Namespace Prefix

A namespace prefix must be declared before it can be used within its scope.

The following XML is not namespace-well-formed:

```xml
<if:interfaces>
  <if:interface/>
</if:interfaces>
```

The `if` prefix has not been declared.

The corrected representation is:

```xml
<if:interfaces xmlns:if="urn:ietf:params:xml:ns:yang:ietf-interfaces">
  <if:interface/>
</if:interfaces>
```

### Incorrect Namespace URI

Consider the following XML document:

```xml
<interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interface"/>
```

The namespace URI contains a typo.

The correct namespace URI is:

```text
urn:ietf:params:xml:ns:yang:ietf-interfaces
```

The original XML document is well-formed, but an application expecting data from the `ietf-interfaces` YANG module will not recognize the element as belonging to that module.

### Assuming Unprefixed Elements Have No Namespace

Consider the following document:

```xml
<device xmlns="urn:example:device">
  <hostname>R1</hostname>
</device>
```

Although `hostname` does not use a prefix, it belongs to the inherited default namespace.

A namespace-aware search must account for that namespace.

### Assuming Prefixes Determine Namespace Identity

Consider the following two elements:

```xml
<if:interfaces xmlns:if="urn:ietf:params:xml:ns:yang:ietf-interfaces"/>
```

```xml
<x:interfaces xmlns:x="urn:ietf:params:xml:ns:yang:ietf-interfaces"/>
```

These elements have the same expanded name despite using different prefixes.

An element's expanded name is determined by its namespace URI and local name, not its prefix.

---

## Practice Exercises

### Exercise 1: Identify Element and Attribute Namespaces

Consider the following XML document:

```xml
<rpc-reply message-id="101"
           xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <data>
    <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
      <interface>
        <name>GigabitEthernet1</name>
        <enabled>true</enabled>
        <ipv4 xmlns="urn:ietf:params:xml:ns:yang:ietf-ip">
          <address>
            <ip>192.168.1.1</ip>
            <prefix-length>24</prefix-length>
          </address>
        </ipv4>
      </interface>
    </interfaces>
  </data>
</rpc-reply>
```

Identify the namespace of each of the following:

1. `rpc-reply`
2. `message-id` attribute
3. `data`
4. `interfaces`
5. `name`
6. `ipv4`
7. `prefix-length`

<details>
<summary>Solution</summary>

| XML Component | Namespace URI |
|---|---|
| `rpc-reply` | `urn:ietf:params:xml:ns:netconf:base:1.0` |
| `message-id` attribute | No namespace |
| `data` | `urn:ietf:params:xml:ns:netconf:base:1.0` |
| `interfaces` | `urn:ietf:params:xml:ns:yang:ietf-interfaces` |
| `name` | `urn:ietf:params:xml:ns:yang:ietf-interfaces` |
| `ipv4` | `urn:ietf:params:xml:ns:yang:ietf-ip` |
| `prefix-length` | `urn:ietf:params:xml:ns:yang:ietf-ip` |

Remember that default namespaces apply to unprefixed elements but not to unprefixed attributes.

</details>

### Exercise 2: Convert Default Namespaces to Prefixed Namespaces

Rewrite the following XML document using namespace prefixes instead of default namespaces:

```xml
<interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
  <interface>
    <name>GigabitEthernet1</name>
    <enabled>true</enabled>
    <ipv4 xmlns="urn:ietf:params:xml:ns:yang:ietf-ip">
      <address>
        <ip>192.168.1.1</ip>
        <prefix-length>24</prefix-length>
      </address>
    </ipv4>
  </interface>
</interfaces>
```

Requirements:

- Use the prefix `if` for the IETF interfaces namespace.
- Use the prefix `ip` for the IETF IP namespace.
- Declare both namespace prefixes on the root element.
- Preserve the namespace of every element.

<details>
<summary>Solution</summary>

```xml
<if:interfaces
  xmlns:if="urn:ietf:params:xml:ns:yang:ietf-interfaces"
  xmlns:ip="urn:ietf:params:xml:ns:yang:ietf-ip">

  <if:interface>
    <if:name>GigabitEthernet1</if:name>
    <if:enabled>true</if:enabled>

    <ip:ipv4>
      <ip:address>
        <ip:ip>192.168.1.1</ip:ip>
        <ip:prefix-length>24</ip:prefix-length>
      </ip:address>
    </ip:ipv4>

  </if:interface>
</if:interfaces>
```

</details>

### Exercise 3: Extract Namespaced XML Data with Python

Create a Python script containing the following XML data:

```xml
<device xmlns="urn:example:device">
  <hostname>R1</hostname>
  <management_ip>192.168.1.1</management_ip>
  <platform>iosxe</platform>
</device>
```

Perform the following tasks:

1. Import the `xml.etree.ElementTree` module.
2. Parse the XML string.
3. Create a namespace dictionary.
4. Extract the hostname, management IP address, and platform using `find()`.
5. Print the extracted values.

Expected output:

```text
Hostname: R1
Management IP: 192.168.1.1
Platform: iosxe
```

<details>
<summary>Solution</summary>

```python
import xml.etree.ElementTree as ET

xml_data = """
<device xmlns="urn:example:device">
  <hostname>R1</hostname>
  <management_ip>192.168.1.1</management_ip>
  <platform>iosxe</platform>
</device>
"""

root = ET.fromstring(xml_data)

namespaces = {
    "dev": "urn:example:device"
}

hostname = root.find("dev:hostname", namespaces).text
management_ip = root.find("dev:management_ip", namespaces).text
platform = root.find("dev:platform", namespaces).text

print(f"Hostname: {hostname}")
print(f"Management IP: {management_ip}")
print(f"Platform: {platform}")
```

</details>

---

## References

- [W3C: Namespaces in XML 1.0](https://www.w3.org/TR/xml-names/)
- [RFC 6241: Network Configuration Protocol (NETCONF)](https://www.rfc-editor.org/rfc/rfc6241)
- [RFC 7950: The YANG 1.1 Data Modeling Language](https://www.rfc-editor.org/rfc/rfc7950)
- [RFC 8343: A YANG Data Model for Interface Management](https://www.rfc-editor.org/rfc/rfc8343)
- [RFC 8344: A YANG Data Model for IP Management](https://www.rfc-editor.org/rfc/rfc8344)
- [Python xml.etree.ElementTree: Parsing XML with Namespaces](https://docs.python.org/3/library/xml.etree.elementtree.html#parsing-xml-with-namespaces)