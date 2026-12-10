# HSRP Operation and Configuration

**Hot Standby Router Protocol (HSRP)** is a Cisco-developed First-Hop Redundancy Protocol (FHRP) that allows multiple routers on a LAN to provide a shared virtual default gateway.

This page focuses on HSRP for IPv4. Use the shared IOL lab topology in [4.5.a First-Hop Redundancy Protocols](../overview.md).

## HSRP Operation

An HSRP group consists of routers participating in the same virtual router on a LAN. Each router has its own interface IP address, but the group has a shared **virtual IP address** and, by default, a shared **virtual MAC address**.

- The **active router** answers ARP requests for the virtual IP address and forwards traffic sent to the virtual MAC address.
- The **standby router** is the designated replacement for the active router.
- Other participating routers monitor the group and can become the standby router if necessary.

Only one router should be active in a healthy HSRP group. A single group does not provide load balancing between routers.

In VLAN 10 of the shared lab:

```text
              R1                         R2
           E0/1.10                    E0/1.10
         192.168.10.1               192.168.10.2
            Active                     Standby
              |                          |
              +-----------SW1------------+
                           |
                          PC1
                     192.168.10.100

             Virtual IP: 192.168.10.254
             HSRP group: 10
```

PC1 uses `192.168.10.254` as its default gateway. It resolves this address to the virtual MAC address using ARP.

If R1 fails, R2 assumes the active role and begins forwarding traffic addressed to the virtual MAC address. PC1 does not need to change its default gateway or normally change its ARP mapping. The switch must learn that the virtual MAC address is now reachable through R2's port.

HSRP controls the **first hop** from the host, not the entire forwarding path. Routing protocols independently determine the return path and how the active router reaches remote destinations.

---

## HSRP Versions

| Feature | HSRPv1 | HSRPv2 |
|---|---|---|
| Group number range | 0-255 | 0-4095 |
| IPv4 multicast destination | `224.0.0.2` | `224.0.0.102` |
| UDP port (IPv4) | 1985 | 1985 |
| IPv4 virtual MAC | `0000.0C07.ACxx` | `0000.0C9F.Fxxx` |
| Millisecond timer advertisement | Not supported | Supported |
| IPv6 support | No | Yes |
| Packet format | Original fixed format | TLV-based format, including a sender identifier |

