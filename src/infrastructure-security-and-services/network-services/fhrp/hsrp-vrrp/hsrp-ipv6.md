# HSRP for IPv6

**HSRP for IPv6** provides a redundant IPv6 default gateway using a shared virtual IPv6 link-local address and virtual MAC address. IPv6 hosts can discover this gateway dynamically through Router Advertisements (RAs).

This page focuses on the IPv6-specific aspects of HSRP. Priority, preemption, timers, and object tracking operate on the same principles covered in [HSRP Operation and Configuration](hsrp.md) and [Object Tracking and Conditional Failover](tracking.md).

Use the shared IOL lab topology in [4.5.a First-Hop Redundancy Protocols](../overview.md).

## Protocol Characteristics

HSRP for IPv6 requires **HSRP version 2** and IPv6 unicast routing.

| Feature | HSRPv2 for IPv4 | HSRP for IPv6 |
|---|---|---|
| Group number range | 0-4095 | 0-4095 |
| Multicast destination | `224.0.0.102` | `FF02::66` |
| UDP port | 1985 | 2029 |
| Default virtual MAC | `0000.0C9F.Fxxx` | `0005.73A0.0xxx` |
| Typical virtual gateway address | IPv4 unicast address | IPv6 link-local address |
| Address resolution | ARP | Neighbor Discovery (ND) |
| Dynamic gateway discovery | DHCPv4 or manual configuration | IPv6 Router Advertisements |

The HSRP control messages and IPv6 Router Advertisements are separate types of traffic. HSRP messages coordinate the routers' roles, whereas RAs inform hosts about the virtual default router and IPv6 network parameters.

### Virtual MAC Addresses

The default virtual MAC address for an IPv6 HSRP group is:

```text
0005.73A0.0xxx
```

The final 12 bits (`xxx`) contain the group number in hexadecimal.

| Group | Hexadecimal | Virtual MAC address |
|---|---|---|
| 0 | `000` | `0005.73A0.0000` |
| 10 | `00A` | `0005.73A0.000A` |
| 20 | `014` | `0005.73A0.0014` |
| 4095 | `FFF` | `0005.73A0.0FFF` |

### Virtual Link-Local Addresses

A virtual link-local address can be configured manually or generated automatically from the HSRP virtual MAC using modified EUI-64.

For group 10, the automatically generated address using the default virtual MAC is calculated as follows:

```text
Virtual MAC:            00:05:73:A0:00:0A
Insert FF:FE:           00:05:73:FF:FE:A0:00:0A
Invert the U/L bit:     02:05:73:FF:FE:A0:00:0A
Interface identifier:   0205:73FF:FEA0:000A
Virtual link-local:     FE80::205:73FF:FEA0:A
```

Both routers derive the same address because they use the same default virtual MAC for the group. The virtual link-local address is distinct from each router's own interface link-local address.

## Router Advertisements and Neighbor Discovery

Without an FHRP, PC1 can learn R1 (`FE80::1`) and R2 (`FE80::2`) as separate default routers. With HSRP for IPv6, the intended default router is the shared virtual link-local address instead.

Cisco IOS XE documents the following behavior when IPv6 HSRP is enabled:

- The active group advertises the virtual link-local address in RAs (as the IPv6 source address).
- Periodic RAs for a router's physical interface link-local address cease after a final RA when at least one HSRP virtual link-local address is configured on the interface.
- A group stops sending periodic virtual-router RAs after leaving the Active state and sending a final RA.

The physical link-local addresses remain usable for routing protocols and other IPv6 communication. Configuring HSRP does not remove those addresses or change the source addresses used by OSPFv3.

PC1 uses Neighbor Discovery to resolve the virtual link-local address to the virtual MAC address. The active HSRP router handles forwarding for the virtual gateway. When the active role moves to R2, the same virtual IPv6 and MAC addresses remain available on the LAN.

The advertised prefixes can also provide SLAAC information to hosts. **SLAAC address configuration and default router discovery are distinct functions:** the host obtains its own address from a prefix, and learns the default router from the RA source address and router lifetime.

Do not normally configure `ipv6 nd ra suppress all` merely to prevent physical-router advertisements. HSRP already handles periodic RA advertisement of the virtual router; indiscriminate RA suppression can interfere with dynamic host configuration. Verify the actual RA behavior on the target image.

---

## Basic Configuration

Use VLAN 10 and configure R1 as the preferred active router and R2 as the standby router.

Restore the baseline routing and interface configurations before starting. Remove conflicting HSRP IPv4 groups, VRRP groups, and VRRS pathways from previous exercises as necessary. These examples use group 10 for IPv6 only.

| Parameter | R1 | R2 |
|---|---|---|
| LAN interface | E0/1.10 | E0/1.10 |
| Global unicast address | `2001:DB8:10::1/64` | `2001:DB8:10::2/64` |
| Physical link-local address | `FE80::1` | `FE80::2` |
| Virtual link-local address | `FE80::FE` | `FE80::FE` |
| Group | 10 | 10 |
| Priority | 110 | 100 |
| Preemption | Enabled | Enabled |

### R1

