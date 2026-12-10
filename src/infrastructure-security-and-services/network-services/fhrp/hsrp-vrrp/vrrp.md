# VRRP Operation and Configuration

**Virtual Router Redundancy Protocol (VRRP)** is an open-standard First-Hop Redundancy Protocol (FHRP) that allows multiple routers on a LAN to provide a shared virtual default gateway.

This page focuses on VRRPv2 and VRRPv3 for IPv4. Use the shared IOL lab topology in [4.5.a First-Hop Redundancy Protocols](../overview.md).

## VRRP Operation

A VRRP group is identified by a **Virtual Router Identifier (VRID)**, also called the group number. Routers participating in the group share one or more virtual IP addresses and a virtual MAC address.

- The **master router** answers ARP requests for the virtual IP address and forwards traffic sent to the virtual MAC address.
- **Backup routers** monitor advertisements from the master and can take over if the master fails.

RFC 9568 uses the term **Active** instead of **Master**. Older RFCs and Cisco IOS command output use Master, so this page uses that terminology.

```text
              R1                         R2
           E0/1.10                    E0/1.10
         192.168.10.1               192.168.10.2
            Master                     Backup
              |                          |
              +-----------SW1------------+
                           |
                          PC1
                     192.168.10.100

             Virtual IP: 192.168.10.254
             VRID: 10
```

PC1 uses `192.168.10.254` as its default gateway. If R1 fails, R2 takes over the virtual gateway while PC1 continues using the same virtual IP and MAC addresses.

Unlike HSRP, VRRP has no separately elected standby router. Multiple backup routers can monitor the same master. Their priorities influence how quickly they take over after a failure.

---

## VRRP Versions

| Feature | VRRPv2 | VRRPv3 |
|---|---|---|
| Standard | RFC 3768 | RFC 9568 (supersedes RFC 5798) |
| Address families | IPv4 | IPv4 and IPv6 |
| VRID range | 1-255 | 1-255 per address family |
| IPv4 multicast destination | `224.0.0.18` | `224.0.0.18` |
| IP protocol number | 112 | 112 |
| IPv4 TTL | 255 | 255 |
| Default advertisement interval | 1 second | 1000 milliseconds |
| Advertisement interval field | Seconds | Centiseconds (10 ms units) |
| Millisecond timer support | Cisco-specific extension | Standard subsecond support |
| Preemption by default | Enabled | Enabled |
| Authentication | Cisco text and MD5 extensions | Not supported by standard VRRPv3 |
| Cisco configuration mode | Interface configuration | VRRP address-family submode |

VRRP runs directly over IP, not TCP or UDP. Receiving routers check that the IPv4 TTL is 255. This prevents ordinary routed packets from being accepted as local VRRP advertisements.

**VRRPv3 supports IPv4 as well as IPv6.** The global command `fhrp version vrrp v3` changes the Cisco configuration model; it is not an interface-specific version command like `standby version 2`.

### Virtual MAC Addresses

Both VRRPv2 and VRRPv3 use the same virtual MAC address format for IPv4:

```text
0000.5E00.01xx
```

The final byte (`xx`) is the VRID in hexadecimal.

| VRID | Hexadecimal | Virtual MAC |
|---|---|---|
| 1 | `01` | `0000.5E00.0101` |
| 10 | `0A` | `0000.5E00.010A` |
| 20 | `14` | `0000.5E00.0114` |
| 255 | `FF` | `0000.5E00.01FF` |

VRRPv3 for IPv6 instead uses `0000.5E00.02xx`.

The master sends advertisements using the virtual MAC address as the Ethernet source MAC. When a backup takes over, its advertisements and gratuitous ARP messages help update the switch's MAC address table. The virtual gateway's MAC address remains unchanged.

---

## VRRP Messages and States

VRRP has one protocol message type: **Advertisement** (Type 1).

Advertisements carry information such as the VRID, sender priority, advertisement interval, and virtual IP addresses. During normal operation, only the master periodically sends advertisements. Backups listen for them.

Unlike HSRP, VRRP does not have separate Hello, Coup, or Resign message types.

### States

| State | Description |
|---|---|
| Initialize | The group is not yet participating in normal VRRP operation. |
| Backup | Monitors the master and is ready to take over. |
| Master | Advertises the virtual router, answers ARP for its VIPs, and forwards traffic addressed to its virtual MAC. |

