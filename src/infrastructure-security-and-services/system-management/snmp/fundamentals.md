# SNMP Architecture, MIBs, and OIDs

The Simple Network Management Protocol (SNMP) provides a standardized mechanism for retrieving and modifying information on managed devices and receiving notifications about network events.

Understanding SNMP architecture and the organization of managed objects is important for configuring SNMP access restrictions, interpreting monitoring data, and troubleshooting SNMP communication.

## SNMP Architecture

SNMP uses a manager-agent architecture.

The primary components are:

- **Network Management Station (NMS):** A system running network management software.
- **SNMP manager:** An application that sends SNMP requests and processes responses and notifications.
- **SNMP agent:** Software running on a managed device that provides access to managed objects.
- **Management Information Base (MIB):** A structured collection of managed object definitions.

```text
       Network Management Station (NMS)
      +--------------------------------+
      |          SNMP Manager          |
      |                                |
      |  Monitoring, Alerting, Graphs  |
      +---------------+----------------+
                      |
                      | SNMP
                      |
      +---------------+----------------+
      |               R1               |
      |                                |
      |           SNMP Agent           |
      |                |               |
      |        Managed Objects         |
      |                |               |
      |      IOS XE System State       |
      +--------------------------------+
```

The SNMP agent provides an interface between the SNMP manager and the internal state of the managed device.

For example, an SNMP manager can retrieve an interface's inbound traffic counter without knowing how IOS XE internally maintains that counter.

The manager can store retrieved values in a database, generate graphs, calculate statistics, and generate alerts when specified conditions occur.

These functions are performed by the network management application, not by SNMP itself.

### SNMP Engines

An **SNMP engine** provides the fundamental message-processing and security services used by SNMP applications.

An SNMP engine includes the following subsystems:

| Subsystem | Purpose |
|---|---|
| Dispatcher | Sends and receives SNMP messages and dispatches them to the appropriate message processing model |
| Message Processing Subsystem | Processes messages according to the SNMP version |
| Security Subsystem | Provides message security services |
| Access Control Subsystem | Determines whether access to managed objects is permitted |

Each SNMP engine is identified by an **SNMP engine ID**.

The engine ID is particularly important in SNMPv3, in which it is used for security processing and key localization.

SNMP engine IDs are covered in more detail in [SNMPv3 Security Models, Groups, and Users](snmpv3.md).

## SNMP Transport

SNMP typically uses UDP.

The standard destination ports are:

| UDP Port | Purpose |
|---|---|
| 161 | SNMP requests sent to an agent |
| 162 | SNMP notifications sent to a notification receiver |

### Request and Response Communication

The SNMP manager typically sends a request from an ephemeral UDP source port to UDP port 161 on the agent.

The agent sends its response back to the source port of the request.

```text
SNMP Manager                              SNMP Agent
192.0.2.100                               192.0.2.1

     | ----------- GetRequest -----------> |
     |       UDP 49152 -> UDP 161          |
     |                                     |
     | <----------- Response ------------- |
     |       UDP 161 -> UDP 49152          |
```

### Notification Communication

An SNMP notification originator typically sends notifications to UDP port 162 on the notification receiver.

```text
SNMP Manager                              SNMP Agent
192.0.2.100                               192.0.2.1

     | <----------- SNMP Trap ------------ |
     |            UDP dst 162              |
```

If an inform is used instead of a trap, the notification receiver sends a response to acknowledge receipt.

UDP port 162 is not used for ordinary polling responses.

When implementing ACLs or firewalls between an NMS and managed devices, consider both the direction of communication and the relevant UDP ports.

## Management Information Base (MIB)

A **Management Information Base (MIB)** defines managed objects that can be accessed using SNMP.

A MIB module defines information such as:

- Object names.
- Object identifiers.
- Data types.
- Access permissions.
- Object descriptions.
- Relationships between managed objects.
- Table structures and indexes.
- Notification definitions.

A MIB module defines the structure and meaning of managed information rather than storing the current operational values of a device.

For example, a MIB module defines an object representing an interface's inbound octet counter. The SNMP agent obtains the actual counter value from the managed device when the object is queried.

This distinction can be compared to YANG-based management:

| Management Protocol | Data Modeling Mechanism |
|---|---|
| SNMP | MIB modules defined using SMI |
| NETCONF | YANG models |
| RESTCONF | YANG models |

