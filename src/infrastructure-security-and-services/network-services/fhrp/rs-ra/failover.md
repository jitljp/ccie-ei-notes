# Router Advertisement Tuning and Failover

IPv6 Router Advertisement (RA) parameters can be modified to influence default router selection, accelerate failover, and control whether a router advertises itself as a default gateway.

Unlike HSRP and VRRP, native IPv6 redundancy relies on the hosts to detect failures and select alternative routers.

## RA and ND Parameters

The following table summarizes the relevant Cisco IOS defaults.

| Parameter | Default | Configuration Command |
|---|---|---|
| Router Preference | Medium | `ipv6 nd router-preference` |
| Maximum RA Interval | 200 seconds | `ipv6 nd ra interval` |
| Router Lifetime | 1800 seconds | `ipv6 nd ra lifetime` |
| Base Reachable Time | 30000 ms | `ipv6 nd reachable-time` |
| NS Retransmission Interval | 1000 ms | `ipv6 nd ns-interval` |

By default, Cisco IOS advertises a value of zero for the Reachable Time and Retrans Timer fields in RAs. Zero indicates that the parameter is unspecified by the advertising router, rather than an actual timer value of zero.

## RA Interval

The **RA interval** determines how frequently a router sends unsolicited RAs.

Configure the maximum and optionally the minimum interval between unsolicited RAs:

```text
R1(config-if)# ipv6 nd ra interval <maximum> [minimum]
```

Both values are specified in seconds.

For example:

```text
R1(config-if)# ipv6 nd ra interval 10 5
```

The router randomly selects an interval between 5 and 10 seconds.

Randomization helps prevent multiple routers from transmitting RAs simultaneously.

The interval can also be configured in milliseconds using the `msec` keyword:

```text
R1(config-if)# ipv6 nd ra interval msec 1000 500
```

This configures a maximum interval of 1000 milliseconds and a minimum interval of 500 milliseconds.

Support for very short intervals can vary between platforms.

Reducing the RA interval allows hosts to receive updated router information more frequently, but it does not directly accelerate Neighbor Unreachability Detection (NUD).

## Router Lifetime

The **Router Lifetime** determines how long a host considers the advertising router eligible for use as a default router.

Configure the Router Lifetime in seconds:

```text
R1(config-if)# ipv6 nd ra lifetime <seconds>
```

For example:

```text
R1(config-if)# ipv6 nd ra lifetime 30
```

Each RA refreshes the router's lifetime on receiving hosts.

If the host does not receive another RA from the router before the lifetime expires, the router is removed from the host's Default Router List.

### Relationship Between RA Interval and Router Lifetime

A nonzero Router Lifetime should be greater than or equal to the maximum RA interval.

A practical configuration is to set the Router Lifetime to three times the maximum RA interval:

```text
interface Ethernet0/1.10
 ipv6 nd ra interval 10 5
 ipv6 nd ra lifetime 30
```

This allows the host to tolerate some lost RAs without unnecessarily removing the router from its Default Router List.

If the router stops transmitting RAs, its entry expires 30 seconds after the last received RA unless another RA refreshes it.

However, NUD might cause the host to switch routers before the lifetime expires.

### Router Lifetime of Zero

Prevent hosts from using R1 as a default router:

```text
R1(config-if)# ipv6 nd ra lifetime 0
```

R1 continues sending RAs, but hosts receiving these RAs remove R1 from their Default Router Lists.

Other information in the RAs remains usable, including:

- Prefixes for SLAAC
- Prefix lifetimes
- DHCPv6 flags
- MTU information
- ND parameters

This is useful when a router should provide IPv6 configuration information without acting as a default gateway.

Restore the default Router Lifetime:

```text
R1(config-if)# no ipv6 nd ra lifetime
```

## RA Suppression

Suppress unsolicited RAs:

```text
R1(config-if)# ipv6 nd ra suppress
```

The router stops sending periodic RAs but continues responding to RS messages.

Suppress all RAs:

```text
R1(config-if)# ipv6 nd ra suppress all
```

The router stops sending both unsolicited RAs and RAs in response to RS messages.

Restore normal RA transmission:

```text
R1(config-if)# no ipv6 nd ra suppress
```

### RA Suppression vs. Router Lifetime of Zero