```text
R1(config)# ipv6 unicast-routing
R1(config)# interface Ethernet0/1.10
R1(config-subif)# standby version 2
R1(config-subif)# standby 10 ipv6 FE80::FE
R1(config-subif)# standby 10 priority 110
R1(config-subif)# standby 10 preempt
```

### R2

```text
R2(config)# ipv6 unicast-routing
R2(config)# interface Ethernet0/1.10
R2(config-subif)# standby version 2
R2(config-subif)# standby 10 ipv6 FE80::FE
R2(config-subif)# standby 10 priority 100
R2(config-subif)# standby 10 preempt
```

The physical interface addresses and OSPFv3 configuration should already be present from the base lab. The `standby 10 ipv6` command configures a virtual address, not a physical interface address. Do not configure `FE80::FE` using `ipv6 address ... link-local` on either router.

### PC1

PC1 is an IOL router operating as an IPv6 host. Keep its existing IPv4 configuration unchanged.

```text
PC1(config)# no ipv6 unicast-routing
PC1(config)# interface Ethernet0/0
PC1(config-if)# ipv6 address autoconfig
PC1(config-if)# no shutdown
```

PC1 should discover the virtual router via RAs. No manually configured IPv6 default gateway is required in host mode. If it retains previous default router entries, allow them to expire or reinitialize its interface to solicit fresh advertisements. Inspect the learned router list before testing failover.

### Verification

```text
R1# show standby brief
R1# show standby Ethernet0/1.10
R1# show ipv6 interface Ethernet0/1.10
R2# show standby Ethernet0/1.10
```

Expected results:

| Field | R1 | R2 |
|---|---|---|
| State | Active | Standby |
| Priority | 110 | 100 |
| Virtual IPv6 address | `FE80::FE` | `FE80::FE` |
| Virtual MAC | `0005.73A0.000A` | `0005.73A0.000A` |

On PC1:

```text
PC1# show ipv6 interface Ethernet0/0
PC1# show ipv6 routers
PC1# show ipv6 neighbors
PC1# ping ipv6 2001:DB8:3::3
```

Confirm that PC1 learns `FE80::FE` as its default router and resolves it to `0005.73A0.000A`. Generate traffic before checking the neighbor cache if necessary. The ping to R3's loopback tests actual forwarding through the gateway rather than just local virtual-address reachability.

---

## Automatic Virtual Link-Local Address Generation

Instead of manually selecting the virtual link-local address, use the `autoconfig` keyword on both routers.

Remove the existing explicit virtual link-local address first:

```text
R1(config-subif)# no standby 10 ipv6 FE80::FE
R1(config-subif)# standby 10 ipv6 autoconfig
R2(config-subif)# no standby 10 ipv6 FE80::FE
R2(config-subif)# standby 10 ipv6 autoconfig
```

For group 10, the expected virtual address is `FE80::205:73FF:FEA0:A`, assuming the default MAC address is used.

Use `show standby` to verify the generated address. Recheck priority and preemption after changing the address; reapply them if the image removed any group settings. On PC1, verify the new default router and neighbor entry after refreshing its learned information.

`standby 10 ipv6 autoconfig` generates the HSRP virtual link-local address. It does not configure the physical interface's IPv6 address through SLAAC.

## Global Virtual IPv6 Addresses

On supported IOS/IOS XE releases, additional global virtual IPv6 addresses can be assigned to an HSRP group. Keep the virtual link-local address configured as well.

For example, with the original manually configured virtual link-local address:

```text
R1(config-subif)# standby 10 ipv6 FE80::FE
R1(config-subif)# standby 10 ipv6 2001:DB8:10::FE/64
R2(config-subif)# standby 10 ipv6 FE80::FE
R2(config-subif)# standby 10 ipv6 2001:DB8:10::FE/64
```

If switching back from `autoconfig`, remove that configuration first.

The global virtual address provides a shared IPv6 endpoint in addition to the virtual link-local address. Multiple global virtual addresses are supported on applicable images by repeating the command with different addresses.

| Address type | Example syntax |
|---|---|
| Explicit link-local | `standby 10 ipv6 FE80::FE` |
| Automatically generated link-local | `standby 10 ipv6 autoconfig` |
| Global virtual address | `standby 10 ipv6 2001:DB8:10::FE/64` |

The IOS command reference specifies a prefix length for a global virtual address and no prefix length for an explicit link-local address. Check `standby 10 ipv6 ?` for the forms available on your IOL image.

**A global virtual address is not necessary for normal default-router redundancy.** IPv6 hosts normally discover their next-hop router using its link-local address.

## Dual-Stack HSRP

When configuring HSRP for both IPv4 and IPv6 on the same IOS interface, use separate group numbers to keep their elections and tracking independent and avoid platform restrictions on reusing group IDs between address families.

For example, group 10 for IPv4 and group 110 for IPv6:

```text
R1(config-subif)# standby version 2
R1(config-subif)# standby 10 ip 192.168.10.254
R1(config-subif)# standby 10 priority 110
R1(config-subif)# standby 10 preempt
R1(config-subif)# standby 110 ipv6 FE80::FE
R1(config-subif)# standby 110 priority 110
R1(config-subif)# standby 110 preempt
```

