# EEM Built-In and User-Defined Variables

EEM applets support variables for storing and manipulating information during execution.

Variables can be used to:

- Access information about triggering events.
- Store CLI command output.
- Store intermediate results.
- Supply parameters to CLI commands.
- Define reusable configuration values.
- Control applet execution.

Three categories of variables are particularly relevant to EEM applets:

| Category | Description |
|---|---|
| Built-in variables | Provided by EEM or populated by specific EEM actions |
| Local variables | Defined within an applet and available during its execution |
| Environment variables | Defined in global configuration mode and available to EEM policies |

---

## Defining and Referencing Variables

The `action set` command assigns a value to a variable:

```text
R1(config-applet)# action <label> set <variable-name> <value>
```

For example:

```text
action 0010 set interface Ethernet0/0
action 0020 set threshold 100
action 0030 set message "Interface failure detected"
```

Use double quotation marks around values containing spaces.

To reference the value of a variable, prefix its name with a dollar sign (`$`).

For example:

```text
event manager applet VARIABLE-TEST
 event none
 action 0010 set interface Ethernet0/0
 action 0020 set threshold 100
 action 0030 puts "Interface: $interface"
 action 0040 puts "Threshold: $threshold"
```

Output:

```text
R1# event manager run VARIABLE-TEST
Interface: Ethernet0/0
Threshold: 100
```

The process of replacing a variable reference with its value is called **variable substitution**.

Notice the difference between assigning and referencing a variable:

| Operation | Syntax |
|---|---|
| Assign a value | `action 0010 set interface Ethernet0/0` |
| Reference its value | `action 0020 puts "$interface"` |

When assigning a value using `action set`, specify the variable name without the dollar sign.

---

## Local Variables

Variables created using `action set` are local to the current applet execution.

For example:

```text
event manager applet LOCAL-TEST
 event none
 action 0010 set status down
 action 0020 puts "$status"
 action 0030 set status up
 action 0040 puts "$status"
```

Output:

```text
R1# event manager run LOCAL-TEST
down
up
```

Assigning a new value to an existing variable replaces its previous value.

Local variables do not retain their values between applet executions and are not directly accessible by other applets.

### Copying Variables

The value of one variable can be assigned to another variable:

```text
action 0010 set original 100
action 0020 set copied "$original"
action 0030 set original 200
action 0040 puts "Original: $original"
action 0050 puts "Copied: $copied"
```

Output:

```text
Original: 200
Copied: 100
```

The `copied` variable retains the value assigned to it, even after the `original` variable is modified.

As discussed in [EEM CLI Actions and Command Output](cli-actions.md), this technique is useful for preserving the contents of `$_cli_result` before another CLI action overwrites it.

### Variables in CLI Commands

Variable substitution can be used within CLI actions.

For example:

```text
event manager applet SHOW-INTERFACE
 event none
 action 0010 set interface Ethernet0/0
 action 0020 cli command "enable"
 action 0030 cli command "terminal length 0"
 action 0040 cli command "show interfaces $interface"
 action 0050 puts "$_cli_result"
```

When action `0040` executes, EEM substitutes the value of `$interface` into the command:

```text
show interfaces Ethernet0/0
```

This allows CLI commands to be constructed dynamically using information obtained during applet execution.

---

## Environment Variables

EEM **environment variables** can be defined in global configuration mode.

Unlike local variables, environment variables are part of the device's configuration and can be accessed by multiple EEM policies.

Configure an environment variable:

```text
R1(config)# event manager environment <name> <value>
```

For example:

```text
R1(config)# event manager environment monitored_interface Ethernet0/0
```

An applet can reference the environment variable just like a local variable:

```text
event manager applet SHOW-MONITORED-INTERFACE
 event none
 action 0010 cli command "enable"
 action 0020 cli command "terminal length 0"
 action 0030 cli command "show interfaces $monitored_interface"
 action 0040 puts "$_cli_result"
```

The monitored interface can be changed without modifying the applet:

```text
R1(config)# event manager environment monitored_interface Ethernet0/1
```

