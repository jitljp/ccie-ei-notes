# HSRP Multiple Group Optimization (MGO)

**HSRP Multiple Group Optimization (MGO)** reduces the control-plane overhead of running many HSRP groups on subinterfaces of the same physical interface.

Instead of having every group independently negotiate its active and standby routers, one HSRP group performs the election and other groups follow its state.

Use the shared IOL lab topology in [4.5.a First-Hop Redundancy Protocols](../overview.md).

## MGO Operation

Consider two routers connected to a switch via 802.1Q trunks. Each router has hundreds of subinterfaces, each with its own HSRP group.

Without MGO, each group runs its own HSRP election, exchanges Hello messages, and maintains its own protocol timers. This consumes CPU resources and generates control-plane traffic even if every group is intended to use the same active router.

MGO introduces two roles:

| Role | Function |
|---|---|
| Master (primary) group | Runs ordinary HSRP and determines which router is active. |
| Client (subordinate) group | Uses the locally configured master group's state rather than conducting its own election. |

The term **master group** describes a group's role in MGO, not the state of a router. Both R1 and R2 configure the master group, but only one router is active for it at a time.

```text
                 R1                            R2
          E0/1 (trunk)                  E0/1 (trunk)
                |                              |
   E0/1.10  Group 10 (Active)      Group 10 (Standby)  E0/1.10
            Name: HSRP-MASTER     Name: HSRP-MASTER
                |                              |
             follows                        follows
                |                              |
   E0/1.20  Group 20 (Active)      Group 20 (Standby)  E0/1.20
                |                              |
                +------------ SW1 -------------+
                             /   \
                           PC1   PC2
                        VLAN 10  VLAN 20
```

Each client retains its own virtual IP and virtual MAC. MGO changes how forwarding responsibility is determined, not the host's gateway configuration.

When the master group's state changes, its clients transition after short randomized delays. This spreads the processing load when many groups change state.

Client groups do not exchange election messages or independently monitor their peers. They still send MAC refresh traffic when active to maintain the switch's forwarding entries.

## Configuration

Start with the baseline topology. Remove any previous IPv4 HSRP or VRRP groups from E0/1.10 and E0/1.20, and restore normal interface MAC addresses and routing settings. Keep PC1 in VLAN 10 and PC2 in VLAN 20.

Configure the following groups:

| VLAN | Interface | Group | Role | Virtual IP |
|---|---|---|---|---|
| 10 | E0/1.10 | 10 | Master | `192.168.10.254` |
| 20 | E0/1.20 | 20 | Client | `192.168.20.254` |

R1 should initially be active for both groups. R2 should take over both groups if R1 loses its upstream connection.

