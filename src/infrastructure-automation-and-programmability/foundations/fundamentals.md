# Network Automation and Programmability Fundamentals

**Network automation** is the use of software to perform network configuration, monitoring, verification, and troubleshooting tasks with reduced manual intervention.

**Network programmability** is the ability to interact with and control network devices, controllers, and services through programmable interfaces.

Although these terms are closely related, they describe different concepts.

| Concept | Description | Example |
|---|---|---|
| Automation | Performing tasks automatically | Backing up device configurations every night |
| Programmability | Interacting with a system through programmable interfaces | Retrieving interface information through a REST API |

Programmability provides mechanisms that can be used to implement automation.

However, automation does not necessarily require a modern programmable interface. For example, a script that connects to a router through SSH and executes CLI commands is also a form of network automation.

Similarly, programmability does not necessarily imply automation. An engineer can manually submit an API request using Postman.

---

## Network Automation Use Cases

Network automation can be applied to many aspects of network operations.

| Use Case | Example |
|---|---|
| Configuration management | Configure OSPF on multiple routers |
| Configuration generation | Generate device configurations from templates |
| Configuration backup | Periodically save device configurations |
| Inventory management | Collect device hostnames, IP addresses, and software versions |
| Monitoring | Identify devices experiencing high CPU utilization |
| Compliance | Identify devices missing required security configurations |
| Verification | Verify that all expected BGP neighbors are established |
| Troubleshooting | Collect diagnostic information when an interface fails |
| Remediation | Automatically correct certain detected problems |
| Provisioning | Deploy configurations to newly installed devices |

Automation is not limited to making configuration changes.

Many useful automation tasks are **read-only operations** that collect, process, and report information without modifying the network.

Read-only automation is a useful starting point when learning network automation because it allows scripts and workflows to be tested with a lower risk of unintended configuration changes.

---

## Programmatic Interfaces

A **programmatic interface** provides a mechanism through which software can interact with a system.

Cisco network devices and controllers support several types of interfaces that can be used for automation.

### CLI-Based Automation

Traditional network automation often involves executing CLI commands through SSH.

```text
+---------------------+
|  Automation Script  |
+----------+----------+
           |
           | SSH
           |
+----------v----------+
|     IOS XE CLI      |
+---------------------+
```

The script establishes an SSH session, executes commands, and processes the resulting output.

For example:

```text
R1# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet1       192.0.2.1       YES manual up                    up
GigabitEthernet2       198.51.100.1    YES manual administratively down down
Loopback0              1.1.1.1         YES manual up                    up
```

An automation script could process this output to determine:

- Which interfaces exist.
- Which IPv4 addresses are configured.
- Which interfaces are administratively down.
- Which interfaces have an operationally down line protocol.

However, CLI output is primarily designed for human interpretation.

An automation script must identify and extract the relevant information from the text. This process is called **parsing**.

Changes to command output formatting can cause a CLI parsing script to fail, even if the underlying information has not changed.

CLI-based automation remains useful because:

- Network engineers are already familiar with CLI commands.
- The CLI exposes a wide range of device functionality.
- Some features might not be exposed through other programmable interfaces.
- Existing operational procedures can be converted into scripts.

The Cisco IOS XE CLI Python module, covered later in this section, provides a mechanism for executing IOS XE CLI commands from Python scripts running within Guest Shell.

### API-Based Automation

An **Application Programming Interface (API)** defines how software components can interact with each other.

A network device or controller can expose an API that allows applications to retrieve information, modify configurations, or invoke operations.

```text
+---------------------+
|  Automation Script  |
+----------+----------+
           |
           | API Request
           v
+---------------------+
|         API         |
|                     |
|  Device/Controller  |
+---------------------+
           |
           | API Response
           v
+---------------------+
|  Automation Script  |
+---------------------+
```

For example, an API might return interface information in the following JSON format:

```json
{
    "interfaces": [
        {
            "name": "GigabitEthernet1",
            "ip_address": "192.0.2.1",
            "admin_status": "up",
            "oper_status": "up"
        },
        {
            "name": "GigabitEthernet2",
            "ip_address": "198.51.100.1",
            "admin_status": "down",
            "oper_status": "down"
        }
    ]
}
```

This is an illustrative JSON response, not the response schema of a specific Cisco API.

Unlike traditional CLI output, the information is organized into explicitly named fields.

