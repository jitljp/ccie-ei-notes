# Object Tracking and Conditional Failover

**Enhanced Object Tracking (EOT)** allows a Cisco router to monitor the state of interfaces, routes, IP SLA operations, and combinations of other tracked objects. Client features such as HSRP and VRRP can use the resulting Up or Down state to make failover decisions.

This page focuses on using object tracking with FHRPs. The same tracking mechanism can also be used by other features, such as tracked static routes.

Use the shared IOL lab topology in [4.5.a First-Hop Redundancy Protocols](../overview.md).

## Why Object Tracking Is Needed

Consider VLAN 10 in the shared topology:

```text
                         R3
                     /        \
            10.0.13.0/30    10.0.23.0/30
                   /            \
               E0/0              E0/0
                R1                R2
             Active             Standby
               E0/1.10        E0/1.10
                  \              /
                   +----SW1-----+
                          |
                         PC1

               VIP: 192.168.10.254
               Test destination: 3.3.3.3 (R3 Lo0)
```

If R1's E0/0 fails, R1 can lose its route to R3 while continuing to send HSRP messages on E0/1.10. PC1 still sends traffic to R1 through the virtual gateway.

Object tracking allows R1's FHRP group to respond to the failure by reducing its priority or shutting down the group.

**FHRP peer failure and upstream path failure are different events.** The former can be detected by the FHRP itself. The latter requires an appropriate tracking mechanism if it should influence gateway selection.

---

## Enhanced Object Tracking Architecture

Object tracking separates failure detection from the action taken in response to a failure.

```text
 Interface / Route / IP SLA
             |
             v
       Tracked object
         Up / Down
             |
      +------+------+
      |             |
     HSRP          VRRP
      |             |
  Change priority / group state
```

Create a numbered object in global configuration mode, then reference that number from an FHRP group.

The object number is locally significant. R1's object 1 is independent of R2's object 1. It does not need to match the FHRP group number or the IP SLA operation number.

| Object type | What is monitored |
|---|---|
| Interface line protocol | Operational link state |
| Interface IP routing | Local ability to route IP on the interface |
| Route reachability | Presence of the specified usable route in the routing table |
| Route metric threshold | Whether the route's scaled metric satisfies a threshold |
| IP SLA | Results of active network probes |
| Tracking list | Combined state of multiple objects |

---

## Interface Tracking

### Line Protocol Tracking

Track the state of R1's upstream interface:

```text
R1(config)# track 1 interface Ethernet0/0 line-protocol
```

Verify the object:

```text
R1# show track 1
```

The object is Up when the interface's line protocol is up and Down when it is down. Shutting down E0/0 should cause object 1 to go Down.

Line protocol tracking is simple and useful for detecting directly connected link failures. It cannot detect failures farther upstream if the local interface stays up.

### IP Routing Tracking

```text
R1(config)# track 6 interface Ethernet0/0 ip routing
```

This checks the local IPv4 routing capability of the interface, including its operational state and whether it has a known IPv4 address with IP routing enabled.

For example, a PPP link might have an operational line protocol but lack a usable IPv4 address because IPCP negotiation failed. IP routing tracking can detect a condition that line protocol tracking does not.

On a normal statically addressed Ethernet interface, these two tracking methods often produce the same result.

**IP routing tracking does not verify an OSPF adjacency or test connectivity to a remote destination.**

---

## HSRP Priority Tracking

Configure HSRPv2 group 10 on R1 and R2. Remove any VRRP group using the same VIP and restore any nondefault authentication or MAC settings from previous exercises before beginning.

### R1

```text
track 1 interface Ethernet0/0 line-protocol
!
interface Ethernet0/1.10
 standby version 2
 standby 10 priority 110
 standby 10 preempt
 standby 10 track 1 decrement 20
 standby 10 ip 192.168.10.254
```

### R2

```text
track 1 interface Ethernet0/0 line-protocol
!
interface Ethernet0/1.10
 standby version 2
 standby 10 priority 100
 standby 10 preempt
 standby 10 track 1 decrement 20
 standby 10 ip 192.168.10.254
```