HSRPv1 is the default on traditional IOS and many IOS XE platforms. The version is configured **per interface**, not per HSRP group.

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# standby version 2
```

Both routers must use the same HSRP version on the LAN. HSRPv1 and HSRPv2 do not interoperate. Changing the version reinitializes the groups on the interface and changes their default virtual MAC addresses.

HSRPv2's expanded group number range allows group numbers to match VLAN IDs above 255. It does not guarantee that a platform can support 4096 simultaneous HSRP groups.

### Virtual MAC Addresses

The group number is encoded in hexadecimal in the default virtual MAC address.

| Group (decimal) | Group (hex) | HSRPv1 | HSRPv2 |
|---|---|---|---|
| 10 | `00A` | `0000.0C07.AC0A` | `0000.0C9F.F00A` |
| 20 | `014` | `0000.0C07.AC14` | `0000.0C9F.F014` |
| 100 | `064` | `0000.0C07.AC64` | `0000.0C9F.F064` |
| 300 | `12C` | Not supported | `0000.0C9F.F12C` |

The HSRPv1 MAC uses the low eight bits for the group number. The HSRPv2 MAC uses the low twelve bits.

The virtual MAC addresses for HSRP IPv6 are different and are covered in [HSRP for IPv6](hsrp-ipv6.md).

---

## HSRP Messages and States

HSRP uses three message types for group coordination:

| Message | Opcode | Purpose |
|---|---:|---|
| Hello | 0 | Advertise group information and maintain peer state |
| Coup | 1 | Announce an attempt to take over the active role |
| Resign | 2 | Indicate that the active router is relinquishing its role |

Hello messages include information such as the group number, state, priority, virtual IP address, and timer values (subject to version-specific encoding).

### States

| State | Meaning |
|---|---|
| Initial (Init) | HSRP is not running yet or the interface is unavailable |
| Learn | The router does not yet know the virtual IP address |
| Listen | The virtual IP address is known, but the router is neither active nor standby |
| Speak | The router exchanges hellos and participates in elections |
| Standby | The router is the designated backup |
| Active | The router is responsible for the virtual gateway |

Routers in the Speak, Standby, and Active states send periodic hellos. Routers do not necessarily pass through every state during every transition.

A router configured with the virtual IP address does not need to wait to learn it. In a two-router group, the stable states are normally Active and Standby. With additional routers, the remaining participants can be in Listen.

When the active router becomes unavailable, the standby router can become active after its active timer expires or after receiving a relevant resign message. Another eligible router can then become standby.

---

## Priority and Preemption

The default HSRP priority is **100**. The configured priority range is 1-255.

During an election, routers compare:

1. HSRP priority (higher is preferred).
2. Primary interface IPv4 address (higher is preferred when priorities are equal).

For an existing active router, a separate rule applies: **a higher-priority router must have preemption enabled to take over from an operational active router.** Equal priority and a higher IP address alone do not cause preemption.

Preemption is disabled by default.

```text
R1(config-subif)# standby 10 priority 110
R1(config-subif)# standby 10 preempt
```

Configure preemption on the router that should take over when it has the higher effective priority, not on the router that should relinquish the role.

### Failover vs. Preemption

| Event | Result |
|---|---|
| Active router fails | Standby can become active, regardless of preemption configuration |
| Higher-priority router joins an existing group with preemption disabled | Existing active router normally remains active |
| Higher-priority router joins with preemption enabled | Higher-priority router can take over |
| Equal-priority router with higher IP joins an existing group | Does not preempt solely because of its IP address |
| Active priority decreases below standby priority | Standby can take over if it has preemption enabled |

**Preemption is not required for ordinary failover when the active router disappears.** It matters when the existing active router is still participating in HSRP.

## Basic Configuration

Configure HSRPv1 on R1 and R2 in VLAN 10. R1 should normally be active and R2 should be standby. Both routers have preemption enabled so that subsequent changes in effective priority can trigger a takeover.

### R1

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# standby version 1
R1(config-subif)# standby 10 ip 192.168.10.254
R1(config-subif)# standby 10 priority 110
R1(config-subif)# standby 10 preempt
```

### R2

```text
R2(config)# interface Ethernet0/1.10
R2(config-subif)# standby version 1
R2(config-subif)# standby 10 ip 192.168.10.254
R2(config-subif)# standby 10 priority 100
R2(config-subif)# standby 10 preempt
```

On images where HSRPv1 is the default, the explicit `standby version 1` command can be omitted.

### PC1

PC1 is an IOL router configured to operate as an end host. Replace its physical default gateway with the virtual address:

```text
PC1(config)# no ip routing
PC1(config)# no ip default-gateway 192.168.10.1
PC1(config)# ip default-gateway 192.168.10.254
```

### Verification

```text
R1# show standby brief
R1# show standby Ethernet0/1.10
R2# show standby brief
PC1# show ip route
PC1# ping 3.3.3.3
PC1# show arp
SW1# show mac address-table address 0000.0c07.ac0a
```

Example `show standby brief` output on R1 (illustrative):

```text
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Et0/1.10    10   110 P Active  local           192.168.10.2    192.168.10.254
```

Expected results:

- R1 is Active, R2 is Standby.
- Both routers agree on group 10 and virtual IP `192.168.10.254`.
- PC1 resolves the virtual IP to `0000.0C07.AC0A` after generating traffic.
- SW1 learns the virtual MAC toward R1 (E0/0), assuming the entry has been learned and has not aged out.
- PC1 can reach R3's loopback address `3.3.3.3`.

### Test Failover

