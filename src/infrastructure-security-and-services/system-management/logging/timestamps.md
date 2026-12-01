# 4.3.c (iii) Timestamps

**Timestamps** associate logging and debugging messages with the time at which they were generated.

Timestamps are useful for:

- Determining the sequence of network events.
- Correlating events across multiple network devices.
- Measuring the duration of network failures.
- Investigating configuration changes.
- Troubleshooting routing protocol convergence.
- Performing root cause analysis.
- Investigating security incidents.

Accurate timestamps are particularly important when collecting messages from multiple devices on a centralized syslog server.

## Timestamp Configuration

IOS XE uses the `service timestamps` global configuration command to configure timestamps.

Timestamps can be configured independently for two categories of messages:

| Category | Description |
|---|---|
| `log` | System logging messages |
| `debug` | Debugging messages |

For example:

```text
R1(config)# service timestamps log datetime msec
R1(config)# service timestamps debug uptime
```

In this example:

- System logging messages include the date and time with millisecond resolution.
- Debugging messages include the device uptime.

The timestamp configuration is independent of the logging destination configuration.

For example, configuring timestamps for system logging messages does not enable buffered logging or remote syslog.

Similarly, configuring timestamps for debugging messages does not enable any debug functions.

## Timestamp Formats

IOS XE supports two primary timestamp formats:

- `uptime`
- `datetime`

| Format | Description |
|---|---|
| `uptime` | Elapsed time since the device booted |
| `datetime` | Current date and time according to the system clock |

The appropriate format depends on the purpose of the logging or debugging operation.

## Uptime Timestamps

The `uptime` keyword configures timestamps based on the elapsed time since the device booted.

Configure uptime timestamps for system logging messages:

```text
R1(config)# service timestamps log uptime
```

Configure uptime timestamps for debugging messages:

```text
R1(config)# service timestamps debug uptime
```

Example logging messages:

```text
00:05:12: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
00:05:13: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1, changed state to down
```

In this example:

- GigabitEthernet1 transitioned to the down state 5 minutes and 12 seconds after R1 booted.
- The line protocol transitioned to the down state one second later.

For longer uptime values, IOS XE can use abbreviated formats.

Examples include:

| Timestamp | Meaning |
|---|---|
| `00:05:12` | 5 minutes and 12 seconds |
| `02:15:30` | 2 hours, 15 minutes, and 30 seconds |
| `2d03h` | 2 days and 3 hours |
| `3w2d` | 3 weeks and 2 days |

The displayed resolution decreases as the uptime increases.

### Advantages of Uptime Timestamps

Uptime timestamps do not depend on an accurate date and time.

They are useful when:

- A device has not synchronized its clock.
- Troubleshooting events that occur during or shortly after boot.
- Determining how long a device has been running when an event occurs.

### Limitations of Uptime Timestamps

Different devices can have different boot times.

For example:

```text
R1: 00:05:12: Interface went down
R2: 03:42:17: OSPF adjacency went down
```

These timestamps do not directly indicate how much time elapsed between the two events.

The devices might have booted at different times.

Additionally, uptime resets when a device reloads.

Consequently, uptime timestamps are generally less suitable for centralized logging and event correlation across multiple devices.

## Date and Time Timestamps

The `datetime` keyword configures timestamps based on the device's system clock.

Configure date and time timestamps for system logging messages:

```text
R1(config)# service timestamps log datetime
```

Configure date and time timestamps for debugging messages:

```text
R1(config)# service timestamps debug datetime
```

Example:

```text
Dec 1 00:15:23: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
```

The basic `datetime` format traditionally includes:

- Month.
- Day of the month.
- Hour.
- Minute.
- Second.

Without additional options, the conventional `datetime` format uses Coordinated Universal Time (UTC).

The following information is not included in the conventional basic format:

- Year.
- Milliseconds.
- Time zone name.

Additional keywords can be used to include this information.

## Date and Time Timestamp Options

The `datetime` keyword supports several optional keywords.

```text
R1(config)# service timestamps log datetime ?
  localtime      Use local time
  msec           Include milliseconds
  show-timezone  Include time zone name
  year           Include year
  <cr>
```

The available options are:

| Keyword | Purpose |
|---|---|
| `msec` | Includes milliseconds |
| `localtime` | Uses the configured local time zone instead of UTC |
| `show-timezone` | Includes the time zone name |
| `year` | Includes the year |

These options are also available when configuring date and time timestamps for debugging messages.

Multiple options can be combined in a single command.

### Milliseconds

The `msec` keyword includes milliseconds in the timestamp.