### PC1

```text
ip default-gateway 192.168.10.254
```

The `standby 10 track 1 decrement 20` command reduces the group's operational priority by 20 whenever object 1 is Down. The configured priority itself is not changed.

If no decrement is specified, the default decrement is 10.

| Condition | R1 priority | R2 priority | Active router (after convergence) |
|---|---:|---:|---|
| Both upstream links up | 110 | 100 | R1 |
| R1 upstream link down | 90 | 100 | R2 |
| R1 upstream link restored | 110 | 100 | R1 |
| R2 upstream link down, R1 healthy | 110 | 80 | R1 |

### Test Failover

```text
R1(config)# interface Ethernet0/0
R1(config-if)# shutdown
```

Verify on both routers and PC1:

```text
R1# show track 1
R1# show standby brief
R2# show standby Ethernet0/1.10
PC1# ping 3.3.3.3
```

R1's priority decreases to 90, and R2 preempts R1. Restore E0/0 and verify that R1 eventually preempts R2 again and that remote connectivity recovers.

In this lab, allow OSPF to reconverge after restoring a link. An interface can be Up before the required routes have been installed.

### Tracking and Preemption

A priority decrement is not itself an instruction for the active router to resign. A higher-priority eligible peer must take over.

For HSRP priority-based failover, configure `standby 10 preempt` on the router that is expected to take over. In a symmetric design, enable preemption on both routers.

If only R1 has preemption enabled, R2 might not take over when R1's priority drops, because R1 is still active and sending hellos.

Also ensure the decrement is large enough. With R1 at 110 and R2 at 100, a decrement of 10 only creates a tie. Use a decrement greater than 10 to guarantee that R2 has a higher priority when healthy.

### Tracking Multiple Objects

Each tracked object can have its own decrement:

```text
R1(config)# track 2 ip route 3.3.3.3/32 reachability
R1(config)# interface Ethernet0/1.10
R1(config-subif)# standby 10 track 1 decrement 20
R1(config-subif)# standby 10 track 2 decrement 15
```

The decrements are cumulative:

| Object 1 | Object 2 | Effective R1 priority |
|---|---|---:|
| Up | Up | 110 |
| Down | Up | 90 |
| Up | Down | 95 |
| Down | Down | 75 |

In this topology the loss of E0/0 can cause both objects to go Down. Tracking multiple objects independently can therefore count the same underlying failure more than once. Use a tracking list if the requirement calls for one decrement based on a combined condition.

---

## HSRP Group Shutdown

Rather than reducing priority, HSRP can disable a particular group when a tracked object goes Down.

On R1, replace priority tracking for object 1 with group shutdown:

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# no standby 10 track 1
R1(config-subif)# no standby 10 track 2
R1(config-subif)# standby 10 track 1 shutdown
```

The old tracking association must be removed before changing its action to shutdown.

| Tracking action | Effect when the object is Down |
|---|---|
| `standby 10 track 1 decrement 20` | Group continues operating with a reduced priority |
| `standby 10 track 1 shutdown` | Group is disabled and enters Init |

When the object returns Up, the group can resume normal operation. Preemption and election rules determine whether R1 becomes active again.

Group shutdown is useful when a router must not serve as the virtual gateway at all while a required condition is unsatisfied. It does not require the backup to preempt an existing active router in order to fill the vacated role.

**Group shutdown does not shut down the interface.** Other HSRP groups, routing protocols, and ordinary traffic on the interface are unaffected by the shutdown action itself.

If both gateways have group shutdown configured and both tracked objects are Down, neither gateway is available. Decide whether this is appropriate for the task.

---

## Route Reachability Tracking

Interface tracking cannot detect the loss of a route while the local link remains operational.

Track R3's loopback route on R1:

```text
R1(config)# track 2 ip route 3.3.3.3/32 reachability
```

The object monitors the specified prefix in the local routing table, not the outcome of a ping. For example, a route to a destination can remain installed even when a forwarding problem prevents packets from reaching it.

Use the object instead of interface tracking:

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# no standby 10 track 1
R1(config-subif)# standby 10 track 2 decrement 20
```