A router that owns the virtual IP address normally starts directly in the Master state. A nonowner normally starts in Backup and waits for advertisements or the down timer to expire.

If the master stops advertising unexpectedly, the backups eventually declare it unavailable. If the master is shut down gracefully, it can send an advertisement with priority 0 to accelerate the transition.

---

## Priority and Preemption

| Priority | Meaning |
|---|---|
| 0 | Advertised by a master relinquishing responsibility; not a normal configured priority. |
| 1-254 | Configurable priorities for nonowners. |
| 100 | Default priority for a nonowner. |
| 255 | Reserved for the IP address owner. |

The preferred master is the router with the highest priority. If competing master routers have the same priority, the higher primary interface IPv4 address wins.

Priority also influences the down timer of backup routers. A higher-priority backup normally detects the absence of the master sooner.

**Preemption is enabled by default**, unlike HSRP. A higher-priority nonowner backup can take over from a lower-priority master. At equal priority, an established master is normally retained; the IP address tie-break resolves competing masters rather than forcing an equal-priority backup to preempt.

### IP Address Ownership

VRRP allows the virtual IP address to be an actual interface IP address of one of the participating routers. That router is the **IP address owner**.

For example, if VRID 10 uses `192.168.10.1` as its virtual IP address:

| Router | Interface IPv4 address | Virtual IP | Effective priority |
|---|---|---|---|
| R1 | `192.168.10.1` | `192.168.10.1` | 255 (owner) |
| R2 | `192.168.10.2` | `192.168.10.1` | 100 |

R1 automatically has priority 255. This priority is not obtained by configuring `vrrp 10 priority 255`.

If R1 fails, R2 becomes master and forwards traffic sent to the virtual gateway. When R1 returns, it takes back the master role even if preemption is disabled.

The owner's priority cannot be reduced through normal VRRP object-tracking priority decrements. If tracking should move the master role away from a router whose LAN interface is still operational, using a separate VIP such as `192.168.10.254` is usually preferable.

**Do not configure the same physical interface IP address on both routers.** Only the owner has the VIP as an actual interface IP address; the backup learns responsibility for it through VRRP.

### Traffic to the Virtual IP Address

A VRRP master can forward packets addressed to the virtual MAC without accepting packets whose IP destination is the VIP itself. Under RFC 3768, a nonowner master does not accept traffic addressed directly to the VIP. VRRPv3 defines Accept Mode, which is disabled by default in the standard. Implementation behavior can vary.

Therefore, a ping to the VIP may fail even when VRRP forwarding works. Test remote destinations (such as `3.3.3.3` in this lab) and check ARP rather than relying on a ping to the VIP alone. Do not confuse ARP resolution of the VIP with acceptance of IP packets addressed to the VIP.

---

## Basic VRRPv2 Configuration

Start with the shared lab's baseline configuration. Remove any HSRP group or other FHRP using the same virtual IP on E0/1.10 before beginning. Restore the normal interface MAC and routing settings if modified during earlier exercises.

Configure VRID 10 with VIP `192.168.10.254`. R1 should be the master and R2 the backup. Neither router is the IP address owner.

### R1

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# vrrp 10 priority 110
R1(config-subif)# vrrp 10 ip 192.168.10.254
```

### R2

```text
R2(config)# interface Ethernet0/1.10
R2(config-subif)# vrrp 10 ip 192.168.10.254
```

R2 uses the default priority of 100. Preemption is already enabled on both routers.

### PC1

```text
PC1(config)# ip default-gateway 192.168.10.254
```

PC1 is an IOL router with `no ip routing` configured, acting as an IPv4 host.

### Verification

```text
R1# show vrrp
R1# show vrrp brief
R2# show vrrp
PC1# ping 3.3.3.3
PC1# show arp
```

Expected results:

| Field | R1 | R2 |
|---|---|---|
| State | Master | Backup |
| Priority | 110 | 100 |
| Master Router | `192.168.10.1` (local) | `192.168.10.1` |
| Virtual IP | `192.168.10.254` | `192.168.10.254` |
| Virtual MAC | `0000.5E00.010A` | `0000.5E00.010A` |

PC1 should resolve the virtual gateway to `0000.5E00.010A`. If it still has an ARP entry from the previous HSRP exercise, clear its ARP cache using `clear arp-cache` and generate traffic again.

### Test Failover

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# shutdown
```

Check that R2 becomes master and that PC1 can reach `3.3.3.3`. Restore R1's subinterface with `no shutdown` and verify that it becomes master again due to its higher priority and default preemption behavior.

