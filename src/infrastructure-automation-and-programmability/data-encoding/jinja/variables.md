# Jinja2 Templates, Variables, and Expressions

A Jinja2 template contains ordinary text mixed with expressions, statements, and comments.

When a template is rendered, Jinja2 evaluates its expressions and executes its statements to generate the final text.

In network automation, the generated text often consists of network device configuration commands.

---

## Jinja2 Delimiters

Jinja2 uses three primary types of delimiters.

| Delimiter | Purpose |
|---|---|
| `{{ ... }}` | Evaluate an expression and insert its value into the output |
| `{% ... %}` | Execute a statement |
| `{# ... #}` | Include a comment that is excluded from the output |

For example:

```jinja2
{# Configure the device hostname #}
hostname {{ hostname }}
{% if ospf_enabled %}
router ospf 1
{% endif %}
```

In this example:

- `{# ... #}` contains a comment.
- `{{ hostname }}` inserts the value of the `hostname` variable.
- `{% if ospf_enabled %}` begins a conditional block.
- `{% endif %}` ends the conditional block.

Ordinary text outside Jinja2 delimiters is included in the rendered output, subject to whitespace control.

Conditional statements and loops are covered in the next page.

---

## Variables

Variables represent values supplied to or defined within a template.

For example, consider the following YAML data:

```yaml
hostname: R1
interface: Loopback0
ip_address: 1.1.1.1
subnet_mask: 255.255.255.255
```

Assume that each top-level YAML key is made available as a template variable.

The following Jinja2 template references these variables:

```jinja2
hostname {{ hostname }}
!
interface {{ interface }}
 ip address {{ ip_address }} {{ subnet_mask }}
 no shutdown
```

Rendered output:

```text
hostname R1
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

Variable names are case-sensitive.

For example, `hostname` and `Hostname` are different variables.

The variables and values available to a template during rendering are collectively referred to as its **context**.

Input data can originate from various sources, including:

- Python dictionaries.
- YAML files.
- JSON files.
- API responses.

Jinja2 does not directly deserialize YAML or JSON files. An external application, such as a Python script, typically loads the data and supplies it to the template.

---

## Accessing Dictionaries

Jinja2 supports two common notations for accessing values in dictionaries:

- **Dot notation:** `dictionary.key`
- **Bracket notation:** `dictionary["key"]`

For example, consider the following YAML data:

```yaml
device:
  hostname: R1
  management_ip: 192.168.1.1
  platform: iosxe
```

### Dot Notation

```jinja2
Hostname: {{ device.hostname }}
Management IP: {{ device.management_ip }}
Platform: {{ device.platform }}
```

### Bracket Notation

```jinja2
Hostname: {{ device["hostname"] }}
Management IP: {{ device["management_ip"] }}
Platform: {{ device["platform"] }}
```

Both templates produce the following output:

```text
Hostname: R1
Management IP: 192.168.1.1
Platform: iosxe
```

Dot notation is common in Jinja2 templates because it is concise and easy to read.

### Dot Notation vs. Bracket Notation

Although both notations often produce equivalent results, they use different lookup orders.

| Notation | First Lookup | Second Lookup |
|---|---|---|
| `device.hostname` | Object attribute | Dictionary item |
| `device["hostname"]` | Dictionary item | Object attribute |

This distinction matters when a dictionary key has the same name as an object attribute or method.

For example, consider the following data:

```yaml
device:
  hostname: R1
  items: 10
```

The expression `device.items` accesses the dictionary's `items()` method rather than the value associated with the `items` key.

To access the value `10`, use bracket notation:

```jinja2
{{ device["items"] }}
```

Bracket notation is also useful when dictionary keys contain special characters.

For example:

```yaml
device:
  hostname: R1
  management-ip: 192.168.1.1
```

Access the `management-ip` key as follows:

```jinja2
{{ device["management-ip"] }}
```

Output:

```text
192.168.1.1
```

---

## Accessing Lists

Jinja2 uses zero-based indexing to access list elements, just like Python.

Consider the following YAML data:

```yaml
interfaces:
  - GigabitEthernet1
  - GigabitEthernet2
  - Loopback0