An automation script can access the fields directly after decoding the JSON response into an appropriate data structure.

APIs commonly provide operations for:

- Retrieving information.
- Creating resources.
- Updating resources.
- Deleting resources.
- Invoking operational tasks.

Cisco vManage and Cisco DNA Center provide HTTP-based APIs that are covered in Section 5.3.

### CLI vs. API-Based Automation

| Characteristic | CLI-Based Automation | API-Based Automation |
|---|---|---|
| Interface | Command-line interface | Application programming interface |
| Input | CLI commands | API-defined requests |
| Output | Often human-readable text | Often structured data |
| Data processing | Text parsing is often required | Structured data decoding is often supported |
| Feature coverage | Depends on available CLI commands | Depends on available API operations |
| Compatibility | Command syntax and output can vary | API versions and schemas can vary |

APIs are generally preferable when they expose the required functionality and provide structured responses.

However, CLI-based automation remains an important network automation technique.

---

## Structured vs. Unstructured Data

Automation scripts frequently need to process information retrieved from network devices.

The format of that information affects how easily a script can interpret it.

### Unstructured and Semi-Structured Data

Unstructured data does not follow a predefined machine-readable data model.

For example, consider the following syslog message:

```text
*Dec 1 10:00:00.123: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
```

A human can easily identify the interface name and the reported state.

An automation script must extract these values from the message.

Although the message follows recognizable conventions, its information is not represented as explicitly named data fields.

Much traditional CLI output and system logging output is better described as **semi-structured data** because it follows recognizable patterns without necessarily providing a formal machine-readable representation.

Regular expressions and other text-processing techniques can be used to extract information from such data.

### Structured Data

Structured data organizes information according to a defined structure.

The information from the previous syslog example could be represented using JSON:

```json
{
    "timestamp": "2026-12-01T10:00:00.123",
    "facility": "LINK",
    "severity": 3,
    "mnemonic": "UPDOWN",
    "interface": "GigabitEthernet1",
    "state": "down"
}
```

Each value is associated with a named field.

An automation application can retrieve the interface name without searching through the entire message.

For example, if the JSON data has been decoded into a Python dictionary named `event`, the interface name can be accessed as follows:

```python
print(event["interface"])
```

Output:

```text
GigabitEthernet1
```

Python dictionaries and JSON decoding are introduced later in this section.

### Data Formats, Data Models, and Templates

Several technologies used in network automation perform different functions.

| Technology | Category | Purpose |
|---|---|---|
| JSON | Data encoding format | Represents structured data |
| XML | Markup and data encoding format | Represents hierarchical data |
| YAML | Data serialization language | Represents structured data in a human-readable format |
| YANG | Data modeling language | Defines the structure, data types, and constraints of modeled data |
| Jinja | Templating engine | Generates text from templates and input data |

These technologies should not be confused with each other.

For example, a YANG model can define the structure and permitted values of interface configuration data. JSON or XML can represent actual data conforming to that model.

Jinja, on the other hand, can generate configuration commands using data provided as input.

---

## Imperative vs. Declarative Automation

Automation systems can express network operations using imperative or declarative approaches.

### Imperative Automation

**Imperative automation** specifies the operations that should be performed.

It describes **how** to achieve a particular result.

For example, the following IOS XE commands specify a sequence of configuration operations:

```text
interface Loopback100
 ip address 10.100.100.1 255.255.255.255
 no shutdown
```

A script could instruct a router to execute these commands in the specified order.

The engineer determines the operations required to reach the intended configuration.

### Declarative Automation

**Declarative automation** specifies the desired result rather than explicitly defining every operation required to achieve it.

It describes **what** the resulting state should be.

For example:

```yaml
interfaces:
  - name: Loopback100
    ip_address: 10.100.100.1
    prefix_length: 32
    enabled: true
```

This YAML document describes the intended configuration of an interface.

A declarative automation system could compare this desired state with the device's current state and determine which configuration changes are necessary.

However, the YAML document alone does not perform any automation. An application or automation system must interpret and apply it.

### Imperative vs. Declarative Summary

| Characteristic | Imperative | Declarative |
|---|---|---|
| Primary focus | How to perform a task | What result is desired |
| Input | Operations or instructions | Desired state |
| Example | Execute IOS XE CLI commands | Ensure an interface has a specified IP address |
| Implementation details | Explicitly specified by the engineer | Determined by the implementing system |

