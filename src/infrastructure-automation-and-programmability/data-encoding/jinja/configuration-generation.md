# Generating IOS XE Configurations with YAML and Jinja2

YAML, Python, and Jinja2 can be used together to automate the generation of network device configurations.

Each technology serves a different purpose:

| Technology | Purpose |
|---|---|
| YAML | Store device-specific configuration parameters |
| Python | Load data, render templates, and manage output |
| Jinja2 | Define the structure and logic of the generated configuration |

Separating configuration data from configuration logic allows a single template to generate configurations for multiple devices.

---

## Configuration Generation Workflow

A typical configuration generation workflow consists of the following steps:

1. Define configuration parameters in a YAML file.
2. Define the configuration structure in a Jinja2 template.
3. Load the YAML data into Python using PyYAML.
4. Load the Jinja2 template.
5. Render the template using the configuration parameters.
6. Display or save the generated configuration.

```text
+------------------+     +------------------+
|   devices.yaml   |     |    router.j2     |
| Device Data      |     | Config Template  |
+--------+---------+     +---------+--------+
         |                         |
         v                         v
+-------------------------------------------+
|                generate.py                |
|                                           |
|  1. Load YAML data                        |
|  2. Load Jinja2 template                  |
|  3. Render template for each device       |
|  4. Save generated configurations         |
+---------------------+---------------------+
                      |
             +--------+--------+
             |                 |
             v                 v
      +------------+    +------------+
      |   R1.cfg   |    |   R2.cfg   |
      +------------+    +------------+
```

Jinja2 generates configuration text but does not deploy the configuration to network devices.

Configuration deployment requires a separate mechanism.

---

## Example: Generating Configurations for Multiple Routers

In this example, a single Jinja2 template is used to generate separate configurations for two IOS XE routers.

Create the following files in the same directory:

```text
project/
├── devices.yaml
├── router.j2
└── generate.py
```

Ensure that PyYAML and Jinja2 are installed:

```bash
python3 -m pip install pyyaml jinja2
```

### Step 1: Define the Configuration Data

Create `devices.yaml`:

```yaml
devices:
  - hostname: R1
    loopback_ip: 1.1.1.1
    interfaces:
      - name: GigabitEthernet1
        description: Link to R2
        ip_address: 192.168.12.1
        subnet_mask: 255.255.255.0
        enabled: true

  - hostname: R2
    loopback_ip: 2.2.2.2
    interfaces:
      - name: GigabitEthernet1
        description: Link to R1
        ip_address: 192.168.12.2
        subnet_mask: 255.255.255.0
        enabled: true
```

The `devices` key contains a list of dictionaries.

Each dictionary contains the configuration parameters for one router, including a nested list of interface dictionaries.

### Step 2: Create the Jinja2 Template

Create `router.j2`:

```jinja2
hostname {{ hostname }}
!
interface Loopback0
 ip address {{ loopback_ip }} 255.255.255.255
!
{% for interface in interfaces %}
interface {{ interface.name }}
{% if interface.description is defined and interface.description is not none %}
 description {{ interface.description }}
{% endif %}
 ip address {{ interface.ip_address }} {{ interface.subnet_mask }}
 mtu {{ interface.mtu | default(1500) }}
 {{ "no shutdown" if interface.enabled | default(false) else "shutdown" }}
!
{% endfor %}
```

The template uses several concepts introduced in previous pages:

- Expressions to insert configuration parameters.
- A loop to generate interface configurations.
- A conditional statement to include optional interface descriptions.
- The `default` filter to provide a default MTU and administrative state.
- An inline conditional expression to generate `shutdown` or `no shutdown`.

The same template can generate configurations for routers with different numbers of interfaces.

### Step 3: Create the Python Script

Create `generate.py`:

```python
import yaml
from jinja2 import Template, StrictUndefined

with open("devices.yaml", encoding="utf-8") as f:
    data = yaml.safe_load(f)

with open("router.j2", encoding="utf-8") as f:
    template = Template(
        f.read(),
        trim_blocks=True,
        lstrip_blocks=True,
        undefined=StrictUndefined
    )

for device in data["devices"]:
    config = template.render(device)

    filename = f"{device['hostname']}.cfg"

    with open(filename, "w", encoding="utf-8") as f:
        f.write(config)

    print(f"Generated {filename}")
```

