# 4.3.c Logging

**Logging** provides visibility into the operation of network devices by recording and reporting events, errors, administrative activity, and other information.

Logging is an important component of network management and is used for:

- Troubleshooting network connectivity problems.
- Monitoring routing protocol and neighbor state changes.
- Identifying hardware and software failures.
- Detecting security-related events.
- Auditing configuration changes.
- Correlating events across multiple network devices.
- Performing root cause analysis.

Cisco IOS XE supports several mechanisms for generating, storing, displaying, and transmitting logging information.

## Logging Architecture

IOS XE generates messages in response to events that occur within the device.

For example, an interface transitioning to the down state might generate the following message:

```text
%LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
```

The logging process distributes messages to configured logging destinations.

Different logging destinations can have different severity thresholds and filtering criteria.

```text
                Device Events
                     |
              Logging Process
                     |
        +------------+------------+
        |            |            |
     Console      Logging       Remote
     Monitor       Buffer       Syslog
        |            |            |
    Live Output   Local RAM    Syslog Server
```

A single message can be delivered to multiple logging destinations.

For example, an OSPF adjacency change can simultaneously be:

- Displayed on the console.
- Displayed in an active SSH session.
- Stored in the local logging buffer.
- Sent to a remote syslog server.

## 4.3.c (i) Local Logging, Syslog, Debugs, Conditional Debugs

### Logging Destinations

IOS XE supports several logging destinations.

| Destination | Description |
|---|---|
| Console | Displays messages on the console terminal |
| Monitor | Displays messages in terminal sessions that have enabled terminal monitoring |
| Buffered | Stores messages in a buffer in RAM |
| Persistent | Stores messages in nonvolatile storage |
| Remote syslog | Sends messages to external syslog servers |
| History | Maintains a history of syslog messages for SNMP-related functionality |

Each destination serves a different purpose.

#### Console Logging

Console logging displays messages on the device's console terminal as they occur.

Console logging is useful when directly accessing a device, particularly during initial configuration and troubleshooting.

However, excessive console logging can negatively affect device performance and interfere with interactive CLI usage.

#### Monitor Logging

Monitor logging allows administrators to receive logging messages within terminal sessions, such as SSH and Telnet sessions.

Two configuration components are involved:

- The device's monitor logging configuration.
- The terminal monitoring state of the individual session.

The following command enables the display of logging messages in the current terminal session:

```text
R1# terminal monitor
```

The following command disables it:

```text
R1# terminal no monitor
```

Enabling terminal monitoring does not enable any debug commands.

#### Buffered Logging

Buffered logging stores messages in a circular buffer in RAM.

The contents of the logging buffer can be displayed using the following command:

```text
R1# show logging
```

When the buffer becomes full, older messages are overwritten by newer messages.

Because the buffer is stored in volatile memory, its contents are lost when the device reloads.

The buffer size and severity threshold can be configured independently of other logging destinations.

#### Persistent Logging

Persistent logging allows logging messages to be stored in nonvolatile storage, such as flash memory.

Unlike buffered logging, persistent logging allows messages to survive a device reload.

Persistent logging is particularly useful when investigating unexpected reloads, crashes, and other events that might cause the contents of the RAM-based logging buffer to be lost.

#### Remote Syslog

Remote syslog allows a device to send logging messages to an external syslog server.

A centralized syslog server can collect messages from multiple network devices.

```text
      R1 ---------+
                  |
      R2 ---------+-------- Syslog Server
                  |
     SW1 ---------+
                  |
     SW2 ---------+
```

Centralized logging provides several advantages:

- Logs remain available if the originating device becomes inaccessible.
- Logs can be retained for extended periods.
- Events from multiple devices can be correlated.
- Automated monitoring and alerting can be implemented.
- Administrators do not need to access individual devices to review their logs.

Traditional syslog uses UDP destination port 514.

TCP-based syslog is also supported on IOS XE, providing more reliable transport than UDP-based syslog.

UDP-based syslog does not provide acknowledgment or retransmission of individual messages.

### Syslog Message Format

IOS XE system logging messages use a structured message format.

The basic format is:

```text
%FACILITY-SEVERITY-MNEMONIC: Message text
```

For example:

```text
%OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet1 from FULL to DOWN, Neighbor Down: Interface down or detached
```

| Component | Example | Description |
|---|---|---|
| Facility | `OSPF` | Subsystem that generated the message |
| Severity | `5` | Severity level of the message |
| Mnemonic | `ADJCHG` | Identifier for the specific message type |
| Message text | `Process 1, Nbr...` | Information describing the event |

Additional information can be included, such as:

- Sequence numbers.
- Timestamps.
- Origin identifiers.

The facility in an IOS XE message identifier, such as `OSPF` or `LINK`, should not be confused with the standard syslog facility value used in messages transmitted to a remote syslog server.

