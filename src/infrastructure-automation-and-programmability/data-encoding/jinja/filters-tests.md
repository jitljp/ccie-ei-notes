# Filters, Tests, and Default Values

Jinja2 provides **filters** and **tests** to manipulate and evaluate data within templates.

- **Filters** transform values.
- **Tests** evaluate values and return a Boolean result.

These features are particularly useful when formatting configuration commands and handling optional or missing configuration parameters.

---

## Filters

A filter transforms a value before it is used in a template.

Filters are applied using the pipe (`|`) operator.

Syntax:

```jinja2
{{ variable | filter }}
```

Some filters accept arguments:

```jinja2
{{ variable | filter(argument) }}
```

For example:

```jinja2
{{ hostname | upper }}
```

If `hostname` is `r1`, the rendered output is:

```text
R1
```

Applying a filter does not modify the original variable.

### Common Filters

The following filters are particularly useful in network automation.

| Filter | Description |
|---|---|
| `upper` | Convert a string to uppercase |
| `lower` | Convert a string to lowercase |
| `trim` | Remove leading and trailing whitespace |
| `replace` | Replace text within a string |
| `join` | Combine iterable elements into a string |
| `length` | Return the number of elements or characters |
| `int` | Convert a value to an integer |
| `string` | Convert a value to a string |
| `default` | Provide a fallback value for an undefined variable |
| `sort` | Return a sorted list of elements |

### String Filters

Consider the following YAML data:

```yaml
hostname: r1
description: "  WAN Link  "
interface: GigabitEthernet1
```

Template:

```jinja2
hostname {{ hostname | upper }}
description {{ description | trim }}
{{ interface | replace("GigabitEthernet", "Gi") }}
```

Rendered output:

```text
hostname R1
description WAN Link
Gi1
```

### The `join` Filter

The `join` filter combines the elements of an iterable into a string, using a specified separator.

Consider the following YAML data:

```yaml
allowed_vlans:
  - 10
  - 20
  - 30
```

Template:

```jinja2
switchport trunk allowed vlan {{ allowed_vlans | join(",") }}
```

Rendered output:

```text
switchport trunk allowed vlan 10,20,30
```

Unlike Python's string `join()` method, Jinja2's `join` filter automatically converts non-string elements to strings.

### The `length` Filter

The `length` filter returns the number of elements in a collection or characters in a string.

Consider the following YAML data:

```yaml
neighbors:
  - 192.168.12.2
  - 192.168.13.3
  - 192.168.14.4
```

Template:

```jinja2
Total neighbors: {{ neighbors | length }}
```

Rendered output:

```text
Total neighbors: 3
```

The `length` filter serves a similar purpose to Python's `len()` function.

### Type Conversion Filters

The `int` and `string` filters convert values between data types.

Consider the following YAML data:

```yaml
base_asn: "65000"
site_id: 10
```

The `base_asn` value is a string, whereas `site_id` is an integer.

Template:

```jinja2
router bgp {{ (base_asn | int) + site_id }}
```

Rendered output:

```text
router bgp 65010
```

Note that the `int` filter returns `0` by default if conversion fails. An alternative fallback value can be specified as an argument.

```jinja2
{{ value | int(-1) }}
```

When possible, define values using the appropriate data types in the original YAML data rather than relying on type conversion within the template.

### Chaining Filters

Multiple filters can be applied to the same value.

Filters are evaluated from left to right, with the result of each filter passed to the next filter.

Consider the following YAML data:

```yaml
hostname: "  r1  "
vlans: [30, 10, 20]
```

Template:

```jinja2
hostname {{ hostname | trim | upper }}
switchport trunk allowed vlan {{ vlans | sort | join(",") }}
```

Rendered output:

```text
hostname R1
switchport trunk allowed vlan 10,20,30
```

---

## Default Values

The `default` filter provides a fallback value when a variable is undefined.

Syntax:

```jinja2
{{ variable | default(fallback_value) }}
```

Consider the following YAML data:

```yaml
interface:
  name: GigabitEthernet1
  description: WAN Link
```

The `mtu` key is not defined.

Template:

```jinja2
interface {{ interface.name }}
 description {{ interface.description }}
 mtu {{ interface.mtu | default(1500) }}
```

Rendered output:

```text
interface GigabitEthernet1
 description WAN Link
 mtu 1500
```

If the YAML data contains an `mtu` value of `9000`, the template generates:

```text
interface GigabitEthernet1
 description WAN Link
 mtu 9000
```

The `default` filter allows optional configuration parameters to be omitted from the input data.

### Undefined vs. False Values

By default, the `default` filter uses the fallback value only if the original value is undefined.

