# YAML Syntax and Data Structures

YAML represents structured data using **scalars**, **sequences**, and **mappings**.

These structures correspond closely to the Python data types introduced in previous sections.

| YAML Structure | Description | Python Equivalent |
|---|---|---|
| Scalar | Individual value | `str`, `int`, `float`, `bool`, `None`, etc. |
| Sequence | Ordered collection of values | `list` |
| Mapping | Collection of key-value pairs | `dict` |

---

## Scalars

A scalar represents an individual value.

YAML supports several scalar data types, including the following:

| Data Type | YAML Example | Python Equivalent |
|---|---|---|
| String | `R1` | `'R1'` |
| Integer | `1500` | `1500` |
| Floating-point number | `3.14` | `3.14` |
| Boolean | `true` | `True` |
| Boolean | `false` | `False` |
| Null | `null` | `None` |

Unlike JSON, YAML does not generally require quotation marks around strings.

### Quoting Strings

YAML supports unquoted strings, single-quoted strings, and double-quoted strings.

```yaml
hostname: R1
hostname2: 'R2'
hostname3: "R3"
```

All three values are strings.

Quotation marks can be used to prevent a value from being interpreted as another data type.

```yaml
vlan_id: 100
vlan_name: "100"
enabled: true
description: "true"
```

In this example:

- `vlan_id` is an integer.
- `vlan_name` is a string.
- `enabled` is a Boolean.
- `description` is a string.

Double-quoted strings support escape sequences such as `\n` (newline) and `\t` (tab). Single-quoted strings treat backslashes as literal characters.

### Implicit Data Types

YAML parsers can automatically determine the data types of unquoted values.

Be particularly careful when using PyYAML. Its default implicit type resolution includes YAML 1.1-style Boolean values such as `yes`, `no`, `on`, and `off`, which are not Booleans under the YAML 1.2 core schema.

For example:

```yaml
feature: on
site_code: 010
```

PyYAML's `safe_load()` interprets these values as the Boolean `True` and the integer `8` (octal notation), respectively.

If these values are intended to be strings, enclose them in quotation marks:

```yaml
feature: "on"
site_code: "010"
```

For predictable results, use `true` and `false` for Boolean values and quote strings that resemble numbers, Booleans, or dates.

---

## Sequences

A YAML **sequence** is an ordered collection of values.

In block style, each sequence item is preceded by a hyphen (`-`) and a space.

```yaml
- R1
- R2
- R3
```

Equivalent Python list:

```python
["R1", "R2", "R3"]
```

A sequence can also be the value associated with a mapping key.

```yaml
interfaces:
  - GigabitEthernet1
  - GigabitEthernet2
  - Loopback0
```

Sequences can contain scalars, mappings, and other sequences.

---

## Mappings

A YAML **mapping** is a collection of key-value pairs.

In block style, a colon followed by a space (`: `) separates each key from its value.

```yaml
hostname: R1
management_ip: 192.168.1.1
platform: iosxe
reachable: true
```

Equivalent Python dictionary:

```python
{
    "hostname": "R1",
    "management_ip": "192.168.1.1",
    "platform": "iosxe",
    "reachable": True
}
```

Keys within the same mapping must be unique. Some parsers, including PyYAML by default, silently retain the last value when duplicate keys are encountered.

---

## Indentation and Nested Structures

In block-style YAML, indentation determines the hierarchical relationships between data elements.

Follow these rules:

- Use spaces, not tabs, for indentation.
- Use consistent indentation for elements at the same level.
- Indent child elements relative to their parent. An indentless block sequence is also valid in some contexts, but indenting it is a useful convention.
- Two spaces per indentation level is a common convention, not a YAML requirement.

### Nested Mappings

```yaml
hostname: R1
management:
  address: 192.168.1.1
  port: 22
```

The value of `management` is another mapping.

### Sequences of Mappings

A sequence of mappings is particularly common when representing network devices or interfaces.

```yaml
hostname: R1
interfaces:
  - name: GigabitEthernet1
    mtu: 1500
    enabled: true
  - name: GigabitEthernet2
    mtu: 9000
    enabled: false
```