```text
R1(config)# service timestamps log datetime msec
R1(config)# service timestamps debug datetime msec
```

Example:

```text
Dec 1 00:15:23.417: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
```

Millisecond resolution is particularly useful when investigating events that occur within a short period.

For example:

```text
Dec 1 00:15:23.417: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
Dec 1 00:15:23.425: %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet1 from FULL to DOWN
```

Without millisecond resolution, both messages would have the same timestamp:

```text
Dec 1 00:15:23
```

Millisecond resolution improves the precision with which timestamps are displayed.

However, millisecond resolution does not guarantee millisecond clock accuracy.

The accuracy of the timestamp depends on the accuracy of the underlying system clock.

### Year

The `year` keyword includes the year in the timestamp.

```text
R1(config)# service timestamps log datetime year
```

Example:

```text
Dec 1 2026 00:15:23: %SYS-5-CONFIG_I: Configured from console by console
```

Including the year is useful when logs are retained for extended periods.

Without the year, messages generated on the same date in different years can have identical timestamps.

### Local Time

The `localtime` keyword causes timestamps to use the device's configured local time zone.

```text
R1(config)# service timestamps log datetime localtime
```

Assume the following time zone is configured:

```text
R1(config)# clock timezone JST 9 0
```

Japan Standard Time (JST) is nine hours ahead of UTC.

Without `localtime`:

```text
Dec 1 00:15:23: %SYS-5-CONFIG_I: Configured from console by console
```

With `localtime`:

```text
Dec 1 09:15:23: %SYS-5-CONFIG_I: Configured from console by console
```

The two timestamps represent the same point in time.

The `localtime` keyword does not modify the system clock or configure a time zone.

It changes how the system clock's time is represented in logging and debugging messages.

### Displaying the Time Zone

The `show-timezone` keyword includes the time zone name in the timestamp.

```text
R1(config)# service timestamps log datetime show-timezone
```

Example:

```text
Dec 1 00:15:23 UTC: %SYS-5-CONFIG_I: Configured from console by console
```

The `show-timezone` keyword does not cause timestamps to use the configured local time zone.

To use local time and display the local time zone name, configure both `localtime` and `show-timezone`.

```text
R1(config)# service timestamps log datetime localtime show-timezone
```

Example:

```text
Dec 1 09:15:23 JST: %SYS-5-CONFIG_I: Configured from console by console
```

### Combining Timestamp Options

The following configuration includes all four conventional date and time timestamp options:

```text
R1(config)# service timestamps log datetime msec localtime show-timezone year
R1(config)# service timestamps debug datetime msec localtime show-timezone year
```

Example:

```text
Dec 1 2026 09:15:23.417 JST: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
```

This timestamp includes:

- The date.
- The year.
- The local time.
- Milliseconds.
- The time zone name.

### Comparing Timestamp Formats

Assume the following conditions:

- The current UTC time is December 1, 2026, at 00:15:23.417.
- The configured local time zone is JST (UTC+9).
- The device clock is authoritative.

| Configuration | Example Timestamp |
|---|---|
| `datetime` | `Dec 1 00:15:23` |
| `datetime msec` | `Dec 1 00:15:23.417` |
| `datetime year` | `Dec 1 2026 00:15:23` |
| `datetime localtime` | `Dec 1 09:15:23` |
| `datetime show-timezone` | `Dec 1 00:15:23 UTC` |
| `datetime localtime show-timezone` | `Dec 1 09:15:23 JST` |
| `datetime msec localtime show-timezone year` | `Dec 1 2026 09:15:23.417 JST` |

The table illustrates the conventional timestamp formatting behavior. Defaults and available options can vary by software release.

## Modifying Timestamp Options

The `service timestamps` command is not additive.

Entering a new timestamp configuration for a particular message category replaces the previous timestamp configuration for that category.

For example:

```text
R1(config)# service timestamps log datetime msec localtime
```

Verify the configuration:

```text
R1# show running-config | include service timestamps
```

Example:

```text
service timestamps log datetime msec localtime
```

Now configure the `show-timezone` keyword:

```text
R1(config)# service timestamps log datetime show-timezone
```

The resulting configuration is:

```text
service timestamps log datetime show-timezone
```

The previously configured `msec` and `localtime` options have been removed.

Consequently:

- Milliseconds are no longer included.
- UTC is used instead of local time.
- The time zone name is included.

To retain the previous options while adding the time zone name, specify all required options in the same command:

```text
R1(config)# service timestamps log datetime msec localtime show-timezone
```

Modifying the timestamp configuration for system logging messages does not modify the timestamp configuration for debugging messages.

## Default Timestamp Behavior

