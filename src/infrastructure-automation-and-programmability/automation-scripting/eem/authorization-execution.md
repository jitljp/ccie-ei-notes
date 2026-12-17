# EEM Authorization, Execution, and Troubleshooting

EEM applets can fail for several reasons, including authorization failures, execution time limits, incorrect event patterns, and errors in applet actions.

This page covers the most important configuration and troubleshooting considerations.

---

## AAA Command Authorization

EEM executes CLI commands in its own CLI session.

If AAA command authorization is configured on the device, commands executed by EEM are also subject to authorization by default.

However, EEM does not associate a username with its CLI sessions by default. This can cause command authorization failures.

There are two common solutions:

- Associate an authorized username with EEM CLI sessions.
- Configure the EEM applet to bypass authorization.

### Associating a Username with EEM

Configure a username for EEM CLI sessions using the following global configuration command:

```text
R1(config)# event manager session cli username <username>
```

For example:

```text
R1(config)# event manager session cli username EEM-USER
```

The specified username must be authorized to execute the CLI commands required by the EEM policies.

When EEM executes CLI commands, the username is used for command authorization.

Verify the configured username:

```text
R1# show event manager session cli username
```

This approach allows EEM to operate within the existing AAA authorization framework.

### Bypassing Authorization

Alternatively, an individual EEM applet can be configured to bypass AAA command authorization using the `authorization bypass` keywords.

```text
R1(config)# event manager applet <name> authorization bypass
```

For example:

```text
event manager applet CONFIG-BACKUP authorization bypass
 event none
 action 0010 cli command "enable"
 action 0020 cli command "write memory"
 action 0030 syslog msg "Configuration saved"
```

CLI commands executed by this applet bypass AAA command authorization.

This is particularly useful when an applet must operate even if the AAA server is unreachable.

The `authorization bypass` option applies to the specified applet. It does not globally disable AAA authorization.

Use this option only when bypassing authorization is permitted by the requirements.

### Authorization Method Summary

| Method | Behavior |
|---|---|
| Default | EEM uses configured AAA command authorization without an explicitly assigned username |
| `event manager session cli username` | Associates a username with EEM CLI sessions for authorization |
| `authorization bypass` | Bypasses AAA command authorization for the specified applet |

---

## Maximum Execution Time

EEM applets are intended to be relatively short-lived operations.

By default, an EEM applet has a maximum execution time of **20 seconds**.

If the applet exceeds its maximum execution time, EEM terminates its execution. Remaining actions are not performed.

The `maxrun` parameter modifies the maximum permitted runtime.

It is configured as part of the event detector configuration.

For example:

```text
event manager applet LONG-TASK
 event none maxrun 60
 action 0010 syslog msg "Task started"
 action 0020 wait 30
 action 0030 syslog msg "Task finished"
```

The `maxrun 60` parameter allows the applet to execute for up to 60 seconds.

The `action wait` command pauses applet execution for the specified number of seconds:

```text
R1(config-applet)# action <label> wait <seconds>
```

Time spent waiting counts toward the maximum runtime.

If `maxrun 60` were omitted from the example, the applet would exceed the default 20-second execution limit while waiting.

Common reasons to increase the maximum runtime include:

- Executing commands that take a long time to complete.
- Waiting between operations.
- Collecting large amounts of diagnostic information.
- Executing loops containing numerous CLI actions.

Increasing `maxrun` does not solve underlying problems such as incorrect interactive prompt handling or infinite loops.

---

## Event Frequency and Rate Limiting

An applet can consume excessive device resources if it is triggered too frequently.

Some event detectors support the `ratelimit` parameter to limit the frequency of event publications.

For example:

```text
event manager applet OSPF-MONITOR
 event syslog pattern "%OSPF-5-ADJCHG:" ratelimit 60 maxrun 30
 action 0010 syslog msg "OSPF adjacency change detected"
```

In this example:

- `ratelimit 60` limits event publication to once every 60 seconds.
- `maxrun 30` permits each execution to run for up to 30 seconds.

These parameters serve different purposes.

| Parameter | Purpose |
|---|---|
| `ratelimit` | Limits how frequently events are published |
| `maxrun` | Limits how long an applet can execute |
| `occurs` | Specifies the required number of event occurrences |
| `period` | Specifies the time window for the required occurrences |

Parameter availability and behavior depend on the event detector.

Also avoid configuring applets whose actions generate events that match their own event detectors.

---

## Verification Commands

The following commands are particularly useful for verifying EEM operation:

| Command | Purpose |
|---|---|
| `show event manager policy registered` | Display registered policies |
| `show event manager policy active` | Display currently executing policies |
| `show event manager policy pending` | Display policies waiting to execute |
| `show event manager history events` | Display recent event and execution history |
| `show event manager statistics server` | Display EEM statistics, including event counts and timer information |
| `show event manager detector <type> detailed` | Display event detector information and built-in variables |
| `show event manager environment all` | Display EEM environment variables |

Also review the applet configuration:

```text
R1# show running-config | section event manager
```

Review EEM-related syslog messages:

```text
R1# show logging | include HA_EM
```

### EEM Statistics

The following command is useful for identifying excessive event generation, dropped events, and timer activity:

```text
R1# show event manager statistics server
```

It can also help verify timer-based applets when individual executions are not visible in the event history.

---

## Debugging EEM

### Debugging CLI Actions