It does not replace defined values such as:

- `false`
- `none`
- `0`
- Empty strings
- Empty lists
- Empty dictionaries

Consider the following YAML data:

```yaml
description: ""
```

Template:

```jinja2
description {{ description | default("UNUSED") }}
```

Rendered output:

```text
description
```

The fallback value is not used because `description` is defined, even though its value is an empty string.

### Applying Defaults to Falsy Values

An optional second argument of `true` causes the `default` filter to use the fallback value if the original value is either undefined or evaluates to false.

```jinja2
{{ variable | default(fallback_value, true) }}
```

Using the previous YAML data:

```jinja2
description {{ description | default("UNUSED", true) }}
```

Rendered output:

```text
description UNUSED
```

The following table summarizes the difference.

| Value of `x` | `x \| default(1500)` | `x \| default(1500, true)` |
|---|---|---|
| Undefined | `1500` | `1500` |
| `9000` | `9000` | `9000` |
| `0` | `0` | `1500` |
| `false` | `False` | `1500` |
| `none` | `None` | `1500` |
| Empty string | Empty string | `1500` |

Be careful when using the second argument. A value of `false` or `0` might be intentional and should not necessarily be replaced.

Also note that a default value for a nested attribute does not necessarily protect against an undefined parent object.

For example, if `interface` itself is undefined, the following expression can raise an error:

```jinja2
{{ interface.mtu | default(1500) }}
```

---

## Tests

A **test** evaluates a value and returns either true or false.

Tests are applied using the `is` operator.

Syntax:

```jinja2
variable is test
```

A test can be negated using `is not`.

```jinja2
variable is not test
```

Tests are commonly used in conditional statements.

```jinja2
{% if variable is test %}
text
{% endif %}
```

### Common Tests

| Test | Description |
|---|---|
| `defined` | Check whether a value is defined |
| `undefined` | Check whether a value is undefined |
| `none` | Check whether a value is `None` |
| `string` | Check whether a value is a string |
| `number` | Check whether a value is a number |
| `mapping` | Check whether a value is a mapping |
| `iterable` | Check whether a value is iterable |

For CCIE EI, prioritize the `defined`, `undefined`, and `none` tests.

---

## Checking for Defined Variables

The `defined` test checks whether a variable or attribute exists.

Consider the following YAML data:

```yaml
interface:
  name: GigabitEthernet1
  description: WAN Link
```

Template:

```jinja2
interface {{ interface.name }}
 description {{ interface.description }}
{% if interface.mtu is defined %}
 mtu {{ interface.mtu }}
{% endif %}
 no shutdown
```

Rendered output:

```text
interface GigabitEthernet1
 description WAN Link
 no shutdown
```

Because `interface.mtu` is undefined, the MTU command is omitted.

If the YAML data includes an `mtu` value, the corresponding command is generated.

This allows optional configuration commands to be included only when the relevant parameters are provided.

### The `undefined` Test

The `undefined` test is the opposite of the `defined` test.

```jinja2
{% if interface.mtu is undefined %}
 mtu 1500
{% endif %}
```

The following condition is equivalent:

```jinja2
{% if interface.mtu is not defined %}
 mtu 1500
{% endif %}
```

---

## Checking for Null Values

The `none` test checks whether a value is `None`.

A YAML null value is converted to Python's `None` when deserialized using PyYAML.

Consider the following YAML data:

```yaml
interface:
  name: GigabitEthernet1
  description: null
```

Template:

```jinja2
interface {{ interface.name }}
{% if interface.description is not none %}
 description {{ interface.description }}
{% endif %}
 no shutdown
```

Rendered output:

```text
interface GigabitEthernet1
 no shutdown
```

The description command is omitted because the value is `none`.

### Undefined vs. None

An undefined variable and a variable whose value is `none` are not equivalent.

Consider the following YAML data:

```yaml
interface:
  name: GigabitEthernet1
  description: null
```

The `description` key exists, but its value is `none`.

The `mtu` key does not exist.

| Expression | Result |
|---|---|
| `interface.description is defined` | True |
| `interface.description is undefined` | False |
| `interface.description is none` | True |
| `interface.mtu is defined` | False |
| `interface.mtu is undefined` | True |
| `interface.mtu is none` | False |

To include a configuration command only when a parameter exists and is not null, combine both tests.

```jinja2
{% if interface.description is defined and interface.description is not none %}
 description {{ interface.description }}
{% endif %}
```

If empty strings should also be excluded, a truthiness check can be used with the `defined` test:

```jinja2
{% if interface.description is defined and interface.description %}
 description {{ interface.description }}
{% endif %}
```

