# 4.5.a First-Hop Redundancy Protocols

**First-Hop Redundancy Protocols (FHRPs)** provide default gateway redundancy for hosts on a LAN.

If a host uses a single router as its default gateway, the failure of that router can prevent the host from communicating with remote networks, even if other routers on the LAN have working connections to those networks.

FHRPs allow multiple routers to provide a shared virtual default gateway. If the router currently responsible for the virtual gateway fails, another router can take over without requiring the hosts to change their default gateway configuration.

The CCIE EI blueprint covers the following mechanisms:

- **Hot Standby Router Protocol (HSRP)**
- **Virtual Router Redundancy Protocol (VRRP)**
- **IPv6 redundancy using Router Solicitation (RS) and Router Advertisement (RA) messages**

Unlike HSRP and VRRP, IPv6 RS/RA-based redundancy does not require a shared virtual gateway.

---

## Virtual Default Gateways

Consider a LAN with two routers, R1 and R2:

```text
                 Remote networks
                   /         \
                  /           \
                R1             R2
         192.168.10.1     192.168.10.2
                  \           /
                   \         /
                       LAN
                        |
                       PC1
                  192.168.10.100

          Virtual IP: 192.168.10.254
```

R1 and R2 have their own interface IP addresses, but they also participate in an FHRP group that uses the virtual IP address `192.168.10.254`.

PC1 uses the virtual IP address as its default gateway instead of either router's physical interface IP address.

The FHRP group also uses a **virtual MAC address**. The router currently responsible for the virtual gateway forwards traffic addressed to that MAC address.

If R1 initially controls the virtual gateway and subsequently fails, R2 can take over the virtual IP and MAC addresses. PC1 continues using the same default gateway.

FHRP failover is not necessarily instantaneous. Packet loss can occur while the failure is detected and forwarding responsibility is transferred.

## HSRP and VRRP

HSRP and VRRP provide similar functionality but use different protocols and configuration syntax.

| Feature | HSRP | VRRP |
|---|---|---|
| Full name | Hot Standby Router Protocol | Virtual Router Redundancy Protocol |
| Protocol type | Cisco-developed | IETF standard |
| Forwarding router | Active | Master (Active in current VRRP terminology) |
| Backup router | Standby | Backup |
| IPv4 support | HSRPv1 and HSRPv2 | VRRPv2 and VRRPv3 |
| IPv6 support | HSRPv2 | VRRPv3 |
| Default priority | 100 | 100 (255 for the IP address owner) |
| Preemption by default | Disabled | Enabled |

**Priority** influences which router controls the virtual gateway. **Preemption** allows an eligible higher-priority router to take over from the current forwarding router.

Normally, only one router forwards traffic addressed to a particular virtual gateway at a time. Multiple FHRP groups can be configured to distribute forwarding responsibility between routers.

Detailed configuration, election rules, timers, tracking, and version-specific behavior are covered in the subsequent pages.

## IPv6 Default Gateway Redundancy

IPv6 hosts can dynamically discover default routers using **Neighbor Discovery (ND)**:

- **Router Solicitation (RS):** A host requests a Router Advertisement.
- **Router Advertisement (RA):** A router advertises information about the network, including its willingness to act as a default router.

A host can learn multiple default routers from RAs. The routers are identified by their link-local IPv6 addresses.

Default router selection and failover depend on factors such as router preference, router lifetime, and Neighbor Unreachability Detection (NUD).

There are two approaches to IPv6 default gateway redundancy:

| Approach | Default gateway learned by the host |
|---|---|
| HSRP or VRRP for IPv6 | A shared virtual link-local address (when using the virtual router's RA) |
| Native RS/RA-based redundancy | The individual link-local addresses of available routers |

When implementing an IPv6 FHRP, verify that the host actually uses the virtual router as intended rather than independently selecting one of the physical routers.

## Gateway Redundancy vs. Upstream Reachability

An operational default gateway does not necessarily have a working path to remote networks.

For example, if R1 loses its upstream connection but its LAN interface remains operational, R1 might continue acting as the active gateway even though it can no longer forward traffic to the destination.

**Object tracking** can be used with HSRP and VRRP to influence gateway selection based on interface status, route availability, or IP SLA results.

Similarly, native IPv6 router discovery does not inherently detect a failure beyond the first-hop router. A router can remain reachable from a host even when its upstream connection has failed.

FHRPs complement routing protocols; they do not replace them or provide end-to-end path redundancy by themselves.

---

## Shared Lab Topology

Use the following topology throughout this section.

```text
                         Lo0
                          |
                          R3
                  E0/0 /      \ E0/1
                      /        \
              10.0.13.0/30   10.0.23.0/30
                    /            \
               E0/0/              \E0/0
                  R1              R2
               E0/1|              |E0/1
                   |    Trunks    |
              E0/0 |              | E0/1
                   +-----SW1------+
                   E0/2      E0/3
                     |          |
                    PC1        PC2
                  VLAN 10    VLAN 20
```

- **R1 and R2:** Redundant default gateways for VLANs 10 and 20.
- **R3:** Upstream router with a loopback interface used for connectivity tests and IP SLA operations.
- **SW1:** Layer 2 switch providing access and trunk connectivity.
- **PC1 and PC2:** End hosts used to verify gateway selection and failover.

Use IPv6-capable hosts that support RS/RA processing, SLAAC, and Neighbor Discovery, such as Linux hosts. A Linux host also allows you to inspect its routing and neighbor tables directly.

The routers and switch in this lab use Cisco IOL images with Ethernet interfaces (E0/0, E0/1, etc.).

### IPv4 Addressing

| Device | Interface | IPv4 Address |
|---|---|---|
| R1 | E0/0 | `10.0.13.1/30` |
| R1 | E0/1.10 | `192.168.10.1/24` |
| R1 | E0/1.20 | `192.168.20.1/24` |
| R2 | E0/0 | `10.0.23.2/30` |
| R2 | E0/1.10 | `192.168.10.2/24` |
| R2 | E0/1.20 | `192.168.20.2/24` |
| R3 | E0/0 | `10.0.13.2/30` |
| R3 | E0/1 | `10.0.23.1/30` |
| R3 | Lo0 | `3.3.3.3/32` |
| PC1 | Eth0 | `192.168.10.100/24` |
| PC2 | Eth0 | `192.168.20.100/24` |

### IPv6 Addressing

| Device | Interface | IPv6 Address |
|---|---|---|
| R1 | E0/0 | `2001:db8:13::1/64` |
| R1 | E0/1.10 | `2001:db8:10::1/64` |
| R1 | E0/1.20 | `2001:db8:20::1/64` |
| R2 | E0/0 | `2001:db8:23::2/64` |
| R2 | E0/1.10 | `2001:db8:10::2/64` |
| R2 | E0/1.20 | `2001:db8:20::2/64` |
| R3 | E0/0 | `2001:db8:13::3/64` |
| R3 | E0/1 | `2001:db8:23::3/64` |
| R3 | Lo0 | `2001:db8:3::3/128` |
| PC1 | Eth0 | SLAAC |
| PC2 | Eth0 | SLAAC |

Configure the following link-local addresses manually on both LAN subinterfaces of R1 and R2:

| Router | Link-Local Address |
|---|---|
| R1 | `FE80::1` |
| R2 | `FE80::2` |

For example, on R1:

```text
R1(config-if)# ipv6 address FE80::1 link-local
```

Link-local addresses can be reused on different links, so the same addresses can be used in both VLANs.

### Virtual Gateway Addresses

The following addresses and group numbers will be used in the FHRP configuration examples:

| VLAN | FHRP Group | Virtual IPv4 Address | Virtual IPv6 Link-Local Address |
|---|---|---|---|
| 10 | 10 | `192.168.10.254` | `FE80::FE` |
| 20 | 20 | `192.168.20.254` | `FE80::FE` |

These are planned virtual addresses, not addresses to configure on the physical router interfaces. Some exercises may instead use automatically generated IPv6 virtual link-local addresses.

### Initial Lab Configuration

Before configuring FHRPs:

1. Configure VLANs 10 and 20 on SW1.
2. Configure the links between SW1 and R1/R2 as 802.1Q trunks carrying both VLANs.
3. Configure SW1 E0/2 as an access port in VLAN 10 and E0/3 as an access port in VLAN 20.
4. Configure router subinterfaces E0/1.10 and E0/1.20 on R1 and R2 with the corresponding `encapsulation dot1q` commands.
5. Configure all IPv4 and IPv6 addresses according to the tables above and enable the interfaces.
6. Enable IPv6 routing on all routers using `ipv6 unicast-routing`.
7. Configure OSPFv2 and OSPFv3 in area 0 on all routed links and advertise R3's loopback and both LAN prefixes. Make the LAN subinterfaces on R1/R2 and Lo0 on R3 passive in both protocols.

The passive LAN interfaces prevent R1 and R2 from forming routing adjacencies across the LANs. This makes upstream link failures useful for testing FHRP tracking.

Use router IDs `1.1.1.1`, `2.2.2.2`, and `3.3.3.3` on R1, R2, and R3, respectively. Either the traditional IPv6-only OSPFv3 syntax or the OSPFv3 address-family syntax can be used.

Do not configure FHRPs yet. Allow PC1 and PC2 to learn their IPv6 addresses and default routers dynamically. For initial IPv4 connectivity testing, temporarily use the physical IPv4 address of R1 as the hosts' default gateway. Change it to the corresponding virtual IPv4 address when the FHRP is configured.

### Baseline Verification

Verify routing before configuring any first-hop redundancy mechanism:

```text
R1# show ip ospf neighbor
R1# show ipv6 ospf neighbor
R1# show ip route 3.3.3.3
R1# show ipv6 route 2001:DB8:3::3/128
R1# ping 3.3.3.3 source 192.168.10.1
R1# ping ipv6 2001:DB8:3::3 source 2001:DB8:10::1
```

Repeat equivalent tests on R2. If using the OSPFv3 address-family syntax, `show ospfv3 neighbor` can also be used.

Verify that R3 has routes back to both LANs. From PC1 and PC2, verify reachability to both of R3's loopback addresses.

On a Linux host, the following commands are useful throughout the section:

```bash
ip -4 route
ip -6 route
ip neigh
ip -6 neigh
ping 3.3.3.3
ping -6 2001:db8:3::3
```

Save the baseline configurations so that you can restore the original topology between exercises.

### Using the Lab

Use VLAN 10 for the initial HSRP and VRRP exercises. Use VLAN 20 when studying load sharing across multiple FHRP groups.

Remove the previous FHRP configuration before switching protocols on the same LAN. For native IPv6 RS/RA redundancy exercises, remove the IPv6 FHRP configuration and restore normal RA behavior on both routers. Verify or refresh the hosts' learned default router entries between exercises.

---

## CCIE EI Learning Objectives

By the end of this section, you should be able to:

- Configure and troubleshoot HSRP and VRRP for IPv4 and IPv6.
- Control gateway elections using priority and preemption.
- Modify protocol timers and verify failover behavior.
- Use object tracking to trigger gateway failover when upstream reachability is lost.
- Distribute gateway forwarding responsibility using multiple FHRP groups.
- Configure IPv6 default gateway redundancy using RS/RA without an FHRP.
- Modify RA preference, lifetime, and intervals and verify their effects on IPv6 hosts.
- Distinguish FHRP failures from routing, Layer 2, and host default gateway problems.

## References

- [Cisco IOS XE: Configuring HSRP](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/network-services/network-services/m_fhp-hsrp-0.html)
- [Cisco IOS XE 17.x: HSRP for IPv6](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_ip6-fhrp-hsrp-xe.html)
- [Cisco IOS XE 17.x: Configuring VRRP](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-vrrp-0.html)
- [Cisco IOS XE 17.x: VRRPv3 Protocol Support](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhrp-vrrpv3-xe.html)
- [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861)
- [RFC 4191: Default Router Preferences and More-Specific Routes](https://www.rfc-editor.org/rfc/rfc4191)
