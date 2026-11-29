# 4.5.d (iv) VRF-Aware NAT, PAT

**VRF-aware NAT** extends traditional NAT by associating address translations with a Virtual Routing and Forwarding (VRF) instance. It allows a router to translate traffic from networks that use separate routing tables, even when those networks use overlapping IPv4 addresses.

VRF-aware NAT can be used with static NAT, dynamic NAT, and PAT. Common applications include:

- Providing Internet access to multiple VRFs through a shared outside interface.
- Providing access to shared services in the global routing table.
- Distinguishing hosts with identical IPv4 addresses in different VRFs.
- Translating addresses between networks within the same VRF.

VRF-aware NAT does not replace routing. The router must still have the appropriate forwarding information to deliver traffic in both directions.

For a review of VRFs and their routing tables, see [1.2.d VRF-Lite](../../../../network-infrastructure/routing-concepts/vrf-lite/overview.md).

---
## NAT Routing Domains

Traditional NAT operates between inside and outside interfaces in the global routing table (GRT). VRF-aware NAT introduces additional possibilities.

| NAT model | NAT inside interface | NAT outside interface | Inside source NAT keywords |
|---|---|---|---|
| Traditional NAT | GRT | GRT | Neither `vrf` nor `match-in-vrf` |
| VRF-to-global NAT | Named VRF | GRT | `vrf <name>` |
| Intra-VRF NAT | Named VRF | Same named VRF | `vrf <name>`; add `match-in-vrf` for per-VRF global-side translation scoping |
| Inter-VRF NAT using VASI | One VRF | Another VRF, via a VASI pair | Depends on where NAT is performed |

The terms **inside** and **outside** still identify NAT interface roles, not routing domains. An outside interface does not necessarily belong to the GRT.

Similarly, the term **inside global address** refers to the translated representation of an inside host as seen from the outside network. It does not necessarily mean an address in the global routing table.

### The `vrf` Keyword

The `vrf` keyword in an inside source NAT statement associates the rule with the specified inside VRF. For example:

```text
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE
```

This rule associates the inside local address `10.1.1.5` with VRF BLUE. A host using the same inside local address in another VRF does not match this rule. Without `match-in-vrf`, the inside global address `7.7.7.50` belongs to the shared global-side NAT translation space.

This is the usual configuration for VRF-to-global NAT, but it can also translate traffic between interfaces in BLUE. The interface VRF assignments and routing determine the forwarding path; the NAT rule does not, by itself, move the packet into the GRT.

### The `match-in-vrf` Keyword

The `match-in-vrf` keyword scopes both sides of an inside source NAT translation to the specified VRF. This allows separate VRFs to reuse identical translated addresses and even identical extended translations:

```text
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE match-in-vrf
```

Both the local-side and global-side translation spaces of this mapping are specific to VRF BLUE. Another VRF can use an identical mapping independently.

**`match-in-vrf` is not required merely to perform intra-VRF NAT.** Its purpose is to make the global-side translation space VRF-specific, rather than shared across VRFs.

| Property (inside source NAT) | `vrf BLUE` | `vrf BLUE match-in-vrf` |
|---|---|---|
| Local-side translation scope | BLUE | BLUE |
| Global-side translation scope | Shared | BLUE |
| VRF-to-global NAT | Supported | Not intended |
| Intra-VRF static NAT | Supported | Supported |
| Identical static mappings in multiple VRFs | Rejected | Supported |
| Identical extended translations in multiple VRFs | Collision must be avoided | Supported |
| Intra-VRF interface PAT | Supported | Not supported |

The global-side NAT translation space is not the same thing as the GRT. A translation can use the shared space while packets are forwarded entirely within a named VRF. The distinctions above are demonstrated by the lab results later on this page.

---
## Lab Topology

The following topology extends the lab used in the previous NAT sections by introducing a second inside network with overlapping IPv4 addresses.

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

The inside hosts use the same IP address and default gateway. Their networks are separate Layer 2 segments, and Local_Router maintains separate routing tables for them.

Basic configuration on Local_Router:

```text
Local_Router(config)# vrf definition BLUE
Local_Router(config-vrf)# address-family ipv4
Local_Router(config-vrf-af)# exit-address-family
Local_Router(config-vrf)# exit
!
Local_Router(config)# vrf definition RED
Local_Router(config-vrf)# address-family ipv4
Local_Router(config-vrf-af)# exit-address-family
Local_Router(config-vrf)# exit
!
Local_Router(config)# interface Ethernet0/0
Local_Router(config-if)# vrf forwarding BLUE
Local_Router(config-if)# ip address 10.1.1.1 255.255.255.0
Local_Router(config-if)# ip nat inside
Local_Router(config-if)# no shutdown
!
Local_Router(config)# interface Ethernet0/2
Local_Router(config-if)# vrf forwarding RED
Local_Router(config-if)# ip address 10.1.1.1 255.255.255.0
Local_Router(config-if)# ip nat inside
Local_Router(config-if)# no shutdown
!
Local_Router(config)# interface Ethernet0/1
Local_Router(config-if)# ip address 7.7.7.2 255.255.255.0
Local_Router(config-if)# ip nat outside
Local_Router(config-if)# no shutdown
!
Local_Router(config)# ip route 0.0.0.0 0.0.0.0 7.7.7.1
Local_Router(config)# ip route vrf BLUE 0.0.0.0 0.0.0.0 7.7.7.1 global
Local_Router(config)# ip route vrf RED 0.0.0.0 0.0.0.0 7.7.7.1 global
```

Configure `vrf forwarding` before assigning an IP address to an interface. Changing its VRF removes its existing IPv4 address configuration.

The `global` keyword in each VRF static route instructs Local_Router to resolve the next-hop address (`7.7.7.1`) using the GRT. The default route itself is installed in the specified VRF, not the GRT.

Remote_Host_7 uses `3.3.3.1` as its default gateway. ISP1 has connected routes to `7.7.7.0/24` and `3.3.3.0/24`.

**The NAT examples below are alternatives.** Remove previous NAT rules and clear dynamic translations as necessary before testing another configuration.

---
## VRF-to-Global NAT and PAT

VRF-to-global NAT allows hosts in one or more VRFs to communicate with an outside network in the GRT.

### Static NAT

Configure a separate mapping for each inside host:

```text
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.60 vrf RED
```

Although both hosts have the same inside local address, their VRFs distinguish them.

| VRF | Inside local | Inside global |
|---|---|---|
| BLUE | `10.1.1.5` | `7.7.7.50` |
| RED | `10.1.1.5` | `7.7.7.60` |

Remote_Host_7 sees two distinct source addresses. It can also initiate connections to either inside host using the corresponding inside global address, assuming routing, ARP, and any security policies permit the traffic.

### Dynamic NAT and PAT

Dynamic NAT uses the same VRF association. The following example assigns a separate address pool to each VRF:

```text
Local_Router(config)# access-list 10 permit 10.1.1.0 0.0.0.255
Local_Router(config)# ip nat pool BLUE-POOL 7.7.7.50 7.7.7.59 prefix-length 24
Local_Router(config)# ip nat pool RED-POOL 7.7.7.60 7.7.7.69 prefix-length 24
Local_Router(config)# ip nat inside source list 10 pool BLUE-POOL vrf BLUE
Local_Router(config)# ip nat inside source list 10 pool RED-POOL vrf RED
```

Both mappings can reference the same ACL because the VRF association distinguishes the inside networks. Adding `overload` to a mapping enables PAT using its pool.

Alternatively, both VRFs can share the address of the same outside interface using interface PAT:

```text
Local_Router(config)# access-list 10 permit 10.1.1.0 0.0.0.255
Local_Router(config)# ip nat inside source list 10 interface Ethernet0/1 vrf BLUE overload
Local_Router(config)# ip nat inside source list 10 interface Ethernet0/1 vrf RED overload
```

The inside global address is `7.7.7.2` for both VRFs. The PAT translations distinguish concurrent flows that would otherwise have identical addresses and ports.

### Packet Flow

Consider LH5-BLUE initiating a TCP connection to Remote_Host_7 using the static mapping to `7.7.7.50`:

| Direction | Operation | Source | Destination | Routing context |
|---|---|---|---|---|
| Outbound | Before NAT | `10.1.1.5` | `3.3.3.7` | BLUE |
| Outbound | After NAT | `7.7.7.50` | `3.3.3.7` | GRT |
| Inbound | Before NAT | `3.3.3.7` | `7.7.7.50` | GRT |
| Inbound | After NAT | `3.3.3.7` | `10.1.1.5` | BLUE |

Inside-to-outside routing selects the outside forwarding path before source translation. In the reverse direction, the NAT mapping identifies the inside local address and its VRF, allowing the router to forward the translated packet using the correct routing table.

There is no need to leak both overlapping inside prefixes into the GRT. The outside network only needs reachability to the inside global addresses, and NAT provides the association with the appropriate inside VRF for return traffic.