The default timestamp configuration can vary between IOS XE platforms and software releases.

Many IOS XE router images use the following initial configuration:

```text
service timestamps debug datetime msec
service timestamps log datetime msec
```

However, this should not be assumed to be the default on every IOS XE device.

For example, Cisco documents that new installations of IOS XE 26.2.1 and later on applicable Catalyst platforms include the `year` option in the default timestamp configuration.

Verify the actual configuration on the device:

```text
R1# show running-config | include service timestamps
```

To include settings that might be omitted from the ordinary running configuration:

```text
R1# show running-config all | include service timestamps
```

### Implicit Command Keywords

The default behavior of an abbreviated command is distinct from the initial timestamp configuration of the device.

When the following command is entered without additional keywords:

```text
R1(config)# service timestamps
```

It is conventionally equivalent to:

```text
R1(config)# service timestamps debug uptime
```

It enables uptime timestamps for debugging messages.

It does not automatically enable timestamps for system logging messages.

Similarly:

```text
R1(config)# service timestamps log
```

Is conventionally equivalent to:

```text
R1(config)# service timestamps log uptime
```

The following commands summarize the conventional implicit keyword behavior:

| Entered Command | Equivalent Command |
|---|---|
| `service timestamps` | `service timestamps debug uptime` |
| `service timestamps debug` | `service timestamps debug uptime` |
| `service timestamps log` | `service timestamps log uptime` |

Explicitly specifying the desired message category and timestamp format is recommended.

## Disabling Timestamps

Timestamps can be disabled independently for logging and debugging messages.

Disable timestamps for system logging messages:

```text
R1(config)# no service timestamps log
```

Disable timestamps for debugging messages:

```text
R1(config)# no service timestamps debug
```

Disable timestamps for both categories:

```text
R1(config)# no service timestamps
```

Disabling timestamps does not disable the generation of logging or debugging messages.

For example, a system logging message without a timestamp might appear as follows:

```text
%LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
```

Logging destinations and severity thresholds continue to operate independently of the timestamp configuration.

## The IOS XE System Clock

Date and time timestamps depend on the device's software clock.

The software clock maintains time internally using UTC.

The configured local time zone determines how time is represented for features that use local time.

```text
                   Time Source
                        |
                  Software Clock
                       UTC
                        |
             +----------+----------+
             |                     |
         UTC Output          Local Time Output
                                   |
                            Time Zone Offset
                                   |
                             DST Adjustment
```

Time zone configuration does not change the underlying UTC time maintained by the software clock.

### Displaying the System Clock

```text
R1# show clock
```

Example:

```text
09:15:23.417 JST Tue Dec 1 2026
```

Additional information about the clock can be displayed using:

```text
R1# show clock detail
```

Illustrative output:

```text
09:15:23.417 JST Tue Dec 1 2026
Time source is NTP
```

The `detail` keyword provides additional information about the time source and, where applicable, daylight saving time settings.

### Manually Setting the System Clock

The `clock set` privileged EXEC command allows the system clock to be set manually.

```text
R1# clock set 09:15:00 1 December 2026
```

The specified time is interpreted according to the device's configured local time.

If no local time zone is configured, the specified time is interpreted as UTC.

Manually setting the clock can be useful in isolated lab environments that do not have access to an NTP server.

However, manually configured clocks can gradually become inaccurate.

NTP is generally preferred in production networks.

## Time Zone Configuration

The `clock timezone` global configuration command configures the device's local time zone.

The conventional syntax is:

```text
clock timezone ZONE HOURS-OFFSET [MINUTES-OFFSET]
```

| Parameter | Description |
|---|---|
| `ZONE` | Name used to identify the time zone |
| `HOURS-OFFSET` | Hour offset relative to UTC |
| `MINUTES-OFFSET` | Additional minute offset relative to UTC |

### Positive UTC Offset

Configure Japan Standard Time (UTC+9):

```text
R1(config)# clock timezone JST 9 0
```

### Negative UTC Offset

Configure Eastern Standard Time (UTC-5):

```text
R1(config)# clock timezone EST -5 0
```

### Fractional UTC Offset

Configure India Standard Time (UTC+5:30):

```text
R1(config)# clock timezone IST 5 30
```

The time zone name is an administrator-defined label.

IOS XE does not automatically determine the UTC offset from the specified name.

For example:

```text
R1(config)# clock timezone JST 5 0
```

This configures a time zone labeled `JST` with an offset of five hours ahead of UTC.

Although the label is `JST`, the configured offset is incorrect for Japan Standard Time.

### Time Zones and Logging Timestamps

