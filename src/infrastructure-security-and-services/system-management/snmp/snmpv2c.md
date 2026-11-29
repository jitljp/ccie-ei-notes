# SNMPv2c Configuration and Community Strings

SNMPv2c uses **community strings** to control access to an SNMP agent.

A community string functions similarly to a shared password between an SNMP manager and an SNMP agent.

Unlike SNMPv3, SNMPv2c does not provide cryptographic authentication, message integrity protection, or encryption.

SNMPv2c access control can be implemented using three mechanisms:

- Community strings to identify authorized managers.
- Read-only or read-write permissions to restrict permitted operations.
- ACLs to restrict permitted source addresses.
- SNMP views to restrict accessible managed objects.

These mechanisms can be combined to provide granular access control.

## Lab Topology

The following topology is used throughout this page:

```text
        NMS                         R1
   Ubuntu Linux                  IOS XE
   192.0.2.100                  192.0.2.1
        |                           |
        +---------------------------+
                192.0.2.0/24
```

R1 is the SNMP agent, and the Ubuntu host functions as the SNMP manager.

Configure R1:

```text
R1(config)# interface GigabitEthernet1
R1(config-if)# ip address 192.0.2.1 255.255.255.0
R1(config-if)# no shutdown
!
R1(config)# interface Loopback0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
```

Configure the Ubuntu host:

```bash
sudo ip address add 192.0.2.100/24 dev ens2
sudo ip link set ens2 up
```

Replace `ens2` with the appropriate interface name.

Install the Net-SNMP utilities if they are not already installed:

```bash
sudo apt update
sudo apt install -y snmp
```

Verify connectivity to R1:

```bash
ping 192.0.2.1
```

The examples in this page use numeric OIDs so that additional MIB modules do not need to be installed on the NMS.

## Community Strings

A community string is included in each SNMPv1 or SNMPv2c message.

When an SNMP agent receives a request, it examines the community string to determine whether the request is authorized.

```text
SNMP Manager                          SNMP Agent

     | -------- GetRequest ---------> |
     |       Community: JITL-RO       |
     |       OID: sysName.0           |
     |                                |
     | <--------- Response ---------- |
     |       Community: JITL-RO       |
     |       sysName.0 = R1           |
```

Community strings are case-sensitive.

For example, `JITL-RO` and `jitl-ro` are different community strings.

Because the community string is transmitted in cleartext, an attacker capable of capturing SNMP traffic can obtain the community string.

### Community String Configuration

The `snmp-server community` command configures a community string on IOS XE.

The basic command syntax is:

```text
snmp-server community <string> [view <view-name>] [ro | rw] [<acl>]
```

| Parameter | Description |
|---|---|
| `string` | Community string used to access the SNMP agent |
| `view` | Restricts access to objects included in the specified SNMP view |
| `ro` | Grants read-only access |
| `rw` | Grants read-write access |
| `acl` | Restricts the addresses from which requests are accepted |

Configuring a community string enables the SNMP agent if it is not already enabled.

A separate command to enable SNMPv2c polling is not required.

The default access mode is read-only.

For example, the following two commands are functionally equivalent:

```text
R1(config)# snmp-server community JITL-RO
```

```text
R1(config)# snmp-server community JITL-RO ro
```

### SNMPv1 and SNMPv2c

The `snmp-server community` command does not specify an SNMP version.

The configured community string can be used by both SNMPv1 and SNMPv2c managers.

For example:

```text
R1(config)# snmp-server community JITL-RO ro
```

The following SNMPv1 request can use this community:

```bash
snmpget -v1 -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.5.0
```

The following SNMPv2c request can also use this community:

```bash
snmpget -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.5.0
```

Both requests retrieve `sysName.0`.

The SNMP manager specifies which protocol version is used in its requests.

Features specific to SNMPv2c, such as GetBulkRequest and 64-bit counters, cannot be used in SNMPv1 requests.

## Read-Only and Read-Write Access

A community string can provide either read-only or read-write access.

| Access Mode | GET Operations | SET Operations |
|---|---|---|
| Read-only (`ro`) | Permitted | Denied |
| Read-write (`rw`) | Permitted | Permitted |

GET operations include GetRequest, GetNextRequest, and GetBulkRequest.

Read-write access permits modification only of objects that support write operations.

It does not make inherently read-only objects writable.