Verify:

```text
R1# show ip route 3.3.3.3
R1# show track 2
R1# show standby brief
```

### Test Without a Physical Link Failure

On R1, temporarily stop OSPFv2 from forming an adjacency toward R3 while leaving the interface itself up:

```text
R1(config)# router ospf 1
R1(config-router)# passive-interface Ethernet0/0
```

Wait for the OSPF route to be withdrawn and for tracking to update. Object 1 should remain Up, but object 2 should go Down. R2 should become active.

Restore the adjacency:

```text
R1(config-router)# no passive-interface Ethernet0/0
```

This demonstrates why tracking a route can be more useful than tracking the local link alone.

### IPv6 Route Tracking

The equivalent IPv6 route object is:

```text
R1(config)# track 3 ipv6 route 2001:DB8:3::3/128 reachability
```

For interface-level IPv6 routing tracking, supported releases also provide:

```text
R1(config)# track 4 interface Ethernet0/0 ipv6 routing
```

These are independent of IPv4 tracking objects. IPv6 FHRP configuration is covered in [HSRP for IPv6](hsrp-ipv6.md) and [VRRP for IPv6](vrrp-ipv6.md).

---

## Route Metric Threshold Tracking

A route can remain reachable but become less desirable because its routing metric increases. Metric tracking makes that change relevant to the tracked state.

Cisco EOT normalizes routing metrics into a common 0-255 scale. A value of 0 represents a connected route; 255 represents an inaccessible route. A per-protocol resolution value determines the conversion. OSPF's default resolution is 1.

```text
R1(config)# track 5 ip route 3.3.3.3/32 metric threshold
R1(config-track)# threshold metric up 20 down 50
```

| Scaled metric | Result |
|---|---|
| 20 or less | Up |
| 21-49 | Retain the previous state |
| 50 or more | Down |

Separate up and down thresholds provide **hysteresis**, which helps prevent repeated state changes near a boundary.

Check the metric first using `show track 5` and `show ip route 3.3.3.3`. Adjust the thresholds to suit the actual baseline cost if necessary.

For example, increase R1's OSPF cost on E0/0 to 100:

```text
R1(config)# interface Ethernet0/0
R1(config-if)# ip ospf cost 100
```

The route should remain present, but object 5 should go Down. Restore the original cost afterward (use `no ip ospf cost` if no explicit cost was originally configured).

The metric resolution and polling intervals can be inspected using:

```text
R1# show track resolution
R1# show track timers
```

Other routing protocols use different resolutions. If a task specifies an EIGRP or IS-IS metric threshold, do not assume that the raw routing metric is the value compared by EOT. The `track resolution` global command can change supported protocol resolutions; it affects the router's tracking process, so use it only when required.

---

## IP SLA Tracking

**IP Service Level Agreements (IP SLAs)** can test actual network reachability rather than simply inspecting routing state.

Configure R1 to send ICMP Echo requests to R3's loopback address, using its upstream interface as the source.

```text
R1(config)# ip sla 10
R1(config-ip-sla)# icmp-echo 3.3.3.3 source-interface Ethernet0/0
R1(config-ip-sla-echo)# frequency 5
R1(config-ip-sla-echo)# threshold 500
R1(config-ip-sla-echo)# timeout 1000
R1(config-ip-sla-echo)# exit
R1(config)# ip sla schedule 10 life forever start-time now
R1(config)# track 10 ip sla 10 reachability
```

| Command | Purpose |
|---|---|
| `icmp-echo` | Defines the probe and its target |
| `source-interface` | Selects the source IP address from the specified interface |
| `frequency 5` | Runs the operation every 5 seconds |
| `threshold 500` | Sets the response-time threshold to 500 ms |
| `timeout 1000` | Waits up to 1000 ms for an operation to complete |
| `ip sla schedule` | Starts the operation and keeps it running |
| `track 10 ip sla 10 reachability` | Exposes the SLA result as tracked object 10 |