Shut down R1's VLAN 10 subinterface:

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# shutdown
```

Verify that R2 becomes active and that PC1 regains connectivity to R3. Inspect the ARP and MAC tables again. With the default virtual MAC mechanism, the host's virtual IP-to-MAC mapping remains the same, while the switch's forwarding entry moves to R2 (E0/1).

Restore the interface:

```text
R1(config-subif)# no shutdown
```

R1 should reclaim the active role because it has a higher priority and preemption enabled. Some packet loss is possible during transitions.

**Important:** Shutting down R1's upstream interface E0/0 instead of its LAN interface does not inherently cause HSRP failover. R1 can continue sending HSRP hellos on E0/1.10 while it has no route to R3. This is addressed in [Object Tracking and Conditional Failover](tracking.md).

---

## HSRP Timers

| Timer | Default | Purpose |
|---|---|---|
| Hello | 3 seconds | Interval between HSRP hello messages |
| Hold | 10 seconds | Time used to detect loss of an active or standby peer |

The active and standby timers are refreshed by appropriate hello messages from the corresponding router. Failure detection depends on when the last hello was received, and a graceful transition can be faster than waiting for the hold timer. Timer jitter and software scheduling also affect observed timings.

Configure a 1-second hello interval and 3-second hold time on both routers:

```text
R1(config-subif)# standby 10 timers 1 3
R2(config-subif)# standby 10 timers 1 3
```

### Millisecond Timers

```text
R1(config-subif)# standby 10 timers msec 250 msec 750
R2(config-subif)# standby 10 timers msec 250 msec 750
```

Use a hold time of at least three times the hello interval as a practical guideline. Very aggressive timers can lead to instability, particularly under CPU load in virtual labs.

### Timer Learning

HSRP can learn timer values from peers, with the active router's advertised timers taking precedence. However:

- HSRPv1 does not encode millisecond timer values. Configure matching timers on all routers when either timer is specified in milliseconds.
- HSRPv2 can advertise and learn millisecond values.

Configure consistent timers on every router in the group to avoid unexpected changes when the active role moves.

Verify configured and operational timers with `show standby Ethernet0/1.10`. Restore defaults with `no standby 10 timers` on both routers.

## Preemption and Initialization Delays

A router can become active before its upstream routing has converged. HSRP provides two different delay mechanisms to address startup and recovery behavior.

### Preemption Delay

```text
R1(config-subif)# standby 10 preempt delay minimum 30 reload 60
```

| Keyword | Purpose |
|---|---|
| `minimum` | Delay takeover by a preempting router |
| `reload` | Provide a startup-specific delay after a router reload |
| `sync` | Allow IP redundancy clients to postpone preemption for a bounded period |

These values are specified in seconds. The minimum and reload options are the most useful for ordinary routing convergence. Do not interpret these as additive timers or as a guarantee of how long an outage lasts.

A preemption delay concerns taking over from an existing active router. It is not the same as delaying initialization of the HSRP protocol.

To remove the preemption delay while retaining preemption:

```text
R1(config-subif)# no standby 10 preempt delay
```

### Initialization Delay

```text
R1(config-subif)# standby delay minimum 30 reload 60
```

This command applies to the interface's HSRP groups, rather than only group 10. It delays group initialization after an interface comes up, with a separate startup delay following a reload. Reception of an HSRP packet can cancel the initialization delay.

| Command | Scope | Purpose |
|---|---|---|
| `standby 10 preempt delay ...` | Group 10 | Delay preemption |
| `standby delay minimum ... reload ...` | Interface | Delay HSRP group initialization |

Remove the initialization delay with `no standby delay`.

---

## Authentication

HSRP authentication helps prevent routers with mismatched credentials from participating in a group. Both HSRPv1 and HSRPv2 support text and MD5 authentication on applicable IOS images.

### Plaintext Authentication

On both R1 and R2:

```text
R1(config-subif)# standby 10 authentication JITL
R2(config-subif)# standby 10 authentication JITL
```

Traditional HSRP text authentication uses an eight-character field; the default string is `cisco`. Plaintext authentication is not cryptographically secure.

### MD5 Key String

Replace the text authentication configuration with MD5 authentication on both routers:

```text
R1(config-subif)# standby 10 authentication md5 key-string JITL-HSRP
R2(config-subif)# standby 10 authentication md5 key-string JITL-HSRP
```

The routers use a keyed digest to validate HSRP messages rather than sending the key itself as a plaintext authentication field. MD5 is a legacy mechanism, not a modern security recommendation.

The optional `timeout` keyword allows temporary acceptance of the old and new digests during a key change on supported images.

### MD5 Key Chain

Configure the same key chain and key on both routers:

```text
R1(config)# key chain HSRP-KEYS
R1(config-keychain)# key 1
R1(config-keychain-key)# key-string JITL-HSRP
R1(config-keychain-key)# exit
R1(config-keychain)# exit
R1(config)# interface Ethernet0/1.10
R1(config-subif)# standby 10 authentication md5 key-chain HSRP-KEYS
```

Repeat on R2. Key chains allow multiple keys and scheduled send/accept lifetimes. If using key lifetimes, ensure the devices have consistent time and overlapping valid keys as required.

Verify with:

```text
R1# show standby Ethernet0/1.10
R1# show key chain
```

An authentication mismatch can cause each router to ignore the other's messages and become active independently (dual-active). The same symptom can occur with mismatched versions, group numbers, or broken Layer 2 connectivity.

Change authentication on both routers in a controlled lab exercise. Restore default authentication with `no standby 10 authentication` on both devices.

---

## Additional HSRP Options

### Learning the Virtual IP Address

The virtual IPv4 address can be omitted on a participating router:

```text
R2(config-subif)# standby 10 ip
```

The router can learn the address from HSRP messages from a peer. At least one participating router must have configured or previously learned the virtual address for the group to operate normally.

For a clean demonstration, remove the old `standby 10 ip` configuration on R2 before enabling the group without an address. Keep the virtual IP explicitly configured on R1. Verify the learned address with `show standby`.

Explicitly configuring the same virtual IP on both routers is more predictable for most lab tasks.

### Secondary Virtual IP Addresses

A group can provide virtual gateways in multiple IPv4 subnets on the same interface. The addresses share the same HSRP group and virtual MAC address; they do not elect active routers independently.

For example, add a secondary subnet to VLAN 10:

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# ip address 172.16.10.1 255.255.255.0 secondary
R1(config-subif)# standby 10 ip 172.16.10.254 secondary

R2(config)# interface Ethernet0/1.10
R2(config-subif)# ip address 172.16.10.2 255.255.255.0 secondary
R2(config-subif)# standby 10 ip 172.16.10.254 secondary
```

