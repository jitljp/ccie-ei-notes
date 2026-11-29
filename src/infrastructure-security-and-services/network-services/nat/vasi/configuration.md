# VASI NAT and PAT Configuration

VASI NAT combines conventional NAT mechanisms with inter-VRF forwarding through a VASI interface pair.

The configuration of static NAT, dynamic NAT, and PAT is fundamentally the same as in the previous sections. However, there are three additional considerations:

- Which side of the VASI pair performs NAT.
- Which VRF is specified in the NAT statement.
- Which addresses must be reachable in each VRF's routing table.

This page provides configuration exercises for both NAT placement options introduced in [VASI NAT Packet Flow and Interface Roles](packet-flow.md).

---

## Lab Topology

Continue using the topology and initial configuration from the previous page.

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

R2 and R3 have default routes pointing toward R1.

R1 has the following static routes to the loopbacks of R2 and R3:

```text
ip route vrf VRF_A 2.2.2.2 255.255.255.255 10.1.2.2
ip route vrf VRF_B 3.3.3.3 255.255.255.255 10.1.3.3
```

### NAT Addressing

The following addresses are used throughout the exercises.

| Parameter | Value |
| --- | --- |
| Primary inside local address | 2.2.2.2 |
| Additional inside local address | 10.1.2.2 |
| Static inside global address | 198.51.100.2 |
| Dynamic NAT pool | 198.51.100.10 - 198.51.100.19 |
| Pool-based PAT address | 198.51.100.100 |
| VASI interface PAT address | 172.16.100.1 |
| WAN interface PAT address | 10.1.3.1 |
| Outside destination | 3.3.3.3 |

Using two different source addresses on R2 allows us to demonstrate the difference between dynamic one-to-one NAT and PAT without adding another router.

### Preparing the Lab

Before starting, remove any NAT configuration and inter-VRF routes remaining from the previous exercises.

Do not remove the VRFs, VASI interfaces, physical interface addressing, or static routes to the loopbacks.

The following forward route is required for all exercises:

```text
R1(config)# ip route vrf VRF_A 3.3.3.3 255.255.255.255 Vasileft100 172.16.100.2
```

This route directs traffic from `VRF_A` toward R3 through the VASI pair.

The return routes in `VRF_B` will depend on where NAT is performed.

---

## Part 1: NAT Before Crossing VASI

In the first series of exercises, NAT is performed entirely within `VRF_A`.

```text
                 VRF_A                  VRF_B

R2 --- G2 --- Vasileft100 --- Vasiright100 --- G3 --- R3
        |          |
      inside     outside
        |__________|
             NAT
```

Packets enter `VRF_B` with their translated source addresses.

### Configure NAT Interface Roles

```text
R1(config)# interface GigabitEthernet2
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface Vasileft100
R1(config-if)# ip nat outside
```

Neither `Vasiright100` nor `GigabitEthernet3` requires a NAT interface role in this design.

### Configure Return Routing

Because NAT is performed before the packet crosses VASI, return traffic crosses the VASI pair before reverse NAT is performed.

Configure a route in `VRF_B` covering the inside global addresses used in these exercises:

```text
R1(config)# ip route vrf VRF_B 198.51.100.0 255.255.255.0 Vasiright100 172.16.100.1
```

This single route covers the static NAT address, dynamic NAT pool, and pool-based PAT address. Interface-based PAT using `Vasileft100` instead relies on the connected VASI subnet in `VRF_B`.

The entire prefix is reserved for NAT in this lab.

In a production network, the advertised or configured return routes should correspond to the actual address space allocated for NAT.

---

## Exercise 1: Static NAT Before VASI

### Configure Static Inside Source NAT

Translate R2's Loopback0 address to `198.51.100.2`.

```text
R1(config)# ip nat inside source static 2.2.2.2 198.51.100.2 vrf VRF_A
```

The `vrf VRF_A` argument associates the translation with `VRF_A`.

Cisco's documented VASI NAT configuration does not require the `match-in-vrf` keyword.

### Verify Inside-Initiated Connectivity

Generate traffic from R2:

```text
R2# ping 3.3.3.3 source 2.2.2.2
```

Verify the NAT translation on R1:

```text
R1# show ip nat translations vrf VRF_A
```

Illustrative output:

```text
Pro  Inside global       Inside local       Outside local      Outside global
---  198.51.100.2        2.2.2.2            ---                ---
icmp 198.51.100.2:1      2.2.2.2:1          3.3.3.3:1          3.3.3.3:1
```

The exact protocol identifiers and number of extended entries depend on the generated traffic and translation settings.

The static mapping exists independently of active traffic.

### Verify Outside-Initiated Connectivity

Because static NAT provides a permanent address mapping, R3 can also initiate communication with R2.

```text
R3# ping 198.51.100.2 source 3.3.3.3
```

R1 processes the packet as follows:

1. `VRF_B` routes the packet toward `Vasiright100`.
2. The packet crosses the VASI pair.
3. Reverse NAT translates the destination to `2.2.2.2`.
4. `VRF_A` routes the packet toward R2.

R2 receives the packet with a destination address of `2.2.2.2`.

### Verify the Return Route

```text
R1# show ip route vrf VRF_B 198.51.100.2
R1# show ip cef vrf VRF_B 198.51.100.2
```

