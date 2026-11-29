# SNMPv3 Security Models, Groups, and Users

SNMPv3 introduces security mechanisms that address the limitations of SNMPv1 and SNMPv2c.

Whereas SNMPv2c relies on community strings transmitted in cleartext, SNMPv3 supports:

- User-based authentication.
- Message integrity protection.
- Encryption of management information.
- Protection against replay attacks.
- Granular access control using separate read, write, and notify views.

SNMPv3 separates message security from access control, allowing administrators to independently configure how messages are protected and which managed objects a user is authorized to access.

## SNMPv3 Security Architecture

Two important models used by SNMPv3 are:

| Model | Full Name | Purpose |
|---|---|---|
| USM | User-based Security Model | User identification, authentication, privacy, and timeliness checking |
| VACM | View-based Access Control Model | Authorization to access managed objects |

USM determines whether an SNMP message satisfies the applicable security requirements.

VACM determines whether the identified user is authorized to perform the requested operation on the specified managed objects.

```text
                 Incoming SNMPv3 Message
                           |
                           v
               +-----------------------+
               |          USM          |
               |                       |
               | User Identification   |
               | Authentication        |
               | Privacy               |
               | Timeliness Checking   |
               +-----------+-----------+
                           |
                           v
               +-----------------------+
               |         VACM          |
               |                       |
               | Group Membership      |
               | Security Level        |
               | Read/Write Views      |
               +-----------+-----------+
                           |
                           v
                  Managed Objects
```

Successfully authenticating an SNMPv3 message does not necessarily authorize the requested operation.

For example, a user might successfully authenticate using SHA and AES but be denied access to an object because it is not included in the group's read view.

## SNMPv3 Security Levels

SNMPv3 supports three security levels.

| Security Level | IOS XE Keyword | Authentication | Privacy |
|---|---|---|---|
| noAuthNoPriv | `noauth` | No | No |
| authNoPriv | `auth` | Yes | No |
| authPriv | `priv` | Yes | Yes |

Privacy refers to encryption of the scoped PDU containing the management information.

SNMPv3 does not support encryption without authentication.

### noAuthNoPriv

The `noAuthNoPriv` security level uses a username without cryptographic authentication or encryption.

The username identifies the SNMP user but does not prove the identity of the sender.

Management information is transmitted in cleartext.

Although this security level supports user-based access control, it does not provide significant protection against an attacker capable of capturing or generating SNMP traffic.

### authNoPriv

The `authNoPriv` security level provides cryptographic authentication and message integrity protection without encryption.

Authentication enables the receiver to verify that:

- The sender possesses the appropriate authentication key.
- The message has not been modified in transit.

Authenticated messages are also subject to USM timeliness checks, which provide protection against replay attacks.

However, management information remains visible to an attacker capable of capturing the traffic.

### authPriv

The `authPriv` security level provides both authentication and privacy.

It protects the integrity of the SNMP message and encrypts the scoped PDU containing the management information.

Some SNMPv3 message fields remain visible, including:

- Username.
- Authoritative engine ID.
- Message ID.
- Security flags.
- Engine boots and engine time.

However, the encrypted scoped PDU protects information such as:

- The SNMP operation being performed.
- Requested OIDs.
- Returned object values.

The `authPriv` security level is preferred in production networks.

## SNMPv3 Authentication and Privacy Algorithms

Authentication and privacy are separate functions.

- **Authentication algorithms:** Protect message integrity and authenticate the sender.
- **Privacy algorithms:** Encrypt the scoped PDU.

### Authentication Algorithms

Cisco IOS XE supports several SNMPv3 authentication algorithms, depending on the platform and software release.

| Algorithm | IOS XE Keywords | Description |
|---|---|---|
| MD5 | `auth md5` | HMAC-MD5-based authentication |
| SHA-1 | `auth sha` | HMAC-SHA-1-based authentication |
| SHA-256 | `auth sha-2 256` | SHA-2-based authentication |
| SHA-384 | `auth sha-2 384` | SHA-2-based authentication |
| SHA-512 | `auth sha-2 512` | SHA-2-based authentication |

The `sha` keyword refers to SHA-1, not SHA-256.

To configure SHA-256 on a supported IOS XE release, use `sha-2 256`.

MD5 and SHA-1 are legacy algorithms. SHA-2-based authentication is preferred when supported by both the SNMP agent and manager.

### Privacy Algorithms

Common SNMPv3 privacy algorithms supported by IOS XE include:

| Algorithm | IOS XE Keywords |
|---|---|
| DES | `priv des` |
| Triple DES | `priv 3des` |
| AES-128 | `priv aes 128` |
| AES-192 | `priv aes 192` |
| AES-256 | `priv aes 256` |

AES is preferred over DES and Triple DES.

AES-128 provides broad interoperability between SNMP managers and agents.

Support for AES-192 and AES-256 varies among SNMP implementations.

On IOS XE releases that support SHA-2 authentication, SHA-2 can be combined with AES privacy algorithms, but not DES or Triple DES.

### Authentication and Privacy Passwords

SNMPv3 uses separate authentication and privacy credentials.

For example:

```text
Authentication password: AuthPass123
Privacy password:        PrivPass123
```

The authentication password is used to derive an authentication key.

The privacy password is used to derive an encryption key.

Neither password is transmitted directly in SNMP messages.

Although the same password can be configured for both purposes, separate passwords are recommended.

Use passwords of at least eight characters to ensure compatibility with standard SNMPv3 implementations.

## SNMPv3 Configuration Components

SNMPv3 configuration on IOS XE involves three primary components:

| Component | Configuration Command | Purpose |
|---|---|---|
| View | `snmp-server view` | Defines accessible managed objects |
| Group | `snmp-server group` | Defines access rights and security requirements |
| User | `snmp-server user` | Defines a user's identity and security parameters |

The relationship between these components is illustrated below:

```text
          +-----------------------------+
          |          SNMP User          |
          |                             |
          | Username                    |
          | Authentication Algorithm    |
          | Authentication Password     |
          | Privacy Algorithm           |
          | Privacy Password            |
          +--------------+--------------+
                         |
                         v
          +-----------------------------+
          |         SNMP Group          |
          |                             |
          | Security Model              |
          | Minimum Security Level      |
          | Access List                 |
          +--------------+--------------+
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      Read View      Write View     Notify View
```

Multiple users can belong to the same group.

This allows users to have different authentication and privacy credentials while sharing the same access permissions.

## SNMP Views

An SNMP view defines a collection of managed objects that can be accessed for a particular purpose.

Views consist of included and excluded OID subtrees.

The basic configuration syntax is:

```text
snmp-server view <view-name> <oid-tree> {included | excluded}
```

For example:

```text
R1(config)# snmp-server view SYSTEM-VIEW system included
R1(config)# snmp-server view SYSTEM-VIEW sysContact excluded
```

This view includes the `system` subtree except for the `sysContact` object.

The more specific exclusion takes precedence over the broader inclusion.

SNMP views are covered in detail in [SNMPv2c Configuration and Community Strings](snmpv2c.md).

### View Types

Unlike the `snmp-server community` command, which associates a single view with a community, the `snmp-server group` command supports separate views for different operations.

| View Type | Group Keyword | Purpose |
|---|---|---|
| Read view | `read` | Defines objects accessible through retrieval operations |
| Write view | `write` | Defines objects accessible through modification operations |
| Notify view | `notify` | Defines objects permitted in outgoing notifications |

For example:

```text
R1(config)# snmp-server group ADMIN v3 priv read READ-VIEW write WRITE-VIEW notify NOTIFY-VIEW
```

A read view is independent of a write view.

An object does not need to be included in the read view to be included in the write view, although such a configuration would be unusual.

A write view does not make inherently read-only objects writable.

### Default Views

If no explicit read view is configured for a group, IOS XE uses a default view that provides broad access to management information.

This view is commonly displayed as `v1default`.

Despite its name, `v1default` can also be used by SNMPv3 groups.

If no write view is configured, the group does not provide write access.

A notify view can be generated automatically as part of notification recipient configuration.

For predictable access control, explicitly configure the required read, write, and notify views rather than relying on default behavior.

## SNMP Groups

The `snmp-server group` command configures an SNMP group.

The following is the basic syntax for an SNMPv3 group:

```text
snmp-server group <group-name> v3 {noauth | auth | priv}
 [read <read-view>]
 [write <write-view>]
 [notify <notify-view>]
 [access <acl>]
```

The optional parameters are entered on the same CLI command line.

| Parameter | Purpose |
|---|---|
| `group-name` | Identifies the SNMP group |
| `v3` | Specifies the SNMPv3 security model |
| `noauth` | Requires at least noAuthNoPriv |
| `auth` | Requires at least authNoPriv |
| `priv` | Requires authPriv |
| `read` | Associates a read view with the group |
| `write` | Associates a write view with the group |
| `notify` | Associates a notify view with the group |
| `access` | Associates an ACL with the group |

For example:

```text
R1(config)# snmp-server group MONITORING v3 priv read MONITORING-VIEW
```

This configuration creates an SNMPv3 group that requires authentication and privacy and provides read access to objects included in `MONITORING-VIEW`.

The group does not specify authentication or privacy algorithms.

These algorithms are configured individually for each user.

### Minimum Security Level

The security level configured for a group represents the minimum security level required to obtain its associated access permissions.

A higher security level can satisfy the requirements of a lower security level.

| Group Security Level | noAuthNoPriv Request | authNoPriv Request | authPriv Request |
|---|---|---|---|
| `noauth` | Permitted | Permitted | Permitted |
| `auth` | Denied | Permitted | Permitted |
| `priv` | Denied | Denied | Permitted |

This table assumes that the user has the necessary authentication and privacy credentials and that all other access requirements are satisfied.

For example:

```text
R1(config)# snmp-server group MONITORING v3 auth
R1(config)# snmp-server user NMS MONITORING v3 auth sha AuthPass123 priv aes 128 PrivPass123
```

The user has both authentication and privacy capabilities.

However, because the group requires only `auth`, the user can also access the agent using authenticated but unencrypted messages.

Configuring privacy credentials for a user does not necessarily make encryption mandatory.

To require encryption, configure the group's security level as `priv`.

### Multiple Security Levels for a Group

Access permissions can be defined for the same group name at different security levels.

For example:

```text
R1(config)# snmp-server group NMS-GROUP v3 auth read SYSTEM-VIEW
R1(config)# snmp-server group NMS-GROUP v3 priv read MONITORING-VIEW write ADMIN-VIEW
```

This configuration defines different access rights depending on the security level of the incoming message.

An authenticated but unencrypted request obtains the access permissions associated with `auth`.

An authenticated and encrypted request obtains the access permissions associated with `priv`.

When multiple otherwise matching VACM access entries exist, the highest applicable security level is selected.

The views associated with different security levels are not combined.

## SNMP Users

The `snmp-server user` command creates an SNMP user and associates it with a group.

The basic syntax for configuring a local SNMPv3 user is:

```text
snmp-server user <username> <group-name> v3
 [auth <algorithm> <authentication-password>]
 [priv <algorithm> <privacy-password>]
 [access <acl>]
```

The supported algorithms and exact syntax depend on the IOS XE release.

The configured user determines which authentication and privacy algorithms and keys are available.

The group determines the access permissions and minimum security requirements.

### noAuthNoPriv User

Configure an SNMPv3 user without authentication or privacy:

```text
R1(config)# snmp-server group NOAUTH-GROUP v3 noauth
R1(config)# snmp-server user NOAUTH-USER NOAUTH-GROUP v3
```

Neither an authentication password nor a privacy password is configured.

### authNoPriv User

Configure an SNMPv3 user with SHA-1 authentication:

```text
R1(config)# snmp-server group AUTH-GROUP v3 auth
R1(config)# snmp-server user AUTH-USER AUTH-GROUP v3 auth sha AuthPass123
```

An authentication algorithm and password are configured, but no privacy parameters are configured.

### authPriv User

Configure an SNMPv3 user with SHA-1 authentication and AES-128 privacy:

```text
R1(config)# snmp-server group PRIV-GROUP v3 priv
R1(config)# snmp-server user PRIV-USER PRIV-GROUP v3 auth sha AuthPass123 priv aes 128 PrivPass123
```

Both authentication and privacy parameters are configured.

### SHA-2 Authentication

On supported IOS XE releases, configure SHA-256 authentication and AES-128 privacy:

```text
R1(config)# snmp-server group SECURE-GROUP v3 priv
R1(config)# snmp-server user SECURE-USER SECURE-GROUP v3 auth sha-2 256 AuthPass123 priv aes 128 PrivPass123
```

SHA-2 support depends on the software release.

Use contextual help to determine which algorithms are available:

```text
R1(config)# snmp-server user SECURE-USER SECURE-GROUP v3 auth ?
```

### Multiple Users in a Group

Multiple users can share the same access permissions while using different credentials.

```text
R1(config)# snmp-server group MONITORING v3 priv read MONITORING-VIEW
!
R1(config)# snmp-server user NMS1 MONITORING v3 auth sha NMS1Auth123 priv aes 128 NMS1Priv123
R1(config)# snmp-server user NMS2 MONITORING v3 auth sha NMS2Auth123 priv aes 128 NMS2Priv123
```

Both users belong to the `MONITORING` group.

They share the group's read view and security requirements but have independent authentication and privacy credentials.

## SNMP Engine IDs

An **SNMP engine ID** uniquely identifies an SNMP engine within an administrative domain.

SNMPv3 uses engine IDs for several purposes:

- Identifying SNMP engines.
- Localizing authentication and privacy keys.
- Maintaining timeliness information.
- Identifying the authoritative SNMP engine.

IOS XE automatically generates a local engine ID if one is not explicitly configured.

Display the local engine ID:

```text
R1# show snmp engineID
```

Example output:

```text
Local SNMP engineID: 800000090300001122334455
```

The exact engine ID depends on the device.

### Manually Configuring the Local Engine ID

The `snmp-server engineID local` command manually configures the local engine ID.

```text
R1(config)# snmp-server engineID local 800000090300001122334455
```

The engine ID is specified as a hexadecimal string.

Configure a custom local engine ID before creating SNMPv3 users.

Manually configuring the engine ID is not required for ordinary SNMPv3 operation.

### Key Localization

SNMPv3 authentication and privacy keys are localized using the authoritative SNMP engine ID.

Conceptually, the process is:

```text
                Authentication Password
                           |
                           v
                     Master Key
                           |
                           | Authoritative Engine ID
                           v
                  Localized Authentication Key
```

A similar process is used to derive the localized privacy key.

Consider two routers configured with the same SNMPv3 username and passwords:

```text
R1:
  Username: NMS
  Authentication Password: AuthPass123
  Engine ID: Engine-ID-1

R2:
  Username: NMS
  Authentication Password: AuthPass123
  Engine ID: Engine-ID-2
```

Because the engine IDs differ, the resulting localized authentication keys also differ.

This prevents a localized key obtained from one engine from automatically being usable with another engine.

The NMS can derive the appropriate localized keys for each router after learning its engine ID.

### Changing the Engine ID

Changing the local engine ID affects existing SNMPv3 users because their localized keys depend on the previous engine ID.

Consequently, changing the engine ID can cause:

- Authentication failures.
- Privacy-related failures.
- Existing users becoming unusable.
- Difficulties removing previously configured users.

Before changing the local engine ID:

1. Record the existing SNMPv3 configuration and credentials.
2. Remove affected SNMPv3 users.
3. Change the local engine ID.
4. Recreate the affected SNMPv3 users.
5. Verify SNMP communication from the NMS.

Do not unnecessarily change the engine ID on a device with operational SNMPv3 users.

## Authoritative SNMP Engine

SNMPv3 USM identifies one of the communicating SNMP engines as the **authoritative engine**.

Which engine is authoritative depends on the type of SNMP message being exchanged.

| Operation | Authoritative Engine |
|---|---|
| GET operations | Agent |
| SET operations | Agent |
| Trap | Notification sender |
| Inform | Notification receiver |

The general rule is:

- For messages that expect a response, the receiver of the original message is authoritative.
- For unsolicited messages that do not expect a response, the sender is authoritative.

### Polling

During normal polling, the SNMP agent is authoritative.

```text
        NMS                          R1
   Non-authoritative             Authoritative
         |                            |
         | -------- Request --------> |
         |                            |
         | <------- Response -------- |
```

