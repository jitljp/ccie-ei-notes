# Virtual Router Redundancy Service (VRRS)

**Virtual Router Redundancy Service (VRRS)** is a Cisco feature that allows multiple virtual gateways to share the redundancy state of a VRRPv3 group. It reduces the number of independent VRRP groups required when providing default gateway redundancy across many subinterfaces.

VRRS is similar in purpose to [HSRP Multiple Group Optimization (MGO)](mgo.md), but its configuration model is different.

**Platform note:** VRRS requires VRRPv3 and is not supported on every Cisco software image. If the `vrrs leader` or `vrrs pathway` command is unavailable on your IOL image, focus on the concepts and syntax rather than spending time finding an alternative lab platform.

## VRRS Operation

VRRS separates redundancy decisions from the virtual gateways that depend on those decisions.

| Component | Function |
|---|---|
| VRRPv3 control group (leader) | Runs VRRP, elects the master, and supplies redundancy state to VRRS. |
| VRRS | Distributes state information locally to registered pathways and clients. |
| VRRS pathway | Provides a virtual gateway whose forwarding state depends on the leader. |
| Other VRRS clients | Applications that use redundancy notifications to control their own operation. |

A leader and its pathways are associated using a **name**. The pathway does not run its own VRRP election and does not require a separate VRID.

For the gateway redundancy use case, configure pathways on subinterfaces without VRRP that share the leader's physical interface. A pathway must also be operational locally before it can forward traffic.

VRRS itself is not a new on-the-wire FHRP and does not synchronize application session state between routers. The VRRPv3 control group performs the inter-router negotiation.

---

## Lab Topology

Use the shared IOL lab topology in [4.5.a First-Hop Redundancy Protocols](../overview.md).

Configure VLAN 10 as the control VLAN and VLAN 20 as the dependent VLAN.

```text
                  R1                         R2
             E0/1.10                    E0/1.10
          VRRPv3 group 10            VRRPv3 group 10
          Leader: JITL                 Leader: JITL
            Master                       Backup
               |                            |
               |     VRRP advertisements    |
               +----------- VLAN 10 --------+
                           VIP .254
                              |
                             PC1

             E0/1.20                    E0/1.20
          Pathway: JITL              Pathway: JITL
             Active                     Inactive
               |                            |
               +----------- VLAN 20 --------+
                           VIP .254
                              |
                             PC2
```

Both VLANs use the existing trunks to SW1. The diagram represents their logical connectivity, not additional physical links.

| VLAN | Interface | Redundancy Mechanism | Virtual IP | Virtual MAC |
|---|---|---|---|---|
| 10 | E0/1.10 | VRRPv3 group 10 | `192.168.10.254` | `0000.5E00.010A` |
| 20 | E0/1.20 | VRRS pathway | `192.168.20.254` | `0200.0000.0020` |

The VLAN 20 virtual MAC is an explicitly chosen locally administered unicast MAC address. Use the same value on both routers and ensure that it does not conflict with another device or virtual gateway on the LAN.

R1 should initially provide the virtual gateway for both VLANs. R2 should take over both when it becomes the VRRP master in VLAN 10.

## Configuration

Start with the baseline routing and interface configuration. Remove any previous HSRP groups, VRRP groups, and VRRS pathways on the two LAN subinterfaces. Remove incompatible VRRPv2 configuration elsewhere on the device before enabling VRRPv3 globally.

### R1

```text
R1(config)# fhrp version vrrp v3
R1(config)# interface Ethernet0/1.10
R1(config-subif)# vrrp 10 address-family ipv4
R1(config-if-vrrp)# address 192.168.10.254 primary
R1(config-if-vrrp)# priority 120
R1(config-if-vrrp)# preempt
R1(config-if-vrrp)# vrrs leader JITL
R1(config-if-vrrp)# exit
R1(config-subif)# exit
R1(config)# interface Ethernet0/1.20
R1(config-subif)# vrrs pathway JITL
R1(config-if-vrrs-pw)# mac address 0200.0000.0020
R1(config-if-vrrs-pw)# address 192.168.20.254
```

