# Debug Commands and Conditional Debugging

**Debugging** provides detailed information about internal device operations that is not normally available through standard verification commands or system logging messages.

Debug commands can provide visibility into:

- Protocol packet exchanges.
- Neighbor establishment and state transitions.
- Routing protocol operations.
- Authentication and authorization processes.
- Packet processing and forwarding decisions.
- Tunnel establishment.
- Network service operation.
- Protocol errors and unexpected behavior.

Unlike ordinary system messages, most debug output is generated only when the corresponding debug function is enabled.

Debugging is particularly useful when standard `show` commands do not provide enough information to determine the cause of a problem.

## Show Commands vs. Debug Commands

Show commands and debug commands provide different types of operational information.

| Feature | Show Commands | Debug Commands |
|---|---|---|
| Primary purpose | Display current operational information | Observe internal device activity |
| Output generation | When the command is executed | As relevant events occur |
| Output duration | Normally ends when the command completes | Continues until debugging is disabled |
| Resource utilization | Generally lower | Potentially significant |
| Typical use | Verification and initial troubleshooting | Detailed troubleshooting |

For example:

```text
R1# show ip ospf neighbor
```

This command displays the current state of OSPF neighbors.

```text
R1# debug ip ospf adj
```

This command generates information about OSPF adjacency-related operations as they occur.

A `show` command provides a snapshot of the current state, whereas a `debug` command can reveal how the device reached that state.

Administrators should generally begin troubleshooting with show commands before enabling debug functions.

## Debug Configuration

Debug commands are typically executed in privileged EXEC mode.

The available debug functions can be displayed using contextual CLI help.

```text
R1# debug ?
```

Debug functions are organized into categories corresponding to protocols, services, and device components.

For example:

```text
R1# debug ip ospf ?
```

Common debug commands include:

| Command | Purpose |
|---|---|
| `debug ip ospf adj` | Displays OSPF adjacency-related operations |
| `debug ip ospf hello` | Displays OSPF Hello packet activity |
| `debug ip ospf packet` | Displays information about OSPF packets |
| `debug ip routing` | Displays IPv4 routing table changes |
| `debug ip bgp updates` | Displays BGP update activity |
| `debug ip icmp` | Displays ICMP message activity |
| `debug ip packet` | Displays information about IPv4 packet processing in the IOS software path |
| `debug ip nat` | Displays NAT-related activity |
| `debug ip dhcp server events` | Displays DHCP server events |
| `debug ip dhcp server packet` | Displays DHCP server packet activity |
| `debug standby events` | Displays HSRP events |
| `debug standby packets` | Displays HSRP packet activity |
| `debug aaa authentication` | Displays AAA authentication activity |
| `debug aaa authorization` | Displays AAA authorization activity |
| `debug aaa accounting` | Displays AAA accounting activity |
| `debug ppp negotiation` | Displays PPP negotiation activity |

Available debug functions vary by platform, software release, and enabled features.

### Enabling Debug Functions

For example, to enable debugging of OSPF Hello packet activity:

```text
R1# debug ip ospf hello
OSPF hello debugging is on
```

Multiple debug functions can be enabled simultaneously.

```text
R1# debug ip ospf hello
R1# debug ip ospf adj
```

Enabling one debug function does not automatically disable other active debug functions.

Debug functions are operational settings rather than normal running configuration statements.

They are not saved to the startup configuration.

### Verifying Active Debug Functions

Active debug functions can be displayed using:

```text
R1# show debugging
```

For example:

```text
R1# show debugging
OSPF debugging is on

  OSPF adjacency events debugging is on
  OSPF hello debugging is on
```

The exact output depends on the active debug functions and software release.

Use `show debugging` before enabling additional debug functions to identify any debugging that is already active.

### Disabling Individual Debug Functions

An individual debug function can be disabled using the corresponding `undebug` command.

```text
R1# undebug ip ospf hello
```

The following command is equivalent:

```text
R1# no debug ip ospf hello
```

Other active debug functions remain enabled.

### Disabling All Debug Functions

All conventional debug functions can be disabled using:

```text
R1# undebug all
```

The following commands are equivalent:

```text
R1# no debug all
R1# u all
```

The `u all` command is a commonly used abbreviation for `undebug all`.

Verify that debugging has been disabled:

```text
R1# show debugging
```

[IOS XE platform debugging and packet tracing](platform-debugging.md) can require separate cleanup commands.

### Debug Functions and Terminal Sessions