See [VRF-to-Global NAT and PAT](vrf-to-global.md) for detailed configuration and verification.

---
## Intra-VRF NAT

**Intra-VRF NAT** translates traffic between NAT inside and NAT outside interfaces that belong to the same VRF.

```text
                        VRF BLUE
     Inside network                         Outside network
       10.1.1.0/24       Local_Router         7.7.7.0/24
            |           +------------+              |
            +----------- E0/0    E0/1 -------------+
                         inside  outside
```

Unlike VRF-to-global NAT, intra-VRF NAT does not require forwarding traffic into the GRT.

To adapt the previous lab to intra-VRF NAT in BLUE, remove the previous NAT rules, move E0/1 into BLUE, and replace the VRF-to-global default route with a VRF-local default route:

```text
Local_Router(config)# no ip route vrf BLUE 0.0.0.0 0.0.0.0 7.7.7.1 global
Local_Router(config)# no ip route 0.0.0.0 0.0.0.0 7.7.7.1
Local_Router(config)# interface Ethernet0/1
Local_Router(config-if)# vrf forwarding BLUE
Local_Router(config-if)# ip address 7.7.7.2 255.255.255.0
Local_Router(config-if)# ip nat outside
Local_Router(config-if)# exit
Local_Router(config)# ip route vrf BLUE 0.0.0.0 0.0.0.0 7.7.7.1
```

The RED network is not used in this example. Its previous default route via the GRT no longer provides the intended outside connectivity.

Configure a static inside source mapping:

```text
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE match-in-vrf
```

The following alternative also performs intra-VRF static NAT:

```text
Local_Router(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE
```

Both configurations can translate traffic between the inside and outside interfaces in BLUE. They differ in how the global side of the translation is scoped. Remove one rule before configuring the other.

Alternatively, configure dynamic NAT or pool-based PAT. For example:

```text
Local_Router(config)# access-list 10 permit 10.1.1.0 0.0.0.255
Local_Router(config)# ip nat pool BLUE-POOL 7.7.7.50 7.7.7.59 prefix-length 24
Local_Router(config)# ip nat inside source list 10 pool BLUE-POOL vrf BLUE match-in-vrf overload
```

With `match-in-vrf`, the inside local and inside global addresses are both scoped to BLUE for NAT purposes. Route lookups for both directions are performed within BLUE.

**Restriction:** Cisco IOS XE's Match-in-VRF feature does not support interface overload. Use pool-based PAT when VRF-specific global-side scoping is required.

However, interface PAT between interfaces in the same VRF works without `match-in-vrf`:

```text
Local_Router(config)# ip nat inside source list 10 interface Ethernet0/1 vrf BLUE overload
```

This is still intra-VRF NAT because both interfaces belong to BLUE. The restriction applies to the Match-in-VRF feature, not to intra-VRF NAT itself. Without `match-in-vrf`, protocol identifiers may need to be remapped to avoid collisions with translations associated with other VRFs.

Cisco describes match-in-VRF functionality as implicit for outside source NAT rules in its Match-in-VRF configuration guide. However, the command reference also lists an explicit `match-in-vrf` option for certain static outside source mappings. When a translation combines inside and outside mappings, Cisco states that the inside mapping determines the match-in-VRF behavior. The examples and lab results on this page focus on inside source NAT.

See [Intra-VRF NAT and match-in-vrf](match-in-vrf.md) for detailed configuration and operation.

---
## Overlapping Addresses Across VRFs

VRFs allow identical IPv4 prefixes to exist in independent routing domains. VRF-aware NAT extends that separation to translation state.

There are two important cases:

### Overlapping Inside Local Addresses

Two VRFs can contain a host with the same IP address. In a VRF-to-global NAT design, the NAT router must make their translated traffic distinguishable in the shared outside address space.

- Static one-to-one NAT can assign each host a different inside global address.
- Dynamic NAT can assign distinct inside global addresses from address pools.
- PAT can use a shared inside global address while distinguishing translations using protocol-specific identifiers and the relevant flow information.

For static one-to-one mappings, do not assign the same inside global address to two overlapping hosts that share the same outside routing domain. An incoming packet addressed to that global IP would not identify which host should receive it.

### Overlapping Inside Global Addresses

Separate outside networks can use overlapping addresses, but separate routing tables alone do not guarantee separate NAT translation spaces. For inside source NAT, use `match-in-vrf` to isolate the global side of the translations by VRF.