### Read-Only Community

Configure a read-only community:

```text
R1(config)# snmp-server community JITL-RO ro
```

Retrieve the system name from the NMS:

```bash
snmpget -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.5.0
```

Example output:

```text
iso.3.6.1.2.1.1.5.0 = STRING: "R1"
```

Retrieve the system uptime:

```bash
snmpget -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.3.0
```

Retrieve interface descriptions:

```bash
snmpwalk -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.2.2.1.2
```

The NMS can retrieve information using the read-only community but cannot modify managed objects.

### Read-Write Community

Configure a read-write community:

```text
R1(config)# snmp-server community JITL-RW rw
```

The NMS can use this community to perform both GET and SET operations.

Configure the initial system location on R1:

```text
R1(config)# snmp-server location Tokyo
```

Retrieve the system location (`sysLocation.0`):

```bash
snmpget -v2c -c JITL-RW 192.0.2.1 1.3.6.1.2.1.1.6.0
```

Example output:

```text
iso.3.6.1.2.1.1.6.0 = STRING: "Tokyo"
```

Modify the system location from the NMS:

```bash
snmpset -v2c -c JITL-RW 192.0.2.1 1.3.6.1.2.1.1.6.0 s "Sapporo"
```

The `s` argument specifies that the supplied value is a string.

Verify the configuration on R1:

```text
R1# show running-config | include snmp-server location
snmp-server location Sapporo
```

The SNMP SetRequest modifies the running configuration.

As with a configuration change made through the CLI, saving the running configuration is necessary to preserve the change across reloads.

### Attempting a SET Operation with a Read-Only Community

Attempt to modify the system location using the read-only community:

```bash
snmpset -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.6.0 s "Tokyo"
```

The operation fails because `JITL-RO` does not provide write access.

Verify that the system location remains unchanged:

```bash
snmpget -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.6.0
```

Expected value:

```text
iso.3.6.1.2.1.1.6.0 = STRING: "Sapporo"
```

### Incorrect Community Strings

Attempt to retrieve the system name using an incorrect community string:

```bash
snmpget -v2c -c INCORRECT 192.0.2.1 1.3.6.1.2.1.1.5.0
```

Expected result:

```text
Timeout: No Response from 192.0.2.1.
```

The agent discards requests containing an unrecognized community string.

A timeout does not necessarily indicate a network connectivity problem. It can also indicate an SNMP access control problem.

## System Information Configuration

IOS XE supports configuring descriptive information that can be retrieved using SNMP.

Common configuration commands include:

```text
R1(config)# snmp-server contact admin@example.com
R1(config)# snmp-server location Sapporo
```

These commands configure the following objects:

| Command | Managed Object | OID |
|---|---|---|
| `snmp-server contact` | sysContact.0 | `1.3.6.1.2.1.1.4.0` |
| `snmp-server location` | sysLocation.0 | `1.3.6.1.2.1.1.6.0` |

The `sysName.0` object normally reflects the device's configured hostname.

Retrieve all accessible system objects:

```bash
snmpwalk -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1
```

The contact and location settings are descriptive information for network management purposes. They do not affect packet forwarding.

## Restricting SNMP Access with ACLs

By default, a community string without an associated ACL can be used from any source address that can reach the SNMP agent.

An ACL can restrict the source addresses from which a particular community string can be used.

For example, only the NMS at `192.0.2.100` should be permitted to use the `JITL-RO` community.

```text
                         R1
                          |
             +------------+------------+
             |                         |
            NMS                    Other Host
       192.0.2.100                 192.0.2.200
             |                         |
          Permitted                  Denied
```

### Standard Numbered ACL

Configure a standard ACL permitting the NMS:

```text
R1(config)# access-list 10 permit host 192.0.2.100
```

Associate the ACL with the community string:

```text
R1(config)# snmp-server community JITL-RO ro 10
```

The community can now be used only by managers whose source addresses are permitted by ACL 10.

The implicit deny at the end of the ACL denies all other source addresses.

The ACL does not need to be applied to an interface using `ip access-group`.

It is referenced directly by the SNMP community configuration.

### Standard Named ACL

A named ACL can also be associated with a community string.