```

Access individual elements using their indexes:

```jinja2
First interface: {{ interfaces[0] }}
Second interface: {{ interfaces[1] }}
Last interface: {{ interfaces[-1] }}
```

Rendered output:

```text
First interface: GigabitEthernet1
Second interface: GigabitEthernet2
Last interface: Loopback0
```

Negative indexes access elements relative to the end of the list.

---

## Accessing Nested Data

Jinja2 can access nested dictionaries and lists by combining dot notation and bracket notation.

Consider the following YAML data:

```yaml
device:
  hostname: R1
  interfaces:
    - name: GigabitEthernet1
      ip_address: 192.168.1.1
      subnet_mask: 255.255.255.0
    - name: Loopback0
      ip_address: 1.1.1.1
      subnet_mask: 255.255.255.255
```

The following template generates a configuration for the second interface:

```jinja2
hostname {{ device.hostname }}
!
interface {{ device.interfaces[1].name }}
 ip address {{ device.interfaces[1].ip_address }} {{ device.interfaces[1].subnet_mask }}
 no shutdown
```

Rendered output:

```text
hostname R1
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

The expression `device.interfaces[1].ip_address` can be evaluated in stages:

```text
device
  |
  +-- interfaces
        |
        +-- [0]
        |     +-- name: GigabitEthernet1
        |     +-- ip_address: 192.168.1.1
        |     +-- subnet_mask: 255.255.255.0
        |
        +-- [1]
              +-- name: Loopback0
              +-- ip_address: 1.1.1.1
              +-- subnet_mask: 255.255.255.255
```

The equivalent expression using only bracket notation is:

```jinja2
{{ device["interfaces"][1]["ip_address"] }}
```

In practice, loops are typically used to generate configurations for all interfaces rather than accessing each interface by its index.

---

## Expressions

An expression produces a value.

Expressions enclosed in `{{ ... }}` are evaluated, and their resulting values are inserted into the rendered output.

Jinja2 supports literal values, variable references, arithmetic operations, comparisons, and other expressions.

### Literal Values

Jinja2 supports literal values similar to those used in Python.

| Data Type | Example |
|---|---|
| String | `"R1"` or `'R1'` |
| Integer | `1500` |
| Floating-point number | `3.14` |
| Boolean | `true`, `false` |
| Null | `none` |
| List | `[10, 20, 30]` |
| Dictionary | `{"hostname": "R1", "mtu": 1500}` |

Jinja2 also accepts the Python-style constants `True`, `False`, and `None`, although lowercase constants are preferred in Jinja2 templates.

Be careful to distinguish variables from string literals.

```jinja2
{{ hostname }}
{{ "hostname" }}
```

The first expression evaluates the variable named `hostname`.

The second expression evaluates the literal string `"hostname"`.

If the value of `hostname` is `R1`, the rendered output is:

```text
R1
hostname
```

### Arithmetic Operators

Jinja2 supports common arithmetic operators.

| Operator | Description |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `//` | Floor division |
| `%` | Modulo (remainder) |
| `**` | Exponentiation |

For example, consider the following input data:

```yaml
base_vlan: 100
base_asn: 65000
site_id: 5
```

Template:

```jinja2
vlan {{ base_vlan + site_id }}
!
router bgp {{ base_asn + site_id }}
```

Rendered output:

```text
vlan 105
!
router bgp 65005
```

### Comparison Operators

Jinja2 supports common comparison operators.

| Operator | Description |
|---|---|
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

For example:

```jinja2
{{ mtu == 1500 }}
{{ mtu > 1500 }}
```

If the value of `mtu` is `9000`, the rendered output is:

```text
False
True
```

Comparison expressions are particularly useful in conditional statements.

### Logical and Membership Operators

Jinja2 supports the following logical and membership operators:

| Operator | Description |
|---|---|
| `and` | Logical AND |
| `or` | Logical OR |
| `not` | Logical NOT |
| `in` | Membership test |
| `not in` | Negative membership test |

For example, consider the following input data:

```yaml
ospf_enabled: true
bgp_enabled: false
vlans: [10, 20, 30]
```

Template:

```jinja2
{{ ospf_enabled and bgp_enabled }}
{{ ospf_enabled or bgp_enabled }}
{{ not bgp_enabled }}
{{ 20 in vlans }}
{{ 40 not in vlans }}
```

Rendered output:

```text
False
True
True
True
True
```

These operators are commonly used to determine which configuration commands should be generated.