The primary virtual address remains `192.168.10.254`. Both virtual addresses move together during failover. For an end-to-end test from a host in the secondary subnet, ensure the upstream network has a return route to that subnet.

Remove the secondary virtual and interface addresses on both routers before continuing:

```text
R1(config-subif)# no standby 10 ip 172.16.10.254
R1(config-subif)# no ip address 172.16.10.1 255.255.255.0 secondary
```

Use `172.16.10.2` for R2's interface address when removing it.

### Custom Virtual MAC Address

By default, HSRP derives the virtual MAC from the version and group number. Override it with:

```text
R1(config-subif)# standby 10 mac-address 0200.0000.0010
R2(config-subif)# standby 10 mac-address 0200.0000.0010
```

Use the same unique unicast MAC on both routers. Avoid conflicts with other devices or groups on the LAN.

Verify with `show standby`, the host ARP table, and the switch MAC address table. Clear or refresh stale host ARP entries if necessary.

Restore the default virtual MAC with `no standby 10 mac-address` on both routers.

### Using the Burned-In Address (BIA)

```text
R1(config-subif)# standby use-bia
R2(config-subif)# standby use-bia
```

This changes HSRP to use the active router's interface hardware MAC instead of the standard shared MAC. When the active router changes, the virtual IP address stays the same but the MAC associated with it changes. Gratuitous ARP helps update hosts' ARP caches, so failover depends on hosts accepting the new mapping.