```text
R1(config)# ip access-list standard SNMP-MANAGERS
R1(config-std-nacl)# permit host 192.0.2.100
!
R1(config)# snmp-server community JITL-RO ro SNMP-MANAGERS
R1(config)# snmp-server community JITL-RW rw SNMP-MANAGERS
```

Both communities are restricted to the authorized NMS.

Configure the ACL before referencing it in the community configuration. Do not assume that referencing an undefined ACL will deny all SNMP access.

### Verifying ACL Restrictions

From the NMS, retrieve the system name:

```bash
snmpget -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.5.0
```

The request should succeed.

To test the restriction without adding another Linux host, temporarily change the NMS's IP address:

```bash
sudo ip address del 192.0.2.100/24 dev ens2
sudo ip address add 192.0.2.200/24 dev ens2
```

Repeat the SNMP request:

```bash
snmpget -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.5.0
```

The request should time out because the new source address is not permitted by the ACL.

Restore the authorized IP address:

```bash
sudo ip address del 192.0.2.200/24 dev ens2
sudo ip address add 192.0.2.100/24 dev ens2
```

Verify the ACL on R1:

```text
R1# show ip access-lists SNMP-MANAGERS
```

### ACLs Are Community-Specific

An ACL associated with a community string restricts access through that community string.

It does not automatically restrict access through other community strings.

For example:

```text
R1(config)# snmp-server community JITL-RO ro SNMP-MANAGERS
R1(config)# snmp-server community JITL-RW rw
```

In this configuration:

- `JITL-RO` can only be used from source addresses permitted by `SNMP-MANAGERS`.
- `JITL-RW` can be used from any source address with connectivity to the agent.

Each community must be appropriately restricted.

### IPv6 Access Restrictions

SNMP also supports communication over IPv6.

An IPv6 ACL can be associated with a community using the `ipv6` keyword.

For example:

```text
R1(config)# ipv6 access-list SNMP-MANAGERS-V6
R1(config-ipv6-acl)# permit ipv6 host 2001:db8:1::100 any
!
R1(config)# snmp-server community JITL-RO ro ipv6 SNMP-MANAGERS-V6 SNMP-MANAGERS
```

This configuration associates both an IPv6 ACL and an IPv4 ACL with the community.

The IPv6 ACL restricts requests received over IPv6, while the IPv4 ACL restricts requests received over IPv4.

Support for particular ACL syntax can vary by platform and software release.

## SNMP Views

An ACL restricts **which managers** can access the SNMP agent.

An SNMP view restricts **which managed objects** an authorized manager can access.

SNMP views are not exclusive to SNMPv3. They can also be associated with SNMPv1 and SNMPv2c community strings.

An SNMP view consists of included and excluded OID subtrees.

### View Configuration

The command syntax is:

```text
snmp-server view <view-name> <oid-tree> {included | excluded}
```

| Parameter | Description |
|---|---|
| `view-name` | Name of the SNMP view |
| `oid-tree` | OID subtree to include or exclude |
| `included` | Includes objects within the specified subtree |
| `excluded` | Excludes objects within the specified subtree |

The OID subtree can be specified using a recognized symbolic name or a numeric OID.

For example, the following commands specify the same subtree:

```text
R1(config)# snmp-server view SYSTEM-VIEW system included
```

```text
R1(config)# snmp-server view SYSTEM-VIEW 1.3.6.1.2.1.1 included
```

A view can contain multiple included and excluded subtrees.

Defining a view does not automatically restrict an existing community. The view must be associated with the community.

### Including a Specific OID Subtree

Configure a view that permits access only to the `system` subtree:

```text
R1(config)# snmp-server view SYSTEM-VIEW system included
```

Associate the view with a community:

```text
R1(config)# snmp-server community SYSTEM-RO view SYSTEM-VIEW ro SNMP-MANAGERS
```

The `SYSTEM-RO` community provides:

- Access only from authorized NMS addresses.
- Read-only access.
- Access only to objects within the `system` subtree.

```text
mib-2 (1.3.6.1.2.1)
 |
 +-- system       Included
 |
 +-- interfaces   Not included
 |
 +-- ip           Not included
 |
 +-- tcp          Not included
 |
 +-- udp          Not included
```

Retrieve the system name:

```bash
snmpget -v2c -c SYSTEM-RO 192.0.2.1 1.3.6.1.2.1.1.5.0
```

The request succeeds because `sysName.0` belongs to the included subtree.

