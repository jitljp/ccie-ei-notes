# Configuration Archiving and Rollback

**Configuration archiving** allows IOS XE to maintain snapshots of the device's running configuration.

Archived configurations can be used for:

- Maintaining configuration backups.
- Comparing current and previous configurations.
- Identifying configuration changes.
- Restoring a previous configuration.
- Recovering from unsuccessful configuration changes.

IOS XE also supports **configuration replacement** and **configuration rollback**, which allow the running configuration to be restored to a previous state without reloading the device.

## Configuration Archiving vs. Configuration Change Logging

Both features are configured within the `archive` configuration hierarchy, but they serve different purposes.

| Feature | Configuration Archiving | Configuration Change Logging |
|---|---|---|
| Stored information | Configuration snapshots | Individual configuration commands |
| Primary purpose | Backup and restoration | Auditing |
| Identifies who executed individual commands | No | Yes |
| Storage location | Configured filesystem | Configuration log in memory |
| Supports configuration replacement | Yes | No |
| Requires an archive path | Yes | No |
| Verification command | `show archive` | `show archive log config all` |

The two features operate independently and can be used together.

For more information about configuration change logging, see [4.3.c (ii) Configuration Change Notification and Logging](configuration-changes.md).

## Configuration Archive Architecture

Configuration archiving stores copies of the running configuration at specified points in time.

```text
                  Running Configuration
                           |
                    Configuration
                       Archive
                           |
             +-------------+-------------+
             |             |             |
          CONFIG-1      CONFIG-2      CONFIG-3
             |             |             |
          Version 1     Version 2     Version 3
```

Each archived configuration represents a configuration snapshot rather than a list of changes relative to the previous snapshot.

Consequently, an archived configuration can be used independently of earlier archive files.

Configuration archives can be created:

- Manually.
- Automatically at periodic intervals.
- Automatically when the running configuration is saved.

## Configuring the Archive Path

The `path` command specifies the storage location and filename prefix for archived configurations.

```text
R1(config)# archive
R1(config-archive)# path bootflash:/CONFIG
```

In this example, configuration archives are stored in bootflash using `CONFIG` as the filename prefix.

IOS XE automatically appends a version identifier to the filename.

For example:

```text
bootflash:/CONFIG-1
bootflash:/CONFIG-2
bootflash:/CONFIG-3
```

The exact filenames can vary by software release and filesystem.

An archive path must be configured before configuration archives can be created.

### Supported Storage Locations

Configuration archives can be stored on supported local and remote filesystems.

Examples include:

| Filesystem | Description |
|---|---|
| `flash:` | Local flash storage |
| `bootflash:` | Local bootflash storage |
| `disk0:` | Local disk storage |
| `ftp:` | Remote FTP server |
| `tftp:` | Remote TFTP server |
| `scp:` | Remote SCP server, where supported |

Available filesystems depend on the device and software release.

Display the available filesystems:

```text
R1# show file systems
```

Local storage is convenient for configuration rollback because it does not depend on network connectivity to retrieve the replacement configuration.

Remote storage provides protection against the loss or failure of the device's local storage.

### Using a Directory

Configuration archives can be stored in a dedicated directory.

Create the directory:

```text
R1# mkdir bootflash:/archives
```

Configure the archive path:

```text
R1(config)# archive
R1(config-archive)# path bootflash:/archives/CONFIG
```

Example filenames:

```text
bootflash:/archives/CONFIG-1
bootflash:/archives/CONFIG-2
```

The destination directory should exist before attempting to create an archive.

### Dynamic Filenames

The archive path supports special variables that can be substituted when archive files are created.

| Variable | Substitution |
|---|---|
| `$h` | Device hostname |
| `$t` | Date and time |

For example:

```text
R1(config)# archive
R1(config-archive)# path bootflash:/archives/$h-$t
```

The generated filename includes the hostname and timestamp, in addition to the automatically generated version identifier.

Including the hostname is particularly useful when multiple devices store configuration archives on a centralized server.

Including the timestamp makes it easier to identify when an archive was created.

Accurate device time is important when using timestamp-based filenames.

## Maximum Number of Archived Configurations

The `maximum` command specifies the maximum number of configuration archive files retained by the archive mechanism.

```text
R1(config)# archive
R1(config-archive)# path bootflash:/CONFIG
R1(config-archive)# maximum 5
```

The conventional IOS XE configuration archive supports the following values:

| Parameter | Value |
|---|---|
| Default maximum | 10 |
| Minimum configurable maximum | 1 |
| Maximum configurable maximum | 14 |

The maximum is specified in configuration files, not bytes.

### Archive Rotation

When the configured maximum is reached, the oldest archive is deleted when a new archive is successfully created on a supported local writable filesystem.

For example, assume that `maximum 3` is configured.

```text
Before creating CONFIG-4:

CONFIG-1
CONFIG-2
CONFIG-3

After creating CONFIG-4:

CONFIG-2
CONFIG-3
CONFIG-4
```

The version identifier continues increasing as new archives are created.

