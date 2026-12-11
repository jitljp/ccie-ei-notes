# Load Sharing Using Multiple FHRP Groups

A single HSRP or VRRP group has one router responsible for forwarding traffic sent to its virtual gateway. The other routers provide redundancy but do not share the forwarding responsibility for that virtual gateway.

**Multiple FHRP groups** allow different routers to be active for different virtual gateways. This makes use of both routers during normal operation while retaining redundancy if either router fails.

Two common approaches are:

- **Across VLANs:** Assign a different preferred gateway router to each VLAN.
- **Within a VLAN:** Configure multiple virtual gateways in the same subnet and distribute hosts among them.

This is **load sharing**, not dynamic per-packet or per-flow load balancing within a single FHRP group. The amount of traffic handled by each router depends on which gateway the hosts use and how much traffic those hosts generate.

Use the shared IOL lab topology in [4.5.a First-Hop Redundancy Protocols](../overview.md).

---

## Load Sharing Across VLANs

Configure R1 as the preferred gateway for VLAN 10 and R2 as the preferred gateway for VLAN 20.

```text
                         R3
                        /  \
                       /    \
                      R1    R2
                      |      |
                      +--SW1-+
                         /  \
                        /    \
                      PC1    PC2
                    VLAN 10 VLAN 20

                  Preferred gateways:
                  VLAN 10: R1
                  VLAN 20: R2
```

| VLAN | Group | Virtual IP       | R1 Priority | R2 Priority | Preferred Forwarder |
|------|-------|------------------|-------------|-------------|---------------------|
| 10   | 10    | `192.168.10.254` | 120         | 100         | R1                  |
| 20   | 20    | `192.168.20.254` | 100         | 120         | R2                  |

Both routers participate in both groups. Each group conducts its own election independently.

### HSRP Configuration

Start with the baseline lab configuration. Remove any previous FHRP groups, custom timers, authentication, tracking, or MAC address modifications that would interfere with this exercise.

The following examples use HSRPv2 on both routers.

R1:

```text
interface Ethernet0/1.10
 standby version 2
 standby 10 ip 192.168.10.254
 standby 10 priority 120
 standby 10 preempt
!
interface Ethernet0/1.20
 standby version 2
 standby 20 ip 192.168.20.254
 standby 20 priority 100
 standby 20 preempt
```

R2:

```text
interface Ethernet0/1.10
 standby version 2
 standby 10 ip 192.168.10.254
 standby 10 priority 100
 standby 10 preempt
!
interface Ethernet0/1.20
 standby version 2
 standby 20 ip 192.168.20.254
 standby 20 priority 120
 standby 20 preempt
```

Configure the IOL hosts (with `no ip routing` already configured) to use their respective virtual gateways:

PC1:

```text
ip default-gateway 192.168.10.254
```

PC2:

```text
ip default-gateway 192.168.20.254
```

**Enable preemption on both routers for both groups.** This ensures that the preferred router can reclaim its group following recovery, restoring the original traffic distribution.

### Verification

```text
R1# show standby brief
R2# show standby brief
PC1# ping 3.3.3.3
PC2# ping 3.3.3.3
PC1# show arp
PC2# show arp
SW1# show mac address-table dynamic
```

Expected HSRP states:

| Router | Group 10 | Group 20 |
|---|---|---|
| R1 | Active | Standby |
| R2 | Standby | Active |

Expected HSRPv2 virtual MAC addresses:

| Group | Virtual MAC | Expected SW1 Port in the Corresponding VLAN |
|---|---|---|
| 10 | `0000.0C9F.F00A` | E0/0 (toward R1) |
| 20 | `0000.0C9F.F014` | E0/1 (toward R2) |

Generate host traffic before examining the switch's dynamic MAC address table. The table may otherwise contain aged-out entries.

PC1 sends off-subnet traffic through R1, while PC2 sends off-subnet traffic through R2. A traceroute to R3's loopback can help identify the forwarding path, although the switch's virtual MAC entries and FHRP states are more direct evidence of gateway ownership.

**FHRP controls the first hop from the hosts, not the return path.** R3 can have equal-cost OSPF routes to both LANs through R1 and R2. Return traffic does not necessarily traverse the same gateway that forwarded the outgoing traffic.

---

## Failure and Recovery

Shut down R1's LAN-facing physical interface:

```text
R1(config)# interface Ethernet0/1
R1(config-if)# shutdown
```

Both of R1's LAN subinterfaces go down. R2 becomes responsible for both virtual gateways.

| Condition | VLAN 10 Forwarder | VLAN 20 Forwarder |
|---|---|---|
| Normal operation | R1 | R2 |
| R1 LAN interface down | R2 | R2 |
| R1 restored (with preemption) | R1 | R2 |
| R2 LAN interface down | R1 | R1 |
| R2 restored (with preemption) | R1 | R2 |