Attempt to retrieve the number of interfaces:

```bash
snmpget -v2c -c SYSTEM-RO 192.0.2.1 1.3.6.1.2.1.2.1.0
```

The requested object (`ifNumber.0`) is outside the permitted subtree.

The agent does not return its value. An SNMPv2c GET request for an object hidden by a view can return a `noSuchObject` exception.

### Including Multiple OID Subtrees

A view can include multiple independent subtrees.

For example, configure a view that permits access to system information and interface information:

```text
R1(config)# snmp-server view MONITORING-VIEW system included
R1(config)# snmp-server view MONITORING-VIEW interfaces included
R1(config)# snmp-server view MONITORING-VIEW ifMIB included
```

Associate the view with a read-only community:

```text
R1(config)# snmp-server community MONITORING-RO view MONITORING-VIEW ro SNMP-MANAGERS
```

The view includes the following subtrees:

| Subtree | OID | Purpose |
|---|---|---|
| system | `1.3.6.1.2.1.1` | General system information |
| interfaces | `1.3.6.1.2.1.2` | Basic interface information |
| ifMIB | `1.3.6.1.2.1.31` | Additional interface information |

The `ifMIB` subtree includes the high-capacity interface counters, such as `ifHCInOctets` and `ifHCOutOctets`.

Including only the `interfaces` subtree does not include these high-capacity counters because they are located in a different OID subtree.

Verify access to interface descriptions:

```bash
snmpwalk -v2c -c MONITORING-RO 192.0.2.1 1.3.6.1.2.1.2.2.1.2
```

Verify access to high-capacity inbound octet counters:

```bash
snmpwalk -v2c -c MONITORING-RO 192.0.2.1 1.3.6.1.2.1.31.1.1.1.6
```

### Excluding a Specific OID Subtree

An SNMP view can include a broad subtree while excluding a more specific subtree.

For example, permit access to the standard `mib-2` subtree but exclude the `system` subtree:

```text
R1(config)# snmp-server view RESTRICTED-VIEW mib-2 included
R1(config)# snmp-server view RESTRICTED-VIEW system excluded
```

Associate the view with a community:

```text
R1(config)# snmp-server community RESTRICTED-RO view RESTRICTED-VIEW ro SNMP-MANAGERS
```

```text
mib-2 (1.3.6.1.2.1)   Included
 |
 +-- system            Excluded
 |
 +-- interfaces        Included
 |
 +-- ip                Included
 |
 +-- tcp               Included
 |
 +-- udp               Included
```

The more specific `system` exclusion takes precedence over the broader `mib-2` inclusion.

Verify that the system name cannot be retrieved:

```bash
snmpget -v2c -c RESTRICTED-RO 192.0.2.1 1.3.6.1.2.1.1.5.0
```

Verify that interface information can be retrieved:

```bash
snmpget -v2c -c RESTRICTED-RO 192.0.2.1 1.3.6.1.2.1.2.1.0
```

The order in which the view entries are configured does not determine their precedence.

Unlike an ACL, an SNMP view does not use a top-down, first-match evaluation mechanism. For ordinary subtree entries, the most specific matching subtree determines whether an object is included or excluded.

### Excluding a Specific Object

A view can exclude an individual managed object without excluding its entire parent subtree.

For example, permit access to the `system` subtree except for the system contact information:

```text
R1(config)# snmp-server view SYSTEM-LIMITED system included
R1(config)# snmp-server view SYSTEM-LIMITED sysContact excluded
!
R1(config)# snmp-server community SYSTEM-LIMITED-RO view SYSTEM-LIMITED ro SNMP-MANAGERS
```

The `sysContact` object is excluded, but other objects within the `system` subtree remain accessible.

```text
system
 |
 +-- sysDescr       Included
 +-- sysObjectID    Included
 +-- sysUpTime      Included
 +-- sysContact     Excluded
 +-- sysName        Included
 +-- sysLocation    Included
```

Walk the system subtree:

```bash
snmpwalk -v2c -c SYSTEM-LIMITED-RO 192.0.2.1 1.3.6.1.2.1.1
```

GetNextRequest and GetBulkRequest operations skip objects excluded from the applicable view.

Consequently, an SNMP walk does not display inaccessible objects.

### Including a Broad OID Subtree

The `iso` subtree can be used to define a broad SNMP view:

```text
R1(config)# snmp-server view FULL-VIEW iso included
```

Alternatively, the `internet` subtree encompasses the standard and enterprise-specific management branches discussed in the fundamentals page:

```text
R1(config)# snmp-server view INTERNET-VIEW internet included
```

A broad view does not guarantee access to every possible object.

The agent must implement the requested object, and IOS XE excludes certain security-related MIB subtrees from broad parent inclusions by default.

These include MIBs associated with:

- The User-based Security Model (USM).
- The View-based Access Control Model (VACM).
- SNMP community configuration.

These security-related subtrees require explicit inclusion if access is needed.

Broad views should be avoided when the NMS requires access to only a limited set of objects.

## Combining Views with Read-Write Access

A view can restrict the scope of a read-write community.

For example, an administrator wants to allow the NMS to retrieve and modify system contact and location information but prevent access to all other managed objects.

Configure the following view:

```text
R1(config)# snmp-server view ADMIN-VIEW sysContact included
R1(config)# snmp-server view ADMIN-VIEW sysLocation included
```

Associate the view with a read-write community:

```text
R1(config)# snmp-server community ADMIN-RW view ADMIN-VIEW rw SNMP-MANAGERS
```

The community provides read-write access only to objects included in `ADMIN-VIEW`.

Modify the system contact:

```bash
snmpset -v2c -c ADMIN-RW 192.0.2.1 1.3.6.1.2.1.1.4.0 s "noc@example.com"
```

Modify the system location:

```bash
snmpset -v2c -c ADMIN-RW 192.0.2.1 1.3.6.1.2.1.1.6.0 s "Sapporo"
```

Both operations are permitted.

Attempt to retrieve the system name:

```bash
snmpget -v2c -c ADMIN-RW 192.0.2.1 1.3.6.1.2.1.1.5.0
```

The request cannot retrieve the requested value because `sysName` is not included in the view.

Although the community provides read-write access, both read and write operations are restricted by the associated view.

### Separate Read and Write Permissions

The `snmp-server community` command associates a single view with a community.

For a read-write community, that view determines the scope of both read and write access.

For example, the following configuration does not grant read access to all objects and write access only to system objects:

```text
R1(config)# snmp-server community ADMIN-RW view SYSTEM-VIEW rw
```

Instead, it grants both read and write access within `SYSTEM-VIEW`, subject to each object's inherent access permissions.

Separate SNMP read and write views can be configured using the group-based access control mechanism discussed in the SNMPv3 page.

## SNMP Access Control Summary

SNMPv2c access control involves several independent restrictions.

```text
              Incoming SNMP Request
                        |
                        v
           Valid Community String?
                        |
                       Yes
                        |
                        v
           Source Permitted by ACL?
                        |
                       Yes
                        |
                        v
          Operation Permitted by RO/RW?
                        |
                       Yes
                        |
                        v
           Object Permitted by View?
                        |
                       Yes
                        |
                        v
             Process SNMP Operation
```

This diagram represents the logical access requirements rather than a guaranteed internal processing order.

For an operation to succeed, all applicable access restrictions must be satisfied.

Additionally, the requested object must exist and support the requested operation.

Consider the following configuration:

```text
R1(config)# ip access-list standard SNMP-MANAGERS
R1(config-std-nacl)# permit host 192.0.2.100
!
R1(config)# snmp-server view SYSTEM-VIEW system included
!
R1(config)# snmp-server community SYSTEM-RO view SYSTEM-VIEW ro SNMP-MANAGERS
```

| Access Attempt | Result |
|---|---|
| Correct community, authorized source, GET sysName.0 | Permitted |
| Correct community, unauthorized source, GET sysName.0 | Denied |
| Incorrect community, authorized source, GET sysName.0 | Denied |
| Correct community, authorized source, SET sysLocation.0 | Denied |
| Correct community, authorized source, GET ifNumber.0 | Denied |

Each access attempt must satisfy the community, ACL, operation, and view requirements.

## SNMP Groups and Community Strings

Although the `snmp-server community` command provides a convenient method of configuring SNMPv1 and SNMPv2c access, IOS XE internally uses group-based access control mechanisms.

Configuring a community string automatically creates corresponding SNMPv1 and SNMPv2c groups.

For example:

```text
R1(config)# snmp-server community JITL-RO ro SNMP-MANAGERS
```

