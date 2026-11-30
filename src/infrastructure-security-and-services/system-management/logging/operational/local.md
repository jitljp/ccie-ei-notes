# Local Logging and Logging Destinations

Cisco IOS XE supports several mechanisms for displaying and storing logging messages locally.

Local logging does not require an external syslog server or network connectivity to a management station.

The primary local logging destinations are:

| Destination | Command | Purpose |
|---|---|---|
| Console | `logging console` | Displays messages on the console terminal |
| Monitor | `logging monitor` | Displays messages in terminal monitoring sessions |
| Buffered | `logging buffered` | Stores messages in RAM |
| Persistent | `logging persistent` | Stores messages in nonvolatile storage |
| History | `logging history` | Maintains a history table of syslog messages |

Each destination can be configured independently, allowing administrators to control where messages are displayed and stored.

## Logging Process

By default, the IOS XE logging process is enabled.

The logging process receives system messages and debug output and distributes them to configured logging destinations.

```text
             System Messages
                    +
               Debug Output
                    |
             Logging Process
                    |
    +---------+-----+-----+---------+
    |         |           |         |
 Console   Monitor      Buffer    History
                          |
                     Persistent
                       Storage
```

Remote syslog servers can also receive messages from the logging process.

The logging process allows messages to be distributed asynchronously relative to the processes that generated them.

The following command enables the logging process:

```text
R1(config)# logging on
```

The following command disables the logging process:

```text
R1(config)# no logging on
```

Disabling the logging process has an important consequence: messages are sent directly to the console rather than being distributed through the logging process.

Therefore, `no logging on` should not be used to suppress console logging.

To disable console logging while retaining the logging process and other logging destinations, use:

```text
R1(config)# no logging console
```

## Severity Thresholds

Logging destinations can be configured with independent severity thresholds.

IOS XE supports eight severity levels:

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

A configured severity threshold permits messages with the specified severity level and all lower numerical severity levels.

For example:

```text
R1(config)# logging console warnings
R1(config)# logging monitor informational
R1(config)# logging buffered debugging
```

The resulting thresholds are:

| Destination | Threshold | Permitted Levels |
|---|---|---|
| Console | Warnings (4) | 0-4 |
| Monitor | Informational (6) | 0-6 |
| Buffer | Debugging (7) | 0-7 |

Consider the following message:

```text
%LINEPROTO-5-UPDOWN: Line protocol on Interface Loopback0, changed state to down
```

This message has a severity level of 5.

It is eligible for monitor logging and buffered logging, but not console logging.

Severity levels can be specified using either their numerical values or keywords.

For example, the following commands are equivalent:

```text
R1(config)# logging console warnings
R1(config)# logging console 4
```

Configuring a severity threshold of 7 permits debug output but does not enable any debug functions.

## Console Logging

Console logging displays messages on the device's console terminal.

Unlike monitor logging, console logging does not require the administrator to enable terminal monitoring in the session.

Console logging is particularly useful when:

- Initially configuring a device.
- Troubleshooting problems that prevent remote access.
- Investigating device startup and initialization.
- Performing maintenance through an out-of-band console connection.

### Configuration

Console logging is configured using the following command:

```text
logging console [severity-level]
```

For example:

```text
R1(config)# logging console informational
```

This configuration permits messages with severity levels 0 through 6 to be displayed on the console.

To permit only errors and more severe messages:

```text
R1(config)# logging console errors
```

Console logging is normally enabled with a severity threshold of debugging (7) by default.

### Disabling Console Logging

Console logging can be disabled using:

```text
R1(config)# no logging console
```

This command disables only the console logging destination.

It does not:

- Disable the logging process.
- Disable monitor logging.
- Disable buffered logging.
- Disable remote syslog.
- Disable active debug functions.
- Prevent normal CLI command output from being displayed.

To reenable console logging:

```text
R1(config)# logging console
```

A specific severity threshold can also be configured when reenabling console logging.