| Command | Unsolicited RAs | Solicited RAs | Advertises Default Router |
|---|---|---|---|
| `ipv6 nd ra lifetime 0` | Yes | Yes | No |
| `ipv6 nd ra suppress` | No | Yes | Yes, if lifetime is nonzero |
| `ipv6 nd ra suppress all` | No | No | No new advertisements |

Suppressing RAs does not inherently invalidate previously learned default router information.

A host might continue using the router until its previously learned Router Lifetime expires.

In contrast, an RA with a Router Lifetime of zero explicitly instructs the host to remove the router from its Default Router List.

Therefore, setting the Router Lifetime to zero is preferable when the objective is to withdraw a default router while continuing to advertise other IPv6 configuration information.

## NUD Timer Tuning

As discussed in [IPv6 Default Router Discovery and Selection](router-discovery.md), NUD allows hosts to detect unreachable neighbors without waiting for their Router Lifetimes to expire.

Two configurable parameters influence NUD behavior.

### Reachable Time

Configure the Base Reachable Time in milliseconds:

```text
R1(config-if)# ipv6 nd reachable-time <milliseconds>
```

For example:

```text
R1(config-if)# ipv6 nd reachable-time 5000
```

This configures a Base Reachable Time of 5 seconds.

The actual Reachable Time is randomized between 0.5 and 1.5 times the base value.

Therefore, a Base Reachable Time of 5000 milliseconds results in an actual Reachable Time between 2.5 and 7.5 seconds.

After this time expires without reachability confirmation, a REACHABLE Neighbor Cache entry transitions to STALE.

The configured Base Reachable Time is:

- Used locally by the router.
- Advertised to hosts in the Reachable Time field of RAs.

A shorter Reachable Time allows active traffic flows to trigger reachability verification sooner.

However, a transition to STALE does not itself trigger failover. The neighbor must be used and its reachability subsequently evaluated.

### NS Retransmission Interval

Configure the interval between Neighbor Solicitation retransmissions in milliseconds:

```text
R1(config-if)# ipv6 nd ns-interval <milliseconds>
```

For example:

```text
R1(config-if)# ipv6 nd ns-interval 2000
```

This configures an interval of 2 seconds.

The configured interval is used locally and advertised in the Retrans Timer field of RAs.

This parameter affects Neighbor Discovery operations, including address resolution and reachability probing.

It also affects Duplicate Address Detection (DAD) by default.

A shorter NS retransmission interval can accelerate failure detection, although the default interval of 1000 milliseconds is already relatively short.

### NUD Tuning Considerations

Unlike the Router Lifetime and Router Preference, the advertised Reachable Time and Retrans Timer are link-wide ND parameters.

They are not simply per-router failure detection timers maintained by each host.

Configure consistent values on routers advertising these parameters on the same LAN to avoid hosts receiving conflicting settings.

Aggressive ND timers can increase control-plane traffic and processing requirements.

## Complete Configuration Example

Use VLAN 10 of the shared lab topology from [4.5.a First-Hop Redundancy Protocols](../overview.md).

```text
                     R3
                    /  \
                   /    \
                  R1    R2
            FE80::1      FE80::2
                   \    /
                    SW1
                     |
                    PC1

            R1 preference: High
            R2 preference: Low
```

The objectives are:

- Prefer R1 as the default router.
- Use R2 as an alternative default router.
- Transmit unsolicited RAs every 5 to 10 seconds.
- Expire default router entries after 30 seconds without an RA.
- Reduce the Base Reachable Time to 5 seconds.

### R1

```text
interface Ethernet0/1.10
 no ipv6 nd ra suppress
 ipv6 nd router-preference high
 ipv6 nd ra interval 10 5
 ipv6 nd ra lifetime 30
 ipv6 nd reachable-time 5000
```

### R2

```text
interface Ethernet0/1.10
 no ipv6 nd ra suppress
 ipv6 nd router-preference low
 ipv6 nd ra interval 10 5
 ipv6 nd ra lifetime 30
 ipv6 nd reachable-time 5000
```

Both routers continue forwarding IPv6 traffic normally.

R2 is not in a standby state. Its lower preference simply makes hosts supporting default router preferences less likely to select it while R1 is reachable.

## Verification

### Cisco IOS Routers

Display the configured IPv6 interface parameters:

```text
R1# show ipv6 interface Ethernet0/1.10
```