Debug functions generally operate globally on the device rather than being associated exclusively with the terminal session in which they were enabled.

For example, an administrator can enable debugging through an SSH session, disconnect from the device, and leave the debug function active.

Closing an SSH or Telnet session does not automatically disable active debug functions.

Similarly, disabling terminal monitoring does not disable active debug functions.

```text
R1# terminal no monitor
```

This command stops the current terminal session from receiving monitor logging output.

The device can continue generating debug output and delivering it to other logging destinations.

## Debug Output and Logging Destinations

Debug message generation and message distribution are independent processes.

```text
              Debug Function
                     |
              Debug Messages
                     |
              Logging Process
                     |
       +------+------+------+
       |      |      |      |
    Console Monitor Buffer Syslog
```

Ordinary debug messages are treated as severity level 7 messages.

To receive these messages at a logging destination, the destination must permit severity level 7.

### Console Logging

To display debug messages on the console:

```text
R1(config)# logging console debugging
```

The corresponding debug function must also be enabled.

Console logging can be disabled to avoid the performance impact of displaying large quantities of debug output.

```text
R1(config)# no logging console
```

Disabling console logging does not disable debugging.

### Monitor Logging

To display debug messages in an SSH or Telnet session, configure monitor logging to permit severity level 7.

```text
R1(config)# logging monitor debugging
```

Enable terminal monitoring in the current session:

```text
R1# terminal monitor
```

Enable the desired debug function:

```text
R1# debug ip icmp
```

The following three settings are independent:

| Command | Purpose |
|---|---|
| `logging monitor debugging` | Permits severity level 7 monitor logging messages |
| `terminal monitor` | Enables monitor logging in the current terminal session |
| `debug ip icmp` | Enables ICMP debug message generation |

All three are required to view ordinary ICMP debug output in a remote terminal monitoring session.

### Buffered Logging

To retain debug output in the logging buffer:

```text
R1(config)# logging buffered 262144 debugging
```

This configures a 256 KiB buffer that accepts all severity levels.

Enable the desired debug function:

```text
R1# debug ip icmp
```

After reproducing the problem, disable debugging:

```text
R1# undebug all
```

Display the collected output:

```text
R1# show logging
```

Buffered logging allows administrators to collect debug output without displaying it on an interactive terminal.

However, excessive debug output can quickly overwrite older messages in the circular logging buffer.

### Remote Syslog

To permit debug output to be transmitted to remote syslog servers:

```text
R1(config)# logging trap debugging
```

An appropriate remote syslog destination must also be configured.

For example:

```text
R1(config)# logging host 192.168.1.100
```

Remote collection can be useful when debug output must be retained externally.

However, transmitting excessive debug output can consume network bandwidth and syslog server resources.

### Debug Timestamps

Debug timestamps can be configured independently of ordinary system message timestamps.

For example:

```text
R1(config)# service timestamps debug datetime msec
```

Millisecond precision is particularly useful when investigating protocol convergence, packet exchanges, and event ordering.

Timestamp configuration is covered separately in the timestamps page.

## Conditional Debugging

Unrestricted debugging can generate large quantities of output, particularly on devices with many interfaces, neighbors, or active sessions.

**Conditional debugging** restricts supported debug functions based on specified conditions.

For example, an administrator might want to debug operations associated with one interface without receiving debug output associated with other interfaces.

```text
                    R1
           +--------+--------+
           |        |        |
          G1       G2       G3
           |        |        |
          R2       R3       R4

        Debug     Ignore    Ignore
```

Conditional debugging involves two components:

- A debugging condition that defines the scope of debugging.
- A debug function that determines which operations are debugged.

These components are configured independently.

### Configuring Debug Conditions

Debugging conditions are configured in privileged EXEC mode using the `debug condition` command.

Available conditions can be displayed using:

```text
R1# debug condition ?
```

Depending on the platform and feature, available conditions can include:

| Condition | Purpose |
|---|---|
| `interface` | Selects a particular interface |
| `ip` | Selects an IP address |
| `mac-address` | Selects a MAC address |
| `username` | Selects a username |
| `standby` | Selects an HSRP interface and group |
| `glbp` | Selects a GLBP interface and group |
| `vcid` | Selects a virtual circuit identifier |

Not every platform supports every condition.

Additionally, not every debug function supports every available condition.

### Interface-Based Conditional Debugging

To establish a debugging condition for GigabitEthernet1:

```text
R1# debug condition interface GigabitEthernet1
Condition 1 set
```

For debug functions that support interface-based conditional debugging, this restricts output to activity associated with GigabitEthernet1.

The condition does not automatically enable any protocol-specific debug function.

For example, a PPP debug function can be enabled separately when troubleshooting an interface running PPP:

```text
R1# debug ppp negotiation
```

A condition can also generate messages reporting that the condition has been established or triggered.

These messages are distinct from the output of the desired protocol-specific debug function.

### IP Address-Based Conditions

On platforms that support the `ip` condition, an IP address can be specified as follows:

```text
R1# debug condition ip 192.168.1.100
```

Supported debug functions can use this address as a conditional debugging criterion.

The command does not function as a universal IPv4 packet filter.

In particular, do not assume that `debug condition ip` automatically restricts `debug ip packet`.

Use the ACL filtering option provided by `debug ip packet` when filtering IPv4 packet debugging.

### Username-Based Conditions

Username-based conditions can be useful when troubleshooting subscriber sessions, PPP authentication, and supported AAA operations.

```text
R1# debug condition username USER1
```

A relevant debug function must also be enabled.

For example:

```text
R1# debug ppp authentication
```

The condition allows supported debugging operations associated with the specified username to be selected.

## Multiple Debugging Conditions

Multiple conventional debugging conditions can be configured simultaneously.

For example:

```text
R1# debug condition interface GigabitEthernet1
Condition 1 set

R1# debug condition interface GigabitEthernet2
Condition 2 set
```

The conditions are evaluated using OR logic.

A supported debugging operation can be selected if it satisfies either condition.

```text
Condition 1: GigabitEthernet1
                    OR
Condition 2: GigabitEthernet2
```

The resulting interface selection is:

| Interface | Selected |
|---|---|
| GigabitEthernet1 | Yes |
| GigabitEthernet2 | Yes |
| GigabitEthernet3 | No |

Adding another interface condition expands the set of interfaces eligible for debugging.

It does not require an operation to be associated with both interfaces simultaneously.

### Combining Different Condition Types

Consider the following conditions:

```text
R1# debug condition interface GigabitEthernet1
R1# debug condition username USER1
```

These conditions should not be interpreted as a universal logical AND requiring both the interface and username to match.

Conventional conditionally triggered debugging selects an interface when at least one applicable condition is satisfied.

Username-based conditions can dynamically trigger debugging for interfaces associated with matching users or sessions.

The precise relationship between a condition and the interfaces or sessions it selects depends on the feature implementing the condition.

Feature-specific conditional debugging mechanisms can use different evaluation rules.

## Verifying Debugging Conditions

Configured debugging conditions can be displayed using:

```text
R1# show debug condition
```

Illustrative output:

```text
Condition 1: interface Gi1 (1 flags triggered)
        Flags: Gi1

Condition 2: interface Gi2 (1 flags triggered)
        Flags: Gi2
```

Each condition is assigned a condition identifier.

The output can include information such as:

- The configured condition.
- The condition identifier.
- Interfaces or sessions that have triggered the condition.
- Associated condition flags.

A specific condition can be displayed by specifying its identifier.

```text
R1# show debug condition 1
```

The presence of a debugging condition does not necessarily mean that a protocol-specific debug function is active.

Use both verification commands:

```text
R1# show debugging
R1# show debug condition
```

| Command | Purpose |
|---|---|
| `show debugging` | Displays active debug functions |
| `show debug condition` | Displays configured debugging conditions |

## Removing Debugging Conditions

### Removing a Specific Condition

A specific debugging condition can be removed using its condition identifier.

For example:

```text
R1# no debug condition 1
```

Alternatively, use the no form of the original condition command.

```text
R1# no debug condition interface GigabitEthernet1
```

Other configured conditions remain active.

If an interface still satisfies another active condition, it can remain eligible for debugging.

### Removing All Conditions

All conventional debugging conditions can be removed using:

```text
R1# no debug condition all
```

Removing all debugging conditions disables conditional filtering.

It does not necessarily disable the associated debug functions.

If debug functions remain active, their output can become unrestricted.

IOS XE can display a warning and request confirmation when the final debugging condition is removed.

### Recommended Cleanup Procedure

Always disable debug functions before removing their conditions.

```text
R1# undebug all
R1# no debug condition all
```

Then verify both:

```text
R1# show debugging
R1# show debug condition
```

The order is important.

