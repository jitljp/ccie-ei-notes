# VRRP for IPv6

VRRPv3 supports both IPv4 and IPv6. VRRPv2 supports only IPv4.

The election process, priority, preemption, and advertisement timers operate in the same way as VRRPv3 for IPv4. See [VRRP Operation and Configuration](vrrp.md) for those topics.

This page focuses on the IPv6-specific configuration and behavior. Use the [shared lab topology](../overview.md).

## IPv6-Specific Operation

| Parameter | VRRPv3 for IPv6 |
|---|---|
| VRID range | 1–255 |
| IP protocol number | 112 |
| Destination IPv6 address | `FF02::12` (link-local multicast) |
| Source IPv6 address | Sending interface's link-local address |
| Hop Limit | 255 |
| Virtual MAC address | `0000.5E00.02xx` |
| Primary virtual IP address | IPv6 link-local address |
| Default advertisement interval | 1000 ms |
| Default nonowner priority | 100 |
| Preemption | Enabled by default |

The final octet of the virtual MAC address (`xx`) is the VRID in hexadecimal. For VRID 10, the IPv6 virtual MAC address is `0000.5E00.020A`.

VRRP advertisements are sent directly over IPv6, not UDP or TCP. They use the router's own link-local IPv6 address as the source IP and the virtual MAC address as the source Ethernet address.

### Virtual IPv6 Addresses

A VRRPv3 IPv6 group requires a primary virtual link-local address. Configure the same primary VIP on every router in the group. Unlike HSRP's `autoconfig` option, the basic VRRP configuration explicitly specifies the virtual link-local address.

Secondary global unicast VIPs can also be configured, but are not necessary for default gateway redundancy. IPv6 hosts normally use a link-local next hop for their default route.

### Router Advertisements and Neighbor Discovery

VRRP advertisements (IP protocol 112) are used for redundancy between routers. IPv6 Router Advertisements (ICMPv6 type 134) are used for default router discovery by hosts. Do not confuse the two.

The VRRP master provides the virtual router's RA and Neighbor Discovery functions:

- The virtual link-local address identifies the default router in RAs.
- Hosts resolve the VIP to the VRRP virtual MAC address using Neighbor Discovery.
- A backup does not advertise itself as the virtual router or respond to Neighbor Solicitations on behalf of the virtual router while in the Backup state.
- When a backup takes over, it sends unsolicited Neighbor Advertisements for the virtual addresses and assumes the virtual router's forwarding responsibilities.

The host's default gateway address and its corresponding virtual MAC address remain the same after failover. The switch must learn the virtual MAC address on the new master's port.

> Note: The current VRRP specification (RFC 9568) uses the term Active Router. Cisco IOS XE output commonly uses MASTER; this page uses Master to match the CLI.

## Basic Configuration

Restore the baseline configuration or remove the previous HSRP/VRRP/VRRS configuration as appropriate. Ensure that IPv6 routing and OSPFv3 are operational before configuring VRRP. Remove any incompatible VRRPv2 configuration before enabling VRRPv3 globally.

Configure VRRPv3 for IPv6 on VLAN 10:

| Parameter | R1 | R2 |
|---|---|---|
| Interface | E0/1.10 | E0/1.10 |
| Physical link-local address | `FE80::1` | `FE80::2` |
| Physical global address | `2001:DB8:10::1/64` | `2001:DB8:10::2/64` |
| VRID | 10 | 10 |
| Primary VIP | `FE80::FE` | `FE80::FE` |
| Priority | 110 | 100 |

### R1

```text
R1(config)# ipv6 unicast-routing
R1(config)# fhrp version vrrp v3
R1(config)# interface Ethernet0/1.10
R1(config-subif)# vrrp 10 address-family ipv6
R1(config-if-vrrp)# address FE80::FE primary
R1(config-if-vrrp)# priority 110
```

### R2

```text
R2(config)# ipv6 unicast-routing
R2(config)# fhrp version vrrp v3
R2(config)# interface Ethernet0/1.10
R2(config-subif)# vrrp 10 address-family ipv6
R2(config-if-vrrp)# address FE80::FE primary
```