```text
R1(config)# logging console notifications
```

### Console Logging Performance

Console logging can negatively affect device performance, particularly when large quantities of logging or debugging output are generated.

For example, a physical serial console operating at 9600 baud has limited output capacity.

Generating messages faster than they can be displayed can result in additional device processing overhead and dropped messages.

For this reason, console logging is often disabled or configured with a restrictive severity threshold on production devices.

Buffered logging and remote syslog can be used to retain messages without displaying them on the console.

## Monitor Logging

Monitor logging displays logging messages in terminal sessions, such as SSH and Telnet sessions.

Unlike console logging, monitor logging must be enabled both globally and within the individual terminal session.

```text
              Logging Process
                     |
              logging monitor
                     |
          +----------+----------+
          |                     |
      VTY Session 1         VTY Session 2
      terminal monitor      Monitoring disabled
          |                     |
     Receives messages      No messages
```

The global monitor logging configuration determines which messages are eligible for monitor logging.

The terminal monitoring state determines whether an individual session receives those messages.

### Global Configuration

Monitor logging is configured using:

```text
logging monitor [severity-level]
```

For example:

```text
R1(config)# logging monitor informational
```

This command permits messages with severity levels 0 through 6 to be displayed in terminal monitoring sessions.

To permit debug output:

```text
R1(config)# logging monitor debugging
```

However, these commands do not automatically enable terminal monitoring in active VTY sessions.

### Enabling Terminal Monitoring

Terminal monitoring is enabled in privileged EXEC mode:

```text
R1# terminal monitor
```

This command enables the display of logging messages in the current terminal session.

For example, after enabling terminal monitoring, shutting down an interface might cause the following message to be displayed:

```text
*Nov 30 10:15:01.417: %LINK-5-CHANGED: Interface GigabitEthernet1, changed state to administratively down
```

The `terminal monitor` command:

- Affects only the current terminal session.
- Does not modify the running configuration.
- Does not affect other terminal sessions.
- Does not modify the global monitor logging severity threshold.
- Does not display historical messages from the logging buffer.
- Does not enable debug functions.

Terminal monitoring must be enabled again when a new remote terminal session is established.

### Disabling Terminal Monitoring

Terminal monitoring can be disabled in the current session using:

```text
R1# terminal no monitor
```

This command does not affect other terminal monitoring sessions.

To disable monitor logging globally:

```text
R1(config)# no logging monitor
```

The distinction between these commands is important.

| Command | Scope |
|---|---|
| `logging monitor` | Enables monitor logging globally |
| `no logging monitor` | Disables monitor logging globally |
| `terminal monitor` | Enables monitoring in the current session |
| `terminal no monitor` | Disables monitoring in the current session |

For a remote terminal session to receive a logging message, all of the following conditions must be satisfied:

- Monitor logging is globally enabled.
- The global severity threshold permits the message.
- Terminal monitoring is enabled in the session.
- Any additional applicable filters permit the message.

### Verification

Global monitor logging settings can be verified using:

```text
R1# show logging
```

For example:

```text
    Monitor logging: level debugging, 15 messages logged
```

The current terminal session's settings can be displayed using:

```text
R1# show terminal
```

The `show logging` command displays the global logging configuration, whereas `show terminal` displays settings associated with the current terminal session.

## Buffered Logging

Buffered logging stores logging messages in a circular buffer in RAM.

Unlike console and monitor logging, buffered logging allows administrators to review messages generated before they established a management session.

```text
              Logging Process
                     |
              Logging Buffer
          +---------------------+
 Oldest   | Message 1           |
          | Message 2           |
          | Message 3           |
 Newest   | Message 4           |
          +---------------------+
                     |
               show logging
```

When the logging buffer becomes full, older messages are overwritten to make space for newer messages.

Because the logging buffer is stored in volatile memory, its contents are lost when the device reloads.

### Configuration

Buffered logging is configured using:

```text
logging buffered [buffer-size] [severity-level]
```