### String Concatenation

Jinja2 provides the tilde (`~`) operator for string concatenation.

The operator converts its operands to strings and concatenates them.

For example:

```yaml
site: SAPPORO
router_id: 1
```

Template:

```jinja2
hostname {{ site ~ "-R" ~ router_id }}
```

Rendered output:

```text
hostname SAPPORO-R1
```

Unlike the `+` operator, the `~` operator can concatenate strings and integers without explicit type conversion.

However, the same output can often be generated more simply using multiple expressions:

```jinja2
hostname {{ site }}-R{{ router_id }}
```

---

## Defining Variables with `set`

The `set` statement assigns a value to a variable within a template.

Syntax:

```jinja2
{% set variable = expression %}
```

For example:

```jinja2
{% set vlan_id = 100 %}
vlan {{ vlan_id }}
 name USERS
```

Rendered output, with appropriate whitespace settings:

```text
vlan 100
 name USERS
```

Variables can also be assigned the results of expressions.

Consider the following input data:

```yaml
site_id: 5
base_asn: 65000
```

Template:

```jinja2
{% set asn = base_asn + site_id %}
router bgp {{ asn }}
 address-family ipv4 unicast
 exit-address-family
```

Rendered output, with appropriate whitespace settings:

```text
router bgp 65005
 address-family ipv4 unicast
 exit-address-family
```

The `set` statement does not directly insert a value into the output.

The assigned variable must be referenced in an expression or used in another statement.

Note that assignments within loops do not normally persist outside the loop. Advanced variable scoping is not a study priority for CCIE EI.

---

## Inline Conditional Expressions

Jinja2 supports inline conditional expressions similar to those in Python.

Syntax:

```jinja2
{{ value_if_true if condition else value_if_false }}
```

For example, consider the following input data:

```yaml
interface:
  name: GigabitEthernet1
  enabled: true
```

Template:

```jinja2
interface {{ interface.name }}
 {{ "no shutdown" if interface.enabled else "shutdown" }}
```

Rendered output:

```text
interface GigabitEthernet1
 no shutdown
```

If `interface.enabled` is false, the rendered output is:

```text
interface GigabitEthernet1
 shutdown
```

Inline conditional expressions are useful when selecting between two values or configuration commands.

For more complex conditional logic, use `if` statements, which are covered in the next page.

---

## Undefined Variables

A variable is **undefined** if it cannot be found in the template's context or otherwise resolved within the template.

Consider the following input data:

```yaml
hostname: R1
```

Template:

```jinja2
hostname {{ hostname }}
ip domain name {{ domain_name }}
```

The `domain_name` variable is undefined.

With Jinja2's default undefined-variable behavior, directly rendering an undefined variable produces an empty string.

Rendered output:

```text
hostname R1
ip domain name
```

This can result in incomplete or invalid network configurations.

Some operations involving undefined variables, such as arithmetic, raise an error even with the default behavior.

An undefined variable is not the same as a variable whose value is `none`.

For example:

```yaml
description: null
```

The `description` variable is defined, but its value is `None` in Python (represented by `none` in Jinja2).

Jinja2 provides several mechanisms for handling missing values:

- The `defined` test checks whether a variable is defined.
- The `default` filter supplies a fallback value.
- Python's Jinja2 environment can use `StrictUndefined` to raise errors when undefined variables are used in most operations.

These mechanisms are covered in subsequent pages.

---

## Common Errors

### Missing Expression Delimiters

Incorrect:

```jinja2
hostname hostname
```

Output:

```text
hostname hostname
```

Correct:

```jinja2
hostname {{ hostname }}
```

Without expression delimiters, Jinja2 treats the variable name as ordinary text.

### Incorrect Dictionary Key

Input data:

```yaml
device:
  hostname: R1
```

Incorrect:

```jinja2
hostname {{ device.name }}
```

Correct:

```jinja2
hostname {{ device.hostname }}
```

The keys referenced in the template must correspond to the supplied data.

### Incorrect List Index

Input data:

```yaml
interfaces:
  - GigabitEthernet1
  - GigabitEthernet2
```

Incorrect:

```jinja2
{{ interfaces[2] }}
```

Correct:

```jinja2
{{ interfaces[1] }}
```