---

## Filters vs. Tests

Filters and tests serve different purposes.

| Characteristic | Filter | Test |
|---|---|---|
| Purpose | Transform a value | Evaluate a value |
| Operator | `\|` | `is` |
| Result | Depends on the filter | Boolean |
| Example | `hostname \| upper` | `hostname is defined` |
| Example | `vlans \| length` | `vlans is iterable` |

Filters can also be used within conditional statements.

For example:

```jinja2
{% if neighbors | length > 0 %}
router bgp {{ asn }}
{% endif %}
```

The `length` filter returns the number of neighbors, and the comparison determines whether the conditional block is rendered.

---

## Practice Exercises

Use the Python rendering script introduced in previous pages to load the YAML data, render the templates, and verify the generated configurations.

### Exercise 1: Generate Trunk Interface Configurations

Given the following YAML data:

```yaml
interfaces:
  - name: GigabitEthernet1/0/1
    description: uplink to sw2
    allowed_vlans: [30, 10, 20]
    native_vlan: 999
  - name: GigabitEthernet1/0/2
    description: uplink to sw3
    allowed_vlans: [40, 10, 20]
```

Write a Jinja2 template that performs the following tasks:

1. Iterate over all interfaces.
2. Convert each interface description to uppercase.
3. Sort the allowed VLANs and combine them into a comma-separated string.
4. Use VLAN 1 as the native VLAN if no native VLAN is specified.
5. Enable each interface.

Expected output:

```text
interface GigabitEthernet1/0/1
 description UPLINK TO SW2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport trunk native vlan 999
 no shutdown
!
interface GigabitEthernet1/0/2
 description UPLINK TO SW3
 switchport mode trunk
 switchport trunk allowed vlan 10,20,40
 switchport trunk native vlan 1
 no shutdown
!
```

<details>
<summary>Show Solution</summary>

```jinja2
{% for interface in interfaces %}
interface {{ interface.name }}
 description {{ interface.description | upper }}
 switchport mode trunk
 switchport trunk allowed vlan {{ interface.allowed_vlans | sort | join(",") }}
 switchport trunk native vlan {{ interface.native_vlan | default(1) }}
 no shutdown
!
{% endfor %}
```

</details>

### Exercise 2: Handle Optional Interface Parameters

Given the following YAML data:

```yaml
interfaces:
  - name: GigabitEthernet1
    description: WAN Link
    mtu: 9000
    enabled: true
  - name: GigabitEthernet2
    description: null
    enabled: false
  - name: GigabitEthernet3
```

Write a Jinja2 template that performs the following tasks:

1. Iterate over all interfaces.
2. Include a description command only if the description is defined and is not null.
3. Include an MTU command only if the MTU is defined.
4. Generate `shutdown` or `no shutdown` based on the `enabled` value.
5. If `enabled` is undefined, assume that the interface should be shut down.

Expected output:

```text
interface GigabitEthernet1
 description WAN Link
 mtu 9000
 no shutdown
!
interface GigabitEthernet2
 shutdown
!
interface GigabitEthernet3
 shutdown
!
```

<details>
<summary>Show Solution</summary>

```jinja2
{% for interface in interfaces %}
interface {{ interface.name }}
{% if interface.description is defined and interface.description is not none %}
 description {{ interface.description }}
{% endif %}
{% if interface.mtu is defined %}
 mtu {{ interface.mtu }}
{% endif %}
 {{ "no shutdown" if interface.enabled | default(false) else "shutdown" }}
!
{% endfor %}
```

The `defined` test prevents missing configuration parameters from generating incomplete commands.

The `none` test prevents null descriptions from being rendered.

The `default(false)` filter treats an undefined `enabled` value as false.

</details>

---

## Summary

For CCIE EI, focus on the following skills:

- Applying filters using the pipe (`|`) operator.
- Chaining multiple filters.
- Using `join` to generate delimited strings.
- Using common string and type conversion filters.
- Providing fallback values using `default`.
- Understanding the difference between undefined, null, and falsy values.
- Evaluating values using `is` and `is not`.
- Handling optional configuration parameters using `defined` and `none`.

Jinja2 provides many additional filters and tests, but memorizing all of them is unnecessary. Prioritize the ability to generate configurations from structured data and handle missing or optional parameters correctly.

The next page covers loading and rendering Jinja2 templates with Python.

---

## References

- [Jinja Template Designer Documentation: Filters](https://jinja.palletsprojects.com/en/stable/templates/#list-of-builtin-filters)
- [Jinja Template Designer Documentation: Tests](https://jinja.palletsprojects.com/en/stable/templates/#list-of-builtin-tests)