### Syslog Severity Levels

Syslog defines eight severity levels.

| Level | IOS XE Keyword | Description |
|---|---|---|
| 0 | `emergencies` | System is unusable |
| 1 | `alerts` | Immediate action is required |
| 2 | `critical` | Critical conditions |
| 3 | `errors` | Error conditions |
| 4 | `warnings` | Warning conditions |
| 5 | `notifications` | Normal but significant conditions |
| 6 | `informational` | Informational messages |
| 7 | `debugging` | Debugging messages |

Lower numerical values represent greater severity.

A configured logging severity threshold permits messages with the specified severity level and all more severe levels (lower numerical values).

For example, configuring a severity threshold of 4 permits messages with severity levels 0 through 4.

```text
Severity threshold: warnings (4)

0  Emergencies     Included
1  Alerts          Included
2  Critical        Included
3  Errors          Included
4  Warnings        Included
5  Notifications   Excluded
6  Informational   Excluded
7  Debugging       Excluded
```

A severity threshold of 0 permits only emergency messages.

A severity threshold of 7 permits messages of all eight severity levels.

Configuring a severity threshold of 7 does not cause the device to generate additional debug output. Debug commands must be enabled separately.

### Logging Configuration

IOS XE provides independent configuration of logging destinations.

Common logging configuration commands include:

| Command | Purpose |
|---|---|
| `logging on` | Enables the logging process |
| `logging console` | Configures console logging |
| `logging monitor` | Configures monitor logging |
| `logging buffered` | Configures buffered logging |
| `logging persistent` | Configures persistent logging |
| `logging host` | Specifies a remote syslog server |
| `logging trap` | Configures the severity threshold for remote syslog |
| `logging source-interface` | Specifies the source interface for remote syslog messages |
| `logging facility` | Specifies the standard syslog facility used for remote syslog messages |
| `logging origin-id` | Configures an identifier included in remote syslog messages |
| `logging discriminator` | Defines criteria for filtering logging messages |
| `logging synchronous` | Synchronizes unsolicited messages with interactive CLI output |
| `service sequence-numbers` | Enables sequence numbers for logging messages |

The following example configures several logging destinations with different severity thresholds:

```text
R1(config)# no logging console
R1(config)# logging monitor debugging
R1(config)# logging buffered 65536 debugging
R1(config)# logging host 192.168.1.100
R1(config)# logging trap informational
R1(config)# logging source-interface Loopback0
```

In this example:

- Console logging is disabled.
- Monitor logging permits messages of all severity levels.
- A 65,536-byte logging buffer permits messages of all severity levels.
- Remote syslog messages are sent to `192.168.1.100`.
- Remote syslog permits severity levels 0 through 6.
- Remote syslog messages use the IP address of Loopback0 as their source address.

Debugging messages can be displayed in terminal monitoring sessions and stored in the local logging buffer without being sent to the remote syslog server.

### Logging Discriminators

A **logging discriminator** provides more granular control over logging messages than a severity threshold alone.

Logging discriminators can filter messages based on characteristics such as:

- Facility.
- Severity.
- Mnemonic.
- Message text.

Logging discriminators can also implement message rate limiting.

For example, a logging discriminator can be used to suppress a particular frequently generated message without suppressing other messages of the same severity.

Discriminators can be associated with supported logging destinations, allowing different filtering policies to be applied to different destinations.

### Debugging

System logging provides information about events that the device automatically reports.

**Debugging** provides more detailed information about internal device operations.

Debug commands can provide visibility into:

- Routing protocol packet exchanges.
- Neighbor establishment and state transitions.
- Routing protocol decision-making processes.
- Packet processing.
- Authentication exchanges.
- Tunnel establishment.
- Network service operation.

For example:

```text
R1# debug ip ospf adj
```

This command enables debugging of OSPF adjacency-related operations.

Unlike ordinary system messages, most debug output is generated only when the corresponding debug function is enabled.

Debug commands operate independently of the logging destination configuration.

Enabling a debug command does not guarantee that its output will be visible in the current terminal session. The appropriate logging destination and terminal monitoring settings must also permit the output.

Active debug functions can be displayed using:

```text
R1# show debugging
```

All active debug functions can be disabled using:

```text
R1# undebug all
```

### Conditional Debugging

Debug commands can generate large quantities of output, particularly on devices with many interfaces, neighbors, or active sessions.

**Conditional debugging** restricts supported debug functions to specified conditions.

Depending on the platform and debug function, conditions can include:

- Interface.
- IP address.
- MAC address.
- Username.
- Session identifier.

For example:

```text
R1# debug condition interface GigabitEthernet1
```

This command establishes an interface-based debugging condition.

Debug functions that support the condition restrict their output accordingly.

A debugging condition does not, by itself, enable a debug function.

Not all debug commands support conditional debugging.