The hosts retain their existing default gateway IP and virtual MAC addresses. SW1 must learn the virtual MAC on the new forwarding port after failover. Some packet loss may occur during the transition.

Restore R1's interface:

```text
R1(config-if)# no shutdown
```

Verify that R1 reclaims group 10 but does not take over group 20.

### Failure Without Preemption

If preemption is disabled on R1 for group 10, R1 can still become active if no active router remains. However, after R1 recovers from the failure above, R2 can remain active for both groups despite R1 having a higher configured priority for group 10.

Redundancy still works, but the original load-sharing arrangement is not automatically restored.

---

## Combining Load Sharing with Object Tracking

A failure of R1's upstream E0/0 interface does not directly affect HSRP on E0/1.10 or E0/1.20. Without tracking, R1 can remain active for VLAN 10 even though it has lost its upstream route to R3.

Configure each router to track its own upstream interface. Associate that object with both HSRP groups on the router.

On both R1 and R2:

```text
track 1 interface Ethernet0/0 line-protocol
!
interface Ethernet0/1.10
 standby 10 track 1 decrement 30
!
interface Ethernet0/1.20
 standby 20 track 1 decrement 30
```

The object number is locally significant. Track 1 on R1 monitors R1's E0/0; track 1 on R2 monitors R2's E0/0.

The decrement must be large enough to reverse the priority relationship when the preferred router loses its upstream interface.

| Condition | R1 G10 | R2 G10 | R1 G20 | R2 G20 | Active Routers (G10 / G20) |
|---|---|---|---|---|---|
| Both uplinks Up | 120 | 100 | 100 | 120 | R1 / R2 |
| R1 uplink Down | 90 | 100 | 70 | 120 | R2 / R2 |
| R2 uplink Down | 120 | 70 | 100 | 90 | R1 / R1 |

A decrement of only 10 would reduce the preferred router's priority from 120 to 110, which is still higher than the other router's priority of 100. It would not trigger the intended takeover.

Shut down R1 E0/0, leaving the LAN interfaces operational. Check `show track 1` and `show standby brief` on both routers. Verify remote connectivity from both hosts after the transition. Restore E0/0 and verify recovery. Repeat on R2.

For a more meaningful test of upstream reachability, replace interface tracking with route tracking or IP SLA tracking, as described in [Object Tracking and Conditional Failover](tracking.md). Interface tracking alone cannot detect every failure beyond the local link.

**Note:** If both upstream paths fail, FHRP cannot restore external connectivity. The routers may still elect active gateways even though neither has a working path upstream.

---

## Load Sharing Within a Single VLAN

Multiple groups can also operate on the **same interface and subnet**. This is commonly called Multiple HSRP (MHSRP) when implemented using HSRP.

For example, configure two groups on Ethernet0/1.10:

| Group | Virtual IP | R1 Priority | R2 Priority | Preferred Forwarder |
|---|---|---|---|---|
| 10 | `192.168.10.254` | 120 | 100 | R1 |
| 11 | `192.168.10.253` | 100 | 120 | R2 |

The groups share the same underlying Ethernet interfaces but maintain independent state machines, priorities, timers, and virtual MAC addresses.

To test this using the existing topology, temporarily move PC2 into VLAN 10:

SW1:

```text
interface Ethernet0/3
 switchport access vlan 10
```

PC2:

```text
interface Ethernet0/0
 ip address 192.168.10.101 255.255.255.0
 exit
ip default-gateway 192.168.10.253
```

PC1 remains at `192.168.10.100/24` and continues using `192.168.10.254`.

### HSRP Configuration

Retain group 10 from the previous exercise. Restore both upstream links and add group 11.

R1:

```text
interface Ethernet0/1.10
 standby 11 ip 192.168.10.253
 standby 11 priority 100
 standby 11 preempt
 standby 11 track 1 decrement 30
```

R2:

```text
interface Ethernet0/1.10
 standby 11 ip 192.168.10.253
 standby 11 priority 120
 standby 11 preempt
 standby 11 track 1 decrement 30
```

The `track` commands assume the tracking objects from the previous exercise are still configured. They are optional for basic LAN failure testing.

```text
              R1                        R2
         192.168.10.1              192.168.10.2
         Active G10                 Active G11
         Standby G11                Standby G10
              |                         |
              +-----------SW1-----------+
                          /  \
                        PC1  PC2
                      .100    .101

          PC1 gateway: 192.168.10.254 (G10)
          PC2 gateway: 192.168.10.253 (G11)
```

Expected host ARP and switch MAC table entries:

| Host | Default Gateway | HSRPv2 Virtual MAC | Normal Forwarder |
|---|---|---|---|
| PC1 | `192.168.10.254` | `0000.0C9F.F00A` | R1 |
| PC2 | `192.168.10.253` | `0000.0C9F.F00B` | R2 |

Verify that both hosts can reach R3's loopback. Shut down one router's E0/1.10 and verify that the other router takes over both groups on VLAN 10. Restore the interface and verify that the original roles return.

### Host Gateway Assignment

HSRP does not automatically distribute hosts among multiple groups. Each host must be configured to use the appropriate VIP, for example through static host configuration or a suitable DHCP assignment policy.

If all hosts are assigned `192.168.10.254`, group 11 provides no normal outbound load sharing, even if R2 is active for it.

Configuring multiple virtual IP addresses in a **single** group using the `secondary` keyword also does not provide load sharing. All virtual addresses in that group share the same active router.

### Restore the Original Topology

Before continuing with the VLAN-based examples, remove group 11 from both routers (including its tracking, priority, and preemption configuration).

On both R1 and R2:

```text
interface Ethernet0/1.10
 no standby 11
```

On SW1:

```text
interface Ethernet0/3
 switchport access vlan 20
```

On PC2:

```text
interface Ethernet0/0
 ip address 192.168.20.100 255.255.255.0
 exit
ip default-gateway 192.168.20.254
```

Clear stale host ARP entries with `clear arp-cache` if necessary. If testing IPv6 later, verify that PC2 has also relearned the appropriate VLAN 20 IPv6 prefix and default router information.

---

## VRRP Load Sharing

The same principles apply to VRRP. Multiple VRIDs allow separate virtual gateways to have different master routers.

For these examples, remove the previous HSRP configuration from both LAN subinterfaces before configuring VRRP. Do not run HSRP and VRRP simultaneously for the same VIP. Ensure neither virtual IP is assigned as a physical interface address so that configurable priorities and object tracking can be used normally.

### VRRPv2 Across VLANs

Use the classic VRRPv2 configuration mode. If the routers are currently in VRRPv3 mode, remove any VRRPv3 groups before returning to the default version using `no fhrp version vrrp v3`, where supported.

R1:

```text
interface Ethernet0/1.10
 vrrp 10 priority 120
 vrrp 10 preempt
 vrrp 10 ip 192.168.10.254
!
interface Ethernet0/1.20
 vrrp 20 priority 100
 vrrp 20 preempt
 vrrp 20 ip 192.168.20.254
```

R2:

```text
interface Ethernet0/1.10
 vrrp 10 priority 100
 vrrp 10 preempt
 vrrp 10 ip 192.168.10.254
!
interface Ethernet0/1.20
 vrrp 20 priority 120
 vrrp 20 preempt
 vrrp 20 ip 192.168.20.254
```

VRRP preemption is enabled by default. The explicit `preempt` commands emphasize the intended recovery behavior and restore it if it was disabled in an earlier exercise.

To associate the existing upstream tracking object with both groups, configure on both routers:

```text
interface Ethernet0/1.10
 vrrp 10 track 1 decrement 30
!
interface Ethernet0/1.20
 vrrp 20 track 1 decrement 30
```

### VRRPv3 Across VLANs

VRRPv3 uses address-family configuration mode. Remove the VRRPv2 groups before changing the global VRRP version. The change affects the whole device, not only a particular interface.

R1:

```text
fhrp version vrrp v3
!
interface Ethernet0/1.10
 vrrp 10 address-family ipv4
  priority 120
  address 192.168.10.254 primary
  exit-vrrp
!
interface Ethernet0/1.20
 vrrp 20 address-family ipv4
  priority 100
  address 192.168.20.254 primary
  exit-vrrp
```

R2:

```text
fhrp version vrrp v3
!
interface Ethernet0/1.10
 vrrp 10 address-family ipv4
  priority 100
  address 192.168.10.254 primary
  exit-vrrp
!
interface Ethernet0/1.20
 vrrp 20 address-family ipv4
  priority 120
  address 192.168.20.254 primary
  exit-vrrp
```

On a clean group, preemption is already enabled. Object tracking can be added in VRRP address-family configuration mode on supported images; see [Object Tracking and Conditional Failover](tracking.md).

### Verification and Failover

```text
R1# show vrrp brief
R2# show vrrp brief
PC1# clear arp-cache
PC2# clear arp-cache
PC1# ping 3.3.3.3
PC2# ping 3.3.3.3
PC1# show arp
PC2# show arp
SW1# show mac address-table dynamic
```