Removing the conditions first can cause a sudden increase in debugging output because previously restricted debug functions are no longer filtered.

## Conditional Debugging Support

The `debug condition` command is not a universal filtering mechanism.

Debug functions must explicitly support the conditional debugging infrastructure.

Traditional applications of interface-based conditional debugging include:

- PPP.
- AAA.
- Dialer operations.
- Other supported access and subscriber services.

Some protocols also provide feature-specific conditions, such as HSRP and GLBP.

Other debug functions can ignore conventional debugging conditions entirely.

For example, consider:

```text
R1# debug condition interface GigabitEthernet1
R1# debug ip packet
```

Do not assume that IPv4 packet debugging is restricted to GigabitEthernet1.

The `debug ip packet` command provides its own ACL-based filtering mechanism.

When troubleshooting unexpected debug output, verify that the selected debug function supports the configured condition.

## HSRP Conditional Debugging

HSRP supports a feature-specific debugging condition that selects an interface and HSRP group.

This is useful when a router participates in multiple HSRP groups.

Consider the following topology:

```text
           R1                        R2
           G1------------------------G1
          .1       10.1.1.0/24       .2

             HSRP Group 10
             VIP: 10.1.1.254


           R1                        R2
           G2------------------------G2
          .1       10.1.2.0/24       .2

             HSRP Group 20
             VIP: 10.1.2.254
```

R1 and R2 participate in two HSRP groups on separate network segments.

### Initial Configuration

R1:

```text
R1(config)# interface GigabitEthernet1
R1(config-if)# ip address 10.1.1.1 255.255.255.0
R1(config-if)# standby 10 ip 10.1.1.254
R1(config-if)# standby 10 priority 110
R1(config-if)# standby 10 preempt
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface GigabitEthernet2
R1(config-if)# ip address 10.1.2.1 255.255.255.0
R1(config-if)# standby 20 ip 10.1.2.254
R1(config-if)# standby 20 priority 110
R1(config-if)# standby 20 preempt
R1(config-if)# no shutdown
```

R2:

```text
R2(config)# interface GigabitEthernet1
R2(config-if)# ip address 10.1.1.2 255.255.255.0
R2(config-if)# standby 10 ip 10.1.1.254
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface GigabitEthernet2
R2(config-if)# ip address 10.1.2.2 255.255.255.0
R2(config-if)# standby 20 ip 10.1.2.254
R2(config-if)# no shutdown
```

Verify HSRP operation:

```text
R1# show standby brief
R2# show standby brief
```

R1 should become Active and R2 should become Standby for both groups.

### Configure Logging

Configure a logging buffer that permits debug output.

```text
R1(config)# no logging console
R1(config)# logging buffered 262144 debugging
R1(config)# logging monitor debugging
```

From a remote terminal session:

```text
R1# terminal monitor
```

### Unrestricted HSRP Debugging

Enable HSRP packet debugging:

```text
R1# debug standby packets
```

Debug output associated with both HSRP groups can be generated.

For example, the output can contain information about:

- HSRP Hello packets for group 10.
- HSRP Hello packets for group 20.
- The corresponding source and destination information.
- HSRP state and priority information.

Disable debugging before proceeding:

```text
R1# undebug all
```

### Configure an HSRP Debugging Condition

Configure a condition selecting HSRP group 10 on GigabitEthernet1.

```text
R1# debug condition standby GigabitEthernet1 10
Condition 1 set
```

The syntax is:

```text
debug condition standby interface-type interface-number group
```

Verify the condition:

```text
R1# show debug condition
```

Enable HSRP packet debugging again:

```text
R1# debug standby packets
```

The HSRP debugging condition restricts supported HSRP debug output to the specified interface and group.

| HSRP Group | Interface | Selected |
|---|---|---|
| 10 | GigabitEthernet1 | Yes |
| 20 | GigabitEthernet2 | No |

Because HSRP periodically exchanges Hello messages, it is not necessary to cause a network failure to generate packet debugging output.

### Add Another HSRP Condition

To include HSRP group 20:

```text
R1# debug condition standby GigabitEthernet2 20
Condition 2 set
```

Both groups are now selected.

```text
R1# show debug condition
```

### Cleanup

Disable HSRP debugging:

```text
R1# undebug all
```

Remove the debugging conditions:

```text
R1# no debug condition all
```

Verify:

```text
R1# show debugging
R1# show debug condition
```

## Command-Specific Debug Filtering

Some debug commands provide their own filtering mechanisms.

