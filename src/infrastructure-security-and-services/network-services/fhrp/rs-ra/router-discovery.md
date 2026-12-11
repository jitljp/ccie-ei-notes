# IPv6 Default Router Discovery and Selection

IPv6 hosts dynamically discover default routers using **Router Solicitation (RS)** and **Router Advertisement (RA)** messages.

Unlike IPv4, IPv6 has a built-in mechanism for discovering multiple default gateways and detecting when they become unreachable.

This allows IPv6 hosts to benefit from first-hop redundancy without requiring HSRP or VRRP.

## Router Solicitation (RS)

A host sends an RS to request RAs from routers on the local link. This allows the host to discover routers without waiting for their periodic unsolicited RAs.

| Field | Value |
|---|---|
| ICMPv6 Type | 133 |
| ICMPv6 Code | 0 |
| Source IPv6 Address | Link-local address or `::` if no address is available |
| Destination IPv6 Address | `FF02::2` (All Routers) |
| IPv6 Hop Limit | 255 |

A host typically sends RS messages when initializing an IPv6-enabled interface.

## Router Advertisement (RA)

Routers send RAs periodically and in response to RS messages.

| Field | Value |
|---|---|
| ICMPv6 Type | 134 |
| ICMPv6 Code | 0 |
| Source IPv6 Address | Router's link-local address |
| Destination IPv6 Address (unsolicited) | `FF02::1` (All Nodes) |
| Destination IPv6 Address (solicited) | Soliciting host's unicast address or `FF02::1` |
| IPv6 Hop Limit | 255 |

The source IPv6 address of an RA identifies the advertising router. Hosts use this link-local address as the default gateway address.

### RA Information

RAs contain various fields and options that provide IPv6 configuration information to hosts.

| Field or Option | Purpose |
|---|---|
| Router Lifetime | Duration for which the router can be used as a default router |
| Router Preference (Prf) | Relative preference of the advertising router |
| Reachable Time | Base duration for considering a neighbor reachable after reachability confirmation |
| Retrans Timer | Interval between retransmitted Neighbor Solicitations |
| Current Hop Limit | Suggested initial Hop Limit for packets sent by hosts |
| Managed (M) Flag | Indicates the availability of managed address configuration via DHCPv6 |
| Other (O) Flag | Indicates the availability of other configuration information via DHCPv6 |
| Prefix Information Option (PIO) | Advertises prefixes and associated flags and lifetimes |
| Source Link-Layer Address Option | Advertises the router's MAC address |
| MTU Option | Advertises the link MTU |

The IPv6 header's Hop Limit of 255 is separate from the Current Hop Limit field inside the RA.

For first-hop redundancy, the most important RA fields are **Router Lifetime**, **Router Preference**, **Reachable Time**, and **Retrans Timer**.

## Default Router List

An IPv6 host maintains a **Default Router List** containing routers discovered through RAs with nonzero Router Lifetime values.

Consider the following topology:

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

Both routers advertise themselves as default routers.

PC1's conceptual Default Router List might contain:

| Router | Preference | Remaining Lifetime |
|---|---|---|
| `FE80::1` | Medium | 1750 seconds |
| `FE80::2` | Medium | 1780 seconds |

Unlike HSRP or VRRP, both routers can simultaneously be available as default gateways.

Each host independently selects a default router for forwarding traffic to off-link destinations.

### Router Lifetime

The Router Lifetime field determines how long a router remains eligible for use as a default router after an RA is received.

Each subsequent RA refreshes the lifetime.

- A nonzero Router Lifetime adds or refreshes the router's entry.
- A Router Lifetime of zero removes the router from the Default Router List, or prevents it from being added.
- If the Router Lifetime expires, the router is removed from the Default Router List.

The Router Lifetime is independent of the lifetimes associated with advertised IPv6 prefixes.

Therefore, a router can advertise prefixes for SLAAC without advertising itself as a default router.

## Default Router Preference (DRP)

RFC 4191 defines three preference levels that routers can advertise in their RAs.

| Preference | Prf Field (Binary) |
|---|---|
| High | `01` |
| Medium (default) | `00` |
| Low | `11` |
| Reserved | `10` |

The preference is encoded in a two-bit field in the RA header.

On Cisco IOS, configure the preference using the following interface configuration command:

```text
R1(config-if)# ipv6 nd router-preference {high | medium | low}
```

For example, configure R1 as the preferred default router and R2 as an alternative:

### R1

```text
interface Ethernet0/1.10
 ipv6 nd router-preference high
```

### R2