The selected forwarding path should be through `Vasiright100`.

`VRF_B` does not require a route to `2.2.2.2` for this translated flow.

### Remove Static NAT

Before continuing, remove the static mapping.

Stop generating test traffic and clear active translations:

```text
R1# clear ip nat translation *
```

Remove the static NAT statement:

```text
R1(config)# no ip nat inside source static 2.2.2.2 198.51.100.2 vrf VRF_A
```

Keep the NAT interface roles and routing configuration.

---

## Exercise 2: Dynamic NAT Before VASI

Instead of permanently mapping an inside local address to an inside global address, dynamic NAT allocates addresses from a pool when matching traffic is generated.

### Configure a NAT ACL

Permit both of R2's IP addresses:

```text
R1(config)# ip access-list standard NAT_INSIDE
R1(config-std-nacl)# permit host 2.2.2.2
R1(config-std-nacl)# permit host 10.1.2.2
```

The ACL identifies the inside local addresses eligible for translation.

### Configure a NAT Pool

```text
R1(config)# ip nat pool PUBLIC 198.51.100.10 198.51.100.19 prefix-length 24
```

The pool contains ten inside global addresses.

The pool's addresses do not need to belong to the subnet of `Vasileft100`.

They must, however, be reachable through the appropriate return forwarding path.

The static route configured earlier in `VRF_B` satisfies that requirement:

```text
ip route vrf VRF_B 198.51.100.0 255.255.255.0 Vasiright100 172.16.100.1
```

### Configure Dynamic Inside Source NAT

```text
R1(config)# ip nat inside source list NAT_INSIDE pool PUBLIC vrf VRF_A
```

Do not configure `overload` for this exercise.

Each inside local address receives a separate inside global address.

### Verify Dynamic NAT

Generate traffic using both source addresses on R2:

```text
R2# ping 3.3.3.3 source 2.2.2.2
R2# ping 3.3.3.3 source 10.1.2.2
```

Verify the translations:

```text
R1# show ip nat translations vrf VRF_A
```

Illustrative output:

```text
Pro  Inside global       Inside local       Outside local      Outside global
---  198.51.100.10       2.2.2.2            ---                ---
---  198.51.100.11       10.1.2.2           ---                ---
icmp 198.51.100.10:1     2.2.2.2:1          3.3.3.3:1          3.3.3.3:1
icmp 198.51.100.11:2     10.1.2.2:2         3.3.3.3:2          3.3.3.3:2
```

The exact address allocation and extended entries may vary.

The important result is that the two inside local addresses receive different inside global addresses.

### Verify NAT Pool Utilization

```text
R1# show ip nat statistics
```

Locate the dynamic mapping associated with `NAT_INSIDE` and the `PUBLIC` pool.

Two pool addresses should be allocated while both dynamic bindings remain active.

### Remove Dynamic NAT

Clear the active translations:

```text
R1# clear ip nat translation *
```

Remove the dynamic NAT rule:

```text
R1(config)# no ip nat inside source list NAT_INSIDE pool PUBLIC vrf VRF_A
```

Keep the ACL for the subsequent PAT exercise.

---

## Exercise 3: Pool-Based PAT Before VASI

Dynamic PAT allows multiple inside local addresses to share an inside global address.

PAT distinguishes conversations using protocol-specific identifiers, such as TCP/UDP port numbers and ICMP identifiers.

### Configure a Single-Address NAT Pool

```text
R1(config)# ip nat pool PAT_POOL 198.51.100.100 198.51.100.100 prefix-length 24
```

A NAT pool can contain a single address.

### Configure PAT

Reuse the `NAT_INSIDE` ACL:

```text
R1(config)# ip nat inside source list NAT_INSIDE pool PAT_POOL vrf VRF_A overload
```

The `overload` keyword enables address sharing.

The NAT interface roles and return route remain unchanged.

### Verify PAT

Generate traffic from both of R2's IP addresses:

```text
R2# ping 3.3.3.3 source 2.2.2.2
R2# ping 3.3.3.3 source 10.1.2.2
```

Verify the translations:

```text
R1# show ip nat translations vrf VRF_A
```

Illustrative output:

```text
Pro  Inside global          Inside local       Outside local      Outside global
icmp 198.51.100.100:1       2.2.2.2:1          3.3.3.3:1          3.3.3.3:1
icmp 198.51.100.100:2       10.1.2.2:2         3.3.3.3:2          3.3.3.3:2
```

Both inside local addresses share the same inside global address.

Unlike ordinary dynamic NAT, PAT creates protocol-specific extended translations for PAT-capable traffic.

### Verify Return Forwarding

```text
R1# show ip route vrf VRF_B 198.51.100.100
R1# show ip cef vrf VRF_B 198.51.100.100
```

The forwarding path remains through `Vasiright100`.

From a routing perspective, PAT and dynamic NAT have the same requirements.

Both require the translated addresses to be reachable through the VASI pair. This reachability can be provided by a static route or, as shown in Exercise 4, by a connected route.

---

## Exercise 4: Interface-Based PAT Before VASI

Instead of using a dedicated NAT pool, PAT can use the IP address of the outgoing VASI interface.