The configured maximum determines how many archive files are retained, rather than the maximum version identifier.

Automatic deletion of older archives is intended for supported local writable filesystems.

Do not assume that IOS XE can automatically delete older archives stored on remote servers.

## Creating Configuration Archives

IOS XE supports three primary methods of creating configuration archives.

### Manual Configuration Archiving

The `archive config` privileged EXEC command creates a snapshot of the current running configuration.

```text
R1(config)# archive
R1(config-archive)# path bootflash:/CONFIG
R1(config-archive)# maximum 5
R1(config-archive)# end

R1# archive config
```

Display the configuration archive:

```text
R1# show archive
```

Illustrative output:

```text
The maximum archive configurations allowed is 5.
There are currently 1 archive configurations saved.
The next archive file will be named bootflash:/CONFIG-2
 Archive #  Name
   0
   1        bootflash:/CONFIG-1 <- Most Recent
   2
   3
   4
   5
```

The `archive config` command saves the running configuration to the configured archive location.

It does not save the running configuration to the startup configuration.

Compare the following commands:

| Command | Effect |
|---|---|
| `archive config` | Creates a configuration archive |
| `copy running-config startup-config` | Updates the startup configuration |

These are independent operations unless automatic save-triggered archiving is configured.

### Periodic Configuration Archiving

The `time-period` command enables periodic configuration archiving.

The interval is specified in minutes.

```text
R1(config)# archive
R1(config-archive)# path bootflash:/CONFIG
R1(config-archive)# time-period 60
```

In this example, IOS XE creates a configuration archive every 60 minutes.

The archived configuration is a snapshot of the running configuration at the time the archive is created.

It can therefore include configuration changes that have not been saved to the startup configuration.

Common examples include:

| Configuration | Archive Interval |
|---|---|
| `time-period 15` | 15 minutes |
| `time-period 60` | 1 hour |
| `time-period 720` | 12 hours |
| `time-period 1440` | 24 hours |

Periodic configuration archiving is disabled by default.

Disable periodic configuration archiving:

```text
R1(config-archive)# no time-period
```

Manual archiving remains available.

### Save-Triggered Configuration Archiving

The `write-memory` command under archive configuration mode enables automatic archiving when the running configuration is saved.

```text
R1(config)# archive
R1(config-archive)# path bootflash:/CONFIG
R1(config-archive)# write-memory
```

An archive is created when the running configuration is saved using supported save operations, such as:

```text
R1# write memory
```

Or:

```text
R1# copy running-config startup-config
```

With save-triggered archiving enabled, saving the running configuration performs two operations:

```text
              Running Configuration
                        |
               Save Configuration
                        |
              +---------+---------+
              |                   |
           Startup           Configuration
        Configuration           Archive
```

Save-triggered configuration archiving is disabled by default.

Disable it using:

```text
R1(config-archive)# no write-memory
```

This does not disable manual or periodic configuration archiving.

### Combining Archive Triggers

Manual, periodic, and save-triggered archiving can coexist.

For example:

```text
archive
 path bootflash:/CONFIG
 maximum 10
 write-memory
 time-period 1440
```

With this configuration:

- Up to 10 archive files are retained on the supported local filesystem.
- An archive is created when the running configuration is saved.
- An archive is created every 24 hours.
- Additional archives can be created manually using `archive config`.

All of these operations use the same configuration archive.

Frequent save-triggered archives can therefore cause older periodic archives to be removed sooner than expected.

## Verifying Configuration Archives

### Displaying Archive Settings

```text
R1# show running-config | section ^archive
```

Example:

```text
archive
 path bootflash:/CONFIG
 maximum 5
 write-memory
 time-period 60
```

### Displaying Archived Configurations

```text
R1# show archive
```

Illustrative output:

```text
The maximum archive configurations allowed is 5.
There are currently 3 archive configurations saved.
The next archive file will be named bootflash:/CONFIG-4
 Archive #  Name
   0
   1        bootflash:/CONFIG-1
   2        bootflash:/CONFIG-2
   3        bootflash:/CONFIG-3 <- Most Recent
   4
   5
```

The output identifies:

- The configured maximum number of archive files.
- The current number of archive files.
- The filename of the next archive.
- The available archive files.
- The most recent archive.

### Displaying Archive Files on the Filesystem

```text
R1# dir bootflash:
```

Alternatively, if a dedicated directory is used:

```text
R1# dir bootflash:/archives/
```

The contents of an individual configuration archive can be displayed using the `more` command.

```text
R1# more bootflash:/CONFIG-1
```

An archived configuration is a configuration file that can be accessed using ordinary supported filesystem operations.

Configuration archives can contain sensitive configuration information and should be protected appropriately.

## Comparing Configurations

IOS XE provides a **Contextual Configuration Diff Utility** that compares configuration files.

The `show archive config differences` command can compare:

- The running configuration and startup configuration.
- The running configuration and an archived configuration.
- The startup configuration and an archived configuration.
- Two archived configurations.
- Other configuration files accessible through supported filesystems.

