# Rendering Jinja2 Templates with Python

The `jinja2` package provides classes and methods for loading and rendering Jinja2 templates using Python.

Jinja2 is not included in the Python standard library.

Install Jinja2 if it is not already available in your Python environment:

```bash
python3 -m pip install jinja2
```

On Windows, if using the `py` launcher:

```powershell
py -m pip install jinja2
```

If necessary, install it in a [virtual environment](../../foundations/python/pip-venv.md).

There are two common approaches to rendering templates:

| Approach | Description |
|---|---|
| `Template` | Create a template directly from a string |
| `Environment` and `FileSystemLoader` | Load template files using a reusable Jinja2 environment |

Both approaches produce rendered text.

---

## The Template Class

The `Template` class creates a template object from a string.

Import the class:

```python
from jinja2 import Template
```

Create a template object using `Template()`:

```python
template = Template("hostname {{ hostname }}")
```

Render the template using the `render()` method:

```python
configuration = template.render(hostname="R1")

print(configuration)
```

Output:

```text
hostname R1
```

The `render()` method returns the rendered output as a Python string.

```python
print(type(configuration))
```

Output:

```text
<class 'str'>
```

Rendering a template does not modify the original template object.

The same template object can be rendered multiple times using different input data.

```python
print(template.render(hostname="R1"))
print(template.render(hostname="R2"))
print(template.render(hostname="R3"))
```

Output:

```text
hostname R1
hostname R2
hostname R3
```

---

## Passing Variables to a Template

The `render()` method accepts variables and their values as keyword arguments or as a mapping.

### Keyword Arguments

Consider the following template:

```python
from jinja2 import Template

template = Template("""hostname {{ hostname }}
!
interface Loopback0
 ip address {{ loopback_ip }} 255.255.255.255""")
```

Pass values as keyword arguments:

```python
configuration = template.render(
    hostname="R1",
    loopback_ip="1.1.1.1"
)

print(configuration)
```

Output:

```text
hostname R1
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
```

Each keyword argument becomes a variable in the template's context.

### Passing a Dictionary

Configuration parameters are often stored in a Python dictionary.

```python
device = {
    "hostname": "R1",
    "loopback_ip": "1.1.1.1"
}
```

The dictionary can be passed directly to `render()`:

```python
configuration = template.render(device)
```

Alternatively, use the `**` operator to unpack the dictionary into keyword arguments:

```python
configuration = template.render(**device)
```

Both approaches produce the same output for this dictionary.

The following three statements are equivalent:

```python
template.render(hostname="R1", loopback_ip="1.1.1.1")

template.render(device)

template.render(**device)
```

Each top-level dictionary key becomes a variable in the template's context.

### Passing a Dictionary as a Named Variable

A dictionary can also be passed as the value of a single named variable.

```python
template = Template("hostname {{ device.hostname }}")

device = {
    "hostname": "R1",
    "loopback_ip": "1.1.1.1"
}

print(template.render(device=device))
```

Output:

```text
hostname R1
```

Note the difference between these approaches:

| Method Call | Template Reference |
|---|---|
| `template.render(device)` | `{{ hostname }}` |
| `template.render(**device)` | `{{ hostname }}` |
| `template.render(device=device)` | `{{ device.hostname }}` |

The third approach preserves the dictionary as a nested object within the template's context.

---

## Loading Templates from Files

Templates are typically stored in separate files rather than embedded directly in Python scripts.

For example, create a file named `router.j2`:

```jinja2
hostname {{ hostname }}
!
interface Loopback0
 ip address {{ loopback_ip }} 255.255.255.255
 no shutdown
```

Read the template file and create a template object from its contents:

```python
from jinja2 import Template

with open("router.j2", "r", encoding="utf-8") as f:
    template = Template(f.read())

device = {
    "hostname": "R1",
    "loopback_ip": "1.1.1.1"
}

configuration = template.render(**device)

print(configuration)
```

Output:

