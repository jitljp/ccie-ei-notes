# 4.5.d (v) VRF-Aware Software Infrastructure (VASI) NAT

**VRF-Aware Software Infrastructure (VASI)** provides an internal packet-forwarding path between different routing contexts on the same Cisco IOS XE router.

In addition to providing inter-VRF connectivity, VASI allows traffic to pass through network services such as:

- Network Address Translation (NAT).
- Zone-based firewall (ZBF).
- IPsec.
- Access control lists (ACLs).
- Traffic policing.

VASI is particularly useful for implementing **inter-VRF NAT**, in which traffic is translated as it travels between two different VRFs.

Cisco IOS XE uses VASI to implement inter-VRF NAT rather than the traditional inter-VRF NAT mechanisms available in classic Cisco IOS.

> VASI fundamentals, interface configuration, and routing are covered in [1.2.f Route Leaking Between VRFs Using Route Maps and VASI](../../../../network-infrastructure/routing-concepts/route-leaking/vasi.md). This section focuses specifically on NAT.

## VRF-Aware NAT vs. VASI NAT

The preceding section introduced two common VRF-aware NAT designs:

- **VRF-to-global NAT:** Translation of traffic traveling between a VRF and the global routing table.
- **Intra-VRF NAT:** Translation of traffic traveling between interfaces belonging to the same VRF.

VASI provides an additional design:

- **Inter-VRF NAT:** Translation of traffic traveling between different VRFs through a VASI interface pair.

| NAT Design | Source Routing Context | Destination Routing Context | VASI Required? |
| --- | --- | --- | --- |
| Traditional NAT | Global | Global | No |
| VRF-to-global NAT | Named VRF | Global | No |
| Intra-VRF NAT | Named VRF | Same named VRF | No |
| VASI inter-VRF NAT | Named VRF | Different named VRF | Yes |

VASI can also be used between a named VRF and the global routing table, although conventional VRF-to-global NAT does not require it.

**VASI NAT is not a separate type of address translation.** VASI provides the forwarding infrastructure over which conventional NAT and PAT operate.

## VASI Interface Pairs

A VASI pair consists of two virtual interfaces with matching interface numbers:

- `Vasileft`
- `Vasiright`

For example:

```text
                R1
+---------------------------------------+
|                                       |
|    VRF_A                 VRF_B        |
|                                       |
| Vasileft100 <--------> Vasiright100   |
|                                       |
+---------------------------------------+
```

The interfaces are automatically paired according to their interface numbers.

When a packet is forwarded out `Vasileft100`, it enters `Vasiright100`. Similarly, a packet forwarded out `Vasiright100` enters `Vasileft100`.

A VASI pair behaves like an internal Layer 3 link between two routing contexts.

- Each interface belongs to its own routing context.
- Each routing context performs its own forwarding lookup.
- A packet crossing the VASI pair normally incurs two TTL decrements on the router.
- Static routes or dynamically learned routes direct traffic toward the VASI interfaces.

**VASI does not automatically perform NAT or install inter-VRF routes.**

Both routing and NAT must be configured separately.

## Why Use VASI NAT?

Consider a router connecting two VRFs:

```text
                    R1
           VRF_A           VRF_B
R3 --------- G2             G3 --------- R4
```

R3 and R4 belong to separate routing contexts on R1.

Suppose R3 must communicate with R4, but R3's original source IP address must not be exposed to `VRF_B`.

There are two requirements:

1. Provide a forwarding path between `VRF_A` and `VRF_B`.
2. Translate R3's source IP address as traffic travels between the VRFs.

VASI provides the forwarding path, while NAT performs the address translation.

```text
                        R1
       VRF_A                           VRF_B
R3 --- G2 --- Vasileft100 --- Vasiright100 --- G3 --- R4
```

Potential use cases include:

- Providing access to shared services from isolated customer VRFs.
- Translating overlapping customer address spaces.
- Connecting networks that use incompatible IP addressing schemes.
- Hiding internal addresses from another routing domain.
- Providing NAT and firewall services at an inter-VRF boundary.
- Providing multiple customers with access to a shared WAN or Internet connection.

## NAT Placement

An important characteristic of VASI NAT is that **NAT can be performed on either side of the VASI pair**.

