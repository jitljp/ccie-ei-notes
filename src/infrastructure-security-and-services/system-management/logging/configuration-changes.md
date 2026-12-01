# 4.3.c (ii) Configuration Change Notification and Logging

The **Configuration Change Notification and Logging** feature allows IOS XE to maintain a record of configuration commands executed on the device.

It is also referred to as **configuration logging**, **configuration change logging**, or the **configuration logger**.

Configuration change logging is useful for:

- Auditing administrative activity.
- Identifying the administrator responsible for a configuration change.
- Determining the sequence of configuration changes.
- Correlating configuration changes with network problems.
- Investigating unauthorized configuration changes.
- Monitoring configuration activity from a centralized syslog server.

## Ordinary Configuration Change Notifications

By default, IOS XE can generate a syslog message indicating that the device has been configured.

For example:

```text
%SYS-5-CONFIG_I: Configured from console by admin on vty0 (192.168.1.100)
```

This message provides information about the configuration session, including the administrator and the source of the session, when available.

However, it does not identify the individual configuration commands that were executed.

For example, an administrator might execute the following commands:

```text
R1(config)# interface GigabitEthernet1
R1(config-if)# shutdown
R1(config-if)# end
```

The `CONFIG_I` message indicates that configuration activity occurred, but does not identify the interface that was administratively disabled.

Configuration change logging provides more granular information by recording individual configuration commands.

## Configuration Logger Architecture

The configuration logger maintains a dedicated configuration log that is separate from the ordinary system logging buffer.

```text
           Configuration Commands
                     |
              Configuration
                  Logger
                     |
          +----------+-----------+
          |                      |
    Configuration          Optional Syslog
         Log                 Notifications
          |                      |
    show archive           System Logging
     log config                Process
                                 |
                    +------------+------------+
                    |            |            |
                 Console      Buffered      Remote
                 Monitor      Logging       Syslog
```

The configuration logger can operate independently of ordinary system logging destinations.

For example, configuration commands can be recorded in the configuration log even if console logging and buffered logging are disabled.

Syslog notifications are optional and must be enabled separately within the configuration logger.

### Information Recorded

The configuration logger associates configuration commands with information such as:

- The command that was executed.
- The configuration context.
- The username of the administrator.
- The session associated with the command.
- The time at which the command was executed.
- A configuration log record number.
- Internal parser return codes.

Parser return codes are used internally by IOS XE and are not displayed by the ordinary configuration log verification commands.

Although time information is maintained internally, the default tabular CLI output does not normally display timestamps.

### Commands That Are Logged

The configuration logger primarily records complete configuration commands that invoke the relevant configuration action routines.

For example:

```text
R1(config)# hostname R1
R1(config)# interface Loopback100
R1(config-if)# ip address 10.100.100.1 255.255.255.255
R1(config-if)# description MANAGEMENT
R1(config-if)# no shutdown
```

Both the addition and removal of configuration statements can be recorded.

For example:

```text
R1(config-if)# no description
```

Configuration logging is a record of configuration command execution, rather than a comparison of the running configuration before and after each command.

Consequently, a recorded command does not necessarily indicate that the effective configuration changed.

### Configuration Logger Limitations

The conventional configuration logger does not provide a comprehensive record of all administrative activity.

The following are not normally recorded as individual configuration log entries:

- Ordinary privileged EXEC commands.
- Show commands.
- Commands that result in syntax errors.
- Incomplete commands that invoke context-sensitive help.
- Individual configuration statements loaded from a configuration file using the `copy` command.
- Internal configuration changes that bypass the supported configuration logging mechanisms.

For example:

```text
R1# show ip route
R1# ping 10.1.1.1
R1# clear ip ospf process
R1# copy running-config startup-config
```

These are EXEC commands rather than configuration commands.

Some of these operations can generate their own ordinary syslog messages.

Additionally, certain IOS XE configuration logger enhancements can generate syslog notifications for activity outside the conventional configuration command logging scope.

Do not assume that the configuration logger captures every possible configuration modification, particularly changes made through alternative management interfaces or bulk configuration operations.

## Enabling Configuration Change Logging

Configuration change logging is disabled by default.

It is configured within the `archive` configuration hierarchy.

```text
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# logging enable
```

The `logging enable` command enables the configuration logger.

After this command is configured, supported configuration commands are recorded in the configuration log.

The exact configuration mode prompt can vary between software releases.

### Minimum Configuration

The minimum configuration required to enable configuration change logging is:

```text
archive
 log config
  logging enable
```

The following command displays the configuration log:

```text
R1# show archive log config all
```

A configuration archive path is not required.

Periodic configuration backups are not required.

An external syslog server is not required.

AAA command accounting is not required.