This is an interface-level option, not a per-group option. On supported IOS implementations it can affect subinterfaces sharing the parent interface; check the optional `scope interface` keyword if a more limited scope is required.

Do not combine it with `standby mac-address`. Restore normal behavior with `no standby use-bia` on both routers. Support varies by platform, especially on virtual interfaces.

### Gratuitous ARP

When a router becomes active, HSRP can send gratuitous ARP messages for the virtual IP address to announce gateway ownership and refresh forwarding information. With the default virtual MAC, the host mapping need not change, but the switch needs to learn the virtual MAC on the new port. With `use-bia` or a changed virtual MAC, the host's ARP mapping also needs updating.

On supported releases, `standby arp gratuitous` can tune gratuitous ARP transmission behavior. Use the CLI help to inspect the supported count and interval options rather than memorizing platform-dependent values.

### ICMP Redirect Handling

An IPv4 router can send an **ICMP Redirect (Type 5)** to inform a host that a better next hop exists on the same LAN. This typically occurs when a router receives a packet and forwards it out the same interface on which it was received.

However, redirecting a host to a router's physical IP address can bypass HSRP redundancy. If that router subsequently fails, the host may lose connectivity despite HSRP operating correctly.

**HSRP-aware ICMP redirect filtering** prevents this problem by modifying or suppressing outgoing ICMP redirect messages.

This feature is enabled by default on interfaces configured with HSRP.

#### Redirect Processing

HSRP maintains information about the physical and virtual IP addresses of HSRP routers on the LAN. When generating an ICMP redirect, it checks the proposed next-hop IP address against this information.

| Next-Hop Router | Default Behavior |
|---|---|
| Active HSRP router | Replace the physical next-hop IP address with a corresponding virtual IP address. |
| Passive HSRP router | Suppress the redirect. |
| Unknown (non-HSRP) router | Permit the redirect without modifying the next-hop IP address. |

A **passive HSRP router** is a router that participates in one or more HSRP groups on the interface but is not active for any of them.

For example, assume the following HSRP groups are configured on VLAN 10:

| Group | Virtual IP | Active Router |
|---|---|---|
| 10 | `192.168.10.254` | R1 |
| 11 | `192.168.10.253` | R2 |

PC1 uses `192.168.10.254` as its default gateway.

If R1 determines that PC1 should use R2 as the next hop for a particular destination, HSRP modifies the ICMP redirect as follows:

| Field | Before HSRP Processing | After HSRP Processing |
|---|---|---|
| Source IP | `192.168.10.1` | `192.168.10.254` |
| Gateway address | `192.168.10.2` | `192.168.10.253` |

The source IP address is also modified because the host expects the redirect to originate from the gateway it used to send the original packet.

PC1 can now use the virtual IP address of group 11 for that destination, preserving HSRP redundancy.

#### Enabling and Disabling HSRP Redirect Filtering

Enable HSRP-aware ICMP redirect filtering:

```text
R1(config-subif)# standby redirect
```

Disable HSRP-aware ICMP redirect filtering:

```text
R1(config-subif)# no standby redirect
```

**Disabling HSRP redirect filtering does not itself disable ICMP redirects.** It disables HSRP's special processing of those messages.

To disable IPv4 ICMP redirects entirely, use:

```text
R1(config-subif)# no ip redirects
```

#### Redirects to Unknown Routers

By default, HSRP permits redirects to next-hop routers that are unknown to its redirect-filtering mechanism.

Allow redirects to unknown next hops:

```text
R1(config-subif)# standby redirect unknown
```

Suppress redirects to unknown next hops:

```text
R1(config-subif)# no standby redirect unknown
```

The latter command restricts redirects to next hops for which HSRP can identify an active virtual gateway.

Redirects to known passive HSRP routers are suppressed regardless of the `unknown` setting.

#### Passive Router Advertisements

HSRP routers exchange additional advertisement messages to communicate whether they have any active HSRP groups on an interface.

These advertisements allow routers to distinguish between passive HSRP routers and routers that do not participate in HSRP.