The `buffer-size` argument specifies the size of the buffer in bytes.

For example:

```text
R1(config)# logging buffered 65536 informational
```

This command configures:

- A 65,536-byte (64 KiB) logging buffer.
- A severity threshold of informational (6).

To configure a 1 MiB buffer that also stores debug output:

```text
R1(config)# logging buffered 1048576 debugging
```

Buffered logging can also be configured without explicitly specifying a buffer size.

```text
R1(config)# logging buffered warnings
```

The default buffer size and whether buffered logging is enabled by default vary by platform.

Verify the current buffer settings using `show logging`.

### Resizing the Logging Buffer

The logging buffer can be resized by entering the `logging buffered` command with a new buffer size.

For example:

```text
R1(config)# logging buffered 131072 debugging
```

This command configures a 128 KiB logging buffer.

When the buffer is resized, the existing buffer is released and a new buffer is allocated.

Consequently, resizing the logging buffer can cause existing buffered messages to be lost.

A larger buffer allows more messages to be retained, but consumes additional RAM.

The buffer size should be selected based on factors such as:

- Available memory.
- Expected logging frequency.
- Required message retention.
- Whether extensive debugging is performed.

### Viewing Buffered Messages

The contents of the logging buffer can be displayed using:

```text
R1# show logging
```

The following is an illustrative example:

```text
R1# show logging
Syslog logging: enabled

    Console logging: disabled
    Monitor logging: level informational, 8 messages logged
    Buffer logging:  level debugging, 14 messages logged
    Trap logging: level informational, 0 message lines logged

Log Buffer (65536 bytes):

*Nov 30 10:15:01.417: %LINK-5-CHANGED: Interface GigabitEthernet1, changed state to administratively down
*Nov 30 10:15:02.419: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1, changed state to down
```

Buffered messages are displayed from oldest to newest.

The output also includes information about the logging process, configured logging destinations, severity thresholds, and logging statistics.

### Filtering Buffered Messages

IOS XE output filtering can be used to display only messages relevant to a particular troubleshooting task.

For example, to display OSPF-related messages:

```text
R1# show logging | include OSPF
```

To display interface-related messages:

```text
R1# show logging | include GigabitEthernet1
```

To display messages associated with interface state changes:

```text
R1# show logging | include UPDOWN
```

To display the contents of the logging buffer without most of the preceding logging status information:

```text
R1# show logging | begin Log Buffer
```

Output filtering does not modify the contents of the logging buffer.

It only controls which portions of the command output are displayed.

### Clearing the Logging Buffer

The logging buffer can be cleared using:

```text
R1# clear logging
Clear logging buffer [confirm]
```

This command removes existing messages from the RAM-based logging buffer.

It does not disable buffered logging.

New messages continue to be stored according to the configured severity threshold.

It also does not clear messages that have already been transmitted to a remote syslog server or written to persistent storage.

Clearing the logging buffer is useful when performing controlled troubleshooting exercises because previously generated messages can be removed before collecting new output.

### Disabling Buffered Logging

Buffered logging can be disabled using:

```text
R1(config)# no logging buffered
```

This command disables the RAM-based logging destination.

To restore the platform's default buffered logging configuration:

```text
R1(config)# default logging buffered
```

The distinction between clearing, disabling, and resetting buffered logging is summarized below.

| Command | Effect |
|---|---|
| `clear logging` | Clears existing buffered messages |
| `no logging buffered` | Disables buffered logging |
| `default logging buffered` | Restores the default buffered logging configuration |

## Persistent Logging

Buffered logging stores messages in RAM, which means the messages are lost when the device reloads.

**Persistent logging** allows messages to be written to nonvolatile storage.

Depending on the platform, persistent logging can use storage locations such as:

- Bootflash.
- Flash memory.
- Hard disks.

Persistent logging is particularly useful when investigating:

- Unexpected device reloads.
- Software crashes.
- Hardware failures.
- Intermittent problems that require long-term monitoring.