Shutting down R1's upstream E0/0 instead does not directly stop its VRRP advertisements on E0/1.10. Object tracking is needed to tie the master role to upstream reachability in this topology.

---

## VRRP Timers

VRRP differs from HSRP because there is no independently configured group hold timer. The backup calculates a **Master Down Interval** based on the advertisement interval and its own priority.

### VRRPv2 Timer Calculation

Using the formulas in RFC 3768, with all times expressed in seconds:

```text
Skew_Time = (256 - local priority) / 256
Master_Down_Interval = (3 * Advertisement_Interval) + Skew_Time
```

For R2 with priority 100 and an advertisement interval of 1 second:

```text
Skew_Time = (256 - 100) / 256 = 0.609375 sec
Master_Down_Interval = 3 + 0.609375 = 3.609375 sec
```

The higher a backup router's priority, the smaller its skew time. This gives the preferred backup a head start when several backups detect a master failure.

If the master sends an advertisement with priority 0, the backup sets its down timer to the skew time instead of waiting the full down interval.

These are the standard VRRPv2 formulas. Cisco's subsecond VRRPv2 extension may calculate operational timers differently; check the actual value in `show vrrp` when using that extension.

### Advertisement Interval

Configure advertisements every 2 seconds on both routers:

```text
R1(config-subif)# vrrp 10 timers advertise 2
R2(config-subif)# vrrp 10 timers advertise 2
```

Restore the default:

```text
R1(config-subif)# no vrrp 10 timers advertise
R2(config-subif)# no vrrp 10 timers advertise
```

### Timer Learning

On Cisco IOS, VRRPv2 timer learning is **disabled by default**. Without learning, routers should use matching advertisement intervals; a mismatch can cause advertisements to be rejected and multiple masters to appear.

Enable timer learning on a router acting as a backup:

```text
R2(config-subif)# vrrp 10 timers learn
```

For example, if R1 advertises every 3 seconds and R2 is locally configured for 1 second, timer learning allows R2 to use the master's advertised interval when calculating its Master Down Interval.

```text
R1(config-subif)# vrrp 10 timers advertise 3
R2(config-subif)# vrrp 10 timers learn
```

Configure learning on both routers if either may act as a backup. Learning the current master's interval is not the same as permanently changing the configured advertisement timer; verify the interval after a role change.

Disable learning:

```text
R2(config-subif)# no vrrp 10 timers learn
```

### Millisecond Timers

Cisco IOS supports subsecond VRRPv2 timers as a proprietary extension:

```text
R1(config-subif)# vrrp 10 timers advertise msec 500
R2(config-subif)# vrrp 10 timers advertise msec 500
```

VRRPv2 does not encode subsecond advertisement intervals in its standard packet field. Configure the same millisecond interval manually on every participating router rather than relying on timer learning. Cisco documents that the displayed learned master advertisement interval on backups may still be 1 second when this extension is in use.

Do not assume interoperability with non-Cisco routers using VRRPv2 subsecond timers. VRRPv3 is the standard alternative for subsecond operation.

---

## Preemption and Initialization Delays

### Disable Preemption

```text
R1(config-subif)# no vrrp 10 preempt
```

With preemption disabled, a recovered nonowner R1 does not take over from a functioning lower-priority R2. It can still become master if R2 fails. The IP address owner is an exception and always preempts.

Restore preemption:

```text
R1(config-subif)# vrrp 10 preempt
```

### Preemption Delay

```text
R1(config-subif)# vrrp 10 preempt delay minimum 30
```

This delays preemption to allow a recovering higher-priority nonowner router time to prepare for forwarding (for example, to learn upstream routes). The default preemption delay is zero.

### Initialization Delay

```text
R1(config-subif)# vrrp delay minimum 30 reload 60
```

| Keyword | Purpose |
|---|---|
| `minimum 30` | Delay initialization after the interface comes up. |
| `reload 60` | Apply a startup-specific delay to the first interface-up event after a reload. |

The `vrrp delay` command applies to all VRRP groups on the interface, not a single VRID. It delays group initialization rather than merely delaying takeover of an existing master.

Restore the default (no initialization delay):

```text
R1(config-subif)# no vrrp delay
```

---

## VRRPv2 Authentication

Authentication is disabled by default. Cisco IOS implements optional text and MD5 authentication extensions for VRRPv2; these are not part of standard RFC 3768 authentication behavior. Use matching methods and keys on all routers. VRRPv3 does not support these authentication commands.