For traffic traveling from `VRF_A` to `VRF_B`, there are two primary designs:

1. Perform NAT in `VRF_A`, before the packet crosses the VASI pair.
2. Perform NAT in `VRF_B`, after the packet crosses the VASI pair.

In both designs, the NAT inside and outside interfaces belong to the **same routing context**.

The VASI pair handles the transition between routing contexts.

### Option 1: NAT Before Crossing VASI

NAT is performed between the physical interface and the VASI interface in `VRF_A`.

```text
                  R1
        VRF_A                     VRF_B
R3 --- G2 --- Vasileft100 --- Vasiright100 --- G3 --- R4
        |          |
      inside     outside
        |__________|
             NAT
```

The interface roles are:

| Interface | Routing Context | NAT Role |
| --- | --- | --- |
| GigabitEthernet2 | VRF_A | Inside |
| Vasileft100 | VRF_A | Outside |
| Vasiright100 | VRF_B | None |
| GigabitEthernet3 | VRF_B | None |

For inside source NAT, the source address is translated before the packet leaves `VRF_A`.

Therefore, the packet enters `VRF_B` with its translated source address.

For example, suppose R3 sends a packet from `3.3.3.3` to `4.4.4.4`, and R1 translates the source address to `198.51.100.3`.

```text
R3
 |
 | SRC: 3.3.3.3
 | DST: 4.4.4.4
 v
GigabitEthernet2
 |
 | NAT in VRF_A
 |
 | SRC: 198.51.100.3
 | DST: 4.4.4.4
 v
Vasileft100
 |
 | Cross VASI pair
 v
Vasiright100
 |
 | SRC: 198.51.100.3
 | DST: 4.4.4.4
 v
GigabitEthernet3
 |
 v
R4
```

The packet crosses the VASI pair using its **inside global** source address.

Consequently, `VRF_B` requires a route toward the **inside global address** through `Vasiright100`.

The NAT translation belongs to `VRF_A`.

### Option 2: NAT After Crossing VASI

NAT is performed between the VASI interface and the physical interface in `VRF_B`.

```text
                  R1
        VRF_A                     VRF_B
R3 --- G2 --- Vasileft100 --- Vasiright100 --- G3 --- R4
                                   |          |
                                 inside     outside
                                   |__________|
                                        NAT
```

The interface roles are:

| Interface | Routing Context | NAT Role |
| --- | --- | --- |
| GigabitEthernet2 | VRF_A | None |
| Vasileft100 | VRF_A | None |
| Vasiright100 | VRF_B | Inside |
| GigabitEthernet3 | VRF_B | Outside |

The source address remains unchanged while the packet crosses the VASI pair.

Translation occurs after the packet enters `VRF_B`.

```text
R3
 |
 | SRC: 3.3.3.3
 | DST: 4.4.4.4
 v
GigabitEthernet2
 |
 v
Vasileft100
 |
 | SRC: 3.3.3.3
 | DST: 4.4.4.4
 |
 | Cross VASI pair
 v
Vasiright100
 |
 | NAT in VRF_B
 |
 | SRC: 198.51.100.3
 | DST: 4.4.4.4
 v
GigabitEthernet3
 |
 v
R4
```

The packet crosses the VASI pair using its **inside local** source address.

Consequently, `VRF_B` requires a route toward the **inside local address** through `Vasiright100`.

The NAT translation belongs to `VRF_B`, even though the inside host originally resides in `VRF_A`.

## Comparing NAT Placement

Both designs can provide the same end-to-end translation. However, the placement of NAT affects the addressing and routing requirements within the router.

| Characteristic | NAT Before VASI | NAT After VASI |
| --- | --- | --- |
| NAT routing context | VRF_A | VRF_B |
| NAT inside interface | GigabitEthernet2 | Vas ileft100's partner, Vasiright100 |
| NAT outside interface | Vasileft100 | GigabitEthernet3 |
| Source address crossing VASI | Inside global | Inside local |
| Return destination crossing VASI | Inside global | Inside local |
| Return route in VRF_B toward VASI | Inside global address | Inside local address |
| Original source enters VRF_B | No | Yes |

Performing inside source NAT before crossing VASI can be particularly useful when multiple customer VRFs use overlapping source addresses.