Environment variables are useful for separating an applet's logic from its configuration parameters.

For example, multiple applets could share environment variables specifying:

- Interface names.
- IP addresses.
- Threshold values.
- Diagnostic filenames.

### Verifying Environment Variables

Display all configured EEM environment variables:

```text
R1# show event manager environment all
```

Display a specific environment variable:

```text
R1# show event manager environment monitored_interface
```

Environment variables are also visible in the running configuration:

```text
R1# show running-config | include event manager environment
```

### Removing Environment Variables

Remove an environment variable using the following command:

```text
R1(config)# no event manager environment monitored_interface
```

Ensure that no EEM policies require the variable before removing it.

### Modifying Environment Variables During Execution

An applet can assign a new value to an environment variable using `action set`.

However, doing so does not modify the globally configured value.

Consider the following configuration:

```text
event manager environment threshold 100
!
event manager applet ENV-TEST
 event none
 action 0010 puts "Initial threshold: $threshold"
 action 0020 set threshold 200
 action 0030 puts "Modified threshold: $threshold"
```

Output:

```text
R1# event manager run ENV-TEST
Initial threshold: 100
Modified threshold: 200
```

Executing the applet again produces the same output:

```text
R1# event manager run ENV-TEST
Initial threshold: 100
Modified threshold: 200
```

The globally configured value remains `100`.

To persistently modify an environment variable, the global configuration must be updated using `event manager environment`.

Like other IOS XE configuration statements, environment variables must be saved to the startup configuration to survive a device reload.

### Local vs. Environment Variables

| Characteristic | Local Variable | Configured Environment Variable |
|---|---|---|
| Defined using | `action set` | `event manager environment` |
| Defined in | Applet configuration mode | Global configuration mode |
| Available to other applets | No | Yes |
| Retains its configured value between executions | No | Yes |
| Retains its configured value after reload | No | Yes, if saved |

---

## Built-In Variables

EEM provides numerous **built-in variables** that contain information about triggering events, action results, and applet execution.

Cisco-defined variable names begin with an underscore (`_`).

For example:

```text
$_cli_result
$_syslog_msg
$_cli_msg
```

Avoid starting user-defined variable names with an underscore to prevent naming conflicts.

Built-in variables can be divided into three practical categories:

- General event variables.
- Event-specific variables.
- Action-related variables.

---

## General Event Variables

General event variables provide information about the event that triggered an applet.

Common examples include:

| Variable | Contents |
|---|---|
| `$_event_id` | Identifier of the published event |
| `$_event_type` | Numeric event type |
| `$_event_type_string` | Text representation of the event type |
| `$_event_pub_time` | Time at which the event was published |
| `$_event_pub_sec` | Seconds component of the event publication timestamp |
| `$_event_pub_msec` | Milliseconds component of the event publication timestamp |

For example:

```text
event manager applet EVENT-INFO
 event none
 action 0010 puts "Event ID: $_event_id"
 action 0020 puts "Event type: $_event_type_string"
 action 0030 puts "Event time: $_event_pub_time"
```

These variables can be useful when generating diagnostic reports or recording information about applet executions.

---

## Event-Specific Variables

Some built-in variables are only available when an applet is triggered by a particular event detector.

The following are useful examples:

| Event Detector | Variable | Contents |
|---|---|---|
| `syslog` | `$_syslog_msg` | Triggering syslog message |
| `cli` | `$_cli_msg` | Parsed CLI command that triggered the applet |
| `track` | `$_track_number` | Tracked object number |
| `track` | `$_track_state` | Tracked object state (`up` or `down`) |
| `interface` | `$_interface_name` | Monitored interface name |
| `interface` | `$_interface_parameter` | Monitored interface parameter |
| `interface` | `$_interface_value` | Interface parameter value associated with the event |
| `snmp` | `$_snmp_oid_val` | Monitored SNMP object value |

For example:

```text
event manager applet TRACK-MONITOR
 event track 1 state any
 action 0010 syslog msg "Track $_track_number changed to $_track_state"
```