Despite the command's location within the `show archive` command hierarchy, an archive path does not need to be configured merely to compare accessible configuration files.

### Comparing the Running and Startup Configurations

```text
R1# show archive config differences
```

When no filenames are specified, the running configuration and startup configuration are compared.

The following command explicitly specifies the same comparison:

```text
R1# show archive config differences running-config startup-config
```

This is useful for identifying differences between the current running configuration and the configuration saved for the next reload.

### Interpreting Configuration Differences

The order in which the two configuration files are specified is important.

```text
show archive config differences FILE1 FILE2
```

| Symbol | Meaning |
|---|---|
| `-` | The configuration line exists in FILE1 but not in FILE2 |
| `+` | The configuration line exists in FILE2 but not in FILE1 |
| `!` | Can identify changes in the position of order-sensitive configuration lines |

Conceptually, the output describes the differences associated with transitioning from FILE1 to FILE2.

For example, assume the following configurations.

Running configuration:

```text
interface Loopback100
 description NEW-DESCRIPTION
 ip address 10.100.100.1 255.255.255.255
```

Startup configuration:

```text
interface Loopback100
 description OLD-DESCRIPTION
 ip address 10.100.100.1 255.255.255.255
```

Compare the running configuration with the startup configuration:

```text
R1# show archive config differences running-config startup-config
```

Illustrative output:

```text
Contextual Config Diffs:
interface Loopback100
 -description NEW-DESCRIPTION
 +description OLD-DESCRIPTION
```

The `-` symbol identifies the description that exists only in the running configuration.

The `+` symbol identifies the description that exists only in the startup configuration.

Reverse the order of the files:

```text
R1# show archive config differences startup-config running-config
```

Illustrative output:

```text
Contextual Config Diffs:
interface Loopback100
 -description OLD-DESCRIPTION
 +description NEW-DESCRIPTION
```

The meanings of the symbols have not changed. The comparison direction has changed.

### Comparing the Running Configuration with an Archive

```text
R1# show archive config differences running-config bootflash:/CONFIG-1
```

This comparison can identify configuration differences that would need to be resolved to restore the archived configuration.

For example:

```text
Contextual Config Diffs:
interface Loopback100
 -description CURRENT
 +description ORIGINAL
```

This is useful before performing a configuration replacement.

The command does not modify the running configuration.

### Comparing Two Archived Configurations

```text
R1# show archive config differences bootflash:/CONFIG-1 bootflash:/CONFIG-2
```

This identifies differences between two historical configuration snapshots.

Configuration archiving does not directly identify the administrator responsible for the changes.

Configuration change logging or AAA command accounting can provide that additional information.

### Incremental Configuration Differences

The `show archive config incremental-diffs` command compares a specified configuration file with the running configuration.

```text
R1# show archive config incremental-diffs bootflash:/CONFIG-1
```

It identifies configuration lines from the specified file that are absent from the running configuration, including relevant configuration context.

For example, assume that the archived configuration contains the following statements:

```text
interface Loopback100
 description MANAGEMENT
 ip address 10.100.100.1 255.255.255.255
```

The running configuration contains the same interface and IP address, but does not contain the description.

The incremental difference output can resemble the following:

```text
interface Loopback100
 description MANAGEMENT
```

Compare the two mechanisms:

| Command | Purpose |
|---|---|
| `show archive config differences` | Displays differences between two configuration files |
| `show archive config incremental-diffs` | Identifies configuration lines in a specified file that are absent from the running configuration |

Incremental difference output is not necessarily sufficient to perform an exact configuration replacement because it does not identify all configuration statements that must be removed.

Neither command modifies the running configuration.

## Configuration Replacement

The `configure replace` command replaces the current running configuration with a specified configuration file.

For example:

```text
R1# configure replace bootflash:/CONFIG-1
```

IOS XE compares the current running configuration with the replacement configuration and attempts to make the running configuration match the replacement configuration.

Configuration replacement can involve:

- Adding configuration statements.
- Removing configuration statements.
- Modifying configuration statements.
- Reordering supported order-sensitive configuration statements.

A configuration archive is a convenient source of replacement configurations.

However, the replacement file does not need to have been created using `archive config`.

For example, a complete configuration file created manually using the `copy` command can also be used.

```text
R1# copy running-config bootflash:/MANUAL-BACKUP
R1# configure replace bootflash:/MANUAL-BACKUP
```

The replacement file should contain a complete IOS XE configuration rather than a partial configuration snippet.

## Configuration Replacement vs. Configuration Merging

Copying a configuration file into the running configuration and replacing the running configuration are different operations.

### Configuration Merging

```text
R1# copy bootflash:/CONFIG-1 running-config
```

This operation merges the specified configuration with the existing running configuration.

Configuration statements in the source file are processed and applied to the running configuration.

Existing configuration statements that are absent from the source file are not automatically removed.

### Configuration Replacement

```text
R1# configure replace bootflash:/CONFIG-1
```

This operation attempts to make the running configuration match the replacement configuration.