```text
                 VRF_A                  VRF_B

R2 --- G2 --- Vasileft100 --- Vasiright100 --- G3 --- R3
        |          |
      inside     outside
        |__________|
             PAT

Inside global: 172.16.100.1
```

### Remove Pool-Based PAT

Clear the active translations and remove the previous PAT rule:

```text
R1# clear ip nat translation *
R1(config)# no ip nat inside source list NAT_INSIDE pool PAT_POOL vrf VRF_A overload
```

### Configure Interface-Based PAT

```text
R1(config)# ip nat inside source list NAT_INSIDE interface Vasileft100 vrf VRF_A overload
```

The inside global address is obtained from `Vasileft100`, which has the IP address `172.16.100.1`.

No NAT pool is required.

### Routing Requirements

An advantage of using the VASI interface's address for PAT is that `VRF_B` already has a connected route covering the inside global address:

```text
172.16.100.0/30 is directly connected, Vasiright100
```

Therefore, no additional static return route is required in `VRF_B` for this PAT address. Verify the connected forwarding path:

```text
R1# show ip route vrf VRF_B 172.16.100.1
R1# show ip cef vrf VRF_B 172.16.100.1
```

Remove the return route used in the previous exercises:

```text
R1(config)# no ip route vrf VRF_B 198.51.100.0 255.255.255.0 Vasiright100 172.16.100.1
```

R3's default route delivers return traffic destined for `172.16.100.1` to R1.

`VRF_B` forwards the traffic through `Vasiright100` to `Vasileft100`, where reverse PAT is performed.

### Verify PAT

Generate traffic from both of R2's IP addresses:

```text
R2# ping 3.3.3.3 source 2.2.2.2
R2# ping 3.3.3.3 source 10.1.2.2
```

Verify the NAT translations:

```text
R1# show ip nat translations vrf VRF_A
```

Illustrative output:

```text
Pro  Inside global       Inside local       Outside local      Outside global
icmp 172.16.100.1:1      2.2.2.2:1          3.3.3.3:1          3.3.3.3:1
icmp 172.16.100.1:2      10.1.2.2:2         3.3.3.3:2          3.3.3.3:2
```

Both inside local addresses share the IP address of `Vasileft100`.

### Remove Interface-Based PAT

```text
R1# clear ip nat translation *
R1(config)# no ip nat inside source list NAT_INSIDE interface Vasileft100 vrf VRF_A overload
```

---

## Part 2: NAT After Crossing VASI

In the next series of exercises, NAT is moved from `VRF_A` to `VRF_B`.

```text
                 VRF_A                  VRF_B

R2 --- G2 --- Vasileft100 --- Vasiright100 --- G3 --- R3
                                   |          |
                                 inside     outside
                                   |__________|
                                        NAT
```

Packets enter `VRF_B` with their original source addresses.

Source NAT occurs before they leave `GigabitEthernet3`.

### Remove the Previous NAT Configuration

Exercise 4 removed the interface-based PAT rule and the static return route to `198.51.100.0/24` in `VRF_B`. Verify that no NAT rules from Part 1 remain. If Exercise 4 was skipped, clear the active translations, remove the pool-based PAT rule from Exercise 3, and remove the static return route:

```text
R1# clear ip nat translation *
R1(config)# no ip nat inside source list NAT_INSIDE pool PAT_POOL vrf VRF_A overload
R1(config)# no ip route vrf VRF_B 198.51.100.0 255.255.255.0 Vasiright100 172.16.100.1
```

Remove the NAT interface roles from `VRF_A`:

```text
R1(config)# interface GigabitEthernet2
R1(config-if)# no ip nat inside
R1(config-if)# exit
R1(config)# interface Vasileft100
R1(config-if)# no ip nat outside
```

Keep the NAT ACL and pools.

### Configure the New NAT Interface Roles

```text
R1(config)# interface Vasiright100
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface GigabitEthernet3
R1(config-if)# ip nat outside
```

Both NAT interfaces now belong to `VRF_B`.

### Configure Return Routing

Reverse NAT now occurs in `VRF_B`, before the return packet crosses VASI.

Therefore, `VRF_B` requires routes to the original inside local addresses.

```text
R1(config)# ip route vrf VRF_B 2.2.2.2 255.255.255.255 Vasiright100 172.16.100.1
R1(config)# ip route vrf VRF_B 10.1.2.0 255.255.255.0 Vasiright100 172.16.100.1
```

These routes provide return connectivity to both of R2's source addresses.

The forward route in `VRF_A` remains unchanged:

```text
ip route vrf VRF_A 3.3.3.3 255.255.255.255 Vasileft100 172.16.100.2
```

---

## Exercise 5: Static NAT After VASI

### Configure Static Inside Source NAT

```text
R1(config)# ip nat inside source static 2.2.2.2 198.51.100.2 vrf VRF_B
```

The inside local and inside global addresses are identical to Exercise 1.

Only the NAT VRF has changed.

Although R2 is physically connected to `VRF_A`, the NAT statement specifies `VRF_B` because that is where the translation occurs.

### Verify Connectivity

Generate traffic from R2:

```text
R2# ping 3.3.3.3 source 2.2.2.2
```

Generate outside-initiated traffic from R3:

```text
R3# ping 198.51.100.2 source 3.3.3.3
```