The distinction depends on the automation system's behavior, not simply the file format or protocol being used.

For example, a Python script can implement declarative behavior, and an API can expose imperative operations.

---

## Current State vs. Desired State

Two important concepts in configuration automation are **current state** and **desired state**.

- **Current state:** The actual configuration or operational state of a system.
- **Desired state:** The configuration or operational state that the system is intended to have.

Consider an interface with the following configuration:

```text
R1# show running-config interface GigabitEthernet1
!
interface GigabitEthernet1
 description OLD-WAN
 ip address 192.0.2.1 255.255.255.0
end
```

The desired interface configuration is:

```yaml
interface: GigabitEthernet1
description: INTERNET-WAN
ip_address: 192.0.2.1
prefix_length: 24
```

Comparing the current state with the desired state reveals the following:

| Parameter | Current State | Desired State | Change Required? |
|---|---|---|---|
| Interface | GigabitEthernet1 | GigabitEthernet1 | No |
| Description | OLD-WAN | INTERNET-WAN | Yes |
| IP address | 192.0.2.1 | 192.0.2.1 | No |
| Prefix length | 24 | 24 | No |

An automation application could determine that only the interface description needs to be modified.

```text
R1(config)# interface GigabitEthernet1
R1(config-if)# description INTERNET-WAN
```

After applying the change, the application should retrieve the current state again and verify that it matches the desired state.

### Configuration Drift

**Configuration drift** occurs when the actual configuration of a device differs from its intended or standardized configuration.

Configuration drift can result from:

- Manual configuration changes.
- Inconsistent configuration procedures.
- Failed automation operations.
- Partial configuration deployments.
- Changes made by multiple administrators or automation systems.

Automation can be used to periodically compare actual configurations against an intended configuration standard.

Detected differences can be reported to an administrator or corrected automatically, depending on the automation policy.

---

## Idempotency

An operation is **idempotent** if performing it multiple times has the same intended effect on the target state as performing it once.

Idempotency is an important property of configuration automation because scripts may need to be executed repeatedly.

### Idempotent Operation Example

Consider the following IOS XE configuration command:

```text
R1(config)# hostname R1
```

Executing the command once sets the hostname to `R1`.

Executing it again leaves the hostname as `R1`.

The resulting hostname is the same regardless of how many times the command is executed.

Therefore, the operation is idempotent with respect to the configured hostname.

### Non-Idempotent Operation Example

Consider a Python script that appends an entry to a file:

```python
with open("devices.txt", "a") as file:
    file.write("R1\n")
```

The Python syntax will be explained later.

After executing the script once, an initially empty file contains:

```text
R1
```

After executing the script three times, the file contains:

```text
R1
R1
R1
```

Each execution modifies the resulting state of the file.

Therefore, this operation is not idempotent.

Other examples of non-idempotent operations include:

- Incrementing a counter.
- Appending an entry to a list without checking for duplicates.
- Creating a new resource with a different identifier on each execution.
- Sending an additional notification each time a script runs.

Non-idempotent operations are not necessarily undesirable. For example, recording a new log entry each time an event occurs is intentional.

However, an engineer must understand the consequences of repeating such operations.

### Implementing Idempotent Automation

One approach to implementing idempotent configuration automation is to compare the current state with the desired state before making changes.

```text
          Retrieve Current State
                    |
                    v
         Compare with Desired State
                    |
                    v
             Change Required?
              /           \
            Yes            No
             |              |
             v              |
        Apply Change        |
             |              |
             +------+-------+
                    |
                    v
             Verify State
```

For example, an automation script could:

1. Retrieve the current hostname.
2. Compare it with the desired hostname.
3. Change the hostname only if the values differ.
4. Verify the resulting hostname.

If the script is executed again after a successful configuration change, no further configuration change is necessary.

A preliminary state comparison is not required for every idempotent operation. Some operations are inherently idempotent, such as setting a particular configuration parameter to a fixed value.

**Idempotency does not mean that an operation is read-only, that it cannot fail, or that it cannot produce additional logs or other incidental effects.** It describes the intended effect of repeating the operation on the relevant target state.

---

## Automation Workflows

A typical network configuration automation workflow consists of several stages.