Existing configuration statements that are absent from the replacement file are removed where supported.

### Example

Assume the archived configuration contains:

```text
interface Loopback100
 ip address 10.100.100.1 255.255.255.255
!
interface Loopback200
 ip address 10.200.200.1 255.255.255.255
```

The running configuration contains:

```text
interface Loopback100
 ip address 10.100.100.1 255.255.255.255
!
interface Loopback200
 ip address 10.200.200.1 255.255.255.255
!
interface Loopback300
 ip address 10.30.30.1 255.255.255.255
```

If the archived configuration is merged into the running configuration:

```text
R1# copy bootflash:/CONFIG-1 running-config
```

Loopback300 remains configured because the archived configuration does not contain a command removing it.

If the archived configuration is used as a replacement:

```text
R1# configure replace bootflash:/CONFIG-1
```

Loopback300 is removed because it does not exist in the replacement configuration.

### Comparison

| Characteristic | Configuration Merge | Configuration Replace |
|---|---|---|
| Command | `copy SOURCE running-config` | `configure replace SOURCE` |
| Adds configuration statements | Yes | Yes |
| Modifies configuration statements | Yes | Yes |
| Automatically removes statements absent from the source | No | Yes, where supported |
| Processes the source configuration as CLI input | Yes | Applies calculated configuration differences |
| Suitable for applying partial configurations | Yes | No |
| Suitable for restoring a complete previous configuration | Limited | Yes |
| Requires a device reload | No | No |

A configuration merge can still remove configuration statements if the input explicitly contains appropriate `no` commands or if applying a new statement implicitly replaces an existing statement.

## Configuration Replacement Operation

Configuration replacement does not simply erase the running configuration and load the replacement file.

IOS XE calculates the differences between the two configurations and applies the necessary commands through the configuration parser.

```text
    Running Configuration      Replacement Configuration
                |                          |
                +------------+-------------+
                             |
                    Calculate Differences
                             |
                     Configuration Parser
                             |
                  Updated Running Configuration
```

Configuration statements that already match the replacement configuration generally do not need to be reapplied.

This reduces unnecessary disruption.

Some configuration changes have dependencies on other configuration statements.

IOS XE can therefore perform multiple passes through the calculated differences.

For example, removing a configuration object might require removing references to that object first.

Cisco documents a maximum of five passes for the conventional replacement algorithm.

Configuration replacement is not guaranteed to be nondisruptive.

Removing or modifying an interface, routing protocol, ACL, or other feature can affect network operation.

Additionally, not all configuration statements can necessarily be reversed successfully.

## Configuration Replacement Options

The `configure replace` command supports several optional keywords.

### force

By default, IOS XE can prompt the administrator to confirm a configuration replacement.

```text
R1# configure replace bootflash:/CONFIG-1
```

The `force` keyword suppresses the initial confirmation prompt.

```text
R1# configure replace bootflash:/CONFIG-1 force
```

The `force` keyword does not:

- Bypass configuration parser restrictions.
- Guarantee successful configuration replacement.
- Automatically save the resulting configuration.
- Confirm a timed configuration replacement.

It simply removes the initial interactive confirmation requirement.

### list

The `list` keyword displays the commands applied during the configuration replacement operation.

```text
R1# configure replace bootflash:/CONFIG-1 list
```

Illustrative output:

```text
!Pass 1
no interface Loopback300
interface Loopback100
 description MANAGEMENT
end

Total number of passes: 1
Rollback Done
```

This is useful for observing how IOS XE transforms the running configuration into the replacement configuration.

The `list` keyword does not perform a dry run.

The configuration replacement is actually performed.

To inspect differences without applying them, use:

```text
R1# show archive config differences running-config bootflash:/CONFIG-1
```

### nolock

By default, IOS XE locks the running configuration against concurrent configuration changes during the replacement operation.

The `nolock` keyword disables this locking behavior.

```text
R1# configure replace bootflash:/CONFIG-1 nolock
```

This allows other configuration activity during the replacement operation.

Concurrent configuration changes can interfere with the replacement process.

Consequently, the default locking behavior should generally be retained.

### revert trigger error

The `revert trigger error` option requests that IOS XE restore the original configuration if an error occurs during the configuration replacement.

```text
R1# configure replace bootflash:/CONFIG-1 revert trigger error
```

This provides an additional safeguard when applying a replacement configuration.

However, it does not guarantee successful recovery from every possible configuration error or operational failure.

### Summary of Replacement Options

| Keyword | Purpose |
|---|---|
| `force` | Suppresses the initial confirmation prompt |
| `list` | Displays commands applied during replacement |
| `nolock` | Disables configuration locking during replacement |
| `revert trigger error` | Requests automatic reversion if an error occurs |
| `time MINUTES` | Requires confirmation within the specified interval |
| `revert trigger timer MINUTES` | Configures timed reversion |

Available options can vary by platform and software release.

## Configuration Rollback

**Configuration rollback** refers to restoring a previous configuration state.

For example, assume that R1 has the following configuration history:

```text
       Configuration A
              |
        Changes Applied
              |
       Configuration B
              |
        Changes Applied
              |
       Configuration C
        (Current State)
```

If Configuration B was previously archived, it can be restored using:

```text
R1# configure replace bootflash:/CONFIG-2
```

The resulting configuration history is conceptually:

```text
       Configuration A
              |
       Configuration B
              |
       Configuration C
              |
         Rollback to B
              |
       Configuration B
        (Current State)
```

Restoring an older configuration does not necessarily delete newer configuration archive files.

Configuration rollback modifies the running configuration.

It does not automatically modify the startup configuration.

If the restored configuration should survive a reload, save it:

```text
R1# copy running-config startup-config
```

## Timed Configuration Rollback

A configuration change can inadvertently interrupt management connectivity.

For example, an administrator accessing R1 through SSH might modify:

- An interface IP address.
- A management VRF.
- A routing protocol configuration.
- A VTY access class.
- An interface ACL.
- AAA authentication settings.

If the configuration change interrupts the SSH session, the administrator might be unable to correct the problem remotely.

**Configuration Rollback Confirmed Change** provides a safeguard against such situations.

The administrator performs a configuration operation and must explicitly confirm it within a specified period.

If confirmation is not received, IOS XE attempts to restore the configuration that existed before the operation.

```text
              Original Configuration
                         |
                Start Timed Change
                         |
              Modified Configuration
                         |
                Confirmation Timer
                         |
                +--------+--------+
                |                 |
             Confirmed       Not Confirmed
                |                 |
          Keep Modified      Restore Original
          Configuration       Configuration
```

A functioning configuration archive location is required for the timed rollback mechanism to save its recovery configuration.

For example:

```text
R1(config)# archive
R1(config-archive)# path bootflash:/CONFIG
```

Local storage is recommended because an incorrect configuration might also interrupt connectivity to a remote archive server.

## Timed Configuration Replacement

A configuration replacement can be performed with a confirmation timer.

```text
R1# configure replace bootflash:/CONFIG-1 time 5
```

The timer is specified in minutes.

In this example, IOS XE replaces the running configuration with the specified configuration file.

The administrator must confirm the replacement within five minutes.

### Confirming the Replacement

```text
R1# configure confirm
```

This cancels the pending automatic rollback and retains the current running configuration.

It does not save the running configuration to the startup configuration.

### Allowing the Timer to Expire

If the administrator does not execute `configure confirm` before the timer expires, IOS XE attempts to restore the running configuration that existed immediately before the replacement operation.

For example:

```text
Configuration A: bootflash:/CONFIG-1
Configuration B: Current running configuration
```

Execute:

```text
R1# configure replace bootflash:/CONFIG-1 time 5
```

The running configuration transitions from B to A.

If the timer expires without confirmation, the running configuration transitions back to B.

```text
          Configuration B
            (Original)
                 |
        configure replace
                 |
          Configuration A
                 |
           Timer Expires
                 |
          Configuration B
            (Restored)
```

The automatic rollback restores the pre-operation configuration, not the configuration specified in the replacement command.

### Alternative Timer Syntax

IOS XE also supports the following syntax on applicable releases:

```text
R1# configure replace bootflash:/CONFIG-1 revert trigger timer 5
```

This similarly configures a timed rollback trigger.

Error-based and timer-based rollback triggers can also be combined where supported:

```text
R1# configure replace bootflash:/CONFIG-1 revert trigger error timer 5
```

## Timed Configuration Changes

Timed rollback is not limited to configuration replacement.

The `configure terminal revert timer` command allows ordinary interactive configuration changes to be performed with a confirmation requirement.

```text
R1# configure terminal revert timer 5
```

IOS XE saves a recovery configuration and enters global configuration mode.

The administrator can then make configuration changes normally.

For example:

```text
R1# configure terminal revert timer 5
R1(config)# interface GigabitEthernet1
R1(config-if)# ip access-group MANAGEMENT-IN in
R1(config-if)# end
```

The administrator has five minutes to verify that the configuration changes are acceptable and confirm them.

```text
R1# configure confirm
```

If confirmation is not received before the timer expires, IOS XE attempts to restore the configuration that existed before `configure terminal revert timer` was executed.

### Operational Example

Consider an administrator remotely configuring an ACL on R1.

```text
+----------------+                     +----------------+
| Administrator  |-------- SSH --------|       R1       |
+----------------+                     +----------------+
```

If the ACL unintentionally blocks SSH, the administrator loses access to R1.

Without timed rollback, physical or out-of-band access might be required to correct the configuration.

With timed rollback:

```text
R1# configure terminal revert timer 5
```

The administrator applies the ACL.

If SSH connectivity is lost, the administrator cannot confirm the configuration.

After the timer expires, IOS XE attempts to restore the previous configuration, potentially restoring SSH connectivity.

This mechanism is particularly useful when performing remote changes that affect management connectivity.

### Timed Configuration Replacement vs. Timed Configuration Changes

