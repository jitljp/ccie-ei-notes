# 4.3.b SNMP (v2c, v3)

The **Simple Network Management Protocol (SNMP)** is an application-layer protocol used to monitor and manage network devices.

SNMP enables centralized network management by allowing a network management station (NMS) to retrieve information from managed devices, modify supported configuration parameters, and receive notifications about network events.

Common uses of SNMP include:

- Monitoring interface status and traffic statistics.
- Monitoring CPU and memory utilization.
- Monitoring environmental conditions such as temperature and power supply status.
- Monitoring routing protocol and neighbor status.
- Collecting device inventory information.
- Detecting device and interface failures.
- Collecting historical performance data.

Although SNMP supports modifying device parameters, it is primarily used for monitoring in modern networks.

## SNMP Architecture

SNMP uses a manager-agent architecture consisting of three primary components:

| Component | Description |
|---|---|
| SNMP manager | An application that retrieves information from and manages SNMP agents |
| SNMP agent | Software running on a managed device that processes SNMP requests and generates notifications |
| Management Information Base (MIB) | A collection of definitions describing managed objects accessible through SNMP |

The SNMP manager typically runs on a network management station (NMS), whereas SNMP agents run on managed devices such as routers, switches, servers, and firewalls.

```text
                     +------------------+
                     |       NMS        |
                     |   SNMP Manager   |
                     +--------+---------+
                              |
                    Management Network
                              |
             +----------------+----------------+
             |                |                |
      +------+------+  +------+------+  +------+------+
      |     R1      |  |     R2      |  |     SW1     |
      | SNMP Agent  |  | SNMP Agent  |  | SNMP Agent  |
      +-------------+  +-------------+  +-------------+
```

The SNMP manager does not need to establish an interactive CLI session with each managed device. Instead, it retrieves structured information through SNMP messages.

## SNMP Communication

SNMP typically uses UDP as its transport protocol.

| Destination Port | Purpose |
|---|---|
| UDP 161 | SNMP requests sent to an agent |
| UDP 162 | SNMP notifications sent to a notification receiver |

SNMP communication can be divided into two primary categories:

- **Manager-initiated communication:** The manager sends requests to an agent.
- **Agent-initiated communication:** The agent sends notifications to a notification receiver.

### Polling

**Polling** is the process of periodically requesting information from a managed device.

For example, an NMS might retrieve interface traffic counters every five minutes and use the difference between successive counter values to calculate interface throughput.

```text
SNMP Manager                          SNMP Agent

     | -------- GetRequest ---------> |
     |          UDP dst 161           |
     |                                |
     | <--------- Response ---------- |
```

Polling allows an NMS to maintain a regularly updated view of network conditions.

However, polling has several limitations:

- Events occurring between polling intervals might not be detected.
- Short polling intervals increase management traffic and device resource utilization.
- Long polling intervals delay the detection of network problems.

SNMP notifications complement polling by allowing devices to report events without waiting for the next polling interval.

### Notifications

SNMP agents can generate unsolicited notifications when specified events occur.

For example, a router can notify an NMS when one of its interfaces goes down.

There are two primary types of SNMP notifications:

- **Trap:** An unacknowledged notification.
- **Inform:** A notification that requires a response from the receiver.

```text
SNMP Manager                          SNMP Agent

     | <------------ Trap ----------- |
     |          UDP dst 162           |


SNMP Manager                          SNMP Agent

     | <--------- InformRequest ----- |
     |          UDP dst 162           |
     |                                |
     | ----------- Response --------> |
```

Because traps are not acknowledged, the sender does not know whether the receiver successfully received them.

Informs provide greater delivery reliability because the sender can retransmit an inform if a response is not received.

However, informs require additional bandwidth and resources to maintain outstanding notifications and perform retransmissions.

SNMP notifications do not eliminate the need for polling. For example, a device that loses power cannot generate a notification reporting its own power failure.

## MIBs and OIDs

A **Management Information Base (MIB)** defines managed objects, including their data types, access permissions, and positions within a hierarchical namespace.

Each managed object is identified by an **Object Identifier (OID)**.

OIDs are organized in a hierarchical tree structure.

For example:

| Object | Object Instance OID | Description |
|---|---|---|
| `sysDescr.0` | `1.3.6.1.2.1.1.1.0` | System description |
| `sysUpTime.0` | `1.3.6.1.2.1.1.3.0` | Time since the network management portion of the system was initialized |
| `sysName.0` | `1.3.6.1.2.1.1.5.0` | System name |
| `ifNumber.0` | `1.3.6.1.2.1.2.1.0` | Number of network interfaces |

The `.0` suffix identifies the instance of a scalar managed object.

Tabular objects, such as interface counters, use indexes to identify individual entries within a table.

MIB modules can define standardized objects applicable to devices from multiple vendors or vendor-specific objects.

Cisco-specific managed objects are organized under the Cisco enterprise OID:

```text
1.3.6.1.4.1.9
```

An SNMP manager can access an object using its numeric OID without loading the corresponding MIB module. However, loading the MIB module allows the manager to interpret object names, data types, and other characteristics.