```text
hostname R1
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

The `Template()` constructor accepts the contents of the template, not its filename.

For example, the following creates a template containing the literal text `router.j2`:

```python
template = Template("router.j2")
```

It does not load the file.

---

## Environment and FileSystemLoader

Jinja2 provides the `Environment` class to manage template loading and shared rendering settings.

The `FileSystemLoader` class loads templates from one or more filesystem directories.

Import both classes:

```python
from jinja2 import Environment, FileSystemLoader
```

Consider the following directory structure:

```text
project/
├── generate.py
└── templates/
    ├── router.j2
    └── switch.j2
```

Create a Jinja2 environment that searches the `templates` directory:

```python
env = Environment(
    loader=FileSystemLoader("templates")
)
```

Load a template using the environment's `get_template()` method:

```python
template = env.get_template("router.j2")
```

Render the template:

```python
configuration = template.render(
    hostname="R1",
    loopback_ip="1.1.1.1"
)

print(configuration)
```

The complete script is:

```python
from jinja2 import Environment, FileSystemLoader

env = Environment(
    loader=FileSystemLoader("templates")
)

template = env.get_template("router.j2")

configuration = template.render(
    hostname="R1",
    loopback_ip="1.1.1.1"
)

print(configuration)
```

Run the script from the `project` directory.

Relative paths supplied to `FileSystemLoader()` are interpreted relative to the current working directory, not necessarily the directory containing the Python script.

### Reusing an Environment

A single environment can be used to load multiple templates:

```python
router_template = env.get_template("router.j2")
switch_template = env.get_template("switch.j2")
```

All templates loaded through the environment use its shared settings.

This is particularly useful when generating configurations for different types of network devices.

### Template vs. Environment

| Operation | Template | Environment |
|---|---|---|
| Create a template from a string | `Template(text)` | `env.from_string(text)` |
| Load a template file | Read the file manually | `env.get_template(filename)` |
| Render a template | `template.render()` | `template.render()` |
| Share settings across templates | Less convenient | Supported |

For CCIE EI, be comfortable using both approaches.

---

## Whitespace Control

Jinja2 preserves most whitespace in a template by default.

This can result in unnecessary blank lines and indentation in generated configurations.

Consider the following template:

```jinja2
hostname {{ hostname }}
{% for vlan in vlans %}
vlan {{ vlan }}
{% endfor %}
```

Render it using the following input data:

```python
data = {
    "hostname": "SW1",
    "vlans": [10, 20, 30]
}
```

With the default whitespace settings, the rendered output contains blank lines:

```text
hostname SW1

vlan 10

vlan 20

vlan 30

```

The `for` and `endfor` statements do not directly generate text, but the line breaks surrounding them can remain in the output.

Jinja2 provides two settings that are particularly useful for generating network configurations.

| Setting | Effect |
|---|---|
| `trim_blocks=True` | Remove the first newline following a block tag |
| `lstrip_blocks=True` | Remove spaces and tabs preceding a block tag at the beginning of a line |

Both settings are disabled by default.

### trim_blocks

The `trim_blocks` setting removes the first newline immediately following a block tag (`{% ... %}`).

For example:

```python
template = Template(
    template_text,
    trim_blocks=True
)
```

The previous VLAN template now generates:

```text
hostname SW1
vlan 10
vlan 20
vlan 30
```

The setting does not remove newlines following expression tags (`{{ ... }}`).

### lstrip_blocks

The `lstrip_blocks` setting removes leading spaces and tabs before a block tag, provided there are no other characters before the tag on that line.

For example:

```jinja2
interface {{ interface.name }}
  {% if interface.enabled %}
 no shutdown
  {% endif %}
```

With both `trim_blocks=True` and `lstrip_blocks=True`, the rendered output is:

```text
interface GigabitEthernet1
 no shutdown