The target is a normal router IP address. An IP SLA responder is not needed for an ICMP Echo operation.

Keep the timeout shorter than or equal to the probe interval and choose a threshold no greater than the timeout. A threshold violation is not necessarily a timeout.

**Source-interface selection does not force the outgoing interface.** The router still performs a route lookup. In more complex topologies, a probe may succeed through an unintended alternate path. Use an appropriate target and routing policy when the requirement is to test a specific path.

### State vs. Reachability

There are two ways to track an IP SLA operation:

```text
R1(config)# track 10 ip sla 10 reachability
R1(config)# track 11 ip sla 10 state
```

Both objects monitor the same SLA operation, but they interpret a threshold violation differently:

| IP SLA return code | `reachability` | `state` |
|---|---|---|
| OK | Up | Up |
| OverThreshold | Up | Down |
| Timeout or other failure | Down | Down |

Use `reachability` when the main requirement is that the destination responds. Use `state` when an excessive measured response time should also be treated as a failure.

### Associate the SLA Object with HSRP

Replace the previous HSRP tracking association on R1:

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# no standby 10 track 2
R1(config-subif)# standby 10 track 10 decrement 20
```

Verify the SLA operation and tracking independently:

```text
R1# show ip sla configuration 10
R1# show ip sla statistics 10
R1# show track 10
R1# show standby brief
```

### Test a Data Plane Failure

On R3, temporarily block ICMP Echo requests sourced from R1's upstream IPv4 address and destined for R3's loopback. Leave OSPF and other traffic unaffected.

```text
R3(config)# ip access-list extended BLOCK-R1-PROBE
R3(config-ext-nacl)# deny icmp host 10.0.13.1 host 3.3.3.3 echo
R3(config-ext-nacl)# permit ip any any
R3(config-ext-nacl)# exit
R3(config)# interface Ethernet0/0
R3(config-if)# ip access-group BLOCK-R1-PROBE in
```

Expected results:

- R1's upstream line protocol stays Up.
- R1 retains the OSPF route to `3.3.3.3/32`.
- IP SLA 10 times out, and tracked object 10 goes Down.
- R2 takes over as active after R1's priority is reduced.

Remove the ACL from R3's interface after testing:

```text
R3(config)# interface Ethernet0/0
R3(config-if)# no ip access-group BLOCK-R1-PROBE in
R3(config-if)# exit
R3(config)# no ip access-list extended BLOCK-R1-PROBE
```

The ACL selectively blocks the probe, not all traffic from PC1. This is a controlled way to demonstrate the difference between route presence and active reachability testing.

---

## Tracking Delays and Polling

A tracking object can delay reporting a change to its clients. This helps avoid FHRP failover caused by transient conditions.

```text
R1(config)# track 10 ip sla 10 reachability
R1(config-track)# delay up 30 down 5
```

- `down 5`: A failure must persist for 5 seconds before the object reports Down.
- `up 30`: Recovery must persist for 30 seconds before the object reports Up.

A longer up delay helps prevent premature failback while the upstream network is still stabilizing.

Polling intervals are separate from state-change delays. Cisco supports global adjustments for object types, for example:

```text
R1(config)# track timer ip route 5
R1(config)# track timer interface msec 500
```

These commands affect all objects of the selected type on the local router. Check the defaults and supported options using `show track timers` and `track timer ?` on the actual image.

Do not confuse the following timers:

| Timer | Function |
|---|---|
| IP SLA frequency / timeout | Determines probe scheduling and failure detection |
| Tracking polling interval | Determines when the tracking process checks supported object types |
| Tracking up/down delay | Delays reporting a state transition |
| HSRP hello/hold or VRRP advertisement/down timer | Controls FHRP peer monitoring |
| FHRP preemption delay | Delays takeover by an eligible router |

End-to-end failover time depends on all relevant stages, not simply the FHRP hello interval. Restore the tracking delays to their original values before running later exercises unless needed.

---

## Tracking Lists

A **tracking list** is itself a tracked object. It combines other tracked objects and presents a single Up or Down result to its clients.

In the following examples, assume objects 1, 2, and 10 have already been created on R1:

| Object | Condition |
|---|---|
| 1 | E0/0 line protocol is up |
| 2 | Route to `3.3.3.3/32` is present |
| 10 | IP SLA probe reaches R3 |

### Boolean AND

```text
R1(config)# track 20 list boolean and
R1(config-track)# object 1
R1(config-track)# object 2
R1(config-track)# object 10
```

Object 20 is Up only if all three member objects are Up. If any member goes Down, the list goes Down.

This is useful when every condition is required for a gateway to be considered healthy.

### Boolean OR

```text
R1(config)# track 21 list boolean or
R1(config-track)# object 1
R1(config-track)# object 2
R1(config-track)# object 10
```

Object 21 is Up if at least one member is Up. It goes Down only when all members are Down.

An OR list is particularly useful for monitoring redundant paths or multiple independent reachability targets when at least one working path or target is sufficient. The three objects in the example are not independent paths; they are used to illustrate the syntax.

### Inverting an Object

The `not` keyword reverses the interpretation of a member within a Boolean list:

```text
R1(config)# track 22 list boolean and
R1(config-track)# object 1
R1(config-track)# object 10 not
```

Object 22 is Up when object 1 is Up and object 10 is Down. This allows a policy to trigger based on the failure of a particular object.

### Weighted Threshold Lists

A weight-based list assigns a numerical importance to each member. Only Up members contribute to the total.

```text
R1(config)# track 23 list threshold weight
R1(config-track)# object 1 weight 10
R1(config-track)# object 2 weight 20
R1(config-track)# object 10 weight 30
R1(config-track)# threshold weight up 40 down 20
```

| Total weight of Up members | List state |
|---|---|
| 40 or more | Up |
| 21-39 | Retain previous state |
| 20 or less | Down |

For example, when all members are Up, the total is 60. If object 10 fails, the total drops to 30 and the list remains Up. If object 2 also fails, the total becomes 10 and the list goes Down.

A weighted list is useful when different monitored conditions have different importance.

### Percentage Threshold Lists

A percentage-based list uses the proportion of Up members rather than individual weights.

```text
R1(config)# track 24 list threshold percentage
R1(config-track)# object 1
R1(config-track)# object 2
R1(config-track)# object 10
R1(config-track)# threshold percentage up 60 down 40
```

| Up members | Approximate percentage | List state |
|---:|---:|---|
| 3 | 100% | Up |
| 2 | 67% | Up |
| 1 | 33% | Down |
| 0 | 0% | Down |

This configuration requires at least two of three objects to be Up. Separate thresholds also allow hysteresis in designs where the possible percentages fall between the two thresholds.

The `not` operator is available for Boolean lists, not weight or percentage threshold lists.

### Associate a List with an FHRP Group

An FHRP does not need to know which members of a list failed. It reacts to the list's final state in the same way as it would to any other object.

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# no standby 10 track 10
R1(config-subif)# standby 10 track 20 decrement 20
```

