# VRF-to-Global NAT and PAT

**VRF-to-global NAT** translates traffic between a NAT inside interface in a named VRF and a NAT outside interface in the global routing table (GRT).

A common application is providing Internet access to hosts in multiple VRFs through a shared Internet connection. The inside networks remain in separate routing tables, while their translated addresses are reachable through the global routing table.

The `vrf` keyword in an inside source NAT rule identifies the inside VRF:

```text
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE
```

- Inside local address (`10.1.1.5`): VRF BLUE.
- Inside global address (`7.7.7.50`): GRT.

Do **not** configure `match-in-vrf` for VRF-to-global NAT. That keyword is used for [Intra-VRF NAT](match-in-vrf.md).

VRF-to-global inside source NAT supports static NAT, static PAT, dynamic NAT, and both pool-based and interface-based dynamic PAT. VRF-aware outside source NAT commands are also covered later in this page.

---
## Lab Topology

We will use the topology introduced in the [VRF-Aware NAT Overview](overview.md).

```text
       VRF BLUE                 Local_Router             GLOBAL ROUTING TABLE
       LH5-BLUE               +---------------+
       10.1.1.5/24 ---------- E0/0            |
       GW: 10.1.1.1           | 10.1.1.1/24   |
                              | NAT inside    |
                              |               |             ISP1
                              |          E0/1 |------------ E0/1
                              |       7.7.7.2 |            7.7.7.1
                              |   NAT outside |                |
       VRF RED                |               |       E0/0: 3.3.3.1/24
       LH5-RED                |               |                |
       10.1.1.5/24 ---------- E0/2            |         Remote_Host_7
       GW: 10.1.1.1           | 10.1.1.1/24   |          3.3.3.7/24
                              | NAT inside    |
                              +---------------+
```

| Device / interface | IPv4 address | Routing domain / role |
|---|---|---|
| LH5-BLUE | `10.1.1.5/24` | Gateway `10.1.1.1` |
| LH5-RED | `10.1.1.5/24` | Gateway `10.1.1.1` |
| Local_Router E0/0 | `10.1.1.1/24` | BLUE, NAT inside |
| Local_Router E0/2 | `10.1.1.1/24` | RED, NAT inside |
| Local_Router E0/1 | `7.7.7.2/24` | GRT, NAT outside |
| ISP1 E0/1 | `7.7.7.1/24` | Toward Local_Router |
| ISP1 E0/0 | `3.3.3.1/24` | Toward RH7 |
| RH7 | `3.3.3.7/24` | Gateway `3.3.3.1` |

The BLUE and RED LANs are separate Layer 2 networks. Each host uses the same address and default gateway, but Local_Router can distinguish the networks by VRF.

The NAT exercises are alternatives. Keep the interface and routing configuration throughout, but remove the NAT rules from one exercise before starting another.

---
## Base Configuration

### VRFs and Interface Roles

On Local_Router:

```text
vrf definition BLUE
 address-family ipv4
 exit-address-family
!
vrf definition RED
 address-family ipv4
 exit-address-family
!
interface Ethernet0/0
 vrf forwarding BLUE
 ip address 10.1.1.1 255.255.255.0
 ip nat inside
 no shutdown
!
interface Ethernet0/2
 vrf forwarding RED
 ip address 10.1.1.1 255.255.255.0
 ip nat inside
 no shutdown
!
interface Ethernet0/1
 ip address 7.7.7.2 255.255.255.0
 ip nat outside
 no shutdown
```

The outside interface must remain in the GRT for these exercises. Configure `vrf forwarding` before configuring the IPv4 address on each inside interface because assigning an interface to a VRF removes its existing IPv4 address.

```text
Local_Router# show vrf
Local_Router# show ip interface brief
Local_Router# show ip nat statistics
```

Check the VRF membership and NAT roles separately. Assigning an interface to a VRF does not automatically configure it as a NAT inside interface.

### Routing Toward the Global Network

On Local_Router:

```text
Local_Router(config)# ip route 0.0.0.0 0.0.0.0 7.7.7.1
Local_Router(config)# ip route vrf BLUE 0.0.0.0 0.0.0.0 7.7.7.1 global
Local_Router(config)# ip route vrf RED 0.0.0.0 0.0.0.0 7.7.7.1 global
```