## Configuration Log Size

The configuration logger retains a limited number of configuration log entries.

The maximum number of entries is configured using the `logging size` command in configuration change logger configuration mode.

```text
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# logging size 500
```

The following values apply to the conventional configuration logger:

| Parameter | Value |
|---|---|
| Default maximum entries | 100 |
| Minimum configurable entries | 1 |
| Maximum configurable entries | 1000 |

Unlike the ordinary system logging buffer, the configuration log size is specified in **entries**, not bytes.

Compare the following commands:

```text
R1(config)# logging buffered 65536
```

```text
R1(config-archive-log-cfg)# logging size 500
```

The first command specifies a system logging buffer size of 65,536 bytes.

The second command specifies a maximum of 500 configuration log entries.

### Configuration Log Overflow

When the configuration log reaches its configured maximum size, new entries replace the oldest entries.

For example, assume that the configuration log size is set to five entries.

```text
Before adding entry 6:

+---+---+---+---+---+
| 1 | 2 | 3 | 4 | 5 |
+---+---+---+---+---+

After adding entry 6:

+---+---+---+---+---+
| 2 | 3 | 4 | 5 | 6 |
+---+---+---+---+---+
```

Entry 1 is removed to accommodate entry 6.

The configuration logger continues recording new commands rather than stopping when its maximum size is reached.

The configured maximum represents the number of retained records, not the maximum possible record number.

### Reducing the Configuration Log Size

Reducing the configuration log size can immediately remove existing entries.

For example:

```text
R1(config-archive-log-cfg)# logging size 100
```

If the configuration log previously contained 500 entries, older entries are removed until the number of retained entries satisfies the new limit.

Increasing the size again does not recover the deleted entries.

## Hiding Sensitive Configuration Information

Configuration commands can contain sensitive information, including passwords and authentication keys.

For example:

```text
R1(config)# username LABUSER privilege 15 secret LabPassword123
```

Recording such commands without protecting sensitive arguments can expose credentials through the configuration log or associated syslog notifications.

The `hidekeys` command enables the suppression of recognized sensitive password and key information.

```text
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# hidekeys
```

An illustrative masked log entry is shown below:

```text
username LABUSER privilege 15 secret *****
```

The exact masking format depends on the command and software release.

The `hidekeys` command is recommended whenever configuration change logging is enabled.

### hidekeys vs. service password-encryption

The `hidekeys` and `service password-encryption` commands serve different purposes.

| Command | Purpose |
|---|---|
| `hidekeys` | Suppresses recognized sensitive information in configuration log records |
| `service password-encryption` | Obfuscates supported plaintext passwords in the device configuration |

The `hidekeys` command does not modify the actual password or key configured on the device.

The `service password-encryption` command is not a substitute for `hidekeys`.

Additionally, `hidekeys` should not be considered a general-purpose sensitive information filter.

For example, confidential information manually entered into an interface description or another arbitrary text field might not be recognized as sensitive.

Enable `hidekeys` before entering sensitive configuration commands rather than relying on it to protect previously collected records.

## Configuration Change Syslog Notifications

By default, enabling the configuration logger does not enable per-command syslog notifications.

The `notify syslog` command enables the generation of syslog notifications associated with configuration logger activity.

```text
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# notify syslog
```

For example, an administrator might execute the following command:

```text
R1(config-if)# description WAN-LINK
```

The configuration logger can generate a corresponding message:

```text
%PARSER-5-CFGLOG_LOGGEDCMD: User:admin logged command:description WAN-LINK
```

The message contains information about the user and the configuration command.

### Configuration Change Syslog Message Format

Consider the following message:

```text
Dec 1 08:15:20.123: %PARSER-5-CFGLOG_LOGGEDCMD: User:admin logged command:shutdown
```

| Component | Value |
|---|---|
| Timestamp | `Dec 1 08:15:20.123` |
| Facility | `PARSER` |
| Severity | `5` |
| Mnemonic | `CFGLOG_LOGGEDCMD` |
| Username | `admin` |
| Logged command | `shutdown` |

Configuration change syslog notifications typically use severity level 5 (notifications).

Therefore, a logging destination must permit severity level 5 to receive these messages.

### CONFIG_I vs. CFGLOG_LOGGEDCMD

The following messages serve different purposes.

| Message | Purpose |
|---|---|
| `%SYS-5-CONFIG_I` | Indicates configuration session activity |
| `%PARSER-5-CFGLOG_LOGGEDCMD` | Identifies an individual logged configuration command |

For example:

