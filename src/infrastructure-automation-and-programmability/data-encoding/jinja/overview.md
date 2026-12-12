# 5.1.d Jinja

**Jinja (Jinja2)** is a template engine for Python that generates text by combining templates with input data.

Although Jinja was originally developed for generating web content, it can generate any text-based content, including network device configurations.

Unlike JSON, XML, and YAML, Jinja is not a data serialization format. It is a templating language that supports variables, expressions, conditional statements, loops, and other features.

Jinja template files commonly use the `.j2` or `.jinja2` filename extension, although no specific extension is required.

---

## Templates and Rendering

A **template** defines the structure of the desired output, using variables and other expressions to represent dynamic content.

**Rendering** is the process of combining a template with input data to generate the final output.

```text
+-------------------+     +-------------------+
|     Template      |     |    Input Data     |
| Defines structure |     |  Defines values   |
+---------+---------+     +---------+---------+
          |                         |
          +------------+------------+
                       |
                       v
             +-------------------+
             |   Jinja2 Engine   |
             |     Rendering     |
             +---------+---------+
                       |
                       v
             +-------------------+
             |  Generated Text   |
             +-------------------+
```

For example, consider the following Jinja2 template:

```jinja2
hostname {{ hostname }}
!
interface Loopback0
 ip address {{ loopback_ip }} 255.255.255.255
```

The following YAML data provides values for the template variables:

```yaml
hostname: R1
loopback_ip: 1.1.1.1
```

After rendering the template using the input data, the resulting configuration is:

```text
hostname R1
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
```

The same template can be reused to generate configurations for multiple devices by providing different input data.

---

## Jinja2 Syntax

Jinja2 uses three primary types of delimiters to distinguish template instructions from ordinary text.

| Syntax | Purpose |
|---|---|
| `{{ ... }}` | Evaluate an expression and insert its value into the output |
| `{% ... %}` | Execute a statement, such as a conditional or loop |
| `{# ... #}` | Include a comment that is excluded from the output |

### Expressions

Expressions insert values into the rendered output.

```jinja2
hostname {{ hostname }}
```

If `hostname` is `R1`, the rendered output is:

```text
hostname R1
```

### Statements

Statements control the logic of the template.

For example, a conditional statement can determine whether a configuration command is included:

```jinja2
{% if ospf_enabled %}
router ospf 1
{% endif %}
```

If `ospf_enabled` is true, the OSPF configuration command is included in the output.

Loops can generate repeated configuration sections, such as interface configurations, VLANs, or BGP neighbors.

### Comments

Comments document the template without appearing in the rendered output.

```jinja2
{# Configure the device hostname #}
hostname {{ hostname }}
```

If `hostname` is `R1`, the rendered output is:

```text
hostname R1
```

---

## Jinja2 in Network Automation

Jinja2 allows configuration logic to be separated from device-specific data.

Some common applications include:

| Application | Purpose |
|---|---|
| Interface configuration | Generate interface configurations using IP addresses, descriptions, and other parameters |
| VLAN configuration | Generate VLAN configurations from a list of VLANs |
| Routing protocols | Generate routing protocol configurations and neighbor relationships |
| Access control lists | Generate ACL entries from structured data |
| Configuration standardization | Generate consistent configurations across multiple devices |
| Configuration reports | Generate human-readable reports from operational data |

For example, the following YAML data defines three VLANs:

```yaml
vlans:
  - id: 10
    name: USERS
  - id: 20
    name: SERVERS
  - id: 30
    name: MANAGEMENT
```

A Jinja2 template can iterate over the list of VLANs:

```jinja2
{% for vlan in vlans %}
vlan {{ vlan.id }}
 name {{ vlan.name }}
!
{% endfor %}
```

When rendered with appropriate whitespace settings, the resulting configuration is:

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

Additional VLANs can be configured by modifying the YAML data without modifying the template.

This approach provides several benefits:

- Reduces repetitive manual configuration.
- Improves configuration consistency.
- Separates configuration parameters from configuration logic.
- Allows templates to be reused across multiple devices.
- Simplifies large-scale configuration changes.

---

## Jinja2 and Python

Jinja2 is not included in the Python standard library.

Install Jinja2 using `pip`:

```bash
python3 -m pip install jinja2
```

The `jinja2` package provides classes and methods for loading and rendering templates.

The following example renders a simple template using a Python dictionary:

```python
from jinja2 import Template

device = {
    "hostname": "R1",
    "loopback_ip": "1.1.1.1"
}

template = Template("""hostname {{ hostname }}
!
interface Loopback0
 ip address {{ loopback_ip }} 255.255.255.255""")

configuration = template.render(**device)

print(configuration)
```

Output:

```text
hostname R1
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
```

In this example:

- `Template()` creates a template object from a string.
- `render()` renders the template using the supplied variables.
- `**device` unpacks the dictionary into keyword arguments.
- The rendered configuration is returned as a Python string.

Templates can also be stored in separate files and loaded by Python scripts.

In practice, configuration parameters are often stored in YAML files, loaded using PyYAML, and passed to Jinja2 for rendering.

---

## Configuration Generation vs. Deployment

Jinja2 generates configuration text. It does not establish connections to network devices or apply configurations.

A complete configuration automation workflow might involve the following steps:

```text
+----------------------+
|      YAML File       |
| Configuration Data   |
+----------+-----------+
           |
           v
+----------------------+
|    Python Script     |
|    Load YAML Data    |
+----------+-----------+
           |
           v
+----------------------+     +------------------+
|       Jinja2         |<----|  Template File   |
|   Render Template    |     +------------------+
+----------+-----------+
           |
           v
+----------------------+
|    Configuration     |
|    Text (String)     |
+----------+-----------+
           |
           v
+----------------------+
|  Configuration Tool  |
|   Deploy Commands    |
+----------+-----------+
           |
           v
+----------------------+
|    Network Device    |
+----------------------+
```

The generated configuration can be displayed, saved to a file, or deployed using a separate automation tool.

The generated configuration should be reviewed or validated before deployment.

---

## CCIE EI Learning Objectives

CCIE EI candidates should be comfortable performing the following tasks:

- Reading and interpreting Jinja2 templates.
- Writing templates containing variables and expressions.
- Accessing values in dictionaries and lists.
- Using conditional statements and loops.
- Using common filters, tests, and default values.
- Controlling whitespace in rendered configurations.
- Loading and rendering templates using Python.
- Recognizing and correcting common template errors.
- Generating IOS XE configurations using YAML data and Jinja2 templates.

Advanced Jinja2 features, such as macros, template inheritance, and custom extensions, are a lower study priority than proficiency in practical configuration generation.

The following pages develop these skills:

- [Jinja2 Templates, Variables, and Expressions](variables.md)
- [Conditional Statements and Loops](control-structures.md)
- [Filters, Tests, and Default Values](filters-tests.md)
- [Rendering Jinja2 Templates with Python](python-jinja.md)
- [Generating IOS XE Configurations with YAML and Jinja2](configuration-generation.md)

---

## References

- [Official Jinja Documentation](https://jinja.palletsprojects.com/)
- [Jinja Template Designer Documentation](https://jinja.palletsprojects.com/en/stable/templates/)
- [Jinja Python API Documentation](https://jinja.palletsprojects.com/en/stable/api/)