```

The indentation before the conditional statements is removed.

The indentation before `no shutdown` is preserved because it is part of the configuration text.

### Recommended Settings

For most IOS XE configuration templates, enable both settings.

When using the `Template` class:

```python
template = Template(
    template_text,
    trim_blocks=True,
    lstrip_blocks=True
)
```

When using the `Environment` class:

```python
env = Environment(
    loader=FileSystemLoader("templates"),
    trim_blocks=True,
    lstrip_blocks=True
)
```

These are the settings used in the practice exercises throughout the Jinja2 section.

---

## Manual Whitespace Control

Whitespace can also be removed manually by adding a hyphen (`-`) to a Jinja2 delimiter.

| Syntax | Effect |
|---|---|
| `{%- ... %}` | Remove whitespace preceding the block |
| `{% ... -%}` | Remove whitespace following the block |
| `{%- ... -%}` | Remove whitespace on both sides of the block |
| `{{- ... }}` | Remove whitespace preceding the expression |
| `{{ ... -}}` | Remove whitespace following the expression |
| `{{- ... -}}` | Remove whitespace on both sides of the expression |

For example:

```jinja2
{% for vlan in vlans -%}
{{ vlan }}
{%- endfor %}
```

Given the following data:

```yaml
vlans: [10, 20, 30]
```

Rendered output:

```text
102030
```

The hyphens remove the whitespace between the generated values.

Be careful when using manual whitespace control in configuration templates.

Consider the following template:

```jinja2
hostname {{ hostname }}
{%- if ospf_enabled %}
router ospf 1
{% endif %}
```

The hyphen before `if` removes the newline after the hostname command.

If `trim_blocks=True` is also enabled, the resulting output can be:

```text
hostname R1router ospf 1
```

This is not a valid IOS XE configuration.

In most cases, `trim_blocks=True` and `lstrip_blocks=True` are sufficient. Use manual whitespace control only when necessary.

### Preserving the Final Newline

By default, Jinja2 strips a single trailing newline from a template's source when rendering it.

To preserve it, use `keep_trailing_newline=True`:

```python
env = Environment(
    loader=FileSystemLoader("templates"),
    trim_blocks=True,
    lstrip_blocks=True,
    keep_trailing_newline=True
)
```

This can be useful when generating configuration files.

---

## Handling Undefined Variables

As discussed in previous pages, Jinja2's default behavior is to render an undefined variable as an empty string when it is directly output.

For example:

```python
from jinja2 import Template

template = Template("""hostname {{ hostname }}
router bgp {{ asn }}""")

print(template.render(hostname="R1"))
```

Output:

```text
hostname R1
router bgp
```

The `asn` variable is missing, resulting in an incomplete configuration command.

This behavior is potentially problematic in network automation because missing configuration parameters might go unnoticed.

### StrictUndefined

Jinja2 provides the `StrictUndefined` class to raise an error when undefined variables are used in most operations, including rendering and Boolean evaluation.

```python
from jinja2 import Template, StrictUndefined

template = Template(
    """hostname {{ hostname }}
router bgp {{ asn }}""",
    undefined=StrictUndefined
)

print(template.render(hostname="R1"))
```

The script raises an exception:

```text
jinja2.exceptions.UndefinedError: 'asn' is undefined
```

When using an environment:

```python
from jinja2 import Environment, FileSystemLoader, StrictUndefined

env = Environment(
    loader=FileSystemLoader("templates"),
    trim_blocks=True,
    lstrip_blocks=True,
    undefined=StrictUndefined
)
```

Optional variables can still be handled using the `default` filter or the `defined` test.

For example:

```jinja2
mtu {{ mtu | default(1500) }}
```

Or:

```jinja2
{% if description is defined %}
description {{ description }}
{% endif %}
```

Both approaches work with `StrictUndefined`.

Using `StrictUndefined` is recommended when generating network configurations, as it helps identify missing required parameters before deployment.

However, it does not detect invalid values or invalid IOS XE commands.

---

## Saving Rendered Configurations

The `render()` method returns a string.

The resulting configuration can be written to a file using standard Python file operations.

```python
configuration = template.render(**device)

with open("R1.cfg", "w", encoding="utf-8") as f:
    f.write(configuration)