The **Structure of Management Information (SMI)** defines the rules used to describe managed objects in MIB modules.

SMIv2 is based on a subset of Abstract Syntax Notation One (ASN.1).

SNMP messages use Basic Encoding Rules (BER) to encode their ASN.1-based message structures.

### Standard and Vendor-Specific MIBs

MIB modules can define standardized objects or vendor-specific objects.

Standard MIB modules allow an NMS to monitor devices from multiple vendors using a common set of managed objects.

Examples include:

| MIB Module | Purpose |
|---|---|
| SNMPv2-MIB | General system information and SNMP statistics |
| IF-MIB | Interface information, status, and traffic counters |
| IP-MIB | IP-related information and statistics |
| TCP-MIB | TCP information and statistics |
| UDP-MIB | UDP information and statistics |
| ENTITY-MIB | Physical and logical device inventory |
| ENTITY-SENSOR-MIB | Hardware sensor information |
| BGP4-MIB | BGP information |
| OSPF-MIB | OSPF information |

Vendor-specific MIB modules provide access to information that is not necessarily represented in standard MIB modules.

Examples of Cisco-specific MIB modules include:

| MIB Module | Purpose |
|---|---|
| CISCO-PROCESS-MIB | CPU and process information |
| CISCO-MEMORY-POOL-MIB | Memory pool statistics |
| CISCO-ENVMON-MIB | Environmental monitoring |
| CISCO-CDP-MIB | CDP information |
| CISCO-CONFIG-MAN-MIB | Configuration management information |
| CISCO-CLASS-BASED-QOS-MIB | Class-based QoS configuration and statistics |

MIB support varies depending on the device platform, software version, and enabled features.

Loading a MIB module into an NMS does not cause the managed device to support the objects defined in that module.

The SNMP agent must implement those objects.

## Object Identifiers (OIDs)

An **Object Identifier (OID)** is a numerical identifier representing a node in a hierarchical namespace.

SNMP uses OIDs to identify managed objects and their instances.

An OID consists of a sequence of integers separated by periods.

For example:

```text
1.3.6.1.2.1.1.5.0
```

This OID identifies the `sysName.0` object instance, which represents the system name.

### OID Hierarchy

OIDs are organized in a hierarchical tree.

The following diagram illustrates some of the branches relevant to SNMP:

```text
iso (1)
 |
 +-- org (3)
      |
      +-- dod (6)
           |
           +-- internet (1)
                |
                +-- directory (1)
                |
                +-- mgmt (2)
                |    |
                |    +-- mib-2 (1)
                |         |
                |         +-- system (1)
                |         |
                |         +-- interfaces (2)
                |         |
                |         +-- ip (4)
                |         |
                |         +-- tcp (6)
                |         |
                |         +-- udp (7)
                |         |
                |         +-- snmp (11)
                |
                +-- experimental (3)
                |
                +-- private (4)
                     |
                     +-- enterprises (1)
                          |
                          +-- cisco (9)
```

Two particularly important OID branches are:

| OID | Name | Purpose |
|---|---|---|
| `1.3.6.1.2.1` | mib-2 | Standard management objects |
| `1.3.6.1.4.1` | enterprises | Enterprise-specific management objects |

The Cisco enterprise OID is:

```text
1.3.6.1.4.1.9
```

Many Cisco-specific managed objects are located within this subtree.

Understanding the OID hierarchy is important when configuring SNMP views because a view can include or exclude entire OID subtrees.

For example, an SNMP view can permit access to standard management objects while excluding Cisco-specific objects.

### Numeric and Symbolic OIDs

An OID can be represented using numeric or symbolic notation.

The following identify the same object instance:

```text
1.3.6.1.2.1.1.5.0

SNMPv2-MIB::sysName.0
```

The symbolic notation includes:

- `SNMPv2-MIB`: The MIB module name.
- `sysName`: The object name.
- `.0`: The instance identifier.

SNMP messages encode OIDs numerically using BER. Symbolic object names are primarily used by management applications and administrators.

An SNMP manager can retrieve an object using its numeric OID without loading the corresponding MIB module.

However, loading the MIB module allows the application to interpret symbolic names, enumerated values, data types, units, and object descriptions.

## Managed Object Instances

An object definition and an object instance are distinct concepts.

An object definition describes a particular type of managed information.