```text
+-----------------------+
|       Input Data      |
+-----------+-----------+
            |
            v
+-----------------------+
|       Validation      |
+-----------+-----------+
            |
            v
+-----------------------+
|   Collect Current     |
|         State         |
+-----------+-----------+
            |
            v
+-----------------------+
|   Determine Required  |
|        Changes        |
+-----------+-----------+
            |
            v
+-----------------------+
|   Generate and Apply  |
|     Configuration     |
+-----------+-----------+
            |
            v
+-----------------------+
|       Verification    |
+-----------+-----------+
            |
            v
+-----------------------+
|    Reporting and/or   |
|    Error Handling     |
+-----------------------+
```

Not every automation workflow requires every stage.

For example, a read-only monitoring script does not need to generate or apply configuration changes.

### Input Data

Input data provides the information required to perform a task.

For example, an automation script might use the following network inventory:

```yaml
devices:
  - hostname: R1
    management_ip: 192.0.2.1

  - hostname: R2
    management_ip: 192.0.2.2

  - hostname: R3
    management_ip: 192.0.2.3
```

Input data can be obtained from:

- JSON, XML, or YAML files.
- Command-line arguments.
- User input.
- API responses.
- Databases.
- Network device CLI output.

### Validation

Input validation ensures that the supplied data is suitable for the intended operation.

For example, before configuring an interface IP address, an automation script could verify that:

- The required fields are present.
- The IP address is valid.
- The prefix length is within the permitted range.
- The target interface exists.

Input validation can prevent invalid data from being used to generate incorrect configurations.

### Collecting Current State

The automation application retrieves relevant information about the existing network configuration or operational state.

Information can be obtained through:

- CLI commands.
- API requests.
- NETCONF.
- RESTCONF.
- SNMP.
- Telemetry data.

Collecting current state allows an application to identify required changes and avoid unnecessary operations.

### Configuration Generation

Configuration generation converts input data into a format suitable for the target system.

For example, the following input data:

```yaml
hostname: R1
interface: Loopback100
ip_address: 10.100.100.1
subnet_mask: 255.255.255.255
```

Could be combined with the following Jinja template:

```jinja2
hostname {{ hostname }}
interface {{ interface }}
 ip address {{ ip_address }} {{ subnet_mask }}
```

To generate this IOS XE configuration:

```text
hostname R1
interface Loopback100
 ip address 10.100.100.1 255.255.255.255
```

Jinja templating is covered in Section 5.1.d.

Configuration generation and configuration deployment are distinct operations.

Generating a configuration file does not automatically apply it to a network device.

### Configuration Deployment

The generated configuration is applied to the target device or controller.

Possible deployment mechanisms include:

- Executing CLI commands through SSH.
- Executing IOS XE commands through the CLI Python module.
- Submitting configuration through a controller API.
- Modifying configuration through NETCONF or RESTCONF.

Before deployment, the generated configuration should be reviewed or validated where possible.

### Verification

Verification determines whether the intended operation succeeded.

For example, after configuring an OSPF neighbor relationship, a script might verify that the expected neighbor reaches the FULL state.

Verification should distinguish between:

- Successful execution of an automation script.
- Successful delivery of a configuration request.
- Successful application of the requested configuration.
- Successful operation of the configured network feature.

These are not necessarily equivalent.

An API might accept a configuration request even though the configuration deployment is still in progress.

Similarly, a router might accept an OSPF configuration even though an adjacency cannot form because of a parameter mismatch.

**Successful configuration does not necessarily imply successful network operation.**

Verification should therefore include both configuration and operational checks when appropriate.

### Reporting and Error Handling

An automation workflow should communicate its results.

For example:

```text
Device    Configuration    Verification
R1        SUCCESS          SUCCESS
R2        SUCCESS          FAILED
R3        FAILED           NOT PERFORMED
```

Rather than simply terminating when an error occurs, an automation script should handle errors appropriately.

Depending on the task, error handling might involve:

- Reporting the failure.
- Retrying an operation when safe.
- Skipping an unreachable device.
- Terminating the workflow.
- Restoring a previous configuration.
- Notifying an administrator.

An operation that times out might still have been processed by the target system. Retrying a non-idempotent operation without checking its previous result could cause unintended duplicate changes.

Exception handling and API error handling are covered later in this section.

---

## Scheduled, On-Demand, and Event-Driven Automation

Automation tasks can be initiated in several ways.

### On-Demand Automation

On-demand automation is initiated manually.

For example, an engineer executes a Python script to retrieve the current interface status of several devices.

