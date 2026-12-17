# 5.2.b Guest Shell

**Guest Shell** is a containerized Linux environment embedded within Cisco IOS XE that allows users to execute Linux commands, Python scripts, and other applications directly on a network device.

Like [Embedded Event Manager (EEM)](../eem/overview.md), Guest Shell provides **on-device automation**.

However, whereas EEM applets use IOS XE-specific commands and programming constructs, Guest Shell provides a general-purpose Linux and Python environment.

Guest Shell can be used to automate tasks such as:

- Collecting and processing operational information.
- Generating and applying device configurations.
- Performing automated configuration verification.
- Collecting diagnostic information in response to network events.
- Interacting with external systems and APIs.
- Executing Python scripts in response to EEM events.

Guest Shell allows many automation tasks to be performed without requiring an external automation server.

---

## Guest Shell Architecture

Guest Shell operates as an isolated Linux container within the network device and is managed by Cisco's **IOx** application hosting infrastructure.

```text
+-------------------------------------------------+
|                IOS XE Device                    |
|                                                 |
|  +------------------+     +------------------+  |
|  |      IOS XE      |     |   Guest Shell    |  |
|  |                  |     |                  |  |
|  |   CLI            |<--->|   CLI Module     |  |
|  |   EEM            |<--->|   EEM Module     |  |
|  |   Filesystem     |<--->|   Python Scripts |  |
|  |                  |     |   Linux Tools    |  |
|  +------------------+     +------------------+  |
|                                                 |
+-------------------------------------------------+
```

Although Guest Shell provides a separate execution environment, it can interact with IOS XE through Cisco-provided Python modules and shared filesystem directories.

Guest Shell can also be configured with network connectivity to communicate with external devices and services.

Guest Shell support, networking options, and available software packages vary depending on the device platform and IOS XE version.

---

## Linux Environment

Guest Shell provides a Linux environment in which users can execute standard Linux commands and Python scripts.

After Guest Shell has been enabled, the following privileged EXEC command opens an interactive Bash shell:

```text
R1# guestshell run bash
```

Linux commands can then be executed directly within Guest Shell.

Alternatively, individual Linux commands can be executed from the IOS XE CLI without entering an interactive shell:

```text
R1# guestshell run ls
R1# guestshell run pwd
R1# guestshell run python3 --version
```

The Python interpreter can also be accessed interactively:

```text
R1# guestshell run python3
```

Guest Shell includes Python and supports the installation of additional software packages.

Modern IOS XE releases use Python 3 within Guest Shell.

The Linux and Python skills introduced in the following sections can be applied directly within Guest Shell:

- [Linux Fundamentals](../../foundations/linux/overview.md)
- [Python Fundamentals](../../foundations/python/overview.md)

Guest Shell-specific configuration and operation are covered in [5.2.b (i) Linux Environment](linux/overview.md).

---

## CLI Python Module

Cisco provides the **CLI Python module** (`cli`), which allows Python scripts running within Guest Shell to execute CLI commands on the local IOS XE device.

The module supports both operational and configuration commands.

For example, the following Python code executes the `show ip interface brief` command and displays its output:

```python
import cli

output = cli.execute("show ip interface brief")
print(output)
```

Because the command output is returned to Python, it can be processed using standard Python features such as string methods, regular expressions, conditional statements, and loops.

Python scripts can also generate and apply IOS XE configuration commands.

Unlike external CLI-based automation, the CLI Python module does not require the script to establish an SSH connection to the local device.

The CLI Python module is covered in [5.2.b (ii) CLI Python Module](cli-module/overview.md).

---

## EEM Python Module

Guest Shell can be integrated with EEM to execute Python scripts in response to events detected by IOS XE.

There are two primary approaches to integrating EEM with Python:

| Approach | Description |
|---|---|
| EEM applet | An EEM applet executes a standard Python script using the `guestshell run python3` command. |
| EEM Python policy | A Python script is registered directly with EEM as a policy and executed when its specified event occurs. |

Both approaches allow Python to be used for event-driven automation.

For example, a Python script could be executed when an OSPF adjacency fails to collect troubleshooting information and save it to a file.

The **EEM Python module** (`eem`) provides EEM-specific functions that allow registered Python policies to:

- Access information about the triggering event.
- Access user-defined EEM environment variables.
- Execute IOS XE CLI commands.
- Generate syslog messages.
- Perform other supported EEM actions.

The `eem` module is available to registered EEM Python policies, not to standard Python scripts executed using the `guestshell run python3` command.

Integration between EEM and Python is covered in [5.2.b (iii) EEM Python Module](eem-module/overview.md).

---

## On-Device Automation Methods

EEM applets, Guest Shell Python scripts, and EEM Python policies provide different approaches to on-device automation.

| Characteristic | EEM Applet | Guest Shell Python Script | EEM Python Policy |
|---|---|---|---|
| Implementation | IOS XE configuration | Python script | Python script with EEM event specification |
| Execution environment | EEM | Guest Shell | Guest Shell |
| Guest Shell required | No | Yes | Yes |
| Direct access to IOS XE CLI | Yes | Yes, using `cli` | Yes |
| EEM event registration | Yes | No | Yes |
| Access to the `eem` module | No | No | Yes |
| General-purpose Python programming | No | Yes | Yes |

EEM applets are often sufficient for relatively simple event-driven tasks.

Guest Shell Python scripts are useful when automation requires more complex data processing, configuration generation, file manipulation, or other Python functionality.

EEM Python policies combine event-driven execution with Python programming and direct access to EEM-specific functions.

---

## CCIE EI Learning Objectives

CCIE EI candidates should be comfortable performing the following tasks:

- Enabling, accessing, and managing Guest Shell.
- Configuring and verifying Guest Shell network connectivity.
- Accessing shared files from IOS XE and Guest Shell.
- Creating, transferring, and executing Python scripts.
- Executing IOS XE operational and configuration commands using Python.
- Processing CLI output and implementing automated configuration changes.
- Executing Python scripts from EEM applets.
- Registering and executing EEM Python policies.
- Accessing EEM event information and performing EEM actions using Python.
- Verifying and troubleshooting Guest Shell and Python-based automation.

The primary objective is to develop practical on-device automation skills, rather than comprehensive knowledge of Linux system administration or the IOx application hosting infrastructure.

This section is divided into three subsections:

- [5.2.b (i) Linux Environment](linux/overview.md)
- [5.2.b (ii) CLI Python Module](cli-module/overview.md)
- [5.2.b (iii) EEM Python Module](eem-module/overview.md)

---

## References

- [Cisco IOS XE 17.15.x: Guest Shell](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/1715/b_1715_programmability_cg/m_1715_prog_guestshell.html)
- [Cisco IOS XE 17.15.x: Python API](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/1715/b_1715_programmability_cg/m_1715_prog_python_api.html)
- [Cisco IOS XE 17.9.x: EEM Python Module](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/179/b_179_programmability_cg/m_179_prog_eem_python.html)