Configured debugging conditions can be displayed using:

```text
R1# show debug condition
```

After troubleshooting, both the active debug functions and the configured debugging conditions should be removed.

Disable the debug functions before removing their conditions to avoid temporarily enabling unrestricted debugging.

### Debugging Considerations

Debugging can consume significant device resources.

The impact depends on several factors:

- The enabled debug functions.
- The frequency of the events being debugged.
- The amount of generated output.
- The configured logging destinations.
- The device's available processing resources.

Excessive debugging can increase CPU utilization and negatively affect network operation.

Recommended debugging practices include:

- Enabling only the debug functions required for troubleshooting.
- Using conditional debugging or command-specific filters where supported.
- Avoiding unrestricted `debug all`.
- Avoiding excessive console output.
- Monitoring device resource utilization.
- Disabling debugging immediately after collecting the required information.

Debug output can also contain sensitive information, such as authentication details and packet contents.

## 4.3.c (ii) Configuration Change Notification and Logging

Ordinary system logging can indicate that a configuration change occurred.

For example:

```text
%SYS-5-CONFIG_I: Configured from console by admin on vty0 (192.168.1.100)
```

However, this message does not identify the individual configuration commands that were entered.

The **Configuration Change Notification and Logging** feature provides more detailed information about configuration activity.

It allows administrators to record information such as:

- Configuration commands entered.
- Users responsible for configuration changes.
- Sessions associated with configuration changes.
- The time at which configuration changes occurred.

Configuration change logging is configured within the `archive` configuration hierarchy.

For example:

```text
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# logging enable
R1(config-archive-log-cfg)# logging size 500
R1(config-archive-log-cfg)# hidekeys
R1(config-archive-log-cfg)# notify syslog
```

In this example:

- Configuration change logging is enabled.
- The configuration log can store up to 500 entries.
- Supported sensitive configuration information is hidden from log entries.
- Configuration change notifications are sent to the system logging process.

Because notifications are sent to the system logging process, they can be distributed to configured logging destinations, including remote syslog servers.

Configuration log entries can be displayed using:

```text
R1# show archive log config all
```

### Configuration Change Logging vs. Configuration Archiving

Although both features are configured within the `archive` configuration hierarchy, they serve different purposes.

| Feature | Purpose |
|---|---|
| Configuration change logging | Records individual configuration commands and associated information |
| Configuration archiving | Stores snapshots of the device configuration |

Configuration change logging is primarily used for auditing and troubleshooting.

Configuration archiving is primarily used for configuration backup, comparison, and rollback.

Enabling configuration change logging does not automatically configure periodic configuration backups.

### Configuration Change Logging vs. AAA Accounting

Configuration change logging and AAA command accounting are complementary mechanisms.

| Feature | Configuration Change Logging | AAA Command Accounting |
|---|---|---|
| Primary purpose | Record configuration changes | Record command execution |
| Configuration hierarchy | `archive log config` | `aaa accounting commands` |
| Local records | Supported | Depends on accounting method |
| Remote records | Syslog notifications | Typically TACACS+ |
| EXEC commands | Not generally recorded | Can be recorded |
| Configuration commands | Recorded | Can be recorded |

Configuration change logging is not a complete replacement for AAA accounting.

For example, an administrator executing a `show` command does not modify the device configuration and therefore does not generate a configuration change log entry.

AAA command accounting can record such activity, depending on its configuration.

## 4.3.c (iii) Timestamps

**Timestamps** associate messages with the time at which they were generated.

Accurate timestamps are important for:

- Determining the sequence of network events.
- Correlating events across multiple devices.
- Measuring the duration of failures.
- Investigating security incidents.
- Auditing administrative activity.

IOS XE allows timestamps to be configured independently for two categories of messages:

- System logging messages.
- Debugging messages.

Timestamps are configured using the `service timestamps` command.

### Timestamp Formats

IOS XE supports two primary timestamp formats.

| Format | Description |
|---|---|
| `uptime` | Displays elapsed time since the device booted |
| `datetime` | Displays the current date and time according to the device's clock |

For example:

```text
R1(config)# service timestamps log uptime
R1(config)# service timestamps debug uptime
```

Uptime-based timestamps are useful when the device does not have an accurate system clock.

However, they are less useful for correlating events across multiple devices because devices can have different boot times.

Date and time timestamps are generally preferred in production networks.

```text
R1(config)# service timestamps log datetime msec localtime show-timezone
R1(config)# service timestamps debug datetime msec localtime show-timezone
```

The options used in this example are:

| Keyword | Purpose |
|---|---|
| `datetime` | Includes the current date and time |
| `msec` | Includes millisecond precision |
| `localtime` | Uses the device's configured local time |
| `show-timezone` | Includes the time zone identifier |

For example:

```text
Nov 30 09:15:23.417 JST: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
```

