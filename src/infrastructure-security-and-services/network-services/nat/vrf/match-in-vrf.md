# Intra-VRF NAT and match-in-vrf

**Intra-VRF NAT** translates traffic between NAT inside and outside interfaces that belong to the **same VRF**. Cisco also refers to this feature as intra-VPN NAT.

In [VRF-to-Global NAT and PAT](vrf-to-global.md), the inside interface belonged to a named VRF and the outside interface belonged to the global routing table (GRT). With intra-VRF NAT, neither side of the translation needs to use the GRT.

The `vrf` keyword associates an inside source NAT rule with the inside VRF. The `match-in-vrf` keyword additionally scopes the global side of the translation to that same VRF:

```text
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE match-in-vrf
```

- Inside local address (`10.1.1.5`): VRF BLUE.
- Inside global address (`7.7.7.50`): VRF BLUE.

Remember that the word **global** in NAT address terminology does not necessarily refer to the GRT. An inside global address is the representation of an inside host as seen from the outside network, regardless of the routing table used by that network.

Intra-VRF NAT is useful when address translation is required within an isolated routing domain, such as a customer's private WAN.

**The purpose of `match-in-vrf` is to scope both sides of the NAT translation to the specified VRF, not simply to enable intra-VRF NAT.** Static inside source NAT and dynamic interface PAT can operate between interfaces in the same VRF without this keyword. However, without `match-in-vrf`, the global side of the NAT translation uses a shared namespace across VRFs.

A NAT translation namespace is not the same as a routing table. A shared global-side NAT namespace does not mean that traffic must be forwarded through the GRT. For inside-to-outside traffic, the routing lookup in the inside VRF determines the egress interface. Without `match-in-vrf`, the same static inside source NAT rule can be used for either VRF-to-global NAT or intra-VRF NAT, depending on that forwarding path.

With `match-in-vrf`, different VRFs can have identical static mappings and identical extended translations, including their TCP/UDP ports or ICMP identifiers. Without it, NAT must avoid collisions in the shared global-side translation namespace.

| Property | VRF-to-global NAT | Intra-VRF NAT without `match-in-vrf` | Intra-VRF NAT with `match-in-vrf` |
|---|---|---|---|
| Inside interface | Named VRF | Named VRF | Named VRF |
| Outside interface | GRT | Same named VRF | Same named VRF |
| Inside source NAT keywords | `vrf BLUE` | `vrf BLUE` | `vrf BLUE match-in-vrf` |
| Global-side NAT translation namespace | Shared | Shared | Per-VRF |
| Static inside source NAT | Supported | Supported | Supported |
| Dynamic interface PAT | Supported | Supported | Not supported |
| Dynamic pool-based PAT | Supported | See note below | Supported |
| Identical static mappings across VRFs | Not supported | Not supported | Supported |
| Identical extended translations across VRFs | Not supported | Not supported | Supported |
| Forwarding path through the GRT | Yes | No | No |

The intra-VRF static NAT and interface PAT behavior without `match-in-vrf`, and identical static and pool-based PAT mappings with it, are demonstrated in the multi-VRF lab later in this page. Pool-based PAT without `match-in-vrf` in an intra-VRF topology is not separately tested in that lab.

### Routing vs. NAT Translation Scoping

Consider the following static inside source NAT rule without `match-in-vrf`:

```text
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE
```

The `vrf BLUE` keyword associates the rule with the inside VRF. It does not require packets to exit through an interface in the GRT. The routing lookup in BLUE selects the forwarding path before inside source translation.

Consider two alternative default routes in BLUE:

| Route in BLUE | Resolved NAT outside interface | NAT model |
|---|---|---|
| `ip route vrf BLUE 0.0.0.0 0.0.0.0 7.7.7.1 global` | Interface in the GRT | VRF-to-global NAT |
| `ip route vrf BLUE 0.0.0.0 0.0.0.0 7.7.7.1` | Interface in BLUE | Intra-VRF NAT |

These are alternative routing configurations. The first assumes that `7.7.7.1` resolves through a NAT outside interface in the GRT, as in the previous chapter. The second assumes that the next hop resolves through a NAT outside interface in BLUE, as in this chapter. The `global` keyword controls the routing table used for next-hop resolution; it does not change the VRF association of the NAT rule.

In either case, the static NAT rule is unchanged, and its global-side translation namespace is shared across VRFs. On return traffic, NAT identifies the inside VRF associated with the translation before the translated destination is routed.

Adding `match-in-vrf` scopes the global side of the translation to BLUE, allowing other VRFs to reuse identical translations. It does not install a route, select an egress interface, or override the routing lookup. For this form of NAT, the outside forwarding path must remain in the same VRF.

**Routing determines the forwarding path; `match-in-vrf` determines the global-side NAT translation scope.**

---
## Lab Topology

We will adapt the BLUE portion of the previous [VRF-to-Global NAT](vrf-to-global.md) topology. The only fundamental change is that Local_Router's outside interface (E0/1) now belongs to BLUE instead of the GRT.

```text
              VRF BLUE (on Local_Router)
  <------------------------------------------------->

    Inside LAN             Local_Router                  ISP1
                              VRF BLUE
  LH5 10.1.1.5 --------+---- E0/0    E0/1 ------------- E0/1
                       |    10.1.1.1 7.7.7.2            7.7.7.1
  LH6 10.1.1.6 --------+    NAT      NAT                   |
                            inside   outside     E0/0: 3.3.3.1/24
                                                           |
                                                  RH7: 3.3.3.7/24
```