Both tests should succeed.

### Verify the NAT Translation

```text
R1# show ip nat translations vrf VRF_B
```

Illustrative output:

```text
Pro  Inside global       Inside local       Outside local      Outside global
---  198.51.100.2        2.2.2.2            ---                ---
icmp 198.51.100.2:1      2.2.2.2:1          3.3.3.3:1          3.3.3.3:1
```

The translation is now associated with `VRF_B`.

### Verify Return Forwarding

```text
R1# show ip route vrf VRF_B 2.2.2.2
R1# show ip cef vrf VRF_B 2.2.2.2
```

The forwarding path should be through `Vasiright100`.

A route to `198.51.100.2` pointing toward the VASI pair is no longer required.

The destination address is translated to `2.2.2.2` before return traffic is routed toward VASI.

### Remove Static NAT

```text
R1# clear ip nat translation *
```

```text
R1(config)# no ip nat inside source static 2.2.2.2 198.51.100.2 vrf VRF_B
```

---

## Exercise 6: Dynamic NAT After VASI

Reuse the `NAT_INSIDE` ACL and `PUBLIC` pool.

### Configure Dynamic NAT

```text
R1(config)# ip nat inside source list NAT_INSIDE pool PUBLIC vrf VRF_B
```

The only difference between this NAT statement and the one in Exercise 2 is the specified VRF.

### Verify Dynamic NAT

```text
R2# ping 3.3.3.3 source 2.2.2.2
R2# ping 3.3.3.3 source 10.1.2.2
```

Verify the translations:

```text
R1# show ip nat translations vrf VRF_B
R1# show ip nat statistics
```

Each inside local address should receive a different inside global address from the `PUBLIC` pool.

### Verify Return Routing

```text
R1# show ip route vrf VRF_B 2.2.2.2
R1# show ip route vrf VRF_B 10.1.2.2
```

Both addresses should be reachable through `Vasiright100`.

Unlike Exercise 2, the translated pool prefix does not need a route toward VASI.

The original inside local addresses are used for return forwarding through the VASI pair.

### Remove Dynamic NAT

```text
R1# clear ip nat translation *
```

```text
R1(config)# no ip nat inside source list NAT_INSIDE pool PUBLIC vrf VRF_B
```

---

## Exercise 7: Pool-Based PAT After VASI

Reuse the `NAT_INSIDE` ACL and `PAT_POOL` pool.

### Configure PAT

```text
R1(config)# ip nat inside source list NAT_INSIDE pool PAT_POOL vrf VRF_B overload
```

The NAT interface roles and routing requirements are identical to Exercise 6.

### Verify PAT

```text
R2# ping 3.3.3.3 source 2.2.2.2
R2# ping 3.3.3.3 source 10.1.2.2
```

```text
R1# show ip nat translations vrf VRF_B
```

Both inside local addresses should share the inside global address `198.51.100.100`.

Illustrative output:

```text
Pro  Inside global          Inside local       Outside local      Outside global
icmp 198.51.100.100:1       2.2.2.2:1          3.3.3.3:1          3.3.3.3:1
icmp 198.51.100.100:2       10.1.2.2:2         3.3.3.3:2          3.3.3.3:2
```

### Remove Pool-Based PAT

```text
R1# clear ip nat translation *
```

```text
R1(config)# no ip nat inside source list NAT_INSIDE pool PAT_POOL vrf VRF_B overload
```

---

## Exercise 8: Interface-Based PAT After VASI

Rather than using a dedicated NAT pool, PAT can use the IP address of the physical outside interface.

In this exercise, translate R2's source addresses to the IP address of R1's `GigabitEthernet3` interface.

```text
R2 --- VRF_A --- VASI --- VRF_B --- G3 --- R3
                            |       |
                            |_______|
                                PAT

Inside global: 10.1.3.1
```

### Configure Interface-Based PAT

```text
R1(config)# ip nat inside source list NAT_INSIDE interface GigabitEthernet3 vrf VRF_B overload
```

The `interface GigabitEthernet3` argument specifies the interface from which the inside global address is obtained.

A NAT pool is not required.

### Routing Requirements

The return routes in `VRF_B` remain unchanged:

```text
ip route vrf VRF_B 2.2.2.2 255.255.255.255 Vasiright100 172.16.100.1
ip route vrf VRF_B 10.1.2.0 255.255.255.0 Vasiright100 172.16.100.1
```

R3 sends return traffic to `10.1.3.1`, which is directly connected.

After reverse PAT, R1 forwards the packet toward the original inside local address through `Vasiright100`.

No dedicated translated address pool or external route to a NAT pool is required.

### Verify PAT

Generate traffic from both source addresses on R2:

```text
R2# ping 3.3.3.3 source 2.2.2.2
R2# ping 3.3.3.3 source 10.1.2.2
```

Verify the translations:

```text
R1# show ip nat translations vrf VRF_B
```

Illustrative output:

```text
Pro  Inside global       Inside local       Outside local      Outside global
icmp 10.1.3.1:1          2.2.2.2:1          3.3.3.3:1          3.3.3.3:1
icmp 10.1.3.1:2          10.1.2.2:2         3.3.3.3:2          3.3.3.3:2
```