| VRID | R1 | R2 | Virtual MAC (IPv4) |
|---|---|---|---|
| 10 | Master | Backup | `0000.5E00.010A` |
| 20 | Backup | Master | `0000.5E00.0114` |

Both VRRP versions use the same IPv4 virtual MAC format. RFC 9568 calls the forwarding role Active; Cisco command output may use Master.

Test LAN failure and restoration as in the HSRP example. With tracking configured, also test upstream interface failure.

**Use remote destinations to test forwarding.** A nonowner VRRP master may not respond to a ping addressed directly to its VIP, even though it is forwarding traffic correctly.

### VRRP Within a Single VLAN

The procedure is the same as for HSRP: move PC2 temporarily into VLAN 10 and use VRID 11 with VIP `192.168.10.253` on both routers. Configure R2 with the higher priority for VRID 11, while retaining R1 as master for VRID 10.

The IPv4 virtual MAC for VRID 11 is `0000.5E00.010B`.

An alternative VRRP design uses two address-owner groups: R1 owns the VIP of one group and R2 owns the VIP of the other. Each owner has priority 255 in its own group. However, normal priority-decrement tracking cannot reduce an address owner's priority, so the nonowner design used in this lab is more flexible for conditional failover.

---

## Design and Troubleshooting Considerations

| Issue | Explanation |
|---|---|
| One router is active/master for all groups | Check per-group priorities, current tracked priority, and preemption. |
| Load sharing does not return after recovery | Check whether preemption is enabled on the preferred router for its group. |
| Upstream failure does not change gateway roles | Check the tracked object, the FHRP group number, the priority decrement, and preemption on the other router. |
| Correct group states but traffic uses only one router | Check which VIP the hosts actually use. In a single VLAN, distribute hosts among the VIPs. |
| Correct FHRP state but no remote connectivity | Verify upstream routing, return routes, VLANs, trunks, and ARP/MAC entries. |
| FHRP works but traffic is uneven | Gateway assignment does not guarantee equal traffic volumes. |

In a campus topology with redundant Layer 2 distribution switches, consider aligning each VLAN's spanning-tree root with its preferred FHRP router. This can avoid unnecessary traffic across inter-switch links. The shared lab has only one Layer 2 switch, so no STP root tuning is required here.

**Multiple groups are not the same as HSRP Multiple Group Optimization (MGO) or VRRS.** In these examples, all groups operate independently. MGO and VRRS allow groups or virtual gateways to follow a controlling group, reducing independent control-plane activity in larger deployments. They are covered separately in [HSRP Multiple Group Optimization (MGO)](mgo.md) and [Virtual Router Redundancy Service (VRRS)](vrrs.md).

---

## Practice Exercises

### Exercise 1: HSRP Across VLANs

Starting from the baseline topology, configure HSRPv2 so that R1 normally forwards VLAN 10 traffic and R2 normally forwards VLAN 20 traffic. Use a virtual IP ending in `.254` in each VLAN.

- Either router must take over both groups if the other loses its LAN connection.
- The original traffic distribution must be restored automatically after recovery.
- Verify the group states and the virtual MAC addresses on SW1.

### Exercise 2: Conditional Failover

Extend Exercise 1 so that a loss of the exact route to R3's IPv4 loopback (`3.3.3.3/32`) on either gateway causes the other gateway to take over the affected group, provided its route is available.

- Use priorities of 120 and 100.
- Choose a suitable priority decrement.
- Test a routing failure while the physical uplink remains Up, for example by temporarily disabling OSPFv2 on R1's upstream interface.
- Verify tracked state, effective priority, gateway roles, and host connectivity.
- Restore OSPF and verify that the original roles return.

### Exercise 3: VRRP Within One VLAN

Temporarily place both hosts in VLAN 10. Replace HSRP with VRRPv2 or VRRPv3 and use two independent VRIDs with different virtual IP addresses.

- R1 must normally forward PC1's off-subnet traffic.
- R2 must normally forward PC2's off-subnet traffic.
- Neither router should be an IP address owner.
- Verify that both hosts retain connectivity after either router's LAN interface fails (allowing for convergence time).
- Restore the original VLAN assignments after the exercise.

---

## References

- [Cisco IOS XE 17.x: Configuring HSRP](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-hsrp-0.html) (multiple HSRP groups for load balancing)
- [Cisco IOS XE 17.x: Configuring VRRP](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-vrrp-0.html)
- [Cisco IOS XE: VRRPv3 Protocol Support](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/network-services/network-services/m_fhrp-vrrpv3-xe.html)
- [Cisco IOS XE 17.x: HSRP Multiple Group Optimization](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-hsrp-mgo.html)
- [RFC 9568: VRRP Version 3 for IPv4 and IPv6](https://www.rfc-editor.org/rfc/rfc9568.html)