An object instance represents an individual occurrence of that object on a managed device.

There are two important categories of managed objects:

- Scalar objects.
- Tabular objects.

### Scalar Objects

A **scalar object** has a single instance within an SNMP context.

The instance of a scalar object is identified by appending `.0` to its object OID.

For example:

```text
sysName

Object OID:
1.3.6.1.2.1.1.5

Object instance OID:
1.3.6.1.2.1.1.5.0
```

When retrieving a scalar object using a GetRequest, the instance identifier must be included.

For example, using Net-SNMP:

```bash
snmpget -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.5.0
```

Example output:

```text
SNMPv2-MIB::sysName.0 = STRING: R1
```

If the `.0` suffix is omitted, the requested OID does not identify a valid scalar object instance.

The following are common scalar objects:

| Object Instance | Numeric OID | Description |
|---|---|---|
| `sysDescr.0` | `1.3.6.1.2.1.1.1.0` | System description |
| `sysObjectID.0` | `1.3.6.1.2.1.1.2.0` | Vendor-assigned identifier of the managed system |
| `sysUpTime.0` | `1.3.6.1.2.1.1.3.0` | Time since the network management portion of the system was initialized |
| `sysContact.0` | `1.3.6.1.2.1.1.4.0` | System contact information |
| `sysName.0` | `1.3.6.1.2.1.1.5.0` | System name |
| `sysLocation.0` | `1.3.6.1.2.1.1.6.0` | System location |
| `ifNumber.0` | `1.3.6.1.2.1.2.1.0` | Number of network interfaces |

Note that `sysUpTime.0` represents the uptime of the network management subsystem, which is not necessarily identical to the device's uptime.

### Tabular Objects

A **tabular object** represents information organized into a table.

For example, a router has multiple interfaces, each with its own description, operational status, and traffic counters.

These values cannot be represented by a single scalar object.

The interface table (`ifTable`) organizes interface information into rows and columns.

Each row is identified by an interface index (`ifIndex`).

Consider the following example:

| ifIndex | ifDescr | ifAdminStatus | ifOperStatus |
|---:|---|---|---|
| 1 | GigabitEthernet1 | up | up |
| 2 | GigabitEthernet2 | up | down |
| 3 | GigabitEthernet3 | down | down |
| 4 | Loopback0 | up | up |

Each individual value within the table has an instance OID.

For example, the OID of the `ifDescr` object is:

```text
1.3.6.1.2.1.2.2.1.2
```

Appending the interface index identifies a specific instance:

```text
1.3.6.1.2.1.2.2.1.2.1  = GigabitEthernet1
1.3.6.1.2.1.2.2.1.2.2  = GigabitEthernet2
1.3.6.1.2.1.2.2.1.2.3  = GigabitEthernet3
1.3.6.1.2.1.2.2.1.2.4  = Loopback0
```

Unlike scalar objects, tabular objects do not necessarily use `.0` as their instance suffix.

The suffix is determined by the table's index definition.

Some tables use multiple index components, such as an IP address, a protocol identifier, or a combination of several values.

## Interface Indexes (ifIndex)

The **ifIndex** is a positive integer used to identify an interface within the SNMP interface tables.

An NMS uses ifIndex values to associate interface descriptions, traffic counters, administrative states, operational states, and other interface-related information.

The ifIndex is not necessarily related to the interface's physical port number.

For example, GigabitEthernet1 might have an ifIndex of 5, while GigabitEthernet2 might have an ifIndex of 12.

The following command displays interface indexes on IOS XE:

```text
R1# show snmp mib ifmib ifindex
```

To display the index of a specific interface:

```text
R1# show snmp mib ifmib ifindex GigabitEthernet1
```

Interface indexes are used by numerous MIB modules, not just IF-MIB.

### Interface Status

Two commonly monitored IF-MIB objects are:

- **ifAdminStatus:** The configured administrative state of an interface.
- **ifOperStatus:** The current operational state of an interface.

The possible values of `ifAdminStatus` include:

| Value | Meaning |
|---:|---|
| 1 | up |
| 2 | down |
| 3 | testing |

The possible values of `ifOperStatus` include:

| Value | Meaning |
|---:|---|
| 1 | up |
| 2 | down |
| 3 | testing |
| 4 | unknown |
| 5 | dormant |
| 6 | notPresent |
| 7 | lowerLayerDown |