### Plaintext Authentication

On both routers:

```text
R1(config-subif)# vrrp 10 authentication text JITLVRRP
R2(config-subif)# vrrp 10 authentication text JITLVRRP
```

Use a short text string (up to eight characters). This provides a basic matching check, not meaningful cryptographic protection.

### MD5 Key String

Replace text authentication on both routers:

```text
R1(config-subif)# vrrp 10 authentication md5 key-string JITL-VRRP-KEY-01
R2(config-subif)# vrrp 10 authentication md5 key-string JITL-VRRP-KEY-01
```

MD5 authentication validates a keyed digest rather than transmitting the key as plaintext. This is a legacy authentication mechanism.

The `timeout` keyword allows a temporary overlap between old and new keys when changing the key string:

```text
R2(config-subif)# vrrp 10 authentication md5 key-string JITL-VRRP-KEY-02 timeout 60
R1(config-subif)# vrrp 10 authentication md5 key-string JITL-VRRP-KEY-02 timeout 60
```

For 60 seconds after each local key change, that router can accept digests generated with either key. Change backup routers first and the master last, promptly enough to avoid expiration of the master-down timer. Unlike HSRP, backups do not normally send periodic advertisements to the master.

### MD5 Key Chain

Configure the following on both R1 and R2:

```text
key chain VRRP-KEYS
 key 1
  key-string JITL-VRRP-KEY-01
 exit
exit
interface Ethernet0/1.10
 vrrp 10 authentication md5 key-chain VRRP-KEYS
```

Key chains allow key IDs and time-based key lifetimes. Match the sending and accepting keys between peers and ensure clocks are synchronized when using lifetimes. Cisco key-string authentication uses key ID 0; if mixing key-string and key-chain methods on supported images, the matching key-chain key must use ID 0.

Remove authentication from both routers before the VRRPv3 exercises:

```text
R1(config-subif)# no vrrp 10 authentication
R2(config-subif)# no vrrp 10 authentication
```

**An authentication mismatch can cause a backup to stop accepting master advertisements and become master itself.** Verify both routers after any authentication change.

---

## Additional VRRPv2 Options

### Secondary Virtual IP Addresses

A single VRRP group can provide gateways for multiple IPv4 subnets on the same LAN. All of its VIPs share the group's master and virtual MAC.

For example, temporarily add `192.168.110.0/24` as a secondary subnet on VLAN 10:

```text
R1(config-subif)# ip address 192.168.110.1 255.255.255.0 secondary
R1(config-subif)# vrrp 10 ip 192.168.110.254 secondary

R2(config-subif)# ip address 192.168.110.2 255.255.255.0 secondary
R2(config-subif)# vrrp 10 ip 192.168.110.254 secondary
```

The primary VIP `192.168.10.254` remains configured. Use matching virtual address lists on both routers. Remove the secondary VIP and interface address after testing to restore the shared topology.

### Group Shutdown

```text
R1(config-subif)# vrrp 10 shutdown
R1(config-subif)# no vrrp 10 shutdown
```

Where supported, this administratively disables or reenables a single VRRP group without shutting down its interface or deleting the configuration. It is useful for controlled failover testing.

### Group Description

```text
R1(config-subif)# vrrp 10 description VLAN10-GATEWAY
```

A description documents the purpose of the group; it does not affect the election.

---

## VRRPv3 for IPv4

VRRPv3 introduces address-family configuration and standard subsecond advertisements. On Cisco IOS XE, enable the version globally before creating VRRPv3 groups.

Remove existing VRRPv2 groups first, including those on other interfaces, if present. The version change affects the device globally. Confirm exact conversion and removal syntax on your image with `?`.

