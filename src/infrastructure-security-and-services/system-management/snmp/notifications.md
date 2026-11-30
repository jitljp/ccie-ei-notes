# SNMP Traps, Informs, and Notifications

SNMP supports asynchronous notifications that allow managed devices to report events to a network management station (NMS).

Unlike polling, which requires the SNMP manager to initiate communication, notifications are initiated by the managed device.

Examples of events that can generate SNMP notifications include:

- Interface state changes.
- Device reloads.
- Configuration changes.
- SNMP authentication failures.
- Routing protocol neighbor state changes.
- Environmental problems.
- Hardware failures.
- IP SLA operation state changes.

SNMP notifications complement polling by allowing an NMS to learn about events without waiting for the next polling interval.

## Traps and Informs

SNMP supports two types of notifications:

- **Trap:** An unacknowledged notification.
- **Inform:** A notification that requires acknowledgment from the receiver.

### Traps

An SNMP trap is sent to a notification receiver without requiring a response.

```text
        NMS                          R1
         |                            |
         | <--------- Trap ---------- |
         |         UDP dst 162        |
         |                            |
```

The sender does not know whether the receiver successfully received the trap.

If a trap is lost in transit, SNMP does not provide an acknowledgment-based mechanism to detect its loss or retransmit it.

Traps require relatively little bandwidth and device resources.

### Informs

An SNMP inform is sent to a notification receiver that is expected to acknowledge receipt using a Response PDU.

```text
        NMS                          R1
         |                            |
         | <--------- Inform -------- |
         |         UDP dst 162        |
         |                            |
         | -------- Response -------> |
```

The sender retains information about the outstanding inform until it receives a response or the notification is discarded.

If the sender does not receive a response within the configured timeout, it can retransmit the inform.

```text
        NMS                          R1
         |                            |
         |     X <---- Inform ------- |
         |                            |
         |          (Timeout)         |
         |                            |
         | <--------- Inform -------- |
         |                            |
         | -------- Response -------> |
```

Informs provide greater delivery reliability than traps.

However, informs do not guarantee delivery. If the receiver remains unreachable and the configured retry limit is reached, the notification can be discarded.

Informs also require additional bandwidth, memory, and processing resources.

If an inform is received but its acknowledgment is lost, the sender can retransmit the notification, resulting in duplicate notifications at the receiver.

### Traps and Informs Comparison

| Characteristic | Trap | Inform |
|---|---|---|
| Acknowledgment required | No | Yes |
| Retransmission based on missing acknowledgment | No | Yes |
| Delivery reliability | Lower | Higher |
| Resource utilization | Lower | Higher |
| Default destination port | UDP 162 | UDP 162 |
| SNMPv1 support | Yes | No |
| SNMPv2c support | Yes | Yes |
| SNMPv3 support | Yes | Yes |
| SNMPv3 authoritative engine | Sender | Receiver |

## Notification Contents

SNMPv2c and SNMPv3 notifications contain a list of variable bindings describing the event.

The first two variable bindings in an SNMPv2-Trap or InformRequest PDU are:

| Object | OID | Purpose |
|---|---|---|
| `sysUpTime.0` | `1.3.6.1.2.1.1.3.0` | Uptime of the network management subsystem |
| `snmpTrapOID.0` | `1.3.6.1.6.3.1.1.4.1.0` | OID identifying the notification type |

Additional variable bindings provide information specific to the event.

For example, an interface linkDown notification can contain:

- The interface index (`ifIndex`).
- The interface administrative status (`ifAdminStatus`).
- The interface operational status (`ifOperStatus`).

The notification receiver uses the value of `snmpTrapOID.0` to identify the type of event being reported.

Common standard notification OIDs include:

| Notification | OID |
|---|---|
| coldStart | `1.3.6.1.6.3.1.1.5.1` |
| warmStart | `1.3.6.1.6.3.1.1.5.2` |
| linkDown | `1.3.6.1.6.3.1.1.5.3` |
| linkUp | `1.3.6.1.6.3.1.1.5.4` |
| authenticationFailure | `1.3.6.1.6.3.1.1.5.5` |

Cisco-specific notifications can use notification OIDs within the Cisco enterprise subtree.

## Notification Configuration Components

Configuring SNMP notifications on IOS XE involves two primary tasks:

- Enabling the generation of the required notification types.
- Configuring the recipients of those notifications.

These tasks are performed using separate commands.

| Command | Purpose |
|---|---|
| `snmp-server enable traps` | Enables the generation of specified notification types |
| `snmp-server host` | Specifies a notification recipient and its notification parameters |

Despite its name, the `snmp-server enable traps` command enables notification types for both traps and informs.

The `snmp-server host` command determines whether notifications are sent to a particular recipient as traps or informs.

```text
                     Network Event
                          |
                          v
             Is Notification Enabled?
             snmp-server enable traps
                          |
                          v
             Is Recipient Configured?
                  snmp-server host
                          |
                          v
             Is Event Type Permitted
                 for This Recipient?
                          |
                          v
                  Send Notification
```

Some notification types are enabled by default or controlled by other feature-specific commands.

However, explicitly enabling the required notification types makes the intended configuration clear.

## Enabling Notification Types

Enable all supported notification types:

```text
R1(config)# snmp-server enable traps
```

This can generate a large number of notifications.

In most networks, only the required notification types should be enabled.

### Standard SNMP Notifications

Enable standard SNMP notifications:

```text
R1(config)# snmp-server enable traps snmp
```

This enables the following standard notification types:

- authenticationFailure
- linkUp
- linkDown
- warmStart
- coldStart

Individual notification types can be enabled using additional keywords.

For example, enable only linkUp and linkDown notifications:

```text
R1(config)# snmp-server enable traps snmp linkup linkdown
```

Enable authenticationFailure notifications:

```text
R1(config)# snmp-server enable traps snmp authentication
```

### Feature-Specific Notifications

IOS XE supports numerous feature-specific notification types.