Both inside local addresses are translated to the IP address of `GigabitEthernet3`.

### Practical Application

This design is useful when a shared Internet-facing VRF has only one public IPv4 address.

For example:

```text
CUSTOMER_A --- VASI ---+
                      |
CUSTOMER_B --- VASI ---+--- INTERNET_VRF --- WAN --- ISP
                      |                     PAT
CUSTOMER_C --- VASI ---+
```

All customers can share the WAN interface's public IP address.

However, the Internet-facing VRF must be able to unambiguously route reverse-translated packets toward the correct customer VRF.

If customer addresses overlap, performing NAT before entering the shared VRF may be a more appropriate design.

### Remove Interface-Based PAT

```text
R1# clear ip nat translation *
```

```text
R1(config)# no ip nat inside source list NAT_INSIDE interface GigabitEthernet3 vrf VRF_B overload
```

---

## Exercise 9: Static PAT and Port Forwarding

Static PAT allows an outside host to initiate a connection to a specific TCP or UDP service on an inside host.

The same mechanism can be used across VRFs with VASI.

In this exercise, expose R2's Telnet service to R3 using the following mapping:

| Parameter | Value |
| --- | --- |
| Protocol | TCP |
| Inside local IP address | 2.2.2.2 |
| Inside local port | 23 |
| Inside global IP address | 198.51.100.2 |
| Inside global port | 2323 |
| NAT VRF | VRF_B |

Telnet is used here only as a convenient TCP service for lab verification.

### Configure a Telnet Server on R2

```text
R2(config)# username LAB secret Cisco123
R2(config)# line vty 0 4
R2(config-line)# login local
R2(config-line)# transport input telnet
```

### Configure Static PAT on R1

Keep the NAT interface roles from the previous exercise:

```text
interface Vasiright100
 ip nat inside
!
interface GigabitEthernet3
 ip nat outside
```

Configure the static PAT mapping:

```text
R1(config)# ip nat inside source static tcp 2.2.2.2 23 198.51.100.2 2323 vrf VRF_B extendable
```

The command creates a permanent TCP address and port mapping.

### Verify Outside-Initiated Connectivity

Initiate a Telnet connection from R3:

```text
R3# telnet 198.51.100.2 2323 /source-interface Loopback0
```

R1 receives the TCP connection on its NAT outside interface.

The destination is translated as follows:

```text
198.51.100.2:2323 -> 2.2.2.2:23
```

The packet is then routed through the VASI pair toward R2.

R2 accepts the Telnet connection on TCP port 23.

### Verify the Translation

```text
R1# show ip nat translations vrf VRF_B
```

Illustrative output:

```text
Pro Inside global          Inside local       Outside local      Outside global
tcp 198.51.100.2:2323       2.2.2.2:23         ---                ---
tcp 198.51.100.2:2323       2.2.2.2:23         3.3.3.3:49152      3.3.3.3:49152
```

The first entry represents the static PAT mapping.

The second entry illustrates the active TCP connection.

### Packet Flow

```text
R3
 |
 | DST: 198.51.100.2:2323
 v
G3 (NAT outside)
 |
 | Reverse PAT
 | DST: 2.2.2.2:23
 |
 | VRF_B lookup
 v
Vasiright100 (NAT inside)
 |
 | Cross VASI
 v
Vasileft100
 |
 | VRF_A lookup
 v
G2
 |
 v
R2 (TCP/23)
```

The response from R2 undergoes the corresponding source address and port translation.

### Static PAT Does Not Translate All Traffic

A static PAT mapping is specific to a protocol and port.

For example:

```text
R3# ping 198.51.100.2
```

This ICMP traffic does not match the static TCP mapping.

The successful Telnet connection does not imply that the inside global address is reachable using every protocol.

### Static PAT Before VASI

The same port forwarding requirement can be implemented in `VRF_A` instead.

First, remove the existing static PAT mapping and NAT interface roles from `VRF_B`.

Terminate the Telnet session, clear active translations, and remove the static mapping:

```text
R1# clear ip nat translation *
```

```text
R1(config)# no ip nat inside source static tcp 2.2.2.2 23 198.51.100.2 2323 vrf VRF_B extendable
```

Move the NAT interface roles:

```text
interface Vasiright100
 no ip nat inside
!
interface GigabitEthernet3
 no ip nat outside
!
interface GigabitEthernet2
 ip nat inside
!
interface Vasileft100
 ip nat outside
```

Change the return routing in `VRF_B`:

```text
no ip route vrf VRF_B 2.2.2.2 255.255.255.255 Vasiright100 172.16.100.1
no ip route vrf VRF_B 10.1.2.0 255.255.255.0 Vasiright100 172.16.100.1
ip route vrf VRF_B 198.51.100.2 255.255.255.255 Vasiright100 172.16.100.1
```

Configure the static PAT mapping in `VRF_A`:

```text
ip nat inside source static tcp 2.2.2.2 23 198.51.100.2 2323 vrf VRF_A extendable
```

In this design, the outside-initiated connection crosses the VASI pair before its destination address and port are translated.

The result from the perspective of R2 and R3 is identical.

---

## Configuration Comparison

The following table summarizes the NAT rules for both placement options.