## SNMP Operations

SNMPv2c and SNMPv3 support several operations for retrieving and modifying managed objects and transmitting notifications.

| Operation | Description |
|---|---|
| GetRequest | Retrieves the values of specified object instances |
| GetNextRequest | Retrieves the next accessible object instance in OID order |
| GetBulkRequest | Efficiently retrieves multiple successive object instances |
| SetRequest | Modifies the values of writable object instances |
| Response | Returns requested information, operation results, or acknowledgment |
| SNMPv2-Trap | Sends an unacknowledged notification |
| InformRequest | Sends a notification that requires a response |
| Report | Reports certain SNMPv3 message-processing or security conditions |

GetNextRequest and GetBulkRequest are particularly useful for retrieving the contents of MIB tables.

The process of traversing successive OIDs to retrieve information from a portion of the MIB tree is commonly referred to as an **SNMP walk**.

## SNMP Versions

There are three commonly encountered versions of SNMP:

- SNMPv1
- SNMPv2c
- SNMPv3

The CCIE EI blueprint specifically covers SNMPv2c and SNMPv3.

### SNMPv1

SNMPv1 is the original version of SNMP.

It uses community strings for access control and does not provide cryptographic authentication or encryption.

SNMPv1 does not support several features introduced in later versions, including:

- GetBulkRequest operations.
- InformRequest notifications.
- 64-bit counters.

### SNMPv2c

SNMPv2c introduces improvements to SNMP operations and data types while retaining the community-based access control mechanism of SNMPv1.

Improvements introduced in SNMPv2c include:

- GetBulkRequest operations for efficient retrieval of large amounts of data.
- InformRequest notifications.
- Improved error handling.
- Support for 64-bit counters.

64-bit counters are particularly important when monitoring high-speed interfaces because 32-bit traffic counters can wrap rapidly.

The `c` in SNMPv2c refers to the community-based security model.

### SNMPv3

SNMPv3 introduces a security architecture that provides cryptographic authentication, message integrity protection, confidentiality, and access control.

The underlying management operations are largely the same as those supported by SNMPv2c.

Rather than relying on community strings, SNMPv3 typically uses a user-based security model.

SNMPv3 supports three security levels, allowing administrators to determine whether authentication and encryption are required.

## SNMP Version Comparison

| Feature | SNMPv1 | SNMPv2c | SNMPv3 |
|---|---|---|---|
| Community-based access control | Yes | Yes | No |
| User-based security | No | No | Yes |
| Cryptographic authentication | No | No | Supported |
| Message integrity protection | No | No | Supported |
| Encryption | No | No | Supported |
| Replay protection | No | No | Supported with authentication |
| GetBulkRequest | No | Yes | Yes |
| 64-bit counters | No | Yes | Yes |
| Traps | Yes | Yes | Yes |
| Informs | No | Yes | Yes |

SNMPv3 is preferred in production networks because of its security capabilities.

However, SNMPv3 does not necessarily provide authentication or encryption. These protections depend on the configured security level.

## SNMPv2c Security

SNMPv2c uses **community strings** to control access to an SNMP agent.

The community string is included in SNMP messages and must match a community configured on the agent.

Community strings can provide two types of access:

- **Read-only (RO):** Permits retrieval of authorized managed objects.
- **Read-write (RW):** Permits retrieval and modification of authorized managed objects, provided the objects are writable.

For example:

```text
R1(config)# snmp-server community JITL-RO ro
R1(config)# snmp-server community JITL-RW rw
```

In this example:

- `JITL-RO` provides read-only access.
- `JITL-RW` provides read-write access.

Community strings are transmitted without encryption.

Consequently, an attacker capable of capturing SNMPv2c traffic can obtain the community string and potentially use it to access the SNMP agent.

Additional access restrictions can be implemented using:

- Access control lists (ACLs) to restrict permitted source addresses.
- SNMP views to restrict accessible managed objects.

These mechanisms limit access but do not provide cryptographic protection for SNMPv2c messages.

## SNMPv3 Security

SNMPv3 separates message security from access control.

Two important SNMPv3 security mechanisms are:

- **User-based Security Model (USM):** Provides user identification, authentication, privacy, and protection against replay attacks for authenticated messages.
- **View-based Access Control Model (VACM):** Determines which managed objects a user is authorized to access.

### Security Levels

SNMPv3 supports three security levels:

| Security Level | IOS XE Keyword | Authentication | Encryption |
|---|---|---|---|
| `noAuthNoPriv` | `noauth` | No | No |
| `authNoPriv` | `auth` | Yes | No |
| `authPriv` | `priv` | Yes | Yes |

#### noAuthNoPriv

The `noAuthNoPriv` security level identifies the user by username but does not cryptographically authenticate the user or protect the confidentiality of the message.

#### authNoPriv

The `authNoPriv` security level provides cryptographic authentication and message integrity protection.

However, the management data is not encrypted.

#### authPriv

The `authPriv` security level provides both authentication and encryption of management data.

This is the most secure of the three security levels.

SNMPv3 does not support a security level that provides encryption without authentication.

### Views, Groups, and Users