Examples include:

```text
R1(config)# snmp-server enable traps config
R1(config)# snmp-server enable traps bgp
R1(config)# snmp-server enable traps ospf
R1(config)# snmp-server enable traps hsrp
R1(config)# snmp-server enable traps vrrp
R1(config)# snmp-server enable traps syslog
R1(config)# snmp-server enable traps rtr
```

| Keyword | Purpose |
|---|---|
| `config` | Configuration management notifications |
| `bgp` | BGP notifications |
| `ospf` | OSPF notifications |
| `hsrp` | HSRP notifications |
| `vrrp` | VRRP notifications |
| `syslog` | Syslog message notifications |
| `rtr` | IP SLA notifications |

Additional configuration can be required for particular notification types.

For example, generating IP SLA notifications can require configuring IP SLA reaction conditions.

Use contextual help to identify supported notification types:

```text
R1(config)# snmp-server enable traps ?
```

The available notification types depend on the platform, software release, and supported features.

### Disabling Notification Types

Disable a specific notification type:

```text
R1(config)# no snmp-server enable traps bgp
```

Disable linkUp and linkDown notifications:

```text
R1(config)# no snmp-server enable traps snmp linkup linkdown
```

Disable globally controlled notification types:

```text
R1(config)# no snmp-server enable traps
```

This does not remove configured notification recipients.

## Interface-Specific Link Notifications

LinkUp and linkDown notifications can be controlled on a per-interface basis.

For example, globally enable interface link notifications:

```text
R1(config)# snmp-server enable traps snmp linkup linkdown
```

Disable link notifications on a specific interface:

```text
R1(config)# interface GigabitEthernet2
R1(config-if)# no snmp trap link-status
```

Reenable link notifications on the interface:

```text
R1(config)# interface GigabitEthernet2
R1(config-if)# snmp trap link-status
```

The `snmp trap link-status` command controls whether interface link state notifications are generated for the interface.

The interface-specific setting can suppress link notifications for an individual interface even when the notification types are enabled globally.

For example, an administrator might disable link notifications on access interfaces that frequently transition between up and down states.

The interface-specific command does not disable unrelated notification types.

## Configuring Notification Recipients

The `snmp-server host` command identifies a notification receiver.

The basic command syntax is:

```text
snmp-server host <host-address>
 [traps | informs]
 [version {1 | 2c | 3 [noauth | auth | priv]}]
 <community-string-or-username>
 [udp-port <port-number>]
 [notification-type ...]
```

The optional parameters are entered on the same CLI command line.

| Parameter | Purpose |
|---|---|
| `host-address` | IP address or hostname of the notification receiver |
| `traps` | Sends unacknowledged notifications |
| `informs` | Sends acknowledged notifications |
| `version` | Specifies the SNMP version |
| `noauth` | Specifies the noAuthNoPriv security level |
| `auth` | Specifies the authNoPriv security level |
| `priv` | Specifies the authPriv security level |
| `community-string-or-username` | SNMPv1/v2c community string or SNMPv3 username |
| `udp-port` | Overrides the default destination port |
| `notification-type` | Restricts the notification types sent to the recipient |

If the notification mechanism is not explicitly specified, traps are used by default.

If the SNMP version is not specified, SNMPv1 is used by default.

If SNMPv3 is selected without explicitly specifying a security level, noAuthNoPriv is used by default.

The default notification destination port is UDP 162.

For clarity, explicitly specify the notification mechanism, version, and security level where applicable.

### Recipient-Specific Notification Types

A notification recipient can be restricted to specific notification categories.

For example:

```text
R1(config)# snmp-server enable traps snmp linkup linkdown
R1(config)# snmp-server enable traps bgp
!
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-NOTIFY snmp
```

Both standard SNMP link notifications and BGP notifications are enabled globally.

However, the recipient at `192.0.2.100` is configured to receive only notifications in the `snmp` category.

Consequently, BGP notifications are not sent to this recipient.

If no notification categories are specified in the `snmp-server host` command, the recipient is eligible to receive all enabled notification types.

### Multiple Notification Recipients

Different recipients can receive different notification types.

For example:

```text
R1(config)# snmp-server enable traps snmp linkup linkdown
R1(config)# snmp-server enable traps bgp
R1(config)# snmp-server enable traps ospf
!
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-NOTIFY snmp
R1(config)# snmp-server host 192.0.2.200 informs version 2c JITL-NOTIFY bgp ospf
```

In this example:

- `192.0.2.100` receives standard SNMP link notifications as traps.
- `192.0.2.200` receives BGP and OSPF notifications as informs.

Each recipient can have independent notification parameters.

### Multiple Notification Types for the Same Recipient

When configuring multiple notification categories for the same recipient and notification mechanism, specify all required categories in the same command.

For example:

```text
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-NOTIFY snmp bgp ospf
```

Reentering the `snmp-server host` command for the same recipient and notification mechanism replaces the previous configuration rather than appending additional notification categories.

For example:

```text
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-NOTIFY snmp
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-NOTIFY bgp
```

The second command replaces the first.

The recipient is now configured to receive BGP traps rather than both standard SNMP and BGP traps.

A recipient can be configured separately to receive traps and informs.

## Lab Topology

The following topology is used throughout this page:

```text
        NMS                         R1
   Ubuntu Linux                  IOS XE
   192.0.2.100                  192.0.2.1
        |                           |
        +---------------------------+
                192.0.2.0/24

                              Loopback0
                               1.1.1.1/32
```

Configure R1:

```text
R1(config)# interface GigabitEthernet1
R1(config-if)# ip address 192.0.2.1 255.255.255.0
R1(config-if)# no shutdown
!
R1(config)# interface Loopback0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
```

Configure the Ubuntu NMS if necessary:

```bash
sudo ip address add 192.0.2.100/24 dev ens2
sudo ip link set ens2 up
```

Replace `ens2` with the appropriate interface name.

Verify IP connectivity between R1 and the NMS.

