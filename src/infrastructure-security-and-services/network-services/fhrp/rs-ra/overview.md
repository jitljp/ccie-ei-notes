# 4.5.a (ii) Redundancy Using IPv6 RS/RA

IPv6 provides native default gateway redundancy through the **Neighbor Discovery Protocol (NDP)**, without requiring an FHRP such as HSRP or VRRP.

IPv6 hosts can dynamically discover multiple default routers using two ICMPv6 message types:

- **Router Solicitation (RS):** ICMPv6 type 133.
- **Router Advertisement (RA):** ICMPv6 type 134.

Each router advertises its own link-local address as a potential default gateway. If one router becomes unavailable, hosts can select another router.

Unlike HSRP and VRRP, this mechanism does not require a virtual IP address, virtual MAC address, or election between routers.

## Native IPv6 Gateway Redundancy

Consider two routers connected to the same LAN:

```text
              Remote networks
                /         \
               R1         R2
            FE80::1     FE80::2
                \         /
                   SW1
                    |
                   PC1
```

Both R1 and R2 send RAs to advertise themselves as default routers.

PC1 maintains a **Default Router List** containing both routers. It can select R1 for forwarding traffic to remote networks and switch to R2 if R1 becomes unreachable.

Each host makes its own default router selection independently. There is no network-wide active or standby router role.

## Default Router Selection and Failover

Three important mechanisms influence default router selection and failover:

| Mechanism | Purpose |
|---|---|
| Default Router Preference (DRP) | Influences which default router a host selects |
| Router Lifetime | Determines how long a router remains eligible as a default router after an RA is received |
| Neighbor Unreachability Detection (NUD) | Allows a host to detect that a neighboring router is no longer reachable |

Routers can advertise one of three preference levels:

- High
- Medium (default)
- Low

A host supporting default router preferences generally prefers a reachable router with a higher preference over one with a lower preference.

Failover does not necessarily require the router lifetime to expire. NUD can detect an unreachable router before its lifetime expires.

However, NUD verifies reachability to the neighboring router itself, not to destinations beyond that router.

## Comparison with HSRP and VRRP

| Feature | HSRP/VRRP for IPv6 | Native RS/RA Redundancy |
|---|---|---|
| Shared virtual IP address | Yes | No |
| Shared virtual MAC address | Yes | No |
| Router election | Yes | No |
| Gateway selection | Participating routers | Individual hosts |
| Gateway preference | FHRP priority | RA router preference |
| Failure detection | FHRP protocol mechanisms | NUD and router lifetime expiration |
| Built-in object tracking integration | Yes | No |
| Host changes next-hop address during failover | No | Yes |

Native IPv6 redundancy is simpler to configure, but failover behavior depends more heavily on the host's implementation of Neighbor Discovery.

HSRP and VRRP provide greater control over gateway failover, particularly when object tracking is required.

## IOS Configuration Overview

The primary IOS commands relevant to RS/RA-based redundancy are:

| Interface Configuration Command | Purpose |
|---|---|
| `ipv6 nd router-preference {high \| medium \| low}` | Configure the advertised default router preference |
| `ipv6 nd ra interval` | Configure the interval between unsolicited RAs |
| `ipv6 nd ra lifetime` | Configure the advertised default router lifetime |
| `ipv6 nd ra suppress` | Suppress unsolicited RAs |
| `ipv6 nd ra suppress all` | Suppress both unsolicited and solicited RAs |
| `ipv6 nd reachable-time` | Configure the advertised NUD reachable time |
| `ipv6 nd ns-interval` | Configure the NS retransmission interval advertised to hosts and used locally |

An important distinction is that configuring a router lifetime of zero does not suppress RAs.

```text
R1(config-if)# ipv6 nd ra lifetime 0
```

The router can continue advertising prefixes and other IPv6 configuration information, but hosts receiving the RA must not use it as a default router based on that advertisement.

Detailed configuration examples and timer behavior are covered in the subsequent pages.

## Shared Lab Topology

Use the topology and base configurations from [4.5.a First-Hop Redundancy Protocols](../overview.md).

Begin with VLAN 10:

| Parameter | R1 | R2 |
|---|---|---|
| Interface | E0/1.10 | E0/1.10 |
| Global unicast address | `2001:DB8:10::1/64` | `2001:DB8:10::2/64` |
| Link-local address | `FE80::1` | `FE80::2` |
| Initial router preference | Medium | Medium |

Before beginning the exercises:

1. Remove any IPv6 HSRP or VRRP configuration from R1 and R2.
2. Ensure IPv6 unicast routing is enabled.
3. Restore normal RA transmission on both routers.
4. Verify that PC1 dynamically learns both routers.
5. Verify connectivity from PC1 to R3's loopback (`2001:DB8:3::3`).

Use a Linux host to observe default router selection, neighbor states, and failover behavior.

## Verification

On R1 and R2:

```text
R1# show ipv6 interface Ethernet0/1.10
R1# show ipv6 neighbors
R1# debug ipv6 nd
```

On a Cisco IOS device operating as an IPv6 host:

```text
PC1# show ipv6 routers
PC1# show ipv6 neighbors
```

On a Linux host:

```bash
ip -6 route
ip -6 neigh
ip -6 route get 2001:db8:3::3
ping -6 2001:db8:3::3
```

Verify both the default router information learned by the host and the next hop actually selected for forwarding traffic.

## Topics Covered in This Section

| Page | Focus |
|---|---|
| [IPv6 Default Router Discovery and Selection](router-discovery.md) | RS/RA operation, Default Router List, router preferences, and NUD |
| [Router Advertisement Tuning and Failover](failover.md) | RA configuration, timer tuning, failover, and troubleshooting |

## CCIE EI Learning Objectives

By the end of this section, you should be able to:

- Configure IPv6 default gateway redundancy without HSRP or VRRP.
- Control default router selection using RA preferences.
- Configure RA intervals and router lifetimes.
- Prevent a router from being used as a default router without suppressing its RAs.
- Distinguish between suppressing unsolicited RAs and suppressing all RAs.
- Explain how NUD contributes to default router failover.
- Verify and troubleshoot default router selection from both the router and host perspectives.
- Explain the limitations of RS/RA-based redundancy when upstream connectivity fails.

## References

- [Cisco IOS XE 17.x: IPv6 Default Router Preference](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_ip6-def-router-pref.html)
- [Cisco IOS IPv6 Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/command/ipv6-cr-book/ipv6-i3.html)
- [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861)
- [RFC 4191: Default Router Preferences and More-Specific Routes](https://www.rfc-editor.org/rfc/rfc4191)