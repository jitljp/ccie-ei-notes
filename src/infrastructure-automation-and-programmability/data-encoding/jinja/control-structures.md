# Conditional Statements and Loops

Jinja2 supports conditional statements and loops, allowing templates to generate different output depending on the supplied data.

In network automation, these features are particularly useful for:

- Including or excluding optional configuration commands.
- Generating configurations for multiple interfaces.
- Generating VLANs, routing protocol neighbors, and ACL entries.
- Selecting configuration commands based on device or interface properties.

Unlike Python, Jinja2 uses explicit statements to mark the end of conditional and loop blocks.

The examples on this page assume that templates are rendered with `trim_blocks=True` and `lstrip_blocks=True` to avoid unnecessary blank lines and indentation.

These settings are covered in a subsequent page.

---

## Conditional Statements

### `if`

An `if` statement includes a block of text in the rendered output if a condition evaluates to true.

Syntax:

```jinja2
{% if condition %}
text
{% endif %}
```

Consider the following YAML data:

```yaml
hostname: R1
ospf_enabled: true
ospf_process_id: 1
```

Template:

```jinja2
hostname {{ hostname }}
{% if ospf_enabled %}
!
router ospf {{ ospf_process_id }}
{% endif %}
```

Rendered output:

```text
hostname R1
!
router ospf 1
```

If `ospf_enabled` is false, the rendered output is:

```text
hostname R1
```

Unlike Python, Jinja2 does not require a colon after the condition.

The `endif` statement marks the end of the conditional block.

### `if` and `else`

An `else` block is rendered if the condition evaluates to false.

Consider the following YAML data:

```yaml
interface:
  name: GigabitEthernet1
  enabled: false
```

Template:

```jinja2
interface {{ interface.name }}
{% if interface.enabled %}
 no shutdown
{% else %}
 shutdown
{% endif %}
```

Rendered output:

```text
interface GigabitEthernet1
 shutdown
```

If `interface.enabled` is true, the template generates `no shutdown` instead.

As discussed in the previous page, a simple conditional statement like this can also be written as an inline conditional expression:

```jinja2
interface {{ interface.name }}
 {{ "no shutdown" if interface.enabled else "shutdown" }}
```

### `if`, `elif`, and `else`

The `elif` statement allows additional conditions to be evaluated if previous conditions are false.

Consider the following YAML data:

```yaml
interface:
  name: GigabitEthernet1
  mode: trunk
```

Template:

```jinja2
interface {{ interface.name }}
{% if interface.mode == "access" %}
 switchport
 switchport mode access
{% elif interface.mode == "trunk" %}
 switchport
 switchport mode trunk
{% else %}
 no switchport
{% endif %}
```

Rendered output:

```text
interface GigabitEthernet1
 switchport
 switchport mode trunk
```

Conditions are evaluated in order. Only the first matching block is rendered.

The optional `else` block is rendered if none of the preceding conditions evaluate to true.

### Combining Conditions

Conditions can use comparison, logical, and membership operators.

For example:

```jinja2
{% if interface.enabled and interface.mtu > 1500 %}
 mtu {{ interface.mtu }}
{% endif %}
```

The MTU command is generated only if the interface is enabled and its MTU is greater than 1500.

Another example:

```jinja2
{% if device.role in ["hub", "spoke"] %}
 ip routing
{% endif %}
```

The command is generated if the device's role is either `hub` or `spoke`.

### Truthiness

Like Python, Jinja2 can evaluate non-Boolean values in conditional statements.

The following values evaluate to false:

- `false`
- `none`
- Zero
- Empty strings
- Empty lists
- Empty dictionaries

Nonempty strings and collections, and nonzero numbers, generally evaluate to true.

For example:

```jinja2
{% if interface.description %}
 description {{ interface.description }}
{% endif %}
```

If `interface.description` is an empty string or `none`, the description command is omitted.

Be careful when representing Boolean values in YAML.

```yaml
enabled: false
```

This represents the Boolean value `False` in Python.

However:

```yaml
enabled: "false"
```

This represents a nonempty string, which evaluates to true in a conditional statement.

---

## `for` Loops

A `for` loop renders a block of text once for each element in an iterable object, such as a list.

Syntax:

```jinja2
{% for item in collection %}
text
{% endfor %}
```

The `endfor` statement marks the end of the loop.

### Iterating over a List

Consider the following YAML data:

```yaml
vlans:
  - 10
  - 20
  - 30
```

Template:

```jinja2
{% for vlan in vlans %}
vlan {{ vlan }}
!
{% endfor %}
```

Rendered output:

```text
vlan 10
!
vlan 20
!
vlan 30
!
```

During each iteration, the `vlan` variable represents the current element of the list.

### Iterating over a List of Dictionaries