| NAT Type | NAT Before VASI | NAT After VASI |
| --- | --- | --- |
| NAT VRF | VRF_A | VRF_B |
| NAT inside interface | G2 | Vasiright100 |
| NAT outside interface | Vasileft100 | G3 |
| Static NAT | `static LOCAL GLOBAL vrf VRF_A` | `static LOCAL GLOBAL vrf VRF_B` |
| Dynamic NAT | `list ACL pool POOL vrf VRF_A` | `list ACL pool POOL vrf VRF_B` |
| Pool-based PAT | `list ACL pool POOL vrf VRF_A overload` | `list ACL pool POOL vrf VRF_B overload` |
| Interface-based PAT | `list ACL interface Vasileft100 vrf VRF_A overload` | `list ACL interface GigabitEthernet3 vrf VRF_B overload` |
| Interface-based PAT inside global | 172.16.100.1 | 10.1.3.1 |
| Return routes in VRF_B toward VASI | Inside global addresses | Inside local addresses |
| Additional static return routes in VRF_B for interface-based PAT | None (connected VASI subnet) | Inside local prefixes |

The NAT statements in the table are preceded by `ip nat inside source`.

The conventional NAT syntax remains the same.

The primary differences are the NAT context, interface roles, and return routes.

---

## VASI NAT and Policy-Based NAT

The NAT selection mechanism is separate from the placement of NAT.

A standard ACL can select inside local addresses, while an extended ACL or route map can provide more granular matching.

For example, the following extended ACL selects traffic from R2's Loopback0 address destined specifically for R3's Loopback0 address:

```text
ip access-list extended NAT_SELECTED
 permit ip host 2.2.2.2 host 3.3.3.3
```

A PAT rule in `VRF_A` could reference this ACL:

```text
ip nat inside source list NAT_SELECTED pool PAT_POOL vrf VRF_A overload
```

Alternatively, if NAT is performed in `VRF_B`:

```text
ip nat inside source list NAT_SELECTED pool PAT_POOL vrf VRF_B overload
```

These examples assume that the corresponding NAT interface roles and return routes have already been configured.

The ACL matches the packet before source translation.

Because the original source and destination addresses are unchanged at the NAT selection point in either of these single-sided designs, the same ACL can be used for both.

For route-map-based NAT, remember that interface matching refers to the egress interface selected by routing at the point where NAT occurs.

| NAT Placement | Egress Interface for R2-to-R3 Traffic |
| --- | --- |
| Before VASI | Vasileft100 |
| After VASI | GigabitEthernet3 |

See [Route-Map-Based NAT and Conditional Translation](../policy-based/route-maps.md) for additional policy-based NAT mechanisms.

---

## Verification

### Verify VASI Interfaces

```text
R1# show interfaces Vasileft100
R1# show interfaces Vasiright100
R1# show vrf interfaces
```

Verify that:

- Both VASI interfaces exist.
- Both interfaces are operational.
- Their interface numbers match.
- Each interface belongs to the intended VRF.

### Verify NAT Interface Roles

```text
R1# show ip nat statistics
```

Check the lists of NAT inside and outside interfaces.

For NAT before VASI:

```text
Inside interfaces:
  GigabitEthernet2

Outside interfaces:
  Vasileft100
```

For NAT after VASI:

```text
Inside interfaces:
  Vasiright100

Outside interfaces:
  GigabitEthernet3
```

### Verify NAT Statements

```text
R1# show running-config | include ip nat
```

Verify that the NAT statement specifies the VRF in which the NAT interface pair resides.

Also verify that:

- The correct ACL is referenced.
- The correct pool or interface is referenced.
- The `overload` keyword is present when PAT is required.
- No previous NAT statements remain that could interfere with the intended translation.

### Verify NAT Translations

```text
R1# show ip nat translations
R1# show ip nat translations vrf VRF_A
R1# show ip nat translations vrf VRF_B
R1# show ip nat translations verbose
```

Displaying translations separately by VRF is particularly useful when multiple VRFs perform NAT.

Verify the expected inside local and inside global addresses.

For PAT, also verify the translated protocol identifiers.

### Verify NAT Statistics

```text
R1# show ip nat statistics
```

Useful information includes:

- Active translation count.
- Static and dynamic translation counts.
- Extended translation count.
- NAT hits and misses.
- Inside and outside interfaces.
- Dynamic mappings.
- Pool utilization.

### Verify Forward Routing

For all exercises, verify the route toward R3 in both VRFs:

```text
R1# show ip route vrf VRF_A 3.3.3.3
R1# show ip route vrf VRF_B 3.3.3.3
```

Expected forwarding paths:

| VRF | Egress Interface |
| --- | --- |
| VRF_A | Vasileft100 |
| VRF_B | GigabitEthernet3 |

### Verify Return Routing

For NAT before VASI, verify the route toward the inside global address.

For example:

```text
R1# show ip route vrf VRF_B 198.51.100.2
```

For interface-based PAT before VASI, verify that the connected VASI subnet provides reachability to the inside global address:

```text
R1# show ip route vrf VRF_B 172.16.100.1
R1# show ip cef vrf VRF_B 172.16.100.1
```

For NAT after VASI, verify the route toward the inside local address.

For example:

```text
R1# show ip route vrf VRF_B 2.2.2.2
```

