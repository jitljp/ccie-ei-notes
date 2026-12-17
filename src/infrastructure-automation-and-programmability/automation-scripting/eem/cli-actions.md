# EEM CLI Actions and Command Output

EEM applets can execute IOS XE CLI commands using the `action cli` command.

This allows EEM to perform many of the same operations that an administrator can perform manually, including:

- Executing show commands.
- Collecting diagnostic information.
- Modifying device configurations.
- Saving configurations.
- Executing commands that require confirmation.

---

## Executing CLI Commands

Configure a CLI action using the following syntax:

```text
R1(config-applet)# action <label> cli command "<command>"
```

For example:

```text
R1(config-applet)# action 0010 cli command "show ip interface brief"
```

EEM opens its own CLI session using a VTY line to execute CLI commands.

This session is separate from the CLI session of the administrator who configured or manually triggered the applet.

Therefore:

- The applet does not inherit the administrator's current CLI mode.
- The applet must enter the appropriate CLI mode before executing commands.
- Terminal settings configured by the administrator do not necessarily apply to the applet's session.

The CLI session is maintained between CLI actions within the same applet execution.

For example:

```text
event manager applet CONFIGURE-INTERFACE
 event none
 action 0010 cli command "enable"
 action 0020 cli command "configure terminal"
 action 0030 cli command "interface Loopback100"
 action 0040 cli command "description Configured by EEM"
 action 0050 cli command "ip address 10.100.100.100 255.255.255.255"
 action 0060 cli command "end"
```

Each CLI action continues from the CLI mode reached by the previous CLI action.

The CLI session is closed when the applet finishes executing.

---

## Initializing the CLI Session

It is common to begin an EEM applet with the following two actions:

```text
action 0010 cli command "enable"
action 0020 cli command "terminal length 0"
```

### Entering Privileged EXEC Mode

The `enable` command enters privileged EXEC mode:

```text
action 0010 cli command "enable"
```

This allows the applet to execute privileged EXEC commands and enter global configuration mode, assuming the session has sufficient privileges.

CLI actions are subject to AAA authorization. Executing `enable` does not bypass authorization requirements.

Authorization is covered in [EEM Authorization, Execution, and Troubleshooting](authorization-execution.md).

### Disabling Pagination

The `terminal length 0` command disables output pagination:

```text
action 0020 cli command "terminal length 0"
```

Normally, lengthy CLI output can be interrupted by the following prompt:

```text
--More--
```

EEM typically waits for the normal CLI prompt to determine that a command has finished executing.

If output is interrupted by a pagination prompt, the applet can become stuck waiting for the command to finish.

Disabling pagination prevents this problem.

It is recommended to include `terminal length 0` in applets that execute show commands with potentially lengthy output.

---

## Accessing CLI Command Output

Executing a CLI command using `action cli` does not automatically display its output to the administrator.

Instead, EEM stores the result of the command in the built-in variable `$_cli_result`.

For example:

```text
event manager applet SHOW-INTERFACES
 event none
 action 0010 cli command "enable"
 action 0020 cli command "terminal length 0"
 action 0030 cli command "show ip interface brief"
 action 0040 puts "$_cli_result"
```

Manually execute the applet:

```text
R1# event manager run SHOW-INTERFACES
```

Example output:

```text
Interface              IP-Address      OK? Method Status                Protocol
Ethernet0/0            unassigned      YES unset  administratively down down
Ethernet0/1            unassigned      YES unset  administratively down down
Loopback100            10.100.100.100  YES manual up                    up
```

The CLI result can also contain additional whitespace, command echoes, or the device prompt, depending on the platform and software version.

### $_cli_result vs. $_cli_msg

These two built-in variables serve different purposes.

| Variable | Contents |
|---|---|
| `$_cli_result` | The result of the most recent CLI action |
| `$_cli_msg` | The parsed CLI command that triggered a CLI event |

For example, if an administrator enters `show ip route` and triggers an applet that executes `show ip interface brief`:

- `$_cli_msg` contains the triggering command (`show ip route`, potentially with trailing whitespace).
- `$_cli_result` contains the result of the command executed by the applet (`show ip interface brief`).

