# VASI NAT Packet Flow and Interface Roles

VASI provides an internal Layer 3 forwarding path between two routing contexts on the same router.

When implementing inter-VRF NAT using VASI, NAT can be performed:

- Before the packet crosses the VASI pair.
- After the packet crosses the VASI pair.

The placement of NAT determines:

- Which interfaces are configured as NAT inside and outside.
- Which VRF is specified in the NAT statement.
- Which addresses are present in packets crossing the VASI pair.
- Which routes are required in each VRF.

Understanding the packet flow in both directions is essential for configuring and troubleshooting VASI NAT.

## Lab Topology

The following topology is used throughout this section.

```text
                              R1
              VRF_A                         VRF_B
       +------------------------+------------------------+
       |                        |                        |
R2 ----G2---- Vasileft100 <--------> Vasiright100 ----G3---- R3
       |                        |                        |
       +------------------------+------------------------+

R2-R1: 10.1.2.0/24
R3-R1: 10.1.3.0/24
VASI:  172.16.100.0/30

R2 Lo0: 2.2.2.2/32
R3 Lo0: 3.3.3.3/32
```

R1 is a CSR1000v router. R2 and R3 are IOL routers.

Only R1 needs to support VASI interfaces.

### IP Addressing

| Device | Interface | IP Address | Routing Context |
| --- | --- | --- | --- |
| R1 | GigabitEthernet2 | 10.1.2.1/24 | VRF_A |
| R1 | GigabitEthernet3 | 10.1.3.1/24 | VRF_B |
| R1 | Vasileft100 | 172.16.100.1/30 | VRF_A |
| R1 | Vasiright100 | 172.16.100.2/30 | VRF_B |
| R2 | Ethernet0/0 | 10.1.2.2/24 | Global |
| R2 | Loopback0 | 2.2.2.2/32 | Global |
| R3 | Ethernet0/0 | 10.1.3.3/24 | Global |
| R3 | Loopback0 | 3.3.3.3/32 | Global |

### Initial Configuration

R1:

```text
vrf definition VRF_A
 address-family ipv4
 exit-address-family
!
vrf definition VRF_B
 address-family ipv4
 exit-address-family
!
interface GigabitEthernet2
 vrf forwarding VRF_A
 ip address 10.1.2.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet3
 vrf forwarding VRF_B
 ip address 10.1.3.1 255.255.255.0
 no shutdown
!
interface Vasileft100
 vrf forwarding VRF_A
 ip address 172.16.100.1 255.255.255.252
 no shutdown
!
interface Vasiright100
 vrf forwarding VRF_B
 ip address 172.16.100.2 255.255.255.252
 no shutdown
!
ip route vrf VRF_A 2.2.2.2 255.255.255.255 10.1.2.2
ip route vrf VRF_B 3.3.3.3 255.255.255.255 10.1.3.3
```

R2:

```text
interface Ethernet0/0
 ip address 10.1.2.2 255.255.255.0
 no shutdown
!
interface Loopback0
 ip address 2.2.2.2 255.255.255.255
!
ip route 0.0.0.0 0.0.0.0 10.1.2.1
```

R3:

```text
interface Ethernet0/0
 ip address 10.1.3.3 255.255.255.0
 no shutdown
!
interface Loopback0
 ip address 3.3.3.3 255.255.255.255
!
ip route 0.0.0.0 0.0.0.0 10.1.3.1
```

The initial configuration does not include NAT or routes directing traffic through the VASI pair.

## Packet Flow Without NAT

Before introducing NAT, consider how R1 forwards a packet from R2 to R3 using VASI.

Configure the following static routes:

```text
R1(config)# ip route vrf VRF_A 3.3.3.3 255.255.255.255 Vasileft100 172.16.100.2
R1(config)# ip route vrf VRF_B 2.2.2.2 255.255.255.255 Vasiright100 172.16.100.1
```

Generate traffic from R2:

```text
R2# ping 3.3.3.3 source 2.2.2.2
```