Configuring the local time zone does not automatically cause system logging messages to use local time.

Consider the following configuration:

```text
clock timezone JST 9 0
service timestamps log datetime msec show-timezone
```

The `show clock` command displays local time:

```text
09:15:23.417 JST Tue Dec 1 2026
```

However, system logging messages use UTC:

```text
Dec 1 00:15:23.417 UTC: %SYS-5-CONFIG_I: Configured from console by console
```

To use local time for logging messages:

```text
R1(config)# service timestamps log datetime msec localtime show-timezone
```

The resulting logging messages use JST:

```text
Dec 1 09:15:23.417 JST: %SYS-5-CONFIG_I: Configured from console by console
```

The same principle applies independently to debugging messages.

### Removing the Local Time Zone

```text
R1(config)# no clock timezone
```

This removes the configured standard time zone offset.

In the absence of another applicable local time adjustment, the device uses UTC.

## Daylight Saving Time

Some regions adjust their local time during part of the year.

IOS XE supports daylight saving time configuration using the `clock summer-time` command.

For example, configure Pacific Standard Time (UTC-8):

```text
R1(config)# clock timezone PST -8 0
```

Configure recurring Pacific Daylight Time:

```text
R1(config)# clock summer-time PDT recurring 2 Sunday March 2:00 1 Sunday November 2:00 60
```

This configuration specifies:

- The daylight saving time name is `PDT`.
- Daylight saving time begins on the second Sunday in March at 02:00.
- Daylight saving time ends on the first Sunday in November at 02:00.
- The daylight saving time adjustment is 60 minutes.

The resulting offsets are:

| Time Zone | UTC Offset |
|---|---|
| PST | UTC-8 |
| PDT | UTC-7 |

The final offset specifies the number of minutes added to the standard time zone during the daylight saving time period.

If omitted, the conventional default adjustment is 60 minutes.

### Explicit Date-Based Configuration

Daylight saving time can also be configured using specific dates rather than recurring rules.

For example:

```text
R1(config)# clock summer-time PDT date March 8 2026 2:00 November 1 2026 2:00 60
```

Unlike a recurring rule, this specifies a particular daylight saving time period.

### Effect on Logging Timestamps

Daylight saving time affects timestamps that use the `localtime` keyword.

For example:

```text
R1(config)# service timestamps log datetime msec localtime show-timezone
```

During standard time:

```text
Dec 1 08:15:23.417 PST: %SYS-5-CONFIG_I: Configured from console by console
```

During daylight saving time:

```text
Jul 1 08:15:23.417 PDT: %SYS-5-CONFIG_I: Configured from console by console
```

Timestamps that use UTC are unaffected by daylight saving time adjustments.

Using UTC avoids potential ambiguity when local time is repeated during a transition from daylight saving time to standard time.

Disable daylight saving time:

```text
R1(config)# no clock summer-time
```

## Clock Reliability Indicators

IOS XE can include a special character immediately before a date and time timestamp to indicate the reliability of the system clock.

The conventional indicators are:

| Prefix | Meaning |
|---|---|
| `*` | The clock is not authoritative |
| `.` | The clock is authoritative, but NTP synchronization has been lost |
| No prefix | The clock is authoritative without the indicated loss-of-synchronization condition |

These indicators can also appear in the output of `show clock`.

### Asterisk (*)

An asterisk indicates that the device does not consider its software clock authoritative.

Example:

```text
*Dec 1 09:15:23.417 JST: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
```

Possible reasons include:

- The device has recently booted.
- The system clock has not been set.
- The device has not established synchronization with a reliable time source.

Example `show clock` output:

```text
R1# show clock
*09:15:23.417 JST Tue Dec 1 2026
```

The displayed time should not be assumed to be accurate.

An asterisk does not necessarily indicate that NTP is unconfigured. NTP might be configured but not yet synchronized.

### Period (.)

A period indicates that the clock was previously synchronized but has subsequently lost NTP synchronization, while the clock is still considered authoritative.

Example:

```text
.Dec 1 09:15:23.417 JST: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
```

The device continues maintaining time using its local clock.

However, its time can gradually diverge from the original reference source.

### No Prefix

A timestamp without either reliability indicator represents an authoritative clock under normal conditions.

Example:

```text
Dec 1 09:15:23.417 JST: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
```

The absence of an indicator does not necessarily mean that the device is synchronized with an NTP server.

For example, a manually set clock can also be considered authoritative.

Use the appropriate clock and NTP verification commands to determine the actual time source and synchronization state.

### Verifying Clock Reliability

```text
R1# show clock detail
R1# show ntp status
R1# show ntp associations
```