### R2

```text
R2(config)# fhrp version vrrp v3
R2(config)# interface Ethernet0/1.10
R2(config-subif)# vrrp 10 address-family ipv4
R2(config-if-vrrp)# address 192.168.10.254 primary
R2(config-if-vrrp)# priority 100
R2(config-if-vrrp)# preempt
R2(config-if-vrrp)# vrrs leader JITL
R2(config-if-vrrp)# exit
R2(config-subif)# exit
R2(config)# interface Ethernet0/1.20
R2(config-subif)# vrrs pathway JITL
R2(config-if-vrrs-pw)# mac address 0200.0000.0020
R2(config-if-vrrs-pw)# address 192.168.20.254
```

The `vrrs leader` command registers the VRRP group under the name `JITL`. The `vrrs pathway` command binds the dependent gateway to that name on the same router. Use matching names in the local leader and pathway configurations; the VRID and normal VRRP settings must match between the two routers.

The `mac address` and `address` commands define the pathway's own virtual MAC and virtual IP. They do not change the addresses of the VRRP control group.

### PC1 and PC2

Both hosts are IOL routers operating as hosts (`no ip routing`).

```text
PC1(config)# ip default-gateway 192.168.10.254
PC2(config)# ip default-gateway 192.168.20.254
```

If the hosts have cached virtual MAC addresses from earlier exercises, use `clear arp-cache` before testing.

---

## Verification

On R1 and R2:

```text
show vrrp
show vrrp brief
show vrrs server
show vrrs pathway
```

Expected states after convergence:

| Device | VRRP Group 10 | VLAN 20 Pathway |
|---|---|---|
| R1 | Master | ACTIVE |
| R2 | Backup | INACTIVE |

### Interpreting Pathway State

| State | Meaning |
|---|---|
| ACTIVE | The leader is master and the pathway is ready to provide its gateway. |
| INACTIVE | The pathway is ready but does not currently own the gateway, for example when the leader is backup. |
| NOT READY | The pathway cannot operate, for example because the leader is uninitialized or local readiness requirements are not met. |

In `show vrrs pathway`, check the tag name, interface, state, virtual MAC, and virtual address list. The evaluation flags help identify problems with the leader association, interface, or address configuration. `Default Pathway=0` identifies an explicitly configured pathway; `Default Pathway=1` identifies one created internally by VRRP.

On both PCs:

```text
ping 3.3.3.3
show arp
```

PC1 should learn `0000.5E00.010A` for its default gateway. PC2 should learn `0200.0000.0020`.

On SW1:

```text
show mac address-table vlan 10
show mac address-table vlan 20
```

After generating traffic from both PCs, check that the two virtual MAC addresses are learned toward R1 on E0/0.

If using a packet capture, filter for `vrrp`. VRRP group 10 sends periodic advertisements on VLAN 10. VLAN 20 does not need its own independent VRRP advertisement stream for the configured VRRS pathway.

## Failover

### Control Group Failure

Shut down R1's control subinterface:

```text
R1(config)# interface Ethernet0/1.10
R1(config-subif)# shutdown
```

R2 should become the master of VRRP group 10. Its VLAN 20 pathway should also become active, even though R2's VLAN 20 interface has not changed state.

Verify the VRRP and pathway states and ping `3.3.3.3` from both PCs. The virtual IP and MAC addresses remain the same, but the switch should learn the virtual MAC addresses toward R2.

Restore R1:

```text
R1(config-subif)# no shutdown
```

R1 should preempt R2 because it has a higher VRRP priority. Both gateways should return to R1.

### Pathway-Only Failure

Shut down R1's E0/1.20 while leaving E0/1.10 up.

```text
R1(config)# interface Ethernet0/1.20
R1(config-subif)# shutdown
```

The control group may remain master on R1. R2's pathway does not run an independent election and therefore cannot take over solely because R1's pathway interface failed. This can cause a loss of connectivity in VLAN 20 while VLAN 10 continues operating normally.

Verify both states and test connectivity from both PCs. Restore E0/1.20 before continuing.