```

The filename can also be generated dynamically:

```python
filename = f"{device['hostname']}.cfg"

with open(filename, "w", encoding="utf-8") as f:
    f.write(configuration)
```

The same template can be rendered multiple times to generate separate configuration files for multiple devices.

This workflow is covered in greater detail in the next page.

---

## Common Errors and Troubleshooting

### ModuleNotFoundError

```text
ModuleNotFoundError: No module named 'jinja2'
```

Jinja2 is not installed in the Python environment used to execute the script.

Install it using:

```bash
python3 -m pip install jinja2
```

On Windows, if using the `py` launcher:

```powershell
py -m pip install jinja2
```

### TemplateNotFound

```text
jinja2.exceptions.TemplateNotFound: router.j2
```

Jinja2 cannot locate the requested template file through the configured loader.

Verify the following:

- The template filename.
- The directory specified in `FileSystemLoader()`.
- The current working directory.

### TemplateSyntaxError

```text
jinja2.exceptions.TemplateSyntaxError: ...
```

The template contains invalid Jinja2 syntax.

For example:

```jinja2
{% for vlan in vlans %}
vlan {{ vlan }}
```

The closing `endfor` statement is missing.

Common causes include:

- Missing or incorrect delimiters.
- Missing `endif` or `endfor` statements.
- Using Python-style colons after `if` or `for` statements.
- Invalid expressions.

Check the template line number reported in the exception.

### UndefinedError

```text
jinja2.exceptions.UndefinedError: 'hostname' is undefined
```

The template references a variable that cannot be resolved.

Verify that:

- The variable name matches the input data.
- The correct dictionary keys are being accessed.
- The variables are passed correctly to `render()`.
- Optional variables are handled using appropriate filters or tests.

### Common Exceptions

| Exception | Cause |
|---|---|
| `FileNotFoundError` | Python cannot locate a file opened using `open()` |
| `TemplateNotFound` | The Jinja2 loader cannot locate a template |
| `TemplateSyntaxError` | Invalid template syntax |
| `UndefinedError` | An invalid operation involving an undefined value |

Jinja2-specific exceptions can be imported from the `jinja2` package:

```python
from jinja2 import (
    TemplateNotFound,
    TemplateSyntaxError,
    UndefinedError
)
```

For CCIE EI, prioritize recognizing and correcting the cause of an exception rather than implementing complex exception-handling logic.

---

## Practice Exercises

### Exercise 1: Render a Template from a String

Write a Python script containing the following dictionary:

```python
device = {
    "hostname": "R1",
    "asn": 65001,
    "router_id": "1.1.1.1",
    "neighbors": [
        {
            "address": "192.168.12.2",
            "remote_as": 65002
        },
        {
            "address": "192.168.13.3",
            "remote_as": 65003
        }
    ]
}
```

Perform the following tasks:

1. Import the `Template` class.
2. Define a Jinja2 template using a multiline string.
3. Enable `trim_blocks` and `lstrip_blocks`.
4. Render the template using the dictionary.
5. Display the generated configuration.

Expected output:

```text
hostname R1
!
router bgp 65001
 bgp router-id 1.1.1.1
 no bgp default ipv4-unicast
 neighbor 192.168.12.2 remote-as 65002
 neighbor 192.168.13.3 remote-as 65003
 address-family ipv4 unicast
  neighbor 192.168.12.2 activate
  neighbor 192.168.13.3 activate
 exit-address-family
```

<details>
<summary>Show Solution</summary>

```python
from jinja2 import Template

template_text = """hostname {{ hostname }}
!
router bgp {{ asn }}
 bgp router-id {{ router_id }}
 no bgp default ipv4-unicast
{% for neighbor in neighbors %}
 neighbor {{ neighbor.address }} remote-as {{ neighbor.remote_as }}
{% endfor %}
 address-family ipv4 unicast
{% for neighbor in neighbors %}
  neighbor {{ neighbor.address }} activate
{% endfor %}
 exit-address-family"""

