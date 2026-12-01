# Automation Lab Environment and Tool Setup

The exercises in this section require an environment in which Python scripts, configuration templates, API requests, and other automation tools can be developed, executed, and tested.

The primary automation workstation used throughout this section is the **CCIE Enterprise Infrastructure Host VM (CCIE EI Host VM)**.

However, most of the exercises can also be completed using a standard Linux installation.

The complete lab environment will be developed progressively. It is not necessary to deploy Cisco SD-WAN, Cisco DNA Center, or a telemetry collector before beginning the foundational exercises.

---

## CCIE Enterprise Infrastructure Host VM

Cisco made a Debian GNU/Linux-based Host VM available to help candidates prepare for the CCIE Enterprise Infrastructure lab exam.

The Host VM serves several purposes:

- Acting as an end host within a network topology.
- Executing network troubleshooting tools.
- Developing and executing Python scripts.
- Interacting with network controller APIs.
- Accessing web-based management interfaces.
- Capturing and analyzing network traffic.

The Host VM includes a graphical desktop environment and various network management and automation tools.

Cisco provides information about the VM at the following resources:

- [CCIE Enterprise Infrastructure Host VM](https://learningnetwork.cisco.com/s/article/CCIE-Enterprise-Infrastructure-Host-VM)
- [CCIE Enterprise Infrastructure Training Videos](https://learningnetwork.cisco.com/s/study-materials/a1c3i0000015c1OAAQ/ccie-enterprise-infrastructure-training-videos)

The training videos include an End Host VM Demonstration covering its applications, editors, network configuration, and troubleshooting tools.

### Why Use the CCIE EI Host VM?

Although Python and most other automation tools can run on various operating systems, using the CCIE EI Host VM helps develop familiarity with a Linux-based environment intended for CCIE EI preparation.

This includes becoming comfortable with:

- Navigating the graphical desktop.
- Opening and operating a Linux terminal.
- Editing Python scripts and configuration files.
- Executing Python scripts from the command line.
- Configuring host network interfaces.
- Using Postman to interact with APIs.
- Using a web browser to access network controllers.

During normal study, it may be convenient to use a familiar editor or development environment on a personal computer.

However, candidates should also practice completing automation tasks entirely within the Linux Host VM.

### Software Version Considerations

The original publicly released CCIE EI Host VM dates back to 2021.

Therefore, its operating system, Python interpreter, and installed applications may be older than those available in modern Linux distributions.

The publicly available VM should not be assumed to exactly match the current CCIE lab exam environment.

Most foundational Python and automation concepts are independent of specific software versions. However, some modern Python packages and applications might not support older operating systems or Python interpreters.

If necessary, a more recent Linux VM can be used for exercises that require newer software.

Avoid unnecessarily upgrading or replacing the original Host VM's system Python installation.

---

## Alternative Automation Workstations

Although the CCIE EI Host VM is recommended, it is not mandatory.

The following environments can also be used:

| Environment | Suitability |
|---|---|
| CCIE EI Host VM | Recommended for CCIE EI-focused preparation |
| Ubuntu Desktop VM | General-purpose automation workstation with a graphical desktop |
| Debian Desktop VM | Similar Linux environment to the original Host VM |
| Ubuntu Server VM | Suitable for command-line tools and Python scripts |
| Personal Linux computer | Suitable if it can reach the lab devices |
| Windows Subsystem for Linux (WSL) | Suitable for many Linux and Python exercises |
| Windows or macOS | Suitable for Python, Postman, and many off-device automation tasks |

A graphical desktop is useful for working with applications such as Postman, Wireshark, and web browsers.

However, a graphical desktop is not required for most Python scripts or command-line automation tools.

### Cisco Modeling Labs Host Nodes

Cisco Modeling Labs (CML) provides several Linux-based host node types.

These include:

- **Ubuntu:** A Linux VM suitable for server applications and command-line automation.
- **Desktop:** An Alpine Linux-based VM with a graphical desktop and various networking tools.

These nodes are distinct from the CCIE EI Host VM.

Although they can perform many of the same functions, their operating systems, package managers, installed software, and configuration mechanisms can differ.

The standard Ubuntu node is a useful supplementary node for running newer automation software or a telemetry collector.

For more information, refer to:

- [CML Ubuntu Node](https://developer.cisco.com/docs/modeling-labs/ubuntu/)
- [CML Desktop Node](https://developer.cisco.com/docs/modeling-labs/desktop/)

---

## Deploying the CCIE EI Host VM

The CCIE EI Host VM can be deployed within a network virtualization environment or on a separate hypervisor.

Possible environments include:

- Cisco Modeling Labs (CML).
- EVE-NG.
- VMware Workstation.
- VMware ESXi.
- Proxmox VE.
- Other compatible virtualization platforms.

The exact deployment procedure depends on the virtualization platform and the format of the downloaded VM image.

If a CCIE EI Host node is already available in the virtualization environment, simply add an instance of that node to the automation lab.

### Deploying in CML

If the CCIE EI Host VM is not already available in CML, it can be added as a custom VM image.

CML uses the QCOW2 virtual disk image format.

If the downloaded VM uses a different disk image format, such as VMDK, conversion may be necessary.

For example, the `qemu-img` utility can convert a VMDK image to QCOW2:

```bash
qemu-img convert -p -f vmdk -O qcow2 \
    CCIE_EI_HostVM-1.vmdk ccie-ei-host.qcow2
```

The general process is:

1. Obtain the CCIE EI Host VM image.
2. Convert the virtual disk image to QCOW2 if necessary.
3. Create or import an appropriate CML node definition.
4. Upload the QCOW2 disk image to CML.
5. Create an image definition associated with the node definition.
6. Add the node to a lab topology.
7. Start the node and access its graphical desktop.

The node definition must specify compatible virtual hardware, network interfaces, memory allocation, and graphical console settings.

Refer to the official CML documentation:

- [Custom VM Images](https://developer.cisco.com/docs/modeling-labs/custom-node-images/)
- [Creating a New Node Definition](https://developer.cisco.com/docs/modeling-labs/creating-a-new-node-definition/)
- [Converting a Custom Image to QCOW2](https://developer.cisco.com/docs/modeling-labs/converting-a-custom-image-to-qcow2/)

### Deploying on a Separate Hypervisor

The automation workstation does not have to run within the same virtualization platform as the network devices.

For example, the CCIE EI Host VM could run directly on a Proxmox server while the network devices run within CML or EVE-NG.

```text
+------------------------------------------------+
|               Virtualization Server            |
|                                                |
|  +----------------+     +-------------------+  |
|  | CCIE EI Host   |     | CML / EVE-NG      |  |
|  | VM             |     |                   |  |
|  |                |     | R1, R2, R3, etc.  |  |
|  +-------+--------+     +---------+---------+  |
|          |                        |            |
|          +------------------------+            |
|                Virtual Network                 |
+------------------------------------------------+
```

The important requirement is that the automation workstation can establish network connectivity with the devices and controllers used in the exercises.

---

## Initial Automation Lab Topology

Most of the foundational exercises do not require any network devices.

For example, Python syntax, JSON processing, YAML parsing, and Jinja template rendering can all be practiced on the Host VM independently.

However, a simple IOS XE topology will be useful when practicing network connectivity and programmatic device access.

The following topology will serve as the initial automation lab:

```text
                  192.0.2.0/24

              +----------------+
              |      SW1       |
              |  L2 Switch     |
              +---+--------+---+
                  |        |
         +--------+        +--------+
         |                          |
    +----+-----+               +----+-----+
    |   HOST   |               |    R1    |
    | Linux VM |               | IOS XE   |
    +----------+               +----------+
    192.0.2.100                 192.0.2.1
```

| Device | Interface | IPv4 Address |
|---|---|---|
| HOST | Ethernet interface | `192.0.2.100/24` |
| R1 | GigabitEthernet1 | `192.0.2.1/24` |
| SW1 | Layer 2 switchports | Not required |

The switch can be a simple unmanaged virtual Ethernet switch.

The switch allows additional routers, controllers, and servers to be connected to the same network later.

Alternatively, HOST and R1 can initially be connected directly.

### IOS XE Router Configuration

Configure R1 with the following basic configuration:

```text
R1(config)# hostname R1

R1(config)# interface GigabitEthernet1
R1(config-if)# ip address 192.0.2.1 255.255.255.0
R1(config-if)# no shutdown
```

The interface name may differ depending on the router platform.

A Catalyst 8000V router is recommended for the later IOS XE automation exercises, although support for individual features must be verified for the software release being used.

Verify the interface configuration:

```text
R1# show ip interface brief
```

The connected interface should be operationally up once HOST and the virtual network are running.

---

## Accessing the Linux Terminal

Many of the exercises in this section are performed through a Linux terminal.

A **terminal** provides a text-based interface through which commands can be entered and their output displayed.

The **shell** is the program that interprets those commands.

Bash (Bourne Again Shell) is a commonly used Linux shell.

Open a terminal application on the CCIE EI Host VM.

A typical Linux shell prompt resembles the following:

```text
user@host:~$
```

The exact appearance depends on the username, hostname, current directory, and shell configuration.

For example:

| Component | Meaning |
|---|---|
| `user` | Current username |
| `host` | Hostname of the Linux system |
| `~` | Current user's home directory |
| `$` | Common prompt symbol for a non-root user |

A root user's shell prompt commonly ends with `#`.

These symbols are conventions and can be customized.

Throughout this section, Linux commands will generally be displayed without the shell prompt:

```bash
whoami
```

Do not enter the prompt itself when executing commands.

Linux shell operation is explained in greater detail in the subsequent Linux fundamentals pages.

---

## Identifying the Linux Environment

Before installing or executing software, identify the operating system and its existing software versions.

### Operating System

Display operating system information:

```bash
cat /etc/os-release
```

The output identifies the Linux distribution and version.

The original CCIE EI Host VM is based on Debian GNU/Linux.

An Ubuntu VM will instead identify itself as Ubuntu.

### Kernel Information

Display the Linux kernel version:

```bash
uname -r
```

Display additional system information:

```bash
uname -a
```

### Current User and Hostname

Display the current username:

```bash
whoami
```

Display the system hostname:

```bash
hostname
```

These commands are useful when working with multiple Linux nodes and Guest Shell environments.

---

## Configuring Host Network Connectivity

The automation workstation must be able to reach the management interfaces or other relevant IP addresses of the network devices.

### Identifying Network Interfaces

Display the Linux network interfaces and their IP addresses:

```bash
ip address
```

A more concise display is available with:

```bash
ip -br address
```

Example output:

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP
```

The interface names depend on the Linux distribution and virtual hardware.

Common interface names include:

- `eth0`
- `eth1`
- `ens3`
- `enp0s3`

The `lo` interface is the Linux loopback interface.

### Configuring an IPv4 Address

Configure the following IPv4 address on HOST:

```text
IP address: 192.0.2.100
Prefix length: 24
Subnet mask: 255.255.255.0
```

This can be configured through the graphical network settings if the desktop environment provides them.

Alternatively, the Linux `ip` command can be used to configure an address temporarily.

For example, assuming the connected interface is `eth0`:

```bash
sudo ip link set dev eth0 up
sudo ip address add 192.0.2.100/24 dev eth0
```

Replace `eth0` with the actual interface name.

These commands assume that the interface does not already have a conflicting IP configuration.

The `sudo` command executes a command with elevated privileges, provided the current user has the required authorization.

The configuration applied using these `ip` commands is generally temporary and may be lost after a reboot or network service restart.

Persistent network configuration depends on the Linux distribution and network management software.

### Verifying Connectivity

Verify the configured IP address:

```bash
ip -br address
```

Expected output might resemble:

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             192.0.2.100/24
```

Verify the Linux routing table:

```bash
ip route
```

An expected connected route is:

```text
192.0.2.0/24 dev eth0 proto kernel scope link src 192.0.2.100
```

Test connectivity to R1:

```bash
ping -c 4 192.0.2.1
```

The `-c 4` option instructs Linux to send four ICMP Echo Requests.

Example output:

```text
64 bytes from 192.0.2.1: icmp_seq=1 ttl=255 time=1.20 ms
64 bytes from 192.0.2.1: icmp_seq=2 ttl=255 time=1.14 ms
64 bytes from 192.0.2.1: icmp_seq=3 ttl=255 time=1.08 ms
64 bytes from 192.0.2.1: icmp_seq=4 ttl=255 time=1.16 ms
```

A successful ping verifies basic IPv4 connectivity between HOST and R1.

It does not necessarily indicate that management services such as SSH, NETCONF, RESTCONF, or HTTPS are enabled.

Those services will be configured when required by later exercises.

---

## Internet Connectivity

Internet connectivity is not required for most of the foundational automation exercises.

However, Internet access may be useful for:

- Downloading Python packages.
- Installing software.
- Accessing official documentation.
- Updating applications.
- Accessing Cisco DevNet sandboxes.

Internet access can be provided through an external connector, NAT network, or another routed connection, depending on the virtualization platform.

```text
                   Internet
                       |
                 NAT / Gateway
                       |
                +------+------+
                |    HOST     |
                |  Linux VM   |
                +------+------+
                       |
                 Lab Network
                       |
                      R1
```

The automation workstation can have separate interfaces for Internet access and isolated lab connectivity.

If using multiple interfaces, ensure that IP addressing and routing are configured appropriately. In a typical setup, the default route points toward the Internet gateway, while directly connected or more-specific routes provide access to the lab networks.

**Important:** The original CCIE EI Host VM contains older software. It should not be exposed directly to the public Internet or used as a general-purpose Internet-facing system.

Use an isolated lab network and provide outbound Internet access only when necessary.

Later exercises should also be practiced without unrestricted Internet access to develop familiarity with the constraints of a timed lab exam.

---

## Python

Python is the primary programming language used throughout this automation curriculum.

The CCIE EI Host VM includes Python, but the installed version should be verified before beginning the exercises.

### Verifying Python

Display the installed Python 3 version:

```bash
python3 --version
```

Example output:

```text
Python 3.11.2
```

This version is illustrative. The actual version depends on the operating system and VM image.

Also determine the location of the Python executable:

```bash
which python3
```

Example output:

```text
/usr/bin/python3
```

### Python vs. Python 3

Some Linux systems provide both `python` and `python3` commands.

Check the behavior of the `python` command:

```bash
python --version
```

Depending on the system, this command might:

- Execute Python 3.
- Execute Python 2.
- Report that the command was not found.

Python 2 is obsolete and is not used in the foundational tutorials.

Unless otherwise specified, this book uses the `python3` command to execute Python programs from Linux.

### Executing a Python Command

The `-c` option allows a short Python program to be executed directly from the Linux command line:

```bash
python3 -c "print('Automation lab ready')"
```

Expected output:

```text
Automation lab ready
```

If this command succeeds, the Python interpreter is operational.

The Python fundamentals section will explain how to create and execute complete Python scripts.

---

## Python Packages

Python provides many built-in capabilities through its standard library.

Additional capabilities are available through external packages.

The following packages are used later in this section:

| Package | Purpose |
|---|---|
| `requests` | Sending HTTP requests and interacting with REST APIs |
| `PyYAML` | Reading and writing YAML data |
| `Jinja2` | Rendering text and configuration templates |
| `lxml` | Optional advanced XML and XPath processing |

Python also includes several standard library modules that do not require separate installation:

| Module | Purpose |
|---|---|
| `json` | Encoding and decoding JSON |
| `xml.etree.ElementTree` | Parsing and generating XML |
| `re` | Regular expressions |
| `os` | Interacting with the operating system |
| `sys` | Interacting with the Python runtime |
| `ipaddress` | Working with IP addresses and networks |

The distinction between modules, packages, and the Python standard library is explained later in the Python fundamentals section.

### Verifying pip

**pip** is a package installer for Python.

Verify whether pip is available:

```bash
python3 -m pip --version
```

If pip is installed, the output identifies its version and the associated Python installation.

Using `python3 -m pip` rather than simply `pip` helps ensure that the package installer is associated with the intended Python interpreter.

### Verifying Existing Packages

Before installing additional packages, check whether the required packages are already available.

For example, verify the `requests` package:

```bash
python3 -c "import requests; print(requests.__version__)"
```

Verify PyYAML:

```bash
python3 -c "import yaml; print(yaml.__version__)"
```

Verify Jinja2:

```bash
python3 -c "import jinja2; print(jinja2.__version__)"
```

If a package is installed, its version should be displayed.

If it is not installed, Python will report an error similar to the following:

```text
ModuleNotFoundError: No module named 'requests'
```

Note that the PyYAML package is imported using the name `yaml`, while the Jinja2 package is imported using the name `jinja2`.

It is not necessary to install missing packages at this stage.

Package installation and virtual environments will be covered in a dedicated Python fundamentals page.

On older Host VM images, compatible package versions may need to be selected rather than automatically installing the newest available versions.

---

## Text Editors and Development Environments

Python scripts and configuration templates are stored in plain-text files.

A text editor is therefore sufficient to develop automation scripts.

Common options include:

| Editor | Description |
|---|---|
| Geany | Lightweight graphical editor and development environment |
| Mousepad | Simple graphical text editor |
| nano | Beginner-friendly terminal-based text editor |
| vi / Vim | Terminal-based text editor |
| Visual Studio Code | Graphical editor with extensive development features |

Use whichever editor is available in the automation workstation.

Geany or another lightweight graphical editor is sufficient for the Python scripts used in this section.

An **Integrated Development Environment (IDE)** may provide additional features, including:

- Syntax highlighting.
- Automatic indentation.
- Code completion.
- Error highlighting.
- Integrated terminals.
- Debugging tools.

These features are useful, but they are not required to write Python scripts.

Candidates should be comfortable writing and executing scripts using a basic text editor and a Linux terminal without relying on advanced IDE features.

### Creating a Test Script

Using an available text editor, create a file named:

```text
hello.py
```

Enter the following Python code:

```python
print("Hello, network automation!")
```

Save the file.

Open a terminal in the directory containing the file and execute it:

```bash
python3 hello.py
```

Expected output:

```text
Hello, network automation!
```

The `.py` file extension conventionally identifies a Python source file.

This example verifies that the following components are working:

- The text editor.
- The filesystem.
- The Python interpreter.
- Script execution from the Linux terminal.

The syntax of the `print()` function is explained later.

---

## Postman

**Postman** is an application used to construct, send, and inspect API requests.

It provides a graphical interface for configuring various aspects of an HTTP request, including:

- Request method.
- Destination URL.
- Query parameters.
- HTTP headers.
- Authentication information.
- Request body.

It also displays the response returned by the server.

Postman is explicitly included in the CCIE EI automation blueprint.

The original CCIE EI Host VM includes Postman, although the installed version may be older than the current release.

Locate and open the Postman application on the Host VM.

If using an alternative Linux workstation, Postman can be obtained from:

- [Postman Downloads](https://www.postman.com/downloads/)

Use a version compatible with the operating system.

There is no need to configure API requests or connect to a network controller at this stage.

Postman installation, request construction, authentication, environments, and collections will be covered in Section 5.3.a (i).

---

## curl

The `curl` utility is a command-line tool for transferring data using various network protocols.

It is particularly useful for interacting with HTTP-based APIs from a Linux terminal.

Verify whether curl is installed:

```bash
curl --version
```

Example output:

```text
curl 7.88.1 ...
```

The installed version may differ.

Unlike Postman, curl does not require a graphical desktop.

Both tools can be used to construct HTTP requests manually before implementing the equivalent operations in Python.

The use of curl is covered in the API fundamentals section.

---

## Web Browser

A web browser is useful for:

- Accessing the vManage graphical interface.
- Accessing the DNA Center graphical interface.
- Reading API documentation.
- Accessing network device management interfaces.
- Downloading documentation and software.

The CCIE EI Host VM includes Firefox.

No particular web browser is required for the automation exercises, provided it supports the relevant management interfaces.

---

## Wireshark

**Wireshark** is a graphical packet capture and protocol analysis application.

It can be useful for troubleshooting network automation operations by examining:

- TCP connection establishment.
- DNS queries and responses.
- HTTP messages when unencrypted or appropriately decrypted.
- TLS connection establishment.
- Network management protocol traffic.
- Telemetry transport connections.

Wireshark cannot normally display the contents of encrypted HTTPS or SSH sessions without appropriate decryption information.

The CCIE EI Host VM includes Wireshark.

Wireshark is a supplementary troubleshooting tool rather than a primary automation development tool.

---

## Organizing Automation Files

Automation exercises involve several types of files:

- Python scripts.
- JSON data files.
- XML documents.
- YAML inventories.
- Jinja templates.
- Generated configurations.
- API responses.
- Diagnostic logs.

Keeping these files organized simplifies development and troubleshooting.

Create a dedicated directory for the automation exercises:

```bash
mkdir -p ~/ccie-automation
```

Change to that directory:

```bash
cd ~/ccie-automation
```

Verify the current working directory:

```bash
pwd
```

The output should resemble:

```text
/home/user/ccie-automation
```

The username will depend on the Linux environment.

The `~` symbol represents the current user's home directory.

Create directories for the major sections of the automation curriculum:

```bash
mkdir -p foundations
mkdir -p data-encoding
mkdir -p eem
mkdir -p guest-shell
mkdir -p api-fundamentals
mkdir -p vmanage
mkdir -p dna-center
mkdir -p telemetry
mkdir -p labs
```

The resulting directory structure is:

```text
ccie-automation/
├── foundations/
├── data-encoding/
├── eem/
├── guest-shell/
├── api-fundamentals/
├── vmanage/
├── dna-center/
├── telemetry/
└── labs/
```

Additional directories can be created as required.

This directory structure is for lab scripts and exercise files. It is independent of the Markdown directory structure used by this book.

For example, a later Jinja exercise might use the following files:

```text
data-encoding/
└── jinja/
    ├── inventory.yaml
    ├── router.j2
    ├── generate.py
    └── output/
        ├── R1.cfg
        ├── R2.cfg
        └── R3.cfg
```

Keeping the input data, templates, scripts, and generated configurations separate makes the purpose of each file easier to understand.

Linux filesystem navigation and file management are covered in greater detail in the Linux fundamentals section.

---

## Expanding the Automation Lab

Additional lab components will be introduced as the curriculum progresses.

### Stage 1: Foundations and Data Encoding

Required components:

- CCIE EI Host VM or alternative Linux workstation.
- Python interpreter.
- Text editor.

```text
+----------------------+
|         HOST         |
|                      |
| Python               |
| JSON / XML / YAML    |
| Jinja                |
+----------------------+
```

No network devices are required for most exercises at this stage.

### Stage 2: EEM and Guest Shell

Required components:

- HOST.
- One or more supported IOS XE devices.

```text
+-------------+            +------------------+
|    HOST     |------------|        R1        |
|  Linux VM   |            |      IOS XE      |
+-------------+            |                  |
                           | EEM              |
                           | Guest Shell      |
                           | Python CLI Module|
                           +------------------+
```

Although the Host VM can be used to develop and transfer scripts, Guest Shell-specific Python scripts execute within the router's Guest Shell environment.

The Cisco-provided `cli` and `eem` Python modules used by these exercises are intended for supported IOS XE environments and are not ordinary Python standard library modules.

Guest Shell may also use a different Python version from the external automation workstation.

### Stage 3: Controller APIs

Required components:

- HOST.
- Cisco SD-WAN vManage.
- Cisco DNA Center, where available.

```text
                 +------------------+
                 |       HOST       |
                 |                  |
                 | Python requests  |
                 | Postman          |
                 | curl             |
                 +--------+---------+
                          |
                   Management Network
                          |
              +-----------+-----------+
              |                       |
      +-------+-------+       +-------+-------+
      |    vManage    |       |  DNA Center   |
      |    REST API   |       |  REST API     |
      +---------------+       +---------------+
```

An existing Cisco SD-WAN lab can be reused for the vManage API exercises.

It is not necessary to deploy a separate SD-WAN fabric exclusively for automation.

Cisco DNA Center, now known as Cisco Catalyst Center, generally requires more substantial resources than a standard Linux or IOS XE VM.

A suitable Cisco DevNet sandbox can be used for supported API exercises when a local installation is unavailable.

However, sandbox availability, permissions, and supported operations vary. Read-only sandboxes might not permit configuration changes.

### Stage 4: Model-Driven Telemetry

Required components:

- A supported IOS XE device.
- A compatible gRPC telemetry collector.

```text
+---------------------+       +---------------------+
|         R1          |       | Telemetry Collector |
|       IOS XE        |------>|                     |
|                     | gRPC  | Receive and process |
| Telemetry publisher |       | telemetry data      |
+---------------------+       +---------------------+
```

The collector can potentially run on the Host VM.

However, because telemetry collection software may require newer operating systems or software packages, a separate modern Ubuntu VM may be more convenient.

The collector must support the transport protocol and encoding used by the IOS XE telemetry subscription.

Collector selection and configuration are covered in Section 5.3.c.

---

## Lab Environment Summary

The following table summarizes the components required at each stage of the curriculum.

| Component | Foundations | 5.1 Data Encoding | 5.2 Automation | 5.3 Programmability |
|---|---|---|---|---|
| Linux Host VM | Yes | Yes | Useful | Yes |
| Python 3 | Yes | Yes | Yes | Yes |
| Text editor | Yes | Yes | Yes | Yes |
| Python packages | As needed | Yes | As needed | Yes |
| IOS XE router | Optional | No | Yes | Telemetry |
| Guest Shell | No | No | Yes | Optional |
| Postman | No | No | No | Yes |
| vManage | No | No | No | Yes |
| DNA Center | No | No | No | Yes |
| Telemetry collector | No | No | No | Yes |

The entire environment does not need to be running simultaneously.

Only start the devices and applications required for the current exercise.

---

## Preserving the Lab Environment

Automation exercises produce files that should be preserved between lab sessions.

These include:

- Python scripts.
- Configuration templates.
- Data files.
- Postman collections.
- Generated configurations.

Stopping a virtual machine normally preserves its virtual disk contents.

However, wiping or resetting a node in a network virtualization platform may delete changes made to its filesystem.

Keep backup copies of important scripts and exercise files outside the individual lab node.

Where supported, VM snapshots can also be useful before installing software or making significant environment changes.

The following practices are recommended:

- Preserve a clean copy of the original Host VM.
- Keep backups of automation exercise files.
- Avoid unnecessary operating system modifications.
- Do not store real credentials in files shared with others.
- Use isolated lab devices for configuration automation exercises.
- Record software versions when troubleshooting compatibility problems.

---

## Initial Lab Readiness Checklist

Before proceeding to the Linux and Python fundamentals sections, verify the following:

- [ ] A CCIE EI Host VM or alternative Linux workstation is available.
- [ ] The Linux system boots successfully.
- [ ] A Linux terminal can be opened.
- [ ] A text editor is available.
- [ ] The operating system version has been identified.
- [ ] The Python 3 version has been identified.
- [ ] A simple Python command executes successfully.
- [ ] A Python script can be created and executed.
- [ ] A directory for automation exercise files has been created.
- [ ] The availability of pip has been checked.
- [ ] The availability of requests, PyYAML, and Jinja2 has been checked.

The following items are useful but are not required to begin learning Python:

- [ ] Postman is available.
- [ ] curl is available.
- [ ] HOST can communicate with an IOS XE router.
- [ ] A method of backing up lab files is available.
- [ ] Internet connectivity is available when required.

Missing Python packages and additional lab components can be configured when they are introduced in the relevant tutorials.

---

## Key Concepts

- The CCIE EI Host VM provides a Linux-based workstation intended for CCIE EI preparation.
- A standard Linux installation can also be used for most automation exercises.
- The original publicly available Host VM may contain older software versions.
- The automation workstation can run within the network virtualization environment or on a separate hypervisor.
- Most foundational Python and data encoding exercises do not require network devices.
- Python 3 is the primary programming language used throughout this curriculum.
- The Python standard library includes modules for JSON, XML, regular expressions, and other common tasks.
- External Python packages provide additional functionality, such as HTTP requests, YAML processing, and Jinja templating.
- Postman and curl can be used to interact with HTTP-based APIs.
- Guest Shell scripts execute within the IOS XE Guest Shell environment.
- Existing SD-WAN labs can be reused for vManage API exercises.
- A separate Linux VM may be useful for telemetry collection.
- Lab components should be introduced progressively as they become necessary.
- Important scripts and exercise files should be backed up outside individual lab nodes.