Verify the following:

- RA transmission is enabled.
- Maximum RA interval is 10 seconds.
- Router Lifetime is 30 seconds.
- Advertised default router preference is High.
- Advertised Reachable Time is 5000 milliseconds.

Repeat the verification on R2.

Debug Neighbor Discovery to observe transmitted and received ND messages:

```text
R1# debug ipv6 nd
```

### Cisco IOS Hosts

On PC1 operating as an IPv6 host:

```text
PC1# show ipv6 routers
PC1# show ipv6 neighbors
PC1# show ipv6 interface Ethernet0/0
PC1# ping ipv6 2001:DB8:3::3
```

Verify that PC1 has discovered both R1 and R2.

### Linux Hosts

Display the learned default routes:

```bash
ip -6 route show default
```

Example output:

```text
default via fe80::1 dev eth0 proto ra metric 1024 expires 26sec pref high
default via fe80::2 dev eth0 proto ra metric 1024 expires 28sec pref low
```

Display the next hop selected for R3's loopback:

```bash
ip -6 route get 2001:db8:3::3
```

Display the Neighbor Cache:

```bash
ip -6 neigh
```

Monitor routing table and Neighbor Cache changes:

```bash
ip -6 monitor route
ip -6 monitor neigh
```

Use separate terminal sessions for continuous monitoring and connectivity testing.

## Failover Testing

### Test 1: Default Router Withdrawal

Start a continuous ping from PC1 to R3's loopback.

On R1, configure:

```text
interface Ethernet0/1.10
 ipv6 nd ra lifetime 0
```

After receiving an RA with a Router Lifetime of zero, PC1 should remove R1 from its Default Router List and use R2 instead.

R1 remains operational and continues sending RAs.

Restore R1's previous Router Lifetime:

```text
interface Ethernet0/1.10
 ipv6 nd ra lifetime 30
```

Observe whether and when PC1 returns to using R1.

### Test 2: RA Suppression

On R1, configure:

```text
interface Ethernet0/1.10
 ipv6 nd ra suppress all
```

R1 remains reachable but stops sending RAs.

Observe what happens when the previously learned Router Lifetime expires on PC1.

PC1 should remove R1 from its Default Router List and use R2.

Restore normal RA transmission:

```text
interface Ethernet0/1.10
 no ipv6 nd ra suppress
```

This test isolates Router Lifetime expiration from NUD-based failure detection.

### Test 3: Router Failure

Start a continuous ping from PC1 to R3's loopback.

Shut down SW1's interface connected to R1:

```text
SW1(config)# interface Ethernet0/0
SW1(config-if)# shutdown
```

This simulates an abrupt failure without allowing R1 to deliver a final RA to PC1.

Observe:

- Changes to R1's Neighbor Cache entry on PC1.
- Whether NUD triggers failover before the Router Lifetime expires.
- The next hop selected by PC1.
- The duration of packet loss.

Restore the interface and repeat the test using the default ND timers.

Compare the results.

The exact failover time depends on the host's Neighbor Cache state, traffic, timers, and implementation.

### Test 4: Upstream Failure

On R1, shut down the interface connected to R3:

```text
R1(config)# interface Ethernet0/0
R1(config-if)# shutdown
```

R1's LAN interface remains operational.

R1 can continue:

- Sending RAs with a nonzero Router Lifetime.
- Advertising a high default router preference.
- Responding to Neighbor Solicitations.

Consequently, PC1 might continue forwarding traffic through R1 despite the loss of upstream connectivity.

Reducing RA and NUD timers does not solve this problem because R1 itself remains reachable.

Native RS/RA-based redundancy does not automatically withdraw a default router based on upstream interface or route availability.

HSRP or VRRP with object tracking can provide more predictable failover in such a scenario.

Restore R1's upstream interface after the test.

## Troubleshooting

| Problem | Possible Cause |
|---|---|
| Host does not discover a router | RAs are suppressed or filtered |
| Host learns a prefix but no default router | Router Lifetime is zero |
| Host learns the unexpected default router | Incorrect preference, reachability state, or host implementation |
| Default router entries expire repeatedly | Router Lifetime is too short relative to the RA interval |
| Host continues using a router after RA suppression | Previously learned Router Lifetime has not expired |
| Failover takes longer than expected | NUD timers, Neighbor Cache state, or host implementation |
| Host continues using a router with a failed upstream link | The router itself remains reachable |
| Host receives conflicting ND timer values | Different parameters are advertised by routers on the same LAN |