### R1

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# standby version 2
R1(config-subif)# standby 10 ip 192.168.10.254
R1(config-subif)# standby 10 priority 120
R1(config-subif)# standby 10 preempt
R1(config-subif)# standby 10 name HSRP-MASTER
R1(config-subif)# exit
R1(config)# interface Ethernet0/1.20
R1(config-subif)# standby version 2
R1(config-subif)# standby 20 ip 192.168.20.254
R1(config-subif)# standby 20 follow HSRP-MASTER
```

### R2

```text
R2(config)# interface Ethernet0/1.10
R2(config-subif)# standby version 2
R2(config-subif)# standby 10 ip 192.168.10.254
R2(config-subif)# standby 10 priority 100
R2(config-subif)# standby 10 preempt
R2(config-subif)# standby 10 name HSRP-MASTER
R2(config-subif)# exit
R2(config)# interface Ethernet0/1.20
R2(config-subif)# standby version 2
R2(config-subif)# standby 20 ip 192.168.20.254
R2(config-subif)# standby 20 follow HSRP-MASTER
```

The example uses HSRPv2 on both routers. HSRP version 2 is not what enables MGO; the `follow` configuration does.

### PC1 and PC2

The IOL hosts retain their original interface IP addresses. Configure their default gateways:

```text
PC1(config)# ip default-gateway 192.168.10.254
PC2(config)# ip default-gateway 192.168.20.254
```

### Named Master Group

```text
R1(config-subif)# standby 10 name HSRP-MASTER
```

The `standby name` command associates a name with an HSRP group. Group names must be unique within a router.

The client identifies its master using this name, not the master group's number or VIP. The reference is local to the router; the name does not replace the group number used in the HSRP election between peers. Using consistent names on R1 and R2 makes the design easier to verify.

### Client Group

```text
R1(config-subif)# standby 20 follow HSRP-MASTER
```

Group 20 now follows the locally named group 10. It requires no independently configured election timers, priority, or preemption.

Configure the following relationship on both routers. Configuring it on only one router would leave the other attempting ordinary HSRP operation for the client group.

**The master and client groups must reside on the same physical interface.** Here, E0/1.10 and E0/1.20 are both subinterfaces of E0/1. A client on E0/2.20 could not follow a master on E0/1.10.

Groups cannot form a chain of dependencies: a group that controls other groups cannot itself be configured to follow another group.

## MAC Refresh Interval

Because a client group does not generate normal periodic HSRP election traffic, it uses periodic MAC refresh packets to keep its virtual MAC learned by the connected switches.

The documented default refresh interval is **10 seconds**, and the maximum configurable interval is 255 seconds.

Configure a refresh interval of 30 seconds on the parent interface of both routers:

```text
R1(config)# interface Ethernet0/1
R1(config-if)# standby mac-refresh 30