Only one decrement of 20 is applied when object 20 goes Down, even if all three member objects are Down.

Verify the member states and list state:

```text
R1# show track 20
R1# show track 23
R1# show track 24
R1# show track brief
R1# show standby brief
```

Avoid creating circular dependencies between lists and their members. Also consider whether a probe depends on the very FHRP or routing decision that it controls, as this can cause repeated failover and recovery.

---

## VRRPv2 Object Tracking

VRRP uses the same locally defined tracking objects as HSRP, but its group configuration syntax is different.

Restore the baseline network and remove the HSRP group on VLAN 10 from both routers before switching to VRRP. Ensure the routers are using the VRRPv2 configuration model, as described in [VRRP Operation and Configuration](vrrp.md).

### R1

```text
track 1 interface Ethernet0/0 line-protocol
!
interface Ethernet0/1.10
 vrrp 10 priority 110
 vrrp 10 track 1 decrement 20
 vrrp 10 ip 192.168.10.254
```

### R2

```text
track 1 interface Ethernet0/0 line-protocol
!
interface Ethernet0/1.10
 vrrp 10 priority 100
 vrrp 10 track 1 decrement 20
 vrrp 10 ip 192.168.10.254
```

PC1 continues using `192.168.10.254` as its default gateway. Clear its ARP cache if it retains the previous HSRP MAC address.