Each customer can be assigned a unique translated address or address pool before its traffic enters the shared routing context.

## The NAT VRF

When configuring VASI NAT, the VRF specified in the NAT statement identifies the routing context in which NAT operates.

It does not necessarily identify the VRF in which the original inside host resides.

For example, if NAT is performed before crossing VASI:

```text
R1(config)# ip nat inside source static 3.3.3.3 198.51.100.3 vrf VRF_A
```

If NAT is performed after crossing VASI:

```text
R1(config)# ip nat inside source static 3.3.3.3 198.51.100.3 vrf VRF_B
```

In both examples, the same inside local address is translated to the same inside global address.

However, the translation is associated with a different VRF.

The following commands can be used to display translations associated with each VRF:

```text
R1# show ip nat translations vrf VRF_A
R1# show ip nat translations vrf VRF_B
```

> Although the end-to-end communication is inter-VRF, the NAT operation itself can occur entirely within one VRF. The packet changes routing contexts when it crosses the VASI pair, not because the NAT statement specifies a VRF.

## Routing Requirements

VASI NAT combines two independent operations:

- Routing packets through different routing contexts.
- Translating IP addresses and, when using PAT, transport-layer identifiers.

NAT does not eliminate the need for routing.

Consider the VASI pair from the preceding examples:

```text
VRF_A                          VRF_B
Vasileft100                    Vasiright100
172.16.100.1/30 <-----------> 172.16.100.2/30
```

Assume R3's loopback is `3.3.3.3/32`, R4's loopback is `4.4.4.4/32`, and R3's inside global address is `198.51.100.3`.

### Forward Routing

In both NAT designs, `VRF_A` must forward traffic destined for R4 toward the VASI pair:

```text
R1(config)# ip route vrf VRF_A 4.4.4.4 255.255.255.255 Vasileft100 172.16.100.2
```

`VRF_B` must also have a route toward R4 through its physical interface.

### Return Routing: NAT Before VASI

If NAT occurs in `VRF_A`, return traffic must cross the VASI pair before its destination address is reverse-translated.

Therefore, configure a route in `VRF_B` toward the **inside global address**:

```text
R1(config)# ip route vrf VRF_B 198.51.100.3 255.255.255.255 Vasiright100 172.16.100.1
```

Once the packet enters `Vasileft100`, reverse NAT changes the destination address from `198.51.100.3` to `3.3.3.3`.

The packet is then routed toward R3 within `VRF_A`.

### Return Routing: NAT After VASI

If NAT occurs in `VRF_B`, the destination address is reverse-translated before the return packet crosses the VASI pair.

Therefore, configure a route in `VRF_B` toward the **inside local address**:

```text
R1(config)# ip route vrf VRF_B 3.3.3.3 255.255.255.255 Vasiright100 172.16.100.1
```

The packet enters `VRF_A` with a destination address of `3.3.3.3` and is routed toward R3.

### External Routing

Regardless of where NAT is performed, R4 receives packets sourced from `198.51.100.3`.

Therefore, R4 must be able to reach that address through R1.

For example:

```text
R4(config)# ip route 198.51.100.3 255.255.255.255 10.1.4.1
```

This route is the same for both NAT placement options.

The difference is how R1 forwards the return packet internally.

**When designing a VASI NAT configuration, determine whether a packet has already been translated at each point in its forwarding path.**

This determines which destination prefixes must be reachable in each routing table.

## VASI NAT and Overlapping Addresses

Consider two customer VRFs that use the same internal subnet:

```text
 CUSTOMER_A
 10.1.1.0/24
      |
    VASI 100
      |
      +---------- SHARED_SERVICES
      |
    VASI 200
      |
 CUSTOMER_B
 10.1.1.0/24
```

The shared services VRF cannot distinguish between the two customers based solely on their original IP addresses.

NAT can solve this problem by translating each customer's addresses into a unique address space before the traffic enters the shared VRF.

For example:

| Customer VRF | Inside Local Network | Inside Global Network |
| --- | --- | --- |
| CUSTOMER_A | 10.1.1.0/24 | 172.16.1.0/24 |
| CUSTOMER_B | 10.1.1.0/24 | 172.16.2.0/24 |

