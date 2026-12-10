# 4.5.a (i) HSRP, VRRP

**Hot Standby Router Protocol (HSRP)** and **Virtual Router Redundancy Protocol (VRRP)** allow multiple routers on a LAN to provide a shared virtual default gateway.

Both protocols elect one router to forward traffic addressed to the virtual gateway. If that router fails, another router takes over forwarding responsibility while hosts continue using the same virtual gateway address.

HSRP is a Cisco-developed protocol, whereas VRRP is an IETF standard. Their general purpose is the same, but their election rules, timers, protocol messages, and configuration syntax differ.

For an introduction to first-hop redundancy and the shared lab topology, see [4.5.a First-Hop Redundancy Protocols](../overview.md).

## HSRP and VRRP Comparison

| Feature | HSRP | VRRP |
|---|---|---|
| Forwarding router | Active | Master (Active in RFC 9568) |
| Backup role | Standby | Backup |
| IPv4 versions | HSRPv1, HSRPv2 | VRRPv2, VRRPv3 |
| IPv6 version | HSRPv2 | VRRPv3 |
| Transport | UDP | Directly over IP (protocol 112) |
| Default priority | 100 | 100 (255 for the IP address owner) |
| Default preemption | Disabled | Enabled |
| Default IPv4 message interval | 3-second hello interval | 1-second advertisement interval |
| Group number range | 0-255 (v1), 0-4095 (v2) | 1-255 |
| Object tracking | Supported | Supported |
| IOS configuration command | `standby` | `vrrp` |

In HSRP, an active router and a standby router are selected. Additional routers can participate without holding either role. In VRRP, one router is elected as the master and the remaining participating routers act as backups.

Another important difference is that VRRP allows a router's actual interface IP address to be used as a virtual IP address. Such a router is the **IP address owner** and has priority 255. The address owner takes precedence over other routers even if preemption is disabled.

For exam tasks, distinguish **failover** (replacing an unavailable forwarding router) from **preemption** (replacing a still-operational forwarding router with a preferred router). Disabling preemption does not disable failover.

## Control Plane and Data Plane

The routers exchange protocol messages to determine which router should control the virtual gateway.

Hosts do not participate in these exchanges. For IPv4, a host uses ARP to resolve the virtual IP address to a virtual MAC address. Traffic destined for remote networks is then sent to that MAC address.

During failover, the new forwarding router assumes responsibility for the virtual gateway. The LAN switch must learn that the virtual MAC address is now reachable through a different port. The host does not need to change its configured default gateway.

**The virtual gateway protects the first hop, not the entire forwarding path.** If a router remains active but loses upstream connectivity, object tracking can be used to trigger a change in gateway responsibility. Routing and FHRP state must therefore be verified independently.

## Shared Lab Topology

Use the IOL topology and base configurations from [4.5.a First-Hop Redundancy Protocols](../overview.md).

The initial exercises use VLAN 10:

```text
                 Toward R3
                 /       \
                R1       R2
             E0/1.10   E0/1.10
          192.168.10.1 192.168.10.2
                 \       /
                    SW1
                     |
                    PC1
              192.168.10.100

       Virtual gateway: 192.168.10.254
       FHRP group: 10
```

| Parameter | VLAN 10 | VLAN 20 |
|---|---|---|
| Router subinterface | E0/1.10 | E0/1.20 |
| R1 IPv4 address | `192.168.10.1` | `192.168.20.1` |
| R2 IPv4 address | `192.168.10.2` | `192.168.20.2` |
| Virtual IPv4 address | `192.168.10.254` | `192.168.20.254` |
| FHRP group | 10 | 20 |
| Planned virtual IPv6 link-local address | `FE80::FE` | `FE80::FE` |

Configure the IPv4 FHRP on R1 and R2 before changing PC1's default gateway to the virtual IP address:

```text
PC1(config)# ip default-gateway 192.168.10.254
```

PC1 and PC2 are IOL devices with IP routing disabled, so they behave as end hosts for these exercises.

Use R3's loopback addresses (`3.3.3.3` and `2001:DB8:3::3`) to verify remote connectivity. A successful ping to the virtual gateway alone does not demonstrate that the forwarding router has a working upstream path.

## Verification and Troubleshooting

The primary verification commands are:

```text
R1# show standby brief
R1# show standby
R1# show vrrp brief
R1# show vrrp
R1# show track
```

On PC1, use the following commands to inspect gateway information and test IPv4 and IPv6 reachability:

```text
PC1# show ip route
PC1# show arp
PC1# show ipv6 routers
PC1# show ipv6 neighbors
PC1# ping 3.3.3.3
PC1# ping ipv6 2001:DB8:3::3
```

When testing a configuration, verify that the intended router holds the forwarding role, trigger a failure, confirm the backup takes over, and then restore the failed router to observe whether preemption occurs.

Test both a LAN interface failure and an upstream interface failure. Without tracking, an upstream failure alone may not trigger FHRP failover.

For IPv6, verify that the host actually selects the virtual link-local gateway rather than a physical router's link-local address learned through a separate RA.

## Topics Covered in This Section

| Page | Focus |
|---|---|
| [HSRP Operation and Configuration](hsrp.md) | HSRPv1/v2, states, elections, virtual MAC addresses, timers, authentication, and preemption |
| [VRRP Operation and Configuration](vrrp.md) | VRRPv2/v3 for IPv4, IP address ownership, elections, timers, and preemption |
| [Object Tracking and Conditional Failover](tracking.md) | Interface, route, and IP SLA tracking; priority decrement and failover |
| [Load Sharing Using Multiple FHRP Groups](load-sharing.md) | Distributing gateway roles across VLANs or groups |
| [HSRP for IPv6](hsrp-ipv6.md) | Virtual IPv6 link-local addresses, Router Advertisements, and failover |
| [VRRP for IPv6](vrrp-ipv6.md) | VRRPv3 IPv6 address-family configuration, verification, and failover |

Native IPv6 default router redundancy without a virtual gateway is covered separately in [4.5.a (ii) Redundancy Using IPv6 RS/RA](../rs-ra/overview.md).

The goal is to be able to configure, verify, and troubleshoot first-hop redundancy according to specific lab requirements, including controlling elections, failover conditions, and recovery behavior.

## References

- [Cisco IOS XE 17.x: Configuring HSRP](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-hsrp-0.html)
- [Cisco IOS XE 17.x: HSRP Version 2](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-hsrp-v2.html)
- [Cisco IOS XE 17.x: Configuring VRRP](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-vrrp-0.html)
- [Cisco IOS XE 17.x: VRRPv3 Protocol Support](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhrp-vrrpv3-xe.html)
- [RFC 9568: Virtual Router Redundancy Protocol (VRRP) Version 3 for IPv4 and IPv6](https://www.rfc-editor.org/rfc/rfc9568.html)