The timestamp configurations for system logging messages and debugging messages are independent.

### Clock Synchronization

Date and time timestamps are useful only if the device's clock is sufficiently accurate.

**Network Time Protocol (NTP)** is commonly used to synchronize the clocks of network devices.

Without clock synchronization, determining the actual sequence of events across multiple devices can be difficult.

For example, consider the following messages collected by a centralized syslog server:

```text
R1: Nov 30 09:15:23.417: Interface GigabitEthernet1 went down
R2: Nov 30 09:15:23.425: OSPF adjacency with R1 went down
R3: Nov 30 09:15:23.480: Routing table updated
```

If the device clocks are synchronized, the timestamps help establish the relationship between these events.

If the clocks are inaccurate, the timestamps might incorrectly suggest that events occurred in a different order.

NTP synchronizes the device's clock but does not configure the local time zone.

The time zone is configured separately using the `clock timezone` command.

UTC is commonly used in centralized logging environments to simplify event correlation across geographical regions.

### Sequence Numbers

IOS XE can include sequence numbers in logging messages.

```text
R1(config)# service sequence-numbers
```

For example:

```text
000123: Nov 30 09:15:23.417: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
000124: Nov 30 09:15:24.419: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1, changed state to down
```

Sequence numbers are useful for:

- Determining the order of messages generated by a device.
- Identifying potential gaps in collected logging messages.
- Distinguishing messages with identical timestamps.

Sequence numbers complement timestamps but do not replace them.

A gap in sequence numbers does not necessarily indicate packet loss. Messages can also be excluded from a logging destination by severity thresholds or other filtering mechanisms.

## Logging vs. SNMP

Logging and SNMP are complementary network monitoring mechanisms.

| Feature | Logging / Syslog | SNMP |
|---|---|---|
| Primary purpose | Event reporting and recording | Device monitoring and management |
| Information format | Primarily human-readable messages | Structured managed objects |
| Periodic polling | No | Supported |
| Asynchronous notifications | Supported | Traps and informs |
| Configuration change logging | Supported | Not its primary purpose |
| Performance counter collection | Not its primary purpose | Supported |
| Common destination port | UDP 514 | UDP 161 for requests, UDP 162 for notifications |

For example, an interface failure can be detected through multiple mechanisms:

- A syslog message reports the interface state change.
- An SNMP linkDown notification reports the interface state change.
- An SNMP polling operation retrieves the current interface operational state.

Using both syslog and SNMP provides greater visibility than relying exclusively on either mechanism.

## Verification

Common commands used to verify logging configuration and operation include:

| Command | Purpose |
|---|---|
| `show logging` | Displays logging configuration, statistics, and buffered messages |
| `show logging discriminator` | Displays logging discriminator information |
| `show running-config \| include logging` | Displays logging-related configuration statements |
| `show running-config \| section archive` | Displays configuration archive and configuration change logging settings |
| `show debugging` | Displays active debug functions |
| `show debug condition` | Displays configured debugging conditions |
| `show archive log config all` | Displays configuration change log entries |
| `show clock detail` | Displays the current time and clock information |
| `show ntp status` | Displays NTP synchronization status |
| `show ntp associations` | Displays NTP associations |

Remote syslog operation should also be verified on the receiving syslog server.

The presence of a configured syslog destination does not guarantee that messages are successfully received by the server.

## Key Concepts

- Logging provides visibility into operational events, errors, security events, and administrative activity.
- The logging process can distribute messages to multiple destinations simultaneously.
- Console and monitor logging provide live message output.
- Monitor logging requires terminal monitoring to be enabled in the individual terminal session.
- Buffered logging stores messages in a circular buffer in RAM.
- Persistent logging stores messages in nonvolatile storage.
- Remote syslog allows centralized collection of logging messages.
- Traditional syslog uses UDP destination port 514.
- Syslog severity levels range from 0 (emergencies) to 7 (debugging).
- Lower severity level numbers represent more severe conditions.
- A severity threshold permits messages with the specified severity level and all lower numerical levels.
- Logging discriminators provide more granular filtering and rate limiting.
- Debug commands provide detailed information about internal device operations.
- Configuring a logging severity threshold of 7 does not enable debug functions.
- Conditional debugging restricts supported debug functions based on specified conditions.
- Debug functions and debugging conditions should both be removed after troubleshooting.
- Configuration change logging records individual configuration commands and associated administrative information.
- Configuration change logging is configured using `archive log config`.
- Configuration change notifications can be distributed through the system logging process.
- Configuration change logging, configuration archiving, and AAA command accounting serve different purposes.
- Timestamps can be configured independently for system logging messages and debugging messages.
- Timestamps can use system uptime or the current date and time.
- NTP provides clock synchronization across network devices.
- Sequence numbers help establish message ordering and identify potential gaps in collected logs.