```text
interface Ethernet0/1.10
 ipv6 nd router-preference low
```

Assuming both routers are reachable and the host supports DRP, the host should prefer R1 when selecting a default router.

R2 remains available as an alternative.

### Preference vs. Reachability

Reachability takes precedence over preference when selecting among default routers.

Consider the following examples:

| R1 Preference | R1 Reachability | R2 Preference | R2 Reachability | Preferred Router |
|---|---|---|---|---|
| High | Reachable | Low | Reachable | R1 |
| High | Unreachable | Low | Reachable | R2 |
| Low | Reachable | High | Reachable | R2 |
| Medium | Reachable | Medium | Unreachable | R1 |

If multiple routers have equal preference and are reachable, the exact selection depends on the host implementation.

Default router preference is not equivalent to HSRP or VRRP priority:

- There is no election between routers.
- There is no shared virtual gateway.
- There is no active or standby state.
- There is no explicit preemption mechanism.
- Different hosts can select different default routers.

Existing destination cache entries and host-specific behavior can also influence when a host switches to a preferred router.

## Neighbor Unreachability Detection (NUD)

**Neighbor Unreachability Detection (NUD)** is an IPv6 Neighbor Discovery mechanism used to determine whether a neighboring node is reachable.

NUD applies to both neighboring hosts and routers.

Without NUD, a host might continue forwarding traffic to a failed default router until its Router Lifetime expires.

NUD allows the host to detect the failure earlier.

### Reachability Confirmation

A node can obtain confirmation of a neighbor's reachability in two primary ways:

- **Upper-layer feedback:** For example, TCP acknowledgments indicating that transmitted data has successfully reached its destination.
- **Solicited Neighbor Advertisements:** Responses to Neighbor Solicitations sent to verify reachability.

Simply receiving an unsolicited RA does not confirm bidirectional communication with the router.

### Neighbor Cache States

IPv6 maintains a Neighbor Cache containing information about neighboring nodes, including their IPv6 addresses, MAC addresses, and reachability states.

RFC 4861 defines five Neighbor Cache states:

| State | Meaning |
|---|---|
| INCOMPLETE | Address resolution is in progress; the neighbor's MAC address is not yet known |
| REACHABLE | Recent confirmation of reachability exists |
| STALE | The MAC address is known, but there is no recent confirmation of reachability |
| DELAY | Traffic has been sent to a STALE neighbor, and the node is waiting for reachability confirmation before actively probing |
| PROBE | Unicast Neighbor Solicitations are being sent to verify reachability |

A STALE entry does not indicate that the neighbor is unreachable. It indicates that reachability has not been confirmed recently.

Some implementations have additional states. For example, Linux uses the FAILED state to indicate unsuccessful reachability validation.

### NUD State Transitions

A typical sequence is:

```text
             Address resolution
                     |
                     v
                INCOMPLETE
                     |
              Receive solicited NA
                     |
                     v
                 REACHABLE
                     |
              ReachableTime expires
                     |
                     v
                   STALE
                     |
               Send traffic
                     |
                     v
                   DELAY
                     |
          No reachability confirmation
                     |
                     v
                   PROBE
                     |
             Send unicast NS
                /        \
         Receive NA     No response
              |          after retries
              v              |
          REACHABLE          v
                        Neighbor failure
```

Reachability confirmation can also return an entry to the REACHABLE state from other states, such as DELAY.

### NUD Timers

The following are important default values defined by RFC 4861:

| Parameter | Default Value |
|---|---|
| Base Reachable Time | 30 seconds |
| Delay Before First Probe | 5 seconds |
| Retransmission Timer | 1 second |
| Maximum Unicast Solicitations | 3 |

The actual Reachable Time is randomized between 0.5 and 1.5 times the Base Reachable Time.

With the default Base Reachable Time, the resulting value is between 15 and 45 seconds.

NUD is generally traffic-driven. A node does not continuously probe every idle neighbor.

Consequently, these timers do not guarantee a fixed failover time following a router failure.

## Default Router Failover

Assume PC1 initially uses R1 (`FE80::1`) as its default gateway.

R1 subsequently fails:

1. PC1 continues attempting to forward traffic through R1.
2. NUD eventually attempts to confirm R1's reachability.
3. PC1 sends unicast NS messages to R1.
4. R1 fails to respond.
5. PC1 can select R2 (`FE80::2`) as an alternative default router.
6. PC1 forwards subsequent traffic through R2.

PC1 does not necessarily need to send another RS or wait for another RA before switching to R2. R2 is already known from its previous RAs.

PC1 also does not need to wait for R1's Router Lifetime to expire.