### Relationship Between Buffered and Persistent Logging

Persistent logging uses the buffered logging mechanism.

```text
             Logging Process
                    |
             Logging Buffer
                 (RAM)
                    |
             Persistent Log
            (Bootflash/Disk)
```

Buffered logging must be enabled before persistent logging can be enabled.

The buffered logging severity threshold determines which messages are eligible to be written to persistent storage.

Persistent logging is not an independent logging destination with its own severity threshold.

### Configuration

The following example configures buffered logging and persistent logging:

```text
R1(config)# logging buffered 1048576 informational
R1(config)# logging persistent url bootflash:/syslog size 10485760 filesize 1048576
```

The options in the `logging persistent` command are:

| Option | Purpose |
|---|---|
| `url` | Specifies the storage location |
| `size` | Specifies the total storage space allocated to persistent log files |
| `filesize` | Specifies the maximum size of an individual log file |

In this example:

- Log messages are buffered in a 1 MiB RAM buffer.
- Messages with severity levels 0 through 6 are eligible for buffered and persistent logging.
- Persistent log files are stored in `bootflash:/syslog`.
- The total allocated persistent logging storage is 10 MiB.
- Each individual log file has a maximum size of 1 MiB.

The total allocated storage size is distinct from the size of an individual log file.

### Log File Rotation

Persistent logging uses multiple log files rather than allowing a single file to grow indefinitely.

When the current log file reaches its configured maximum size, a new log file is created.

```text
bootflash:/syslog/

  Log File 1   (Oldest)
  Log File 2
  Log File 3
  Log File 4   (Newest)
```

Older log files can be removed as necessary to remain within the configured storage allocation.

This provides a mechanism for retaining recent logging information without consuming unlimited storage space.

Persistent logging does not guarantee indefinite retention of all generated messages.

### Persistent Logging Options

Some IOS XE platforms support additional persistent logging options.

| Option | Purpose |
|---|---|
| `immediate` | Writes messages to persistent storage as they are received |
| `batch` | Configures the batching of messages written to storage |
| `protected` | Protects persistent log files from certain deletion operations |
| `threshold` | Configures a storage utilization threshold |
| `notify` | Enables notifications associated with persistent logging |

Support for these options varies by platform and software release.

Use contextual CLI help to determine which options are available.

```text
R1(config)# logging persistent ?
```

Without immediate writing, messages that have not yet been written from RAM to nonvolatile storage can be lost during an unexpected power failure or crash.

Therefore, persistent logging does not necessarily guarantee that every message generated immediately before a failure will survive.

### Verification

Persistent logging configuration can be verified using:

```text
R1# show logging
```

The configured persistent logging parameters can also be displayed using:

```text
R1# show running-config | include logging persistent
```

To display available file systems:

```text
R1# show file systems
```

To display the persistent log files:

```text
R1# dir bootflash:/syslog
```

Individual log files can be viewed using the `more` command.

```text
R1# more bootflash:/syslog/<filename>
```

Replace `<filename>` with the name of an existing log file.

Persistent log files can also be copied to external servers using supported file transfer mechanisms.

### Disabling Persistent Logging

Persistent logging can be disabled using:

```text
R1(config)# no logging persistent
```

This disables persistent logging without disabling buffered logging.

Existing persistent log files can be managed separately using the device's file system commands.

### Persistent Logging Considerations

Persistent logging has several limitations:

- It consumes local storage space.
- Frequent writes can increase storage utilization and write activity.
- Older files can be deleted during log rotation.
- Messages not yet written to storage can be lost during unexpected failures.
- Log files can become inaccessible if the device or its storage fails.

Persistent logging complements remote syslog rather than replacing it.

## File Logging

Some IOS XE platforms also support logging directly to a specified file using the `logging file` command.

For example:

```text
R1(config)# logging file flash:system.log
```

Unlike the persistent logging mechanism described previously, this command explicitly identifies a logging file.