### Object Tracking

To tie both virtual gateways to upstream reachability, configure object tracking on the **control group**, not on an independent VRRP group in VLAN 20.

For example, track R1's upstream interface:

```text
R1(config)# track 20 interface Ethernet0/0 line-protocol
R1(config-track)# exit
R1(config)# interface Ethernet0/1.10
R1(config-subif)# vrrp 10 address-family ipv4
R1(config-if-vrrp)# track 20 decrement 30
```

If the tracked object goes Down, R1's priority decreases from 120 to 90. With preemption enabled, R2 (priority 100) should take over the leader and activate its pathway.

Configure equivalent tracking on R2 if both routers should respond to their own upstream failures. Route or IP SLA tracking can also be used, as described in [Object Tracking and Conditional Failover](tracking.md).

A pathway-interface failure can also be tracked by the control group if the design requires all associated gateways to move together when that interface fails. This trades independent gateway placement for coordinated failover.

---

## VRRS vs. HSRP MGO

| Feature | HSRP MGO | VRRS |
|---|---|---|
| Control protocol | HSRP | VRRPv3 |
| Named control group | `standby <group> name <name>` | `vrrs leader <name>` |
| Dependent gateway | HSRP client group | VRRS pathway |
| Association command | `standby <group> follow <name>` | `vrrs pathway <name>` |
| Dependent group number | HSRP group number | No separate VRID required |
| Gateway election | Per master group | Per control group |

Both mechanisms reduce control-plane overhead by grouping gateways that should move together. Unlike the independent groups in [Load Sharing Using Multiple FHRP Groups](load-sharing.md), gateways associated with the same leader cannot be assigned independent election priorities.

## Troubleshooting

| Symptom | Check |
|---|---|
| `vrrs` commands unavailable | VRRPv3 enabled globally; software image and interface support. |
| Pathway not associated with a leader | Matching local leader/pathway names and same parent interface. |
| Unexpected pathway state | VRRP leader state, pathway evaluation flags, and interface status. |
| Both routers active for a gateway | VRRP communication on VLAN 10, matching VRID and virtual IP, and consistent configuration. |
| Correct state but no host connectivity | Host gateway, virtual MAC configuration, ARP, VLAN connectivity, and routing. |
| Upstream failure does not trigger takeover | Tracking association, effective priorities, and preemption on the competing router. |

## Practice Exercises

### Exercise 1: Leader and Pathway

Using the baseline topology:

1. Configure VRRPv3 group 10 on VLAN 10, with R1 preferred over R2.
2. Register the group with the name `JITL` and configure VLAN 20 as a pathway.
3. Verify that both PCs can reach R3's Loopback0.
4. Shut down R1's E0/1.10 and verify that both gateways move to R2.
5. Restore E0/1.10 and verify recovery.
6. Shut down only E0/1.20 on R1 and explain the resulting behavior.
7. Restore the interface.

### Exercise 2: Coordinated Failover

1. Configure tracking of the upstream link on each router.
2. Set priority decrements so that the healthy router becomes master when the preferred router loses upstream connectivity.
3. Shut down R1's E0/0 and verify the effective VRRP priority, leader state, pathway state, and host connectivity.
4. Restore the link and verify that R1 resumes responsibility for both gateways.
5. Optionally replace interface tracking with route or IP SLA tracking and repeat the test.

VRRS is a lower-priority topic for CCIE EI than standard VRRPv2/v3, tracking, and independent multiple-group operation. Focus on the leader/pathway relationship, configuration syntax, and limitations of coordinated failover. The blueprint does not explicitly list VRRS as a separate objective.

## References

- [Cisco IOS XE 17.x: Virtual Router Redundancy Service](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_vrrs-for-vrrpv3-xe.html)
- [Cisco IOS XE 17.x: VRRPv3 Protocol Support](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhrp-vrrpv3-xe.html)
- [Cisco IOS XE 17.x: VRRPv3 Object Tracking Integration](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ntw-servs/b-network-services/m_fhrp-vrrpv3-obj-trk.html)