The timestamp prefix provides a useful initial indication of clock reliability.

However, it is not a substitute for verifying the actual clock synchronization state.

## Network Time Protocol and Timestamp Accuracy

**Network Time Protocol (NTP)** allows devices to synchronize their clocks with a common time reference.

Consider the following topology:

```text
                     NTP Server
                   192.168.1.100
                         |
            +------------+------------+
            |            |            |
           R1           R2           R3
            |            |            |
            +------------+------------+
                         |
                   Syslog Server
                   192.168.1.200
```

Configure each router to synchronize with the NTP server:

```text
R1(config)# ntp server 192.168.1.100
R2(config)# ntp server 192.168.1.100
R3(config)# ntp server 192.168.1.100
```

Verify NTP synchronization:

```text
R1# show ntp status
```

Illustrative output:

```text
Clock is synchronized, stratum 3, reference is 192.168.1.100
```

Display NTP associations:

```text
R1# show ntp associations
```

Example:

```text
  address         ref clock       st   when   poll reach  delay  offset   disp
*~192.168.1.100   10.1.1.1         2     31     64   377  1.234   0.125  0.456
```

NTP synchronization can take time to establish.

Do not assume that the clock is synchronized immediately after configuring an NTP server.

### Correlating Events Across Devices

Assume that R1, R2, and R3 have synchronized clocks.

A centralized syslog server might receive the following messages:

```text
R1: Dec 1 2026 00:15:23.417 UTC: Interface went down
R2: Dec 1 2026 00:15:23.425 UTC: OSPF adjacency went down
R3: Dec 1 2026 00:15:23.480 UTC: Routing table updated
```

The timestamps help establish the relationship between the events.

Without synchronized clocks, the timestamps might suggest an incorrect event sequence.

However, even synchronized clocks have some degree of error.

Very closely spaced events on different devices cannot necessarily be ordered with absolute certainty based solely on their timestamps.

### NTP vs. Time Zone Configuration

NTP synchronizes the underlying system clock.

It does not configure:

- The local time zone.
- Daylight saving time settings.
- Logging timestamp formats.
- Debugging timestamp formats.

For example, two devices can synchronize with the same NTP server while using different local time zones.

```text
R1: Dec 1 2026 00:15:23.417 UTC
R2: Dec 1 2026 09:15:23.417 JST
```

These timestamps represent the same point in time.

Using a consistent timestamp format simplifies centralized log analysis.

## Sequence Numbers

In addition to timestamps, IOS XE can include sequence numbers in logging messages.

Enable sequence numbers:

```text
R1(config)# service sequence-numbers
```

Example:

```text
000101: Dec 1 00:15:23.417: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
000102: Dec 1 00:15:23.417: %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on GigabitEthernet1 from FULL to DOWN
000103: Dec 1 00:15:24.418: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1, changed state to down
```

Sequence numbers are useful for:

- Determining the order of messages generated by a device.
- Distinguishing messages with identical timestamps.
- Identifying potential gaps in collected logging messages.

Sequence numbers are independent of timestamps.

They can be enabled even if timestamps are disabled.

For example:

```text
R1(config)# no service timestamps
R1(config)# service sequence-numbers
```

Example logging message:

```text
000104: %SYS-5-CONFIG_I: Configured from console by console
```

Disable sequence numbers:

```text
R1(config)# no service sequence-numbers
```

### Identifying Missing Messages

Assume a syslog server receives the following messages:

```text
000101: Dec 1 00:15:23.417: %LINK-3-UPDOWN: ...
000102: Dec 1 00:15:23.425: %OSPF-5-ADJCHG: ...
000106: Dec 1 00:15:24.418: %LINEPROTO-5-UPDOWN: ...
```

The server did not receive or retain messages with sequence numbers 103, 104, and 105.

However, the sequence number gap does not necessarily indicate packet loss.

Possible reasons include:

- Logging severity thresholds.
- Logging discriminators.
- Logging queue drops.
- Network packet loss.
- Syslog server filtering.
- Other destination-specific processing.

Sequence numbers indicate the ordering of messages within the relevant device logging stream.

They do not provide a shared sequence across multiple devices.

### Sequence Numbers vs. Timestamps

| Characteristic | Sequence Numbers | Timestamps |
|---|---|---|
| Identifies message order within a device | Yes | Generally |
| Identifies when an event occurred | No | Yes |
| Helps identify missing messages | Yes | Limited |
| Supports event correlation across devices | No | Yes, with synchronized clocks |
| Requires an accurate system clock | No | Yes, for accurate date and time timestamps |

Sequence numbers complement timestamps rather than replacing them.