### R1

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# no vrrp 10 ip 192.168.10.254
R1(config-subif)# exit
R1(config)# fhrp version vrrp v3
R1(config)# interface Ethernet0/1.10
R1(config-subif)# vrrp 10 address-family ipv4
R1(config-if-vrrp)# address 192.168.10.254 primary
R1(config-if-vrrp)# priority 110
```

### R2

```text
R2(config)# interface Ethernet0/1.10
R2(config-subif)# no vrrp 10 ip 192.168.10.254
R2(config-subif)# exit
R2(config)# fhrp version vrrp v3
R2(config)# interface Ethernet0/1.10
R2(config-subif)# vrrp 10 address-family ipv4
R2(config-if-vrrp)# address 192.168.10.254 primary
```

Remove any remaining VRRPv2 group-specific settings if the image retains them after removing the VIP. The snippets assume a clean group and no incompatible settings from previous exercises.

PC1 continues to use the same virtual gateway and virtual MAC address. R1 should become master again.

### VRRPv3 Timer Configuration

Inside VRRP address-family configuration mode, the interval is expressed in **milliseconds**:

```text
R1(config-if-vrrp)# timers advertise 500
R2(config-if-vrrp)# timers advertise 500
```

The default is 1000 milliseconds. Unlike the CLI, the VRRPv3 packet encodes the interval in centiseconds (10 ms units). Configure intervals representable in that field.

VRRPv3 backups use the master's advertised interval to compute their down timer when processing valid master advertisements. This is standard protocol behavior, unlike optional Cisco VRRPv2 timer learning.

Using the same advertisement interval on all routers is still recommended to ensure predictable behavior when the master changes.

VRRPv3 scales skew time with the master's advertised interval:

```text
Skew_Time = ((256 - local priority) * Master_Adver_Interval) / 256
Master_Down_Interval = (3 * Master_Adver_Interval) + Skew_Time
```

For a backup with priority 100 and a master advertisement interval of 500 ms:

```text
Skew_Time = (156 * 500) / 256 = 304.6875 ms
Master_Down_Interval = 1500 + 304.6875 = 1804.6875 ms
```

The actual output can differ slightly due to timer resolution or rounding.

### Other VRRPv3 Options

These commands are entered in VRRP address-family configuration mode:

| Command | Purpose |
|---|---|
| `priority 110` | Set nonowner priority. |
| `preempt` | Enable preemption. |
| `no preempt` | Disable preemption for nonowners. |
| `preempt delay minimum 30` | Delay takeover of an existing master. |
| `timers advertise 500` | Set the local advertisement interval to 500 ms. |
| `address 192.168.110.254 secondary` | Add a secondary VIP (configure the corresponding secondary subnet first). |
| `match-address` | Enable checking advertised secondary addresses against the local configuration (default). |
| `no match-address` | Disable that secondary-address matching check. |
| `description VLAN10-GATEWAY` | Add a group description. |
| `shutdown` | Administratively disable the group. |
| `no shutdown` | Reenable the group. |
| `vrrpv2` | Enable simultaneous VRRPv2 support for IPv4 interoperability, where supported. |

The `vrrpv2` compatibility option is intended for migration, not normal homogeneous VRRPv3 operation. It does not restore the legacy interface-level VRRPv2 configuration model. During mixed-version operation, use matching addresses and compatible timer settings (whole seconds) and do not assume Cisco-specific VRRPv2 authentication works. Prefer a consistent protocol version throughout the group.

### Verification

```text
R1# show vrrp
R1# show vrrp brief
R1# show vrrp detail
R2# show vrrp detail
PC1# ping 3.3.3.3
```

VRRPv3 detailed output can include the address family, advertisement counters by version, invalid advertisement counters, and address mismatch counters.

---

## HSRP vs. VRRP: Important Lab Differences

| Feature | HSRP | VRRP |
|---|---|---|
| Preemption default | Disabled | Enabled |
| Backup election | One designated standby | Multiple backups possible |
| Physical IP as VIP | Use a separate VIP | IP address ownership supported |
| IP address owner priority | Not applicable | 255 |
| Periodic messages | Hello messages from participating routers according to state | Advertisements from master |
| Failure detection | Hello and hold timers | Advertisement interval and calculated down timer |
| Default hello/advertisement interval | 3 seconds | 1 second |
| Timer learning | Active router advertises timers (version restrictions apply) | VRRPv2: optional; VRRPv3: standard backup behavior |
| Protocol | UDP 1985 | IP protocol 112 |

---

## Verification and Troubleshooting

```text
R1# show running-config interface Ethernet0/1.10
R1# show vrrp
R1# show vrrp brief
R1# show vrrp interface Ethernet0/1.10
R1# show ip interface brief
R1# show ip route 3.3.3.3
SW1# show mac address-table address 0000.5e00.010a
PC1# show arp
PC1# show ip route
PC1# ping 3.3.3.3
```

Use `show vrrp detail` on VRRPv3-capable images. Use `debug vrrp ?` to inspect available debugging options on your image; disable debugging with `undebug all` after testing.

| Symptom | Check |
|---|---|
| Both routers are master | VLAN/trunk connectivity, VRID, protocol version, authentication, timer mismatch, and filtering of IP protocol 112. |
| Wrong router is master | Effective priority, owner status, preemption, configured delays, and existing master state. |
| Priority decrement has no effect | Check whether the router is the IP address owner. |
| Failover is slower than expected | Advertisement interval, local backup priority, down timer, and initialization delays. |
| VIP does not respond to ping | Check owner/acceptance behavior and test a remote destination instead. |
| Master is correct but remote traffic fails | Upstream routing, return paths, ARP cache, and switch MAC table. |
| VRRPv3 commands are unavailable | Global version selection and platform/image support. |

**A healthy VRRP election does not prove end-to-end reachability.** Verify both control-plane state and actual host traffic.

## Related Features

- [Object Tracking and Conditional Failover](tracking.md): Reduce nonowner priority when interfaces, routes, or IP SLA operations fail.
- [Load Sharing Using Multiple FHRP Groups](load-sharing.md): Distribute master roles between routers.
- [Virtual Router Redundancy Service (VRRS)](vrrs.md): Use VRRPv3 leader groups and associated pathways where supported.
- [VRRP for IPv6](vrrp-ipv6.md): Configure IPv6 address families, virtual link-local addresses, and RA/ND behavior.

---

## Practice Exercises

Use the shared topology. Restore the baseline between exercises, and do not leave incompatible VRRPv2 and VRRPv3 configurations active at the same time.

### Exercise 1: Elections, Ownership, and Recovery

1. Configure VRRPv2 on VLAN 10 with VIP `192.168.10.254` and VRID 10. Make R1 master using priority 120.
2. Verify PC1's ARP entry and reachability to R3's IPv4 loopback.
3. Disable preemption on R1, fail its LAN subinterface, and restore it. Explain the resulting master role.
4. Enable preemption with a 30-second delay and test recovery again.
5. Remove the original group from both routers and reconfigure the group to use R1's actual IP address as the VIP. Change PC1's default gateway accordingly.
6. Verify the effective priority and test whether the address owner recovers its master role even with preemption disabled.
7. Restore the original VIP and gateway after testing.

### Exercise 2: Timers and Authentication

1. Configure 2-second VRRPv2 advertisements on both routers. Calculate R2's Master Down Interval for priority 100 and compare it with the operational output.
2. Enable timer learning on R2 and change R1's advertisement interval to 4 seconds. Inspect the local and master intervals on R2.
3. Configure 500-ms VRRPv2 advertisements manually on both routers, disabling timer learning for this test. Compare the displayed local and learned intervals.
4. Restore default timers and configure matching MD5 authentication. Intentionally introduce a mismatched key in this isolated lab and observe the states on both routers.
5. Restore matching keys, then change to a new key using a 60-second grace period, changing the master last.

### Exercise 3: VRRPv3 for IPv4

1. Remove the VRRPv2 configuration and enable VRRPv3 globally on both routers.
2. Configure IPv4 VRID 10 with the original VIP and make R1 the master.
3. Configure a 500-ms advertisement interval on both routers. Calculate the expected Master Down Interval of R2.
4. Capture VRRP advertisements on VLAN 10. Identify the destination IPv4 address, IP protocol number, TTL, version, VRID, priority, and interval field.
5. Test master failover and recovery. Compare the behavior of a graceful group shutdown and a sudden loss of R1's LAN link.
6. Verify PC1 can reach R3's loopback throughout steady-state operation before and after failover.

---

## References

- [Cisco IOS XE 17.x: Configuring VRRP](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-vrrp-0.html)
- [Cisco IOS XE 17.x: VRRPv3 Protocol Support](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhrp-vrrpv3-xe.html)
- [Cisco IOS First Hop Redundancy Protocols Command Reference: VRRP](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/command/fhp-cr-book/fhp-v1.html)
- [RFC 3768: Virtual Router Redundancy Protocol (VRRP)](https://www.rfc-editor.org/rfc/rfc3768) (VRRPv2, historical)
- [RFC 9568: Virtual Router Redundancy Protocol (VRRP) Version 3 for IPv4 and IPv6](https://www.rfc-editor.org/rfc/rfc9568)

**Platform note:** Examples use the shared IOL topology and Cisco IOS/IOS XE syntax. Feature availability, version conversion, default settings, and displayed timers may vary between images. The configuration examples have not been executed on IOL.