In either case, the selected route should point toward `Vasiright100`.

Finally, verify that `VRF_A` can forward the original inside local address toward R2:

```text
R1# show ip route vrf VRF_A 2.2.2.2
R1# show ip route vrf VRF_A 10.1.2.2
```

### Debug NAT

For a low-volume lab test, use the following command:

```text
R1# debug ip nat
```

For additional information:

```text
R1# debug ip nat detailed
```

Generate a small amount of traffic from R2 or R3.

Debug output availability and detail depend on the platform and forwarding path.

Disable debugging afterward:

```text
R1# undebug all
```

On IOS XE platforms that use hardware-accelerated forwarding, the NAT translation table and platform-specific packet-tracing facilities may provide more useful information than conventional debugging.

---

## Troubleshooting Common Problems

### 1. Incorrect NAT VRF

Consider the following configuration:

```text
interface Vasiright100
 vrf forwarding VRF_B
 ip nat inside
!
interface GigabitEthernet3
 vrf forwarding VRF_B
 ip nat outside
!
ip nat inside source list NAT_INSIDE pool PUBLIC vrf VRF_A overload
```

The NAT interface roles are configured in `VRF_B`, but the NAT rule specifies `VRF_A`.

The NAT rule should specify `VRF_B`:

```text
ip nat inside source list NAT_INSIDE pool PUBLIC vrf VRF_B overload
```

Do not select the NAT VRF solely according to the VRF in which the original inside host resides.

Select the VRF in which NAT occurs.

### 2. Incorrect Return Route After Moving NAT

Suppose NAT is moved from `VRF_A` to `VRF_B`, but the following return route remains:

```text
ip route vrf VRF_B 198.51.100.0 255.255.255.0 Vasiright100 172.16.100.1
```

The NAT operation may successfully translate return traffic to its inside local destination address, but `VRF_B` may lack a route to that address.

Add the required routes to the original addresses:

```text
ip route vrf VRF_B 2.2.2.2 255.255.255.255 Vasiright100 172.16.100.1
ip route vrf VRF_B 10.1.2.0 255.255.255.0 Vasiright100 172.16.100.1
```

Remove the obsolete translated-prefix route if it is no longer needed.

When moving NAT across a VASI pair, always reconsider return routing.

### 3. Incorrect NAT Interface Roles

Consider the following configuration:

```text
interface GigabitEthernet2
 ip nat inside
!
interface GigabitEthernet3
 ip nat outside
```

These physical interfaces belong to different VRFs.

In the VASI NAT designs covered in this section, the NAT inside and outside interfaces must be configured within the routing context performing NAT.

For NAT before VASI:

```text
interface GigabitEthernet2
 ip nat inside
!
interface Vasileft100
 ip nat outside
```

For NAT after VASI:

```text
interface Vasiright100
 ip nat inside
!
interface GigabitEthernet3
 ip nat outside
```

The VASI interface is part of the NAT boundary.

### 4. Both VASI Interfaces Configured as NAT Outside

The following configuration is unsupported:

```text
interface Vasileft100
 ip nat outside
!
interface Vasiright100
 ip nat outside
```

When moving NAT from one side of the VASI pair to the other, remove the previous NAT interface roles.

Do not simply add new roles while leaving the old configuration in place.

### 5. NAT ACL Does Not Match the Original Source

Suppose the NAT ACL contains:

```text
ip access-list standard NAT_INSIDE
 permit host 198.51.100.2
```

This ACL matches the intended inside global address rather than the inside local address.

The NAT ACL must select the original source address:

```text
ip access-list standard NAT_INSIDE
 permit host 2.2.2.2
```

This applies whether source NAT occurs before or after crossing VASI.

In both single-sided designs, the packet still has its original source address when evaluated by the NAT rule.

### 6. Old Translations Interfere With a New Configuration

Dynamic translations and bindings can prevent NAT rules from being removed or modified.

Before changing NAT rules in the lab, stop generating traffic and clear the translations:

```text
R1# clear ip nat translation *
```

This command does not remove configured static NAT mappings.

Remove unwanted static mappings using the corresponding `no ip nat inside source static` command.

Verify that the previous rules and translations have been removed before beginning another exercise.

> Clearing all dynamic translations can disrupt active connections. Use caution when performing this operation outside a lab.

### 7. Outside Router Cannot Reach the Inside Global Address

NAT does not automatically advertise the translated addresses to other routers.

The outside router must be able to deliver traffic destined for the inside global address to the NAT router.

In this lab, R3's default route satisfies this requirement:

```text
ip route 0.0.0.0 0.0.0.0 10.1.3.1
```

If R3 did not have a default route, an explicit route could be used instead:

```text
R3(config)# ip route 198.51.100.0 255.255.255.0 10.1.3.1
```

For interface-based PAT before VASI, R3 must instead be able to reach `172.16.100.1` (for example, via its default route or a static route to `172.16.100.0/30` through `10.1.3.1`). For interface-based PAT after VASI, the inside global address `10.1.3.1` is on R3's directly connected subnet.

The requirement for the outside router to reach the inside global address is independent of which side of the VASI pair performs NAT.

---

## Complete Configuration Examples

The following configurations summarize pool-based PAT using each of the two NAT placement options. Each also includes the changes required to use interface-based PAT instead.