The NMS uses R1's engine ID to derive the appropriate localized authentication and privacy keys.

A remote engine ID does not need to be manually configured on R1 for ordinary polling.

### Traps

An SNMPv3 trap does not require a response.

The notification sender is authoritative.

```text
        NMS                          R1
   Non-authoritative             Authoritative
         |                            |
         | <--------- Trap ---------- |
```

The receiver must be able to process notifications using the sender's authoritative engine ID and corresponding security parameters.

### Informs

An SNMPv3 inform requires a response.

The notification receiver is authoritative.

```text
        NMS                          R1
     Authoritative             Non-authoritative
         |                            |
         | <--------- Inform -------- |
         |                            |
         | -------- Response -------> |
```

Because the NMS is authoritative, R1 needs the remote engine ID of the NMS when configuring authenticated SNMPv3 informs.

The remote engine ID is configured using:

```text
R1(config)# snmp-server engineID remote 192.0.2.100 <engine-id>
```

A remote SNMP user is configured using the `remote` keyword:

```text
R1(config)# snmp-server user NMS INFORM-GROUP remote 192.0.2.100 v3 auth sha AuthPass123 priv aes 128 PrivPass123
```

Configure the remote engine ID before creating the remote user.

The detailed configuration of SNMPv3 traps and informs is covered in [SNMP Traps, Informs, and Notifications](notifications.md).

## SNMPv3 Engine Discovery

An SNMP manager does not necessarily know the agent's engine ID before sending its first request.

SNMPv3 supports automatic engine discovery.

A simplified discovery and polling sequence is:

```text
SNMP Manager                          SNMP Agent

     | ------ Discovery Request ----> |
     |        Unknown Engine ID        |
     |                                 |
     | <--------- Report ------------- |
     |        Agent's Engine ID        |
     |                                 |
     | ---- Authenticated Request ---> |
     |                                 |
     | <---- Authenticated Response -- |
```

The manager learns the authoritative engine ID and derives the appropriate localized security keys.

Additional exchanges can be required to synchronize timeliness information.

This process is normally handled automatically by SNMP management software.

## SNMPv3 Replay Protection

SNMPv3 USM uses two important values to maintain timeliness information:

| Value | Purpose |
|---|---|
| snmpEngineBoots | Counts initialization or reinitialization of the authoritative SNMP engine |
| snmpEngineTime | Tracks elapsed time in seconds within the current engine boots interval |

These values are included in SNMPv3 USM security parameters.

The communicating SNMP engines maintain information about the authoritative engine's boots and time values.

Authenticated messages are checked against the expected timeliness information.

USM uses a 150-second time window as part of its timeliness mechanism.

Messages that fail the timeliness checks can be rejected.

This provides protection against replaying old authenticated SNMP messages, although it does not guarantee that every duplicate message within the permitted time window is detected.

SNMPv3 timeliness checking is independent of the device's wall-clock time.

NTP synchronization is not required for SNMPv3 authentication.

## Restricting SNMPv3 Access with ACLs

SNMPv3 groups and users can be associated with ACLs.

An ACL restricts the source addresses from which SNMP access is permitted.

### Group-Based ACL

Configure an ACL permitting only the NMS:

```text
R1(config)# ip access-list standard SNMP-MANAGERS
R1(config-std-nacl)# permit host 192.0.2.100
```

Associate the ACL with the group:

```text
R1(config)# snmp-server group MONITORING v3 priv read MONITORING-VIEW access SNMP-MANAGERS
```

The ACL restricts access through the group's associated access policy.

A group-based ACL is useful when multiple users share the same source address restrictions.

### User-Based ACL

An ACL can also be associated directly with an SNMP user:

```text
R1(config)# snmp-server user NMS MONITORING v3 auth sha AuthPass123 priv aes 128 PrivPass123 access SNMP-MANAGERS
```

A user-based ACL allows source address restrictions to be configured at the individual user level.

This is useful when users belonging to the same group require different source address restrictions.

Neither group-based nor user-based SNMP ACLs need to be applied to an interface using `ip access-group`.

## Lab Topology

The following topology is used for the configuration exercises:

```text
        NMS                         R1
   Ubuntu Linux                  IOS XE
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
R1(config)# interface Loopback0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
!
R1(config)# snmp-server location Sapporo
R1(config)# snmp-server contact admin@example.com
```

Configure the Ubuntu NMS:

```bash
sudo ip address add 192.0.2.100/24 dev ens2
sudo ip link set ens2 up
```

Replace `ens2` with the appropriate interface name.

The Net-SNMP utilities installed in the previous exercises are also used for SNMPv3.

## Net-SNMP SNMPv3 Options

The following options are used to specify SNMPv3 security parameters in Net-SNMP commands:

| Option | Purpose |
|---|---|
| `-v3` | Use SNMPv3 |
| `-u` | Specify the username |
| `-l` | Specify the security level |
| `-a` | Specify the authentication algorithm |
| `-A` | Specify the authentication password |
| `-x` | Specify the privacy algorithm |
| `-X` | Specify the privacy password |
| `-n` | Specify the context name |
| `-e` | Manually specify the authoritative engine ID |

The security levels accepted by the `-l` option are:

- `noAuthNoPriv`
- `authNoPriv`
- `authPriv`

Common algorithm mappings include:

| IOS XE | Net-SNMP |
|---|---|
| `auth md5` | `-a MD5` |
| `auth sha` | `-a SHA` |
| `auth sha-2 256` | `-a SHA-256` |
| `auth sha-2 384` | `-a SHA-384` |
| `auth sha-2 512` | `-a SHA-512` |
| `priv des` | `-x DES` |
| `priv aes 128` | `-x AES` |