| Device / interface | IPv4 address | Routing domain / role |
|---|---|---|
| LH5 | `10.1.1.5/24` | Gateway `10.1.1.1` |
| LH6 (optional) | `10.1.1.6/24` | Gateway `10.1.1.1` |
| Local_Router E0/0 | `10.1.1.1/24` | BLUE, NAT inside |
| Local_Router E0/1 | `7.7.7.2/24` | BLUE, NAT outside |
| ISP1 E0/1 | `7.7.7.1/24` | Toward Local_Router |
| ISP1 E0/0 | `3.3.3.1/24` | Toward RH7 |
| RH7 | `3.3.3.7/24` | Gateway `3.3.3.1` |

The VRF names and routing table assignments are local to Local_Router. ISP1 can use its own GRT; it does not need a VRF named BLUE. No MPLS configuration is required for this lab.

If continuing from the previous lab, stop traffic, clear dynamic translations, and remove the previous NAT mappings before changing E0/1's VRF. Leave the RED portion of the topology disconnected or shut down E0/2 for these exercises. Each NAT exercise below is an alternative configuration unless otherwise specified.

---
## Base Configuration

### VRF and Interface Roles

On Local_Router:

```text
vrf definition BLUE
 address-family ipv4
 exit-address-family
!
interface Ethernet0/0
 vrf forwarding BLUE
 ip address 10.1.1.1 255.255.255.0
 ip nat inside
 no shutdown
!
interface Ethernet0/1
 vrf forwarding BLUE
 ip address 7.7.7.2 255.255.255.0
 ip nat outside
 no shutdown
```

Assign the interfaces to BLUE before configuring their IP addresses. Changing an interface's VRF removes its existing IPv4 address.

Both NAT interfaces belong to BLUE, but they still have opposite NAT roles. The `vrf forwarding` command does not configure those roles.

```text
Local_Router# show vrf
Local_Router# show ip route vrf BLUE connected
Local_Router# show ip nat statistics
```

The BLUE routing table should contain connected routes to `10.1.1.0/24` and `7.7.7.0/24`. These interfaces' connected routes should not appear in Local_Router's GRT.

### Routing Within the VRF

If the VRF-to-global default route from the previous lab is still configured, remove it. Configure an ordinary VRF static default route instead:

```text
Local_Router(config)# no ip route vrf BLUE 0.0.0.0 0.0.0.0 7.7.7.1 global
Local_Router(config)# ip route vrf BLUE 0.0.0.0 0.0.0.0 7.7.7.1
```

Do **not** use the `global` keyword in this lab. The next hop `7.7.7.1` is now reachable within BLUE itself. This route selects intra-VRF forwarding regardless of whether the static inside source NAT rule includes `match-in-vrf`.

```text
Local_Router# show ip route vrf BLUE 3.3.3.7
Local_Router# show ip cef vrf BLUE 3.3.3.7 detail
Local_Router# ping vrf BLUE 7.7.7.1
```

Traffic to RH7 should resolve via `7.7.7.1` out E0/1 in BLUE. The ping from Local_Router tests next-hop reachability, not translation of transit traffic. Use the end hosts to test NAT.

A specific route to `3.3.3.0/24` via `7.7.7.1` could be used instead of the default route. No routes need to be leaked between BLUE and the GRT on Local_Router.

### ISP1 and Return Reachability

On ISP1:

```text
interface Ethernet0/1
 ip address 7.7.7.1 255.255.255.0
 no shutdown
!
interface Ethernet0/0
 ip address 3.3.3.1 255.255.255.0
 no shutdown
!
ip route 7.7.7.50 255.255.255.255 7.7.7.2
ip route 7.7.7.51 255.255.255.255 7.7.7.2
```

The two host routes ensure that ISP1 delivers packets addressed to the inside global addresses to Local_Router. ISP1 resolves the next hop `7.7.7.2` using ARP instead of resolving each translated address directly. This avoids dependence on NAT alias behavior during the exercises.

Remove any route to `10.1.1.0/24` on ISP1 left over from earlier labs. For the inside source NAT exercises, ISP1 only needs reachability to the translated addresses, not the inside local addresses.

---
## Static Inside Source NAT

The syntax for a static mapping with per-VRF global-side scoping is:

```text
ip nat inside source static <inside-local> <inside-global> vrf <vrf-name> match-in-vrf
```

Configure a static mapping for LH5:

```text
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE match-in-vrf
```

This mapping scopes both sides of the translation to BLUE. In particular, the inside global address is matched in the context of BLUE rather than in the shared global-side NAT namespace.

```text
Local_Router# show ip nat translations vrf BLUE
Pro  Inside global      Inside local       Outside local      Outside global
---  7.7.7.50           10.1.1.5           ---                ---
```

The static binding is present before matching traffic is generated. The output above is illustrative.

### Inside-to-Outside Packet Flow

From LH5:

```text
LH5# ping 3.3.3.7
```

1. Local_Router receives the packet on E0/0 (NAT inside, BLUE).
2. The routing lookup in BLUE selects E0/1 (NAT outside, BLUE) via ISP1.
3. NAT translates the source from `10.1.1.5` to `7.7.7.50` using the BLUE intra-VRF mapping.
4. The packet is forwarded out E0/1, still in the BLUE routing context.