## Preparing the Notification Receiver

The Net-SNMP utilities installed in the previous exercises allow the NMS to poll managed devices.

However, receiving SNMP notifications requires a notification receiver.

Net-SNMP provides the `snmptrapd` daemon for this purpose.

Install it on Ubuntu:

```bash
sudo apt install -y snmptrapd
```

The `snmptrapd` daemon can receive both traps and informs, despite its name.

For these exercises, run `snmptrapd` manually in the foreground so that received notifications are displayed directly in the terminal.

Stop the automatically managed daemon and socket before starting another instance:

```bash
sudo systemctl stop snmptrapd.socket snmptrapd.service
```

Verify that UDP port 162 is not already in use:

```bash
sudo ss -lunp | grep ':162'
```

### Configuration File

The exercises use a separate lab configuration file:

```text
/etc/snmp/snmptrapd-lab.conf
```

Create the file:

```bash
sudo install -m 600 /dev/null /etc/snmp/snmptrapd-lab.conf
sudo nano /etc/snmp/snmptrapd-lab.conf
```

The file permissions restrict access because later exercises include SNMPv3 credentials.

For the initial SNMPv2c exercises, configure:

```text
authCommunity log JITL-NOTIFY 192.0.2.1
```

This authorizes logging of notifications that:

- Use the `JITL-NOTIFY` community string.
- Originate from `192.0.2.1`.

Start the notification receiver:

```bash
sudo snmptrapd -f -Le -On -m '' -C \
  -c /etc/snmp/snmptrapd-lab.conf udp:162
```

| Option | Purpose |
|---|---|
| `-f` | Runs the daemon in the foreground |
| `-Le` | Sends log output to standard error |
| `-On` | Displays OIDs numerically |
| `-C` | Prevents loading the default configuration files |
| `-c` | Specifies the configuration file to load |
| `udp:162` | Listens for IPv4 UDP notifications on port 162 |

The terminal is occupied while the notification receiver is running.

Press Ctrl+C to stop it.

Restart the daemon after modifying the lab configuration file.

If the Linux firewall is enabled, ensure that UDP port 162 is permitted from R1.

### Notification Receiver Access Control

By default, modern Net-SNMP versions require explicit authorization to process received notifications.

The `authCommunity` directive authorizes SNMPv1 and SNMPv2c notifications.

The `authUser` directive authorizes SNMPv3 notifications.

For isolated lab environments, authorization checks can be disabled using:

```text
disableAuthorization yes
```

However, this should not be used in production environments.

The exercises in this page use explicit authorization instead.

## SNMPv2c Traps

SNMPv2c traps use community strings.

The community string configured for notifications does not need to be the same community string used for polling.

### Configure the Notification Recipient

Configure R1 to send standard SNMP notifications to the NMS as SNMPv2c traps:

```text
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-NOTIFY snmp
```

### Enable Notifications

Enable linkUp and linkDown notifications:

```text
R1(config)# snmp-server enable traps snmp linkup linkdown
```

Ensure link notifications are enabled on Loopback0:

```text
R1(config)# interface Loopback0
R1(config-if)# snmp trap link-status
```

### Generate Notifications

With `snmptrapd` running on the NMS, shut down Loopback0:

```text
R1(config)# interface Loopback0
R1(config-if)# shutdown
```

Then reenable it:

```text
R1(config-if)# no shutdown
```

The NMS should receive linkDown and linkUp notifications.

Example notification contents:

```text
.1.3.6.1.2.1.1.3.0 = Timeticks: ...
.1.3.6.1.6.3.1.1.4.1.0 = OID: .1.3.6.1.6.3.1.1.5.3
```

The value `.1.3.6.1.6.3.1.1.5.3` identifies a linkDown notification.

A subsequent linkUp notification uses the OID:

```text
1.3.6.1.6.3.1.1.5.4
```

Additional variable bindings identify the affected interface and its status.

If the virtual platform does not generate link notifications for loopback interfaces, use a spare connected physical interface instead.

Do not shut down the interface connecting R1 to the NMS.

### Packet Capture

Capture traffic on the link between R1 and the NMS using CML.

Apply the following Wireshark display filter:

```text
udp.port == 162
```

Examine the following fields:

- SNMP version.
- Community string.
- SNMPv2-Trap PDU.
- Request ID.
- Notification OID.
- Additional variable bindings.

The community string and management information are visible because SNMPv2c does not provide encryption.

The NMS does not send a Response PDU to acknowledge the trap.

## Notification Community Strings and Polling Access

Although notification delivery and polling are distinct operations, the community string used in an IOS XE `snmp-server host` command can have implications for polling access.

On IOS XE, configuring an SNMPv1 or SNMPv2c notification recipient with a previously undefined community string can automatically create a corresponding read-only community.

For example:

```text
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-NOTIFY
```

Verify the community configuration:

```text
R1# show snmp community
R1# show running-config | include snmp-server community
```

Do not assume that a community string intended only for notifications cannot be used for polling.

### Notification-Only Community

A notification community can be associated with an ACL that denies all polling requests.

For example:

```text
R1(config)# ip access-list standard NO-SNMP-POLLING
R1(config-std-nacl)# deny any
!
R1(config)# snmp-server community JITL-NOTIFY ro NO-SNMP-POLLING
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-NOTIFY snmp
```

The ACL prevents managers from polling R1 using the `JITL-NOTIFY` community.

However, R1 can still use the community string when sending notifications.

Verify from the NMS:

```bash
snmpget -v2c -c JITL-NOTIFY -t 1 -r 0 \
  192.0.2.1 1.3.6.1.2.1.1.5.0
```

The polling request should fail.

Generate a link notification and verify that the NMS still receives it.

This demonstrates that a community ACL restricting incoming SNMP requests does not prevent the community from being used for outgoing notifications.

## SNMPv2c Informs

SNMPv2c informs use the same community-based security mechanism as SNMPv2c traps.