The first command provides a default route in the GRT. The other two provide default routes in BLUE and RED respectively.

The `global` keyword in a VRF static route specifies that the next hop is resolved using the GRT. It does **not** install the route itself in the GRT.

Without the `global` keyword, the next-hop address would be resolved in the specified VRF. In this topology, neither BLUE nor RED has a route to `7.7.7.1` within its own routing domain.

```text
Local_Router# show ip route vrf BLUE
Local_Router# show ip route vrf RED
Local_Router# show ip route 7.7.7.1
Local_Router# show ip cef vrf BLUE 3.3.3.7 detail
Local_Router# show ip cef vrf RED 3.3.3.7 detail
```

Both VRF default routes should resolve through E0/1 via `7.7.7.1`. The next hop is directly connected in the GRT, so the GRT default route is not required for that recursive resolution. It is retained here to provide ordinary global Internet-bound routing.

**Configuring a VRF-aware NAT rule does not automatically install the VRF default route.** The router must be able to select an outside forwarding path before inside source NAT can be performed.

A default route is not mandatory. For example, to provide BLUE with access only to the remote subnet through this routing configuration, replace its default route with a specific route:

```text
Local_Router(config)# no ip route vrf BLUE 0.0.0.0 0.0.0.0 7.7.7.1 global
Local_Router(config)# ip route vrf BLUE 3.3.3.0 255.255.255.0 7.7.7.1 global
```

Restore the original default route if you test this alternative. Routing is not a substitute for an explicit security policy.

### ISP1 and Return Reachability

Configure ISP1:

```text
interface Ethernet0/1
 ip address 7.7.7.1 255.255.255.0
 no shutdown
!
interface Ethernet0/0
 ip address 3.3.3.1 255.255.255.0
 no shutdown
```

Configure the end hosts with the addresses and gateways in the topology table.

Configure explicit host routes on ISP1 for the inside global addresses used by the static and pool-based exercises:

```text
ISP1(config)# ip route 7.7.7.50 255.255.255.255 7.7.7.2
ISP1(config)# ip route 7.7.7.51 255.255.255.255 7.7.7.2
ISP1(config)# ip route 7.7.7.60 255.255.255.255 7.7.7.2
ISP1(config)# ip route 7.7.7.61 255.255.255.255 7.7.7.2
```

These routes cause ISP1 to resolve the actual next hop (`7.7.7.2`) through ARP instead of resolving each translated address individually. This avoids dependence on NAT alias behavior in the lab.

---
## Static Inside Source NAT

The configuration syntax is:

```text
ip nat inside source static <inside-local> <inside-global> vrf <vrf-name>
```

Configure a one-to-one mapping for each host:

```text
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.60 vrf RED
```

| VRF | Inside local | Inside global |
|---|---|---|
| BLUE | `10.1.1.5` | `7.7.7.50` |
| RED | `10.1.1.5` | `7.7.7.60` |

The inside local addresses overlap, but the VRF name distinguishes the two mappings. Each mapping uses a different inside global address because both must be distinguishable in the same outside routing domain.

### Translation Table

Static bindings are present before any traffic is sent. Display the entries associated with each VRF:

```text
Local_Router# show ip nat translations vrf BLUE
Pro  Inside global      Inside local       Outside local      Outside global
---  7.7.7.50           10.1.1.5           ---                ---
```

```text
Local_Router# show ip nat translations vrf RED
Pro  Inside global      Inside local       Outside local      Outside global
---  7.7.7.60           10.1.1.5           ---                ---
```

The output is illustrative. Use `show ip nat translations verbose` to inspect additional translation information.

### Inside-to-Outside Packet Flow

Initiate a ping from each host to RH7:

```text
LH5-BLUE# ping 3.3.3.7
LH5-RED# ping 3.3.3.7
```

For LH5-BLUE's Echo Request:

1. Local_Router receives the packet on E0/0 in BLUE. The source is `10.1.1.5` and the destination is `3.3.3.7`.
2. The routing lookup in BLUE selects its default route, whose next hop is resolved through the GRT.
3. The BLUE static NAT rule translates the source to `7.7.7.50`.
4. Local_Router forwards the packet out E0/1 toward ISP1.