Supported platforms can provide additional options for configuring the file size and severity threshold.

```text
R1(config)# logging file ?
```

The `logging file` and `logging persistent` commands are distinct logging mechanisms.

Availability and supported parameters vary by platform.

## Logging History

IOS XE maintains a separate syslog history table that is associated with SNMP syslog notification functionality.

The history table is distinct from the standard RAM-based logging buffer.

It allows recent syslog messages to be retained in a form accessible through the CISCO-SYSLOG-MIB.

This is useful because SNMP traps are not acknowledged and might not reach their intended recipient.

### Severity Threshold

The severity threshold for the logging history table is configured using:

```text
logging history severity-level
```

For example:

```text
R1(config)# logging history notifications
```

This command permits messages with severity levels 0 through 5 to be stored in the history table.

The history severity threshold also controls which syslog messages are eligible for associated SNMP notifications.

The default history severity threshold is typically warnings (4).

### History Table Size

The number of messages retained in the history table is configured using:

```text
logging history size number
```

For example:

```text
R1(config)# logging history size 100
```

This command configures the history table to retain up to 100 messages.

Unlike the standard logging buffer, whose size is specified in bytes, the logging history size is specified as a number of message entries.

When the history table becomes full, the oldest entry is removed to accommodate a new entry.

### Verification

The history table and associated statistics can be displayed using:

```text
R1# show logging history
```

The global logging configuration can also be displayed using:

```text
R1# show logging
```

### SNMP Syslog Notifications

Syslog messages can be reported to an SNMP notification receiver.

For example:

```text
R1(config)# logging history notifications
R1(config)# logging history size 100
R1(config)# snmp-server enable traps syslog
```

The `snmp-server enable traps syslog` command enables syslog-related SNMP notifications.

An appropriate SNMP notification recipient must also be configured.

Configuring the logging history table does not automatically configure an SNMP notification recipient.

Similarly, configuring an SNMP notification recipient does not automatically enable syslog-related SNMP notifications.

### Logging History vs. Buffered Logging

| Feature | Logging History | Buffered Logging |
|---|---|---|
| Configuration command | `logging history` | `logging buffered` |
| Size unit | Number of messages | Bytes |
| Primary purpose | Syslog history and SNMP integration | Local troubleshooting and message retention |
| Verification | `show logging history` | `show logging` |
| Severity threshold | Independent | Independent |
| Storage | Volatile memory | Volatile memory |

The history table can retain messages even if SNMP syslog notifications are not enabled.

## Synchronous Logging

Logging messages are generated asynchronously relative to interactive CLI activity.

Consequently, a logging message can appear while an administrator is typing a command.

For example:

```text
R1(config)# interface Gigabit
*Nov 30 10:15:02.419: %LINEPROTO-5-UPDOWN: Line protocol on Interface Loopback0, changed state to down
Ethernet1
```

Although the partially entered command is still present in the CLI input buffer, the logging message disrupts its visual presentation.

**Synchronous logging** improves the presentation of unsolicited messages and interactive CLI output.

It allows the device to redisplay the CLI prompt and partially entered command after displaying an unsolicited message.

### Configuration

Synchronous logging is configured in line configuration mode.

For example, to enable synchronous logging on the console:

```text
R1(config)# line console 0
R1(config-line)# logging synchronous
```

To enable synchronous logging on VTY lines:

```text
R1(config)# line vty 0 15
R1(config-line)# logging synchronous
```

The range of available VTY lines varies by platform.

### Operation

With synchronous logging enabled, the previous example might appear as follows:

```text
R1(config)# interface Gigabit
*Nov 30 10:15:02.419: %LINEPROTO-5-UPDOWN: Line protocol on Interface Loopback0, changed state to down
R1(config)# interface GigabitEthernet1
```

The device redisplays the command prompt and the partially entered command after displaying the unsolicited message.

This allows the administrator to continue entering the command without losing track of the input.