With default VRRP preemption enabled, R2 becomes master when R1's priority drops to 90. R1 becomes master again after its priority returns to 110 and preemption takes effect.

The default decrement is 10 when no explicit decrement is specified. Multiple object decrements can be combined; verify the resulting priority using `show vrrp`.

### IP Address Owner Restriction

An IP address owner has VRRP priority 255. Cisco documents that object tracking cannot reduce this fixed priority.

If the VIP is R1's own interface address, reducing the priority through ordinary object tracking is not a reliable failover mechanism. Use a separate VIP, such as `192.168.10.254`, if the design requires priority-based conditional failover.

Do not confuse this with the nonowner priority of 254, which can be configured and reduced by tracking.

---

## VRRPv3 Object Tracking

VRRPv3 uses an address-family configuration submode. Remove the previous VRRPv2 configuration before changing the global VRRP version on both routers.

On R1:

```text
track 1 interface Ethernet0/0 line-protocol
!
fhrp version vrrp v3
!
interface Ethernet0/1.10
 vrrp 10 address-family ipv4
  priority 110
  track 1 decrement 20
  address 192.168.10.254 primary
  exit-vrrp
```

On R2:

```text
track 1 interface Ethernet0/0 line-protocol
!
fhrp version vrrp v3
!
interface Ethernet0/1.10
 vrrp 10 address-family ipv4
  priority 100
  track 1 decrement 20
  address 192.168.10.254 primary
  exit-vrrp
```

The object is configured globally, but the tracking action is configured inside the VRRP group and address family.

VRRPv3 can also consume IPv6 route or interface objects. The address family of the FHRP group and the type of object tracked are separate choices. Select the condition that actually represents gateway health for the intended traffic.

### VRRPv3 Group Shutdown

Cisco also documents a tracking shutdown action for VRRPv3 on supported images:

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# vrrp 10 address-family ipv4
R1(config-if-vrrp)# no track 1
R1(config-if-vrrp)# track 1 shutdown
```

This disables the VRRP group when object 1 is Down instead of decrementing its priority.

Check `track 1 ?` in the VRRPv3 submode. Support for the shutdown option may vary by platform and release. The normal VRRPv2 tracking syntax uses a priority decrement.

### FHRP Tracking Syntax Summary

| Protocol | Configuration mode | Decrement | Conditional shutdown |
|---|---|---|---|
| HSRP | Interface | `standby 10 track 1 decrement 20` | `standby 10 track 1 shutdown` |
| VRRPv2 | Interface | `vrrp 10 track 1 decrement 20` | Not part of the usual VRRPv2 tracking syntax |
| VRRPv3 | VRRP address-family | `track 1 decrement 20` | `track 1 shutdown` (where supported) |

---

## HSRP BFD Peering

**Bidirectional Forwarding Detection (BFD)** can accelerate the detection of an HSRP peer failure on supported platforms. This is different from tracking the upstream route or an IP SLA destination.

For example, on the LAN subinterface of both HSRP routers, a supported configuration is:

```text
interface Ethernet0/1.10
 bfd interval 100 min_rx 100 multiplier 3
 standby bfd