Lists of dictionaries are particularly common in network automation.

Consider the following YAML data:

```yaml
interfaces:
  - name: GigabitEthernet1
    ip_address: 192.168.1.1
    subnet_mask: 255.255.255.0
  - name: Loopback0
    ip_address: 1.1.1.1
    subnet_mask: 255.255.255.255
```

Template:

```jinja2
{% for interface in interfaces %}
interface {{ interface.name }}
 ip address {{ interface.ip_address }} {{ interface.subnet_mask }}
 no shutdown
!
{% endfor %}
```

Rendered output:

```text
interface GigabitEthernet1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
!
```

During each iteration, the `interface` variable represents a dictionary containing the properties of one interface.

Additional interfaces can be configured by adding entries to the YAML list without modifying the template.

---

## Iterating over Dictionaries

Like Python, iterating directly over a dictionary iterates over its keys.

Consider the following YAML data:

```yaml
vlans:
  10: USERS
  20: SERVERS
  30: MANAGEMENT
```

Template:

```jinja2
{% for vlan_id in vlans %}
vlan {{ vlan_id }}
 name {{ vlans[vlan_id] }}
!
{% endfor %}
```

Rendered output:

```text
vlan 10
 name USERS
!
vlan 20
 name SERVERS
!
vlan 30
 name MANAGEMENT
!
```

### Using `items()`

The dictionary's `items()` method allows the key and value to be accessed simultaneously.

The preceding template can be rewritten as follows:

```jinja2
{% for vlan_id, vlan_name in vlans.items() %}
vlan {{ vlan_id }}
 name {{ vlan_name }}
!
{% endfor %}
```

This produces the same output.

The syntax is similar to iterating over dictionary items in Python.

| Expression | Iterates Over |
|---|---|
| `dictionary` | Keys |
| `dictionary.keys()` | Keys |
| `dictionary.values()` | Values |
| `dictionary.items()` | Key-value pairs |

---

## Combining Loops and Conditionals

Conditional statements can be placed inside loops to generate different output for each item.

Consider the following YAML data:

```yaml
interfaces:
  - name: GigabitEthernet1
    description: WAN Link
    enabled: true
  - name: GigabitEthernet2
    description: ""
    enabled: false
```

Template:

```jinja2
{% for interface in interfaces %}
interface {{ interface.name }}
{% if interface.description %}
 description {{ interface.description }}
{% endif %}
{% if interface.enabled %}
 no shutdown
{% else %}
 shutdown
{% endif %}
!
{% endfor %}
```

Rendered output:

```text
interface GigabitEthernet1
 description WAN Link
 no shutdown
!
interface GigabitEthernet2
 shutdown
!
```

The loop generates a configuration section for every interface.

The conditional statements determine which commands are included in each section.

This is one of the most common patterns in network configuration templates.

### Filtering Loop Items

A condition can also be used to exclude certain items from a loop.

For example, the following template generates configurations only for enabled interfaces:

```jinja2
{% for interface in interfaces %}
{% if interface.enabled %}
interface {{ interface.name }}
 no shutdown
!
{% endif %}
{% endfor %}
```

Jinja2 also supports filtering directly in the `for` statement:

```jinja2
{% for interface in interfaces if interface.enabled %}
interface {{ interface.name }}
 no shutdown
!
{% endfor %}
```

Both templates produce the following output:

```text
interface GigabitEthernet1
 no shutdown
!
```

---

## Nested Loops

A loop can be placed inside another loop to process nested data structures.

Consider the following YAML data:

```yaml
vrfs:
  - name: CUSTOMER_A
    rd: "65000:10"
    route_targets:
      - "65000:10"
      - "65000:100"
  - name: CUSTOMER_B
    rd: "65000:20"
    route_targets:
      - "65000:20"
```

Template:

```jinja2
{% for vrf in vrfs %}
vrf definition {{ vrf.name }}
 rd {{ vrf.rd }}
 address-family ipv4
{% for rt in vrf.route_targets %}
  route-target both {{ rt }}
{% endfor %}
 exit-address-family
!
{% endfor %}
```

Rendered output:

```text
vrf definition CUSTOMER_A
 rd 65000:10
 address-family ipv4
  route-target both 65000:10
  route-target both 65000:100
 exit-address-family
!
vrf definition CUSTOMER_B
 rd 65000:20
 address-family ipv4
  route-target both 65000:20
 exit-address-family
!
```

The outer loop iterates over the VRFs.

For each VRF, the inner loop iterates over its route targets.

Nested loops are useful when working with hierarchical configuration data.

---

## The `loop` Variable

Within a `for` loop, Jinja2 provides a special variable named `loop` containing information about the current loop.

Some useful attributes include the following:

| Attribute | Description |
|---|---|
| `loop.index` | Current iteration number, starting at 1 |
| `loop.index0` | Current iteration number, starting at 0 |
| `loop.first` | True during the first iteration |
| `loop.last` | True during the last iteration |
| `loop.length` | Total number of items in the loop |

### Generating Sequence Numbers

The `loop.index` attribute is useful for generating configuration sequence numbers.

Consider the following YAML data:

```yaml
prefixes:
  - 10.0.1.0/24
  - 10.0.2.0/24
  - 10.0.3.0/24
```

Template:

```jinja2
{% for prefix in prefixes %}
ip prefix-list PL-NETWORKS seq {{ loop.index * 10 }} permit {{ prefix }}
{% endfor %}
```

Rendered output:

```text
ip prefix-list PL-NETWORKS seq 10 permit 10.0.1.0/24
ip prefix-list PL-NETWORKS seq 20 permit 10.0.2.0/24
ip prefix-list PL-NETWORKS seq 30 permit 10.0.3.0/24
```

The sequence numbers are calculated automatically based on the current iteration.

### Detecting the First and Last Iterations

The `loop.first` and `loop.last` attributes can be used to generate text only during specific iterations.

For example:

```jinja2
{% for prefix in prefixes %}
{% if loop.first %}
! Beginning of prefix list
{% endif %}
ip prefix-list PL-NETWORKS seq {{ loop.index * 10 }} permit {{ prefix }}
{% if loop.last %}
! End of prefix list
{% endif %}
{% endfor %}
```

Rendered output:

```text
! Beginning of prefix list
ip prefix-list PL-NETWORKS seq 10 permit 10.0.1.0/24
ip prefix-list PL-NETWORKS seq 20 permit 10.0.2.0/24
ip prefix-list PL-NETWORKS seq 30 permit 10.0.3.0/24
! End of prefix list
```

---

## The `range()` Function

Like Python, Jinja2 provides a `range()` function that generates a range of integers.

For example:

```jinja2
{% for vlan in range(10, 14) %}
vlan {{ vlan }}
{% endfor %}
```

Rendered output:

```text
vlan 10
vlan 11
vlan 12
vlan 13
```

The stop value is excluded from the range.

The supported forms are:

| Syntax | Description |
|---|---|
| `range(stop)` | Start at zero |
| `range(start, stop)` | Specify the starting value |
| `range(start, stop, step)` | Specify the starting value and increment |

This function is useful when generating sequential VLAN IDs, interface numbers, or other numeric configuration parameters.

---

## Jinja2 vs. Python Control Structures

Although Jinja2 control structures resemble those in Python, there are some important differences.

| Characteristic | Python | Jinja2 |
|---|---|---|
| Statement delimiters | None | `{% ... %}` |
| Colon after condition or loop declaration | Required | Not used |
| Block structure | Indentation | Explicit closing statements |
| End of conditional block | Dedentation | `{% endif %}` |
| End of loop | Dedentation | `{% endfor %}` |
| Output | Explicit functions such as `print()` | Template text and expressions |
| `while` loops | Supported | Not supported |
| `break` and `continue` | Supported | Require the loop controls extension |

Indentation does not determine the structure of Jinja2 control blocks, but whitespace can affect the rendered output.

For network configuration templates, remember that indentation intended to appear in the generated configuration must be included in the template.

---

## Practice Exercises

Use the Python rendering script introduced in the previous page to load the YAML data, render the templates, and verify the generated configurations.

### Exercise 1: Generate Switchport Configurations

Given the following YAML data:

```yaml
interfaces:
  - name: GigabitEthernet1/0/1
    mode: access
    vlan: 10
    enabled: true
  - name: GigabitEthernet1/0/2
    mode: trunk
    allowed_vlans: "10,20,30"
    enabled: true
  - name: GigabitEthernet1/0/3
    mode: access
    vlan: 20
    enabled: false
```

Write a Jinja2 template that performs the following tasks:

1. Iterate over all interfaces.
2. Configure each interface as either an access port or a trunk port.
3. Configure the appropriate access VLAN or allowed VLAN list.
4. Generate `shutdown` or `no shutdown` based on the `enabled` value.

Expected output:

```text
interface GigabitEthernet1/0/1
 switchport mode access
 switchport access vlan 10
 no shutdown
!
interface GigabitEthernet1/0/2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
!
interface GigabitEthernet1/0/3
 switchport mode access
 switchport access vlan 20
 shutdown
!
```

<details>
<summary>Show Solution</summary>

```jinja2
{% for interface in interfaces %}
interface {{ interface.name }}
{% if interface.mode == "access" %}
 switchport mode access
 switchport access vlan {{ interface.vlan }}
{% elif interface.mode == "trunk" %}
 switchport mode trunk
 switchport trunk allowed vlan {{ interface.allowed_vlans }}
{% endif %}
 {{ "no shutdown" if interface.enabled else "shutdown" }}
!
{% endfor %}
```