LH5-RED follows the same process, but the RED NAT rule translates its source to `7.7.7.60`.

A packet capture on E0/1 should show both hosts' translated source addresses. If both hosts are sending matching traffic but only one receives replies, compare the VRF-specific routes and translation tables rather than relying on the original source address alone.

### Outside-to-Inside Packet Flow

RH7 sends its Echo Reply to `7.7.7.50`. ISP1 forwards the reply to Local_Router.

1. Local_Router receives the packet on E0/1 in the GRT.
2. The NAT lookup matches the inside global address `7.7.7.50` to the BLUE static mapping.
3. NAT translates the destination to `10.1.1.5` and identifies BLUE as the inside routing context.
4. The routing lookup in BLUE selects the connected network on E0/0, and the packet is delivered to LH5-BLUE.

```text
                       Local_Router
LH5-BLUE                    NAT                         RH7
10.1.1.5 (BLUE)              |                       3.3.3.7 (GRT)
   | Src 10.1.1.5            | Src 7.7.7.50              |
   | Dst 3.3.3.7             | Dst 3.3.3.7               |
   +------------------------>+-------------------------->|
   |                         |                           |
   | Src 3.3.3.7             | Src 3.3.3.7               |
   | Dst 10.1.1.5            | Dst 7.7.7.50              |
   |<------------------------+<--------------------------+
```

The RED mapping directs replies addressed to `7.7.7.60` to E0/2 instead.

**The GRT does not need a route to the inside local network.** NAT performs the reverse translation and determines the appropriate VRF before the inside routing lookup.

For more information on NAT processing order, see [NAT Packet Processing and Order of Operations](../order-of-operations.md).

### Outside-Initiated Connections

Static inside source NAT is bidirectional. RH7 can initiate traffic to either host without first receiving traffic from that host:

```text
RH7# ping 7.7.7.50
RH7# ping 7.7.7.60
```

Both pings should succeed, assuming the host accepts ICMP and there is no separate filtering policy. This is not an example of outside source NAT: the same static inside source rule translates the destination on inbound packets.

If outbound traffic succeeds but an outside-initiated test fails, check the upstream route or ARP entry, the static mapping, and the inside host's security policy. An outside-initiated connection does not require a previously created dynamic translation when a suitable static binding exists.

---
## Static PAT (Port Forwarding)

Static PAT allows an outside host to reach a specific TCP or UDP service within an inside VRF.

Remove the static address mappings from the previous exercise. For this example, assume both inside hosts accept TCP connections on port 23. Configure:

```text
Local_Router(config)# ip nat inside source static tcp 10.1.1.5 23 7.7.7.50 2222 vrf BLUE extendable
Local_Router(config)# ip nat inside source static tcp 10.1.1.5 23 7.7.7.50 3333 vrf RED extendable
```

| Outside TCP endpoint | Inside TCP endpoint | Destination VRF |
|---|---|---|
| `7.7.7.50:2222` | `10.1.1.5:23` | BLUE |
| `7.7.7.50:3333` | `10.1.1.5:23` | RED |

The two static PAT rules share the same inside global address, but their global TCP ports differ. The `extendable` keyword permits extended static mappings; the VRF and port information distinguish the mappings in this example.

Test from RH7 (with a Telnet listener configured on each inside host for this isolated lab):

```text
RH7# telnet 7.7.7.50 2222
RH7# telnet 7.7.7.50 3333
```

The first connection should reach LH5-BLUE, and the second should reach LH5-RED. Use different hostnames or login banners to identify the destination.

```text
Local_Router# show ip nat translations vrf BLUE
Local_Router# show ip nat translations vrf RED
```

A ping to `7.7.7.50` is **not** a valid test of these static TCP mappings because an ICMP Echo Request does not match either TCP port-forwarding rule.

See [Static PAT and Port Forwarding](../static/pat.md) for additional details on protocol-specific translations.

---
## Dynamic Inside Source NAT

Remove the static PAT rules before proceeding. Dynamic NAT allocates inside global addresses from a pool when matching inside traffic is sent.