The following lab demonstrates the distinction. It uses two independent inside/outside interface pairs on R1, with identical addressing in BLUE and RED:

```text
                          R1
                       +------+
BLUE LH 10.1.1.5 ------ Gi1  Gi2 ------ RH 7.7.7.1  BLUE
                       |      |
RED  LH 10.1.1.5 ------ Gi3  Gi4 ------ RH 7.7.7.1  RED
                       +------+
```

| R1 interface | VRF | Address | NAT role |
|---|---|---|---|
| Gi1 | BLUE | `10.1.1.1/24` | Inside |
| Gi2 | BLUE | `7.7.7.2/24` | Outside |
| Gi3 | RED | `10.1.1.1/24` | Inside |
| Gi4 | RED | `7.7.7.2/24` | Outside |

Each LAN is a separate Layer 2 network. The inside hosts use `10.1.1.1` as their default gateway. Configure a host route to `7.7.7.50/32` via `7.7.7.2` on each outside host to avoid dependence on NAT aliases when testing that translated address. No route leaking is needed.

#### Static NAT Without and With `match-in-vrf`

Without `match-in-vrf`, IOS XE rejects the second identical static mapping, even though RED and BLUE are separate VRFs:

```text
R1(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE
R1(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf RED
%NAT: similar static entry (10.1.1.5 -> 7.7.7.50) in table_id 1 already exists
```

Remove the BLUE mapping and configure both mappings with `match-in-vrf`:

```text
R1(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf BLUE match-in-vrf
R1(config)# ip nat inside source static 10.1.1.5 7.7.7.50 vrf RED match-in-vrf
```

Both commands are accepted. The global side is now scoped to each VRF, so the identical static mappings can coexist. This is consistent with Cisco's [NAT FAQ](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/26704-nat-faq-00.html).

#### PAT Without `match-in-vrf`: Shared Global-Side Translation Space

After removing the static rules, configure interface PAT:

```text
ip access-list standard NAT-BLUE
 permit 10.1.1.0 0.0.0.255
!
ip nat inside source list NAT-BLUE interface GigabitEthernet2 vrf BLUE overload
ip nat inside source list NAT-BLUE interface GigabitEthernet4 vrf RED overload
```

Both VRFs can use `7.7.7.2` as the inside global address. However, when the inside hosts send pings to `7.7.7.1` using the same ICMP identifier (7), the NAT translations are:

```text
R1# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
icmp 7.7.7.2:7             10.1.1.5:7            7.7.7.1:7             7.7.7.1:7
icmp 7.7.7.2:1             10.1.1.5:7            7.7.7.1:7             7.7.7.1:1
Total number of translations: 2
```

PAT remaps the second ICMP identifier from 7 to 1 to avoid a collision in the shared global-side NAT translation space, even though the outside interfaces belong to different VRFs. Thus, overlapping inside global PAT addresses are possible without `match-in-vrf`, but the extended translations must remain distinguishable on the global side.

#### PAT With `match-in-vrf`: Separate Global-Side Translation Spaces

Stop traffic, clear the dynamic translations, and replace the interface PAT rules with pool-based PAT using `match-in-vrf`:

```text
ip nat pool BLUE-POOL 7.7.7.50 7.7.7.50 prefix-length 24
ip nat pool RED-POOL 7.7.7.50 7.7.7.50 prefix-length 24
!
ip nat inside source list NAT-BLUE pool BLUE-POOL vrf BLUE match-in-vrf overload
ip nat inside source list NAT-BLUE pool RED-POOL vrf RED match-in-vrf overload
```

Both pools contain the same inside global address. When the inside hosts send pings to `7.7.7.1` using the same ICMP identifier (8), the NAT translations are:

```text
R1# show ip nat translations
Pro  Inside global         Inside local          Outside local         Outside global
icmp 7.7.7.50:8            10.1.1.5:8            7.7.7.1:8             7.7.7.1:8
icmp 7.7.7.50:8            10.1.1.5:8            7.7.7.1:8             7.7.7.1:8
Total number of translations: 2
```

All four address fields and ICMP identifiers are identical. The entries are nevertheless distinct, as shown by the relevant fields from the verbose output:

```text
R1# show ip nat translations verbose
...
  RuleID : 6
  Mac-Address: 0000.0000.0000    Input-IDB: GigabitEthernet3
  VRF: RED,  entry-id: 0xe93196c0, use_count:1
  ...
  Output-IDB: GigabitEthernet4
...
  RuleID : 5
  Mac-Address: 0000.0000.0000    Input-IDB: GigabitEthernet1
  VRF: BLUE,  entry-id: 0xe9319580, use_count:1
  ...
  Output-IDB: GigabitEthernet2
```