</details>

### Exercise 2: Generate a BGP Configuration

Given the following YAML data:

```yaml
bgp:
  asn: 65000
  router_id: 1.1.1.1
  neighbors:
    192.168.12.2:
      remote_as: 65002
      description: R2
    192.168.13.3:
      remote_as: 65003
      description: R3
  networks:
    - prefix: 10.0.1.0
      mask: 255.255.255.0
    - prefix: 10.0.2.0
      mask: 255.255.255.0
```

Write a Jinja2 template that performs the following tasks:

1. Configure the BGP ASN and router ID.
2. Iterate over the neighbor dictionary using `items()`.
3. Configure each neighbor's remote AS and description.
4. Activate each neighbor under the IPv4 unicast address family.
5. Advertise all listed networks under the address family.

Expected output:

```text
router bgp 65000
 bgp router-id 1.1.1.1
 no bgp default ipv4-unicast
 neighbor 192.168.12.2 remote-as 65002
 neighbor 192.168.12.2 description R2
 neighbor 192.168.13.3 remote-as 65003
 neighbor 192.168.13.3 description R3
 address-family ipv4 unicast
  neighbor 192.168.12.2 activate
  neighbor 192.168.13.3 activate
  network 10.0.1.0 mask 255.255.255.0
  network 10.0.2.0 mask 255.255.255.0
 exit-address-family
```

<details>
<summary>Show Solution</summary>

```jinja2
router bgp {{ bgp.asn }}
 bgp router-id {{ bgp.router_id }}
 no bgp default ipv4-unicast
{% for address, neighbor in bgp.neighbors.items() %}
 neighbor {{ address }} remote-as {{ neighbor.remote_as }}
 neighbor {{ address }} description {{ neighbor.description }}
{% endfor %}
 address-family ipv4 unicast
{% for address in bgp.neighbors %}
  neighbor {{ address }} activate
{% endfor %}
{% for network in bgp.networks %}
  network {{ network.prefix }} mask {{ network.mask }}
{% endfor %}
 exit-address-family
```

</details>

### Exercise 3: Generate an Extended ACL

Given the following YAML data:

```yaml
acl:
  name: WAN-IN
  entries:
    - action: permit
      protocol: tcp
      source: any
      destination: host 192.168.1.10
      port: 443
    - action: permit
      protocol: icmp
      source: any
      destination: any
      port: null
    - action: deny
      protocol: ip
      source: any
      destination: any
      port: null
```

Write a Jinja2 template that performs the following tasks:

1. Generate the named extended ACL.
2. Iterate over the ACL entries.
3. Generate sequence numbers starting at 10 and incrementing by 10.
4. Include `eq` and the destination port only if a port is specified.

Expected output:

```text
ip access-list extended WAN-IN
 10 permit tcp any host 192.168.1.10 eq 443
 20 permit icmp any any
 30 deny ip any any
```

<details>
<summary>Show Solution</summary>

```jinja2
ip access-list extended {{ acl.name }}
{% for entry in acl.entries %}
 {{ loop.index * 10 }} {{ entry.action }} {{ entry.protocol }} {{ entry.source }} {{ entry.destination }}{{ " eq " ~ entry.port if entry.port is not none else "" }}
{% endfor %}
```

Alternatively, a conditional statement can be used within the same line:

```jinja2
ip access-list extended {{ acl.name }}
{% for entry in acl.entries %}
 {{ loop.index * 10 }} {{ entry.action }} {{ entry.protocol }} {{ entry.source }} {{ entry.destination }}{% if entry.port is not none %} eq {{ entry.port }}{% endif %}{{ "\n" }}
{% endfor %}
```

The explicit newline in the second solution prevents `trim_blocks=True` from removing the newline following the `endif` statement.

The `none` test is covered in the next page.

</details>

---

## Summary

For CCIE EI, focus on the following skills:

- Writing `if`, `elif`, and `else` statements.
- Iterating over lists and dictionaries using `for` loops.
- Iterating over dictionary key-value pairs using `items()`.
- Combining loops and conditional statements.
- Writing nested loops to process hierarchical data.
- Using `loop.index` to generate sequence numbers.
- Generating repeated configuration sections from structured data.

The next page covers filters, tests, and default values, which provide additional control over how data is evaluated and rendered.

---

## References

- [Jinja Template Designer Documentation: Control Structures](https://jinja.palletsprojects.com/en/stable/templates/#list-of-control-structures)
- [Jinja Template Designer Documentation: Expressions](https://jinja.palletsprojects.com/en/stable/templates/#expressions)