Display the SNMP groups:

```text
R1# show snmp group
```

The output can include groups associated with `JITL-RO` for the `v1` and `v2c` security models.

The group information includes fields such as:

- Security model.
- Read view.
- Write view.
- Notify view.
- Associated access list.

This explains why `show snmp group` can display group entries even if no explicit `snmp-server group` commands have been configured.

The default read view is commonly displayed as `v1default` when no explicit view is associated with the community.

## SNMP Polling and Notifications

Configuring an SNMP community provides polling access to the agent.

It does not, by itself, configure the router to send traps or informs to the NMS.

For example:

```text
R1(config)# snmp-server community JITL-RO ro
```

This configuration allows authorized managers to query R1.

However, R1 does not know which NMS should receive its notifications.

Notification recipients are configured using the `snmp-server host` command.

For example:

```text
R1(config)# snmp-server host 192.0.2.100 traps version 2c JITL-RO
```

The `version 2c` keywords specify the version used for notifications sent to this recipient. They do not restrict the versions permitted for incoming polling requests.

Notification configuration is covered in [SNMP Traps, Informs, and Notifications](notifications.md).

## Verification

### Display Community Strings

```text
R1# show snmp community
```

This command displays information about configured SNMP communities.

Also examine the running configuration:

```text
R1# show running-config | include snmp-server community
```

For example:

```text
snmp-server community JITL-RO RO SNMP-MANAGERS
snmp-server community JITL-RW RW SNMP-MANAGERS
snmp-server community SYSTEM-RO view SYSTEM-VIEW RO SNMP-MANAGERS
```

### Display SNMP Views

```text
R1# show snmp view
```

Use this command to verify:

- Configured view names.
- Included OID subtrees.
- Excluded OID subtrees.

Remember that IOS XE can display built-in views in addition to manually configured views.

### Display SNMP Groups

```text
R1# show snmp group
```

This command displays the access control groups associated with the SNMP configuration.

It can be used to examine the read and write views associated with SNMPv1 and SNMPv2c communities.

### Display SNMP Statistics

```text
R1# show snmp
```

The output includes information about SNMP packets and operations.

Relevant counters include:

- Received SNMP packets.
- Unsupported SNMP versions.
- Unknown community names.
- Illegal operations for supplied community names.
- GET requests.
- GET-NEXT requests.
- SET requests.
- Requested variables.
- Altered variables.
- Sent SNMP packets.

These counters are useful for differentiating between network connectivity problems and SNMP access control problems.

For example, an increasing unknown-community counter indicates that SNMP packets are reaching the agent but the supplied community string is not recognized.

### Display SNMP OID Statistics

On supported platforms, the following command displays statistics about recently requested OIDs:

```text
R1# show snmp stats oid
```

This can help identify frequently queried managed objects and troubleshoot excessive SNMP polling.

### Verify SNMP from the NMS

Verification should also be performed from the SNMP manager.

Useful Net-SNMP commands include:

| Command | Purpose |
|---|---|
| `snmpget` | Retrieve specific object instances |
| `snmpgetnext` | Retrieve the next accessible object instance |
| `snmpbulkget` | Retrieve multiple successive object instances |
| `snmpwalk` | Walk an OID subtree using GetNextRequest |
| `snmpbulkwalk` | Walk an OID subtree using GetBulkRequest |
| `snmpset` | Modify writable object instances |

The following command options are particularly useful:

| Option | Purpose |
|---|---|
| `-v2c` | Use SNMPv2c |
| `-c` | Specify the community string |
| `-On` | Display numeric OIDs |
| `-t` | Specify the request timeout in seconds |
| `-r` | Specify the number of retries |

For example, send a request with a one-second timeout and no retries:

```bash
snmpget -v2c -c JITL-RO -t 1 -r 0 192.0.2.1 1.3.6.1.2.1.1.5.0
```

Reducing the timeout and retry count is useful when deliberately testing invalid community strings or ACL restrictions.

## Removing Community Strings and Views

Remove a community string:

```text
R1(config)# no snmp-server community JITL-RO
```

This removes polling access through that community string.

Remove a specific entry from a view:

```text
R1(config)# no snmp-server view RESTRICTED-VIEW system excluded
```

Other entries in the same view remain configured.

Remove the entire view:

```text
R1(config)# no snmp-server view RESTRICTED-VIEW
```

Before removing a view, check whether existing communities or groups reference it.

Verify the resulting configuration:

```text
R1# show snmp community
R1# show snmp view
R1# show snmp group
```

## Complete Configuration Example

The following configuration provides restricted SNMPv2c access for an NMS at `192.0.2.100`.

Requirements:

- Only the authorized NMS can poll R1.
- The monitoring community can retrieve system and interface information.
- The administrative community can retrieve and modify system contact and location information.
- The monitoring community cannot modify any managed objects.
- The administrative community cannot access unrelated managed objects.

```text
R1(config)# ip access-list standard SNMP-MANAGERS
R1(config-std-nacl)# permit host 192.0.2.100
!
R1(config)# snmp-server view MONITORING-VIEW system included
R1(config)# snmp-server view MONITORING-VIEW interfaces included
R1(config)# snmp-server view MONITORING-VIEW ifMIB included
!
R1(config)# snmp-server view ADMIN-VIEW sysContact included
R1(config)# snmp-server view ADMIN-VIEW sysLocation included
!
R1(config)# snmp-server community MONITORING-RO view MONITORING-VIEW ro SNMP-MANAGERS
R1(config)# snmp-server community ADMIN-RW view ADMIN-VIEW rw SNMP-MANAGERS
!
R1(config)# snmp-server contact admin@example.com
R1(config)# snmp-server location Sapporo
```

If following the earlier exercises, remove any additional communities that provide broader access before testing this configuration.

### Verification Tests

| Test | Expected Result |
|---|---|
| MONITORING-RO: GET sysName.0 | Success |
| MONITORING-RO: GET ifNumber.0 | Success |
| MONITORING-RO: GET sysLocation.0 | Success |
| MONITORING-RO: SET sysLocation.0 | Failure |
| ADMIN-RW: GET sysLocation.0 | Success |
| ADMIN-RW: SET sysLocation.0 | Success |
| ADMIN-RW: GET sysName.0 | Failure |
| ADMIN-RW: GET ifNumber.0 | Failure |
| Either community from an unauthorized source | Failure |
| Incorrect community from an authorized source | Failure |

These tests verify the combined effects of community strings, ACLs, views, and read/write permissions.

## Security Considerations

SNMPv2c does not provide cryptographic protection for SNMP messages.

Community strings and management data can be observed by an attacker capable of capturing the traffic.

ACLs and views reduce the scope of permitted access but do not protect the community string or management data during transmission.

Recommended practices when SNMPv2c must be used include:

- Use unique, difficult-to-guess community strings.
- Avoid commonly used community strings such as `public` and `private`.
- Restrict every community using an ACL.
- Restrict accessible managed objects using SNMP views.
- Use read-only communities whenever possible.
- Avoid unrestricted read-write communities.
- Use a dedicated management network or management VRF when appropriate.
- Protect the management plane against excessive SNMP traffic.
- Remove unused community strings.

SNMPv3 with authentication and privacy is preferred when supported by the managed devices and NMS.

## Key Concepts

- SNMPv2c uses case-sensitive community strings for access control.
- Community strings are transmitted without encryption.
- The `snmp-server community` command configures an SNMP community.
- Configuring a community enables the SNMP agent if it is not already enabled.
- Configured community strings can be used by both SNMPv1 and SNMPv2c.
- Read-only access is the default community access mode.
- Read-only communities permit GET operations but not SET operations.
- Read-write communities permit GET and SET operations on authorized objects, subject to the objects' inherent access permissions.
- ACLs restrict the source addresses from which a community can be used.
- ACLs associated with communities do not need to be applied to interfaces.
- SNMP views restrict access to managed objects.
- SNMP views can be used with SNMPv1, SNMPv2c, and SNMPv3.
- Views consist of included and excluded OID subtrees.
- The most specific matching subtree determines whether an object is included or excluded when ordinary subtree entries are used.
- Objects outside the permitted view are skipped during GetNextRequest and GetBulkRequest operations.
- The `snmp-server community` command associates a single view with a community.
- Community configuration automatically creates corresponding SNMPv1 and SNMPv2c groups.
- Configuring polling access does not automatically configure notification recipients.
- The `show snmp community`, `show snmp view`, `show snmp group`, and `show snmp` commands are useful for verification.