Use numeric OIDs to avoid dependencies on locally installed MIB modules.

The passwords used throughout these exercises are example lab credentials.

Specifying passwords directly in Net-SNMP commands is convenient for lab exercises but can expose them through shell history and process listings.

## Exercise 1: noAuthNoPriv

Create an SNMP view that includes the system subtree:

```text
R1(config)# snmp-server view SYSTEM-VIEW system included
```

Create a group that does not require authentication or privacy:

```text
R1(config)# snmp-server group NOAUTH-GROUP v3 noauth read SYSTEM-VIEW
```

Create a user:

```text
R1(config)# snmp-server user NOAUTH-USER NOAUTH-GROUP v3
```

Retrieve the system name from the NMS:

```bash
snmpget -v3 -u NOAUTH-USER -l noAuthNoPriv \
  192.0.2.1 1.3.6.1.2.1.1.5.0
```

Example output:

```text
iso.3.6.1.2.1.1.5.0 = STRING: "R1"
```

Walk the system subtree:

```bash
snmpwalk -v3 -u NOAUTH-USER -l noAuthNoPriv \
  192.0.2.1 1.3.6.1.2.1.1
```

No authentication or privacy credentials are required.

If the exchange is captured using Wireshark, the username, requested OIDs, and returned values are visible.

## Exercise 2: authNoPriv

Create a group requiring authentication:

```text
R1(config)# snmp-server group AUTH-GROUP v3 auth read SYSTEM-VIEW
```

Create a user with SHA-1 authentication:

```text
R1(config)# snmp-server user AUTH-USER AUTH-GROUP v3 auth sha AuthPass123
```

Retrieve the system name:

```bash
snmpget -v3 -u AUTH-USER -l authNoPriv \
  -a SHA -A AuthPass123 \
  192.0.2.1 1.3.6.1.2.1.1.5.0
```

Example output:

```text
iso.3.6.1.2.1.1.5.0 = STRING: "R1"
```

The message is authenticated but not encrypted.

### Test an Incorrect Authentication Password

```bash
snmpget -v3 -u AUTH-USER -l authNoPriv \
  -a SHA -A WrongPass123 \
  192.0.2.1 1.3.6.1.2.1.1.5.0
```

The request fails because the NMS cannot generate a valid authentication digest.

### Test an Insufficient Security Level

```bash
snmpget -v3 -u AUTH-USER -l noAuthNoPriv \
  192.0.2.1 1.3.6.1.2.1.1.5.0
```

The request cannot retrieve the requested value because the group requires authentication.

## Exercise 3: authPriv

Create a group requiring authentication and privacy:

```text
R1(config)# snmp-server group PRIV-GROUP v3 priv read SYSTEM-VIEW
```

Create a user with SHA-1 authentication and AES-128 privacy:

```text
R1(config)# snmp-server user PRIV-USER PRIV-GROUP v3 auth sha AuthPass123 priv aes 128 PrivPass123
```

Retrieve the system name:

```bash
snmpget -v3 -u PRIV-USER -l authPriv \
  -a SHA -A AuthPass123 \
  -x AES -X PrivPass123 \
  192.0.2.1 1.3.6.1.2.1.1.5.0
```

Example output:

```text
iso.3.6.1.2.1.1.5.0 = STRING: "R1"
```

Walk the system subtree:

```bash
snmpwalk -v3 -u PRIV-USER -l authPriv \
  -a SHA -A AuthPass123 \
  -x AES -X PrivPass123 \
  192.0.2.1 1.3.6.1.2.1.1
```

### Test an Incorrect Privacy Password

```bash
snmpget -v3 -u PRIV-USER -l authPriv \
  -a SHA -A AuthPass123 \
  -x AES -X WrongPass123 \
  192.0.2.1 1.3.6.1.2.1.1.5.0
```

The request fails because the agent cannot correctly decrypt the scoped PDU.

### Test Authentication Without Privacy

```bash
snmpget -v3 -u PRIV-USER -l authNoPriv \
  -a SHA -A AuthPass123 \
  192.0.2.1 1.3.6.1.2.1.1.5.0
```

The request cannot retrieve the requested value.

Although the user possesses valid authentication credentials, the group requires privacy.

## Exercise 4: Separate Read and Write Views

One advantage of group-based SNMP access control is the ability to define different read and write views.

Consider the following requirements:

- The NMS can retrieve system information.
- The NMS can retrieve basic and extended interface information.
- The NMS can modify system contact and location information.
- The NMS cannot modify any other managed objects.
- The NMS must use authentication and privacy.

### Configure the Read View

```text
R1(config)# snmp-server view NMS-READ system included
R1(config)# snmp-server view NMS-READ interfaces included
R1(config)# snmp-server view NMS-READ ifMIB included
```

The read view includes system information, basic interface information, and extended interface information.

### Configure the Write View

```text
R1(config)# snmp-server view NMS-WRITE sysContact included
R1(config)# snmp-server view NMS-WRITE sysLocation included
```

The write view includes only the system contact and location objects.

### Configure the Group

```text
R1(config)# snmp-server group NMS-ADMIN v3 priv read NMS-READ write NMS-WRITE
```

### Configure the User

```text
R1(config)# snmp-server user ADMIN NMS-ADMIN v3 auth sha AuthPass123 priv aes 128 PrivPass123
```

### Verify Read Access

Retrieve interface descriptions:

```bash
snmpwalk -v3 -u ADMIN -l authPriv \
  -a SHA -A AuthPass123 \
  -x AES -X PrivPass123 \
  192.0.2.1 1.3.6.1.2.1.2.2.1.2
```

The request succeeds because interface descriptions are included in the read view.

### Verify Write Access

Modify the system location:

```bash
snmpset -v3 -u ADMIN -l authPriv \
  -a SHA -A AuthPass123 \
  -x AES -X PrivPass123 \
  192.0.2.1 1.3.6.1.2.1.1.6.0 s "Tokyo"
```

Verify the configuration on R1:

```text
R1# show running-config | include snmp-server location
snmp-server location Tokyo
```

### Verify Write Restrictions

The `ifAdminStatus` object is writable on supported interfaces.

Its object OID is:

```text
1.3.6.1.2.1.2.2.1.7
```

The interface index must be appended to identify a particular interface.

Determine the ifIndex of Loopback0:

```text
R1# show snmp mib ifmib ifindex Loopback0
```

Assuming Loopback0 has an ifIndex of 5, attempt to administratively disable it:

```bash
snmpset -v3 -u ADMIN -l authPriv \
  -a SHA -A AuthPass123 \
  -x AES -X PrivPass123 \
  192.0.2.1 1.3.6.1.2.1.2.2.1.7.5 i 2
```

The `i` argument specifies an integer value.

A value of `2` represents the down administrative state.

The operation fails because `ifAdminStatus` is not included in the group's write view.

Verify that Loopback0 remains operational:

```text
R1# show ip interface brief
```

The same object is accessible through GET operations because it is included in the read view.

## Exercise 5: Restrict Access Using an ACL

Restrict the `NMS-ADMIN` group to the authorized NMS.

```text
R1(config)# ip access-list standard SNMP-MANAGERS
R1(config-std-nacl)# permit host 192.0.2.100
!
R1(config)# snmp-server group NMS-ADMIN v3 priv read NMS-READ write NMS-WRITE access SNMP-MANAGERS
```

Verify that the NMS can retrieve the system name:

```bash
snmpget -v3 -u ADMIN -l authPriv \
  -a SHA -A AuthPass123 \
  -x AES -X PrivPass123 \
  192.0.2.1 1.3.6.1.2.1.1.5.0
```

Temporarily change the NMS's IP address:

```bash
sudo ip address del 192.0.2.100/24 dev ens2
sudo ip address add 192.0.2.200/24 dev ens2
```

Repeat the SNMP request.

The request fails because the source address is not permitted by `SNMP-MANAGERS`.

Correct authentication and privacy credentials do not override ACL restrictions.

Restore the authorized IP address:

```bash
sudo ip address del 192.0.2.200/24 dev ens2
sudo ip address add 192.0.2.100/24 dev ens2
```

## Exercise 6: SHA-256 Authentication

On supported IOS XE releases, configure a user using SHA-256 authentication and AES-128 privacy.

```text
R1(config)# snmp-server group SHA2-GROUP v3 priv read SYSTEM-VIEW
R1(config)# snmp-server user SHA2-USER SHA2-GROUP v3 auth sha-2 256 AuthPass123 priv aes 128 PrivPass123
```

Retrieve the system name from the NMS:

```bash
snmpget -v3 -u SHA2-USER -l authPriv \
  -a SHA-256 -A AuthPass123 \
  -x AES -X PrivPass123 \
  192.0.2.1 1.3.6.1.2.1.1.5.0
```

Both the SNMP agent and manager must support the configured algorithms.

The `SHA` and `SHA-256` authentication options are not interchangeable.

## SNMPv3 Packet Analysis

A packet capture can illustrate the differences between the three SNMPv3 security levels.

Use the following Wireshark display filter:

```text
snmp
```

Alternatively, use:

```text
udp.port == 161
```

Perform a GET operation using each of the configured SNMPv3 users.

Compare the SNMPv3 message fields and the visibility of the scoped PDU.

| Field | noAuthNoPriv | authNoPriv | authPriv |
|---|---|---|---|
| Username | Visible | Visible | Visible |
| Engine ID | Visible | Visible | Visible |
| Authentication parameters | Not used | Present | Present |
| Privacy parameters | Not used | Not used | Present |
| SNMP operation | Visible | Visible | Encrypted |
| Requested OIDs | Visible | Visible | Encrypted |
| Returned values | Visible | Visible | Encrypted |

### SNMPv3 Message Flags

The SNMPv3 message header contains a `msgFlags` field.

Three important flags are:

| Flag | Value | Purpose |
|---|---|---|
| authFlag | `0x01` | Indicates authentication |
| privFlag | `0x02` | Indicates privacy |
| reportableFlag | `0x04` | Indicates whether a Report PDU can be generated for certain processing errors |

The following flag combinations are normally used for GET requests:

| Security Level | msgFlags |
|---|---|
| noAuthNoPriv | `0x04` |
| authNoPriv | `0x05` |
| authPriv | `0x07` |

The reportable flag is set for these confirmed requests.

The corresponding responses normally do not have the reportable flag set:

| Security Level | Response msgFlags |
|---|---|
| noAuthNoPriv | `0x00` |
| authNoPriv | `0x01` |
| authPriv | `0x03` |

Authentication and privacy flags describe how the message is protected.

The reportable flag is independent of the configured security level.

## SNMP Contexts

An **SNMP context** identifies a collection of management information accessible through an SNMP entity.

For ordinary SNMP polling, the default context is used.

The default context name is an empty string.