Configure separate pools for BLUE and RED:

```text
Local_Router(config)# ip access-list standard NAT_INSIDE
Local_Router(config-std-nacl)# permit 10.1.1.0 0.0.0.255
Local_Router(config-std-nacl)# exit
!
Local_Router(config)# ip nat pool BLUE-POOL 7.7.7.50 7.7.7.51 prefix-length 24
Local_Router(config)# ip nat pool RED-POOL 7.7.7.60 7.7.7.61 prefix-length 24
Local_Router(config)# ip nat inside source list NAT_INSIDE pool BLUE-POOL vrf BLUE
Local_Router(config)# ip nat inside source list NAT_INSIDE pool RED-POOL vrf RED
```

The same ACL can be referenced in both NAT rules because both inside networks use `10.1.1.0/24`. The `vrf` keyword distinguishes the rules by inside routing domain; the ACL does not distinguish VRFs.

There is no need to apply `NAT_INSIDE` to an interface using `ip access-group`.

Initiate traffic from both inside hosts:

```text
LH5-BLUE# ping 3.3.3.7
LH5-RED# ping 3.3.3.7
```

```text
Local_Router# show ip nat translations vrf BLUE
Local_Router# show ip nat translations vrf RED
Local_Router# show ip nat statistics
```

Each host should receive an address from its own pool. For example, BLUE might use `7.7.7.50` and RED might use `7.7.7.60`. Check the actual bindings rather than assuming a particular allocation order.

Because `overload` is not configured, each active ordinary one-to-one binding occupies an entire pool address. Add additional inside hosts to test pool exhaustion; with these pools, each VRF can have at most two simultaneous address bindings from its assigned pool.

If no translation is created, check whether the VRF has a route toward the outside interface and whether the NAT rule specifies the correct VRF and ACL. If a translation is created but traffic fails, investigate return reachability to the allocated address. Pool statistics can distinguish allocation failures from routing problems.

See [Dynamic Inside Source NAT and Address Pools](../dynamic/inside-source.md) for address binding and aging behavior.

---
## Dynamic Pool-Based PAT

Adding `overload` allows hosts in a VRF to share pool addresses using protocol-specific identifiers.

Stop test traffic, clear dynamic translations, and replace the preceding rules:

```text
Local_Router# clear ip nat translation *
Local_Router# configure terminal
Local_Router(config)# no ip nat inside source list NAT_INSIDE pool BLUE-POOL vrf BLUE
Local_Router(config)# no ip nat inside source list NAT_INSIDE pool RED-POOL vrf RED
Local_Router(config)# ip nat inside source list NAT_INSIDE pool BLUE-POOL vrf BLUE overload
Local_Router(config)# ip nat inside source list NAT_INSIDE pool RED-POOL vrf RED overload
```

The ACLs, pools, interfaces, and routes are unchanged. Each VRF still uses its assigned range of inside global addresses, but the addition of PAT allows multiple inside hosts to share a single address from that range.

Initiate traffic from the inside hosts and inspect the translations:

```text
Local_Router# show ip nat translations vrf BLUE
Local_Router# show ip nat translations vrf RED
```

Add another host (for example, `10.1.1.6/24`) to the BLUE LAN and initiate traffic to RH7. Compare the ICMP identifiers or TCP/UDP ports of the translated flows. Multiple hosts can use the same inside global IP address, and NAT can remap identifiers when required to avoid a collision.

Do not assume that the second host must receive the next address in the pool merely because it has a different inside local address.

---
## Dynamic Interface PAT

With interface PAT, the inside global address is the address of the specified interface instead of an address allocated from a pool.

In this exercise, both VRFs will share Local_Router's E0/1 address (`7.7.7.2`).

Stop test traffic and replace the pool-based PAT rules:

```text
Local_Router# clear ip nat translation *
Local_Router# configure terminal
Local_Router(config)# no ip nat inside source list NAT_INSIDE pool BLUE-POOL vrf BLUE overload
Local_Router(config)# no ip nat inside source list NAT_INSIDE pool RED-POOL vrf RED overload
!
Local_Router(config)# ip nat inside source list NAT_INSIDE interface Ethernet0/1 vrf BLUE overload
Local_Router(config)# ip nat inside source list NAT_INSIDE interface Ethernet0/1 vrf RED overload
```