```

HSRP's BFD integration is normally enabled when BFD is configured and supported. The `standby bfd` interface command enables or reenables that integration; `no standby bfd` disables it on the interface. The corresponding global control is `standby bfd all-interfaces`.

Verify BFD sessions and HSRP state independently:

```text
show bfd neighbors
show standby
```

BFD peering across the LAN can detect that the peer has become unreachable. It does not by itself detect the loss of R1's upstream route when R1 remains reachable on VLAN 10.

This is a secondary topic for CCIE EI. Practice it if the chosen IOL image supports the relevant commands and establishes an operational BFD session.

---

## Verification and Troubleshooting

| Command | Purpose |
|---|---|
| `show track` | Inspect object states and registered clients |
| `show track 1` | Inspect one object |
| `show track brief` | Summarize tracking states |
| `show track timers` | Inspect tracking polling intervals |
| `show track resolution` | Inspect metric resolutions |
| `show ip sla configuration 10` | Check SLA parameters and scheduling |
| `show ip sla statistics 10` | Check probe results and return codes |
| `show ip route 3.3.3.3` | Check the route used in the IPv4 test |
| `show standby Ethernet0/1.10` | Check HSRP state, effective priority, and tracking |
| `show vrrp` | Check VRRP state, effective priority, and tracking |
| `show arp` (PC1) | Check the virtual gateway's MAC address |

Troubleshoot in the following order:

1. Verify the underlying failure: interface status, route presence, or SLA result.
2. Verify the tracked object changes to the expected state.
3. For a list, check its members and the combined state independently.
4. Verify the FHRP group references the correct local object number and action.
5. Check the operational priority, including all active decrements.
6. Check peer priority and preemption settings. For VRRP, check whether the group is an IP address owner.
7. Account for probe scheduling, tracking delays, routing convergence, and FHRP timers.
8. Verify remote connectivity from PC1. A correct FHRP state does not prove that routing works.

---

## Practice Exercises

Restore the baseline network and remove unrelated tracking associations before each exercise. Use VLAN 10 and the existing virtual gateway address.

### Exercise 1: HSRP Conditional Failover

Configure HSRP so that R1 is preferred whenever both routers have working upstream links.

- Use priorities 120 on R1 and 100 on R2.
- If either router loses its upstream link, reduce its priority by 30.
- Automatically restore R1 as active after recovery.
- Delay reporting a recovered link by 10 seconds.

Test both uplink failures individually. Verify object state, effective priority, active router, and PC1's connectivity to R3.

### Exercise 2: Combined Health Check

Configure R1 to monitor the route to R3's loopback and an IP SLA ICMP Echo operation targeting that loopback.

- Send probes every 5 seconds, with a timeout of 1 second.
- Reduce R1's HSRP priority by 30 if either condition fails.
- The total decrement must remain 30 even if both conditions fail.
- Ignore a failed probe that recovers in less than 5 seconds (apply a tracking down delay to the relevant SLA object).

Test an OSPF adjacency failure and a probe-only ACL failure. Verify the list and its individual members.

### Exercise 3: VRRP Conditional Failover

Replace HSRP with VRRPv2, then repeat with VRRPv3.

- Prefer R1 with priority 110 and use priority 100 on R2.
- Reduce R1's priority by 20 when its route to R3's loopback disappears.
- Verify that R2 takes over without explicitly enabling default VRRP preemption.
- Restore the route and verify failback.
- On supported VRRPv3 images, replace the decrement with a tracking shutdown action and compare the behavior.

The objective is to configure the feature from a requirement, predict the resulting election, and prove the behavior using both control-plane and data-plane verification.

---

## References

- [Cisco IOS XE 17.x: Configuring Enhanced Object Tracking](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_iap-eot-xe.html)
- [Cisco IOS IP Application Services Command Reference: Tracking Commands](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp/command/iap-cr-book/iap-t1.html)
- [Cisco IOS XE 17.x: IPv6 Route Tracking](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_iap-ipv6-route-track.html)
- [Cisco IOS XE: Configuring IP SLAs ICMP Echo Operations](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/ip-addressing/ip-addressing/m_sla_icmp_echo.html)
- [Cisco IOS XE: Configuring HSRP](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/network-services/network-services/m_fhp-hsrp-0.html)
- [Cisco IOS XE 17.x: HSRP Group Shutdown](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-hsrp-gshut.html)
- [Cisco IOS XE 17.x: Configuring VRRP](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-vrrp-0.html)
- [Cisco IOS First Hop Redundancy Protocols Command Reference: HSRP and VRRP Tracking](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/command/fhp-cr-book/fhp-s2.html)