The `$_cli_result` variable can be used regardless of which event detector triggered the applet.

---

## Preserving CLI Command Output

Each CLI action updates `$_cli_result`.

Therefore, the result of a previous CLI action is overwritten when another CLI action is executed.

Consider the following applet:

```text
event manager applet SHOW-TEST
 event none
 action 0010 cli command "enable"
 action 0020 cli command "terminal length 0"
 action 0030 cli command "show ip interface brief"
 action 0040 cli command "show clock"
 action 0050 puts "$_cli_result"
```

This applet displays the output of `show clock`, not the output of `show ip interface brief`.

To preserve the result of a CLI command, use the `action set` command to copy it to a user-defined variable before executing another CLI action.

```text
event manager applet SHOW-TEST
 event none
 action 0010 cli command "enable"
 action 0020 cli command "terminal length 0"
 action 0030 cli command "show ip interface brief"
 action 0040 set interfaces "$_cli_result"
 action 0050 cli command "show clock"
 action 0060 set clock "$_cli_result"
 action 0070 puts "$clock"
 action 0080 puts "$interfaces"
```

The variables `$clock` and `$interfaces` contain the preserved results of their respective commands.

User-defined variables are covered in [EEM Built-In and User-Defined Variables](variables.md).

---

## Filtering CLI Command Output

Standard IOS XE CLI output modifiers can be used within CLI actions.

For example:

```text
action 0010 cli command "show ip interface brief | include Loopback"
```

The `$_cli_result` variable contains the filtered output.

Common output modifiers include:

| Modifier | Purpose |
|---|---|
| `include` | Display lines matching a pattern |
| `exclude` | Display lines not matching a pattern |
| `begin` | Display output starting from the first matching line |
| `section` | Display matching configuration sections |

For example:

```text
event manager applet SHOW-LOOPBACKS
 event none
 action 0010 cli command "enable"
 action 0020 cli command "terminal length 0"
 action 0030 cli command "show ip interface brief | include Loopback"
 action 0040 puts "$_cli_result"
```

Filtering output directly through the CLI can simplify subsequent processing by the applet.

More advanced extraction of information from CLI output is covered in [EEM Regular Expressions and String Manipulation](regex.md).

---

## Handling Interactive CLI Commands

Some IOS XE CLI commands require additional input before they finish executing.

For example:

```text
R1# clear counters Ethernet0/0
Clear "show interface" counters on this interface [confirm]
```

Normally, an EEM CLI action waits until the normal CLI prompt appears before proceeding to the next action.

However, the `clear counters` command does not return to the normal CLI prompt until the confirmation is provided.

Therefore, an applet must explicitly handle the confirmation prompt.

### The pattern Keyword

The optional `pattern` keyword specifies a regular expression that matches an intermediate prompt:

```text
R1(config-applet)# action <label> cli command "<command>" pattern "<regex>"
```

Instead of waiting for the normal CLI prompt, the CLI action waits for output matching the specified regular expression.

Once the pattern is matched, EEM proceeds to the next action.

For example:

```text
event manager applet CLEAR-COUNTERS
 event none
 action 0010 cli command "enable"
 action 0020 cli command "clear counters Ethernet0/0" pattern "confirm"
 action 0030 cli command "y"
 action 0040 syslog msg "Interface counters reset"
```

The sequence of operations is:

1. EEM executes `clear counters Ethernet0/0`.
2. IOS XE displays the confirmation prompt.
3. EEM detects the text `confirm` and proceeds to the next action.
4. EEM sends `y` to the CLI session.
5. IOS XE completes the operation and returns to the normal CLI prompt.
6. EEM proceeds to the syslog action.

```text
+-----------------------------------+
| Execute clear counters command    |
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
| Wait for "confirm" pattern        |
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
| Send confirmation response        |
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
| Wait for normal CLI prompt        |
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+
| Execute next action               |
+-----------------------------------+
```

An empty response can also be used when the prompt accepts Enter as confirmation:

```text
action 0030 cli command ""
```

The required response depends on the specific prompt.