For example:

| IOS XE Interface State | ifAdminStatus | ifOperStatus |
|---|---|---|
| Administratively enabled and operational | up | up |
| Administratively enabled but physical link down | up | down |
| Administratively shut down | down | down |

The distinction allows an NMS to differentiate between an intentionally disabled interface and an unexpected operational failure.

### ifIndex Persistence

Interface indexes can change after a device reload unless index persistence is provided.

This can cause problems for an NMS that associates historical monitoring data with a particular ifIndex.

For example:

```text
Before Reload:

ifIndex 5 = GigabitEthernet1
ifIndex 6 = GigabitEthernet2

After Reload:

ifIndex 5 = GigabitEthernet2
ifIndex 6 = GigabitEthernet1
```

If the NMS continues associating ifIndex 5 with GigabitEthernet1, it might attribute monitoring data to the wrong interface.

IOS XE supports **ifIndex persistence**, which preserves interface index assignments across device reloads.

Enable ifIndex persistence globally:

```text
R1(config)# snmp-server ifindex persist
```

Enable ifIndex persistence on a specific interface:

```text
R1(config)# interface GigabitEthernet1
R1(config-if)# snmp ifindex persist
```

Explicitly disable persistence on a specific interface:

```text
R1(config)# interface GigabitEthernet1
R1(config-if)# no snmp ifindex persist
```

Remove the interface-specific setting and inherit the global configuration:

```text
R1(config)# interface GigabitEthernet1
R1(config-if)# snmp ifindex clear
```

The interface-specific configuration takes precedence over the global configuration.

Save the configuration to ensure persistence across reloads:

```text
R1# copy running-config startup-config
```

The SNMP service must be enabled for the global ifIndex persistence configuration to be saved.

## SNMP Data Types

MIB objects can use various data types depending on the information they represent.

Common types include:

| Data Type | Description |
|---|---|
| Integer32 | Signed 32-bit integer |
| Unsigned32 | Unsigned 32-bit integer |
| OCTET STRING | Sequence of octets, often representing text or binary data |
| OBJECT IDENTIFIER | An OID |
| IpAddress | IPv4 address |
| Counter32 | Increasing 32-bit counter |
| Counter64 | Increasing 64-bit counter |
| Gauge32 | Unsigned value that can increase or decrease |
| TimeTicks | Time measured in hundredths of a second |

### Counters

A counter increases until it reaches its maximum value, at which point it wraps back to zero.

The maximum values are:

| Counter Type | Maximum Value |
|---|---:|
| Counter32 | 4,294,967,295 |
| Counter64 | 18,446,744,073,709,551,615 |

Counters are commonly used to represent:

- Received packets.
- Transmitted packets.
- Received octets.
- Transmitted octets.
- Interface errors.
- Discarded packets.

A counter generally represents an accumulated quantity rather than a rate.

An NMS calculates rates by comparing counter values obtained at different times.

### Gauges

Unlike a counter, a gauge can increase or decrease during normal operation.

Examples of information that can be represented using gauges include:

- Current interface speed.
- Current resource utilization.
- Number of active sessions.

A gauge does not wrap to zero when it reaches its maximum representable value.

### TimeTicks

TimeTicks represents time in units of one hundredth of a second.

For example:

```text
TimeTicks: 360000
```

This represents:

```text
360000 / 100 = 3600 seconds = 1 hour
```

TimeTicks is used by objects such as `sysUpTime`.

Because TimeTicks is a 32-bit value, it wraps after approximately 497 days.

## Interface Traffic Monitoring

The IF-MIB provides objects for monitoring interface traffic statistics.

Important traffic counters include:

| Object | Counter Type | Description |
|---|---|---|
| ifInOctets | Counter32 | Received octets |
| ifOutOctets | Counter32 | Transmitted octets |
| ifHCInOctets | Counter64 | Received octets |
| ifHCOutOctets | Counter64 | Transmitted octets |
| ifInErrors | Counter32 | Inbound errors |
| ifOutErrors | Counter32 | Outbound errors |
| ifInDiscards | Counter32 | Inbound discards |
| ifOutDiscards | Counter32 | Outbound discards |

The `HC` in `ifHCInOctets` and `ifHCOutOctets` stands for **High Capacity**.

The high-capacity interface counters are located in the extended interface table (`ifXTable`).