Remove the previous group 10 IPv6 configuration before using this example. On R2, configure the same virtual addresses and group numbers with priority 100 and preemption enabled.

Changing the interface HSRP version also affects existing IPv4 groups on that interface. Ensure both peers use version 2. IPv4 and IPv6 group states need not be identical; configure priorities and tracking deliberately for both address families.

For the remaining examples, return to the IPv6-only group 10 configuration.

---

## Object Tracking and Failover

HSRP adjacency alone does not guarantee IPv6 reachability beyond the gateway. If R1's upstream E0/0 fails but its LAN subinterface remains up, R1 can retain the active role despite losing its route to R3.

Configure an IPv6 route tracking object for R3's loopback and associate it with the IPv6 HSRP group. Use an unused tracking object number (110 in this example).

```text
R1(config)# track 110 ipv6 route 2001:DB8:3::3/128 reachability
R1(config-track)# exit
R1(config)# interface Ethernet0/1.10
R1(config-subif)# standby 10 track 110 decrement 30
```

With R1's normal priority of 110 and R2's priority of 100, losing the route reduces R1's priority to 80. R2 can then take over because preemption is enabled.

| Condition | R1 priority | R2 priority | Active router |
|---|---|---|---|
| Normal | 110 | 100 | R1 |
| R1 loses the tracked route | 80 | 100 | R2 |
| Route recovers | 110 | 100 | R1 |

Test by shutting down R1's upstream interface, not its LAN interface:

```text
R1(config)# interface Ethernet0/0
R1(config-if)# shutdown
```

Verify:

```text
R1# show track 110
R1# show standby brief
R2# show standby brief
PC1# ping ipv6 2001:DB8:3::3
PC1# show ipv6 routers
PC1# show ipv6 neighbors
```

Restore E0/0 with `no shutdown` and verify recovery and preemption. Because the OSPFv3 LAN interfaces are passive in the shared topology, R1 cannot learn an alternative OSPFv3 path via R2 across the LAN.

IPv6 route tracking support depends on the software image. Interface line protocol tracking (`track 110 interface Ethernet0/0 line-protocol`) is a simpler alternative for physical link failures. It does not detect loss of the IPv6 route while the link remains up.

## Troubleshooting

| Symptom | Check |
|---|---|
| `standby ... ipv6` is rejected | HSRPv2, IPv6 routing, image support, existing group configuration |
| Both routers become Active | Group numbers, version, VLAN connectivity, authentication, multicast delivery |
| PC1 learns only the physical routers | IPv6 HSRP state, RA behavior, stale default-router entries |
| PC1 does not learn an IPv6 address | SLAAC configuration, advertised prefix and RA suppression |
| PC1 resolves the virtual gateway but cannot reach R3 | IPv6 routing and return path, active router's upstream reachability |
| Tracking does not lower priority | Object state, correct HSRP group number, configured decrement |
| Priority changes but Active does not move | Preemption on the higher-priority peer, resulting priorities |

On SW1, `show mac address-table vlan 10` can help identify the port associated with the virtual MAC. Generate traffic after failover before checking the table. A packet capture on VLAN 10 can distinguish HSRP control traffic (`FF02::66`, UDP 2029) from ICMPv6 RS/RA and NS/NA messages.

---

## Practice Exercises

### Exercise 1: IPv6 Gateway Discovery

Starting from the base topology, configure group 10 with a manually specified virtual link-local address. Make R1 the preferred active router and enable recovery to R1 after a failure. Verify that PC1 dynamically learns the virtual gateway and reaches R3's IPv6 loopback. Shut down R1's LAN subinterface and observe the change in HSRP state and PC1's neighbor information. Restore the interface.

### Exercise 2: Automatic and Global Virtual Addresses

Replace the manually configured virtual link-local address with an automatically generated one. Predict its value and virtual MAC address before using `show standby`. Add `2001:DB8:10::FE/64` as a global virtual address if supported. Verify that PC1 still uses the virtual link-local address for default-router discovery.

### Exercise 3: Upstream Failure

Configure IPv6 route tracking so that R2 becomes active when R1 loses its route to R3's loopback. Test upstream failure and recovery without shutting down R1's LAN interface. Confirm both the effective priority change and end-to-end IPv6 connectivity.

Before moving on to the next page, restore the base topology and remove the IPv6 HSRP configuration from both routers. Verify that native RAs resume and refresh the hosts' learned router information.

## References

- [Cisco IOS XE 17.x: HSRP for IPv6](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_ip6-fhrp-hsrp-xe.html)
- [Cisco IOS First Hop Redundancy Protocols Command Reference: standby ipv6](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/command/fhp-cr-book/fhp-s2.html)
- [Cisco: IPv6 HSRP Configuration Example](https://www.cisco.com/c/en/us/support/docs/ip/hot-standby-router-protocol-hsrp/113216-ipv6-hsrp-00.html)
- [Cisco IOS XE 17.x: IPv6 Route Tracking](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_iap-ipv6-route-track.html)
- [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861)
