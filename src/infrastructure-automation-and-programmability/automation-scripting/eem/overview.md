# 5.2.a EEM Applets

**Embedded Event Manager (EEM)** is an automation framework built into Cisco IOS and IOS XE that allows network devices to perform predefined actions in response to events.

EEM provides **on-device automation**, meaning that automation logic is executed directly on the network device rather than on an external automation server.

EEM can be used to automate configuration changes, collect diagnostic information, monitor network conditions, and perform routine administrative tasks.

For example, EEM can automatically:

- Generate a custom syslog message when a routing protocol adjacency fails.
- Collect diagnostic information when an interface goes down.
- Modify the device configuration when a tracked object changes state.
- Save the running configuration at regular intervals.
- Prevent the execution of specific CLI commands.

Because EEM operates locally on the device, it does not require connectivity to an external automation system.

---

## EEM Policies

An **EEM policy** defines the conditions under which automation logic is executed and the actions to perform.

EEM policies can be implemented using applets or scripts.

| Policy Type | Description |
|---|---|
| Applet | Defined directly in the IOS XE configuration using EEM-specific CLI commands |
| Script | Implemented using a scripting language, such as Tcl or Python, and stored in a file |

EEM applets support variables, regular expressions, conditional statements, loops, and other programming constructs without requiring an external scripting language.

This section focuses on EEM applets. Integration between EEM and Python is covered in [5.2.b Guest Shell](../guest-shell/overview.md).

---

## EEM Operation

EEM uses an **event-driven** execution model.

An EEM applet consists of two primary components:

- **Event detector**: Defines the conditions that trigger the applet.
- **Actions**: Define the operations performed when the applet is triggered.

```text
+------------------------+
|    Monitored Source    |
|  Syslog, CLI, Timer,   |
|     Track, SNMP...     |
+-----------+------------+
            |
            v
+------------------------+
|     Event Detector     |
|  Detect Matching Event |
+-----------+------------+
            |
            v
+------------------------+
|          EEM           |
|   Trigger the Applet   |
+-----------+------------+
            |
            v
+------------------------+
|        Actions         |
| Execute Applet Logic   |
+------------------------+
```

For example, consider an EEM applet that generates a custom syslog message when an OSPF adjacency changes state:

1. IOS XE generates a syslog message indicating the OSPF adjacency change.
2. The EEM syslog event detector identifies a matching message.
3. EEM triggers the associated applet.
4. The applet generates a custom syslog message.

An EEM applet normally remains registered and waits for its triggering conditions to be satisfied. It can execute multiple times as matching events occur.

---

## Event Detectors

An **event detector (ED)** monitors a particular source of information or type of activity on the device.

When the configured conditions are satisfied, the event detector publishes an event that can trigger an associated EEM policy.

IOS XE supports numerous event detectors. The following are particularly relevant to CCIE EI:

| Event Detector | Purpose |
|---|---|
| `none` | Allows manual execution of an EEM applet |
| `syslog` | Detects syslog messages matching a specified pattern |
| `cli` | Detects CLI commands matching a specified pattern |
| `timer` | Triggers an applet based on time |
| `interface` | Monitors interface statistics |
| `track` | Detects changes in the state of a tracked object |
| `snmp` | Monitors SNMP MIB object values |

Event detectors can provide information about the triggering event to the applet through event-specific variables.

For example, the syslog event detector provides access to the syslog message that triggered the applet.

EEM also supports **multiple event correlation**, which allows an applet to be triggered based on a combination of events rather than a single event.

The available event detectors and their options can vary depending on the platform and software version.

---

## Actions

**Actions** define what an EEM applet does when it is executed.

Common EEM actions include:

| Action | Purpose |
|---|---|
| `syslog` | Generate a syslog message |
| `cli` | Execute an IOS XE CLI command |
| `puts` | Display text |
| `set` | Assign a value to a variable |
| `regexp` | Perform regular expression matching |
| `if` | Perform conditional execution |
| `foreach` | Iterate over a collection of values |
| `while` | Repeat actions while a condition is satisfied |
| `wait` | Pause execution for a specified duration |