No pool is needed for interface PAT. The same ACL and outside interface can be referenced by both rules.

The host routes configured earlier on ISP1 are unnecessary for this exercise because `7.7.7.2` is already a directly connected interface address. Leave them in place if you intend to repeat the other exercises.

### Concurrent Connections

Generate traffic from both hosts to RH7. To keep TCP translations active, you can establish simultaneous Telnet connections to RH7 if it has a lab Telnet listener configured.

```text
LH5-BLUE# telnet 3.3.3.7
LH5-RED# telnet 3.3.3.7
```

Both hosts appear to RH7 as `7.7.7.2`. For example, if both initiate connections using source TCP port 49152 to destination port 23, the translations might be:

| Inside VRF | Inside local | Inside global | Outside endpoint |
|---|---|---|---|
| BLUE | `10.1.1.5:49152` | `7.7.7.2:49152` | `3.3.3.7:23` |
| RED | `10.1.1.5:49152` | `7.7.7.2:49153` | `3.3.3.7:23` |

The port numbers are illustrative. NAT must ensure that the translated sessions are distinguishable in the common outside routing domain. The inside VRF identifies the original host, and the translated protocol and port information allows reverse traffic to be associated with the correct session.

```text
Local_Router# show ip nat translations vrf BLUE
Local_Router# show ip nat translations vrf RED
Local_Router# show ip nat translations verbose
```

The original local addresses can be identical across VRFs, but the outside network must be able to distinguish the two connections. This behavior is explored in more detail in [Overlapping Addresses Across VRFs](overlapping-addresses.md).

Unlike an ordinary static mapping, dynamic interface PAT does not create a permanent outside-facing address or port mapping for each inside host. To publish a particular service, configure an appropriate static PAT rule and avoid conflicting with other mappings or router services.

**Interface overload is supported for VRF-to-global NAT.** In contrast, the `match-in-vrf` feature does not support interface overload; intra-VRF PAT uses a pool instead.

---
## VRF-Aware Outside Source NAT and PAT

Outside source NAT translates the address of an **outside host** rather than that of an inside host. The `vrf` keyword associates the outside source mapping with a named VRF.

For a VRF-to-global design, the intended address association is:

- **Outside global:** the actual outside host address in the GRT.
- **Outside local:** the address by which the inside VRF knows the outside host.

Unlike inside source NAT, the static outside source command specifies the global address first and the local address second.

Cisco documents VRF-aware static outside source NAT, static outside source PAT, and dynamic outside source NAT. Support for a particular combination of interface routing domains and translation types depends on the platform and release. The following examples are lab exercises to validate on the target IOS XE image, not captured forwarding results.

### Static Outside Source NAT

The configuration syntax is:

```text
ip nat outside source static <outside-global> <outside-local> vrf <vrf-name>
```

The objective is for LH5-BLUE to communicate with RH7 (`3.3.3.7`) using the address `172.16.1.7` instead.

Stop traffic, clear dynamic translations, and remove the dynamic interface PAT rules from the previous exercise. Configure the following rules:

```text
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE
Local_Router(config)# ip nat outside source static 3.3.3.7 172.16.1.7 vrf BLUE
Local_Router(config)# ip route vrf BLUE 172.16.1.7 255.255.255.255 7.7.7.1 global
```

| NAT address | Value | Routing domain |
|---|---|---|
| Inside local | `10.1.1.5` | BLUE |
| Inside global | `7.7.7.50` | GRT |
| Outside local | `172.16.1.7` | BLUE |
| Outside global | `3.3.3.7` | GRT |

The inside source rule provides a return mapping from the GRT to LH5-BLUE. Outside source NAT does not, by itself, translate the inside host's address or provide a unique destination mapping for two inside hosts with overlapping addresses.

Using both rules to translate the same packet is an example of [Twice NAT](../policy-based/twice-nat.md). The intended packet addresses are:

| Direction | Source and destination on BLUE LAN | Source and destination on outside link |
|---|---|---|
| Inside to outside | `10.1.1.5` → `172.16.1.7` | `7.7.7.50` → `3.3.3.7` |
| Outside to inside | `172.16.1.7` → `10.1.1.5` | `3.3.3.7` → `7.7.7.50` |

Test the mappings from both directions:

```text
LH5-BLUE# ping 172.16.1.7
RH7# ping 7.7.7.50
```

Inspect the translation table and capture traffic on both sides of Local_Router:

```text
Local_Router# show ip nat translations vrf BLUE
Local_Router# show ip nat translations verbose
Local_Router# show ip route vrf BLUE 172.16.1.7
Local_Router# show ip cef vrf BLUE 172.16.1.7 detail
```

Confirm both address changes. The presence of two configured static mappings alone does not establish that the platform applies both to the same flow.

### Routing to the Outside Local Address

For inside-to-outside traffic, the routing lookup occurs before NAT. Therefore, the inside VRF must have a route for the **outside local** destination that selects an appropriate NAT outside path.

The default route in BLUE already covers `172.16.1.7` in this topology. The explicit `/32` route demonstrates how to provide more specific reachability to the translated destination, particularly when it overlaps another route in BLUE.

The next hop in the `/32` route is the actual outside next hop (`7.7.7.1`), resolved in the GRT using the `global` keyword.

Outside source NAT also has an `add-route` option that will install a route to the outside local address if needed.

### Static Outside Source PAT

Static outside source PAT also translates a TCP or UDP port of the outside host. Remove the preceding outside source address mapping, but retain the BLUE inside source mapping and outside local host route.

Assume RH7 has a TCP listener on port 23. The following mapping is intended to allow LH5-BLUE to access that service using TCP port 2323:

```text
Local_Router(config)# ip nat outside source static tcp 3.3.3.7 23 172.16.1.7 2323 vrf BLUE
```

| Address and port | Value |
|---|---|
| Outside global | `3.3.3.7:23` |
| Outside local | `172.16.1.7:2323` |

```text
LH5-BLUE# telnet 172.16.1.7 2323
Local_Router# show ip nat translations vrf BLUE
```

Check that packets on the outside link are destined to `3.3.3.7:23` and that replies appear on the BLUE LAN to originate from `172.16.1.7:2323`. An ICMP ping does not match this TCP-specific outside source rule.

### Dynamic Outside Source NAT

Dynamic outside source NAT allocates **outside local addresses** from a pool. The ACL selects outside global source addresses, not inside host addresses.

Remove the static outside source PAT rule. Retain the BLUE inside source static mapping so RH7 has an externally reachable destination. Configure:

```text
Local_Router(config)# ip access-list standard OUTSIDE-SOURCES
Local_Router(config-std-nacl)# permit 3.3.3.0 0.0.0.255
Local_Router(config-std-nacl)# exit
!
Local_Router(config)# ip nat pool OUTSIDE-POOL 172.16.1.7 172.16.1.8 prefix-length 24
Local_Router(config)# ip nat outside source list OUTSIDE-SOURCES pool OUTSIDE-POOL vrf BLUE
Local_Router(config)# ip route vrf BLUE 172.16.1.0 255.255.255.0 7.7.7.1 global
```

The pool contains addresses to be used within BLUE, not addresses to be advertised to ISP1. The explicit BLUE route covers all addresses in the pool; the preceding host route may be removed because it points to the same next hop.

Initiate traffic from the outside host to the inside global address to trigger allocation of an outside local address:

```text
RH7# ping 7.7.7.50
Local_Router# show ip nat translations vrf BLUE
Local_Router# show ip nat statistics
```

Look for an outside global address of `3.3.3.7` and an allocated outside local address from `OUTSIDE-POOL`. Confirm that traffic is forwarded into BLUE and that replies addressed to the allocated outside local address are translated back to `3.3.3.7`.

Unlike a static outside source mapping, the dynamic rule does not preconfigure which outside host corresponds to a particular outside local address. Do not assume that an inside host can initiate traffic to an arbitrary address in the pool before a binding exists.

The documented VRF-aware dynamic outside source syntax does not include `overload`.