The `logging synchronous` command does not:

- Enable console logging.
- Enable monitor logging.
- Enable terminal monitoring.
- Modify logging destination severity thresholds.
- Enable or disable debug functions.
- Prevent logging messages from being generated.

It controls the presentation and queuing of unsolicited output on the configured line.

### Synchronous Logging Severity Level

The `logging synchronous` command supports an optional severity level.

```text
logging synchronous [level {severity-level | all}] [limit number-of-lines]
```

The `level` keyword specifies the severity threshold for messages that can bypass synchronous handling and be displayed asynchronously.

More severe messages can therefore be displayed immediately rather than waiting behind solicited output.

For example:

```text
R1(config)# line console 0
R1(config-line)# logging synchronous level 3
```

Messages with severity levels 0 through 3 can be displayed asynchronously.

Less severe messages are subject to synchronous handling.

If no severity level is specified, the default is 2.

The severity level configured under `logging synchronous` is not a logging destination severity threshold.

For example:

```text
R1(config)# logging console warnings
R1(config)# line console 0
R1(config-line)# logging synchronous level 2
```

In this example:

- Severity levels 0 through 4 are eligible for console logging.
- Severity levels 0 through 2 can bypass synchronous handling.
- Severity levels 3 and 4 are subject to synchronous handling.
- Severity levels 5 through 7 are excluded from console logging entirely.

### Synchronous Logging Queue Limit

The `limit` keyword specifies the number of buffer lines that can be queued for the terminal.

For example:

```text
R1(config)# line console 0
R1(config-line)# logging synchronous limit 100
```

This command allows up to 100 buffer lines to be queued.

Once the queue limit is reached, additional unsolicited messages can be dropped from the terminal output.

The default queue limit is 20 lines.

This limit is independent of the size of the standard logging buffer.

A message dropped from synchronous terminal output can still be retained in the logging buffer or delivered to another logging destination.

### Disabling Synchronous Logging

Synchronous logging can be disabled using:

```text
R1(config)# line console 0
R1(config-line)# no logging synchronous
```

Disabling synchronous logging does not disable console logging.

It restores the normal asynchronous presentation of unsolicited messages.

## Logging Discriminators and Local Destinations

A logging severity threshold filters messages based on severity alone.

A **logging discriminator** allows more granular filtering based on additional message characteristics.

For example, a discriminator can suppress messages with a particular mnemonic while permitting other messages of the same severity.

```text
R1(config)# logging discriminator NO-UPDOWN mnemonics drops UPDOWN
R1(config)# logging buffered discriminator NO-UPDOWN 65536 informational
```

In this example:

- The `NO-UPDOWN` discriminator drops messages whose mnemonic matches `UPDOWN`.
- The discriminator is associated with buffered logging.
- The logging buffer retains its configured severity threshold of informational (6).

A message must satisfy both the severity threshold and the discriminator's filtering criteria to be stored in the buffer.

Applying a discriminator to buffered logging does not automatically apply it to console logging, monitor logging, or remote syslog.

Logging discriminators are covered in more detail in the syslog page.

## Configuration Example

Consider the following operational requirements for R1:

- Disable console logging.
- Permit all severity levels in terminal monitoring sessions.
- Configure a 256 KiB logging buffer.
- Store messages with severity levels 0 through 6 in the logging buffer.
- Retain up to 50 messages in the logging history table.
- Store messages with severity levels 0 through 4 in the history table.
- Enable synchronous logging on console and VTY lines.

The following configuration satisfies these requirements:

```text
R1(config)# logging on
R1(config)# no logging console
R1(config)# logging monitor debugging
R1(config)# logging buffered 262144 informational
R1(config)# logging history warnings
R1(config)# logging history size 50
R1(config)# line console 0
R1(config-line)# logging synchronous
R1(config-line)# exit
R1(config)# line vty 0 15
R1(config-line)# logging synchronous
```

To receive logging messages within an SSH session:

```text
R1# terminal monitor
```

The resulting message distribution is summarized below.

| Severity | Console | Monitor | Buffer | History |
|---|---|---|---|---|
| 0-4 | No | Yes | Yes | Yes |
| 5-6 | No | Yes | Yes | No |
| 7 | No | Yes | No | No |

Monitor logging assumes terminal monitoring is enabled in the receiving session.

Debug output can be viewed in terminal monitoring sessions but is not retained in the logging buffer because its severity threshold is informational (6).

## Practical Verification Exercise

The following exercise demonstrates the independence of local logging destinations and severity thresholds.

### Step 1: Configure Logging Destinations

```text
R1(config)# logging on
R1(config)# logging console warnings
R1(config)# logging monitor debugging
R1(config)# logging buffered 65536 debugging
```

### Step 2: Create a Loopback Interface

```text
R1(config)# interface Loopback100
R1(config-if)# ip address 192.0.2.100 255.255.255.255
R1(config-if)# no shutdown
R1(config-if)# end
```

Use a dedicated loopback interface that is not used by any routing protocol or other network service.

### Step 3: Clear the Logging Buffer

```text
R1# clear logging
Clear logging buffer [confirm]
```

### Step 4: Enable Terminal Monitoring

From an SSH or Telnet session:

```text
R1# terminal monitor
```

### Step 5: Generate Logging Messages

Shut down the loopback interface:

```text
R1# configure terminal
R1(config)# interface Loopback100
R1(config-if)# shutdown
```

Depending on the platform, the shutdown operation generates interface-related logging messages such as:

```text
%LINK-5-CHANGED: Interface Loopback100, changed state to administratively down
%LINEPROTO-5-UPDOWN: Line protocol on Interface Loopback100, changed state to down
```

Both example messages have a severity level of 5.

Therefore:

- They are excluded from console logging because its severity threshold is 4.
- They are eligible for monitor logging because its severity threshold is 7.
- They are stored in the logging buffer because its severity threshold is 7.

Verify the buffered messages:

```text
R1# show logging | include Loopback100
```

### Step 6: Disable Terminal Monitoring

From the remote terminal session:

```text
R1# terminal no monitor
```

Reenable the loopback interface:

```text
R1# configure terminal
R1(config)# interface Loopback100
R1(config-if)# no shutdown
R1(config-if)# end
```

The resulting messages are no longer displayed through monitor logging in the current session.

However, they continue to be stored in the logging buffer.

```text
R1# show logging | include Loopback100
```

This demonstrates that disabling terminal monitoring does not disable buffered logging.

### Step 7: Test Severity Filtering

Configure the logging buffer to permit only warnings and more severe messages.

```text
R1(config)# logging buffered warnings
```

Clear the existing logging buffer:

```text
R1# clear logging
Clear logging buffer [confirm]
```

Shut down the loopback interface again:

```text
R1# configure terminal
R1(config)# interface Loopback100
R1(config-if)# shutdown
R1(config-if)# end
```

Verify the logging buffer:

```text
R1# show logging | include Loopback100
```

Severity level 5 messages are excluded from the buffer because its severity threshold is now 4.

The absence of these messages from the buffer does not mean that the messages were not generated.

It means that the logging destination's severity threshold excluded them.

## Default Logging Settings

Logging defaults vary across IOS and IOS XE platforms.

Common defaults include:

| Setting | Common Default |
|---|---|
| Logging process | Enabled |
| Console logging | Enabled |
| Console severity | Debugging (7) |
| Monitor severity | Debugging (7) |
| Terminal monitoring in VTY sessions | Disabled |
| Buffered logging | Platform-dependent |
| Logging buffer size | Platform-dependent |
| Persistent logging | Disabled |
| History severity | Warnings (4) |
| History size | 1 message |
| Synchronous logging | Disabled |
| Synchronous logging severity | 2 |
| Synchronous logging queue limit | 20 lines |

Do not assume that all IOS XE platforms use the same logging defaults.