## Timestamp Configuration and Logging Destinations

Timestamp settings apply to the ordinary logging and debugging message categories rather than to individual logging destinations.

For example:

```text
R1(config)# service timestamps log datetime msec show-timezone
R1(config)# logging console warnings
R1(config)# logging buffered 65536 informational
R1(config)# logging host 192.168.1.100
R1(config)# logging trap notifications
```

The timestamp configuration determines the timestamp format of the system logging messages.

The logging destination configuration determines which messages are delivered to each destination.

```text
                    Device Event
                         |
                   Generate Message
                         |
                   Apply Timestamp
                         |
                    Logging Process
                         |
          +--------------+--------------+
          |              |              |
       Console        Buffered        Remote
       Logging        Logging         Syslog
```

The standard `service timestamps` command does not configure different timestamp formats for individual syslog servers.

A receiving syslog application can independently reformat messages or add its own timestamps.

### Existing Logging Messages

Changing the timestamp configuration affects subsequently generated messages.

It does not retroactively change the timestamps of messages already stored in the logging buffer.

For example, assume the original configuration uses uptime timestamps:

```text
R1(config)# service timestamps log uptime
```

Later, the configuration is changed to date and time timestamps:

```text
R1(config)# service timestamps log datetime msec
```

The logging buffer can contain messages using both formats:

```text
00:05:12: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down
00:05:13: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1, changed state to down
Dec 1 00:20:15.417: %LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to up
```

This does not indicate that two timestamp formats are simultaneously configured for the same message category.

The older messages retain the timestamp format that was used when they were generated.

## Device Timestamps vs. Syslog Server Timestamps

A centralized syslog server can maintain two different types of time information:

- The timestamp included in the message by the originating device.
- The time at which the syslog server received the message.

These timestamps are not necessarily identical.

```text
         R1 Generates Message
           00:15:23.417
                 |
           Network Delay
                 |
      Syslog Server Receives Message
           00:15:23.432
```

The difference can result from:

- Network transmission delays.
- Logging queues.
- Syslog server processing delays.
- Clock synchronization differences.

The device-generated timestamp represents when the device generated the message.

The server-generated timestamp represents when the server received or processed it, depending on the server implementation.

Disabling device-generated timestamps does not necessarily prevent the syslog server from assigning its own reception timestamps.

## Recommended Timestamp Configurations

### UTC-Based Logging

UTC is useful in networks that span multiple time zones.

```text
service timestamps log datetime msec show-timezone year
service timestamps debug datetime msec show-timezone year
service sequence-numbers
```

Example:

```text
000101: Dec 1 2026 00:15:23.417 UTC: %SYS-5-CONFIG_I: Configured from console by console
```

Advantages include:

- Consistent timestamps across geographical regions.
- No ambiguity caused by daylight saving time.
- Simplified centralized log correlation.

### Local Time-Based Logging

Local time can be convenient when administrators primarily operate within one time zone.

For example, in Japan:

```text
clock timezone JST 9 0
service timestamps log datetime msec localtime show-timezone year
service timestamps debug datetime msec localtime show-timezone year
service sequence-numbers
```

Example:

```text
000101: Dec 1 2026 09:15:23.417 JST: %SYS-5-CONFIG_I: Configured from console by console
```

Including the time zone name is particularly important when using local time.

### Isolated Lab Logging

In a lab without an accurate time source, uptime timestamps can be useful:

```text
service timestamps log uptime
service timestamps debug uptime
service sequence-numbers
```

Alternatively, manually set the system clock and use date and time timestamps.

## Practical Configuration Exercise

This exercise demonstrates timestamp formats, independent log and debug settings, time zone configuration, and sequence numbers.

A single IOS XE router is sufficient.

### Step 1: Configure Buffered Logging

```text
R1(config)# logging buffered 65536 debugging
```

The logging buffer permits messages of all severity levels, including ordinary debug messages.

### Step 2: Configure the Local Time Zone

```text
R1(config)# clock timezone JST 9 0
R1(config)# end
```

If no NTP server is available in the lab, manually set the clock:

```text
R1# clock set 09:15:00 1 December 2026
```

Verify the clock:

```text
R1# show clock detail
```

If the router is already synchronized with NTP, manually setting its clock is unnecessary.

### Step 3: Configure Uptime Timestamps

```text
R1(config)# service timestamps log uptime
R1(config)# service timestamps debug uptime
```

Generate interface-related logging messages:

```text
R1(config)# interface Loopback100
R1(config-if)# shutdown
R1(config-if)# no shutdown
R1(config-if)# end
```

Display the logging buffer:

```text
R1# show logging
```

Verify that the newly generated messages use uptime timestamps.

### Step 4: Configure UTC Timestamps

```text
R1(config)# service timestamps log datetime msec show-timezone year
```

Generate additional interface-related logging messages:

```text
R1(config)# interface Loopback100
R1(config-if)# shutdown
R1(config-if)# no shutdown
R1(config-if)# end
```

Display the logging buffer:

```text
R1# show logging
```

Verify that the new messages include:

- Date.
- Year.
- UTC time.
- Milliseconds.
- UTC time zone name.

Compare the timestamps with the output of `show clock`.

Although `show clock` displays JST, the logging messages use UTC because `localtime` is not configured.

### Step 5: Configure Local Time Timestamps

```text
R1(config)# service timestamps log datetime msec localtime show-timezone year
```

Generate additional logging messages:

```text
R1(config)# interface Loopback100
R1(config-if)# shutdown
R1(config-if)# no shutdown
R1(config-if)# end
```

Verify:

```text
R1# show logging
```

The newly generated timestamps should use JST.

Older messages should retain their original timestamp formats.

### Step 6: Enable Sequence Numbers

```text
R1(config)# service sequence-numbers
R1(config)# end
```

Generate additional logging messages and verify that sequence numbers appear before the timestamps.

### Step 7: Test Timestamp Option Replacement

Replace the system logging timestamp configuration:

```text
R1(config)# service timestamps log datetime msec
R1(config)# end
```

Verify the configuration:

```text
R1# show running-config | include service timestamps
```

The previous `localtime`, `show-timezone`, and `year` options should no longer be configured for system logging messages.

The debugging timestamp configuration should remain unchanged.

### Step 8: Test Independent Debug Timestamp Configuration

Configure different timestamp formats:

```text
R1(config)# service timestamps log datetime msec localtime show-timezone year
R1(config)# service timestamps debug uptime
```

Enable ICMP debugging:

```text
R1# debug ip icmp
```

Generate ICMP traffic that produces ICMP debug output, such as pinging R1 from another connected device.

Disable debugging:

```text
R1# undebug all
```

Display the logging buffer:

```text
R1# show logging
```

Compare the timestamps associated with ordinary system logging messages and ICMP debug messages.

The ordinary logging messages should use date and time timestamps.

The debug output should use uptime timestamps.

### Step 9: Restore a Consistent Timestamp Configuration

```text
R1(config)# service timestamps log datetime msec localtime show-timezone year
R1(config)# service timestamps debug datetime msec localtime show-timezone year
R1(config)# service sequence-numbers
```

Remove the temporary loopback interface if it is no longer required:

```text
R1(config)# no interface Loopback100
```

## Verification Commands

| Command | Purpose |
|---|---|
| `show clock` | Displays the current system time |
| `show clock detail` | Displays additional clock and time source information |
| `show ntp status` | Displays NTP synchronization status |
| `show ntp associations` | Displays NTP association information |
| `show running-config \| include service timestamps` | Displays configured timestamp settings |
| `show running-config all \| include service timestamps` | Displays timestamp settings, including applicable defaults |
| `show running-config \| include service sequence-numbers` | Verifies sequence number configuration |
| `show running-config \| include clock` | Displays relevant clock configuration |
| `show logging` | Displays logging settings and retained logging messages |
| `show version` | Includes device uptime information |

Generating new logging messages and inspecting their timestamps is the most direct way to verify the effective timestamp format.

## Common Troubleshooting Issues

| Symptom | Possible Cause |
|---|---|
| System logging messages do not include timestamps | Logging timestamps are disabled |
| Debug messages do not include timestamps | Debug timestamps are disabled |
| Timestamps show elapsed time instead of the date and time | The `uptime` format is configured |
| Timestamps use UTC despite a configured local time zone | The `localtime` keyword is missing |
| Local timestamps display an incorrect time | Incorrect time zone offset or system clock |
| Timestamps do not include the time zone name | The `show-timezone` keyword is missing |
| Timestamps do not include milliseconds | The `msec` keyword is missing |
| Timestamps do not include the year | The `year` keyword is missing |
| Previously configured timestamp options disappeared | A new timestamp command replaced the previous options |
| Logging and debugging messages use different timestamp formats | The two categories are configured independently |
| Timestamps are preceded by an asterisk | The system clock is not authoritative |
| Timestamps are preceded by a period | NTP synchronization was lost while the clock remains authoritative |
| Timestamps cannot be correlated across devices | Device clocks are not synchronized |
| The logging buffer contains multiple timestamp formats | Timestamp settings changed after older messages were generated |
| Syslog server timestamps differ from device timestamps | Reception timestamps, transmission delays, or clock differences |
| Sequence numbers contain gaps | Filtering, dropped messages, or other destination-specific processing |
| Local timestamps unexpectedly change by one hour | Daylight saving time configuration |