template = Template(
    template_text,
    trim_blocks=True,
    lstrip_blocks=True
)

configuration = template.render(**device)

print(configuration)
```

</details>

### Exercise 2: Load a Template Using an Environment

Create the following directory structure:

```text
project/
├── generate.py
└── templates/
    └── switch.j2
```

Create `templates/switch.j2` with the following contents:

```jinja2
hostname {{ hostname }}
!
{% for vlan in vlans %}
vlan {{ vlan.id }}
 name {{ vlan.name }}
!
{% endfor %}
```

Use the following Python dictionary:

```python
device = {
    "hostname": "SW1",
    "vlans": [
        {"id": 10, "name": "USERS"},
        {"id": 20, "name": "SERVERS"},
        {"id": 30, "name": "MANAGEMENT"}
    ]
}
```

Write a Python script that performs the following tasks:

1. Create a Jinja2 environment using `FileSystemLoader`.
2. Configure the environment to search the `templates` directory.
3. Enable `trim_blocks` and `lstrip_blocks`.
4. Enable `StrictUndefined`.
5. Load `switch.j2` using `get_template()`.
6. Render the template using the dictionary.
7. Display the rendered configuration.
8. Save the configuration to `SW1.cfg`, deriving the filename from the hostname.

Expected output and file contents:

```text
hostname SW1
!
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

After successfully generating the configuration, remove the `name` key from one of the VLAN dictionaries and execute the script again.

Verify that Jinja2 raises an `UndefinedError`.

<details>
<summary>Show Solution</summary>

```python
from jinja2 import Environment, FileSystemLoader, StrictUndefined

env = Environment(
    loader=FileSystemLoader("templates"),
    trim_blocks=True,
    lstrip_blocks=True,
    undefined=StrictUndefined
)

template = env.get_template("switch.j2")

configuration = template.render(**device)

print(configuration)

filename = f"{device['hostname']}.cfg"

with open(filename, "w", encoding="utf-8") as f:
    f.write(configuration)
```

After removing a VLAN's `name` key, the script raises an exception similar to the following:

```text
jinja2.exceptions.UndefinedError: 'dict object' has no attribute 'name'
```

The template cannot be rendered because a required value is missing.

</details>

---

## Summary

The following classes, methods, and settings are particularly important for CCIE EI.

| Class, Method, or Setting | Purpose |
|---|---|
| `Template(text)` | Create a template from a string |
| `template.render(**data)` | Render a template using a dictionary |
| `Environment()` | Create a reusable Jinja2 environment |
| `FileSystemLoader(directory)` | Load templates from a directory |
| `env.get_template(filename)` | Load a template file |
| `env.from_string(text)` | Create a template from a string using an existing environment |
| `trim_blocks=True` | Remove the first newline following block tags |
| `lstrip_blocks=True` | Remove leading whitespace before block tags |
| `undefined=StrictUndefined` | Raise errors when undefined variables are used |

The following code provides a reusable starting point for file-based configuration templates:

```python
from jinja2 import Environment, FileSystemLoader, StrictUndefined

env = Environment(
    loader=FileSystemLoader("templates"),
    trim_blocks=True,
    lstrip_blocks=True,
    undefined=StrictUndefined
)

template = env.get_template("router.j2")

configuration = template.render(**data)

print(configuration)
```

For CCIE EI, focus on loading templates, passing structured data, rendering configurations, controlling whitespace, and troubleshooting template errors.

Advanced environment customization, custom loaders, custom filters, and Jinja2 extensions are a lower study priority.

The next page combines YAML, Python, and Jinja2 to implement a complete IOS XE configuration generation workflow.

---

## References

- [Jinja Python API Documentation](https://jinja.palletsprojects.com/en/stable/api/)
- [Jinja Template Designer Documentation: Whitespace Control](https://jinja.palletsprojects.com/en/stable/templates/#whitespace-control)
- [Jinja2 on PyPI](https://pypi.org/project/Jinja2/)