These are alternative configurations, not configurations to apply simultaneously.

### NAT Before VASI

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
 ip nat inside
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
 ip nat outside
 no shutdown
!
interface Vasiright100
 vrf forwarding VRF_B
 ip address 172.16.100.2 255.255.255.252
 no shutdown
!
ip route vrf VRF_A 2.2.2.2 255.255.255.255 10.1.2.2
ip route vrf VRF_A 3.3.3.3 255.255.255.255 Vasileft100 172.16.100.2
!
ip route vrf VRF_B 3.3.3.3 255.255.255.255 10.1.3.3
ip route vrf VRF_B 198.51.100.100 255.255.255.255 Vasiright100 172.16.100.1
!
ip access-list standard NAT_INSIDE
 permit host 2.2.2.2
 permit host 10.1.2.2
!
ip nat pool PAT_POOL 198.51.100.100 198.51.100.100 prefix-length 24
ip nat inside source list NAT_INSIDE pool PAT_POOL vrf VRF_A overload
```

To convert this configuration to interface-based PAT, stop test traffic and apply the following changes:

```text
R1# clear ip nat translation *
R1(config)# no ip nat inside source list NAT_INSIDE pool PAT_POOL vrf VRF_A overload
R1(config)# no ip nat pool PAT_POOL
R1(config)# no ip route vrf VRF_B 198.51.100.100 255.255.255.255 Vasiright100 172.16.100.1
R1(config)# ip nat inside source list NAT_INSIDE interface Vasileft100 vrf VRF_A overload
```

The connected VASI subnet in `VRF_B` provides the return path toward the inside global address (`172.16.100.1`).

### NAT After VASI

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
 ip nat outside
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
 ip nat inside
 no shutdown
!
ip route vrf VRF_A 2.2.2.2 255.255.255.255 10.1.2.2
ip route vrf VRF_A 3.3.3.3 255.255.255.255 Vasileft100 172.16.100.2
!
ip route vrf VRF_B 3.3.3.3 255.255.255.255 10.1.3.3
ip route vrf VRF_B 2.2.2.2 255.255.255.255 Vasiright100 172.16.100.1
ip route vrf VRF_B 10.1.2.0 255.255.255.0 Vasiright100 172.16.100.1
!
ip access-list standard NAT_INSIDE
 permit host 2.2.2.2
 permit host 10.1.2.2
!
ip nat pool PAT_POOL 198.51.100.100 198.51.100.100 prefix-length 24
ip nat inside source list NAT_INSIDE pool PAT_POOL vrf VRF_B overload
```

To convert this configuration to interface-based PAT, stop test traffic and apply the following changes:

```text
R1# clear ip nat translation *
R1(config)# no ip nat inside source list NAT_INSIDE pool PAT_POOL vrf VRF_B overload
R1(config)# no ip nat pool PAT_POOL
R1(config)# ip nat inside source list NAT_INSIDE interface GigabitEthernet3 vrf VRF_B overload
```

The return routes to the inside local addresses in `VRF_B` remain unchanged.

---

## Key Points

- VASI NAT uses conventional NAT and PAT configuration mechanisms.
- VASI provides the forwarding path between routing contexts; NAT performs address and port translation.
- NAT can be performed before or after the packet crosses the VASI pair.
- For NAT before VASI, configure the physical ingress interface as NAT inside and the outgoing VASI interface as NAT outside.
- For NAT after VASI, configure the receiving VASI interface as NAT inside and the physical egress interface as NAT outside.
- The NAT statement specifies the VRF in which NAT occurs, not necessarily the VRF to which the original inside host is connected.
- The documented VASI NAT configuration does not require the `match-in-vrf` keyword.
- Static NAT, dynamic NAT, and PAT can be implemented using either NAT placement option.
- Pool-based NAT does not require the pool's addresses to belong to the NAT outside interface's subnet.
- Interface-based PAT obtains its inside global address from the specified interface (`Vasileft100` before VASI or `GigabitEthernet3` after VASI).
- When using `Vasileft100` for PAT, the connected VASI subnet in `VRF_B` provides the return path to the inside global address without an additional static route.
- When using `GigabitEthernet3` for PAT, `VRF_B` still requires return routes to the original inside local addresses through `Vasiright100`.
- Static PAT can expose an inside TCP or UDP service across VRFs.
- When NAT is performed before VASI, return traffic crosses VASI using the inside global destination address.
- When NAT is performed after VASI, return traffic crosses VASI using the inside local destination address.
- Moving NAT across a VASI pair requires changing NAT interface roles, the NAT VRF, and return routing.
- Configuring both interfaces of a VASI pair as NAT outside is unsupported.
- Use `show ip nat translations vrf <vrf-name>` to verify translations associated with a specific VRF.
- Verify both routing and NAT when troubleshooting inter-VRF connectivity.

## References

- [Cisco: Configure VRF-Aware Software Infrastructure NAT on IOS XE](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/200255-Configure-VRF-Aware-Software-Infrastruct.html)
- [Cisco: Configuring NAT for IP Address Conservation](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_iadnat-addr-consv-xe.html)
- [Cisco: Match-in-VRF Support for NAT](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_iadnat-match-vrf.html)