R2(config)# interface Ethernet0/1
R2(config-if)# standby mac-refresh 30
```

Restore the default interval:

```text
R1(config-if)# no standby mac-refresh
```

`standby mac-refresh` is an interface-level command in the IOS XE 17.x MGO configuration guide. It does not change the master group's Hello or Hold timers and is not a failure-detection mechanism. Check CLI help if the command is unavailable on your IOL image.

## Verification

```text
R1# show standby brief
R1# show standby Ethernet0/1.10
R1# show standby Ethernet0/1.20
R2# show standby brief
R2# show standby Ethernet0/1.20
SW1# show mac address-table dynamic
PC1# ping 3.3.3.3
PC2# ping 3.3.3.3
```

Expected steady-state forwarding roles:

| Group | R1 | R2 | Virtual MAC (HSRPv2) |
|---|---|---|---|
| 10 (master) | Active | Standby | `0000.0c9f.f00a` |
| 20 (client) | Active | Standby | `0000.0c9f.f014` |

On client groups, peer information may appear as `unknown` in `show standby` because clients do not maintain direct HSRP neighbor state. This is expected; verify the master group's peer information and the client's local forwarding state instead.

The switch should learn the two virtual MAC addresses in their respective VLANs through the trunk toward R1 when R1 is active for both groups.

If the hosts have cached a virtual MAC from an earlier exercise, clear the ARP cache and generate traffic again:

```text
PC1# clear arp-cache
PC2# clear arp-cache
```

## Object Tracking and Failover

Apply the upstream tracking policy to the master group rather than to each client. Use an unused tracking object number (60 in this example).

On R1:

```text
R1(config)# track 60 interface Ethernet0/0 line-protocol
R1(config-track)# exit
R1(config)# interface Ethernet0/1.10
R1(config-subif)# standby 10 track 60 decrement 30
```

On R2:

```text
R2(config)# track 60 interface Ethernet0/0 line-protocol
R2(config-track)# exit
R2(config)# interface Ethernet0/1.10
R2(config-subif)# standby 10 track 60 decrement 30
```

Both routers have preemption enabled on group 10. Therefore, a sufficient priority decrement on the active router can cause the healthy router to preempt it.

Shut down R1's upstream interface:

```text
R1(config)# interface Ethernet0/0
R1(config-if)# shutdown
```

Expected results after convergence:

| Group | R1 | R2 |
|---|---|---|
| 10 (master) | Standby, priority 90 | Active, priority 100 |
| 20 (client) | Standby | Active |

R2 takes over both VLANs as a consequence of a single master-group election. Both hosts should regain reachability to R3's loopback after routing and HSRP converge.

Restore E0/0 on R1 using `no shutdown`. Its master-group priority returns to 120, so R1 preempts R2 and the client group follows. A brief interruption is possible if HSRP preempts before OSPF converges; the preemption delay or route tracking techniques in [Object Tracking and Conditional Failover](tracking.md) can be used to address this.

## Restrictions and Design Considerations

### Client Group Settings

A client's locally configured priority, election timers, and preemption settings have no operational effect while it follows another group. IOS may warn that such settings are ineffective.

For example:

```text
R2(config)# interface Ethernet0/1.20
R2(config-subif)# standby 20 priority 150
```

This does not make R2 active for VLAN 20 while R1 is active for the master group. Change the master group's policy to control all its clients, or remove the following relationship to restore an independent election.

### Independent Client Failures

A major tradeoff of MGO is that the client group cannot independently detect a peer failure and elect another active router.

For example, shut down only R1's client subinterface, E0/1.20, while leaving E0/1.10 and the upstream interface operational.

R2 remains standby for group 10. Consequently, its group 20 does not independently take over simply because R1's group 20 is unavailable. PC2 can lose connectivity, even though the standby router and its VLAN 20 subinterface are operational.

Restore R1's E0/1.20 after the test.

MGO is therefore best suited to groups that share the same failure domain and should change forwarding responsibility together. If independent VLAN-level failures must trigger failover, use independent groups or design the master group's tracking policy to detect the relevant failure conditions.

### MGO vs. Multiple HSRP Groups

| Feature | Independent HSRP groups | MGO client groups |
|---|---|---|
| Elections | Separate for each group | Performed by the master group |
| Priority and preemption | Per group | Determined by the master group |
| Peer failure detection | Independent | Dependent on the master group |
| Load sharing | Different routers can be active for different groups | Clients of a given master move together |
| Control-plane overhead | Increases with group count | Reduced election traffic |

MGO and load sharing are not mutually exclusive. Where supported, groups can be organized under separate independent master groups, with each set preferring a different router. However, clients following the same master cannot independently select opposite active routers.

## Removing MGO

To return group 20 to ordinary HSRP, remove its following relationship on both routers:

```text
R1(config)# interface Ethernet0/1.20
R1(config-subif)# no standby 20 follow HSRP-MASTER

R2(config)# interface Ethernet0/1.20
R2(config-subif)# no standby 20 follow HSRP-MASTER
```

The configured VIP remains. Configure the appropriate priority, preemption, and timers on both routers for independent group operation. Restore any settings changed during the exercises before proceeding.

## Practice Exercises

### Exercise 1: Configure MGO

1. Configure group 10 as the master and group 20 as its client on both routers.
2. Make R1 active for both VLANs and verify both hosts can reach R3.
3. Configure a higher priority on R2's client group and verify that it does not take over independently. Remove the unnecessary setting afterward.

### Exercise 2: Test Failure Domains

1. Configure upstream interface tracking on the master group and test an R1 upstream failure.
2. Verify that both groups change forwarding responsibility.
3. Restore R1 and verify preemption.
4. Shut down only R1's client subinterface and explain why R2's client group does not independently take over.
5. Restore the interface, remove the following relationship on both routers, and compare independent HSRP behavior.

## References

- [Cisco IOS XE 17.x: FHRP - HSRP Multiple Group Optimization](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhp-hsrp-mgo.html)
- [Cisco IOS First Hop Redundancy Protocols Command Reference: standby follow, standby name, standby mac-refresh](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/command/fhp-cr-book/fhp-s2.html)

**Platform note:** MGO and MAC refresh support depend on the IOS/IOS XE image. The examples are based on Cisco documentation and have not been validated on the lab's IOL release.