### Calculating Throughput

SNMP interface octet counters represent accumulated traffic volumes.

An NMS calculates throughput using the difference between successive counter values:

```text
Throughput (bps) = (Counter Difference * 8) / Polling Interval
```

For example:

| Polling Time | ifHCInOctets |
|---|---:|
| 12:00:00 | 1,000,000,000 |
| 12:01:00 | 1,075,000,000 |

The counter increased by 75,000,000 octets over 60 seconds.

```text
Throughput = (75,000,000 * 8) / 60
           = 10,000,000 bps
           = 10 Mbps
```

If the interface speed is 100 Mbps, the average inbound utilization during the polling interval is 10%.

This represents average throughput over the polling interval, not instantaneous throughput.

### Counter Wraparound

32-bit octet counters are insufficient for reliably monitoring high-speed interfaces over typical polling intervals.

A Counter32 can represent approximately 4.29 billion octets.

At a sustained rate of 1 Gbps:

```text
Wrap Time = (2^32 * 8) / 1,000,000,000
          = approximately 34.36 seconds
```

A 32-bit octet counter can therefore wrap multiple times between consecutive polls.

| Traffic Rate | Counter32 Octet Wrap Time |
|---|---:|
| 10 Mbps | Approximately 57.3 minutes |
| 100 Mbps | Approximately 5.7 minutes |
| 1 Gbps | Approximately 34.4 seconds |
| 10 Gbps | Approximately 3.4 seconds |
| 100 Gbps | Approximately 0.34 seconds |

If only one wrap occurs between polls, the NMS can account for it using modular arithmetic.

However, the NMS cannot reliably determine how many wraps occurred if the counter wraps multiple times between polls.

SNMPv2c and SNMPv3 support Counter64 objects, whereas SNMPv1 does not.

High-capacity counters should be used when monitoring high-speed interfaces.

### Counter Discontinuities

Counter values can also change unexpectedly due to events other than normal wraparound.

Examples include:

- Device reloads.
- SNMP subsystem reinitialization.
- Interface removal and recreation.
- Counter resets that affect the underlying SNMP counters.

The IF-MIB provides the `ifCounterDiscontinuityTime` object to indicate when the interface's counters last experienced a discontinuity.

An NMS can use this information to avoid calculating incorrect traffic rates across a counter discontinuity.

## SNMP Protocol Operations

SNMP exchanges messages containing Protocol Data Units (PDUs).

A PDU identifies the operation being performed and contains information relevant to that operation.

Common PDU types include:

| PDU Type | Purpose |
|---|---|
| GetRequest | Retrieve specified object instances |
| GetNextRequest | Retrieve the next accessible object instance after each specified OID |
| GetBulkRequest | Retrieve multiple successive object instances efficiently |
| SetRequest | Modify specified object instances |
| Response | Return information, operation results, or acknowledgment |
| SNMPv2-Trap | Send an unacknowledged notification |
| InformRequest | Send an acknowledged notification |
| Report | Report certain message-processing or security conditions |

The Report PDU is used in SNMPv3.

### Variable Bindings

SNMP PDUs contain a list of **variable bindings**, commonly called **varbinds**.

A variable binding associates an object instance OID with a value.

For example:

```text
OID:   1.3.6.1.2.1.1.5.0
Value: R1
```

A single SNMP request can reference multiple OIDs.

For example, an NMS can retrieve the system name, system location, and system uptime using a single GetRequest containing three variable bindings.

The Response PDU contains the corresponding values.

### GetRequest

A GetRequest retrieves the values of one or more explicitly specified object instances.

```text
SNMP Manager                            SNMP Agent

     | ---------- GetRequest -----------> |
     |          sysName.0                 |
     |          sysLocation.0             |
     |                                    |
     | <---------- Response ------------- |
     |          sysName.0 = R1            |
     |          sysLocation.0 = Tokyo     |
```

The manager must specify the OIDs of the desired object instances.

For example:

```bash
snmpget -v2c -c JITL-RO 192.0.2.1 \
  SNMPv2-MIB::sysName.0 \
  SNMPv2-MIB::sysLocation.0
```

### GetNextRequest

A GetNextRequest retrieves the next accessible object instance in **lexicographic OID order**.

Lexicographic ordering compares the numerical components of OIDs from left to right.

For example:

```text
1.3.6.1.2.1.1.1.0
1.3.6.1.2.1.1.2.0
1.3.6.1.2.1.1.3.0
1.3.6.1.2.1.1.4.0
```

Assuming these object instances are implemented and accessible, a GetNextRequest specifying the first OID returns the second OID and its value.

```text
SNMP Manager                            SNMP Agent

     | -------- GetNextRequest ---------> |
     |          sysDescr.0                |
     |                                    |
     | <---------- Response ------------- |
     |          sysObjectID.0             |
```

The requested OID does not need to identify an existing object instance.

For example, a GetNextRequest specifying the `system` subtree (`1.3.6.1.2.1.1`) can return its first accessible object instance.

Using Net-SNMP:

```bash
snmpgetnext -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1
```

GetNextRequest is particularly useful when the manager does not know the exact indexes of entries in a MIB table.

Access restrictions affect GetNextRequest operation. Objects excluded from the manager's SNMP view are skipped.

### GetBulkRequest

GetBulkRequest was introduced in SNMPv2 and is supported by SNMPv2c and SNMPv3.

It allows an SNMP manager to retrieve multiple successive object instances using a single request.

Without GetBulkRequest, retrieving multiple successive instances of a table column might require multiple GetNextRequest operations.

```text
GetNextRequest:

Manager                              Agent
   | -------- GetNextRequest --------> |
   | <--------- Response ------------- |
   | -------- GetNextRequest --------> |
   | <--------- Response ------------- |
   | -------- GetNextRequest --------> |
   | <--------- Response ------------- |


GetBulkRequest:

Manager                              Agent
   | -------- GetBulkRequest --------> |
   | <--------- Response ------------- |
   |          Multiple instances       |
```

GetBulkRequest reduces the number of request-response exchanges required to retrieve large amounts of management information.

Two important GetBulkRequest parameters are:

| Parameter | Purpose |
|---|---|
| Non-repeaters | Number of initial requested OIDs for which only one successor is requested |
| Max-repetitions | Maximum number of successive instances requested for each remaining OID |

Consider a GetBulkRequest containing the following OIDs:

```text
sysName
ifDescr
ifOperStatus
```

With the following parameters:

```text
Non-repeaters: 1
Max-repetitions: 3
```

The agent can return the following variable bindings:

```text
sysName.0

ifDescr.1
ifOperStatus.1

ifDescr.2
ifOperStatus.2

ifDescr.3
ifOperStatus.3
```

The first requested OID is processed once, while the remaining OIDs are processed repeatedly.

In this example, the request specifies up to seven returned variable bindings.

An agent can return fewer variable bindings due to response size constraints or the end of the accessible MIB tree.

Using Net-SNMP:

```bash
snmpbulkget -v2c -c JITL-RO -Cn1 -Cr3 192.0.2.1 \
  SNMPv2-MIB::sysName \
  IF-MIB::ifDescr \
  IF-MIB::ifOperStatus
```

The options specify:

- `-Cn1`: One non-repeater.
- `-Cr3`: Three maximum repetitions.

GetBulkRequest does not inherently restrict retrieval to a particular table or subtree. Like GetNextRequest, it follows lexicographic OID order.

### SNMP Walk

An **SNMP walk** retrieves successive object instances within a specified portion of the OID tree.

An SNMP walk is not a distinct SNMP PDU type.

Instead, an application performs a series of GetNextRequest or GetBulkRequest operations.

For example, walking the system subtree:

```bash
snmpwalk -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1
```

Illustrative output:

```text
SNMPv2-MIB::sysDescr.0 = STRING: Cisco IOS XE Software
SNMPv2-MIB::sysObjectID.0 = OID: ...
SNMPv2-MIB::sysUpTime.0 = Timeticks: (360000) 1:00:00.00
SNMPv2-MIB::sysContact.0 = STRING: admin@example.com
SNMPv2-MIB::sysName.0 = STRING: R1
SNMPv2-MIB::sysLocation.0 = STRING: Tokyo
```

The Net-SNMP `snmpwalk` utility uses GetNextRequest operations.

The `snmpbulkwalk` utility uses GetBulkRequest operations:

```bash
snmpbulkwalk -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1
```

The management application stops the walk when the returned OIDs are outside the requested subtree or no more accessible objects exist.

### SetRequest

A SetRequest modifies the values of one or more writable object instances.