When tracked object 1 changes state, the applet generates a message containing its new state.

Example:

```text
%HA_EM-6-LOG: TRACK-MONITOR: Track 1 changed to down
```

Event-specific variables should only be referenced when they are available in the current applet execution.

For example, changing a syslog-triggered applet to use `event none` for testing means that `$_syslog_msg` is no longer supplied by the syslog event detector.

---

## Discovering Built-In Event Variables

It is not necessary to memorize every built-in variable associated with each event detector.

Use the following privileged EXEC command to display detailed information about an event detector:

```text
R1# show event manager detector <event-type> detailed
```

For example:

```text
R1# show event manager detector syslog detailed
R1# show event manager detector cli detailed
R1# show event manager detector track detailed
R1# show event manager detector interface detailed
R1# show event manager detector snmp detailed
```

The output includes information such as:

- Event detector configuration syntax.
- Supported parameters.
- Tcl event registration syntax.
- Built-in environment variables available to applets.

To display only the section listing built-in applet variables, use an output modifier:

```text
R1# show event manager detector track detailed | begin Applet Built-in
```

Example output (abbreviated):

```text
Applet Built-in Environment Variables:
        $_event_id
        $_event_type
        $_event_type_string
        $_event_pub_time
        $_event_pub_sec
        $_event_pub_msec
        $_event_severity
        $_track_number
        $_track_state
```

The available variables can vary depending on the event detector, platform, and software version.

This command is particularly useful in the CCIE EI lab when determining which variables are available without referring to external documentation.

---

## Action-Related Variables

Some built-in variables are populated when specific EEM actions are executed.

Unlike event-specific variables, these variables provide information about operations performed by the applet rather than the triggering event.

Common examples include:

| Variable | Associated Action | Contents |
|---|---|---|
| `$_cli_result` | `action cli` | Most recent CLI action result |
| `$_regexp_result` | `action regexp` | Whether the regular expression matched (1 or 0) |
| `$_string_result` | `action string` | Result of a string operation |
| `$_result` | Arithmetic actions | Result of an arithmetic operation |
| `$_info_routername` | `action info type routername` | Device hostname |
| `$_info_snmp_value` | `action info type snmp` | Retrieved SNMP object value |

These variables should be accessed after the corresponding action has populated them.

For example:

```text
event manager applet HOSTNAME-TEST
 event none
 action 0010 info type routername
 action 0020 puts "Hostname: $_info_routername"
```

Output:

```text
R1# event manager run HOSTNAME-TEST
Hostname: R1
```

The `action info type routername` command retrieves the device's hostname without requiring a CLI action or regular expression.

### Retrieving SNMP Object Values

The `action info type snmp` command allows an applet to retrieve a local SNMP object value.

```text
R1(config-applet)# action <label> info type snmp oid <oid> get-type {exact | next}
```

The `get-type exact` option retrieves the specified OID.

The `get-type next` option retrieves the next OID in the MIB's lexicographical order.

For example, the following applet retrieves the administrative status of the interface with an ifIndex of 7:

```text
event manager applet SNMP-TEST
 event none
 action 0010 info type snmp oid 1.3.6.1.2.1.2.2.1.7.7 get-type exact
 action 0020 puts "Administrative status: $_info_snmp_value"
```

The possible ifAdminStatus values include:

| Value | Meaning |
|---|---|
| 1 | Up |
| 2 | Down |
| 3 | Testing |

Unlike the SNMP event detector, this action retrieves an SNMP object value during applet execution rather than monitoring it as a triggering condition.

Verify that the specified OID exists on the device before executing the applet.

### Preserving Action Results

Action-related variables can be overwritten by subsequent actions that use the same result variable.

For example, each CLI action updates `$_cli_result`, and each regular expression action updates `$_regexp_result`.

Copy important results to local variables before executing another action that would overwrite them.

Regular expression and string operations are covered in [EEM Regular Expressions and String Manipulation](regex.md).