```text
%PARSER-5-CFGLOG_LOGGEDCMD: User:admin logged command:interface Loopback100
%PARSER-5-CFGLOG_LOGGEDCMD: User:admin logged command:ip address 10.100.100.1 255.255.255.255
%PARSER-5-CFGLOG_LOGGEDCMD: User:admin logged command:description MANAGEMENT
%SYS-5-CONFIG_I: Configured from console by admin on vty0 (192.168.1.100)
```

The `CFGLOG_LOGGEDCMD` messages provide detailed command-level information.

The `CONFIG_I` message provides more general information about the configuration session.

Both types of messages can coexist.

## Notification Content Types

On supported IOS XE releases, the `notify syslog` command provides an optional `contenttype` keyword.

```text
R1(config-archive-log-cfg)# notify syslog contenttype ?
  plaintext  Send notifications in plain text
  xml        Send notifications in XML format
```

The available formats are:

| Format | Description |
|---|---|
| `plaintext` | Human-readable text |
| `xml` | Structured XML suitable for application processing |

### Plain Text Notifications

```text
R1(config-archive-log-cfg)# notify syslog contenttype plaintext
```

Example:

```text
%PARSER-5-CFGLOG_LOGGEDCMD: User:admin logged command:hostname R1
```

Plain text is convenient for ordinary syslog monitoring and manual troubleshooting.

### XML Notifications

```text
R1(config-archive-log-cfg)# notify syslog contenttype xml
```

XML provides a structured representation of configuration change information.

This format can be useful for management applications that process configuration change events programmatically.

For conventional syslog monitoring, plain text is generally sufficient.

## Sending Configuration Change Notifications to a Remote Syslog Server

The `notify syslog` command does not specify a remote syslog server.

It passes configuration change notifications to the ordinary system logging process.

Remote syslog destinations are configured independently.

Consider the following topology:

```text
+----------------+          +----------------+
|       R1       |----------| Syslog Server  |
+----------------+          +----------------+
 192.168.1.1                 192.168.1.100
```

Configure the configuration logger on R1:

```text
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# logging enable
R1(config-archive-log-cfg)# logging size 500
R1(config-archive-log-cfg)# hidekeys
R1(config-archive-log-cfg)# notify syslog
R1(config-archive-log-cfg)# exit
R1(config-archive)# exit
```

Configure remote syslog:

```text
R1(config)# logging host 192.168.1.100
R1(config)# logging trap notifications
R1(config)# logging source-interface GigabitEthernet1
```

Configure syslog timestamps:

```text
R1(config)# service timestamps log datetime msec show-timezone
```

Configuration change notifications can now be transmitted to the remote syslog server.

The remote logging threshold of `notifications` permits severity levels 0 through 5.

If the remote logging threshold is changed to `warnings`, severity level 5 configuration change notifications are excluded.

```text
R1(config)# logging trap warnings
```

However, configuration commands continue to be recorded in the dedicated configuration log.

The remote logging severity threshold does not control the operation of the configuration logger itself.

For more information about remote syslog configuration, see [Syslog Messages, Severity Levels, and Remote Syslog](operational/syslog.md).

## Logging Configuration Changes Locally

Configuration change notifications can also be stored in the ordinary system logging buffer.

For example:

```text
R1(config)# logging buffered 65536 notifications
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# logging enable
R1(config-archive-log-cfg)# notify syslog
```

Configuration activity can now produce two separate records:

1. An entry in the configuration log.
2. A corresponding syslog message in the system logging buffer.

Display the configuration log:

```text
R1# show archive log config all
```

Display configuration change messages in the ordinary logging buffer:

```text
R1# show logging | include CFGLOG_LOGGEDCMD
```

These commands retrieve information from different sources.

The first command retrieves entries maintained by the configuration logger.

The second command retrieves syslog messages retained in the ordinary logging buffer.

### Configuration Log vs. System Logging Buffer

| Characteristic | Configuration Log | System Logging Buffer |
|---|---|---|
| Enabled by | `logging enable` under `archive log config` | `logging buffered` |
| Size specified in | Entries | Bytes |
| Primary content | Configuration commands | System logging messages |
| Severity filtering | Not applicable | Supported |
| Requires `notify syslog` to record configuration commands | No | Yes, for per-command configuration logger notifications |
| Verification | `show archive log config all` | `show logging` |
| Ordinary storage | Volatile memory | Volatile memory |

The two buffers have independent capacities and retention behavior.

For example, a large number of routing protocol syslog messages might overwrite configuration change notifications in the ordinary system logging buffer.

These routing protocol messages do not consume entries in the dedicated configuration log.

## Filtering Configuration Change Syslog Messages

Logging discriminators can filter configuration change notifications in the same way that they filter other syslog messages.

For example, configure a discriminator that permits only messages with the `CFGLOG_LOGGEDCMD` mnemonic:

```text
R1(config)# logging discriminator CONFIG-CHANGES mnemonics includes CFGLOG_LOGGEDCMD
```

Associate the discriminator with a remote syslog server:

```text
R1(config)# logging host 192.168.1.100 discriminator CONFIG-CHANGES
R1(config)# logging trap notifications
```

The discriminator permits configuration command notifications while excluding messages with other mnemonics from the associated destination.

Alternatively, configure a discriminator that suppresses configuration command notifications:

```text
R1(config)# logging discriminator NO-CONFIG-CHANGES mnemonics drops CFGLOG_LOGGEDCMD
```

Logging discriminators operate on syslog messages after they have been generated.

They do not prevent the configuration logger from recording the corresponding configuration commands in its dedicated configuration log.

## Verifying Configuration Change Logging

### Displaying the Running Configuration

The configuration logger settings can be displayed using:

```text
R1# show running-config | section ^archive
```

Example:

```text
archive
 log config
  logging enable
  logging size 500
  notify syslog contenttype plaintext
  hidekeys
```

This command verifies the configured settings, rather than displaying the recorded configuration commands.

### Displaying All Configuration Log Entries

The following command displays all retained configuration log entries:

```text
R1# show archive log config all
```

Illustrative output:

```text
R1# show archive log config all
 idx   sess           user@line       Logged command
    1     1           admin@console   logging enable
    2     1           admin@console   logging size 500
    3     1           admin@console   hidekeys
    4     1           admin@console   notify syslog
    5     2           admin@vty0      interface Loopback100
    6     2           admin@vty0      ip address 10.100.100.1 255.255.255.255
    7     2           admin@vty0      description MANAGEMENT
    8     3           admin@vty0      interface Loopback100
    9     3           admin@vty0      no description
```

The significant fields are:

| Field | Description |
|---|---|
| `idx` | Configuration log record number |
| `sess` | Configuration logger session identifier |
| `user@line` | Username and terminal line associated with the command |
| `Logged command` | Recorded configuration command |

Multiple commands executed during the same configuration session can share the same session identifier.

A new configuration session can receive a different session identifier even if the same administrator uses the same terminal line.

The configuration logger session identifier is not necessarily the same as the VTY line number.

### Displaying a Specific Configuration Log Entry

Specify a record number to display an individual entry.

```text
R1# show archive log config 6
```

Example:

```text
 idx   sess           user@line       Logged command
    6     2           admin@vty0      ip address 10.100.100.1 255.255.255.255
```

### Displaying a Range of Configuration Log Entries

Specify a starting and ending record number.

```text
R1# show archive log config 5 7
```

Example:

```text
 idx   sess           user@line       Logged command
    5     2           admin@vty0      interface Loopback100
    6     2           admin@vty0      ip address 10.100.100.1 255.255.255.255
    7     2           admin@vty0      description MANAGEMENT
```

This is useful when investigating a particular sequence of configuration changes.

### Filtering by User

On supported IOS XE releases, configuration log entries can be selected by username.

For example:

```text
R1# show archive log config user admin 1 1000
```

The configuration log can also be filtered using ordinary CLI output filtering.

```text
R1# show archive log config all | include admin@vty0
```

The output filter does not modify the contents of the configuration log.

### Provisioning Output

The `provisioning` keyword displays configuration log entries in a configuration-oriented format rather than the default tabular format.

```text
R1# show archive log config all provisioning
```

Illustrative output:

```text
archive
 log config
  logging enable
  logging size 500
  hidekeys
  notify syslog
interface Loopback100
 ip address 10.100.100.1 255.255.255.255
 description MANAGEMENT
interface Loopback100
 no description
```

This format includes configuration mode context where required.

It can be useful for reviewing or reproducing a sequence of configuration commands.

However, it is not equivalent to a complete running configuration.

For example:

- Commands executed before configuration logging was enabled are not included.
- Older entries might have been overwritten.
- Sensitive arguments might have been masked.
- Some methods of modifying the configuration are not recorded.
- Commands that depend on existing configuration might not work on another device.

Do not treat provisioning output as a complete configuration backup.

### XML Output

On supported releases, configuration log entries can be displayed in XML format.

```text
R1# show archive log config all contenttype xml
```

Unlike the ordinary tabular display, XML output can expose additional structured information, including absolute timestamps associated with recorded commands.

This command changes the display format of the configuration log.

It does not enable XML-format syslog notifications.

Compare the following commands:

| Command | Purpose |
|---|---|
| `show archive log config all contenttype xml` | Displays retained configuration log entries in XML format |
| `notify syslog contenttype xml` | Configures configuration change syslog notifications to use XML |

### Configuration Log Statistics

The following command displays configuration logger statistics:

```text
R1# show archive log config statistics
```

Illustrative output:

```text
Config Log Session Info:
   Number of sessions being tracked: 3
   Memory being held: 4800 bytes
   Total memory allocated for session tracking: 4800 bytes
   Total memory freed from session tracking: 0 bytes
Config Log log-queue Info:
   Number of entries in the log-queue: 9
   Memory being held in the log-queue: 2100 bytes
   Total memory allocated for log entries: 2100 bytes
   Total memory freed from log entries:: 0 bytes
```

The statistics provide information about:

- Configuration sessions being tracked.
- Memory allocated for session tracking.
- The number of retained configuration log entries.
- Memory allocated for configuration log entries.

The number of entries in the log queue represents the current number of retained records, rather than the total number of commands recorded since the feature was enabled.

## Configuration Change Logging and User Identification

The configuration logger associates commands with the user identity available to IOS XE.

For example:

```text
admin@console
admin@vty0
operator@vty1
```

If an administrator accesses the device without individual username-based authentication, the configuration logger might identify the session using a generic identifier.

For example:

```text
console@console
```

Individual user authentication improves the usefulness of configuration logging.

For example, configure local authentication:

```text
R1(config)# username ADMIN1 privilege 15 secret Admin1Password
R1(config)# username ADMIN2 privilege 15 secret Admin2Password
R1(config)# line vty 0 4
R1(config-line)# login local
```

Commands executed by ADMIN1 and ADMIN2 can then be associated with their respective user identities.

An external AAA server is not required for this functionality.

However, centralized AAA authentication can improve consistency and accountability across multiple network devices.

Shared administrative accounts reduce the ability to identify the individual responsible for a configuration change.

## Configuration Change Logging and Timestamps

The configuration logger maintains time information associated with logged commands.

However, the default output of `show archive log config all` typically does not include a timestamp column.

For convenient human-readable timestamp information, enable syslog notifications and configure system logging timestamps.

```text
R1(config)# service timestamps log datetime year msec localtime show-timezone
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# notify syslog
```

Ensure that the logging buffer permits severity level 5:

```text
R1(config)# logging buffered 65536 notifications
```

Display timestamped configuration change notifications:

```text
R1# show logging | include CFGLOG_LOGGEDCMD
```

Example:

```text
Dec 1 2026 08:15:20.123 JST: %PARSER-5-CFGLOG_LOGGEDCMD: User:admin logged command:interface Loopback100
Dec 1 2026 08:15:22.456 JST: %PARSER-5-CFGLOG_LOGGEDCMD: User:admin logged command:description MANAGEMENT
```

Accurate device time is important when correlating configuration changes with network events.

NTP should generally be used to synchronize device clocks.

For more information, see [4.3.c (iii) Timestamps](timestamps.md).

## Clearing Configuration Log Entries

Cisco documents two methods of removing existing entries from the conventional configuration log:

- Reducing the configuration log size.
- Disabling and reenabling configuration logging.

### Reducing and Restoring the Configuration Log Size

Reduce the configuration log size to one entry:

```text
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# logging size 1
```

This causes all but the most recent retained entry to be removed.

Restore the desired configuration log size:

```text
R1(config-archive-log-cfg)# logging size 500
```

Previously deleted entries are not recovered.

Because the configuration commands used to modify the logger can themselves be logged, new entries might already exist after this operation.

### Disabling and Reenabling Configuration Logging

The following command disables configuration logging:

```text
R1(config-archive-log-cfg)# no logging enable
```

Disabling the configuration logger also purges its existing records.

To resume configuration logging:

```text
R1(config-archive-log-cfg)# logging enable
```

This starts recording configuration commands again.

New entries can appear immediately after logging is reenabled.

Disabling configuration logging is therefore not a method of temporarily pausing the logger while preserving its existing history.

### Clearing the Ordinary System Logging Buffer

The following command clears the ordinary system logging buffer:

```text
R1# clear logging
```

This command does not clear the dedicated configuration log.

Similarly, purging the dedicated configuration log does not remove previously generated configuration change syslog messages from the ordinary system logging buffer or remote syslog servers.

## Disabling Configuration Change Syslog Notifications

Syslog notifications can be disabled without disabling configuration logging.

```text
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# no notify syslog
```

After this command:

- The configuration logger continues recording supported configuration commands.
- Per-command configuration logger syslog notifications are disabled.
- Previously retained configuration log entries remain available.
- Other ordinary system logging messages continue to operate according to their respective configuration.

For example, ordinary `%SYS-5-CONFIG_I` messages can still be generated.

Compare the following commands:

| Command | Effect |
|---|---|
| `no notify syslog` | Disables configuration logger syslog notifications |
| `no logging enable` | Disables configuration logging and purges existing configuration log entries |
| `no logging buffered` | Disables ordinary buffered system logging |
| `clear logging` | Clears the ordinary system logging buffer |

## Configuration Logger Persistence

The conventional configuration log is maintained in volatile memory.

Saving the running configuration does not save the contents of the ordinary configuration log.

For example:

```text
R1# copy running-config startup-config
```

This saves the configuration logger settings as part of the startup configuration, but does not preserve the ordinary configuration log entries.

Following a reload, the configuration logger can resume operation if its configuration was saved.

However, previously retained volatile records are lost.

Remote syslog is therefore useful for retaining configuration change history independently of the device.

### Configuration Logger Persistency

Some Cisco IOS and IOS XE platforms support a separate **Configuration Logger Persistency** feature.

Where supported, it provides commands such as:

```text
R1(config-archive-log-cfg)# logging persistent auto
```

Or:

```text
R1(config-archive-log-cfg)# logging persistent manual
```

Automatic mode saves configuration commands to the supported persistent storage mechanism automatically.

Manual mode requires an explicit save operation:

```text
R1# archive log config persistent save
```

Persisted configuration commands can be displayed using:

```text
R1# show archive log config persistent
```

The feature can also support replaying persisted configuration commands following a reload.

```text
R1(config-archive-log-cfg)# logging persistent reload
```

This is not merely a logging retention option. It can affect the running configuration restored after a reload.

Support, storage requirements, and available options vary by platform and software release.

Do not confuse configuration logger persistency with ordinary persistent system logging.

| Configuration Context | Command | Purpose |
|---|---|---|
| Global configuration | `logging persistent` | Stores ordinary syslog messages in nonvolatile storage |
| Configuration change logger configuration | `logging persistent auto` | Automatically persists configuration commands using the supported configuration logger mechanism |

For conventional configuration auditing, remote syslog collection is generally sufficient.

## Configuration Change Logging vs. Configuration Archiving

Configuration change logging and configuration archiving are both configured within the `archive` configuration hierarchy.

However, they serve different purposes.

### Configuration Change Logging

```text
archive
 log config
  logging enable
  logging size 500
  hidekeys
  notify syslog
```

This configuration records individual configuration commands and associated administrative information.

### Configuration Archiving

```text
archive
 path bootflash:/CONFIG-BACKUP
 maximum 10
 write-memory
 time-period 1440
```

This configuration specifies a configuration archive location and enables automatic configuration snapshots.

In this example:

- Up to 10 configuration archive files are retained.
- A configuration archive is created when the configuration is saved using the applicable save operation.
- A configuration archive is created periodically every 1440 minutes.

An archive can also be created manually:

```text
R1# archive config
```

Display available configuration archives:

```text
R1# show archive
```

### Comparison

| Characteristic | Configuration Change Logging | Configuration Archiving |
|---|---|---|
| Stores individual configuration commands | Yes | No |
| Stores configuration snapshots | No | Yes |
| Associates commands with usernames | Yes | Not on a per-command basis |
| Primary purpose | Auditing | Backup and restoration |
| Requires an archive path | No | Yes |
| Supports configuration rollback using archived snapshots | No | Yes |
| Primary verification command | `show archive log config all` | `show archive` |

The two features can be enabled independently or used together.

## Configuration Change Logging vs. AAA Command Accounting

AAA command accounting provides another mechanism for recording administrative activity.

For example, AAA command accounting can record privileged EXEC commands executed by administrators, in addition to configuration commands.

A typical TACACS+ command accounting configuration is:

```text
R1(config)# aaa accounting commands 15 default start-stop group tacacs+
```

This example assumes that AAA and the TACACS+ server configuration are already established.

Configuration change logging and AAA command accounting are complementary features.

| Characteristic | Configuration Change Logging | AAA Command Accounting |
|---|---|---|
| Primary purpose | Record configuration commands | Account for command execution |
| Records ordinary EXEC commands | Not normally | Yes, according to accounting configuration |
| Records configuration commands | Yes | Yes, according to accounting configuration |
| Maintains dedicated local command history | Yes | Not through the configuration logger |
| Supports remote reporting | Syslog | Typically TACACS+ |
| Requires an external AAA server | No | Typically |
| Configuration hierarchy | `archive log config` | `aaa accounting commands` |

Configuration logging is not a complete replacement for AAA command accounting.

For example:

```text
R1# show running-config
R1# clear ip bgp *
R1# reload
```

These commands can have operational or security significance even though they are not ordinary configuration commands.

AAA command accounting can provide visibility into such activity.

## Configuration Change Notifications via SNMP

Configuration change events can also be reported using SNMP notifications.