### Outside-to-Inside Packet Flow

RH7 sends its reply to `7.7.7.50`. ISP1 forwards it to Local_Router via `7.7.7.2`.

1. Local_Router receives the packet on E0/1 (NAT outside, BLUE).
2. The NAT lookup matches the BLUE mapping for destination `7.7.7.50`.
3. NAT translates the destination to `10.1.1.5`.
4. The routing lookup in BLUE selects E0/0 and the packet is delivered to LH5.

```text
                         Local_Router
                    E0/0             E0/1
                    BLUE             BLUE
LH5                       NAT                           RH7
10.1.1.5                   |                         3.3.3.7
   | Src 10.1.1.5          | Src 7.7.7.50               |
   | Dst 3.3.3.7           | Dst 3.3.3.7                |
   +---------------------->+--------------------------->|
   |                       |                            |
   | Src 3.3.3.7           | Src 3.3.3.7                |
   | Dst 10.1.1.5          | Dst 7.7.7.50               |
   |<----------------------+<---------------------------+
```

The normal NAT order of operations applies: inside-to-outside routing precedes translation, whereas outside-to-inside translation precedes routing. See [NAT Packet Processing and Order of Operations](../order-of-operations.md).

**Neither direction requires a routing lookup in the GRT of Local_Router.**

### Outside-Initiated Connections

The static mapping is bidirectional. From RH7, initiate a ping without first sending traffic from LH5:

```text
RH7# ping 7.7.7.50
```

The packet should be translated and delivered to LH5 in BLUE. The host route on ISP1 is particularly useful for this test because the test does not depend on an existing ARP entry for `7.7.7.50`.

### Effect of Omitting match-in-vrf

Remove the rule and configure the same static mapping without `match-in-vrf`:

```text
Local_Router(config)# no ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE match-in-vrf
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE
```

Both NAT interfaces still belong to BLUE, and the routing lookup in BLUE still resolves the destination through E0/1 in BLUE. Removing `match-in-vrf` changes the scope of the NAT mapping, not the forwarding path. Static inside source NAT works in this intra-VRF topology even without `match-in-vrf`. The same rule can also be used in the previous VRF-to-global topology when the route in BLUE resolves through a NAT outside interface in the GRT. In the lab, traffic from `10.1.1.5` to `3.3.3.7` created the following translations with the `vrf BLUE` rule alone:

```text
R1# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
---  7.7.7.50              10.1.1.5              ---                   ---
icmp 7.7.7.50:2            10.1.1.5:2            3.3.3.7:2             3.3.3.7:2
Total number of translations: 2
```

The presence of the extended ICMP entry confirms that NAT processed matching transit traffic, not merely that a static rule was configured. The difference becomes apparent when another VRF attempts to use the same global-side translation. Without `match-in-vrf`, identical static mappings across VRFs are rejected.

Restore the rule with `match-in-vrf` before proceeding with the following examples:

```text
Local_Router(config)# no ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE match-in-vrf
```

---
## Static PAT (Port Forwarding)

Static TCP/UDP mappings also support `match-in-vrf`. Remove the previous address-only static mapping and configure:

```text
Local_Router(config)# ip nat inside source static tcp 10.1.1.5 23 7.7.7.50 2222 vrf BLUE match-in-vrf extendable
```

| Endpoint | Address and port | VRF |
|---|---|---|
| Inside local | `10.1.1.5:23` | BLUE |
| Inside global | `7.7.7.50:2222` | BLUE |

If LH5 has a Telnet listener configured for this isolated lab, test from RH7:

```text
RH7# telnet 7.7.7.50 2222
```

Local_Router translates the destination IP address and TCP port and forwards the packet within BLUE. Return traffic from LH5 uses the reverse mapping.

```text
Local_Router# show ip nat translations vrf BLUE
Local_Router# show ip nat translations verbose
```

An ICMP ping to `7.7.7.50` does not test this TCP mapping. Test the configured transport protocol and port instead.

---
## Dynamic Inside Source NAT

Remove the static PAT mapping. Configure an ACL and an address pool:

```text
Local_Router(config)# ip access-list standard NAT_INSIDE
Local_Router(config-std-nacl)# permit 10.1.1.0 0.0.0.255
Local_Router(config-std-nacl)# exit
!
Local_Router(config)# ip nat pool BLUE-POOL 7.7.7.50 7.7.7.51 prefix-length 24
Local_Router(config)# ip nat inside source list NAT_INSIDE pool BLUE-POOL vrf BLUE match-in-vrf
```

The `ip nat pool` command does not specify the VRF. The association between the pool and BLUE is made in the NAT rule. The ACL matches inside local addresses; the VRF keyword specifies the routing context.

Initiate traffic from LH5 and LH6:

```text
LH5# ping 3.3.3.7
LH6# ping 3.3.3.7
```

```text
Local_Router# show ip nat translations vrf BLUE
Local_Router# show ip nat statistics
```

Each host should receive a different inside global address from BLUE-POOL. Without `overload`, each active ordinary address binding consumes one pool address. A third host cannot obtain a new one-to-one binding while both pool addresses are allocated.