For a SetRequest to succeed:

- The requested object instance must support modification.
- The manager must have write access to the object.
- The supplied value must use the appropriate data type.
- The supplied value must satisfy any applicable constraints.

For example, an NMS can modify the system location using a SetRequest targeting `sysLocation.0`.

```text
SNMP Manager                            SNMP Agent

     | ---------- SetRequest -----------> |
     |      sysLocation.0 = Sapporo       |
     |                                    |
     | <---------- Response ------------- |
     |          noError                   |
```

The corresponding Net-SNMP command is:

```bash
snmpset -v2c -c JITL-RW 192.0.2.1 \
  SNMPv2-MIB::sysLocation.0 s "Sapporo"
```

The `s` argument specifies a string value.

This corresponds to modifying the SNMP system location on IOS XE:

```text
R1(config)# snmp-server location Sapporo
```

Not all managed objects are writable.

Granting read-write SNMP access does not make inherently read-only objects writable.

### Response

A Response PDU is used to return the results of a request or acknowledge an InformRequest.

A response can contain:

- Requested object instances and their values.
- The result of a SetRequest.
- Error information.
- An acknowledgment of an InformRequest.

SNMP uses a **request ID** to associate a response with the corresponding request.

### SNMP Exceptions and Errors

SNMPv2c and SNMPv3 support exception values that provide information about unsuccessful retrieval operations.

| Exception | Meaning |
|---|---|
| noSuchObject | No accessible object definition matches the requested OID |
| noSuchInstance | The object exists, but the requested instance does not |
| endOfMibView | There is no accessible object instance after the specified OID |

For example, requesting `sysName` without its `.0` instance identifier can result in `noSuchInstance`.

These exceptions are returned as individual variable binding values.

SNMP Response PDUs also support error-status and error-index fields.

Common error-status values include:

| Error | Description |
|---|---|
| noError | The operation completed without a PDU-level error |
| tooBig | The response cannot fit within applicable message size limits |
| noAccess | Access to the specified object is denied |
| wrongType | A SetRequest specifies an incorrect data type |
| wrongValue | A SetRequest specifies an unacceptable value |
| notWritable | The specified object cannot be modified |

A response containing `noError` does not necessarily indicate that every requested object instance exists. Individual variable bindings can still contain exception values.

### Notification PDUs

SNMP supports two primary notification mechanisms:

- **SNMPv2-Trap:** Sends a notification without requiring acknowledgment.
- **InformRequest:** Sends a notification and requires a Response PDU from the receiver.

Both SNMPv2c and SNMPv3 support traps and informs.

Notifications can contain multiple variable bindings providing information about the reported event.

Notification configuration and operation are covered in [SNMP Traps, Informs, and Notifications](notifications.md).

### Report

The Report PDU is used by SNMPv3 to communicate certain message-processing and security conditions.

For example, Report PDUs can be involved in:

- SNMP engine ID discovery.
- Engine time synchronization.
- Reporting certain authentication and security processing failures.

Not all invalid SNMPv3 messages result in a Report PDU.

## Practical SNMP Testing

Net-SNMP provides command-line utilities that can be used to test SNMP communication from a Linux host.

These utilities allow administrators to test SNMP without deploying a complete network management application.

On Debian-based systems, install the SNMP utilities using:

```bash
sudo apt update
sudo apt install snmp
```

### Lab Topology

```text
        NMS                         R1
   Linux Host                    IOS XE
   192.0.2.100                  192.0.2.1
        |                           |
        +---------------------------+
                192.0.2.0/24
```

Configure R1:

```text
R1(config)# interface GigabitEthernet1
R1(config-if)# ip address 192.0.2.1 255.255.255.0
R1(config-if)# no shutdown
!
R1(config)# snmp-server community JITL-RO ro
R1(config)# snmp-server community JITL-RW rw
R1(config)# snmp-server contact admin@example.com
R1(config)# snmp-server location Tokyo
```

Configure the NMS with the IP address `192.0.2.100/24` and verify IP connectivity to R1.

These unrestricted SNMPv2c communities are intended for an isolated lab environment.

### Retrieve the System Name

```bash
snmpget -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.5.0
```

### Retrieve the System Uptime

```bash
snmpget -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.3.0
```

### Walk the System Subtree

```bash
snmpwalk -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1
```