Always verify both the host's selected default router and that router's routing table.

## Practice Exercise

Restore the shared lab topology to its baseline configuration.

Configure IPv6 redundancy without using HSRP or VRRP according to the following requirements:

1. Hosts in VLAN 10 should prefer R1.
2. Hosts in VLAN 20 should prefer R2.
3. Each router should remain available as an alternative default router in both VLANs.
4. Unsolicited RAs should be transmitted at randomized intervals between 4 and 6 seconds.
5. Hosts should remove a default router 18 seconds after its last RA if no subsequent RA is received.
6. Both routers should advertise a Base Reachable Time of 6 seconds.
7. Both routers should advertise an NS retransmission interval of 1.5 seconds.
8. Verify default router selection and failover in both VLANs.
9. Prevent R1 from being used as a default router in VLAN 10 without suppressing its RAs.
10. Restore R1's eligibility as a default router.

<details>
<summary>Solution</summary>

### R1

```text
interface Ethernet0/1.10
 ipv6 nd router-preference high
 ipv6 nd ra interval 6 4
 ipv6 nd ra lifetime 18
 ipv6 nd reachable-time 6000
 ipv6 nd ns-interval 1500
!
interface Ethernet0/1.20
 ipv6 nd router-preference low
 ipv6 nd ra interval 6 4
 ipv6 nd ra lifetime 18
 ipv6 nd reachable-time 6000
 ipv6 nd ns-interval 1500
```

### R2

```text
interface Ethernet0/1.10
 ipv6 nd router-preference low
 ipv6 nd ra interval 6 4
 ipv6 nd ra lifetime 18
 ipv6 nd reachable-time 6000
 ipv6 nd ns-interval 1500
!
interface Ethernet0/1.20
 ipv6 nd router-preference high
 ipv6 nd ra interval 6 4
 ipv6 nd ra lifetime 18
 ipv6 nd reachable-time 6000
 ipv6 nd ns-interval 1500
```

### Withdraw R1 as a Default Router in VLAN 10

```text
R1(config)# interface Ethernet0/1.10
R1(config-if)# ipv6 nd ra lifetime 0
```

### Restore R1's Eligibility

```text
R1(config-if)# ipv6 nd ra lifetime 18
```

</details>

## Command Summary

| Command | Purpose |
|---|---|
| `ipv6 nd router-preference high` | Advertise a high default router preference |
| `ipv6 nd router-preference low` | Advertise a low default router preference |
| `ipv6 nd ra interval 10 5` | Configure maximum/minimum RA intervals of 10/5 seconds |
| `ipv6 nd ra interval msec 1000 500` | Configure maximum/minimum RA intervals of 1000/500 ms |
| `ipv6 nd ra lifetime 30` | Advertise a Router Lifetime of 30 seconds |
| `ipv6 nd ra lifetime 0` | Withdraw the router as a default router |
| `ipv6 nd ra suppress` | Suppress unsolicited RAs |
| `ipv6 nd ra suppress all` | Suppress all RAs |
| `no ipv6 nd ra suppress` | Enable RA transmission |
| `ipv6 nd reachable-time 5000` | Configure a Base Reachable Time of 5 seconds |
| `ipv6 nd ns-interval 2000` | Configure an NS retransmission interval of 2 seconds |
| `show ipv6 interface` | Display IPv6 interface and ND parameters |
| `show ipv6 routers` | Display discovered IPv6 routers |
| `show ipv6 neighbors` | Display the IPv6 Neighbor Cache |
| `debug ipv6 nd` | Debug IPv6 Neighbor Discovery |

## References

- [Cisco IOS XE 17.x: ICMP for IPv6](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_ip6-icmp-xe.html)
- [Cisco IOS IPv6 Command Reference](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/command/ipv6-cr-book/ipv6-i3.html)
- [RFC 4861: Neighbor Discovery for IP version 6 (IPv6)](https://www.rfc-editor.org/rfc/rfc4861.html)
- [RFC 4191: Default Router Preferences and More-Specific Routes](https://www.rfc-editor.org/rfc/rfc4191.html)