The value of `interfaces` is a sequence containing two mappings.

Equivalent Python data structure:

```python
{
    "hostname": "R1",
    "interfaces": [
        {
            "name": "GigabitEthernet1",
            "mtu": 1500,
            "enabled": True
        },
        {
            "name": "GigabitEthernet2",
            "mtu": 9000,
            "enabled": False
        }
    ]
}
```

After deserializing the YAML data into a Python dictionary named `device`, the MTU of the second interface can be accessed as follows:

```python
device["interfaces"][1]["mtu"]
```

Result: `9000`.

### Block Style vs. Flow Style

YAML also supports **flow style**, which resembles JSON syntax.

```yaml
hostname: R1
interfaces: [GigabitEthernet1, GigabitEthernet2]
management: {address: 192.168.1.1, port: 22}
```

Flow style uses square brackets (`[]`) for sequences and curly braces (`{}`) for mappings.

Empty collections and null values can be represented as follows:

```yaml
interfaces: []
routing: {}
description: null
```

An empty sequence, an empty mapping, and a null value are distinct values.

---

## Comments

Unlike JSON, YAML supports comments beginning with a hash symbol (`#`).

```yaml
# R1 management information
hostname: R1
management_ip: 192.168.1.1  # Management interface
```

A hash symbol inside a quoted string is part of the string, not a comment.

```yaml
description: "Connection to rack #2"
```

---

## Multiline Strings

YAML provides two common styles for representing multiline strings.

### Literal Style (`|`)

The literal style preserves line breaks and is useful for storing CLI configurations.

```yaml
configuration: |
  interface Loopback0
   ip address 1.1.1.1 255.255.255.255
   no shutdown
```

The resulting string contains the following lines:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

The indentation used to define the YAML scalar is removed, but additional indentation within the string is preserved.

### Folded Style (`>`)

The folded style typically converts line breaks between consecutive, equally indented nonempty text lines into spaces.

```yaml
description: >
  This router provides connectivity
  between the campus and the WAN.
```

Result:

```text
This router provides connectivity between the campus and the WAN.
```

Both styles preserve a final newline by default in these examples. Use `|-` or `>-` to remove it.

---

## Anchors and Aliases

YAML supports **anchors** and **aliases**, which allow data to be reused within a document.

- An anchor (`&`) assigns a name to a YAML node.
- An alias (`*`) references a previously defined anchor.

```yaml
R1:
  hostname: R1
  settings: &defaults
    platform: iosxe
    port: 22

R2:
  hostname: R2
  settings: *defaults
```

Both devices reference the same settings mapping.

When parsed using PyYAML, both `settings` values reference the same Python dictionary, rather than independent copies.

For CCIE EI, recognizing and interpreting basic anchors and aliases is a lower priority than being able to work with ordinary mappings and sequences.

---

## Common Syntax Errors

### Incorrect Indentation

Invalid:

```yaml
interfaces:
  - name: GigabitEthernet1
   mtu: 1500
```

Correct:

```yaml
interfaces:
  - name: GigabitEthernet1
    mtu: 1500
```

The `name` and `mtu` keys belong to the same mapping and must be aligned.

### Missing Space After a Colon

```yaml
hostname:R1
```

This is interpreted as a single string, not a key-value pair.

Correct:

```yaml
hostname: R1
```

### Special Characters in Strings

An unquoted colon followed by a space can be interpreted as a mapping separator.

Invalid:

```yaml
description: WAN: Primary link
```

Correct:

```yaml
description: "WAN: Primary link"
```

Note that colons do not always require quotation marks. For example, an IPv6 address can normally be written without quotes.

---

## Summary

For CCIE EI, focus on writing valid YAML mappings and sequences, interpreting nested data, recognizing scalar data types, and troubleshooting indentation and quoting errors.

The next page covers how to read, write, and process YAML data using Python.

---

## References

- [YAML 1.2.2 Specification](https://yaml.org/spec/1.2.2/)
- [PyYAML Documentation](https://pyyaml.org/wiki/PyYAMLDocumentation)