R2 uses the default priority of 100. R1 should become Master and R2 should become Backup. Neither router owns the VIP as its physical interface address.

Do not configure `FE80::FE` using `ipv6 address` on both router interfaces. It is the shared virtual address, not either router's physical link-local address.

### PC1

Allow PC1 to discover its default router through RAs. If PC1 is an IOL router acting as a host, the relevant configuration is:

```text
PC1(config)# no ipv6 unicast-routing
PC1(config)# interface Ethernet0/0
PC1(config-if)# ipv6 address autoconfig
```

If using Linux, inspect the learned default routes and neighbors using `ip -6 route` and `ip -6 neigh`.

### Verification

```text
R1# show vrrp
R1# show vrrp brief
R1# show vrrp detail
R2# show vrrp detail
PC1# show ipv6 routers
PC1# show ipv6 neighbors
PC1# ping ipv6 2001:DB8:3::3
SW1# show mac address-table vlan 10
```

Check the following:

- R1 is Master; R2 is Backup.
- The address family is IPv6 and the primary VIP is `FE80::FE`.
- The virtual MAC address is `0000.5E00.020A`.
- PC1 has discovered the virtual router and can reach R3's loopback.
- After traffic flows, the switch has learned the virtual MAC address toward R1.

If PC1 still has default router entries for `FE80::1` or `FE80::2`, they may be left over from before VRRP was enabled. Refresh the host's learned router information (for example, restart its LAN interface in the lab). Check fresh RAs with a packet capture if necessary. Verify that PC1 actually uses `FE80::FE`, rather than merely confirming that the ping succeeds.

The virtual router's RA behavior is defined by VRRP; the handling of additional RAs sourced from the physical interfaces should be verified on the specific IOS XE/IOL image. Do not blindly suppress all RAs, as this can interfere with dynamic default router discovery.

### Test Failover

Shut down R1's VLAN 10 subinterface:

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# shutdown
```

Verify that R2 becomes Master and PC1 regains connectivity to `2001:DB8:3::3`. The virtual next hop and MAC address should remain unchanged. Verify that the switch learns the virtual MAC toward R2.

Restore R1's subinterface with `no shutdown`. R1 should regain the Master role because its priority is higher and preemption is enabled by default.

## Secondary Global Virtual Addresses

After configuring the primary link-local VIP, you can add a global VIP in the same VRRP group. For example, configure the following on both routers:

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# vrrp 10 address-family ipv6
R1(config-if-vrrp)# address 2001:DB8:10::FE/64
```

Cisco's IPv6 example omits the optional `secondary` keyword for this address. Check the available syntax on your image with `address ?` and verify the resulting secondary VIP using `show vrrp detail`.

The primary VIP remains `FE80::FE`. The secondary global VIP does not replace it as the RA source or as the normal default router next hop.

As with IPv4 VRRPv3, a nonowner master may forward transit traffic through the virtual router without accepting traffic addressed to the VIP itself (depending on Accept Mode and platform behavior). Test forwarding to R3 rather than relying only on pinging a VIP.

## Dual-Stack VRRPv3

IPv4 and IPv6 VRRPv3 virtual routers are separate, even when they use the same VRID on the same interface. Their states, priorities, timers, and virtual MAC addresses are independent.