List indexes start at zero. Therefore, the valid positive and zero indexes for a two-element list are `0` and `1`.

### Quoting a Variable Name

Incorrect:

```jinja2
hostname {{ "hostname" }}
```

Correct:

```jinja2
hostname {{ hostname }}
```

Quotation marks cause Jinja2 to interpret the expression as a string literal rather than a variable reference.

---

## Practice Exercises

Use Python and Jinja2 to render your templates and verify the generated output.

The following basic Python script can be used for these exercises:

```python
import yaml
from jinja2 import Template

with open("data.yaml") as file:
    data = yaml.safe_load(file)

with open("template.j2") as file:
    template = Template(file.read(), trim_blocks=True, lstrip_blocks=True)

print(template.render(**data))
```

The details of Python-based template rendering are covered in a subsequent page.

### Exercise 1: Accessing Nested Data

Given the following YAML data:

```yaml
device:
  hostname: R1
  domain_name: lab.local
  interfaces:
    - name: GigabitEthernet1
      ip_address: 192.168.1.1
      subnet_mask: 255.255.255.0
    - name: Loopback0
      ip_address: 1.1.1.1
      subnet_mask: 255.255.255.255
```

Write a Jinja2 template that generates the following configuration:

```text
hostname R1
ip domain name lab.local
!
interface GigabitEthernet1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

Access the interface data using list indexes rather than loops.

<details>
<summary>Solution</summary>

```jinja2
hostname {{ device.hostname }}
ip domain name {{ device.domain_name }}
!
interface {{ device.interfaces[0].name }}
 ip address {{ device.interfaces[0].ip_address }} {{ device.interfaces[0].subnet_mask }}
 no shutdown
!
interface {{ device.interfaces[1].name }}
 ip address {{ device.interfaces[1].ip_address }} {{ device.interfaces[1].subnet_mask }}
 no shutdown
```

</details>

### Exercise 2: Expressions and Variable Assignment

Given the following YAML data:

```yaml
site:
  name: SAPPORO
  id: 10
router_id: 2
base_asn: 65000
base_vlan: 100
```

Write a Jinja2 template that performs the following tasks:

1. Generate the hostname using the site name and router ID.
2. Calculate the BGP ASN by adding the site ID to the base ASN.
3. Calculate the VLAN ID by adding the site ID to the base VLAN ID.
4. Assign the calculated ASN and VLAN ID to variables using `set`.
5. Generate the configuration shown below.

Expected output:

```text
hostname SAPPORO-R2
!
vlan 110
 name SAPPORO
!
router bgp 65010
```

<details>
<summary>Solution</summary>

```jinja2
{% set asn = base_asn + site.id %}
{% set vlan_id = base_vlan + site.id %}
hostname {{ site.name }}-R{{ router_id }}
!
vlan {{ vlan_id }}
 name {{ site.name }}
!
router bgp {{ asn }}
```

</details>

### Exercise 3: Inline Conditional Expressions

Given the following YAML data:

```yaml
interface:
  name: GigabitEthernet1
  description: WAN Link
  enabled: false
  mtu: 1500
```

Write a Jinja2 template that generates the interface configuration.

Use an inline conditional expression to generate either `shutdown` or `no shutdown` based on the value of `enabled`.

Expected output:

```text
interface GigabitEthernet1
 description WAN Link
 mtu 1500
 shutdown
```

Modify the YAML data so that `enabled` is `true` and verify that the template generates `no shutdown` instead.

<details>
<summary>Solution</summary>

```jinja2
interface {{ interface.name }}
 description {{ interface.description }}
 mtu {{ interface.mtu }}
 {{ "no shutdown" if interface.enabled else "shutdown" }}
```

</details>

---

## Summary

For CCIE EI, focus on the following skills:

- Recognizing Jinja2 expressions, statements, and comments.
- Inserting variable values into configuration templates.
- Accessing dictionaries, lists, and nested data.
- Evaluating basic expressions.
- Assigning variables using `set`.
- Recognizing undefined variables and incorrect data references.

The next page covers conditional statements and loops, which allow templates to generate configurations dynamically based on the supplied data.

---

## References

- [Jinja Template Designer Documentation](https://jinja.palletsprojects.com/en/stable/templates/)
- [Jinja Python API Documentation](https://jinja.palletsprojects.com/en/stable/api/)