For the underlying translation behavior, see [Static Outside Source NAT and PAT](../static/outside-source.md) and [Dynamic Outside Source NAT](../dynamic/outside-source.md).

---
## Inside Destination NAT

The `ip nat inside destination list ... pool ...` command is used for TCP load balancing with a rotary NAT pool. Its documented syntax does not include the `vrf` or `match-in-vrf` keyword, so it does not provide an explicit VRF-aware rotary mapping.

Do not confuse this limitation with the ability of VRF-aware static inside source NAT and PAT to translate destination addresses on outside-to-inside packets. Those are reverse translations of inside source mappings, not rules configured with `ip nat inside destination`.

See [Inside Destination NAT and Load Balancing](../dynamic/destination-nat.md).

---
## Configuration Summary

The following inside source and outside source command forms associate a translation with BLUE. The examples above use a GRT outside interface; validate outside source forwarding support on the target IOS XE platform.

| NAT type | Configuration |
|---|---|
| Static NAT | `ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE` |
| Static PAT | `ip nat inside source static tcp 10.1.1.5 23 7.7.7.50 2222 vrf BLUE extendable` |
| Dynamic NAT | `ip nat inside source list NAT_INSIDE pool BLUE-POOL vrf BLUE` |
| Pool-based PAT | `ip nat inside source list NAT_INSIDE pool BLUE-POOL vrf BLUE overload` |
| Interface PAT | `ip nat inside source list NAT_INSIDE interface Ethernet0/1 vrf BLUE overload` |
| Static outside source NAT | `ip nat outside source static 3.3.3.7 172.16.1.7 vrf BLUE` |
| Static outside source PAT | `ip nat outside source static tcp 3.3.3.7 23 172.16.1.7 2323 vrf BLUE` |
| Dynamic outside source NAT | `ip nat outside source list OUTSIDE-SOURCES pool OUTSIDE-POOL vrf BLUE` |

These rules assume the relevant ACLs, pools, interface roles, and routing are configured. Rules within each translation category are alternatives. Inside source and outside source rules can be combined in a twice NAT design where supported.

When changing a dynamic NAT rule, stop the matching traffic and clear its active translations before removing the rule. `clear ip nat translation *` clears dynamic state across the router and can disrupt active sessions. Remove VRF-aware NAT configuration before deleting a referenced VRF.

---
## Key Points

- VRF-to-global NAT uses the `vrf` keyword without `match-in-vrf` in inside source NAT rules.
- The inside local address belongs to the named VRF; the inside global address belongs to the GRT address space.
- The inside VRF needs a route toward the outside destination. A VRF static route with the `global` keyword resolves its next hop in the GRT.
- Return NAT identifies the inside VRF before the translated destination is routed. The GRT does not require routes to the inside local networks.
- The outside network must deliver packets addressed to the inside global addresses to the NAT router.
- Static PAT can publish services in different VRFs through distinct outside TCP/UDP endpoints.
- Both pool-based and interface-based inside source PAT are supported. Multiple VRFs can share one outside interface address.
- VRF-aware outside source NAT commands specify the outside global address before the outside local address in static mappings. Confirm forwarding support for the intended routing domains.
- For outside source NAT, the inside VRF needs a route to the outside local address that selects an appropriate outside path.
- The rotary `ip nat inside destination` command has no explicit VRF-aware option.

---
## References

- [Cisco IOS XE 17.x IP Addressing Configuration Guide: Configuring NAT for IP Address Conservation](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_iadnat-addr-consv-xe.html)
- [Cisco IOS XE 17.x IP Addressing Configuration Guide: Information About Stateless Static NAT](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_stateless_static_nat.html) (static TCP/UDP NAT syntax with VRF association)
- [Cisco IP Addressing: NAT Configuration Guide: Match-in-VRF Support for NAT](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_nat/configuration/xe-3s/nat-xe-3s-book/iadnat-match-vrf.html)
- [Cisco IOS IP Addressing Services Command Reference: show ip nat translations](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr/command/ipaddr-cr-book/ipaddr-cr-book_chapter_01000.html)
- [Cisco IOS IP Addressing Services Command Reference: ip nat outside source and ip nat inside destination](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr/command/ipaddr-cr-book/ipaddr-i3.html)