For example, add IPv4 VRRPv3 to the existing IPv6 configuration on R1:

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# vrrp 10 address-family ipv4
R1(config-if-vrrp)# address 192.168.10.254 primary
R1(config-if-vrrp)# priority 110
```

On R2:

```text
R2(config)# interface Ethernet0/1.10
R2(config-subif)# vrrp 10 address-family ipv4
R2(config-if-vrrp)# address 192.168.10.254 primary
```

The IPv4 group uses `0000.5E00.010A`; the IPv6 group uses `0000.5E00.020A`. Use `show vrrp brief` to verify both address families. A priority or tracking change to one group does not automatically affect the other.

## Object Tracking

As with IPv4, losing the upstream interface does not necessarily cause VRRP failover if the LAN interface remains up. Use object tracking to detect the loss of upstream connectivity.

For a simple test, track R1's upstream interface:

```text
R1(config)# track 10 interface Ethernet0/0 line-protocol
R1(config)# interface Ethernet0/1.10
R1(config-subif)# vrrp 10 address-family ipv6
R1(config-if-vrrp)# track 10 decrement 30
```

Choose an unused tracking object number if object 10 is already configured for another purpose. When R1's upstream link fails, its priority decreases from 110 to 80. R2, with priority 100 and preemption enabled, should take over.

For more meaningful IPv6 reachability tracking, use an IPv6 route object where supported:

```text
R1(config)# track 11 ipv6 route 2001:DB8:3::3/128 reachability
```

Apply object 11 instead of object 10 to the VRRP group. Do not track both objects unless you intentionally want both decrements to apply.

Verify the tracking state and effective priority using `show track` and `show vrrp detail`. If both address families need coordinated failover, configure the appropriate tracking under both VRRP groups.

## Verification and Troubleshooting

| Symptom | Check |
|---|---|
| IPv6 group remains in INIT | IPv6 enabled on the interface; primary virtual LLA configured; group not shut down |
| Both routers are Master | Matching VRID, address family, virtual addresses, and Layer 2 connectivity; protocol 112 not filtered |
| Unexpected election result | Effective priority, preemption, physical LLA tie-breaker, IP address ownership |
| PC1 uses a physical router as gateway | Learned default router list and fresh RAs; host cache from previous exercises |
| VRRP fails over but traffic does not recover | New master's IPv6 routes, return routing on R3, virtual MAC learning, and host neighbor cache |
| Upstream link failure does not trigger failover | Object tracking, priority decrement, preemption on backup |
| IPv4 fails over but IPv6 does not | Separate address-family group configurations and tracking |

Use a packet capture on the VLAN 10 link to distinguish VRRP advertisements, RAs, and Neighbor Discovery messages. Useful Wireshark display filters are `vrrp`, `icmpv6.type == 134`, and `icmpv6.type == 136`.

## Practice Exercises

### Exercise 1: IPv6 Gateway Redundancy

Starting from the baseline lab configuration:

1. Configure VRRPv3 for IPv6 on VLAN 10 using VRID 10 and VIP `FE80::FE`.
2. Ensure that R1 normally acts as Master without making it the IP address owner.
3. Verify PC1 learns the virtual link-local address as its default router.
4. Configure a 500 ms advertisement interval on both routers.
5. Capture a VRRP advertisement and identify the source and destination IPv6 addresses, Hop Limit, VRID, and virtual MAC address.
6. Shut down R1's VLAN 10 subinterface and verify failover. Restore the interface and verify preemption.

### Exercise 2: Dual-Stack and Upstream Failover

1. Configure IPv4 VRRPv3 on VLAN 10 using VRID 10 and VIP `192.168.10.254`. Keep the IPv6 group operational.
2. Make R1 the Master for both groups and configure PC1's IPv4 default gateway.
3. Configure tracking so that R1 loses only its IPv6 Master role when its upstream interface fails.
4. Shut down R1 E0/0 and verify the distinct IPv4 and IPv6 group states. Explain why IPv4 connectivity can fail while IPv6 connectivity recovers.
5. Modify the IPv4 group so that both groups fail over during the upstream failure.
6. Restore R1's upstream interface and verify both groups return to the intended states after routing recovers.

## References

- [Cisco IOS XE 17.x: VRRPv3 Protocol Support](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhrp-vrrpv3-xe.html)
- [Cisco IOS XE 17.x: VRRPv3 Object Tracking Integration](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhrp-vrrpv3-obj-trk.html)
- [RFC 9568: Virtual Router Redundancy Protocol (VRRP) Version 3 for IPv4 and IPv6](https://www.rfc-editor.org/rfc/rfc9568.html)