Contexts can be used to distinguish different sets of management information, such as information associated with separate VRFs.

An SNMPv3 group can be associated with a specific context using the `context` keyword:

```text
R1(config)# snmp-server group MONITORING v3 priv context <context-name> read MONITORING-VIEW
```

The NMS can specify a context name using the Net-SNMP `-n` option:

```bash
snmpwalk -v3 -u NMS -l authPriv \
  -a SHA -A AuthPass123 \
  -x AES -X PrivPass123 \
  -n CONTEXT1 \
  192.0.2.1 1.3.6.1.2.1
```

This assumes that the specified context exists and that the user is authorized to access it.

Context names are distinct from usernames, group names, and view names.

An SNMP view restricts which objects are accessible within a context, whereas a context identifies the collection of management information being accessed.

## SNMPv3 Verification

### Display SNMP Users

```text
R1# show snmp user
```

Example output:

```text
User name: PRIV-USER
Engine ID: 800000090300001122334455
storage-type: nonvolatile        active
Authentication Protocol: SHA
Privacy Protocol: AES128
Group-name: PRIV-GROUP
```

Important fields include:

| Field | Purpose |
|---|---|
| User name | Identifies the SNMP user |
| Engine ID | Identifies the engine associated with the user |
| Storage type | Indicates how the user is stored |
| Authentication Protocol | Displays the configured authentication algorithm |
| Privacy Protocol | Displays the configured privacy algorithm |
| Group-name | Identifies the user's group |

Display information about a specific user:

```text
R1# show snmp user PRIV-USER
```

Authenticated SNMPv3 users are not displayed in the normal running configuration.

The `show snmp user` command must be used to verify their configuration.

Users configured without authentication or privacy can appear in the running configuration on some IOS XE releases.

### Display SNMP Groups

```text
R1# show snmp group
```

Example output:

```text
groupname: NMS-ADMIN                    security model:v3 priv
contextname: <no context specified>     storage-type: nonvolatile
readview : NMS-READ
writeview: NMS-WRITE
notifyview: <no notifyview specified>
row status: active      access-list: SNMP-MANAGERS
```

Verify the following:

- Group name.
- Security model.
- Security level.
- Read view.
- Write view.
- Notify view.
- Context.
- Associated ACL.

### Display SNMP Views

```text
R1# show snmp view
```

Example output:

```text
NMS-READ system - included nonvolatile active
NMS-READ interfaces - included nonvolatile active
NMS-READ ifMIB - included nonvolatile active
NMS-WRITE sysContact - included nonvolatile active
NMS-WRITE sysLocation - included nonvolatile active
```

The output displays included and excluded OID subtrees.

### Display SNMP Engine IDs

```text
R1# show snmp engineID
```

This command displays the local engine ID and any configured remote engine IDs.

Use it to verify engine ID configuration and investigate key localization problems.

### Display SNMP Statistics

```text
R1# show snmp
```

SNMP statistics can help determine whether requests are reaching the device and whether the agent is generating responses.

### Display the Running Configuration

```text
R1# show running-config | include snmp-server
```

The running configuration can display information such as:

- SNMP views.
- SNMP groups.
- Engine ID configuration.
- Notification recipients.
- Notification settings.
- System contact and location.

However, the absence of an authenticated SNMPv3 user from the running configuration does not indicate that the user is missing.

Always use `show snmp user` to verify SNMPv3 users.

## SNMPv3 Security Error Counters

The SNMP-USER-BASED-SM-MIB defines counters associated with USM message-processing failures.

Important counters include:

| Counter | Purpose |
|---|---|
| usmStatsUnsupportedSecLevels | Messages specifying unsupported security levels |
| usmStatsNotInTimeWindows | Messages that fail timeliness checks |
| usmStatsUnknownUserNames | Messages specifying unknown users |
| usmStatsUnknownEngineIDs | Messages specifying unknown engine IDs |
| usmStatsWrongDigests | Messages that fail authentication checks |
| usmStatsDecryptionErrors | Messages that cannot be decrypted correctly |

These counters can help identify the cause of SNMPv3 communication failures.

Some security-processing failures can generate Report PDUs.

A Report PDU can identify the corresponding USM counter.

An increasing `usmStatsUnknownEngineIDs` counter is not necessarily indicative of a problem because normal engine discovery can also increment it.

Access control failures are distinct from USM security failures.

For example, a correctly authenticated and encrypted request can still be denied because the requested object is not included in the group's read view.

## Removing SNMPv3 Configuration

### Remove a User

Remove a local SNMPv3 user:

```text
R1(config)# no snmp-server user PRIV-USER PRIV-GROUP v3
```

Verify:

```text
R1# show snmp user
```

### Remove a Group

Remove an SNMPv3 group:

```text
R1(config)# no snmp-server group PRIV-GROUP v3 priv
```

Remove dependent users before removing their group.

### Remove a View

Remove an SNMP view:

```text
R1(config)# no snmp-server view SYSTEM-VIEW
```

Before removing a view, check whether other SNMP groups or communities reference it.

### Changing User Credentials

A straightforward method of changing a user's authentication or privacy credentials is to remove and recreate the user.

```text
R1(config)# no snmp-server user PRIV-USER PRIV-GROUP v3
R1(config)# snmp-server user PRIV-USER PRIV-GROUP v3 auth sha NewAuth123 priv aes 128 NewPriv123
```

The SNMP manager must be updated to use the new credentials.

## Complete Configuration Example

Consider the following requirements:

- Only the NMS at `192.0.2.100` is authorized to poll R1.
- All SNMPv3 polling requires authentication and privacy.
- Two SNMPv3 users are required.
- The `MONITOR` user can retrieve system and interface information.
- The `ADMIN` user can retrieve the same information and modify system contact and location information.
- Neither user can modify other managed objects.
- SHA-1 authentication and AES-128 privacy must be used.

### Configure the ACL

```text
R1(config)# ip access-list standard SNMP-MANAGERS
R1(config-std-nacl)# permit host 192.0.2.100
```

### Configure the Views

```text
R1(config)# snmp-server view NMS-READ system included
R1(config)# snmp-server view NMS-READ interfaces included
R1(config)# snmp-server view NMS-READ ifMIB included
!
R1(config)# snmp-server view NMS-WRITE sysContact included
R1(config)# snmp-server view NMS-WRITE sysLocation included
```

### Configure the Groups

```text
R1(config)# snmp-server group MONITORING v3 priv read NMS-READ access SNMP-MANAGERS
R1(config)# snmp-server group NMS-ADMIN v3 priv read NMS-READ write NMS-WRITE access SNMP-MANAGERS
```

### Configure the Users

```text
R1(config)# snmp-server user MONITOR MONITORING v3 auth sha MonitorAuth123 priv aes 128 MonitorPriv123
R1(config)# snmp-server user ADMIN NMS-ADMIN v3 auth sha AdminAuth123 priv aes 128 AdminPriv123
```

If following the previous exercises, remove any existing SNMP users and communities that violate these requirements.

Configuring SNMPv3 does not automatically disable existing SNMPv1 or SNMPv2c access.

### Verify the Monitoring User

Retrieve the system name:

```bash
snmpget -v3 -u MONITOR -l authPriv \
  -a SHA -A MonitorAuth123 \
  -x AES -X MonitorPriv123 \
  192.0.2.1 1.3.6.1.2.1.1.5.0
```

Attempt to modify the system location:

```bash
snmpset -v3 -u MONITOR -l authPriv \
  -a SHA -A MonitorAuth123 \
  -x AES -X MonitorPriv123 \
  192.0.2.1 1.3.6.1.2.1.1.6.0 s "Tokyo"
```

The GET operation succeeds, but the SET operation fails.

### Verify the Administrative User

Retrieve the system location:

```bash
snmpget -v3 -u ADMIN -l authPriv \
  -a SHA -A AdminAuth123 \
  -x AES -X AdminPriv123 \
  192.0.2.1 1.3.6.1.2.1.1.6.0
```

Modify the system location:

```bash
snmpset -v3 -u ADMIN -l authPriv \
  -a SHA -A AdminAuth123 \
  -x AES -X AdminPriv123 \
  192.0.2.1 1.3.6.1.2.1.1.6.0 s "Sapporo"
```

Both operations succeed.

### Verification Summary

| Test | Expected Result |
|---|---|
| MONITOR: GET sysName.0 using authPriv | Success |
| MONITOR: SET sysLocation.0 using authPriv | Failure |
| ADMIN: GET sysName.0 using authPriv | Success |
| ADMIN: SET sysLocation.0 using authPriv | Success |
| ADMIN: SET ifAdminStatus using authPriv | Failure |
| Either user using authNoPriv | Failure |
| Either user using noAuthNoPriv | Failure |
| Either user with an incorrect authentication password | Failure |
| Either user with an incorrect privacy password | Failure |
| Either user from an unauthorized source address | Failure |

## SNMPv3 Security Recommendations

Recommended SNMPv3 configuration practices include:

- Require the `authPriv` security level.
- Use SHA-2 authentication when supported.
- Use AES privacy rather than DES or Triple DES.
- Configure strong, separate authentication and privacy passwords.
- Restrict SNMP access using ACLs.
- Explicitly configure read and write views.
- Grant write access only when required.
- Use individual user credentials when appropriate.
- Avoid unnecessary changes to the local engine ID.
- Remove unused SNMP users and groups.
- Remove legacy SNMP communities when SNMPv1 and SNMPv2c are not required.
- Isolate management traffic within a dedicated management network or VRF where appropriate.

## Key Concepts

- SNMPv3 USM provides user identification, authentication, privacy, and timeliness checking.
- VACM determines authorization to access managed objects.
- SNMPv3 supports three security levels: noAuthNoPriv, authNoPriv, and authPriv.
- SNMPv3 does not support privacy without authentication.
- The `noauth`, `auth`, and `priv` group keywords specify minimum security requirements.
- A user with privacy credentials can use authNoPriv if the applicable group permits it.
- The `auth sha` keywords specify SHA-1 authentication.
- The `auth sha-2 256` keywords specify SHA-256 authentication on supported releases.
- Authentication and privacy algorithms are configured per user, not per group.
- SNMPv3 supports separate read, write, and notify views.
- Multiple users can belong to the same group.
- ACLs can be associated with SNMP groups and users.
- The SNMP engine ID uniquely identifies an SNMP engine.
- Authentication and privacy keys are localized using the authoritative engine ID.
- Changing the local engine ID can invalidate existing SNMPv3 user keys.
- The agent is authoritative for GET and SET operations.
- The notification sender is authoritative for traps.
- The notification receiver is authoritative for informs.
- SNMPv3 uses engine boots and engine time values for timeliness checking.
- SNMPv3 timeliness checking does not require NTP synchronization.
- Authenticated SNMPv3 users are not displayed in the normal running configuration.
- Use `show snmp user` to verify SNMPv3 users.
- Configuring SNMPv3 does not automatically disable SNMPv1 or SNMPv2c.