Use `show logging` to verify the current operational settings.

The following command can also be useful for inspecting configuration statements that are normally omitted because they use default values:

```text
R1# show running-config all | include logging
```

## Verification Commands

| Command | Purpose |
|---|---|
| `show logging` | Displays logging settings, statistics, and buffered messages |
| `show logging history` | Displays the logging history table and statistics |
| `show logging discriminator` | Displays configured logging discriminators |
| `show terminal` | Displays current terminal session settings |
| `show line` | Displays terminal line information |
| `show running-config \| include logging` | Displays logging configuration statements |
| `show running-config all \| include logging` | Includes logging statements using default values |
| `show running-config \| section line` | Displays line configuration, including synchronous logging |
| `show file systems` | Displays available file systems |
| `dir bootflash:/syslog` | Displays files in an example persistent logging directory |
| `more bootflash:/syslog/<filename>` | Displays an individual persistent log file |
| `clear logging` | Clears the RAM-based logging buffer |

## Troubleshooting

| Symptom | Possible Cause |
|---|---|
| No logging messages appear on the console | Console logging is disabled or its severity threshold excludes the messages |
| No logging messages appear in an SSH session | Terminal monitoring is disabled, monitor logging is disabled, or the severity threshold excludes the messages |
| Messages continue to appear after `no logging on` | Messages are being sent directly to the console |
| Messages appear on the console but not in the buffer | Buffered logging is disabled or its filters exclude the messages |
| System messages appear but debug output does not | The required debug function is disabled or the logging destination excludes severity level 7 |
| Older buffered messages are missing | The circular buffer has overwritten them |
| Buffered messages disappear after resizing the buffer | A new logging buffer has been allocated |
| Buffered messages disappear after a reload | Buffered logging uses volatile memory |
| Persistent logging cannot be enabled | Buffered logging is disabled or the storage location is unavailable |
| Persistent log files are missing | Log rotation, insufficient storage, or unsupported configuration |
| Log messages interrupt CLI input | Synchronous logging is disabled |
| Some messages are missing from terminal output | Severity filtering, discriminator filtering, or terminal queue limits |
| History table entries are missing | The history severity threshold excludes them or the table has overwritten older entries |

## Key Concepts

- Local logging does not require an external syslog server.
- The logging process distributes messages to configured logging destinations.
- Each logging destination can have an independent severity threshold.
- Disabling the logging process with `no logging on` causes messages to be sent directly to the console.
- Use `no logging console` to disable console logging without disabling the logging process.
- Console logging does not require terminal monitoring.
- Monitor logging requires both global monitor logging and per-session terminal monitoring.
- The `terminal monitor` command affects only the current terminal session.
- The `terminal no monitor` command does not disable monitor logging globally.
- Buffered logging stores messages in a circular RAM buffer.
- The logging buffer size is specified in bytes.
- Resizing the logging buffer can cause existing messages to be lost.
- The `clear logging` command clears the logging buffer without disabling buffered logging.
- Persistent logging stores messages in nonvolatile storage.
- Buffered logging must be enabled before persistent logging can be enabled.
- Persistent logging inherits the buffered logging severity threshold.
- The `size` keyword specifies the total persistent logging storage allocation.
- The `filesize` keyword specifies the maximum size of an individual persistent log file.
- Persistent logging can rotate log files to remain within the configured storage allocation.
- The logging history table is separate from the standard logging buffer.
- The logging history size is specified in number of messages, not bytes.
- Logging history is associated with SNMP syslog notification functionality.
- The `logging synchronous` command controls the presentation and queuing of unsolicited messages on a terminal line.
- Synchronous logging does not enable or disable logging destinations.
- The synchronous logging severity level is distinct from a logging destination's severity threshold.
- Logging discriminators provide additional message filtering beyond severity thresholds.
- Disabling a logging destination does not disable active debug functions.
- Logging defaults and persistent storage capabilities vary by platform.