```text
Administrator
      |
      v
 Execute Script
      |
      v
 Perform Task
```

On-demand automation is useful for:

- Configuration deployments.
- Pre-change and post-change verification.
- Troubleshooting.
- Collecting information when required.

### Scheduled Automation

Scheduled automation executes according to a predefined schedule.

For example:

- Back up configurations every night.
- Generate an inventory report every Monday.
- Check device reachability every five minutes.

```text
     Timer
       |
       v
 Execute Script
       |
       v
 Perform Task
```

Scheduling can be implemented through external systems or supported on-device mechanisms, such as EEM timer event detectors.

### Event-Driven Automation

**Event-driven automation** executes in response to a detected event.

Examples include:

- An interface changes state.
- A routing protocol neighbor fails.
- An object tracking state changes.
- CPU utilization exceeds a threshold.
- A particular CLI command is executed.

```text
 Network Event
       |
       v
 Event Detection
       |
       v
 Execute Actions
```

Cisco EEM is an important example of event-driven automation.

For example, an EEM applet could detect an OSPF adjacency failure and automatically collect diagnostic information.

```text
OSPF Adjacency Failure
          |
          v
    Syslog Message
          |
          v
  EEM Event Detector
          |
          v
 Execute Show Commands
          |
          v
 Save Diagnostic Output
```

EEM event detectors and actions are covered in Section 5.2.a.

---

## Open-Loop vs. Closed-Loop Automation

Automation systems can operate with or without feedback from the managed network.

### Open-Loop Automation

**Open-loop automation** performs an operation without using feedback about the resulting state to determine subsequent actions.

For example, a script might send a configuration command to a router without checking whether the intended configuration or operational result was achieved.

```text
 Automation System
         |
         | Configuration
         v
   Network Device
```

Open-loop automation is relatively simple to implement but provides limited assurance that the intended result has been achieved.

### Closed-Loop Automation

**Closed-loop automation** uses feedback from the network to determine whether further actions are necessary.

```text
+-----------------------+
|   Automation System   |
|                       |
|    Analyze Feedback   |
|    Determine Action   |
+------+----------^-----+
       |          |
       |          |
 Configuration  Feedback
       |          |
       v          |
+-----------------------+
|    Network Device     |
+-----------------------+
```

For example, an automation system could:

1. Detect that a device is missing a required configuration.
2. Apply the missing configuration.
3. Retrieve the device's updated configuration.
4. Compare the updated configuration with the intended configuration.
5. Determine whether additional action is necessary.

Closed-loop automation can combine:

- Network monitoring.
- Telemetry.
- Event detection.
- Configuration automation.
- Verification.
- Automated remediation.

Closed-loop automation does not necessarily require artificial intelligence or machine learning. It can be implemented using predefined conditions and actions.

A system that simply reports a problem to an administrator without automatically using that information to determine further control actions is not necessarily a closed-loop control system.

---

## Example: Network Inventory Processing

Consider a network with three routers.

An automation script is provided with the following information:

```python
devices = [
    {"hostname": "R1", "status": "reachable"},
    {"hostname": "R2", "status": "unreachable"},
    {"hostname": "R3", "status": "reachable"}
]
```

The objective is to display only the hostnames of unreachable devices.

The following Python code accomplishes this:

```python
for device in devices:
    if device["status"] == "unreachable":
        print(device["hostname"])
```

Output:

```text
R2
```

Although the Python syntax has not yet been introduced, the logic is relatively simple:

1. Examine each device in the collection.
2. Check whether its status is `unreachable`.
3. Display its hostname if the condition is satisfied.

This example demonstrates three fundamental components of automation:

| Component | Example |
|---|---|
| Data | Device hostnames and reachability status |
| Logic | Determine whether each device is unreachable |
| Action | Display the hostname of each unreachable device |

The script does not retrieve the reachability information itself. It processes information that has already been supplied.

In a more advanced example, the information could be retrieved dynamically from a network controller API.

The same processing logic could then be used to identify unreachable devices, regardless of whether the network contains three devices or thousands.

The Python fundamentals section will introduce all of the programming concepts used in this example.

---

## Practice Exercises

These introductory exercises focus on automation concepts rather than programming syntax.

### Exercise 1: Automation vs. Programmability

An engineer manually uses Postman to retrieve device information through the vManage API.

Is this an example of automation, programmability, or both?

<details>
<summary>Show Solution</summary>