For example:

```text
R1(config)# snmp-server enable traps config
```

This enables supported SNMP configuration notifications.

A suitable SNMP notification receiver must also be configured.

SNMP configuration notifications are independent of the `archive log config` feature.

On platforms that support these notifications, a network management system can use them to detect configuration activity and initiate additional operations, such as retrieving the running configuration.

They should not be assumed to provide the same detailed per-command history as configuration change logging.

## Practical Configuration Exercise

Configure R1 to satisfy the following requirements:

- Record individual configuration commands.
- Retain a maximum of 500 configuration log entries.
- Suppress recognized sensitive password and key information.
- Generate plain-text syslog notifications for configuration commands.
- Retain the notifications in a 65,536-byte system logging buffer.
- Send the notifications to a remote syslog server at `192.168.1.100`.
- Include millisecond-resolution timestamps in syslog messages.

### Step 1: Configure the System Logging Destinations

```text
R1(config)# logging buffered 65536 notifications
R1(config)# logging host 192.168.1.100
R1(config)# logging trap notifications
R1(config)# service timestamps log datetime msec show-timezone
```

### Step 2: Configure the Configuration Logger

```text
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# logging size 500
R1(config-archive-log-cfg)# hidekeys
R1(config-archive-log-cfg)# logging enable
R1(config-archive-log-cfg)# notify syslog contenttype plaintext
R1(config-archive-log-cfg)# end
```

### Step 3: Generate Configuration Changes

Configure a loopback interface:

```text
R1(config)# interface Loopback100
R1(config-if)# ip address 10.100.100.1 255.255.255.255
R1(config-if)# description CONFIG-LOGGER-TEST
R1(config-if)# end
```

Enter configuration mode again and modify the description:

```text
R1(config)# interface Loopback100
R1(config-if)# description UPDATED-DESCRIPTION
R1(config-if)# end
```

### Step 4: Verify the Configuration Log

```text
R1# show archive log config all
```

Verify that the configuration commands associated with Loopback100 appear in the configuration log.

Examine the session identifiers associated with the two configuration sessions.

### Step 5: Verify Syslog Notifications

```text
R1# show logging | include CFGLOG_LOGGEDCMD
```

Verify that individual configuration command notifications appear in the ordinary logging buffer.

If a remote syslog server is available, verify that it receives the same configuration change notifications.

### Step 6: Test Sensitive Information Masking

Configure a temporary local user:

```text
R1(config)# username LOGTEST secret TestPassword123
R1(config)# end
```

Display the associated configuration log entries:

```text
R1# show archive log config all | include LOGTEST
```

Display the associated syslog messages:

```text
R1# show logging | include LOGTEST
```

Verify that the supported sensitive password information is masked.

Remove the temporary user:

```text
R1(config)# no username LOGTEST
```

### Step 7: Test Logging Severity Independence

Modify the ordinary system logging thresholds to exclude severity level 5.

```text
R1(config)# logging buffered 65536 warnings
R1(config)# logging trap warnings
```

Generate another configuration change:

```text
R1(config)# interface Loopback100
R1(config-if)# description SEVERITY-TEST
R1(config-if)# end
```

Display the configuration log:

```text
R1# show archive log config all
```

The configuration command should still appear.

Display the ordinary system logging buffer:

```text
R1# show logging | include SEVERITY-TEST
```

The corresponding severity level 5 notification should not have been retained in the ordinary logging buffer.

Restore the previous thresholds:

```text
R1(config)# logging buffered 65536 notifications
R1(config)# logging trap notifications
```

### Step 8: Disable Syslog Notifications

```text
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# no notify syslog
R1(config-archive-log-cfg)# end
```

Generate another configuration change:

```text
R1(config)# interface Loopback100
R1(config-if)# description LOCAL-LOG-ONLY
R1(config-if)# end
```

Verify that the command is present in the dedicated configuration log:

```text
R1# show archive log config all
```

Verify that a corresponding per-command syslog notification was not generated:

```text
R1# show logging | include LOCAL-LOG-ONLY
```

Restore syslog notifications:

```text
R1(config)# archive
R1(config-archive)# log config
R1(config-archive-log-cfg)# notify syslog
```

## Common Troubleshooting Issues