Each action is identified by a **label**.

EEM processes action labels in alphanumeric order, not numerical order. Conditional statements and loops can alter the normal sequential execution of actions.

Using consistently formatted labels, such as `0010`, `0020`, and `0030`, helps ensure the intended execution order and makes it easier to insert additional actions later.

---

## Basic EEM Applet Example

The following EEM applet generates a custom syslog message whenever an OSPF adjacency change message is detected:

```text
R1(config)# event manager applet OSPF-MONITOR
R1(config-applet)# event syslog pattern "%OSPF-5-ADJCHG:"
R1(config-applet)# action 0010 syslog msg "An OSPF adjacency has changed state"
```

In this example:

- `event manager applet OSPF-MONITOR` defines an EEM applet named `OSPF-MONITOR`.
- `event syslog pattern "%OSPF-5-ADJCHG:"` configures the event detector.
- `action 0010 syslog msg` configures an action that generates a custom syslog message.

Whenever IOS XE generates a syslog message matching the configured pattern, the applet generates an additional message.

An EEM applet can also be configured for manual execution:

```text
R1(config)# event manager applet MANUAL-TEST
R1(config-applet)# event none
R1(config-applet)# action 0010 syslog msg "EEM applet executed successfully"
```

The `event none` command allows the applet to be executed manually using the following privileged EXEC command:

```text
R1# event manager run MANUAL-TEST
```

Manually triggered applets are useful for developing and testing automation logic before configuring an automatic event detector.

---

## EEM vs. External Automation

EEM complements external network automation tools.

| Characteristic | EEM Applets | External Automation |
|---|---|---|
| Execution location | Network device | External host or controller |
| Typical scope | Individual device | One or more devices |
| Common triggers | Local events and timers | Scripts, schedules, APIs, and external events |
| Management connectivity required | Not for local operations | Generally required |
| Common applications | Event response, monitoring, and troubleshooting | Configuration deployment, auditing, and orchestration |

EEM is particularly useful when a device must respond to a local event even if connectivity to an external management system is unavailable.

However, complex automation workflows involving multiple devices, large amounts of data, or external APIs are generally better suited to Python or dedicated automation platforms.

---

## CCIE EI Learning Objectives

CCIE EI candidates should be comfortable performing the following tasks:

- Configuring and manually executing EEM applets.
- Selecting appropriate event detectors for given requirements.
- Matching syslog messages and CLI commands.
- Configuring scheduled and periodic execution.
- Monitoring interface statistics, tracked objects, and SNMP values.
- Executing operational and configuration commands.
- Accessing CLI output and event-specific variables.
- Extracting information using regular expressions.
- Implementing basic conditional logic, loops, and arithmetic.
- Verifying applet registration and execution.
- Troubleshooting authorization, execution, and event-matching problems.

Proficiency in writing and troubleshooting practical EEM applets is a higher study priority than memorizing every available event detector, action, or built-in variable.

The following pages develop these skills:

- [Basic EEM Applet Configuration](basic-configuration.md)
- [EEM Syslog and CLI Event Detectors](syslog-cli-events.md)
- [EEM Timer Events](timer-events.md)
- [EEM Monitoring Events and Event Correlation](monitoring-events.md)
- [EEM CLI Actions and Command Output](cli-actions.md)
- [EEM Built-In and User-Defined Variables](variables.md)
- [EEM Regular Expressions and String Manipulation](regex.md)
- [EEM Conditional Logic, Loops, and Arithmetic](control-structures.md)
- [EEM Authorization, Execution, and Troubleshooting](authorization-execution.md)

---

## References

- [Cisco IOS XE 17.x: Embedded Event Manager Overview](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_eem-overview.html)
- [Cisco IOS XE 17.x: Writing Embedded Event Manager Policies Using the Cisco IOS CLI](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_eem-policy-cli.html)
- [Cisco: Understand Best Practices and Useful Scripts for EEM](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-xe-16/216091-best-practices-and-useful-scripts-for-ee.html)