Unlike SNMPv3 informs, they do not require engine ID or remote user configuration.

Remove the previous trap recipient:

```text
R1(config)# no snmp-server host 192.0.2.100 traps
```

Configure the recipient to receive informs:

```text
R1(config)# snmp-server host 192.0.2.100 informs version 2c JITL-NOTIFY snmp
```

Enable the required notification types if they are not already enabled:

```text
R1(config)# snmp-server enable traps snmp linkup linkdown
```

The same `snmptrapd` configuration used for the SNMPv2c trap exercise can receive SNMPv2c informs:

```text
authCommunity log JITL-NOTIFY 192.0.2.1
```

Generate notifications:

```text
R1(config)# interface Loopback0
R1(config-if)# shutdown
R1(config-if)# no shutdown
```

The NMS receives the notifications and acknowledges each InformRequest with a Response PDU.

### Packet Capture

Capture the exchange in CML and identify:

```text
R1  -> NMS : InformRequest
NMS -> R1  : Response
```

Examine the request ID in both PDUs.

The response uses the request ID of the corresponding InformRequest.

## Inform Retransmission Parameters

IOS XE allows administrators to configure how outstanding informs are handled.

The `snmp-server inform` command supports the following parameters:

| Parameter | Purpose |
|---|---|
| `retries` | Maximum number of retransmissions |
| `timeout` | Time to wait for acknowledgment before retransmitting |
| `pending` | Maximum number of outstanding informs awaiting acknowledgment |

For example:

```text
R1(config)# snmp-server inform retries 3 timeout 10 pending 25
```

In this example:

- An inform can be retransmitted up to three times.
- R1 waits 10 seconds for an acknowledgment before retransmitting.
- R1 can maintain up to 25 outstanding informs.

The retry count refers to retransmissions, not the initial transmission.

Some IOS XE documentation uses the plural form `snmp-server informs`. Use contextual help to verify the syntax supported by the device.

If the maximum number of pending informs is reached, older outstanding informs can be discarded.

These settings affect informs, not the acknowledgment behavior of traps.

### Testing Retransmission

Configure a short timeout for the lab:

```text
R1(config)# snmp-server inform retries 3 timeout 5 pending 25
```

Stop the notification receiver on the NMS using Ctrl+C.

Generate an inform on R1:

```text
R1(config)# interface Loopback0
R1(config-if)# shutdown
```

Capture the traffic in CML.

If the receiver does not acknowledge the inform, R1 can retransmit it according to the configured parameters.

An unreachable UDP port can generate ICMP Port Unreachable messages, which can affect retransmission behavior.

To simulate silent packet loss instead, temporarily discard incoming UDP port 162 traffic on the NMS:

```bash
sudo iptables -I INPUT -p udp --dport 162 -j DROP
```

Generate another notification and observe the retransmissions.

Remove the temporary firewall rule after the test:

```bash
sudo iptables -D INPUT -p udp --dport 162 -j DROP
```

Restart `snmptrapd` and reenable Loopback0.

## SNMPv3 Notifications

SNMPv3 notifications support the same three security levels used for polling:

| Security Level | IOS XE Keyword | Authentication | Privacy |
|---|---|---|---|
| noAuthNoPriv | `noauth` | No | No |
| authNoPriv | `auth` | Yes | No |
| authPriv | `priv` | Yes | Yes |

The security level is specified in the `snmp-server host` command.

For example:

```text
R1(config)# snmp-server host 192.0.2.100 traps version 3 priv TRAP-USER
```

Unlike SNMPv2c, SNMPv3 notification configuration uses a username rather than a community string.

The authentication and privacy algorithms and credentials are defined in the corresponding SNMP user configuration.

## Authoritative SNMP Engine

An important distinction between SNMPv3 traps and informs is which SNMP engine is authoritative.

SNMPv3 USM authentication and privacy keys are localized using the authoritative engine ID.

The general rules are:

- If a message expects a response, the receiver is authoritative.
- If a message does not expect a response, the sender is authoritative.

Consequently:

| Operation | Authoritative Engine |
|---|---|
| GET operations | SNMP agent |
| SET operations | SNMP agent |
| Trap | Notification sender |
| Inform | Notification receiver |

### SNMPv3 Traps

When R1 sends an SNMPv3 trap, R1 is authoritative.

```text
        NMS                          R1
   Non-authoritative             Authoritative
         |                            |
         | <--------- Trap ---------- |
         |                            |
              R1's Engine ID
```

R1 uses its local engine ID to localize the authentication and privacy keys.

The notification receiver must have corresponding user information associated with R1's engine ID.

### SNMPv3 Informs

When R1 sends an SNMPv3 inform, the NMS is authoritative.

```text
        NMS                          R1
     Authoritative             Non-authoritative
         |                            |
         | <--------- Inform -------- |
         |                            |
         | -------- Response -------> |

              NMS's Engine ID
```

R1 uses the NMS's engine ID to localize the authentication and privacy keys.

Therefore, IOS XE requires remote engine ID and remote user configuration for authenticated SNMPv3 informs.

SNMPv3 engine IDs and key localization are covered in [SNMPv3 Security Models, Groups, and Users](snmpv3.md).

## SNMPv3 Notify Views

An SNMP group can be associated with three types of views:

- Read view.
- Write view.
- Notify view.

A **notify view** determines which managed objects are permitted in notifications associated with the group's security policy.

An explicit notify view can be configured using the `notify` keyword:

```text
R1(config)# snmp-server group NOTIFY-GROUP v3 priv notify NOTIFY-VIEW
```

However, an explicit notify view is not normally required for basic notification configuration.

On IOS XE, the `snmp-server host` command can automatically generate a notify view for the associated user and group.

Cisco recommends allowing this automatic behavior for ordinary notification configuration.

Verify the generated notify view:

```text
R1# show snmp group
R1# show snmp view
```

Do not confuse notify views with notification type selection.