| Command | Purpose |
|---|---|
| `configure replace FILE time 5` | Replaces the running configuration with a specified file and starts a confirmation timer |
| `configure terminal revert timer 5` | Enters global configuration mode and starts a confirmation timer |

Both mechanisms can be confirmed using:

```text
R1# configure confirm
```

Both mechanisms attempt to restore the pre-operation running configuration if the applicable confirmation timer expires.

## Managing a Pending Configuration Rollback

### Displaying the Rollback Timer

```text
R1# show archive config rollback timer
```

This command displays information about the active rollback timer.

It can be used to determine whether a timed rollback is pending and inspect its timer settings.

### Confirming Configuration Changes

```text
R1# configure confirm
```

This accepts the configuration changes and cancels the pending automatic rollback.

The current running configuration is retained.

### Immediately Triggering Rollback

```text
R1# configure revert now
```

This immediately initiates the pending rollback operation rather than waiting for the timer to expire.

It restores the saved pre-operation configuration, subject to successful execution of the rollback.

### Resetting the Rollback Timer

```text
R1# configure revert timer 10
```

This resets the pending rollback timer to 10 minutes.

It can be used when additional time is needed to verify the configuration changes.

### Idle Rollback Timer

Supported IOS XE releases also provide an idle timer option.

```text
R1# configure revert timer idle 10
```

The idle timer specifies the maximum permitted period of inactivity before rollback is triggered.

Unlike an absolute timer, the idle timer is based on inactivity rather than a fixed confirmation deadline measured from when the timer is set.

For predictable remote configuration changes, an absolute timer is generally preferable.

### Summary

| Command | Effect |
|---|---|
| `configure confirm` | Retains the current configuration and cancels automatic rollback |
| `configure revert now` | Immediately initiates rollback |
| `configure revert timer 10` | Resets the rollback timer to 10 minutes |
| `configure revert timer idle 10` | Configures a 10-minute idle rollback timer |
| `show archive config rollback timer` | Displays rollback timer information |

## Configuration Confirmation vs. Configuration Saving

Confirming a configuration change and saving the running configuration are separate operations.

Consider the following commands:

```text
R1# configure confirm
```

```text
R1# copy running-config startup-config
```

| Command | Effect |
|---|---|
| `configure confirm` | Cancels the pending automatic rollback |
| `copy running-config startup-config` | Saves the running configuration for the next reload |

The recommended sequence when performing timed configuration changes is:

1. Start a timed configuration change.
2. Apply the required configuration.
3. Verify network operation.
4. Confirm the configuration.
5. Save the running configuration if appropriate.

For example:

```text
R1# configure terminal revert timer 5
R1(config)# interface Loopback100
R1(config-if)# description MANAGEMENT
R1(config-if)# end

R1# show running-config interface Loopback100
R1# configure confirm
R1# copy running-config startup-config
```

Avoid saving unverified configuration changes while a rollback is pending.

The rollback mechanism operates on the running configuration and should not be relied upon to restore an independently modified startup configuration.

## Timed Configuration Rollback vs. Scheduled Reload

The `reload in` command is another mechanism sometimes used as a safeguard when performing remote configuration changes.

```text
R1# reload in 10
```

The administrator performs configuration changes without saving them to the startup configuration.

If the changes are successful, the scheduled reload is canceled:

```text
R1# reload cancel
```

If the changes interrupt management connectivity, the device eventually reloads and loads the startup configuration.

However, this mechanism differs significantly from timed configuration rollback.

| Characteristic | Timed Configuration Rollback | Scheduled Reload |
|---|---|---|
| Recovery mechanism | Configuration replacement | Device reload |
| Recovery configuration | Pre-operation running configuration | Startup configuration |
| Requires device reload | No | Yes |
| Can preserve previously unsaved configuration | Yes | No |
| Confirmation command | `configure confirm` | `reload cancel` |
| Typical service disruption | Limited to affected configuration | Entire device reload |

Timed configuration rollback is generally preferable when supported because it does not require reloading the device.

However, configuration rollback can still fail or cause disruption.

Out-of-band management remains an important safeguard.

## Practical Configuration Exercise

This exercise demonstrates configuration archiving, configuration comparison, configuration replacement, and timed rollback.

A single IOS XE router is sufficient.

Use console or out-of-band access when experimenting with configuration replacement.

### Step 1: Configure the Configuration Archive

```text
R1(config)# archive
R1(config-archive)# path bootflash:/CONFIG
R1(config-archive)# maximum 5
R1(config-archive)# end
```

Periodic and save-triggered archiving are intentionally omitted so that archive creation can be controlled manually during the exercise.

### Step 2: Configure the Initial Configuration

```text
R1(config)# interface Loopback100
R1(config-if)# ip address 10.100.100.1 255.255.255.255
R1(config-if)# description ORIGINAL
R1(config-if)# end
```

Create a configuration archive:

```text
R1# archive config
```

Display the archive:

```text
R1# show archive
```

Record the filename of the archive just created.