The VRF distinguishes the global-side translations, so PAT does not need to change either ICMP identifier to resolve an inter-VRF collision. PAT can still remap identifiers to resolve collisions within a single VRF.

**The distinction is translation scoping, not simply whether traffic is forwarded within a VRF or between a VRF and the GRT.**

See [Overlapping Addresses Across VRFs](overlapping-addresses.md) for configuration examples involving overlapping inside and outside address spaces.

---
## ARP and Return Reachability

The VRF association of a mapping affects NAT rule selection and the scope of translated addresses. For inside source NAT, `match-in-vrf` also permits the inside global address to be associated with the named VRF for applicable NAT alias and ARP behavior.

| Inside source NAT model | Routing domain for inside global IP aliases and associated ARP entries, when created |
|---|---|
| Traditional NAT | GRT |
| VRF-to-global NAT | GRT |
| Intra-VRF NAT (`match-in-vrf`) | Specified VRF |

The table describes the conventional alias scoping of these NAT models. It does not imply that intra-VRF NAT without `match-in-vrf` requires the GRT as a forwarding path. Use explicit upstream routes if testing without relying on alias behavior.

As with traditional NAT, an outside device must be able to deliver packets for the inside global address to the NAT router.

In the lab, `7.7.7.50` is on ISP1's directly connected subnet. ISP1 normally uses ARP to resolve it. For the static NAT example, the NAT router can respond using its NAT IP alias. Alternatively, an explicit route can direct ISP1 to the actual outside interface address of Local_Router:

```text
ISP1(config)# ip route 7.7.7.50 255.255.255.255 7.7.7.2
```

When a translated prefix is not on the outside link, configure upstream routing toward the NAT router as appropriate.

For interface PAT, the translated address is already assigned to the outside interface; no separate NAT address alias is required.

---
## VRF-Aware NAT vs. VASI NAT

VRF-to-global NAT and intra-VRF NAT do not by themselves provide a general-purpose translation path between two different named VRFs.

**VRF-Aware Software Infrastructure (VASI)** uses paired virtual interfaces to create a forwarding path between routing domains. NAT can be applied on the appropriate side of the VASI pair, allowing traffic to be translated as part of an inter-VRF forwarding design.

VASI and its NAT applications are covered separately in [4.5.d (v) VRF-Aware Software Infrastructure (VASI) NAT](../vasi/overview.md).

---
## Key Points

- VRF-aware NAT associates translation rules and state with a VRF, allowing inside local addresses to overlap.
- `vrf <name>` in an inside source NAT rule identifies the inside VRF, whether traffic exits through the GRT or the same VRF.
- `match-in-vrf` scopes both sides of the translation to the specified VRF. It is not required merely to perform intra-VRF NAT.
- The term inside global does not necessarily refer to an address in the GRT.
- The `global` keyword in a VRF static route resolves its next hop using the GRT.
- VRF-to-global PAT can use a shared global outside interface address.
- Without `match-in-vrf`, identical static mappings across VRFs are rejected, and PAT remaps protocol identifiers as needed to avoid global-side translation collisions.
- With `match-in-vrf`, identical static mappings and extended translations can coexist in different VRFs.
- The Match-in-VRF feature does not support interface overload; use pool-based PAT for VRF-specific global-side scoping. Intra-VRF interface PAT works without `match-in-vrf`.
- NAT does not eliminate the need for routing, ARP resolution, or return reachability.
- VASI provides an additional mechanism for NAT designs involving different named VRFs.

---
## References

- [Cisco IOS XE 17.x: Configuring NAT for IP Address Conservation](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_iadnat-addr-consv-xe.html)
- [Cisco IOS XE 17.x: Match-in-VRF Support for NAT](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_iadnat-match-vrf.html)
- [Cisco IOS XE: Integrating NAT with MPLS VPNs](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_nat/configuration/xe-16-7/nat-xe-16-7-book/iadnat-mpls-vpn.html)
- [Cisco: Configure VRF-Aware Software Infrastructure NAT on IOS XE](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/200255-Configure-VRF-Aware-Software-Infrastruct.html)

- [Cisco: Network Address Translation (NAT) Frequently Asked Questions](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/26704-nat-faq-00.html)
- [Cisco IOS IP Addressing Services Command Reference: NAT Commands](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr/command/ipaddr-cr-book/ipaddr-i3.html)