It is an example of **programmability**.

The engineer is interacting with a programmable interface, but the request is being submitted manually.

A script that automatically submits the same request and processes its response would be an example of both automation and programmability.

</details>

### Exercise 2: Structured Data

Consider the following CLI output:

```text
GigabitEthernet1 is up, line protocol is up
```

Represent the interface name, interface status, and line protocol status as structured JSON data.

<details>
<summary>Show Solution</summary>

One possible representation is:

```json
{
    "interface": "GigabitEthernet1",
    "interface_status": "up",
    "line_protocol_status": "up"
}
```

Each value is associated with a named field.

Other field names and structures are also possible.

</details>

### Exercise 3: Idempotency

Determine whether each operation is idempotent:

1. Set an interface description to `WAN`.
2. Append the text `WAN` to a file.
3. Set a device hostname to `R1`.
4. Increase a counter by one.
5. Ensure that an interface is administratively enabled.

<details>
<summary>Show Solution</summary>

| Operation | Idempotent? |
|---|---|
| Set an interface description to WAN | Yes |
| Append WAN to a file | No |
| Set a device hostname to R1 | Yes |
| Increase a counter by one | No |
| Ensure that an interface is administratively enabled | Yes |

Repeating an idempotent operation does not further modify the intended target state after that state has been achieved.

</details>

### Exercise 4: Automation Triggers

Identify the type of automation trigger used in each scenario:

1. A configuration backup is performed every night at midnight.
2. An administrator manually executes a Python monitoring script.
3. An EEM applet executes when a BGP adjacency fails.
4. A script retrieves interface statistics every 60 seconds.

<details>
<summary>Show Solution</summary>

| Scenario | Trigger Type |
|---|---|
| Nightly configuration backup | Scheduled |
| Manually executed Python script | On-demand |
| BGP adjacency failure | Event-driven |
| Interface statistics every 60 seconds | Scheduled |

</details>

### Exercise 5: Configuration Verification

An automation script configures OSPF on two routers. Both routers accept all configuration commands without reporting an error.

Does this prove that an OSPF adjacency has formed?

What additional verification should be performed?

<details>
<summary>Show Solution</summary>

No. Successful application of configuration commands does not guarantee successful protocol operation.

The automation script should verify the operational state of OSPF, for example by processing the output of:

```text
show ip ospf neighbor
```

If the routers are expected to form a full adjacency, the script should verify that the expected neighbor is present and has reached the FULL state.

Routing table information and end-to-end reachability can also be verified if required by the intended operation.

</details>

### Exercise 6: Current State and Desired State

A router has the following interface configuration:

```text
interface GigabitEthernet1
 description WAN
 ip address 192.0.2.1 255.255.255.0
 shutdown
```

The desired state is:

```yaml
interface: GigabitEthernet1
description: WAN
ip_address: 192.0.2.1
prefix_length: 24
enabled: true
```

Determine the minimum configuration change required to achieve the desired state.

<details>
<summary>Show Solution</summary>

The interface description, IP address, and prefix length already match the desired state.

Only the administrative state must be changed.

```text
R1(config)# interface GigabitEthernet1
R1(config-if)# no shutdown
```

The automation application should subsequently verify that the interface is administratively enabled.

An administratively enabled interface does not necessarily have an operationally up link.

</details>

---

## Key Concepts

- Network automation reduces the manual intervention required to perform network operations.
- Network programmability provides interfaces through which software can interact with network devices and controllers.
- Automation can be implemented using both traditional CLI commands and APIs.
- Traditional CLI output often requires text parsing to extract relevant information.
- Structured data provides explicitly organized information that is easier for applications to process.
- Data encoding formats, data modeling languages, and templating engines perform different functions.
- Imperative automation specifies the operations required to achieve a result.
- Declarative automation specifies the desired result.
- Configuration drift occurs when the actual configuration differs from its intended configuration.
- An idempotent operation has the same intended effect on the target state whether performed once or multiple times.
- Automation workflows can include input validation, state collection, configuration generation, deployment, verification, and error handling.
- Successful execution of configuration commands does not necessarily indicate successful network operation.
- Automation can be initiated manually, according to a schedule, or in response to detected events.
- Open-loop automation does not use resulting-state feedback to determine subsequent control actions.
- Closed-loop automation uses feedback to determine whether additional actions are necessary.
- Network automation commonly combines input data, processing logic, and actions.