## Configuration Commands

| Command | Purpose |
|---|---|
| `service timestamps log uptime` | Enables uptime timestamps for system logging messages |
| `service timestamps debug uptime` | Enables uptime timestamps for debugging messages |
| `service timestamps log datetime` | Enables date and time timestamps for system logging messages |
| `service timestamps debug datetime` | Enables date and time timestamps for debugging messages |
| `msec` | Includes milliseconds in date and time timestamps |
| `localtime` | Uses the configured local time zone |
| `show-timezone` | Includes the time zone name |
| `year` | Includes the year |
| `no service timestamps log` | Disables timestamps for system logging messages |
| `no service timestamps debug` | Disables timestamps for debugging messages |
| `no service timestamps` | Disables timestamps for both message categories |
| `clock timezone JST 9 0` | Configures the local time zone as UTC+9 |
| `no clock timezone` | Removes the configured standard time zone |
| `clock summer-time` | Configures daylight saving time |
| `no clock summer-time` | Disables daylight saving time |
| `clock set` | Manually sets the system clock |
| `ntp server` | Configures an NTP server |
| `service sequence-numbers` | Enables logging message sequence numbers |
| `no service sequence-numbers` | Disables logging message sequence numbers |

## Key Concepts

- Timestamps identify when logging and debugging messages were generated.
- Timestamp settings for system logging and debugging messages are independent.
- Timestamps are configured using the `service timestamps` command.
- The two primary timestamp formats are `uptime` and `datetime`.
- Uptime timestamps represent elapsed time since the device booted.
- Date and time timestamps are based on the system clock.
- The conventional basic `datetime` format uses UTC.
- The `msec` keyword includes milliseconds.
- The `year` keyword includes the year.
- The `localtime` keyword causes timestamps to use the configured local time zone.
- The `show-timezone` keyword includes the time zone name.
- The `show-timezone` keyword does not automatically cause timestamps to use local time.
- Configuring a local time zone does not automatically cause logging timestamps to use local time.
- The `service timestamps` command replaces previously configured timestamp options for the specified message category.
- The conventional implicit format of `service timestamps log` and `service timestamps debug` is uptime.
- Entering `service timestamps` without keywords conventionally enables uptime timestamps for debugging messages.
- Default timestamp configurations can vary by platform and software release.
- The `no service timestamps` command disables timestamps for both system logging and debugging messages.
- Disabling timestamps does not disable logging or debugging.
- The system clock internally maintains time using UTC.
- The `clock timezone` command configures a local time zone offset.
- The time zone name does not automatically determine its UTC offset.
- The `clock summer-time` command configures daylight saving time.
- Daylight saving time affects local time timestamps but not UTC timestamps.
- An asterisk before a timestamp indicates that the clock is not authoritative.
- A period before a timestamp indicates lost NTP synchronization while the clock remains authoritative.
- An authoritative clock is not necessarily synchronized with NTP.
- NTP synchronizes the system clock but does not configure time zones or timestamp formats.
- Millisecond timestamp resolution does not guarantee millisecond clock accuracy.
- The `service sequence-numbers` command enables logging message sequence numbers.
- Sequence numbers can operate independently of timestamps.
- A gap in sequence numbers does not necessarily indicate packet loss.
- Sequence numbers help establish message ordering within a device.
- Changing timestamp settings does not modify previously generated logging messages.
- A syslog server can assign its own reception timestamps independently of device-generated timestamps.
- UTC timestamps and synchronized clocks simplify centralized log correlation.

## References

- [Cisco IOS Configuration Fundamentals Command Reference: service timestamps](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/fundamentals/command/Cisco_IOS_Configuration_Fundamentals_Command_Reference/R_through_setup.html)
- [Cisco IOS XE 17.x: Embedded Syslog Manager](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_esm-syslog.html)
- [Cisco IOS XE: Network Time Protocol](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/system-management/system-management/m_bsm-time-calendar-set.html)
- [Cisco IOS XE 17.17.x: Configuring System Message Logs](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-17/configuration_guide/sys_mgmt/b_1717_sys_mgmt_9300_cg/configuring_system_message_logs.html)
- [Cisco IOS XE 26.x.x: Configuring System Message Logs](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/26-x/configuration_guide/sys_mgmt/b_26x_sys_mgmt_9300_cg/configuring_system_message_logs.html)