| Symptom | Possible Cause |
|---|---|
| No configuration commands appear in the configuration log | `logging enable` is not configured |
| Older configuration commands are missing | The configuration log reached its maximum size |
| Older entries disappeared after changing the log size | The configured maximum was reduced |
| Configuration history disappeared after disabling logging | `no logging enable` purges existing records |
| Configuration commands are logged but no per-command syslog messages appear | `notify syslog` is not configured |
| Configuration commands are logged but notifications do not reach the remote server | Remote syslog configuration or connectivity problem |
| Remote syslog receives errors but not configuration change notifications | The severity threshold excludes level 5 |
| Only some syslog destinations receive configuration change notifications | Different severity thresholds or logging discriminators |
| Sensitive password information appears in configuration logs | `hidekeys` was not enabled or the information was not recognized as sensitive |
| Configuration log entries do not identify individual administrators | Shared accounts or insufficient user identification |
| Show commands do not appear in the configuration log | Ordinary EXEC commands are outside the conventional logger's scope |
| Commands loaded from a file are missing | Bulk configuration operations are not necessarily logged individually |
| Configuration log timestamps are not visible | The default tabular output does not normally display timestamps |
| Configuration log entries disappeared following a reload | The conventional configuration log is volatile |
| Configuration history remains after `clear logging` | The configuration log and system logging buffer are independent |

## Configuration and Verification Commands

| Command | Purpose |
|---|---|
| `archive` | Enters archive configuration mode |
| `log config` | Enters configuration change logger configuration mode |
| `logging enable` | Enables configuration change logging |
| `logging size 500` | Configures the maximum number of retained configuration log entries |
| `hidekeys` | Suppresses recognized sensitive password and key information |
| `notify syslog` | Enables configuration change syslog notifications |
| `notify syslog contenttype plaintext` | Enables plain-text notifications |
| `notify syslog contenttype xml` | Enables XML-format notifications |
| `no notify syslog` | Disables configuration change syslog notifications without disabling configuration logging |
| `no logging enable` | Disables configuration logging and purges existing configuration log entries |
| `show archive log config all` | Displays all retained configuration log entries |
| `show archive log config 5` | Displays configuration log entry 5 |
| `show archive log config 5 10` | Displays configuration log entries 5 through 10 |
| `show archive log config all provisioning` | Displays configuration log entries in configuration-oriented format |
| `show archive log config all contenttype xml` | Displays configuration log entries in XML format |
| `show archive log config statistics` | Displays configuration logger memory and entry statistics |
| `show logging \| include CFGLOG_LOGGEDCMD` | Displays retained configuration change syslog notifications |
| `show running-config \| section ^archive` | Displays the archive and configuration logger settings |

## Key Concepts

- Configuration change logging records individual configuration commands and associated administrative information.
- Configuration change logging is disabled by default.
- The configuration logger is configured within the `archive log config` configuration hierarchy.
- The `logging enable` command enables configuration change logging.
- Configuration logging does not require an archive path, an external syslog server, or AAA command accounting.
- The configuration log is separate from the ordinary system logging buffer.
- Configuration log capacity is specified in entries rather than bytes.
- The default configuration log size is 100 entries.
- The conventional configuration log supports a maximum of 1000 entries.
- When the configuration log becomes full, older entries are overwritten.
- Reducing the configuration log size can immediately purge older records.
- The `hidekeys` command suppresses recognized sensitive information in configuration log entries.
- The `notify syslog` command enables configuration change syslog notifications.
- Configuration change logging can operate without syslog notifications.
- Configuration change syslog notifications typically use the `%PARSER-5-CFGLOG_LOGGEDCMD` message identifier.
- Configuration change syslog notifications typically have severity level 5.
- Ordinary logging destination severity thresholds do not control the dedicated configuration log.
- Logging discriminators can filter configuration change syslog notifications without affecting the dedicated configuration log.
- The `show archive log config all` command displays retained configuration log entries.
- The `provisioning` keyword displays logged commands in configuration-oriented format.
- The `statistics` keyword displays configuration logger memory usage and entry statistics.
- The `no notify syslog` command disables syslog notifications without disabling configuration logging.
- The `no logging enable` command disables configuration logging and purges its existing records.
- The `clear logging` command does not clear the dedicated configuration log.
- The conventional configuration log is volatile.
- Saving the running configuration does not preserve ordinary configuration log entries.
- Configuration logger persistency is a separate, platform-dependent feature.
- Configuration change logging is distinct from configuration archiving and AAA command accounting.
- Configuration change logging does not provide a comprehensive record of all administrative activity.
- Remote syslog collection and individual user authentication improve configuration change auditing.

## References

- [Cisco IOS XE 17.x: Configuration Change Notification and Logging](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_cm-config-logger-0.html)
- [Cisco IOS XE 17.x: Configuration Logger Persistency](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_cm-config-logger-per-0.html)
- [Cisco IOS XE Software Hardening Guide](https://sec.cloudapps.cisco.com/security/center/resources/IOS_XE_hardening)
- [Cisco IOS Configuration Fundamentals Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/fundamentals/command/cf_command_ref/show_through_show_fm_summary.html)