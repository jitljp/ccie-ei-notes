# Basic EEM Applet Configuration

EEM applets are configured directly in the IOS XE CLI and stored in the device's running configuration.

A basic EEM applet consists of the following components:

- A name identifying the applet.
- An event detector specifying when the applet is triggered.
- One or more actions specifying what the applet does.

---

## Creating an EEM Applet

Create an EEM applet using the following global configuration command:

```text
R1(config)# event manager applet <name>
```

For example:

```text
R1(config)# event manager applet TEST
R1(config-applet)#
```

The command enters **applet configuration mode**, in which event detectors and actions are configured.

If an applet with the specified name already exists, the command enters the configuration mode of the existing applet.

The basic configuration structure is:

```text
event manager applet <name>
 event <event-type> <parameters>
 action <label> <action-type> <parameters>
 action <label> <action-type> <parameters>
```

EEM processes the applet configuration and registers the applet when applet configuration mode is exited.

No separate command is required to globally enable EEM.

---

## Manual Execution

The `event none` command registers an applet for manual execution rather than automatic execution in response to an event.

```text
R1(config)# event manager applet TEST
R1(config-applet)# event none
```

Configure an action that generates a syslog message:

```text
R1(config-applet)# action 0010 syslog msg "Hello from EEM"
R1(config-applet)# end
```

Manually execute the applet using the following privileged EXEC command:

```text
R1# event manager run <applet-name>
```

For example:

```text
R1# event manager run TEST
```

Example syslog message (timestamp omitted):

```text
%HA_EM-6-LOG: TEST: Hello from EEM
```

The applet remains registered after execution and can be manually executed again.

Manual execution is particularly useful for:

- Testing applet logic before configuring an automatic event detector.
- Troubleshooting individual actions.
- Automating tasks that should only be performed when requested by an administrator.

An applet configured with `event none` can also be triggered by another EEM applet using the `action policy` command.

---

## Action Labels and Execution Order

Each EEM action is identified by a **label**.

```text
action <label> <action-type> <parameters>
```

For example:

```text
event manager applet TEST
 event none
 action 0010 syslog msg "Starting"
 action 0020 syslog msg "Processing"
 action 0030 syslog msg "Finished"
```

EEM processes action labels in **alphanumeric (lexicographical) order**, not numerical order or configuration order.

For example, consider the following action labels:

```text
1
2
3
10
11
```

The execution order is:

```text
1
10
11
2
3
```

This behavior can cause unexpected results if action labels are not consistently formatted.

### Recommended Labeling Convention

Use zero-padded labels of equal length, with gaps between consecutive labels:

```text
0010
0020
0030
0040
```

This ensures the intended execution order and allows new actions to be inserted without renumbering existing actions.

For example, an additional action can be inserted between `0020` and `0030`:

```text
event manager applet TEST
 event none
 action 0010 syslog msg "Starting"
 action 0020 syslog msg "Processing"
 action 0025 syslog msg "Additional processing"
 action 0030 syslog msg "Finished"
```

Action labels must be unique within an applet.

Configuring an action using an existing label replaces the action associated with that label.

---

## Generating Syslog Messages

The `action syslog` command generates a syslog message.

```text
R1(config-applet)# action <label> syslog [priority <level>] msg "<message>"
```

For example:

```text
R1(config-applet)# action 0010 syslog msg "EEM applet triggered"
```

By default, EEM-generated syslog messages use severity level 6 (informational).

A different severity level can be specified using the `priority` keyword:

```text
R1(config-applet)# action 0010 syslog priority warnings msg "EEM warning"
```

Example syslog message:

```text
%HA_EM-4-LOG: TEST: EEM warning
```

The standard syslog severity levels are supported:

| Level | Keyword |
|---|---|
| 0 | `emergencies` |
| 1 | `alerts` |
| 2 | `critical` |
| 3 | `errors` |
| 4 | `warnings` |
| 5 | `notifications` |
| 6 | `informational` |
| 7 | `debugging` |

EEM-generated syslog messages are subject to the device's normal logging configuration, including severity filtering and logging destinations.

Syslog actions are useful for reporting events and verifying that specific parts of an applet have executed.

---

## Displaying Text

The `action puts` command displays text.

```text
R1(config-applet)# action <label> puts [nonewline] "<text>"
```

For example:

```text
event manager applet HELLO
 event none
 action 0010 puts "Hello from EEM"
```

When manually executed:

```text
R1# event manager run HELLO
Hello from EEM
R1#
```

By default, `puts` terminates its output with a newline.

The optional `nonewline` keyword suppresses the newline.

### puts vs. syslog

| Action | Purpose |
|---|---|
| `puts` | Display text directly |
| `syslog` | Generate a syslog message |

For manually executed applets, `puts` is useful for displaying information to the administrator.

For automatically triggered applets, `syslog` is generally more useful because messages can be stored in the logging buffer and sent to external syslog servers.

---

## Introducing CLI Actions

The `action cli command` command allows an EEM applet to execute IOS XE CLI commands.

```text
R1(config-applet)# action <label> cli command "<command>"
```

For example, the following applet creates Loopback100 and assigns it an IPv4 address:

```text
event manager applet CREATE-LOOPBACK
 event none
 action 0010 cli command "enable"
 action 0020 cli command "configure terminal"
 action 0030 cli command "interface Loopback100"
 action 0040 cli command "ip address 100.100.100.100 255.255.255.255"
 action 0050 cli command "end"
 action 0060 syslog msg "Loopback configuration complete"
```

Execute the applet:

```text
R1# event manager run CREATE-LOOPBACK
```

Verify the resulting configuration:

```text
R1# show running-config interface Loopback100
```

Expected configuration:

```text
interface Loopback100
 ip address 100.100.100.100 255.255.255.255
```

EEM executes CLI commands in its own CLI session. Therefore, the applet must navigate through the appropriate CLI modes just as an administrator would.

CLI actions are subject to the device's authorization configuration.

CLI actions, command output, and interactive commands are covered in [EEM CLI Actions and Command Output](cli-actions.md).

---

## Modifying an EEM Applet

To modify an existing applet, enter its applet configuration mode:

```text
R1(config)# event manager applet TEST
```

### Replacing an Action

Configure a new action using the label of an existing action:

```text
R1(config-applet)# action 0020 syslog msg "Updated message"
```

The previous action associated with label `0020` is replaced.

### Removing an Action

Use the `no action` command followed by the action label:

```text
R1(config-applet)# no action 0020
```

The remaining actions retain their existing labels.

### Removing an Applet

Remove an entire EEM applet using the following global configuration command:

```text
R1(config)# no event manager applet TEST
```

This removes the applet configuration and unregisters the associated policy.

---

## Verification

### Viewing Applet Configurations

Display configured EEM applets:

```text
R1# show running-config | section event manager applet
```

This command is useful for reviewing event detectors, action labels, and action parameters.

### Viewing Registered Policies

Display registered EEM policies:

```text
R1# show event manager policy registered
```

This command displays information including:

- Policy type.
- Event detector type.
- Registration time.
- Policy name.

Use this command to verify that an applet has been successfully registered with EEM.

### Viewing Execution History

Display the history of EEM events:

```text
R1# show event manager history events
```

This command provides information about recent EEM policy executions, including their event types and execution status.

A successful execution status does not necessarily mean that every CLI command performed its intended operation.

Always verify the actual results of an applet's actions.

### Viewing Active Policies

Display currently active EEM policies:

```text
R1# show event manager policy active
```

This command is particularly useful for applets that take a long time to execute.

### Viewing Syslog Messages

Display EEM-generated syslog messages stored in the logging buffer:

```text
R1# show logging | include HA_EM
```

To view messages associated with a specific applet:

```text
R1# show logging | include TEST
```

Ensure that buffered logging is enabled and that its configured severity threshold permits the messages being generated.

### Command Summary

| Command | Purpose |
|---|---|
| `event manager run <name>` | Manually execute an applet |
| `show running-config \| section event manager applet` | Display applet configurations |
| `show event manager policy registered` | Display registered policies |
| `show event manager history events` | Display execution history |
| `show event manager policy active` | Display active policies |
| `show logging \| include HA_EM` | Display EEM-related syslog messages |

---

## Practice Exercises

### Exercise 1: Manually Triggered Applet

Configure an EEM applet named `MANUAL-TEST` that meets the following requirements:

1. The applet is triggered manually.
2. It displays the message `Starting EEM applet`.
3. It generates a syslog message with severity level 4 and the message `Manual test performed`.
4. It displays the message `Finished EEM applet`.

Manually execute the applet and verify:

- The applet is registered.
- The messages are generated in the correct order.
- The syslog message appears in the logging buffer.
- The execution appears in the EEM event history.

### Exercise 2: Action Ordering and Modification

Configure the following EEM applet:

```text
event manager applet ORDER-TEST
 event none
 action 1 puts "First"
 action 2 puts "Second"
 action 3 puts "Third"
 action 10 puts "Fourth"
```

Perform the following tasks:

1. Predict the order in which the messages will be displayed.
2. Manually execute the applet and verify your prediction.
3. Modify the applet to use consistently formatted, zero-padded action labels.
4. Ensure that the messages are displayed in the intended order.
5. Insert an additional action between the second and third actions that displays `Additional message`.
6. Execute the applet again and verify the results.
7. Remove the applet.

### Exercise 3: Automated Interface Configuration

Configure an EEM applet named `CONFIGURE-LOOPBACK` that meets the following requirements:

1. The applet is triggered manually.
2. It creates interface Loopback200.
3. It assigns the IPv4 address 200.200.200.200/32 to the interface.
4. It configures the interface description `Configured by EEM`.
5. It generates an informational syslog message indicating that the configuration is complete.

Manually execute the applet and verify the interface configuration, syslog message, and EEM execution history.

---

## References

- [Cisco IOS XE 17.x: Writing Embedded Event Manager Policies Using the Cisco IOS CLI](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_eem-policy-cli.html)
- [Cisco: Embedded Event Manager Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-book.html)
- [Cisco: Understand Best Practices and Useful Scripts for EEM](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-xe-16/216091-best-practices-and-useful-scripts-for-ee.html)
- [Cisco: Troubleshoot and Test EEM Scripts](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-xe-16/217013-troubleshoot-and-test-eem-scripts.html)