If the pool is unused despite matching traffic, check the interface VRFs, the NAT interface roles, and the route to the destination in BLUE. If translations exist but the pings fail, check the upstream return path to the allocated addresses.

---
## Dynamic Pool-Based PAT

To allow multiple hosts to share an inside global address, add `overload` to a pool-based mapping.

Stop test traffic, clear dynamic translations, and replace the dynamic NAT rule:

```text
Local_Router# clear ip nat translation *
Local_Router# configure terminal
Local_Router(config)# no ip nat inside source list NAT_INSIDE pool BLUE-POOL vrf BLUE match-in-vrf
Local_Router(config)# ip nat inside source list NAT_INSIDE pool BLUE-POOL vrf BLUE match-in-vrf overload
```

The ACL, pool, and routes remain unchanged. For a more obvious demonstration of address sharing, use a single-address pool instead:

```text
Local_Router# clear ip nat translation *
Local_Router# configure terminal
Local_Router(config)# no ip nat inside source list NAT_INSIDE pool BLUE-POOL vrf BLUE match-in-vrf overload
Local_Router(config)# ip nat pool BLUE-PAT 7.7.7.50 7.7.7.50 prefix-length 24
Local_Router(config)# ip nat inside source list NAT_INSIDE pool BLUE-PAT vrf BLUE match-in-vrf overload
```

Initiate traffic from LH5 and LH6 to RH7. Both hosts should appear on the outside as `7.7.7.50`. NAT uses protocol-specific identifiers (such as TCP/UDP ports or ICMP identifiers) to distinguish flows, remapping them when necessary.

For example, two TCP connections to RH7's port 23 could have the following translations:

| VRF | Inside local | Inside global | Outside global |
|---|---|---|---|
| BLUE | `10.1.1.5:49152` | `7.7.7.50:49152` | `3.3.3.7:23` |
| BLUE | `10.1.1.6:49152` | `7.7.7.50:49153` | `3.3.3.7:23` |

The port numbers are illustrative.

```text
Local_Router# show ip nat translations vrf BLUE
Local_Router# show ip nat translations verbose
```

Both the original and translated addresses are in BLUE. The outside destination's address is unchanged because no outside source NAT rule is configured.

### Interface Overload Limitation

Cisco IOS XE's Match-in-VRF NAT feature does **not** support interface-based overload. The following combination of keywords is not supported:

```text
ip nat inside source list NAT_INSIDE interface Ethernet0/1 vrf BLUE match-in-vrf overload
```

Use a pool instead, including a single-address pool if only one translated address is needed:

```text
ip nat pool BLUE-PAT 7.7.7.50 7.7.7.50 prefix-length 24
ip nat inside source list NAT_INSIDE pool BLUE-PAT vrf BLUE match-in-vrf overload
```

Using a pool does not require assigning its address to the outside interface, but the outside network must be able to deliver packets addressed to the pool to the NAT router.

**The restriction applies to `match-in-vrf`, not to intra-VRF NAT in general.**

Cisco also lists a restriction on using `match-in-vrf` with Carrier Grade NAT (CGN). Ordinary pool-based PAT does not require CGN mode.

---
## Dynamic Interface PAT Without match-in-vrf

Interface PAT works between interfaces in the same VRF when `match-in-vrf` is omitted. Stop test traffic, clear the dynamic translations, and remove the pool-based rule from the preceding exercise:

```text
Local_Router# clear ip nat translation *
Local_Router# configure terminal
Local_Router(config)# no ip nat inside source list NAT_INSIDE pool BLUE-PAT vrf BLUE match-in-vrf overload
Local_Router(config)# ip nat inside source list NAT_INSIDE interface Ethernet0/1 vrf BLUE overload
```

If you retained the original BLUE-POOL rule instead of BLUE-PAT, remove that rule instead. E0/0 and E0/1 both remain in BLUE with their respective `ip nat inside` and `ip nat outside` roles. The VRF-local default route remains unchanged.

Initiate traffic from LH5 to RH7 and inspect the resulting translation:

```text
LH5# ping 3.3.3.7
```

```text
Local_Router# show ip nat translations vrf BLUE
Local_Router# show ip nat translations verbose
```

The inside global address is `7.7.7.2`, the address assigned to E0/1. Specifying E0/1 in the PAT rule selects the address to use for translation; it does not itself select the outgoing interface. The routing lookup in BLUE selects the forwarding path. No NAT pool or separate upstream route to a translated pool address is required for interface PAT.

This configuration uses the shared global-side NAT translation namespace. If another VRF uses interface PAT with an identical outside interface address, NAT can still translate traffic from both VRFs, but it remaps protocol identifiers as necessary to avoid collisions across them. The next lab demonstrates this behavior.

Remove this interface PAT rule before starting the outside source NAT exercises.

---
## Intra-VRF Outside Source NAT and PAT

Outside source NAT changes the address of an **outside host** as seen from the inside network. In an intra-VRF design, the outside global and outside local addresses belong to the same VRF.

There is an important difference in the documented syntax:

- Static outside source address and TCP/UDP mappings list `vrf <name> match-in-vrf` in the Cisco IOS command reference.
- Dynamic outside source mappings list `vrf <name>` but not `match-in-vrf`. Cisco's Match-in-VRF feature guide describes intra-VRF support for outside source rules as implicit.