The following examples assume the filename is `bootflash:/CONFIG-1`.

Substitute the actual filename if it differs.

### Step 3: Modify the Running Configuration

```text
R1(config)# interface Loopback100
R1(config-if)# description MODIFIED
R1(config-if)# exit
R1(config)# interface Loopback200
R1(config-if)# ip address 10.200.200.1 255.255.255.255
R1(config-if)# end
```

Create another configuration archive:

```text
R1# archive config
```

Assume this archive is named `bootflash:/CONFIG-2`.

### Step 4: Compare the Configurations

```text
R1# show archive config differences running-config bootflash:/CONFIG-1
```

The significant differences should include:

- The description of Loopback100.
- The existence of Loopback200.

Compare the two archives directly:

```text
R1# show archive config differences bootflash:/CONFIG-1 bootflash:/CONFIG-2
```

Observe how reversing the order of the files affects the meanings of the displayed differences.

### Step 5: Test Configuration Merging

Merge the original archive into the running configuration:

```text
R1# copy bootflash:/CONFIG-1 running-config
```

Verify Loopback100:

```text
R1# show running-config interface Loopback100
```

The description should be restored to `ORIGINAL`.

Verify Loopback200:

```text
R1# show running-config interface Loopback200
```

Loopback200 should still exist.

The merge operation did not automatically remove configuration statements absent from the source file.

### Step 6: Test Configuration Replacement

Replace the running configuration with the original archive:

```text
R1# configure replace bootflash:/CONFIG-1 list force
```

Verify the interfaces:

```text
R1# show ip interface brief
```

Verify Loopback100:

```text
R1# show running-config interface Loopback100
```

The description should be `ORIGINAL`.

Loopback200 should no longer exist.

Verify the configuration differences:

```text
R1# show archive config differences running-config bootflash:/CONFIG-1
```

Ideally, no relevant configuration differences remain.

Some automatically generated or platform-specific configuration differences might remain.

### Step 7: Test Timed Configuration Replacement

Replace the running configuration with the second archive using a two-minute confirmation timer:

```text
R1# configure replace bootflash:/CONFIG-2 time 2
```

Verify that Loopback200 exists again:

```text
R1# show ip interface brief
```

Verify the rollback timer:

```text
R1# show archive config rollback timer
```

Do not confirm the replacement.

Allow the timer to expire.

Verify the interfaces again:

```text
R1# show ip interface brief
```

Loopback200 should have been removed by the automatic rollback.

The configuration that existed before the timed replacement was restored.

### Step 8: Test Interactive Timed Configuration Changes

Start a timed configuration change:

```text
R1# configure terminal revert timer 2
```

Modify Loopback100:

```text
R1(config)# interface Loopback100
R1(config-if)# description TEMPORARY
R1(config-if)# end
```

Verify the configuration:

```text
R1# show running-config interface Loopback100
```

Immediately initiate the pending rollback:

```text
R1# configure revert now
```

Verify the configuration again:

```text
R1# show running-config interface Loopback100
```

The description should have been restored to `ORIGINAL`.

### Step 9: Test Configuration Confirmation

Start another timed configuration change:

```text
R1# configure terminal revert timer 2
```

Modify the interface description:

```text
R1(config)# interface Loopback100
R1(config-if)# description CONFIRMED
R1(config-if)# end
```

Confirm the changes:

```text
R1# configure confirm
```

Verify that no rollback remains pending:

```text
R1# show archive config rollback timer
```

The description should remain `CONFIRMED` even after the original confirmation interval has elapsed.

### Step 10: Enable Automatic Archiving

Configure save-triggered and periodic archiving:

```text
R1(config)# archive
R1(config-archive)# write-memory
R1(config-archive)# time-period 60
R1(config-archive)# end
```

Save the running configuration:

```text
R1# copy running-config startup-config
```

Verify that another archive has been created:

```text
R1# show archive
```

Note that timed rollback operations can also create recovery configuration files through the archive mechanism.

Do not assume that the only archive files present are those created manually during this exercise.

## Troubleshooting Configuration Archiving and Rollback

| Symptom | Possible Cause |
|---|---|
| `archive config` fails | No archive path is configured |
| Archive files cannot be created | Invalid path, missing directory, or insufficient storage |
| Older archives are missing | Archive rotation removed them |
| Remote archive files accumulate | Automatic deletion is not supported by the remote filesystem |
| Archives are not created periodically | `time-period` is not configured |
| Archives are not created when saving the configuration | `write-memory` is not configured |
| Archive filenames contain incorrect timestamps | Device clock is inaccurate |
| Configuration differences appear reversed | The files were specified in the opposite order |
| Unwanted configuration remains after restoring a backup | Configuration merging was used instead of replacement |
| Configuration replacement fails | Invalid replacement file, unsupported commands, or configuration dependencies |
| Timed rollback cannot be initiated | Recovery configuration cannot be saved |
| Configuration changes unexpectedly disappear | The confirmation timer expired |
| Configuration changes disappear after reloading | The running configuration was not saved |
| Management connectivity is lost during rollback | The restored configuration affects management connectivity |