| Interface State | Description | Advertisement Behavior |
|---|---|---|
| Active | At least one active HSRP group | Sent when the first group becomes active |
| Passive | At least one HSRP group, but none active | Sent periodically |
| Dormant | No HSRP groups | Sent when the last group is removed |

The advertisement and holddown timers can be modified:

```text
R1(config-subif)# standby redirect timers 30 120
```

| Parameter | Purpose |
|---|---|
| `30` | Passive router advertisement interval, in seconds |
| `120` | Time before a learned passive router entry expires, in seconds |

These timers maintain the information used for ICMP redirect filtering. They are independent of the standard HSRP hello and hold timers and do not directly control HSRP failover.

#### Interaction with `standby use-bia`

HSRP uses the destination MAC address of the original packet to identify which gateway IP address the host used.

When `standby use-bia` is configured, the physical interface IP address and HSRP virtual IP addresses can share the same MAC address.

Consequently, the router may be unable to determine which gateway IP address the host used and, therefore, which source IP address to use in the ICMP redirect.

In this situation, the ICMP redirect is suppressed.

#### Verification

```text
R1# show standby redirect
R1# show standby redirect Ethernet0/1.10
R1# show standby redirect Ethernet0/1.10 active
R1# show standby redirect Ethernet0/1.10 passive
R1# show standby redirect Ethernet0/1.10 timers
R1# debug standby events icmp
```

The `show standby redirect` command displays:

- Whether HSRP redirect filtering is enabled.
- Whether redirects to unknown routers are permitted.
- Passive router advertisement and holddown timers.
- Active HSRP routers and their virtual IP/MAC addresses.
- Passive HSRP routers and their remaining holddown times.
- Redirect-processing hit counters.

The supported verification commands and default timer values may vary depending on the software release.

#### Command Summary

| Command | Effect |
|---|---|
| `standby redirect` | Enable HSRP-aware ICMP redirect filtering |
| `no standby redirect` | Disable HSRP-aware ICMP redirect filtering |
| `standby redirect unknown` | Allow redirects to unknown next hops |
| `no standby redirect unknown` | Suppress redirects to unknown next hops |
| `standby redirect timers` | Modify passive router advertisement and holddown timers |
| `ip redirects` | Enable IPv4 ICMP redirects |
| `no ip redirects` | Disable IPv4 ICMP redirects entirely |

---

## Related Features

| Feature | Page |
|---|---|
| Adjust HSRP priority or shut down a group based on tracked state | [Object Tracking and Conditional Failover](tracking.md) |
| Distribute the active role across independent groups | [Load Sharing Using Multiple FHRP Groups](load-sharing.md) |
| Make groups follow another group's state using `standby name` and `standby follow` | [HSRP Multiple Group Optimization (MGO)](mgo.md) |
| Configure HSRP virtual IPv6 gateways | [HSRP for IPv6](hsrp-ipv6.md) |