### Retrieve Interface Descriptions

```bash
snmpwalk -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.2.2.1.2
```

### Retrieve Interface Operational States

```bash
snmpwalk -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.2.2.1.8
```

### Retrieve 64-Bit Inbound Octet Counters

```bash
snmpwalk -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.31.1.1.1.6
```

### Retrieve 64-Bit Outbound Octet Counters

```bash
snmpwalk -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.31.1.1.1.10
```

### Modify the System Location

```bash
snmpset -v2c -c JITL-RW 192.0.2.1 1.3.6.1.2.1.1.6.0 s "Sapporo"
```

Verify the new value:

```bash
snmpget -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.6.0
```

Also verify the configuration on R1:

```text
R1# show running-config | include snmp-server location
```

Attempting the same SetRequest using the read-only community should fail:

```bash
snmpset -v2c -c JITL-RO 192.0.2.1 1.3.6.1.2.1.1.6.0 s "Tokyo"
```

### Display Numeric OIDs

The `-On` option instructs Net-SNMP to display OIDs numerically:

```bash
snmpwalk -v2c -c JITL-RO -On 192.0.2.1 1.3.6.1.2.1.1
```

Example output:

```text
.1.3.6.1.2.1.1.5.0 = STRING: R1
.1.3.6.1.2.1.1.6.0 = STRING: Sapporo
```

Using numeric OIDs avoids dependencies on locally installed MIB modules.

### Translate OIDs

The Net-SNMP `snmptranslate` utility translates between symbolic and numeric OID representations.

Translate a symbolic OID into numeric notation:

```bash
snmptranslate -On SNMPv2-MIB::sysName.0
```

Output:

```text
.1.3.6.1.2.1.1.5.0
```

Display detailed information about a managed object:

```bash
snmptranslate -Td SNMPv2-MIB::sysName
```

The output can include the object's data type, access permissions, status, and description.

Unlike `snmpget` and `snmpwalk`, `snmptranslate` operates locally and does not query an SNMP agent.

The relevant MIB modules must be installed and loaded to perform symbolic translations.

## IOS XE Verification

IOS XE provides commands for examining SNMP operation and managed objects.

Display SNMP message and operation statistics:

```text
R1# show snmp
```

Display managed objects implemented by the SNMP agent:

```text
R1# show snmp mib
```

Display interface index assignments:

```text
R1# show snmp mib ifmib ifindex
```

Display SNMP views:

```text
R1# show snmp view
```

The `show snmp mib` command is useful for investigating the managed objects supported by the device.

However, an object being implemented by the agent does not necessarily mean that every SNMP community or user is authorized to access it.

Detailed verification and troubleshooting procedures are covered in [SNMP Verification and Troubleshooting](verification.md).

## Key Concepts

- SNMP uses a manager-agent architecture.
- An NMS runs management applications that retrieve, store, and analyze information from managed devices.
- SNMP requests are typically sent to UDP port 161, whereas notifications are typically sent to UDP port 162.
- MIB modules define managed objects using SMI.
- SNMP messages use BER encoding.
- OIDs identify nodes in a hierarchical namespace.
- The `1.3.6.1.2.1` subtree contains standard management objects.
- The `1.3.6.1.4.1.9` subtree contains Cisco enterprise-specific objects.
- Scalar object instances use a `.0` suffix.
- Tabular object instances use indexes defined by the corresponding MIB table.
- The ifIndex identifies an interface within SNMP interface tables.
- The `snmp-server ifindex persist` command enables interface index persistence globally.
- The `snmp ifindex persist` command enables persistence on a specific interface.
- Counter32 and Counter64 objects increase and eventually wrap to zero.
- High-capacity 64-bit counters are preferred for monitoring high-speed interfaces.
- SNMPv1 does not support 64-bit counters.
- Gauge32 objects can increase or decrease.
- TimeTicks represents time in hundredths of a second.
- A variable binding associates an OID with a value.
- GetRequest retrieves explicitly specified object instances.
- GetNextRequest retrieves the next accessible object instance in lexicographic OID order.
- GetBulkRequest retrieves multiple successive object instances efficiently.
- An SNMP walk uses GetNextRequest or GetBulkRequest operations.
- SetRequest modifies writable objects when the manager has appropriate access permissions.
- Net-SNMP utilities provide a convenient mechanism for testing SNMP operation.