The Default Router List and Neighbor Cache serve different purposes. A router can become unreachable before its advertised Router Lifetime expires.

### Upstream Failures

NUD detects failures in communication with the neighboring router itself.

Consider the following failure:

```text
                 R3
               X/  \
               /    \
              R1    R2
               \    /
                SW1
                 |
                PC1
```

R1 loses its connection to R3, but its LAN interface remains operational.

R1 can continue sending RAs and responding to NS messages. Therefore, PC1 might continue using R1 even though R1 no longer has a route to the destination.

Native RS/RA-based redundancy does not inherently detect upstream connectivity failures.

## Verification

### Cisco IOS Routers

Display IPv6 interface information:

```text
R1# show ipv6 interface Ethernet0/1.10
```

Verify the following:

- Link-local address
- RA transmission status
- RA interval
- Router Lifetime
- Default Router Preference
- ND timers

Display the IPv6 Neighbor Cache:

```text
R1# show ipv6 neighbors
```

Display information about neighboring routers and their RAs:

```text
R1# show ipv6 routers
```

The `show ipv6 routers` command is particularly useful on a Cisco IOS device operating as an IPv6 host.

Debug Neighbor Discovery:

```text
R1# debug ipv6 nd
```

Disable debugging after collecting the necessary information:

```text
R1# undebug all
```

### Cisco IOS Host Configuration

A Cisco IOS router can be used to simulate an IPv6 host.

Disable IPv6 routing and enable SLAAC on its LAN interface:

```text
no ipv6 unicast-routing
!
interface Ethernet0/0
 ipv6 address autoconfig
 no shutdown
```

Verify the learned IPv6 addresses, routers, and neighbors:

```text
PC1# show ipv6 interface Ethernet0/0
PC1# show ipv6 routers
PC1# show ipv6 neighbors
```

### Linux Hosts

Display IPv6 default routes:

```bash
ip -6 route show default
```

Display the IPv6 Neighbor Cache:

```bash
ip -6 neigh
```

Determine the next hop selected for a specific destination:

```bash
ip -6 route get 2001:db8:3::3
```

Test remote connectivity:

```bash
ping -6 2001:db8:3::3
```

Monitor changes to the Neighbor Cache in real time:

```bash
ip -6 monitor neigh
```

## Practice Exercise

Use VLAN 10 of the shared lab topology from [4.5.a First-Hop Redundancy Protocols](../overview.md).

Remove any IPv6 HSRP or VRRP configuration before beginning.

Perform the following tasks:

1. Configure R1 to advertise a high default router preference.
2. Configure R2 to advertise a low default router preference.
3. Verify that PC1 discovers both routers.
4. Verify that PC1 selects R1 when forwarding traffic to `2001:DB8:3::3`.
5. Start a continuous ping from PC1 to `2001:DB8:3::3`.
6. Shut down SW1's interface connected to R1 to simulate a failure without giving R1 an opportunity to advertise a Router Lifetime of zero.
7. Observe the changes to PC1's Neighbor Cache and selected next hop.
8. Verify that PC1 eventually uses R2.
9. Restore the connection to R1 and observe whether and when PC1 returns to using R1.
10. Shut down R1's upstream interface instead of its LAN connection. Observe whether PC1 detects the failure and switches routers.

The objective is to distinguish between default router discovery, router preference, NUD-based failure detection, and upstream reachability.

## Key Points

- RS messages request RAs.
- RAs originate from the router's link-local address.
- IPv6 hosts can dynamically discover multiple default routers.
- The Router Lifetime determines default router eligibility.
- A Router Lifetime of zero does not invalidate advertised prefixes.
- Default router preferences are High, Medium, and Low.
- A reachable router is preferred over an unreachable router, regardless of preference.
- NUD can detect router failures before the Router Lifetime expires.
- STALE does not mean unreachable.
- NUD does not inherently detect upstream connectivity failures.
- Native IPv6 redundancy does not require a virtual IP address, virtual MAC address, or router election.

## References

- [Cisco IOS XE: IPv6 Default Router Preference](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/ip-addressing/ip-addressing/m_ip6-def-router-pref.html)
- [Cisco IOS IPv6 Command Reference: ipv6 nd Commands](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/command/ipv6-cr-book/ipv6-i3.html)
- [Cisco IOS IPv6 Command Reference: show ipv6 routers](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/command/ipv6-cr-book/ipv6-s5.html)
- [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861.html)
- [RFC 4191: Default Router Preferences and More-Specific Routes](https://www.rfc-editor.org/rfc/rfc4191.html)