| Mechanism | Purpose |
|---|---|
| `snmp-server enable traps` | Controls which notification types are generated |
| `snmp-server host` | Controls which notification types are sent to a recipient |
| Notify view | Controls access to managed objects associated with notifications |

An explicit read or write view is not required solely to send notifications.

However, omitting the read view from a group can result in the default read view being used. Additional access restrictions might therefore be necessary if the associated local user must not be permitted to poll the device.

## SNMPv3 Traps Configuration

The following exercise configures SNMPv3 traps using SHA-1 authentication and AES-128 privacy.

Requirements:

- Send notifications to `192.0.2.100`.
- Use SNMPv3 authPriv.
- Use the username `TRAP-USER`.
- Use SHA-1 authentication.
- Use AES-128 privacy.
- Send linkUp and linkDown notifications.

### Step 1: Configure the SNMP Group

```text
R1(config)# snmp-server group TRAP-GROUP v3 priv
```

### Step 2: Configure a Local SNMP User

```text
R1(config)# snmp-server user TRAP-USER TRAP-GROUP v3 auth sha AuthPass123 priv aes 128 PrivPass123
```

A local user is used because R1 is the authoritative engine when sending traps.

Verify the user:

```text
R1# show snmp user
```

Verify that the authentication protocol is SHA and the privacy protocol is AES128.

### Step 3: Configure the Notification Recipient

Remove any previous inform configuration for the NMS:

```text
R1(config)# no snmp-server host 192.0.2.100 informs
```

Configure the SNMPv3 trap recipient:

```text
R1(config)# snmp-server host 192.0.2.100 traps version 3 priv TRAP-USER snmp
```

### Step 4: Enable Notification Types

```text
R1(config)# snmp-server enable traps snmp linkup linkdown
```

### Step 5: Determine R1's Engine ID

Display the local engine ID:

```text
R1# show snmp engineID
Local SNMP engineID: 80000009030052540056D773
```

The engine ID above is an example.

Use the actual engine ID displayed on R1.

### Step 6: Configure the Notification Receiver

Stop `snmptrapd` if it is running.

Edit the lab configuration file:

```bash
sudo nano /etc/snmp/snmptrapd-lab.conf
```

Add the following lines:

```text
createUser -e 0x80000009030052540056D773 TRAP-USER SHA AuthPass123 AES PrivPass123
authUser log TRAP-USER priv
```

The `createUser` directive defines an SNMPv3 user.

The `-e` option specifies the authoritative engine ID to which the user's authentication and privacy keys are localized.

The `authUser` directive authorizes logging of notifications received from the specified user.

The `priv` keyword requires authentication and privacy.

In Net-SNMP, `AES` refers to AES-128.

Both authentication and privacy algorithms must match those configured on R1.

Restart the notification receiver:

```bash
sudo snmptrapd -f -Le -On -m '' -C \
  -c /etc/snmp/snmptrapd-lab.conf udp:162
```

### Step 7: Generate Notifications

```text
R1(config)# interface Loopback0
R1(config-if)# shutdown
R1(config-if)# no shutdown
```

The NMS should authenticate and decrypt the notifications and display their contents.

### Packet Capture

Capture the SNMPv3 traps in CML.

Examine the following fields:

- SNMP version.
- Authoritative engine ID.
- Username.
- Authentication parameters.
- Privacy parameters.
- Encrypted scoped PDU.

The authoritative engine ID should be R1's local engine ID.

The username remains visible, but the notification OID and other variable bindings are encrypted within the scoped PDU.

No Response PDU is sent to acknowledge the trap.

## SNMPv3 Informs Configuration

SNMPv3 informs differ from SNMPv3 traps because the notification receiver is authoritative.

Configuring authenticated SNMPv3 informs on IOS XE involves the following components:

1. SNMP group.
2. Remote engine ID.
3. Remote SNMP user.
4. SNMP notification recipient.
5. Enabled notification types.

The remote engine ID must be configured before the remote user.

This is because the remote user's authentication and privacy keys are localized using the remote engine ID.

The following exercise uses SHA-1 authentication and AES-128 privacy.

### Step 1: Configure the Notification Receiver

Stop `snmptrapd` and edit its lab configuration file:

```bash
sudo nano /etc/snmp/snmptrapd-lab.conf
```

Add the following lines:

```text
engineID NMS

createUser INFORM-USER SHA AuthPass123 AES PrivPass123
authUser log INFORM-USER priv
```

The `engineID` directive specifies a text value from which Net-SNMP constructs its local engine ID.

Unlike the previous trap exercise, the `createUser` directive does not include the `-e` option.

The user is localized using the notification receiver's own engine ID because the notification receiver is authoritative for informs.

Restart `snmptrapd`:

```bash
sudo snmptrapd -f -Le -On -m '' -C \
  -c /etc/snmp/snmptrapd-lab.conf udp:162
```

### Step 2: Determine the NMS's Engine ID

The `engineID NMS` directive normally produces the following hexadecimal engine ID on Net-SNMP:

```text
80001F88044E4D53
```

The components are:

| Component | Meaning |
|---|---|
| `80001F88` | Net-SNMP enterprise identifier |
| `04` | Text-based engine ID format |
| `4E4D53` | ASCII representation of `NMS` |

Verify the actual engine ID rather than assuming this value.

One method is to send a test inform from another terminal on the Ubuntu host:

```bash
snmpinform -v3 -u INFORM-USER -l authPriv \
  -a SHA -A AuthPass123 \
  -x AES -X PrivPass123 \
  -d udp:127.0.0.1:162 \
  0 1.3.6.1.6.3.1.1.5.4
```

The `-d` option displays the exchanged SNMP messages in hexadecimal format.

Alternatively, capture the exchange on the Ubuntu loopback interface using Wireshark or tcpdump and inspect the SNMPv3 authoritative engine ID.

During engine discovery, the notification receiver reports its engine ID to the sender.

Record the actual engine ID used by `snmptrapd`.