These mechanisms are distinct from the conventional `debug condition` command.

For example, IPv4 packet debugging can reference an ACL to select packets.

Protocol-specific debug functions can also provide options that select a particular neighbor, process, interface, or session.

When available, command-specific filters can be more appropriate than general debugging conditions.

Use contextual CLI help to identify supported filtering options.

```text
R1# debug ip packet ?
R1# debug ip bgp updates ?
R1# debug ip ospf ?
```

The available filters depend on the individual command.

## IPv4 Packet Debugging

The `debug ip packet` command displays information about IPv4 packets processed through the relevant IOS software packet-processing path.

It can provide information about:

- Source and destination IP addresses.
- Receiving and outgoing interfaces.
- Packet length.
- Routing and processing decisions.
- Packet delivery to local processes.
- Reasons for certain packet drops.

However, unrestricted IP packet debugging can generate excessive output.

```text
R1# debug ip packet
```

This command should generally be avoided on busy production devices.

### ACL-Based Packet Debugging

The `debug ip packet` command can reference an IPv4 ACL.

The relevant syntax is:

```text
debug ip packet [access-list] [detail]
```

For example:

```text
R1(config)# access-list 100 permit icmp host 10.1.1.2 host 10.1.1.1
R1(config)# access-list 100 permit icmp host 10.1.1.1 host 10.1.1.2
```

Enable packet debugging using the ACL:

```text
R1# debug ip packet 100
```

Only packets permitted by ACL 100 are eligible to generate output for this debug function.

Packets denied by the ACL do not generate corresponding debug output.

### Debug ACLs vs. Interface ACLs

An ACL referenced by a debug command serves as a packet selection mechanism.

It does not filter actual forwarded traffic unless it is also applied to a traffic-filtering feature.

For example:

```text
R1# debug ip packet 100
```

This command uses ACL 100 to select packets for debugging.

It does not apply the ACL to an interface.

| ACL Entry | Effect When Used by Debug | Effect When Applied as Interface ACL |
|---|---|---|
| `permit` | Selects matching packets for debugging | Permits matching traffic |
| `deny` | Excludes matching packets from debugging | Drops matching traffic |
| Implicit deny | Excludes unmatched packets from debugging | Drops unmatched traffic |

A debug ACL does not need to contain a final `permit ip any any` statement.

Adding such a statement would select all remaining IPv4 traffic for debugging, defeating the purpose of a restrictive debug filter.

### Directionality of Debug ACLs

Extended ACL entries match a particular source and destination.

For example:

```text
R1(config)# access-list 100 permit icmp host 10.1.1.2 host 10.1.1.1
```

This selects ICMP packets sourced from `10.1.1.2` and destined for `10.1.1.1`.

It does not select packets traveling in the opposite direction.

To select both directions:

```text
R1(config)# access-list 100 permit icmp host 10.1.1.2 host 10.1.1.1
R1(config)# access-list 100 permit icmp host 10.1.1.1 host 10.1.1.2
```

ICMP types can also be specified.

For example, to select only ICMP Echo Requests:

```text
R1(config)# access-list 101 permit icmp host 10.1.1.2 host 10.1.1.1 echo
```

To select only ICMP Echo Replies:

```text
R1(config)# access-list 102 permit icmp host 10.1.1.1 host 10.1.1.2 echo-reply
```

### Detailed Packet Debugging

The `detail` keyword provides additional information about selected packets.

```text
R1# debug ip packet 100 detail
```

Depending on the protocol and software release, additional information can include:

- IP protocol number.
- TTL.
- IP identification value.
- Fragmentation information.
- TCP or UDP port numbers.
- ICMP type and code.

Detailed debugging can generate more output than ordinary packet debugging.

Use a restrictive ACL when enabling detailed packet debugging.

### Practical Packet Debugging Exercise

Consider the following topology:

```text
       G1               G1
R1 ---------------------- R2
.1                         .2
         10.1.1.0/24
```

Configure R1:

```text
R1(config)# interface GigabitEthernet1
R1(config-if)# ip address 10.1.1.1 255.255.255.0
R1(config-if)# no shutdown
```

Configure R2:

```text
R2(config)# interface GigabitEthernet1
R2(config-if)# ip address 10.1.1.2 255.255.255.0
R2(config-if)# no shutdown
```

Verify connectivity:

```text
R2# ping 10.1.1.1
```

Configure buffered logging on R1:

```text
R1(config)# no logging console
R1(config)# logging buffered 262144 debugging
```

Configure an ACL selecting ICMP traffic between R1 and R2 in both directions.

```text
R1(config)# access-list 100 permit icmp host 10.1.1.2 host 10.1.1.1
R1(config)# access-list 100 permit icmp host 10.1.1.1 host 10.1.1.2
```

Clear the logging buffer in the lab environment:

```text
R1# clear logging
```

Enable detailed packet debugging:

```text
R1# debug ip packet 100 detail
```

Generate ICMP traffic from R2:

```text
R2# ping 10.1.1.1
```

Disable debugging on R1:

```text
R1# undebug all
```

Display the collected debug output:

```text
R1# show logging
```

The packets are locally destined for or generated by R1, making this exercise more suitable for conventional IOS packet debugging than an exercise involving only transit traffic.

Remove the temporary ACL when it is no longer required.

```text
R1(config)# no access-list 100
```

Disable packet debugging before deleting or modifying its associated ACL.

Do not reference an undefined or empty ACL when attempting to restrict debug output.

## Packet Debugging and Forwarding Paths

Traditional IPv4 packet debugging does not provide comprehensive visibility into every packet forwarded by an IOS XE device.

Cisco IOS XE separates many control-plane and management-plane operations from data-plane forwarding operations.

```text
                    IOSd
             Control/Management
                     |
                Punt / Inject
                     |
Ingress ------ Forwarding Plane ------ Egress
```

Packets forwarded entirely through the accelerated forwarding plane might not be visible to conventional `debug ip packet` processing.

Consequently, `debug ip packet` is particularly useful for certain packets that are:

- Destined for the router itself.
- Generated by the router itself.
- Punted to IOSd for processing.
- Otherwise handled by the applicable IOS software path.

Even these packets are not guaranteed to appear in every debug function, because visibility depends on the processing path and the point at which the debug function operates.

### Transit Traffic Example

Consider the following topology:

```text
R2 ---------------- R1 ---------------- R3
   10.1.12.0/24         10.1.13.0/24
```

R2 sends ICMP Echo Requests to R3 through R1.

If R1 forwards the packets entirely through its accelerated forwarding plane, conventional IPv4 packet debugging on R1 might not display the packets.

The absence of debug output does not necessarily indicate that the packets are being dropped.

The packets might simply be forwarded through a processing path that is not visible to the selected debug function.

### Alternative Troubleshooting Mechanisms

When conventional packet debugging does not provide sufficient visibility, alternative mechanisms include:

- Embedded Packet Capture (EPC).
- SPAN and RSPAN.
- Interface traffic counters.
- Platform-specific forwarding statistics.
- IOS XE data-plane packet tracing.

On supported IOS XE platforms, platform packet tracing can reveal forwarding decisions and feature processing that are not visible to conventional `debug ip packet`. It uses a separate conditional debugging infrastructure, covered in [IOS XE Platform Debugging and Packet Tracing](platform-debugging.md).

Disabling CEF or otherwise forcing packets through a slower forwarding path merely to make them visible to conventional debugging is generally inappropriate.

Such changes can negatively affect device performance and might alter the behavior being investigated.

## Debug Filtering Mechanisms

IOS XE provides several mechanisms for restricting troubleshooting output.

| Mechanism | Example Command | Purpose |
|---|---|---|
| Conventional conditional debugging | `debug condition interface GigabitEthernet1` | Restricts supported debug functions |
| Feature-specific condition | `debug condition standby GigabitEthernet1 10` | Selects an HSRP interface and group |
| Command-specific ACL filter | `debug ip packet 100 detail` | Selects packets for a particular debug function |
| [Platform conditional debugging](platform-debugging.md) | `debug platform condition` | Selects traffic for platform-level debugging |
| Logging discriminator | `logging discriminator FILTER facility includes OSPF` | Filters generated logging messages |
| CLI output filter | `show logging \| include OSPF` | Filters displayed command output |

These mechanisms operate at different stages.

```text
           Device Activity
                  |
           Debug Selection
       (Conditions and ACLs)
                  |
           Generated Output
                  |
           Logging Process
                  |
          Logging Filters
          (Discriminators)
                  |
           Logging Buffer
                  |
           show logging
                  |
           CLI Output Filter
```

The diagram above describes conventional debugging. [IOS XE platform packet tracing](platform-debugging.md) uses its own trace storage and verification commands rather than relying on the ordinary syslog buffer.