Arithmetic operations are covered in [EEM Conditional Logic, Loops, and Arithmetic](control-structures.md).

---

## The _exit_status Variable

As discussed in [EEM Syslog and CLI Event Detectors](syslog-cli-events.md), `_exit_status` controls whether the original CLI command is executed following a synchronous CLI event.

| Value | Behavior |
|---|---|
| `0` | Skip the original CLI command (default) |
| `1` | Execute the original CLI command |

Unlike most built-in event variables, `_exit_status` is intended to be modified by the applet.

For example:

```text
event manager applet CLI-MONITOR
 event cli pattern "^show ip interface brief *$" sync yes
 action 0010 puts "Command: <$_cli_msg>"
 action 0020 set _exit_status 1
```

The applet displays the triggering CLI command and then permits it to execute.

The `_exit_status` variable does not indicate whether individual CLI actions within the applet succeeded or failed.

---

## Undefined Variables

Referencing a variable that has not been defined or populated can cause an applet execution error.

For example:

```text
event manager applet VARIABLE-ERROR
 event none
 action 0010 puts "$interface"
```

If no local or environment variable named `interface` exists, the applet cannot resolve the variable reference.

Common causes of undefined-variable errors include:

- Referencing a local variable before assigning a value to it.
- Misspelling a variable name.
- Referencing an environment variable that has not been configured.
- Referencing an event-specific variable associated with a different event detector.
- Referencing an action-related variable before executing the corresponding action.

When troubleshooting, verify the configured variables, event detector, and action execution order.

---

## Practice Exercises

### Exercise 1: Environment Variables and CLI Actions

Configure an EEM environment variable named `target_interface` with the value `Ethernet0/0`.

Configure an EEM applet named `INTERFACE-INFO` that meets the following requirements:

1. It is triggered manually.
2. It executes `show interfaces` for the interface specified by `$target_interface`.
3. It displays the command output.

Execute the applet and verify its output.

Change the environment variable to `Ethernet0/1` without modifying the applet.

Execute the applet again and verify that it displays information about the new interface.

### Exercise 2: Variable Scope

Configure an EEM environment variable named `threshold` with the value `50`.

Configure an EEM applet named `SCOPE-TEST` that performs the following operations:

1. Displays the initial value of `$threshold`.
2. Sets the value of `threshold` to `100`.
3. Displays the modified value.

Manually execute the applet twice.

Verify the globally configured value using `show event manager environment`.

Explain why each execution produces the same output.

### Exercise 3: Event-Specific Variables

Configure an object tracking instance that tracks the line protocol state of an interface.

Configure an EEM applet named `TRACK-STATUS` that meets the following requirements:

1. It is triggered whenever the tracked object changes state.
2. It generates a syslog message containing the tracked object number and its new state.
3. It uses built-in variables rather than hardcoding these values into the syslog message.

Use `show event manager detector track detailed` to identify the required built-in variables.

Change the interface state and verify the generated syslog messages.

### Exercise 4: Retrieving System Information

Configure an EEM applet named `SYSTEM-INFO` that meets the following requirements:

1. It is triggered manually.
2. It retrieves the device hostname using `action info`.
3. It retrieves the ifAdminStatus value of a selected interface using `action info`.
4. It displays both values.

Do not use CLI actions to retrieve the hostname or the interface status.

Use `show snmp mib ifmib ifindex` to identify the interface's ifIndex value.

Execute the applet with the interface administratively up and again with the interface administratively down.

Verify the results.

---

## References

- [Cisco IOS XE 17.x: Embedded Event Manager Overview](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_eem-overview.html)
- [Cisco IOS XE 17.x: Writing Embedded Event Manager Policies Using the Cisco IOS CLI](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_eem-policy-cli.html)
- [Cisco EEM Command Reference: A through action snmp Commands](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-a1.html)
- [Cisco EEM Command Reference: S through Z Commands](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-s1.html)
- [Cisco Community: Cisco EEM Best Practices](https://community.cisco.com/t5/networking-knowledge-base/cisco-eem-best-practices/ta-p/3127596)