The script performs the following operations:

1. Deserializes the YAML file into Python dictionaries and lists.
2. Creates a Jinja2 template object.
3. Iterates over the list of devices.
4. Renders the template using each device's configuration parameters.
5. Writes each generated configuration to a separate file.

The template is loaded only once and reused for every device.

The `StrictUndefined` setting prevents missing required variables from silently producing incomplete configurations.

### Step 4: Execute the Script

Run the script from the directory containing the files:

```bash
python3 generate.py
```

On Windows, if using the `py` launcher:

```powershell
py generate.py
```

Output:

```text
Generated R1.cfg
Generated R2.cfg
```

The directory now contains the following files:

```text
project/
├── devices.yaml
├── router.j2
├── generate.py
├── R1.cfg
└── R2.cfg
```

### Step 5: Verify the Generated Configurations

Contents of `R1.cfg`:

```text
hostname R1
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
!
interface GigabitEthernet1
 description Link to R2
 ip address 192.168.12.1 255.255.255.0
 mtu 1500
 no shutdown
!
```

Contents of `R2.cfg`:

```text
hostname R2
!
interface Loopback0
 ip address 2.2.2.2 255.255.255.255
!
interface GigabitEthernet1
 description Link to R1
 ip address 192.168.12.2 255.255.255.0
 mtu 1500
 no shutdown
!
```

Additional routers and interfaces can be configured by modifying the YAML file without changing the Python script or Jinja2 template.

---

## Using Environment and FileSystemLoader

Alternatively, the template can be loaded using a Jinja2 environment.

Replace the template-loading portion of the preceding script with the following:

```python
from jinja2 import Environment, FileSystemLoader, StrictUndefined

env = Environment(
    loader=FileSystemLoader("."),
    trim_blocks=True,
    lstrip_blocks=True,
    undefined=StrictUndefined
)

template = env.get_template("router.j2")
```

The `"."` argument instructs `FileSystemLoader` to search the current working directory.

The remaining code is unchanged.

Both approaches are suitable for configuration generation. The `Template` approach is sufficient for most simple automation scripts.

---

## Verification and Troubleshooting

Before deploying a generated configuration, verify that:

- All required configuration commands are present.
- Device-specific values are correct.
- Optional commands are included or omitted appropriately.
- Configuration commands appear under the correct configuration modes.
- Line breaks and indentation are correct.
- A separate configuration file has been generated for each device.

Successful template rendering does not guarantee that the generated configuration is valid.

Jinja2 does not understand IOS XE configuration syntax. It simply generates text according to the template and input data.

For example, Jinja2 will not detect an invalid IP address, an unsupported configuration command, or an incorrect BGP ASN.

The generated configurations should therefore be reviewed and, when possible, tested on lab devices.

---

## Practice Exercises

### Exercise 1: Generate OSPF Configurations for Multiple Routers

Create a file named `devices.yaml` containing the following data:

```yaml
devices:
  - hostname: R1
    ospf:
      process_id: 1
      router_id: 1.1.1.1
      networks:
        - address: 192.168.12.0
          wildcard: 0.0.0.255
          area: 0
        - address: 1.1.1.1
          wildcard: 0.0.0.0
          area: 0
      passive_interfaces:
        - Loopback0

  - hostname: R2
    ospf:
      process_id: 1
      router_id: 2.2.2.2
      networks:
        - address: 192.168.12.0
          wildcard: 0.0.0.255
          area: 0
        - address: 192.168.23.0
          wildcard: 0.0.0.255
          area: 1

  - hostname: R3
    ospf:
      process_id: 10
      router_id: 3.3.3.3
      networks:
        - address: 192.168.23.0
          wildcard: 0.0.0.255
          area: 1
        - address: 3.3.3.3
          wildcard: 0.0.0.0
          area: 1
      passive_interfaces:
        - Loopback0
```

Perform the following tasks:

1. Create a Jinja2 template named `ospf.j2`.
2. Generate the hostname, OSPF process ID, and router ID.
3. Generate a `network` statement for every network.
4. Generate a `passive-interface` command for every listed passive interface.
5. Handle routers for which `passive_interfaces` is undefined.
6. Create a Python script named `generate.py`.
7. Load the YAML data and Jinja2 template.
8. Enable `trim_blocks`, `lstrip_blocks`, and `StrictUndefined`.
9. Generate a separate configuration file for each router.

Use either the `Template` or `Environment` approach.

Expected contents of `R1.cfg`:

```text
hostname R1
!
router ospf 1
 router-id 1.1.1.1
 network 192.168.12.0 0.0.0.255 area 0
 network 1.1.1.1 0.0.0.0 area 0
 passive-interface Loopback0
```

Expected contents of `R2.cfg`:

```text
hostname R2
!
router ospf 1
 router-id 2.2.2.2
 network 192.168.12.0 0.0.0.255 area 0
 network 192.168.23.0 0.0.0.255 area 1
```

Expected contents of `R3.cfg`:

```text
hostname R3
!
router ospf 10
 router-id 3.3.3.3
 network 192.168.23.0 0.0.0.255 area 1
 network 3.3.3.3 0.0.0.0 area 1
 passive-interface Loopback0
```

Expected script output:

```text
Generated R1.cfg
Generated R2.cfg
Generated R3.cfg
```

<details>
<summary>Show Solution</summary>

`ospf.j2`:

```jinja2
hostname {{ hostname }}
!
router ospf {{ ospf.process_id }}
 router-id {{ ospf.router_id }}
{% for network in ospf.networks %}
 network {{ network.address }} {{ network.wildcard }} area {{ network.area }}
{% endfor %}
{% for interface in ospf.passive_interfaces | default([]) %}
 passive-interface {{ interface }}
{% endfor %}
```

`generate.py`:

```python
import yaml
from jinja2 import Template, StrictUndefined

with open("devices.yaml", encoding="utf-8") as f:
    data = yaml.safe_load(f)

with open("ospf.j2", encoding="utf-8") as f:
    template = Template(
        f.read(),
        trim_blocks=True,
        lstrip_blocks=True,
        undefined=StrictUndefined
    )

for device in data["devices"]:
    config = template.render(device)

    filename = f"{device['hostname']}.cfg"

    with open(filename, "w", encoding="utf-8") as f:
        f.write(config)

    print(f"Generated {filename}")
```

The following expression is particularly useful:

```jinja2
{% for interface in ospf.passive_interfaces | default([]) %}
```

If `passive_interfaces` is undefined, the `default` filter provides an empty list.

The loop therefore performs zero iterations, and no `passive-interface` commands are generated.

This also allows the template to work with `StrictUndefined` enabled.

</details>

### Additional Practice

Modify the preceding exercise without referring to the solution:

- Add another router to the YAML file.
- Add additional OSPF networks to an existing router.
- Configure multiple passive interfaces.
- Remove a required parameter and verify that `StrictUndefined` detects the error.
- Add an optional `reference_bandwidth` parameter to generate the `auto-cost reference-bandwidth` command.

These modifications should not require changes to the Python script.

---

## Summary

For CCIE EI, candidates should be comfortable performing the following tasks:

- Defining configuration parameters in YAML files.
- Loading structured data using PyYAML.
- Writing Jinja2 templates containing expressions, conditionals, loops, filters, and tests.
- Loading and rendering templates using Python.
- Generating separate configurations for multiple devices.
- Saving generated configurations to files.
- Troubleshooting missing variables, template syntax errors, and incorrect output.

The objective is to generate correct configurations from unfamiliar structured data and configuration requirements without relying on memorized templates.

Continue practicing these skills using the [Data Encoding and Templating Practice Exercises](../exercises.md).

Advanced templating frameworks and large-scale configuration management systems are beyond the scope of this section.

---

## References

- [Jinja Template Designer Documentation](https://jinja.palletsprojects.com/en/stable/templates/)
- [Jinja Python API Documentation](https://jinja.palletsprojects.com/en/stable/api/)
- [PyYAML Documentation](https://pyyaml.org/wiki/PyYAMLDocumentation)