The feature guide's general statement about outside rules is inconsistent with the explicit static syntax in the command reference and the IOS XE stateless static NAT guide. Check the available keywords using CLI help for the installed image; do not assume that every outside source command has the same options as its inside source counterpart.

### Static Outside Source NAT

For this exercise, isolate outside source translation by stopping test traffic, clearing dynamic translations, and removing any remaining inside source PAT rule. Because the inside source is no longer translated, ISP1 needs a route to the inside network:

```text
ISP1(config)# ip route 10.1.1.0 255.255.255.0 7.7.7.2
```

Configure a static mapping for RH7 on Local_Router:

```text
Local_Router(config)# ip nat outside source static 3.3.3.7 172.16.1.7 vrf BLUE match-in-vrf
Local_Router(config)# ip route vrf BLUE 172.16.1.7 255.255.255.255 7.7.7.1
```

The explicit route to the outside local address selects the outside interface for inside-initiated traffic. In this topology, BLUE's existing default route would also provide an outside forwarding path, so the explicit host route is not strictly required.

| NAT address | Value | Routing context |
|---|---|---|
| Outside global | `3.3.3.7` | BLUE |
| Outside local | `172.16.1.7` | BLUE |

From LH5, initiate traffic using RH7's outside local address:

```text
LH5# ping 172.16.1.7
```

The expected packet addresses are:

| Direction | Inside link (E0/0) | Outside link (E0/1) |
|---|---|---|
| Echo Request | `10.1.1.5` to `172.16.1.7` | `10.1.1.5` to `3.3.3.7` |
| Echo Reply | `172.16.1.7` to `10.1.1.5` | `3.3.3.7` to `10.1.1.5` |

On inside-to-outside packets, NAT translates the destination from outside local to outside global. On outside-to-inside packets, it translates the source from outside global to outside local. The inside host's address is unchanged.

```text
Local_Router# show ip route vrf BLUE 172.16.1.7
Local_Router# show ip nat translations vrf BLUE
```

Also test by initiating a ping from RH7 directly to `10.1.1.5`. LH5 should see `172.16.1.7` as the source. A packet capture on each link makes the difference between outside source NAT and inside source NAT clear.

### The add-route Keyword

Instead of manually configuring a route to the outside local address, static outside source NAT supports the `add-route` option. For example, the documented static command form is:

```text
ip nat outside source static 3.3.3.7 172.16.1.7 vrf BLUE match-in-vrf add-route
```

If testing this alternative, remove the previous rule and manual host route first. Inspect the resulting route in BLUE:

```text
Local_Router# show ip route vrf BLUE 172.16.1.7
Local_Router# show ip route vrf BLUE 3.3.3.7
```

The automatically added route is intended to provide forwarding toward the outside global address. Its resolution must select E0/1 rather than an inside interface. Check the actual installed route rather than assuming the keyword guarantees correct reachability.

See [Static Outside Source NAT and PAT](../static/outside-source.md) for more detail on the `add-route` keyword and outside source translation.

### Static Outside Source PAT

Remove the previous static outside source address mapping. With the manual route to `172.16.1.7` still configured (or restored), configure a protocol-specific mapping instead:

```text
Local_Router(config)# ip nat outside source static tcp 3.3.3.7 23 172.16.1.7 2323 vrf BLUE match-in-vrf extendable
```

| Endpoint | Address and port | VRF |
|---|---|---|
| Outside global | `3.3.3.7:23` | BLUE |
| Outside local | `172.16.1.7:2323` | BLUE |

Assuming RH7 accepts Telnet connections for the lab, test from LH5:

```text
LH5# telnet 172.16.1.7 2323
```

The expected translated destination on the outside link is `3.3.3.7:23`. The inside local source is unchanged. As with static inside source PAT, an ICMP ping does not match the TCP rule.

```text
Local_Router# show ip nat translations vrf BLUE
```

### Dynamic Outside Source NAT

Remove the static outside source PAT rule and configure an outside source ACL and pool:

```text
Local_Router(config)# ip access-list standard NAT_OUTSIDE
Local_Router(config-std-nacl)# permit host 3.3.3.7
Local_Router(config-std-nacl)# exit
!
Local_Router(config)# ip nat pool OUTSIDE-POOL 172.16.1.7 172.16.1.8 prefix-length 24
Local_Router(config)# ip nat outside source list NAT_OUTSIDE pool OUTSIDE-POOL vrf BLUE
```

The ACL selects outside global addresses, and the pool provides outside local addresses. Unlike dynamic inside source NAT, the documented dynamic outside source rule does not take `match-in-vrf` or `overload`.

Keep the route to the inside network on ISP1. Configure a route for the outside local pool through the outside next hop in BLUE:

```text
Local_Router(config)# no ip route vrf BLUE 172.16.1.7 255.255.255.255 7.7.7.1
Local_Router(config)# ip route vrf BLUE 172.16.1.0 255.255.255.0 7.7.7.1
```

Generate traffic **from RH7 toward LH5** to trigger allocation:

```text
RH7# ping 10.1.1.5
```

```text
Local_Router# show ip nat translations vrf BLUE
Local_Router# show ip nat statistics
```

Inspect which outside local address is allocated. The expected mapping is from outside global `3.3.3.7` to an address from OUTSIDE-POOL. The inside host's reply uses the allocated outside local address as its destination, and reverse NAT restores the outside global address.