Do not confuse the engine ID of `snmptrapd` with that of a separate `snmpd` polling agent running on the same Linux host.

### Step 3: Configure the SNMP Group

```text
R1(config)# snmp-server group INFORM-GROUP v3 priv
```

The group itself is not classified as local or remote.

The local or remote distinction applies to the SNMP user.

### Step 4: Configure the Remote Engine ID

```text
R1(config)# snmp-server engineID remote 192.0.2.100 80001F88044E4D53
```

Replace the example engine ID with the actual engine ID of the notification receiver.

Verify:

```text
R1# show snmp engineID
```

The output should display both the local engine ID and the configured remote engine ID.

### Step 5: Configure the Remote SNMP User

```text
R1(config)# snmp-server user INFORM-USER INFORM-GROUP remote 192.0.2.100 v3 auth sha AuthPass123 priv aes 128 PrivPass123
```

The `remote` keyword associates the SNMP user with the remote engine.

Verify:

```text
R1# show snmp user
```

The engine ID associated with `INFORM-USER` should be the remote engine ID rather than R1's local engine ID.

Cisco documentation also includes authenticated inform examples that configure both a local user and a remote user with the same username.

If the remote-user-only configuration does not work on the IOS XE release being used, also configure the corresponding local user:

```text
R1(config)# snmp-server user INFORM-USER INFORM-GROUP v3 auth sha AuthPass123 priv aes 128 PrivPass123
```

The remote user remains essential because the remote engine is authoritative.

> In my lab, a local user was NOT required.

### Step 6: Configure the Notification Recipient

Remove the previous trap recipient:

```text
R1(config)# no snmp-server host 192.0.2.100 traps
```

Configure the SNMPv3 inform recipient:

```text
R1(config)# snmp-server host 192.0.2.100 informs version 3 priv INFORM-USER snmp
```

### Step 7: Enable Notification Types

```text
R1(config)# snmp-server enable traps snmp linkup linkdown
```

### Step 8: Generate Notifications

With `snmptrapd` running on the NMS:

```text
R1(config)# interface Loopback0
R1(config-if)# shutdown
R1(config-if)# no shutdown
```

The NMS should receive and acknowledge the informs.

### Packet Capture

Capture the communication in CML.

Identify the following exchange:

```text
R1  -> NMS : SNMPv3 InformRequest
NMS -> R1  : SNMPv3 Response
```

Examine the authoritative engine ID in both messages.

Unlike the SNMPv3 trap exercise, the authoritative engine ID is that of the NMS.

Additional SNMPv3 discovery or synchronization messages can also be present.

## SNMPv3 Traps and Informs Configuration Comparison

| Configuration Component | Trap | Inform |
|---|---|---|
| SNMP group | Required | Required |
| Remote engine ID | Not required | Required for authenticated informs |
| Local user | Required | Not required |
| Remote user | Not required | Required for authenticated informs |
| Notification recipient | Required | Required |
| Enabled notification types | Required unless enabled by default | Required unless enabled by default |
| Authoritative engine | R1 | NMS |

The most important distinction is the engine ID associated with the user used to secure the notification.

For traps, the user is associated with the sender's engine ID.

For informs, the user is associated with the receiver's engine ID.

## Notification Source Interface

By default, IOS XE generally uses an appropriate outgoing interface address as the source address of an SNMP notification.

This means that the source address can change if routing changes cause notifications to use a different outgoing interface.

A consistent source address is desirable because the NMS can use it to identify the managed device and enforce access restrictions.

### Legacy Source Interface Command

The `snmp-server trap-source` command specifies a notification source interface.

For example:

```text
R1(config)# snmp-server trap-source Loopback0
```

This command is retained for compatibility on many IOS XE platforms.

### Separate Trap and Inform Source Interfaces

The `snmp-server source-interface` command allows source interfaces to be specified independently for traps and informs.

Configure the source interface for traps:

```text
R1(config)# snmp-server source-interface traps Loopback0
```

Configure the source interface for informs:

```text
R1(config)# snmp-server source-interface informs Loopback0
```

Using a loopback interface provides a stable source IP address that is independent of the outgoing physical interface.

The source interface does not determine the outgoing interface.

The outgoing interface is determined by routing.

### Lab Example

Configure Loopback0 as the notification source:

```text
R1(config)# snmp-server source-interface traps Loopback0
R1(config)# snmp-server source-interface informs Loopback0
```

The NMS needs a route to the loopback address.

For example:

```bash
sudo ip route add 1.1.1.1/32 via 192.0.2.1
```

If using SNMPv2c, update the notification receiver's source address authorization:

```text
authCommunity log JITL-NOTIFY 1.1.1.1
```

The source IP address of notifications is now `1.1.1.1` rather than `192.0.2.1`.

Generate notifications using another interface or a configuration change. Do not shut down the loopback being used as the notification source.

### Source Address and Engine ID

Changing the notification source interface does not change the SNMP engine ID.

An SNMP engine ID identifies an SNMP engine, not the source IP address of an individual packet.

However, changing the source address can affect IP-based access restrictions and return routing.

For informs, the notification receiver must be able to send its response to the notification source address.

## Custom Notification Destination Ports

The default notification destination port is UDP 162.

A different destination port can be specified using the `udp-port` keyword.

For example:

```text
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-NOTIFY udp-port 1162 snmp
```

Configure the notification receiver to listen on UDP port 1162:

```bash
sudo snmptrapd -f -Le -On -m '' -C \
  -c /etc/snmp/snmptrapd-lab.conf udp:162
```

The destination port configured on R1 must match the port on which the NMS is listening.

For authenticated SNMPv3 informs using a nonstandard destination port, ensure that the remote engine ID, remote user, and notification recipient configurations reference the appropriate remote UDP port.

For example:

```text
R1(config)# snmp-server engineID remote 192.0.2.100 udp-port 1162 80001F88044E4D53
!
R1(config)# snmp-server user INFORM-USER INFORM-GROUP remote 192.0.2.100 udp-port 1162 v3 auth sha AuthPass123 priv aes 128 PrivPass123
!
R1(config)# snmp-server host 192.0.2.100 informs version 3 priv INFORM-USER udp-port 1162 snmp
```

## VRF-Aware Notifications

An SNMP notification recipient can be associated with a VRF.

For example:

```text
R1(config)# snmp-server host 192.0.2.100 vrf MGMT traps version 2c JITL-NOTIFY
```

This causes IOS XE to use the specified VRF's routing table when sending notifications to the recipient.

For authenticated SNMPv3 informs, the corresponding remote engine ID configuration can also reference a VRF on supported IOS XE releases.

For example:

```text
R1(config)# snmp-server engineID remote 192.0.2.100 vrf MGMT 80001F88044E4D53
```

Ensure that:

- The notification receiver is reachable through the specified VRF.
- The notification source interface is appropriate for the VRF.
- The receiver has a return path to the notification source.
- The remote SNMPv3 engine and user configuration correspond to the intended destination.

The exact VRF-aware SNMP command syntax depends on the platform and software release.

## Configuration Change Notifications

IOS XE can generate SNMP notifications when configuration-related events occur.

Enable configuration notifications:

```text
R1(config)# snmp-server enable traps config
```

Configure the notification recipient:

```text
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-NOTIFY config
```

Generate configuration activity:

```text
R1# configure terminal
R1(config)# interface Loopback0
R1(config-if)# description SNMP TEST
R1(config-if)# end
```

Observe the notifications received by the NMS.

Configuration notifications indicate configuration management activity.

They do not necessarily contain a complete record of every configuration command entered.

Configuration change logging and notification mechanisms are covered in [4.3.c (ii) Configuration Change Notification and Logging](../logging/configuration-changes.md).

## Syslog Notifications

IOS XE can send selected syslog messages to an NMS as SNMP notifications.

Enable SNMP syslog notifications:

```text
R1(config)# snmp-server enable traps syslog
```

Configure the severity threshold:

```text
R1(config)# logging history warnings
```

This permits syslog messages with severity levels 0 through 4 to be included in the logging history mechanism.

Configure the notification recipient:

```text
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-NOTIFY syslog
```

Do not confuse the following commands:

| Command | Purpose |
|---|---|
| `logging trap` | Controls the severity threshold for remote syslog messages |
| `logging history` | Controls the logging history severity threshold, including messages eligible for SNMP syslog notifications |
| `snmp-server enable traps syslog` | Enables SNMP notifications containing syslog messages |

Remote syslog messages and SNMP syslog notifications are distinct mechanisms.

Remote syslog is covered in [Syslog Messages, Severity Levels, and Remote Syslog](../logging/operational/syslog.md).

## Verification

### Display Notification Recipients

```text
R1# show snmp host
```

Verify the following parameters:

- Recipient address.
- Notification mechanism (trap or inform).
- SNMP version.
- Security level.
- Community string or username.
- Destination UDP port.
- VRF, if applicable.

Also examine the running configuration:

```text
R1# show running-config | include snmp-server host
```

### Display Enabled Notification Types

```text
R1# show running-config | include snmp-server enable traps
```

Verify that the required notification types are enabled.

Some default settings might not be displayed in the normal running configuration.

### Display SNMP Statistics

```text
R1# show snmp
```

Depending on the IOS XE release, the output can include information about:

- Sent SNMP packets.
- Generated trap notifications.
- Notification destinations.
- Notification queues.
- Dropped notifications.
- Other SNMP operation counters.

Compare the counters before and after generating a notification.

### Display Pending Informs

On supported IOS XE releases, use:

```text
R1# show snmp pending
```

This command can provide information about pending SNMP requests, including outstanding informs.

Generate an inform while the NMS is not acknowledging notifications and examine the pending requests.

### Display SNMP Engine IDs

```text
R1# show snmp engineID
```

For authenticated SNMPv3 informs, verify that the correct remote engine ID is associated with the notification receiver.

### Display SNMP Users

```text
R1# show snmp user
```

Verify:

- Username.
- Group membership.
- Associated engine ID.
- Authentication protocol.
- Privacy protocol.

For SNMPv3 traps, verify the user associated with the local engine ID.

For authenticated SNMPv3 informs, verify the user associated with the remote engine ID.

Remember that authenticated SNMPv3 users are not displayed in the normal running configuration.

### Display SNMP Groups and Views

```text
R1# show snmp group
R1# show snmp view
```

Verify that the appropriate security level and notify view are associated with the group.

### Verify the Notification Receiver

On the Ubuntu NMS, verify that UDP port 162 is open:

```bash
sudo ss -lunp | grep ':162'
```

Capture incoming notification traffic:

```bash
sudo tcpdump -ni ens2 udp port 162
```

Replace `ens2` with the appropriate interface name.

This allows administrators to distinguish between notifications that never reach the NMS and notifications that reach the NMS but cannot be processed.

## Troubleshooting

### No Notifications Are Generated

Possible causes include:

- The required notification type is not enabled.
- The relevant feature-specific notification configuration is missing.
- Link notifications are disabled on the affected interface.
- The event does not generate a notification on the platform being used.

Verify the notification generation configuration.

### Notifications Are Generated but Not Sent to the NMS

Possible causes include:

- No notification recipient is configured.
- The recipient configuration excludes the generated notification type.
- The recipient address is incorrect.
- The configured SNMPv3 user is missing.
- The configured notify view prevents the notification.

Verify:

```text
R1# show snmp host
R1# show snmp user
R1# show snmp group
R1# show snmp view
```

### Notifications Do Not Reach the NMS

Possible causes include:

- Missing routes.
- Incorrect VRF configuration.
- Interface ACLs.
- Firewalls blocking UDP port 162.
- Incorrect destination UDP port.

Verify IP connectivity and capture packets along the forwarding path.

If a source interface is configured, test connectivity using the corresponding source address.

For example:

```text
R1# ping 192.0.2.100 source Loopback0
```

### Notifications Reach the NMS but Are Not Displayed

Possible causes include:

- `snmptrapd` is not running.
- The daemon is listening on the wrong UDP port.
- The community string is incorrect.
- The source address is not authorized.
- An SNMPv3 user is missing.
- The notification receiver's authorization configuration is missing.

For Net-SNMP, creating an SNMPv3 user alone does not authorize logging of notifications.

An appropriate `authUser` directive is also required.

Similarly, SNMPv2c notifications require an appropriate `authCommunity` directive when authorization checks are enabled.

### SNMPv3 Authentication or Privacy Failures

Verify that both devices use matching:

- Usernames.
- Security levels.
- Authentication algorithms.
- Authentication passwords.
- Privacy algorithms.
- Privacy passwords.
- Authoritative engine IDs.

For example, the following algorithms do not match:

```text
IOS XE:  AES256
Net-SNMP: AES
```

The Net-SNMP `AES` keyword refers to AES-128.

Use `show snmp user` to verify the actual authentication and privacy algorithms configured on IOS XE.

### SNMPv3 Traps Work but Informs Fail

This often indicates a problem involving remote engine ID or remote user configuration.

Remember:

- SNMPv3 traps use the sender's engine ID.
- SNMPv3 informs use the receiver's engine ID.

Verify:

```text
R1# show snmp engineID
R1# show snmp user
R1# show snmp host
```

Ensure that the remote engine ID matches the notification receiver's actual engine ID.

If the remote engine ID was changed, recreate the remote SNMP user so that its keys are localized using the new engine ID.

### Informs Are Repeatedly Retransmitted

Possible causes include:

- The NMS is not running.
- The NMS is not accepting or acknowledging the informs.
- The return path to the notification sender is unavailable.
- Responses are being filtered.
- SNMPv3 security parameters do not match.

Capture traffic in both directions and determine whether the NMS is generating Response PDUs.

## Removing Notification Configuration

Remove a trap recipient:

```text
R1(config)# no snmp-server host 192.0.2.100 traps
```

Remove an inform recipient:

```text
R1(config)# no snmp-server host 192.0.2.100 informs
```

Disable configuration notifications:

```text
R1(config)# no snmp-server enable traps config
```

Remove a remote SNMPv3 user:

```text
R1(config)# no snmp-server user INFORM-USER INFORM-GROUP remote 192.0.2.100 v3
```

Remove the remote engine ID:

```text
R1(config)# no snmp-server engineID remote 192.0.2.100
```

Remove dependent remote users before removing or changing the remote engine ID.

Verify the resulting configuration:

```text
R1# show snmp host
R1# show snmp user
R1# show snmp engineID
```

## Configuration Summary

### SNMPv2c Traps

```text
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-NOTIFY snmp
R1(config)# snmp-server enable traps snmp linkup linkdown
```

Restrict the notification community's polling access if necessary.

### SNMPv2c Informs

```text
R1(config)# snmp-server host 192.0.2.100 informs version 2c JITL-NOTIFY snmp
R1(config)# snmp-server enable traps snmp linkup linkdown
```

### SNMPv3 Traps

```text
R1(config)# snmp-server group TRAP-GROUP v3 priv
R1(config)# snmp-server user TRAP-USER TRAP-GROUP v3 auth sha AuthPass123 priv aes 128 PrivPass123
R1(config)# snmp-server host 192.0.2.100 traps version 3 priv TRAP-USER snmp
R1(config)# snmp-server enable traps snmp linkup linkdown
```

### SNMPv3 Informs

```text
R1(config)# snmp-server group INFORM-GROUP v3 priv
R1(config)# snmp-server engineID remote 192.0.2.100 80001F88044E4D53
R1(config)# snmp-server user INFORM-USER INFORM-GROUP remote 192.0.2.100 v3 auth sha AuthPass123 priv aes 128 PrivPass123
R1(config)# snmp-server host 192.0.2.100 informs version 3 priv INFORM-USER snmp
R1(config)# snmp-server enable traps snmp linkup linkdown
```

Use the actual remote engine ID of the NMS.

Configure a corresponding local user as well if required by the IOS XE implementation.

### Optional Notification Settings

```text
R1(config)# snmp-server source-interface traps Loopback0
R1(config)# snmp-server source-interface informs Loopback0
R1(config)# snmp-server inform retries 3 timeout 10 pending 25
```

## Key Concepts

- SNMP notifications are initiated by the managed device.
- Traps do not require acknowledgment.
- Informs require acknowledgment using a Response PDU.
- Informs can be retransmitted if no acknowledgment is received.
- SNMP notifications use UDP port 162 by default.
- SNMPv1 supports traps but not informs.
- SNMPv2c and SNMPv3 support both traps and informs.
- The `snmp-server enable traps` command enables notification generation for both traps and informs.
- The `snmp-server host` command specifies notification recipients and their notification parameters.
- Notification types can be restricted globally and on a per-recipient basis.
- Reentering the host command for the same recipient and notification mechanism replaces the previous configuration.
- The `snmp trap link-status` interface command controls link notifications for an individual interface.
- A notification community string can also provide polling access unless appropriately restricted.
- SNMPv3 traps use the sender's engine ID as the authoritative engine ID.
- SNMPv3 informs use the receiver's engine ID as the authoritative engine ID.
- SNMPv3 traps use a local SNMP user.
- Authenticated SNMPv3 informs require remote engine ID and remote user configuration.
- The remote engine ID must be configured before the remote SNMP user.
- Notify views determine access to managed objects associated with notifications.
- IOS XE can automatically generate notify views when notification recipients are configured.
- The `snmp-server inform` command controls inform retransmission and pending request parameters.
- The `snmp-server source-interface` command can specify different source interfaces for traps and informs.
- The `udp-port` keyword overrides the default notification destination port.
- The Net-SNMP `snmptrapd` daemon receives both traps and informs.