The packet follows this path:

```text
R2
 |
 v
G2              Ingress: VRF_A
 |
 | VRF_A forwarding lookup
 | TTL decremented
 v
Vasileft100     Egress: VRF_A
 |
 | Internal VASI forwarding
 v
Vasiright100    Ingress: VRF_B
 |
 | VRF_B forwarding lookup
 | TTL decremented
 v
G3              Egress: VRF_B
 |
 v
R3
```

Although there is only one physical router between R2 and R3, R1 performs two forwarding lookups:

1. A lookup in `VRF_A` to forward the packet out `Vasileft100`.
2. A lookup in `VRF_B` to forward the packet out `GigabitEthernet3`.

The packet's TTL is decremented during each forwarding operation.

For example, if a packet arrives at R1 with a TTL of 255:

| Location | TTL |
| --- | --- |
| Ingress G2 | 255 |
| Egress Vasileft100 | 254 |
| Ingress Vasiright100 | 254 |
| Egress G3 | 253 |

**VASI allows a single physical router to behave like two interconnected logical routers.**

This is a useful mental model when analyzing VASI NAT.

## NAT Addressing

For the NAT exercises, R2's Loopback0 address is translated to `198.51.100.2` when communicating with R3.

| NAT Address Type | Address |
| --- | --- |
| Inside local | 2.2.2.2 |
| Inside global | 198.51.100.2 |
| Outside local | 3.3.3.3 |
| Outside global | 3.3.3.3 |

Only the inside address is translated.

The inside global address belongs to a separate subnet that is not directly connected to R3.

R3's default route ensures that packets destined for `198.51.100.2` are forwarded to R1.

This avoids the need for R3 to resolve the inside global address using ARP.

## NAT Interface Roles

VASI interfaces can be configured as either:

- `ip nat inside`
- `ip nat outside`

Alternatively, they can have no NAT role.

The interface names `Vasileft` and `Vasiright` do not determine their NAT roles.

For example, `Vasileft100` is not inherently a NAT inside interface simply because it is on the left side of the topology.

For the single-sided NAT designs covered in this section, both NAT interfaces belong to the same VRF.

The VASI pair handles the transition between VRFs independently of NAT.

### NAT Before VASI

```text
                 VRF_A                  VRF_B

R2 --- G2 --- Vasileft100 --- Vasiright100 --- G3 --- R3
        |          |
      inside     outside
        |__________|
             NAT
```

NAT is performed in `VRF_A`.

### NAT After VASI

```text
                 VRF_A                  VRF_B

R2 --- G2 --- Vasileft100 --- Vasiright100 --- G3 --- R3
                                   |          |
                                 inside     outside
                                   |__________|
                                        NAT
```

NAT is performed in `VRF_B`.

## Scenario 1: NAT Before Crossing VASI

In this design, R1 translates the source address before forwarding the packet from `VRF_A` to `VRF_B`.

### Interface Roles

| Interface | VRF | NAT Role |
| --- | --- | --- |
| GigabitEthernet2 | VRF_A | Inside |
| Vasileft100 | VRF_A | Outside |
| Vasiright100 | VRF_B | None |
| GigabitEthernet3 | VRF_B | None |

Configure the NAT interface roles:

```text
R1(config)# interface GigabitEthernet2
R1(config-if)# ip nat inside
R1(config-if)# interface Vasileft100
R1(config-if)# ip nat outside
```

Configure static inside source NAT in `VRF_A`:

```text
R1(config)# ip nat inside source static 2.2.2.2 198.51.100.2 vrf VRF_A
```

The translation is associated with `VRF_A` because that is where NAT occurs.

### Routing Requirements

The forward route in `VRF_A` points toward R3's original address:

```text
R1(config)# ip route vrf VRF_A 3.3.3.3 255.255.255.255 Vasileft100 172.16.100.2
```

The return route in `VRF_B` must point toward R2's inside global address.

If the untranslated return route from the previous exercise is still configured, remove it:

```text
R1(config)# no ip route vrf VRF_B 2.2.2.2 255.255.255.255 Vasiright100 172.16.100.1
```

Configure the translated return route:

```text
R1(config)# ip route vrf VRF_B 198.51.100.2 255.255.255.255 Vasiright100 172.16.100.1
```

`VRF_B` does not require a route to `2.2.2.2` for this translated flow.

### Inside-to-Outside Packet Flow

Generate the following traffic:

```text
R2# ping 3.3.3.3 source 2.2.2.2
```

The original packet contains:

```text
SRC: 2.2.2.2
DST: 3.3.3.3
```

R1 processes the packet as follows:

```text
R2
 |
 | SRC: 2.2.2.2
 | DST: 3.3.3.3
 v
G2 (NAT inside)
 |
 | VRF_A lookup: 3.3.3.3
 | Egress: Vasileft100
 |
 | Source NAT:
 | 2.2.2.2 -> 198.51.100.2
 v
Vasileft100 (NAT outside)
 |
 | SRC: 198.51.100.2
 | DST: 3.3.3.3
 v
Vasiright100
 |
 | VRF_B lookup: 3.3.3.3
 | Egress: G3
 v
G3
 |
 | SRC: 198.51.100.2
 | DST: 3.3.3.3
 v
R3
```

For inside-to-outside traffic, the routing lookup precedes source translation.

R1 first determines that the packet must be forwarded out `Vasileft100`. Because the ingress interface is NAT inside and the egress interface is NAT outside, source NAT is performed.

The packet enters `VRF_B` with its translated source address.

### Outside-to-Inside Packet Flow

R3 generates an ICMP Echo Reply:

```text
SRC: 3.3.3.3
DST: 198.51.100.2
```

R1 processes the reply as follows:

```text
R3
 |
 | SRC: 3.3.3.3
 | DST: 198.51.100.2
 v
G3
 |
 | VRF_B lookup: 198.51.100.2
 | Egress: Vasiright100
 v
Vasiright100
 |
 | SRC: 3.3.3.3
 | DST: 198.51.100.2
 v
Vasileft100 (NAT outside)
 |
 | Reverse NAT:
 | 198.51.100.2 -> 2.2.2.2
 |
 | VRF_A lookup: 2.2.2.2
 | Egress: G2
 v
G2 (NAT inside)
 |
 | SRC: 3.3.3.3
 | DST: 2.2.2.2
 v
R2
```

For outside-to-inside traffic, destination translation precedes the routing lookup in the VRF performing NAT.

However, R1 must first route the untranslated reply through `VRF_B` to reach the NAT outside interface in `VRF_A`.

This is why `VRF_B` requires a route to `198.51.100.2`.

### Packet Address Summary

The following table shows the addresses present in each direction.

| Location | Direction | Source | Destination |
| --- | --- | --- | --- |
| R2 to R1 | Forward | 2.2.2.2 | 3.3.3.3 |
| Vasileft to Vasiright | Forward | 198.51.100.2 | 3.3.3.3 |
| R1 to R3 | Forward | 198.51.100.2 | 3.3.3.3 |
| R3 to R1 | Return | 3.3.3.3 | 198.51.100.2 |
| Vasiright to Vasileft | Return | 3.3.3.3 | 198.51.100.2 |
| R1 to R2 | Return | 3.3.3.3 | 2.2.2.2 |

**The VASI pair carries packets containing the inside global address in both directions.**

### Verification

Verify the translation in `VRF_A`:

```text
R1# show ip nat translations vrf VRF_A
Pro  Inside global         Inside local          Outside local         Outside global
---  198.51.100.2          2.2.2.2               ---                   ---
icmp 198.51.100.2:1        2.2.2.2:1             3.3.3.3:1             3.3.3.3:1
Total number of translations: 2
```

Verify the route toward the inside global address in `VRF_B`:

```text
R1# show ip route vrf VRF_B 198.51.100.2

Routing Table: VRF_B
Routing entry for 198.51.100.2/32
  Known via "static", distance 1, metric 0
  Routing Descriptor Blocks:
  * 172.16.100.1, via vasiright100
      Route metric is 0, traffic share count is 1

R1# show ip cef vrf VRF_B 198.51.100.2  
198.51.100.2/32
  nexthop 172.16.100.1 vasiright100
```

## Scenario 2: NAT After Crossing VASI

In this design, the packet crosses the VASI pair before its source address is translated.

NAT is performed entirely within `VRF_B`.

### Remove the Previous NAT Configuration

Clear any active dynamic or protocol-specific translations:

```text
R1# clear ip nat translation *
```

Remove the previous static NAT statement:

```text
R1(config)# no ip nat inside source static 2.2.2.2 198.51.100.2 vrf VRF_A
```

Remove the NAT interface roles from `VRF_A`:

```text
R1(config)# interface GigabitEthernet2
R1(config-if)# no ip nat inside
R1(config-if)# interface Vasileft100
R1(config-if)# no ip nat outside
```

Remove the return route to the inside global address:

```text
R1(config)# no ip route vrf VRF_B 198.51.100.2 255.255.255.255 Vasiright100 172.16.100.1
```

### Interface Roles

| Interface | VRF | NAT Role |
| --- | --- | --- |
| GigabitEthernet2 | VRF_A | None |
| Vasileft100 | VRF_A | None |
| Vasiright100 | VRF_B | Inside |
| GigabitEthernet3 | VRF_B | Outside |

Configure the new NAT interface roles:

```text
R1(config)# interface Vasiright100
R1(config-if)# ip nat inside
R1(config-if)# interface GigabitEthernet3
R1(config-if)# ip nat outside
```

Configure static inside source NAT in `VRF_B`:

```text
R1(config)# ip nat inside source static 2.2.2.2 198.51.100.2 vrf VRF_B
```

Although R2 is connected to `VRF_A`, the NAT statement specifies `VRF_B`.

**The VRF specified in the NAT statement identifies the NAT context, not necessarily the routing context to which the original inside host is connected.**

### Routing Requirements

The forward route in `VRF_A` remains unchanged:

```text
R1(config)# ip route vrf VRF_A 3.3.3.3 255.255.255.255 Vasileft100 172.16.100.2
```

However, the return route in `VRF_B` must now point toward the inside local address:

```text
R1(config)# ip route vrf VRF_B 2.2.2.2 255.255.255.255 Vasiright100 172.16.100.1
```

Reverse NAT is performed before the return packet crosses the VASI pair.

Therefore, the explicit return route toward VASI must match `2.2.2.2`, not `198.51.100.2`.

### Inside-to-Outside Packet Flow

Generate the same traffic from R2:

```text
R2# ping 3.3.3.3 source 2.2.2.2
```

R1 processes the packet as follows:

```text
R2
 |
 | SRC: 2.2.2.2
 | DST: 3.3.3.3
 v
G2
 |
 | VRF_A lookup: 3.3.3.3
 | Egress: Vasileft100
 v
Vasileft100
 |
 | SRC: 2.2.2.2
 | DST: 3.3.3.3
 v
Vasiright100 (NAT inside)
 |
 | VRF_B lookup: 3.3.3.3
 | Egress: G3
 |
 | Source NAT:
 | 2.2.2.2 -> 198.51.100.2
 v
G3 (NAT outside)
 |
 | SRC: 198.51.100.2
 | DST: 3.3.3.3
 v
R3
```

No translation occurs in `VRF_A`.

When the packet enters `Vasiright100`, it is processed as an inside packet in `VRF_B`.

R1 performs the forwarding lookup in `VRF_B`, selects `GigabitEthernet3`, and performs source NAT.

R3 receives the same translated packet as in Scenario 1.

### Outside-to-Inside Packet Flow

R3 generates an ICMP Echo Reply:

```text
SRC: 3.3.3.3
DST: 198.51.100.2
```

R1 processes the reply as follows:

```text
R3
 |
 | SRC: 3.3.3.3
 | DST: 198.51.100.2
 v
G3 (NAT outside)
 |
 | Reverse NAT:
 | 198.51.100.2 -> 2.2.2.2
 |
 | VRF_B lookup: 2.2.2.2
 | Egress: Vasiright100
 v
Vasiright100 (NAT inside)
 |
 | SRC: 3.3.3.3
 | DST: 2.2.2.2
 v
Vasileft100
 |
 | VRF_A lookup: 2.2.2.2
 | Egress: G2
 v
G2
 |
 | SRC: 3.3.3.3
 | DST: 2.2.2.2
 v
R2
```

Because the packet enters a NAT outside interface immediately upon arriving at R1, reverse NAT is performed before the first forwarding lookup.

Both forwarding lookups therefore use the inside local destination address.

### Packet Address Summary

| Location | Direction | Source | Destination |
| --- | --- | --- | --- |
| R2 to R1 | Forward | 2.2.2.2 | 3.3.3.3 |
| Vasileft to Vasiright | Forward | 2.2.2.2 | 3.3.3.3 |
| R1 to R3 | Forward | 198.51.100.2 | 3.3.3.3 |
| R3 to R1 | Return | 3.3.3.3 | 198.51.100.2 |
| Vasiright to Vasileft | Return | 3.3.3.3 | 2.2.2.2 |
| R1 to R2 | Return | 3.3.3.3 | 2.2.2.2 |

**The VASI pair carries packets containing the inside local address in both directions.**

### Verification

Verify the translation in `VRF_B`:

```text
R1# show ip nat translations 
Pro  Inside global         Inside local          Outside local         Outside global
---  198.51.100.2          2.2.2.2               ---                   ---
icmp 198.51.100.2:2        2.2.2.2:2             3.3.3.3:2             3.3.3.3:2
Total number of translations: 2
```

Verify the route toward the inside local address in both VRFs:

```text
R1# show ip route vrf VRF_B 2.2.2.2

Routing Table: VRF_B
Routing entry for 2.2.2.2/32
  Known via "static", distance 1, metric 0
  Routing Descriptor Blocks:
  * 172.16.100.1, via vasiright100
      Route metric is 0, traffic share count is 1

R1# show ip route vrf VRF_A 2.2.2.2

Routing Table: VRF_A
Routing entry for 2.2.2.2/32
  Known via "static", distance 1, metric 0
  Routing Descriptor Blocks:
  * 10.1.2.2
      Route metric is 0, traffic share count is 1
```

Verify the corresponding CEF entries:

```text
R1# show ip cef vrf VRF_B 2.2.2.2
2.2.2.2/32
  nexthop 172.16.100.1 vasiright100

R1# show ip cef vrf VRF_A 2.2.2.2
2.2.2.2/32
  nexthop 10.1.2.2 GigabitEthernet2
```

## Comparing the Two Scenarios

From the perspective of R2 and R3, both NAT designs produce the same result.

R2 communicates with `3.3.3.3`, and R3 communicates with `198.51.100.2`.

However, the internal forwarding behavior on R1 differs.

| Characteristic | NAT Before VASI | NAT After VASI |
| --- | --- | --- |
| NAT VRF | VRF_A | VRF_B |
| NAT inside interface | G2 | Vasiright100 |
| NAT outside interface | Vasileft100 | G3 |
| Source address crossing VASI | 198.51.100.2 | 2.2.2.2 |
| Return destination crossing VASI | 198.51.100.2 | 2.2.2.2 |
| Return route toward VASI in VRF_B | Inside global | Inside local |
| Reverse NAT occurs | After crossing VASI | Before crossing VASI |
| Original inside address enters VRF_B | No | Yes |
| Forwarding lookups on R1 | 2 | 2 |

### Forwarding and Translation Order

The following diagrams summarize the order of operations for inside source NAT.

NAT before VASI, forward direction:

```text
VRF_A lookup
     |
Source NAT
     |
Cross VASI
     |
VRF_B lookup
```