Do not initiate the first test from LH5 toward an arbitrarily chosen pool address: before allocation, there is no dynamic binding identifying the outside host represented by that address.

The optional `add-route` keyword is also documented for dynamic outside source NAT. The explicit pool route above avoids relying on automatic per-address route creation. See [Dynamic Outside Source NAT](../dynamic/outside-source.md) for more about allocation and reverse translation.

The outside source examples illustrate documented syntax and the intended packet flow. Confirm keyword availability, route installation, and forwarding on the lab image, especially given the differing Cisco descriptions of `match-in-vrf` for outside source rules.

---
## Lab: Global-Side Translation Scoping Across VRFs

The following lab demonstrates the actual difference between VRF-aware NAT with and without `match-in-vrf`. Unlike the preceding single-VRF topology, this lab has two independent outside networks with overlapping addresses.

### Topology and Base Configuration

This experiment uses a four-interface IOS XE router (R1), with the GigabitEthernet interface numbering from the lab test. Each link is a separate Layer 2 segment.

```text
                        R1
                  +-------------+
  VRF BLUE        |             |       VRF BLUE
  LH-BLUE ------- Gi1          Gi2 ----- RH-BLUE
  10.1.1.5/24     | 10.1.1.1    |        7.7.7.1/24
                  |    7.7.7.2  |
                  |             |
  VRF RED         |             |       VRF RED
  LH-RED -------- Gi3          Gi4 ----- RH-RED
  10.1.1.5/24     | 10.1.1.1    |        7.7.7.1/24
                  |    7.7.7.2  |
                  +-------------+
```

| R1 interface | VRF | IPv4 address | NAT role |
|---|---|---|---|
| Gi1 | BLUE | `10.1.1.1/24` | Inside |
| Gi2 | BLUE | `7.7.7.2/24` | Outside |
| Gi3 | RED | `10.1.1.1/24` | Inside |
| Gi4 | RED | `7.7.7.2/24` | Outside |

```text
vrf definition BLUE
 address-family ipv4
 exit-address-family
!
vrf definition RED
 address-family ipv4
 exit-address-family
!
interface GigabitEthernet1
 vrf forwarding BLUE
 ip address 10.1.1.1 255.255.255.0
 ip nat inside
 no shutdown
!
interface GigabitEthernet2
 vrf forwarding BLUE
 ip address 7.7.7.2 255.255.255.0
 ip nat outside
 no shutdown
!
interface GigabitEthernet3
 vrf forwarding RED
 ip address 10.1.1.1 255.255.255.0
 ip nat inside
 no shutdown
!
interface GigabitEthernet4
 vrf forwarding RED
 ip address 7.7.7.2 255.255.255.0
 ip nat outside
 no shutdown
```

Both inside hosts use `10.1.1.1` as their default gateway. On each outside host, configure a host route to the translated address for the static NAT and pool-based PAT tests:

```text
ip route 7.7.7.50 255.255.255.255 7.7.7.2
```

No route leaking is required on R1. All relevant networks are directly connected within BLUE and RED. Ensure that both outside interfaces have `ip nat outside`; assigning the VRF and address alone is insufficient.

### Test 1: Identical Static Mappings Without match-in-vrf

Configure the same inside local and inside global address pair for BLUE and RED:

```text
R1(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE
R1(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf RED
%NAT: similar static entry (10.1.1.5 -> 7.7.7.50) in table_id 1 already exists
```

The second command is rejected. Even though the inside and outside interfaces are in separate VRFs, the global-side NAT translation namespace is shared without `match-in-vrf`. The VRF names distinguish the inside local addresses but do not allow identical static address mappings to coexist.

### Test 2: Identical Static Mappings With match-in-vrf

Stop traffic, clear any dynamic translations, remove the BLUE mapping, and configure both static mappings with `match-in-vrf`:

```text
R1# clear ip nat translation *
R1# configure terminal
R1(config)# no ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE
R1(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE match-in-vrf
R1(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf RED match-in-vrf
```

Both commands are accepted. The inside global address is scoped to the VRF as well as the inside local address, allowing the same mapping to exist in BLUE and RED.

From both inside hosts, ping `7.7.7.1`. From both outside hosts, ping `7.7.7.50` to test outside-initiated traffic. Inspect each VRF's translations separately:

```text
R1# show ip nat translations vrf BLUE
R1# show ip nat translations vrf RED
```

The successful configuration of both static mappings was confirmed in the lab. The next two tests examine actual extended translation state.

### Test 3: Interface PAT Without match-in-vrf

Stop traffic, clear dynamic translations, and remove the two static mappings. Configure interface PAT for BLUE and RED:

```text
R1(config)# ip access-list standard NAT-BLUE
R1(config-std-nacl)# permit 10.1.1.0 0.0.0.255
R1(config-std-nacl)# exit
!
R1(config)# ip nat inside source list NAT-BLUE interface GigabitEthernet2 vrf BLUE overload
R1(config)# ip nat inside source list NAT-BLUE interface GigabitEthernet4 vrf RED overload
```

The same ACL can match both inside networks because the `vrf` keyword distinguishes the rules. Despite its name, NAT-BLUE is just an ACL and can also be referenced by the RED rule.

Both outside interfaces use `7.7.7.2`, so both VRFs use the same inside global address. Both hosts can ping `7.7.7.1` successfully without `match-in-vrf`.