Do not confuse multiple independent HSRP groups (which can elect different active routers) with MGO client groups (which follow a master group's state).

## Verification and Troubleshooting

| Command | Purpose |
|---|---|
| `show standby brief` | Summarize state, priority, preemption, and virtual addresses |
| `show standby Ethernet0/1.10` | Inspect group state, timers, peer addresses, authentication, virtual MAC, and tracking |
| `show running-config interface Ethernet0/1.10` | Inspect local configuration |
| `show standby redirect` | Inspect HSRP redirect information (where supported) |
| `debug standby events` | Observe HSRP state changes (where supported) |
| `debug standby packets` | Observe HSRP messages (where supported) |
| `undebug all` | Disable debugging |

When troubleshooting, distinguish a control-plane problem from a forwarding problem.

| Symptom | Checks |
|---|---|
| Both routers are active | Same VLAN and trunk connectivity, version, group, authentication, multicast packet delivery, timer stability |
| Router remains in Learn | At least one router must advertise the virtual IP |
| Unexpected router is active | Effective priority, election history, preemption, preemption delay, tracking |
| Frequent state changes | Timer mismatch, packet loss, CPU scheduling, interface flaps, unstable tracked objects |
| HSRP is healthy but the host cannot reach remote networks | Host gateway and ARP entry, switch MAC table, active router routing table, upstream return path |
| Connectivity fails when upstream link fails | Tracking is absent or does not monitor the relevant failure |
| Host loses connectivity after changing virtual MAC | Stale ARP entry, inconsistent virtual MAC configuration, switch learning |

Useful forwarding-plane tests in the shared lab:

```text
PC1# show arp
PC1# ping 192.168.10.254
PC1# ping 3.3.3.3
SW1# show mac address-table address 0000.0c07.ac0a
SW1# show interfaces trunk
R1# show ip route 3.3.3.3
R2# show ip route 3.3.3.3
R3# show ip route 192.168.10.0
```

Adjust the MAC address in the switch command when using HSRPv2 or a custom MAC. A successful ping to the virtual gateway alone does not prove remote connectivity.

## Practice Exercises

Use the shared IOL topology. Start from a clean baseline without any FHRP configuration, and verify reachability to R3 before beginning. Restore the basic HSRP configuration between independent exercises unless instructed otherwise.

### Exercise 1: Elections and Failover

1. Configure HSRPv1 group 10 in VLAN 10 using virtual IP `192.168.10.254`.
2. Ensure R1 is active with priority 120 and R2 is standby with priority 100. Disable preemption on both routers.
3. Configure PC1 to use the virtual gateway and verify connectivity to R3.
4. Shut down R1 E0/1.10 and verify failover.
5. Restore R1 E0/1.10 and observe that R2 normally remains active. Enable preemption on R1 and verify that it reclaims the active role.
6. Give both routers priority 120 and confirm that R2 does not preempt R1 merely because its IPv4 address is higher. Ensure R2 has preemption enabled for this test.

### Exercise 2: Version, Timers, and Authentication

1. Convert both routers to HSRPv2 and verify the new virtual MAC address.
2. Configure hello and hold times of 250 ms and 750 ms.
3. Configure MD5 authentication using a key chain named `FHRP` with key ID 1.
4. Intentionally configure an incorrect key on R2. Observe the group states and restore the correct key.
5. Capture HSRP traffic if your lab environment supports packet captures. Identify the multicast destination, UDP port, group, and timer values.

### Exercise 3: Recovery and Advanced Options

1. Configure a minimum preemption delay of 15 seconds on R1 and enable preemption on both routers.
2. Force R2 to become active by temporarily increasing its priority above R1's. Restore R2's original priority and observe the delayed takeover by R1.
3. Add a secondary virtual IP address in a second IPv4 subnet on the same VLAN 10 interface. Verify that both virtual addresses use the same HSRP group.
4. Configure a custom virtual MAC address on both routers and verify PC1's ARP entry.
5. Restore the default virtual MAC, then test `standby use-bia` if supported by your IOL image. Compare PC1's ARP entry before and after failover.
6. Restore the original addressing, MAC behavior, timers, priorities, and authentication before moving on.

The goal is to predict the active router, verify the virtual gateway's forwarding behavior, and diagnose mismatched HSRP configuration without relying on memorized lab solutions.

## References

- [Cisco IOS XE 17.x: Configuring HSRP](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-hsrp-0.html)
- [Cisco IOS First Hop Redundancy Protocols Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/command/fhp-cr-book/fhp-s2.html)
- [Cisco: Troubleshoot HSRP Common Issues](https://www.cisco.com/c/en/us/support/docs/ip/hot-standby-router-protocol-hsrp/10583-62.html)
- [Cisco: Understand the Hot Standby Router Protocol Features and Functionality](https://www.cisco.com/c/en/us/support/docs/ip/hot-standby-router-protocol-hsrp/9234-hsrpguidetoc.html)
- [RFC 2281: Cisco Hot Standby Router Protocol (HSRP)](https://www.rfc-editor.org/rfc/rfc2281) (describes HSRPv1)

**Platform note:** Examples use IOS-style syntax and the shared IOL lab topology. Feature availability, command output, and timer behavior may vary by IOL image and IOS XE release.