Each customer's NAT configuration operates within its own VRF.

The shared services VRF forwards return traffic according to the translated destination address:

- Traffic destined for `172.16.1.0/24` is forwarded toward VASI pair 100.
- Traffic destined for `172.16.2.0/24` is forwarded toward VASI pair 200.

```text
 CUSTOMER_A
 10.1.1.0/24
      |
     NAT
      |
 172.16.1.0/24
      |
    VASI 100
      |
      +---------- SHARED_SERVICES
      |
    VASI 200
      |
 172.16.2.0/24
      |
     NAT
      |
 CUSTOMER_B
 10.1.1.0/24
```

This allows customers to retain their original addressing while providing an unambiguous return path within the shared routing context.

Static network NAT can preserve individual host identities. Alternatively, PAT can translate each customer's traffic to a smaller set of unique addresses.

If destination networks also overlap, source NAT alone might not be sufficient. Additional destination translation or routing policy might be required.

## VASI NAT Considerations

### Inside and Outside Interface Roles

The names `Vasileft` and `Vasiright` have no inherent NAT significance.

Either interface can be configured as a NAT inside or outside interface, depending on the intended forwarding path.

For a design that performs NAT once, configure NAT on the appropriate side of the VASI pair.

The VASI pair itself is not the NAT inside-to-outside boundary. It provides connectivity between the two routing contexts.

### Both VASI Interfaces Configured as Outside

Cisco does not support configuring both interfaces of the same VASI pair as NAT outside interfaces.

### Routing Bypassing VASI

Creating a VASI pair does not guarantee that traffic will traverse it.

Other routing mechanisms, such as route replication or route-target import/export, might provide competing forwarding paths.

If traffic bypasses the intended VASI interface, it might also bypass the NAT operation.

Always verify the actual forwarding path.

### Platform Support

VASI support depends on the IOS XE platform and software image.

For the labs in this section, use a platform that supports both VASI interfaces and NAT, such as CSR1000v.

The IOL image used in the earlier route-leaking labs does not support VASI interfaces.

## Configuration Workflow

A typical VASI NAT configuration involves the following steps:

1. Create the VRFs.
2. Assign the physical interfaces to their respective VRFs.
3. Create a VASI interface pair.
4. Assign the VASI interfaces to the appropriate VRFs and configure their IP addresses.
5. Decide whether NAT will occur before or after the packet crosses VASI.
6. Configure the corresponding NAT inside and outside interfaces.
7. Configure the NAT or PAT statement in the appropriate routing context.
8. Configure forward and return routes according to where translation occurs.
9. Verify end-to-end connectivity and the NAT translation table.

Detailed packet-flow analysis and configuration examples are covered in the following pages:

- [VASI NAT Packet Flow and Interface Roles](packet-flow.md)
- [VASI NAT and PAT Configuration](configuration.md)

## Key Points

- **VASI** provides an internal Layer 3 forwarding path between routing contexts on the same router.
- Cisco IOS XE uses VASI to implement inter-VRF NAT.
- VASI interfaces are automatically paired according to their interface numbers.
- Traffic crossing a VASI pair undergoes two forwarding lookups and normally two TTL decrements.
- VASI does not automatically perform NAT or leak routes.
- NAT can be performed **before or after** a packet crosses the VASI pair.
- In a single-sided NAT design, the NAT inside and outside interfaces belong to the same routing context.
- The VRF specified in the NAT statement identifies the routing context in which NAT operates.
- If inside source NAT occurs before crossing VASI, the return route toward VASI must match the **inside global address**.
- If inside source NAT occurs after crossing VASI, the return route toward VASI must match the **inside local address**.
- Performing NAT before traffic enters a shared VRF can resolve overlapping customer source addresses.
- VASI supports both static NAT and dynamic NAT/PAT designs.
- Successful VASI NAT requires both correct routing and correct NAT configuration.

## References

- [Cisco: Configure VRF-Aware Software Infrastructure NAT on IOS XE](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/200255-Configure-VRF-Aware-Software-Infrastruct.html)
- [Cisco: Configuring the VRF-Aware Software Infrastructure](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/security-vpn/security-vpn/m_conf-vasi.html)