To demonstrate the shared global-side namespace, synchronize the ICMP identifiers used by the two inside hosts. On IOS/IOS XE lab hosts, successive `ping` commands can be used to advance the identifiers until they match. Check the actual identifiers in a packet capture or the inside local column of the NAT table. Alternatively, Linux hosts with iputils `ping` can explicitly set an identifier (for example, `sudo ping -e 7 -c 5 7.7.7.1`).

Clear the dynamic translations before initiating the synchronized pings, and send traffic from both hosts close together so the first entry has not expired when the second is created.

Actual lab output:

```text
R1# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
icmp 7.7.7.2:7             10.1.1.5:7            7.7.7.1:7             7.7.7.1:7
icmp 7.7.7.2:1             10.1.1.5:7            7.7.7.1:7             7.7.7.1:1
Total number of translations: 2
```

Both hosts originate packets with ICMP identifier 7, identical inside local addresses, and identical outside destination addresses. However, NAT remaps the second host's ICMP identifier from 7 to 1 to avoid a collision. For ICMP, the identifier is reflected in both the inside global and outside global columns; the outside destination IP address itself is unchanged.

**Without `match-in-vrf`, PAT can reuse inside global IP addresses across VRFs, but the extended translations must remain distinguishable in the shared global-side namespace.** This is true even though the packets never need to enter the GRT.

### Test 4: Pool-Based PAT With match-in-vrf

Stop traffic, clear the dynamic translations, remove both interface PAT rules, and configure the following rules instead:

```text
R1# clear ip nat translation *
R1# configure terminal
R1(config)# no ip nat inside source list NAT-BLUE interface GigabitEthernet2 vrf BLUE overload
R1(config)# no ip nat inside source list NAT-BLUE interface GigabitEthernet4 vrf RED overload
!
R1(config)# ip nat pool BLUE-POOL 7.7.7.50 7.7.7.50 prefix-length 24
R1(config)# ip nat pool RED-POOL 7.7.7.50 7.7.7.50 prefix-length 24
R1(config)# ip nat inside source list NAT-BLUE pool BLUE-POOL vrf BLUE match-in-vrf overload
R1(config)# ip nat inside source list NAT-BLUE pool RED-POOL vrf RED match-in-vrf overload
```

Both pools contain the same address. Separate pool names are used for clarity. The host routes on the outside hosts deliver packets for `7.7.7.50` to R1 in each separate network.

Synchronize the inside hosts' ICMP identifiers again and initiate pings to their respective outside hosts at `7.7.7.1`.

Actual lab output:

```text
R1# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
icmp 7.7.7.50:8            10.1.1.5:8            7.7.7.1:8             7.7.7.1:8
icmp 7.7.7.50:8            10.1.1.5:8            7.7.7.1:8             7.7.7.1:8
Total number of translations: 2
```

The two translations are identical in every address and ICMP identifier field. NAT does not need to remap either identifier to distinguish the VRFs.

The ordinary NAT table does not display the VRF column. The verbose output confirms that the two entries belong to different VRFs and have different rule and entry IDs:

```text
R1# show ip nat translations verbose
Pro  Inside global         Inside local          Outside local         Outside global
icmp 7.7.7.50:8            10.1.1.5:8            7.7.7.1:8             7.7.7.1:8
  ...
  RuleID : 6
  ...
  Mac-Address: 0000.0000.0000    Input-IDB: GigabitEthernet3
  VRF: RED,  entry-id: 0xe93196c0, use_count:1
  ...
  Output-IDB: GigabitEthernet4

icmp 7.7.7.50:8            10.1.1.5:8            7.7.7.1:8             7.7.7.1:8
  ...
  RuleID : 5
  ...
  Mac-Address: 0000.0000.0000    Input-IDB: GigabitEthernet1
  VRF: BLUE,  entry-id: 0xe9319580, use_count:1
  ...
  Output-IDB: GigabitEthernet2

Total number of translations: 2
```

Unrelated fields have been omitted from the verbose output.

**With `match-in-vrf`, both sides of the translation are scoped to the VRF.** The ingress VRF on the outside side can distinguish the two otherwise identical translations. Protocol identifiers still need to be unique where necessary within the same VRF, but they do not need to be remapped merely because another VRF uses the same values.

### Lab Results

| Behavior | Without `match-in-vrf` | With `match-in-vrf` |
|---|---|---|
| Intra-VRF static inside source NAT | Supported | Supported |
| Identical static address mappings across VRFs | Rejected | Accepted |
| Intra-VRF interface PAT | Supported | Not supported |
| Overlapping inside global PAT addresses | Supported | Supported (pool-based) |
| Identical extended translations across VRFs | Collision avoided by identifier remapping | Supported |
| Global-side NAT translation namespace | Shared | Per-VRF |

The interface PAT and pool-based PAT tests use different global addresses (`7.7.7.2` and `7.7.7.50`) because interface overload is incompatible with `match-in-vrf`. In each test, the global address overlaps across BLUE and RED. The lab directly demonstrates ICMP identifier scoping; the same principle applies to protocol-specific translation identifiers in PAT. It is not a separate TCP or UDP lab test.

See [Overlapping Addresses Across VRFs](overlapping-addresses.md) for additional multi-VRF designs.

---
## Address Overlap and ARP