Additional filesystem troubleshooting commands include:

```text
R1# show file systems
R1# dir bootflash:
R1# show archive
R1# show logging
```

On supported releases, additional configuration archive debugging commands include:

```text
R1# debug archive versioning
R1# debug archive config timestamp
R1# debug archive config differences
```

Disable debugging after collecting the required information:

```text
R1# undebug all
```

## Configuration and Verification Commands

| Command | Purpose |
|---|---|
| `archive` | Enters archive configuration mode |
| `path bootflash:/CONFIG` | Specifies the archive location and filename prefix |
| `maximum 5` | Configures the maximum number of retained archive files |
| `time-period 60` | Enables periodic archiving every 60 minutes |
| `write-memory` | Enables save-triggered configuration archiving |
| `no time-period` | Disables periodic archiving |
| `no write-memory` | Disables save-triggered archiving |
| `archive config` | Manually creates a configuration archive |
| `show archive` | Displays configuration archive information |
| `more bootflash:/CONFIG-1` | Displays the contents of an archive file |
| `show archive config differences` | Compares the running and startup configurations |
| `show archive config differences FILE1 FILE2` | Compares two configuration files |
| `show archive config incremental-diffs FILE` | Identifies configuration lines in a file that are absent from the running configuration |
| `configure replace FILE` | Replaces the running configuration with a specified configuration file |
| `configure replace FILE force` | Performs replacement without the initial confirmation prompt |
| `configure replace FILE list` | Performs replacement and displays the applied commands |
| `configure replace FILE revert trigger error` | Requests reversion if a replacement error occurs |
| `configure replace FILE time 5` | Performs replacement with a five-minute confirmation timer |
| `configure terminal revert timer 5` | Starts an interactive configuration change with a five-minute confirmation timer |
| `configure confirm` | Cancels pending automatic rollback and retains the current configuration |
| `configure revert now` | Immediately initiates the pending rollback |
| `configure revert timer 10` | Resets the rollback timer to 10 minutes |
| `show archive config rollback timer` | Displays rollback timer information |

## Key Concepts

- Configuration archiving stores configuration snapshots rather than individual configuration commands.
- Configuration archiving and configuration change logging are independent features.
- An archive path is required to create configuration archives.
- The `$h` variable represents the device hostname.
- The `$t` variable represents the date and time.
- The default maximum number of configuration archives is 10.
- The conventional configurable maximum is 14 archives.
- The oldest archive is automatically removed when the configured maximum is exceeded on a supported local writable filesystem.
- The `archive config` command manually creates a configuration archive.
- The `time-period` command enables periodic archiving.
- The `time-period` interval is specified in minutes.
- The `write-memory` command enables save-triggered archiving.
- Periodic and save-triggered archiving are disabled by default.
- Manual, periodic, and save-triggered archiving can coexist.
- The `show archive` command displays information about configuration archives.
- The `show archive config differences` command compares the running and startup configurations by default.
- A minus symbol in configuration difference output identifies a statement present only in the first file.
- A plus symbol identifies a statement present only in the second file.
- Copying a configuration file into the running configuration performs a configuration merge.
- The `configure replace` command attempts to make the running configuration match a replacement configuration file.
- Configuration replacement can remove configuration statements that are absent from the replacement file.
- Configuration replacement does not inherently require an archive file.
- Configuration replacement calculates and applies configuration differences.
- The conventional configuration replacement algorithm supports a maximum of five passes.
- The `force` keyword suppresses the initial replacement confirmation prompt.
- The `list` keyword displays commands applied during configuration replacement.
- The `list` keyword does not perform a dry run.
- Configuration replacement does not require a device reload.
- Configuration replacement is not guaranteed to be nondisruptive.
- Timed rollback restores the pre-operation running configuration if confirmation is not received.
- The `configure replace FILE time MINUTES` command performs a timed configuration replacement.
- The `configure terminal revert timer MINUTES` command allows ordinary configuration changes with a confirmation timer.
- The `configure confirm` command cancels the pending automatic rollback.
- The `configure revert now` command immediately initiates the pending rollback.
- The `show archive config rollback timer` command displays rollback timer information.
- Confirming configuration changes does not save the running configuration to the startup configuration.
- Timed configuration rollback is particularly useful when making remote configuration changes.

## References

- [Cisco IOS XE 17.x: Configuration Replace and Configuration Rollback](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_cm-config-rollback-0.html)
- [Cisco IOS XE 17.x: Configuration Rollback Confirmed Change](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/system-management/system-management/m_cm-config-rollback-confirmed-change.html)
- [Cisco IOS XE: Contextual Configuration Diff Utility](https://www.cisco.com/c/en/us/td/docs/ios/ios_xe/fundamentals/configuration/guide/TIPs_conversion/config_mgmt_xe_3s_Book/cf_config-diff_xe.html)
- [Cisco IOS Configuration Fundamentals Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/fundamentals/command/cf_command_ref/C_commands.html)