NAT before VASI, return direction:

```text
VRF_B lookup
     |
Cross VASI
     |
Reverse NAT
     |
VRF_A lookup
```

NAT after VASI, forward direction:

```text
VRF_A lookup
     |
Cross VASI
     |
VRF_B lookup
     |
Source NAT
```

NAT after VASI, return direction:

```text
Reverse NAT
     |
VRF_B lookup
     |
Cross VASI
     |
VRF_A lookup
```

The conventional NAT order of operations applies within the VRF performing translation.

See [NAT Packet Processing and Order of Operations](../order-of-operations.md).

## VASI NAT and match-in-vrf

Conventional intra-VRF NAT was introduced in [Intra-VRF NAT and match-in-vrf](../vrf/match-in-vrf.md).

The VASI NAT configurations documented by Cisco specify the NAT VRF without using the `match-in-vrf` keyword.

For example:

```text
ip nat inside source static 2.2.2.2 198.51.100.2 vrf VRF_A
```

Although both NAT interfaces belong to `VRF_A` in this example, the configuration follows the documented VASI NAT model.

There are two separate mechanisms:

- The NAT statement associates the translation with a VRF.
- The VASI pair transfers the packet between routing contexts.

The transition from `VRF_A` to `VRF_B` occurs when the packet crosses the VASI pair.

It does not occur as a result of the NAT statement.

Do not assume that the `match-in-vrf` keyword is required for VASI NAT simply because both NAT interfaces belong to the same VRF.

## Outside-Initiated Traffic

Both scenarios use static inside source NAT.

Therefore, the translation can also be used for outside-initiated traffic.

For example, R3 can initiate communication with R2's inside global address:

```text
R3# ping 198.51.100.2 source 3.3.3.3
```

The packet follows the same outside-to-inside forwarding and translation sequence described previously.

R2 receives a packet containing:

```text
SRC: 3.3.3.3
DST: 2.2.2.2
```

R2 does not need to know that R3 used `198.51.100.2` as the destination address.

The ability to initiate traffic from outside depends on the NAT translation type and any applicable filtering policies, not on whether NAT is performed before or after VASI.

## Choosing NAT Placement

### NAT Before VASI

Performing NAT in the originating VRF is useful when the original inside addresses should not enter the destination VRF.

For example:

```text
CUSTOMER_A                       SHARED_SERVICES
10.1.1.0/24 --- NAT --- VASI ---> 172.16.1.0/24

CUSTOMER_B                       SHARED_SERVICES
10.1.1.0/24 --- NAT --- VASI ---> 172.16.2.0/24
```

The customer VRFs contain overlapping addresses.

By translating each customer's addresses before traffic enters the shared VRF, the shared VRF can maintain distinct return routes.

This avoids ambiguity when forwarding return traffic toward the customer VRFs.

### NAT After VASI

Performing NAT in the destination VRF is useful when address translation is centralized in a shared WAN or Internet-facing VRF.

```text
CUSTOMER_A --- VASI ---+
                      |
CUSTOMER_B --- VASI ---+--- INTERNET_VRF --- NAT --- ISP
                      |
CUSTOMER_C --- VASI ---+
```

The original customer source addresses enter the shared VRF before translation.

This design requires unambiguous return forwarding toward the original inside addresses.

Overlapping customer address spaces can complicate this design because reverse-translated packets must be routed toward the correct customer.

## Restrictions and Considerations

### Both VASI Interfaces Configured as NAT Outside

Cisco does not support configuring both interfaces of the same VASI pair as NAT outside interfaces.

For example, do not configure:

```text
interface Vasileft100
 ip nat outside
!
interface Vasiright100
 ip nat outside
```

The two single-sided NAT designs covered in this section avoid this restriction.

### Routing Must Direct Traffic Through VASI

NAT interface roles do not force traffic to traverse the VASI pair.

The routing tables determine whether VASI is used.

For example, a route installed through another route-leaking mechanism could cause traffic to bypass the intended NAT interface.