### Multiple Interactive Prompts

Some commands require multiple responses.

For example, manually executing the following command can generate two prompts:

```text
R1# copy running-config startup-config
Destination filename [startup-config]?
```

Additional prompts depend on the command, platform, and configuration.

Each intermediate prompt must be handled before the applet can proceed.

For example, if a command generates two prompts:

```text
action 0010 cli command "<command>" pattern "<first-prompt>"
action 0020 cli command "<first-response>" pattern "<second-prompt>"
action 0030 cli command "<second-response>"
```

The final CLI action waits for the normal CLI prompt.

Before automating an interactive command, execute it manually in a lab to identify its prompts and required responses.

### Incorrect or Missing Patterns

If an interactive command is executed without the required `pattern` parameter, the applet can become stuck waiting for the normal CLI prompt.

Similarly, if the configured regular expression does not match the actual prompt, the applet continues waiting.

Eventually, the applet can be terminated when its maximum runtime (`maxrun`) expires.

The `pattern` keyword should only be used when an intermediate prompt is expected.

---

## Saving CLI Output to a File

IOS XE supports redirecting the output of show commands to files.

This functionality can be used within EEM CLI actions to collect and preserve diagnostic information.

The following IOS XE output modifiers are particularly useful:

| Modifier | Purpose |
|---|---|
| `redirect` | Write output to a file, replacing its existing contents |
| `append` | Add output to the end of a file |
| `tee` | Display output and also write it to a file |

The examples below use `flash:`. Use the appropriate writable filesystem for your platform, such as `bootflash:`.

Display available filesystems:

```text
R1# show file systems
```

### redirect

Redirect command output to a file:

```text
R1# show ip interface brief | redirect flash:interfaces.txt
```

The equivalent EEM action is:

```text
action 0010 cli command "show ip interface brief | redirect flash:interfaces.txt"
```

If the file already exists, its contents are replaced.

This is useful when only the most recent information needs to be preserved.

### append

Append command output to a file:

```text
R1# show ip interface brief | append flash:interfaces.txt
```

The equivalent EEM action is:

```text
action 0010 cli command "show ip interface brief | append flash:interfaces.txt"
```

If the file already exists, its previous contents are preserved.

This is particularly useful for collecting information over time or storing the output of multiple commands in a single file.

### tee

Display command output and simultaneously write it to a file:

```text
R1# show ip interface brief | tee flash:interfaces.txt
```

Within an EEM applet:

```text
action 0010 cli command "show ip interface brief | tee flash:interfaces.txt"
action 0020 puts "$_cli_result"
```

The command output is written to the file and remains available to the applet through `$_cli_result`.

### Viewing the File

Verify that the file exists:

```text
R1# dir flash:
```

Display its contents:

```text
R1# more flash:interfaces.txt
```

---

## Example: Event-Triggered Diagnostic Collection

EEM is particularly useful for collecting diagnostic information when intermittent network problems occur.

The following applet collects information whenever an OSPF adjacency change message is generated:

```text
event manager applet OSPF-DIAGNOSTICS
 event syslog pattern "%OSPF-5-ADJCHG:" ratelimit 60 maxrun 60
 action 0010 cli command "enable"
 action 0020 cli command "terminal length 0"
 action 0030 cli command "show clock | append flash:ospf-events.txt"
 action 0040 cli command "show ip ospf neighbor | append flash:ospf-events.txt"
 action 0050 cli command "show ip route ospf | append flash:ospf-events.txt"
 action 0060 cli command "show ip interface brief | append flash:ospf-events.txt"
 action 0070 syslog msg "OSPF diagnostic collection finished"
```

The applet collects the following information:

- The current date and time.
- OSPF neighbor information.
- OSPF routes.
- Interface addresses and states.

Because `append` is used, information from previous executions is preserved.

The `ratelimit 60` parameter limits the frequency of event publications to protect the device from excessive diagnostic collection.

The `maxrun 60` parameter permits the applet to run for up to 60 seconds per execution.

View the collected information:

```text
R1# more flash:ospf-events.txt
```

When using recurring applets that append information to files, consider the available storage space. The file can continue growing as the applet executes.