With `match-in-vrf`, both sides of an inside source mapping are associated with a named VRF. This allows relevant NAT IP aliases to be associated with the appropriate VRF. This matters when inside global addresses belong to the outside link's connected subnet. Intra-VRF forwarding alone does not establish per-VRF global-side NAT or alias scoping.

To investigate on-link ARP behavior in BLUE, return to the original single-VRF topology, restore the static inside source mapping with `match-in-vrf`, remove other test NAT rules, and temporarily remove the explicit host route for `7.7.7.50` on ISP1:

```text
ISP1(config)# no ip route 7.7.7.50 255.255.255.255 7.7.7.2
```

After clearing stale ARP entries on ISP1, initiate a ping from RH7 to `7.7.7.50`. ISP1 now considers the destination directly connected and must resolve its MAC address through ARP.

```text
ISP1# show ip arp 7.7.7.50
Local_Router# show ip aliases
Local_Router# show ip nat translations vrf BLUE
```

Inspect the ARP exchange on the outside link and whether the applicable NAT alias exists. Alias behavior depends on the mapping type and implementation; an old ARP cache entry can conceal a missing alias. Restore the explicit host route after the experiment if needed. The multi-VRF lab uses host routes specifically to avoid making the translation-scoping tests dependent on NAT alias behavior.

---
## Configuration Summary

| NAT type | Example configuration |
|---|---|
| Static inside source NAT | `ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE match-in-vrf` |
| Static inside source PAT | `ip nat inside source static tcp 10.1.1.5 23 7.7.7.50 2222 vrf BLUE match-in-vrf extendable` |
| Dynamic inside source NAT | `ip nat inside source list NAT_INSIDE pool BLUE-POOL vrf BLUE match-in-vrf` |
| Dynamic pool-based PAT | `ip nat inside source list NAT_INSIDE pool BLUE-POOL vrf BLUE match-in-vrf overload` |
| Dynamic interface PAT (without `match-in-vrf`) | `ip nat inside source list NAT_INSIDE interface Ethernet0/1 vrf BLUE overload` |
| Static outside source NAT | `ip nat outside source static 3.3.3.7 172.16.1.7 vrf BLUE match-in-vrf` |
| Static outside source PAT | `ip nat outside source static tcp 3.3.3.7 23 172.16.1.7 2323 vrf BLUE match-in-vrf extendable` |
| Dynamic outside source NAT | `ip nat outside source list NAT_OUTSIDE pool OUTSIDE-POOL vrf BLUE` |

These examples assume both NAT interfaces are assigned to BLUE and the relevant routing, pools, and ACLs are configured. Static inside source NAT also works without `match-in-vrf`, but uses a shared global-side translation namespace. The static, dynamic, and pool-based inside source examples with `match-in-vrf` provide per-VRF scoping. The examples are alternatives, not a configuration to apply all at once. See the outside source NAT section for the differences in documented syntax.

The classic `ip nat inside destination` command for rotary TCP load balancing has no explicit `vrf` or `match-in-vrf` option in the command reference. Do not assume it supports intra-VRF NAT in the same manner as inside source NAT.

To translate traffic between interfaces in **different** named VRFs, see [VRF-Aware Software Infrastructure (VASI) NAT](../vasi/overview.md).

---
## Key Points

- Intra-VRF NAT operates between NAT inside and outside interfaces in the same named VRF.
- The `match-in-vrf` keyword scopes both sides of an inside source mapping to the specified VRF. It is not required merely to perform intra-VRF static NAT or interface PAT.
- Without `match-in-vrf`, the global-side NAT translation namespace is shared across VRFs. This does not require forwarding through the GRT.
- For inside-to-outside traffic, the routing lookup in the inside VRF selects the egress interface. A static inside source NAT rule without `match-in-vrf` can therefore be used for VRF-to-global NAT or intra-VRF NAT, depending on the resolved NAT outside interface.
- An inside global address is not necessarily an address in the GRT.
- The VRF must have routes to the required destinations. Neither global next-hop resolution nor route leaking to the GRT is needed for intra-VRF forwarding.
- Both static and dynamic inside source NAT support `match-in-vrf`, including static PAT and dynamic pool-based PAT.
- Interface overload is supported for intra-VRF NAT without `match-in-vrf`. The combination of interface overload and `match-in-vrf` is not supported; use a pool for per-VRF global-side scoping.
- Static outside source NAT and PAT have documented `match-in-vrf` forms; dynamic outside source NAT uses the `vrf` keyword without `match-in-vrf`.
- Identical static mappings across VRFs are rejected without `match-in-vrf` and accepted with it.
- Without `match-in-vrf`, PAT remaps protocol identifiers as necessary to avoid inter-VRF translation collisions. With `match-in-vrf`, identical extended translations can coexist in different VRFs.

---
## References

- [Cisco IOS XE 17.x IP Addressing Configuration Guide: Match-in-VRF Support for NAT](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_iadnat-match-vrf.html)
- [Cisco IOS IP Addressing Services Command Reference: ip nat inside source and ip nat outside source](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr/command/ipaddr-cr-book/ipaddr-i3.html)
- [Cisco IOS XE 17.x IP Addressing Configuration Guide: Information About Stateless Static NAT](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_stateless_static_nat.html) (VRF-aware static address and port mapping syntax)
- [Cisco: Network Address Translation (NAT) Frequently Asked Questions](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/26704-nat-faq-00.html)