### Conditional Debugging vs. Logging Discriminators

Conditional debugging and logging discriminators can both reduce unwanted output.

However, they operate at different stages.

| Feature | Conditional Debugging | Logging Discriminator |
|---|---|---|
| Primary purpose | Restrict debug activity | Filter generated messages |
| Configuration mode | Privileged EXEC | Global configuration |
| Typical criteria | Interfaces, addresses, sessions, groups | Facility, severity, mnemonic, message body |
| Scope | Supported debug functions | Associated logging destinations |
| Requires debug function support | Yes | No |
| Can filter ordinary system messages | No | Yes |

Conditional debugging can reduce unnecessary debug processing and message generation.

Logging discriminators operate on generated messages and therefore do not eliminate all processing overhead associated with generating those messages.

Similarly, filtering the output of `show logging` does not prevent unwanted messages from being generated or stored in the logging buffer.

## Debugging Performance Considerations

Debugging can consume significant device resources.

The impact depends on:

- The enabled debug functions.
- The frequency of the events being debugged.
- The amount of generated output.
- The configured logging destinations.
- The device's available CPU and memory resources.
- The amount of traffic being processed.

Potential consequences of excessive debugging include:

- High CPU utilization.
- Increased memory utilization.
- Rapid overwriting of buffered log messages.
- Logging queue exhaustion.
- Increased management traffic.
- Delayed protocol processing.
- Degraded device performance.

### Monitoring Resource Utilization

CPU utilization can be monitored using:

```text
R1# show processes cpu sorted
```

CPU utilization history can be displayed using:

```text
R1# show processes cpu history
```

Memory utilization can be examined using:

```text
R1# show processes memory sorted
```

IOS XE platform-specific resource utilization can also be examined using commands such as:

```text
R1# show platform resources
```

Support and output vary by platform.

### debug all

The following command enables a large number of debug functions:

```text
R1# debug all
```

This can generate excessive output and severely degrade device performance.

It should generally be avoided.

Instead, identify the specific protocol or operation that requires investigation and enable only the relevant debug functions.

## Recommended Debugging Procedure

The following procedure can be used when performing controlled debugging.

### Step 1: Identify the Problem

Use standard verification commands to determine the scope of the problem.

For example:

```text
R1# show ip ospf neighbor
R1# show ip ospf interface
R1# show ip route
```

### Step 2: Inspect Existing Debug and Logging Settings

```text
R1# show debugging
R1# show debug condition
R1# show logging
```

Avoid interfering with debugging that another administrator is already performing.

### Step 3: Configure Logging Destinations

For example:

```text
R1(config)# no logging console
R1(config)# logging buffered 262144 debugging
```

If live remote terminal output is required:

```text
R1(config)# logging monitor debugging
R1# terminal monitor
```

### Step 4: Configure Supported Filters

Configure the appropriate filtering mechanism before enabling the debug function.

For example:

```text
R1# debug condition standby GigabitEthernet1 10
```

Alternatively, configure a restrictive ACL for a command that supports ACL-based filtering.

### Step 5: Enable the Required Debug Function

```text
R1# debug standby packets
```

Enable only the functions required for the investigation.

### Step 6: Observe or Reproduce the Problem

Collect the relevant debug output.

Where possible, use controlled traffic or non-disruptive test procedures.

Monitor CPU utilization when extensive debugging is required.

### Step 7: Disable Debugging

```text
R1# undebug all
```

On shared devices, disable only the debug functions associated with the current investigation unless disabling all debugging is appropriate.

### Step 8: Remove Temporary Debugging Conditions

```text
R1# no debug condition all
```

If unrelated debugging conditions are configured, remove only the temporary conditions associated with the investigation.

### Step 9: Analyze the Collected Output

```text
R1# show logging
```

Use CLI output filtering as necessary.

For example:

```text
R1# show logging | include HSRP
```

### Step 10: Restore Temporary Configuration Changes

Restore logging settings that were modified specifically for troubleshooting.

Remove temporary debug ACLs if they are no longer required.

Disable terminal monitoring in the current session if it is no longer needed.

```text
R1# terminal no monitor
```

Verify that no unintended debug functions or conditions remain active.

```text
R1# show debugging
R1# show debug condition
```

## Troubleshooting Missing Debug Output

When an expected debug message is not displayed, consider the following questions:

```text
         Is the debug function enabled?
                       |
                       v
          Did the relevant event occur?
                       |
                       v
       Do the debug conditions permit it?
                       |
                       v
        Do command-specific filters
                 permit it?
                       |
                       v
        Is the event visible to the
          selected debug function?
                       |
                       v
          Is the logging destination
                    enabled?
                       |
                       v
       Does the destination permit
              severity level 7?
                       |
                       v
       Do other logging filters permit it?
                       |
                       v
        Is terminal monitoring enabled
               (if required)?
```

The absence of debug output does not necessarily indicate that the activity being investigated did not occur.

For example, an IPv4 transit packet might be successfully forwarded without appearing in conventional `debug ip packet` output.

## Common Troubleshooting Issues

| Symptom | Possible Cause |
|---|---|
| No debug output is generated | The relevant debug function is disabled |
| No debug output appears in an SSH session | Terminal monitoring is disabled |
| Ordinary messages appear but debug output does not | The logging destination excludes severity level 7 |
| Debugging is enabled but no output appears | The relevant event has not occurred |
| Debug output is associated with unexpected interfaces | The debug function does not support the configured condition |
| Only some expected debug messages appear | An active debugging condition or command-specific filter excludes other messages |
| Debug conditions are configured but no protocol output appears | The corresponding debug function is not enabled |
| Adding a second interface condition increases output | Conventional conditions use OR logic |
| Removing the final debug condition increases output | Active debug functions are no longer conditionally restricted |
| Debugging continues after an SSH session is closed | Debug functions are global operational settings |
| Debugging continues after `terminal no monitor` | Only the current session's monitor logging was disabled |
| Transit packets do not appear in `debug ip packet` | Packets are forwarded through a different processing path |
| Older debug messages are missing | The circular logging buffer has overwritten them |

## Verification and Cleanup Commands

| Command | Purpose |
|---|---|
| `show debugging` | Displays active debug functions |
| `show debug condition` | Displays configured conventional debugging conditions |
| `show debug condition 1` | Displays a specific debugging condition |
| `show logging` | Displays logging settings and buffered messages |
| `show terminal` | Displays current terminal session settings |
| `show access-lists` | Displays ACL configuration and available statistics |
| `show processes cpu sorted` | Displays CPU utilization by process |
| `show processes cpu history` | Displays historical CPU utilization |
| `show processes memory sorted` | Displays process memory utilization |
| `undebug all` | Disables conventional debug functions |
| `no debug condition 1` | Removes a specific debugging condition |
| `no debug condition all` | Removes all conventional debugging conditions |

## Key Concepts

- Show commands generally display current operational information, whereas debug commands provide information about operations as they occur.
- Debug functions are typically enabled in privileged EXEC mode.
- Multiple debug functions can be enabled simultaneously.
- Debug functions are operational settings rather than normal running configuration statements.
- Closing a terminal session does not automatically disable active debug functions.
- The `show debugging` command displays active debug functions.
- The `undebug all` and `no debug all` commands disable conventional debug functions.
- Ordinary debug messages are treated as severity level 7 messages.
- Configuring a logging severity threshold of 7 does not enable any debug functions.
- Enabling a debug function does not modify logging destination severity thresholds.
- The `terminal no monitor` command does not disable active debug functions.
- Conditional debugging restricts supported debug functions based on specified conditions.
- Debugging conditions and debug functions are configured independently.
- Not all debug functions support conventional conditional debugging.
- Multiple conventional debugging conditions use OR logic.
- The `show debug condition` command displays configured debugging conditions.
- The `no debug condition all` command removes all conventional debugging conditions.
- Debug functions should be disabled before removing their conditions.
- HSRP conditional debugging can select an interface and HSRP group.
- Some debug functions provide their own command-specific filtering mechanisms.
- The `debug ip packet` command can reference an ACL to select packets for debugging.
- ACLs used exclusively for debug filtering do not permit or deny actual network traffic.
- The `detail` keyword provides additional packet debugging information.
- Conventional IPv4 packet debugging does not provide comprehensive visibility into accelerated data-plane forwarding.
- The absence of packet debugging output does not necessarily indicate a packet drop.
- IOS XE platform conditional debugging is distinct from conventional IOS conditional debugging and is covered in [IOS XE Platform Debugging and Packet Tracing](platform-debugging.md).
- Conditional debugging restricts supported debug operations, whereas logging discriminators filter generated messages.
- Excessive debugging can negatively affect device performance.
- Use the most restrictive appropriate debugging function and filtering mechanism.