---

## CLI Action Troubleshooting

### Debugging CLI Actions

Use the following command to observe EEM CLI session activity:

```text
R1# debug event manager action cli
```

This debugging command can reveal:

- Commands sent by the applet.
- CLI prompts and responses.
- CLI command output.
- Authorization failures.
- Commands waiting for interactive input.

Disable debugging when finished:

```text
R1# undebug all
```

### Common Problems

| Problem | Possible Cause |
|---|---|
| CLI commands fail | Incorrect CLI mode or insufficient privileges |
| Show command output is not displayed | The output is stored in `$_cli_result` |
| Unexpected contents in `$_cli_result` | A subsequent CLI action overwrote the previous result |
| Applet becomes stuck during a show command | Output pagination is enabled |
| Applet becomes stuck during an interactive command | Missing or incorrect prompt pattern |
| Applet cannot open a CLI session | Insufficient available VTY lines |
| Applet terminates before completing its actions | Maximum runtime exceeded |

An applet reaching its final action does not necessarily indicate that every preceding CLI command succeeded.

For example, a CLI command might return an invalid input error, after which the applet proceeds to its next action.

Always verify the actual configuration changes, generated files, and other results of the applet.

Additional troubleshooting techniques are covered in [EEM Authorization, Execution, and Troubleshooting](authorization-execution.md).

---

## Practice Exercises

### Exercise 1: Capturing and Preserving CLI Output

Configure an EEM applet named `DEVICE-SUMMARY` that meets the following requirements:

1. It is triggered manually.
2. It enters privileged EXEC mode.
3. It disables output pagination.
4. It executes `show ip interface brief` and stores the result in a variable named `interfaces`.
5. It executes `show ip route connected` and stores the result in a variable named `routes`.
6. It displays the contents of `$routes`.
7. It displays the contents of `$interfaces`.

The commands must be executed in the specified order, even though their results are displayed in reverse order.

Manually execute the applet and verify its output.

### Exercise 2: Handling Interactive Prompts

Configure an EEM applet named `RESET-COUNTERS` that meets the following requirements:

1. It is triggered manually.
2. It clears the interface counters of Ethernet0/0.
3. It automatically responds to the confirmation prompt.
4. It displays the interface statistics after clearing the counters.
5. It generates an informational syslog message containing `Interface counters reset`.

Use `debug event manager action cli` to observe the interaction between EEM and the CLI.

Adjust the interface name as necessary for your platform.

### Exercise 3: Periodic Diagnostic Collection

Configure an EEM applet named `INTERFACE-HISTORY` that meets the following requirements:

1. It executes every 30 seconds.
2. It disables output pagination.
3. It appends the output of `show clock` to `flash:interface-history.txt`.
4. It appends the output of `show ip interface brief` to the same file.
5. It preserves information collected during previous executions.

Verify that the file contains information from at least three executions.

Remove the applet and delete the diagnostic file when finished.

### Exercise 4: Event-Triggered Configuration Backup

Configure an EEM applet named `CONFIG-BACKUP` that meets the following requirements:

1. It is triggered by a syslog message with the mnemonic `%SYS-5-CONFIG_I`.
2. It saves the output of `show running-config` to `flash:config-backup.txt`.
3. Each execution replaces the previous backup file.
4. It generates an informational syslog message containing `Configuration backup finished`.
5. Its maximum permitted runtime is 60 seconds.

Make a configuration change and return to privileged EXEC mode.

Verify that the backup file is created and contains the updated configuration.

Make another configuration change and verify that the file is replaced rather than appended to.

---

## References

- [Cisco EEM Command Reference: action cli](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-a1.html)
- [Cisco: Understand Best Practices and Useful Scripts for EEM](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-xe-16/216091-best-practices-and-useful-scripts-for-ee.html)
- [Cisco: Troubleshoot and Test EEM Scripts](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-xe-16/217013-troubleshoot-and-test-eem-scripts.html)
- [Cisco IOS XE: Show Command Output Redirection](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/system-management/system-management/m_cf-shw-cmd-out-redirect-0.html)