The following command is particularly useful when troubleshooting applets that execute CLI commands:

```text
R1# debug event manager action cli
```

It displays information about the interaction between EEM and its CLI session.

Example output (simplified):

```text
DEBUG(cli_lib) : IN  : R1>enable
DEBUG(cli_lib) : OUT : R1#
DEBUG(cli_lib) : IN  : R1#show clock
DEBUG(cli_lib) : OUT : 12:00:00 UTC Thu Dec 17 2026
DEBUG(cli_lib) : OUT : R1#
```

The `IN` messages indicate input sent to the CLI session, and the `OUT` messages indicate output received from it.

Use this debug to identify:

- Incorrect CLI commands.
- Incorrect CLI modes.
- Authorization failures.
- Unexpected CLI prompts.
- Commands waiting for additional input.

### Debugging Event Detectors

Debugging can also be enabled for specific event detectors.

For example:

```text
R1# debug event manager detector syslog
R1# debug event manager detector cli
```

Use context-sensitive help to identify the available options:

```text
R1# debug event manager detector ?
```

To enable all EEM debugging:

```text
R1# debug event manager all
```

This can generate considerable output. Prefer more specific debugging commands when possible.

Disable debugging when finished:

```text
R1# undebug all
```

---

## Troubleshooting Workflow

When an EEM applet does not behave as expected, identify whether the problem is related to event detection or action execution.

### Step 1: Verify Registration

```text
R1# show event manager policy registered
```

If the applet is not registered, verify its event configuration and ensure that applet configuration mode has been exited.

### Step 2: Verify Event Detection

```text
R1# show event manager history events
R1# show event manager statistics server
```

If the applet is not being triggered, verify:

- The event detector configuration.
- Regular expression matching.
- Occurrence counts and time windows.
- Rate-limiting parameters.
- Multiple-event correlation requirements.

Remember that the CLI parser can append trailing whitespace to CLI commands.

### Step 3: Test Actions Independently

If necessary, create a temporary copy of the applet using `event none` so that its actions can be tested manually.

```text
R1# event manager run <applet-name>
```

When using this technique, remember that event-specific variables associated with the original event detector will not be available. Substitute test values as necessary.

Add temporary `puts` or `syslog` actions to inspect variable values and execution progress.

### Step 4: Verify CLI Execution

```text
R1# debug event manager action cli
```

Verify the CLI commands, authorization, CLI modes, command output, and interactive prompts.

### Step 5: Verify the Actual Results

A successfully triggered applet does not necessarily perform every intended operation successfully.

For example, an invalid CLI command might return an error without preventing subsequent actions from executing.

Always verify the actual configuration changes, generated files, syslog messages, and other expected results.

---

## Common Problems

| Problem | Possible Cause |
|---|---|
| Applet is configured but not registered | Missing or invalid event configuration |
| Applet is registered but never executes | Event detector conditions are not satisfied |
| Actions execute in the wrong order | Inconsistent action labels |
| CLI commands fail authorization | Missing authorized username or authorization bypass |
| Applet terminates after approximately 20 seconds | Default maximum runtime exceeded |
| Applet becomes stuck during CLI execution | Pagination or an unhandled interactive prompt |
| CLI command output is unavailable | `$_cli_result` was overwritten |
| Variable cannot be resolved | Variable is undefined or unavailable for the event type |
| CLI command is unexpectedly blocked | Incorrect `sync`, `skip`, or `_exit_status` configuration |
| Applet executes excessively | Broad event pattern, recursive triggering, or insufficient rate limiting |

---

## Practice Exercises

### Exercise 1: Maximum Runtime

Configure the following EEM applet:

```text
event manager applet TIMEOUT-TEST
 event none
 action 0010 syslog msg "Task started"
 action 0020 wait 25
 action 0030 syslog msg "Task finished"
```

Perform the following tasks:

1. Manually execute the applet.
2. Verify which syslog messages are generated.
3. Identify why the applet does not finish.
4. Modify the applet to permit a maximum runtime of 40 seconds.
5. Execute the applet again and verify that both syslog messages are generated.

### Exercise 2: Troubleshooting CLI Actions

Configure the following EEM applet:

```text
event manager applet TROUBLESHOOT
 event none
 action 0010 cli command "enable"
 action 0020 cli command "terminal length 0"
 action 0030 cli command "show ip interface brief"
 action 0040 cli command "show clock"
 action 0050 puts "$_cli_result"
 action 0060 cli command "interface Loopback100"
 action 0070 cli command "description Configured by EEM"
 action 0080 syslog msg "Configuration complete"
```

The intended behavior is to display the interface summary and configure the description of Loopback100.

Perform the following tasks:

1. Execute the applet.
2. Identify why the interface summary is not displayed.
3. Identify why the interface description is not configured.
4. Use EEM debugging commands to investigate the problems.
5. Correct the applet and verify the intended behavior.

Do not remove the `show clock` action.

---

## References

- [Cisco: Understand Best Practices and Useful Scripts for EEM](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-xe-16/216091-best-practices-and-useful-scripts-for-ee.html)
- [Cisco: Troubleshoot and Test EEM Scripts](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-xe-16/217013-troubleshoot-and-test-eem-scripts.html)
- [Cisco EEM Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-book.html)
- [Cisco EEM Best Practices](https://community.cisco.com/t5/networking-knowledge-base/cisco-eem-best-practices/ta-p/3127596)