SNMPv3 configuration on Cisco IOS XE involves three primary access control components:

| Component | Purpose |
|---|---|
| View | Defines which managed objects are accessible |
| Group | Defines access permissions and the required security level |
| User | Defines an SNMP identity and its authentication and privacy parameters |

A user is assigned to a group, and the group can reference one or more views.

```text
                       SNMP User
                           |
                       SNMP Group
                           |
          +----------------+----------------+
          |                |                |
       Read View        Write View      Notify View
```

Groups can reference separate views for different operations:

- **Read view:** Defines objects that can be retrieved.
- **Write view:** Defines objects that can be modified.
- **Notify view:** Defines objects that can be included in notifications.

ACLs can also be used to restrict the source addresses from which SNMP requests are accepted.

### SNMP Engine ID

An SNMP engine is the entity responsible for processing SNMP messages and implementing SNMP security mechanisms.

Each SNMP engine is identified by an **SNMP engine ID**.

The engine ID is particularly important in SNMPv3 because authentication and privacy keys are localized using the authoritative SNMP engine's ID.

Changing an SNMP engine ID can invalidate existing localized security keys, requiring affected SNMP users to be reconfigured.

The distinction between local and remote engine IDs is also important when configuring SNMPv3 notifications.

## SNMP Configuration Components

SNMP is configured on Cisco IOS XE primarily using the `snmp-server` command family.

| Command | Purpose |
|---|---|
| `snmp-server community` | Configures a community string |
| `snmp-server view` | Defines an SNMP view |
| `snmp-server group` | Configures an SNMP group |
| `snmp-server user` | Configures an SNMP user |
| `snmp-server engineID` | Configures a local or remote SNMP engine ID |
| `snmp-server host` | Specifies a notification recipient |
| `snmp-server enable traps` | Enables specified notification types |
| `snmp-server trap-source` | Specifies the source interface for SNMP traps |
| `snmp-server source-interface` | Specifies a source interface for traps or informs |
| `snmp-server contact` | Configures system contact information |
| `snmp-server location` | Configures system location information |
| `snmp-server ifindex persist` | Preserves interface indexes across device reloads |

SNMP polling and notifications are configured independently.

Configuring an SNMP community or user allows authorized managers to communicate with the agent, but does not automatically configure a notification recipient.

Similarly, configuring an SNMP notification recipient does not, by itself, grant that recipient permission to poll the device.

## SNMP Security Considerations

SNMP provides access to potentially sensitive operational and configuration information.

Read-write SNMP access can also allow unauthorized modification of device parameters if the corresponding credentials are compromised.

Recommended SNMP security practices include:

- Using SNMPv3 with the `authPriv` security level.
- Using strong authentication and privacy credentials.
- Using supported, secure authentication and encryption algorithms.
- Restricting SNMP access to trusted management stations using ACLs.
- Using SNMP views to limit accessible managed objects.
- Granting read-only access unless write access is explicitly required.
- Avoiding default or easily guessed community strings.
- Isolating SNMP traffic within a management network or management VRF where appropriate.
- Protecting the device's control plane against excessive SNMP traffic.
- Disabling SNMP when it is not required.

## Verification

Common commands used to verify SNMP configuration and operation include:

| Command | Purpose |
|---|---|
| `show snmp` | Displays SNMP statistics |
| `show snmp community` | Displays configured community information |
| `show snmp group` | Displays configured SNMP groups |
| `show snmp user` | Displays configured SNMP users |
| `show snmp view` | Displays configured SNMP views |
| `show snmp engineID` | Displays local and remote SNMP engine IDs |
| `show snmp host` | Displays configured notification recipients |
| `show running-config \| include snmp-server` | Displays SNMP configuration statements |

SNMPv3 user configuration is not displayed in the normal running configuration.

Use `show snmp user` to verify configured SNMPv3 users.

Verification should also be performed from the NMS to confirm that polling and notifications operate as intended.

## Key Concepts

- SNMP uses a manager-agent architecture to monitor and manage network devices.
- SNMP requests are typically sent to UDP port 161.
- SNMP notifications are typically sent to UDP port 162.
- Polling retrieves information from an SNMP agent at regular intervals.
- Traps are unacknowledged notifications, whereas informs require a response.
- MIBs define managed objects, and OIDs identify those objects within a hierarchical namespace.
- GetBulkRequest allows efficient retrieval of multiple successive managed object instances.
- SNMPv2c supports community strings, GetBulkRequest operations, informs, and 64-bit counters.
- SNMPv2c does not provide cryptographic authentication, message integrity protection, or encryption.
- SNMPv3 supports the `noAuthNoPriv`, `authNoPriv`, and `authPriv` security levels.
- SNMPv3 USM provides message security, whereas VACM provides access control.
- SNMP views restrict access to managed objects.
- SNMP groups define access permissions and security requirements.
- SNMP users define identities and their authentication and privacy parameters.
- SNMPv3 authentication and privacy keys are localized using the authoritative SNMP engine ID.
- Polling access and notification delivery are separate configuration tasks.
- SNMPv3 users must be verified using `show snmp user` rather than the normal running configuration.