Verify the actual forwarding path rather than relying only on the presence of a VASI configuration.

## Troubleshooting VASI NAT

### Forward Traffic Does Not Reach the VASI Pair

Verify that the originating VRF has a route to the outside destination through the appropriate VASI interface.

```text
R1# show ip route vrf VRF_A 3.3.3.3
R1# show ip cef vrf VRF_A 3.3.3.3
```

The selected egress interface should be `Vasileft100`.

### VASI Interfaces Are Not Operational

Verify the interface states and VRF assignments:

```text
R1# show interfaces Vasileft100
R1# show interfaces Vasiright100
R1# show vrf interfaces
```

Verify connectivity between the VASI interface addresses:

```text
R1# ping vrf VRF_A 172.16.100.2 source 172.16.100.1
R1# ping vrf VRF_B 172.16.100.1 source 172.16.100.2
```

### Traffic Is Forwarded Without Translation

Verify the NAT interface roles:

```text
R1# show ip nat statistics
```

Verify the NAT configuration:

```text
R1# show running-config | include ip nat
```

Verify that the packet traverses the intended NAT inside and outside interfaces.

Also verify that the NAT statement specifies the VRF in which translation occurs.

### Forward Traffic Is Translated but Return Traffic Fails

Determine where reverse NAT is supposed to occur.

If NAT is performed before VASI, verify the route to the inside global address in `VRF_B`:

```text
R1# show ip route vrf VRF_B 198.51.100.2
```

If NAT is performed after VASI, verify the route to the inside local address in `VRF_B`:

```text
R1# show ip route vrf VRF_B 2.2.2.2
```

Also verify that R3 forwards traffic destined for the inside global address toward R1:

```text
R3# show ip route 198.51.100.2
```

### NAT Translation Exists in the Wrong VRF

Display the translations for each VRF separately:

```text
R1# show ip nat translations vrf VRF_A
R1# show ip nat translations vrf VRF_B
R1# show ip nat translations verbose
```

The translation must be associated with the VRF containing the NAT inside and outside interfaces for the selected design.

### Test Traffic Does Not Exercise the Intended NAT Path

Generate traffic from R2 or R3 rather than from R1 itself.

Locally generated traffic on R1 does not necessarily follow the same feature-processing path as transit traffic arriving on a physical interface.

For example:

```text
R2# ping 3.3.3.3 source 2.2.2.2
```

This ensures that the test packet enters R1 through `GigabitEthernet2` and traverses the intended forwarding path.

## Key Points

- A packet traversing a VASI pair undergoes two forwarding lookups and two TTL decrements on the same router.
- NAT can be performed before or after a packet crosses the VASI pair.
- The names `Vasileft` and `Vasiright` do not determine NAT interface roles.
- In a single-sided VASI NAT design, the NAT inside and outside interfaces belong to the same VRF.
- The VRF specified in the NAT statement identifies the NAT context.
- Inside-to-outside source NAT is performed after the forwarding lookup in the NAT VRF.
- Outside-to-inside reverse NAT is performed before the forwarding lookup in the NAT VRF.
- When NAT occurs before VASI, the VASI pair carries packets containing the inside global address.
- When NAT occurs after VASI, the VASI pair carries packets containing the inside local address.
- NAT before VASI requires a return route toward the inside global address in the destination VRF.
- NAT after VASI requires a return route toward the inside local address in the destination VRF.
- Cisco's documented VASI NAT configurations do not require the use of `match-in-vrf`.
- Configuring both interfaces of a VASI pair as NAT outside is unsupported.
- Avoid translating to the physical WAN interface's own IP address when performing NAT after VASI.
- NAT and inter-VRF forwarding are separate operations.

## References

- [Cisco: Configure VRF-Aware Software Infrastructure NAT on IOS XE](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/200255-Configure-VRF-Aware-Software-Infrastruct.html)
- [Cisco: Configuring the VRF-Aware Software Infrastructure](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/security-vpn/security-vpn/m_conf-vasi.html)