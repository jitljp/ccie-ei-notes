# EEM Monitoring Events and Event Correlation

EEM can monitor the operational state of a network device and automatically execute actions in response to changes.

In addition to the syslog, CLI, and timer events covered in the previous sections, EEM supports several event detectors for monitoring device conditions directly.

This section covers:

- Interface counter events
- Object tracking events
- SNMP events
- Entry and exit criteria
- Multiple event correlation

---

## Interface Counter Events

The `event interface` command allows EEM to monitor an interface counter or operational statistic and trigger an applet when a specified condition is met.

For example, EEM can monitor:

- Input and output errors
- CRC errors
- Dropped packets
- Interface resets
- Broadcast traffic
- Traffic rates
- Interface load

Unlike a syslog event, an interface counter event does not require the device to generate a syslog message.

EEM periodically samples the specified parameter and evaluates it against the configured criteria.

### Basic Configuration

The basic syntax is:

```text
R1(config-applet)# event interface name <interface> parameter <parameter> entry-op <operator> entry-val <value> entry-type {value | increment | rate} poll-interval <seconds>
```

| Parameter | Purpose |
|---|---|
| `name` | Interface to monitor |
| `parameter` | Counter or statistic to monitor |
| `entry-op` | Comparison operator |
| `entry-val` | Threshold value |
| `entry-type` | How the monitored value is evaluated |
| `poll-interval` | Interval between samples, in seconds |

Use context-sensitive help to identify the available interface parameters:

```text
R1(config-applet)# event interface name Ethernet0/0 parameter ?
```

The available parameters may depend on the platform and IOS XE version.

Some useful parameters are:

| Parameter | Description |
|---|---|
| `input_errors` | Total input errors |
| `input_errors_crc` | CRC errors |
| `output_errors` | Total output errors |
| `input_packets_dropped` | Input queue drops |
| `output_packets_dropped` | Output queue drops |
| `interface_resets` | Interface resets |
| `receive_broadcasts` | Received broadcast and multicast packets |
| `receive_rate_pps` | Receive rate in packets per second |
| `transmit_rate_pps` | Transmit rate in packets per second |
| `rxload` | Receive load, expressed as a fraction of 255 |
| `txload` | Transmit load, expressed as a fraction of 255 |

### Comparison Operators

EEM supports the following comparison operators:

| Operator | Meaning |
|---|---|
| `eq` | Equal to |
| `ne` | Not equal to |
| `gt` | Greater than |
| `ge` | Greater than or equal to |
| `lt` | Less than |
| `le` | Less than or equal to |

These operators are also used by the SNMP event detector.

---

## Entry Types

The `entry-type` keyword determines how EEM interprets the monitored value.

Three entry types are available:

| Entry Type | Monitors |
|---|---|
| `value` | Current value |
| `increment` | Change from a reference value |
| `rate` | Average rate of change |

### Value

The `value` entry type compares the current value directly against the configured threshold.

For example:

```text
R1(config)# event manager applet CRC-THRESHOLD
R1(config-applet)# event interface name Ethernet0/0 parameter input_errors_crc entry-op ge entry-val 100 entry-type value poll-interval 10
R1(config-applet)# action 0010 syslog msg "CRC error counter has reached at least 100"
```

EEM samples the CRC error counter every 10 seconds.

The entry condition is satisfied when the counter is greater than or equal to 100.

Note that this includes errors that accumulated before the applet was registered.

Also, because no exit criteria are configured, the applet can continue to trigger on subsequent polls while the condition remains satisfied.

### Increment

The `increment` entry type monitors how much a counter has changed.

For example:

```text
R1(config)# event manager applet CRC-INCREASE
R1(config-applet)# event interface name Ethernet0/0 parameter input_errors_crc entry-op ge entry-val 10 entry-type increment poll-interval 5
R1(config-applet)# action 0010 syslog msg "CRC error counter has increased by at least 10"
```

EEM samples the CRC error counter every 5 seconds.

The applet is triggered when the counter increases by at least 10 relative to its reference value.

Initially, the reference value is the first sample. After an event is triggered, the counter value at the time of the event becomes the new reference value.

For example:

| Time | Counter | Increase | Event Triggered? |
|---|---:|---:|---|
| 0 seconds | 100 | 0 | No |
| 5 seconds | 103 | 3 | No |
| 10 seconds | 107 | 7 | No |
| 15 seconds | 110 | 10 | Yes |
| 20 seconds | 114 | 4 | No |
| 25 seconds | 120 | 10 | Yes |

The `increment` entry type does NOT necessarily measure the increase during a single polling interval.

In this example, the first event is triggered after 15 seconds, even though the polling interval is 5 seconds.

### Rate

The `rate` entry type monitors the average change in the sampled value.

The optional `average-factor` keyword controls the number of samples used in the calculation.

```text
R1(config-applet)# event interface name Ethernet0/0 parameter input_errors entry-op ge entry-val 10 entry-type rate poll-interval 5 average-factor 4
```

The averaging period is determined by:

```text
Averaging period = Polling interval × Average factor
```

In this example:

```text
5 × 4 = 20 seconds
```

Be careful not to confuse a parameter that already represents a rate with the `rate` entry type.

For example, to monitor whether the current receive rate exceeds 1000 packets per second, use:

```text
R1(config-applet)# event interface name Ethernet0/0 parameter receive_rate_pps entry-op gt entry-val 1000 entry-type value poll-interval 5
```

The `receive_rate_pps` parameter already represents a traffic rate. Therefore, the `value` entry type is appropriate.

Using `entry-type rate` instead would monitor changes in that statistic.

---

## Exit Criteria

After an entry condition is satisfied, EEM temporarily disables monitoring for that event.

The exit criteria determine when monitoring is reenabled.

This is sometimes referred to as rearming the event detector.

If no exit criteria are configured, monitoring is reenabled immediately. Therefore, an applet can trigger repeatedly if its entry condition remains satisfied.

There are two common methods of configuring exit criteria:

- A recovery threshold
- A time interval

### Exit Threshold

The `exit-op` and `exit-val` keywords specify a condition that must be satisfied before monitoring is reenabled.

For example:

```text
R1(config)# event manager applet HIGH-RX-LOAD
R1(config-applet)# event interface name Ethernet0/0 parameter rxload entry-op ge entry-val 204 entry-type value poll-interval 5 exit-op le exit-val 127 exit-type value
R1(config-applet)# action 0010 syslog msg "High receive load detected on Ethernet0/0"
```

The `rxload` parameter expresses interface receive load as a fraction of 255.

Therefore:

- 204 represents approximately 80% utilization.
- 127 represents approximately 50% utilization.

The applet is triggered when the receive load reaches at least 204.

Afterward, the event detector is not rearmed until the receive load falls to 127 or lower.

For example:

| Receive Load | Result |
|---:|---|
| 100 | Monitoring |
| 205 | Applet triggered |
| 220 | Waiting for exit condition |
| 180 | Waiting for exit condition |
| 125 | Monitoring reenabled |
| 210 | Applet triggered again |

Using different entry and exit thresholds prevents repeated triggering when a monitored value fluctuates around a single threshold.

This technique is known as hysteresis.

### Exit Timer

The `exit-time` keyword specifies how long EEM must wait after an event before reenabling monitoring.

For example:

```text
R1(config)# event manager applet HIGH-TRAFFIC
R1(config-applet)# event interface name Ethernet0/0 parameter receive_rate_pps entry-op ge entry-val 1000 entry-type value poll-interval 5 exit-time 60
R1(config-applet)# action 0010 syslog msg "High traffic rate detected on Ethernet0/0"
```

When the receive rate reaches at least 1000 packets per second, the applet is triggered.

EEM waits 60 seconds before reenabling monitoring for the event.

If the entry condition is still satisfied after monitoring resumes, the applet can be triggered again.

The `exit-time` keyword is useful for preventing excessive applet executions and syslog messages.

### Combining Exit Conditions

The `exit-comb` keyword allows a recovery threshold and an exit timer to be combined.

| Keyword | Requirement to Rearm |
|---|---|
| `exit-comb or` | Either exit condition must be satisfied |
| `exit-comb and` | Both exit conditions must be satisfied |

For example:

```text
R1(config-applet)# event interface name Ethernet0/0 parameter rxload entry-op ge entry-val 204 entry-type value poll-interval 5 exit-comb and exit-op le exit-val 127 exit-type value exit-time 60
```

Monitoring is reenabled only after both conditions are satisfied:

1. The receive load is 127 or lower.
2. At least 60 seconds have elapsed since the event was triggered.

### Polling Interval vs. Exit Time vs. Maximum Runtime

Do not confuse these three parameters.

| Parameter | Purpose |
|---|---|
| `poll-interval` | Frequency of sampling the monitored value |
| `exit-time` | Waiting period before the event detector can be rearmed |
| `maxrun` | Maximum execution time of an individual applet invocation |

The exit criteria control event monitoring, not how long the applet's actions are allowed to execute.

---

## Object Tracking Events

The `event track` command allows an EEM applet to respond to changes in the state of a tracked object.

EEM can monitor tracked objects associated with:

- Interface line protocol
- IP routing
- Route reachability
- IP SLA operations
- Boolean tracking lists

EEM does not need to know how the tracked object determines its state.

It simply receives notifications from the object tracking subsystem.

### Configuration

The basic syntax is:

```text
R1(config-applet)# event track <object-number> state {up | down | any}
```

| State | Trigger |
|---|---|
| `up` | The tracked object transitions to Up |
| `down` | The tracked object transitions to Down |
| `any` | The tracked object changes to either state |

For example, configure Track 1 to monitor the line protocol state of Ethernet0/0:

```text
R1(config)# track 1 interface Ethernet0/0 line-protocol
```

Then configure an EEM applet to monitor Track 1:

```text
R1(config)# event manager applet LINK-DOWN
R1(config-applet)# event track 1 state down
R1(config-applet)# action 0010 syslog msg "Tracked interface is down"
```

When Track 1 transitions to the Down state, EEM executes the applet.

Unlike interface counter events, track events are based on state transitions rather than EEM periodically sampling a counter.

The applet is not continuously triggered while the tracked object remains down.

### Monitoring Both States

The `any` keyword allows one applet to respond to both Up and Down transitions.

```text
R1(config)# event manager applet TRACK-CHANGE
R1(config-applet)# event track 1 state any
R1(config-applet)# action 0010 syslog msg "Track $_track_number changed state to $_track_state"
```

The track event detector provides two useful built-in variables:

| Variable | Value |
|---|---|
| `$_track_number` | Tracked object number |
| `$_track_state` | New state (`up` or `down`) |

For example, the applet might generate the following message:

```text
%HA_EM-6-LOG: TRACK-CHANGE: Track 1 changed state to down
```

When the tracked object returns to the Up state:

```text
%HA_EM-6-LOG: TRACK-CHANGE: Track 1 changed state to up
```

These are illustrative syslog messages.

### Monitoring an IP SLA Operation

An EEM applet can indirectly monitor an IP SLA operation by monitoring a tracked object associated with it.

For example:

```text
R1(config)# ip sla 10
R1(config-ip-sla)# icmp-echo 10.0.0.2
R1(config-ip-sla-echo)# frequency 5
R1(config-ip-sla-echo)# exit
R1(config)# ip sla schedule 10 life forever start-time now
R1(config)# track 10 ip sla 10 reachability
```

Configure an EEM applet to detect reachability changes:

```text
R1(config)# event manager applet REACHABILITY-CHANGE
R1(config-applet)# event track 10 state any
R1(config-applet)# action 0010 syslog msg "IP SLA reachability changed to $_track_state"
```

The relationship between these components is:

```text
IP SLA operation
       |
       v
Tracked object
       |
       v
EEM event detector
       |
       v
Applet actions
```

IP SLA performs the reachability test.

Object tracking maintains the Up or Down state.

EEM executes actions when the tracked state changes.

### Tracking Delays

Object tracking supports delays that prevent temporary state changes from immediately affecting dependent features.

For example:

```text
R1(config)# track 10 ip sla 10 reachability
R1(config-track)# delay down 15 up 30
```

The object tracking subsystem waits 15 seconds before reporting a Down transition and 30 seconds before reporting an Up transition.

The EEM applet responds to the reported tracking state, not directly to each IP SLA probe.

### Verification

Use the following commands to verify the IP SLA operation and tracked object:

```text
R1# show ip sla statistics 10
R1# show track 10
```

Verify the EEM applet:

```text
R1# show event manager policy registered
R1# show event manager history events
R1# show logging
```

---

## SNMP Events

The `event snmp` command allows EEM to monitor the value of an SNMP object identifier (OID).

This provides access to device statistics and operational information that might not be available through other EEM event detectors.

For example, EEM can monitor:

- CPU utilization
- Available memory
- Interface statistics
- Interface operational status
- Protocol-specific statistics

The SNMP event detector samples local MIB objects.

It does not require an external SNMP management station to poll the device.

Note that `event snmp` monitors OID values. It is different from the `event snmp-notification` event detector, which monitors SNMP notifications.

### Configuration

The basic syntax is:

```text
R1(config-applet)# event snmp oid <oid> get-type {exact | next} entry-op <operator> entry-val <value> entry-type {value | increment | rate} poll-interval <seconds>
```

Most of these parameters are the same as those used by the interface counter event detector.

The main differences are:

| Parameter | Purpose |
|---|---|
| `oid` | SNMP object identifier to monitor |
| `get-type exact` | Retrieve the specified OID instance |
| `get-type next` | Retrieve the next OID instance in MIB order |

Normally, use `get-type exact` when the OID of the required object instance is known.

### Identifying an Interface OID

Many interface-related SNMP objects are indexed by the interface's SNMP interface index (ifIndex).

Use the following command to display the interface indexes:

```text
R1# show snmp mib ifmib ifindex
```

For example, assume Ethernet0/0 has an ifIndex of 2.

The base OID of the `ifAdminStatus` object is:

```text
1.3.6.1.2.1.2.2.1.7
```

Therefore, the OID instance for Ethernet0/0 is:

```text
1.3.6.1.2.1.2.2.1.7.2
```

The final `.2` identifies the interface instance.

Do not assume that the ifIndex corresponds to the interface number. Verify the assigned ifIndex on the device.

The `ifAdminStatus` object uses the following values:

| Value | Administrative State |
|---|---|
| 1 | Up |
| 2 | Down |
| 3 | Testing |

### Example: Monitoring Interface Administrative Status

Assume that Ethernet0/0 has an ifIndex of 2.

Configure EEM to detect when the interface is administratively down:

```text
R1(config)# event manager applet ADMIN-DOWN
R1(config-applet)# event snmp oid 1.3.6.1.2.1.2.2.1.7.2 get-type exact entry-op eq entry-val 2 entry-type value exit-op eq exit-val 1 exit-type value poll-interval 5
R1(config-applet)# action 0010 syslog msg "Ethernet0/0 is administratively down"
```

EEM samples the OID every 5 seconds.

When its value is 2, the applet is triggered.

The exit condition requires the value to return to 1 before the event detector is rearmed.

Therefore, the applet does not repeatedly generate messages while the interface remains administratively down.

To test the applet:

1. Shut down Ethernet0/0.
2. Wait for EEM to sample the OID.
3. Verify that the applet was executed.
4. Enable Ethernet0/0.
5. Wait for the exit condition to be detected.
6. Shut down Ethernet0/0 again.
7. Verify that the applet is executed again.

If necessary, enable the local SNMP agent before testing. In an isolated lab, this can be done by configuring a read-only SNMP community.

```text
R1(config)# snmp-server community EEM-LAB RO
```

Do not use an unrestricted SNMPv2c community in a production network.

### Monitoring Resource Utilization

The same principles can be applied to device resource utilization.

For example, assume that a task provides an OID representing CPU utilization as a percentage.

The applet must be triggered when CPU utilization reaches 80% and must not be rearmed until utilization falls to 50% or lower.

The event configuration would be:

```text
R1(config-applet)# event snmp oid <cpu-oid> get-type exact entry-op ge entry-val 80 entry-type value exit-op le exit-val 50 exit-type value poll-interval 10
```

Replace `<cpu-oid>` with the actual OID instance for the required CPU statistic.

CPU-related OIDs can vary depending on the platform and the statistic being monitored.

For the CCIE EI exam, focus on interpreting the requirements and correctly configuring the event detector rather than memorizing large numbers of OIDs.

### Exit Events

The SNMP event detector also supports the `exit-event` keyword.

```text
exit-event {true | false}
```

| Setting | Behavior |
|---|---|
| `exit-event false` | Meeting the exit criteria rearms the detector |
| `exit-event true` | Meeting the exit criteria also publishes a separate event |

The default is `false`.

This allows an SNMP-based applet to respond to both a threshold violation and recovery, if required.

---

## Multiple Event Correlation

Normally, an EEM applet is configured with a single event statement.

However, EEM also supports multiple events within the same applet.

Multiple event correlation allows EEM to execute an applet when a combination of events occurs.

For example:

- Execute an applet when either of two tracked objects goes down.
- Execute an applet when two interfaces fail within 30 seconds of each other.
- Execute an applet when a particular syslog event occurs while another condition is satisfied.

Multiple event correlation uses three main components:

1. Tagged event statements
2. The `trigger` command
3. The `correlate` command

### Event Tags

The `tag` keyword assigns an identifier to an event statement.

For example:

```text
R1(config-applet)# event tag LINK1 track 1 state down
R1(config-applet)# event tag LINK2 track 2 state down
```

The tags allow the events to be referenced independently within the correlation configuration.

Without tags, multiple event statements cannot be distinguished for correlation purposes.

Event tags are not the same as action labels.

| Identifier | Purpose |
|---|---|
| Event tag | Identifies an event statement |
| Action label | Determines the execution order of an action |

### Trigger Configuration Mode

The `trigger` command enters trigger configuration mode.

```text
R1(config-applet)# trigger
R1(config-applet-trigger)#
```

Within this mode, the `correlate` command specifies the relationship between events.

The basic syntax for two events is:

```text
R1(config-applet-trigger)# correlate event <tag1> {and | or} event <tag2>
```

| Operator | Meaning |
|---|---|
| `and` | Both events are required |
| `or` | Either event is sufficient |

### OR Correlation

Assume the following tracked objects are configured:

```text
R1(config)# track 1 interface Ethernet0/0 line-protocol
R1(config)# track 2 interface Ethernet0/1 line-protocol
```

Configure an EEM applet that executes when either tracked object goes down:

```text
R1(config)# event manager applet LINK-FAILURE
R1(config-applet)# event tag LINK1 track 1 state down
R1(config-applet)# event tag LINK2 track 2 state down
R1(config-applet)# trigger
R1(config-applet-trigger)# correlate event LINK1 or event LINK2
R1(config-applet-trigger)# exit
R1(config-applet)# action 0010 syslog msg "A monitored link has failed"
```

The correlation logic is:

```text
LINK1 event ----\
                 OR ----> Execute applet
LINK2 event ----/
```

Either event is sufficient to trigger the applet.

This allows a single applet to handle failures of multiple interfaces.

### AND Correlation

The `and` operator requires both events to occur.

The `period` keyword specifies the correlation time window, in seconds.

For example:

```text
R1(config)# event manager applet DUAL-LINK-FAILURE
R1(config-applet)# event tag LINK1 track 1 state down
R1(config-applet)# event tag LINK2 track 2 state down
R1(config-applet)# trigger period 30
R1(config-applet-trigger)# correlate event LINK1 and event LINK2
R1(config-applet-trigger)# exit
R1(config-applet)# action 0010 syslog msg "Both link failure events occurred within 30 seconds"
```

The correlation logic is:

```text
LINK1 event ----\
                 AND ----> Execute applet
LINK2 event ----/

        Within 30 seconds
```

The applet is triggered if both tracked objects transition to Down within the configured correlation window.

The events do not need to occur in a particular order.

Consider the following independent test scenarios:

| Track 1 Down | Track 2 Down | Applet Triggered? |
|---|---|---|
| 10:00:00 | 10:00:15 | Yes |
| 10:00:00 | 10:00:45 | No |
| 10:00:20 | 10:00:00 | Yes |

It is recommended to explicitly configure the correlation period when using AND correlation.

Cisco documents a default three-minute correlation window for AND combinations of events such as syslog messages.

### Event Correlation vs. State Correlation

An important distinction is that an event represents something that occurred, not necessarily a condition that remains true.

Consider the previous example:

```text
event tag LINK1 track 1 state down
event tag LINK2 track 2 state down
trigger period 30
 correlate event LINK1 and event LINK2
```

This configuration detects two Down transitions within 30 seconds.

It does not necessarily verify that both tracked objects are still down when the applet executes.

For example:

1. Track 1 goes down.
2. Track 1 comes back up.
3. Track 2 goes down within the correlation window.

The two Down events have occurred, even though Track 1 is no longer down.

If the requirement is to detect when both links are down simultaneously, a Boolean tracking list is a more appropriate solution.

```text
R1(config)# track 1 interface Ethernet0/0 line-protocol
R1(config)# track 2 interface Ethernet0/1 line-protocol
R1(config)# track 100 list boolean or
R1(config-track)# object 1
R1(config-track)# object 2
R1(config-track)# exit
```

Because Track 100 uses Boolean OR logic, it is Up if either member is Up.

It is Down only when both members are Down.

Configure EEM to monitor Track 100:

```text
R1(config)# event manager applet BOTH-LINKS-DOWN
R1(config-applet)# event track 100 state down
R1(config-applet)# action 0010 syslog msg "Both monitored links are down"
```

The distinction is:

| Method | Detects |
|---|---|
| Event correlation | Combination of event occurrences |
| Boolean object tracking | Combination of current operational states |

Use the method that matches the task requirements.

### Event Occurrence Counts

The `attribute` command allows a minimum occurrence count to be specified for an individual tagged event.

For example:

```text
R1(config)# event manager applet REPEATED-FAILURE
R1(config-applet)# event tag LINK1 track 1 state down
R1(config-applet)# event tag LINK2 track 2 state down
R1(config-applet)# trigger period 60
R1(config-applet-trigger)# correlate event LINK1 and event LINK2
R1(config-applet-trigger)# attribute tag LINK1 occurs 2
R1(config-applet-trigger)# attribute tag LINK2 occurs 1
R1(config-applet-trigger)# exit
R1(config-applet)# action 0010 syslog msg "Repeated link failures detected"
```

The applet requires:

- Two occurrences of the LINK1 event.
- One occurrence of the LINK2 event.
- The required occurrences within the 60-second correlation window.

The default occurrence count is 1.

Do not confuse `attribute tag <tag> occurs` with the `occurs` keyword of the `trigger` command.

| Configuration | Purpose |
|---|---|
| `attribute tag <tag> occurs <number>` | Number of occurrences required for an individual event |
| `trigger occurs <number>` | Number of complete correlations required |

For example:

```text
trigger occurs 3
 correlate event LINK1 or event LINK2
```

The overall OR correlation must be satisfied three times before the applet is triggered.

### Applet Actions

A correlated applet has one sequence of actions.

Event tags do not create separate action sequences for individual events.

For example:

```text
event manager applet TEST
 event tag A track 1 state down
 event tag B track 2 state down
 trigger
  correlate event A or event B
 action 0010 syslog msg "First action"
 action 0020 syslog msg "Second action"
```

When either event satisfies the correlation, both actions are executed in their normal order.

---

## Verification and Troubleshooting

Verify that the required event detectors are available:

```text
R1# show event manager detector all
```

Display registered applets and their event configurations:

```text
R1# show event manager policy registered
```

Display the execution history:

```text
R1# show event manager history events
```

Display generated syslog messages:

```text
R1# show logging
```

When troubleshooting monitoring-based applets, check the following:

1. Is the applet registered?
2. Does the specified interface, tracked object, or OID instance exist?
3. Is the monitored value changing as expected?
4. Is the correct entry type configured?
5. Has the polling interval elapsed?
6. Has the event detector been rearmed?
7. Are all required correlated events occurring within the configured period?
8. Did the applet execute successfully?

Useful commands for verifying the underlying monitored conditions include:

```text
R1# show interfaces Ethernet0/0
R1# show track
R1# show ip sla statistics
R1# show snmp mib ifmib ifindex
```

Some interface statistics and SNMP objects may not be implemented by virtual IOS XE platforms, even if the corresponding EEM configuration commands are available.

Use context-sensitive help and verify the behavior on the device.

---

## Practice Exercises

### Exercise 1: Interface Counter Monitoring

Configure an EEM applet named `CRC-MONITOR` that meets the following requirements:

1. It monitors the CRC error counter of Ethernet0/0.
2. It is triggered whenever the counter increases by at least 10.
3. It samples the counter every 5 seconds.
4. It generates a warning-level syslog message containing `CRC error increase detected`.

Verify that the applet is registered.

If your lab platform cannot generate CRC errors, configure a temporary test applet that monitors `receive_broadcasts` with an increment threshold of 1.

Generate broadcast traffic from a directly connected device and verify that the test applet is executed.

<details>
<summary>Show Solution</summary>

```text
event manager applet CRC-MONITOR
 event interface name Ethernet0/0 parameter input_errors_crc entry-op ge entry-val 10 entry-type increment poll-interval 5
 action 0010 syslog priority warnings msg "CRC error increase detected"
```

Verification:

```text
show event manager policy registered
show interfaces Ethernet0/0
```

Optional test applet:

```text
event manager applet BROADCAST-TEST
 event interface name Ethernet0/0 parameter receive_broadcasts entry-op ge entry-val 1 entry-type increment poll-interval 5
 action 0010 syslog msg "Broadcast traffic detected"
```

For example, generate an ARP request from a directly connected device.

Remove the test applet after verification:

```text
no event manager applet BROADCAST-TEST
```

</details>

### Exercise 2: Entry and Exit Criteria

Configure an EEM applet named `LOAD-MONITOR` that meets the following requirements:

1. It monitors the receive load of Ethernet0/0.
2. It is triggered when the `rxload` value reaches at least 200.
3. It samples the value every 10 seconds.
4. Monitoring is reenabled only when the value falls to 100 or lower.
5. It generates an informational syslog message containing `High interface load detected`.

<details>
<summary>Show Solution</summary>

```text
event manager applet LOAD-MONITOR
 event interface name Ethernet0/0 parameter rxload entry-op ge entry-val 200 entry-type value poll-interval 10 exit-op le exit-val 100 exit-type value
 action 0010 syslog msg "High interface load detected"
```

Verification:

```text
show interfaces Ethernet0/0
show event manager policy registered
```

</details>

### Exercise 3: Object Tracking

Configure Track 10 to monitor the line protocol state of Loopback10.

Configure an EEM applet named `TRACK-MONITOR` that meets the following requirements:

1. It monitors Track 10.
2. It is triggered by both Up and Down transitions.
3. It generates an informational syslog message containing the tracked object number and its new state.
4. It uses the built-in event variables rather than hardcoding the object number or state.

Test the applet by shutting down and reenabling Loopback10.

<details>
<summary>Show Solution</summary>

```text
interface Loopback10
 ip address 10.10.10.10 255.255.255.255
 no shutdown
!
track 10 interface Loopback10 line-protocol
!
event manager applet TRACK-MONITOR
 event track 10 state any
 action 0010 syslog msg "Track $_track_number changed state to $_track_state"
```

Test the Down transition:

```text
interface Loopback10
 shutdown
```

Test the Up transition:

```text
interface Loopback10
 no shutdown
```

Verification:

```text
show track 10
show event manager history events
show logging
```

</details>

### Exercise 4: SNMP OID Monitoring

Configure an EEM applet named `SNMP-INTERFACE-MONITOR` that meets the following requirements:

1. It monitors the administrative status of Loopback10 using SNMP.
2. It is triggered when the interface becomes administratively down.
3. It samples the OID every 5 seconds.
4. It is not rearmed until the interface is administratively up.
5. It generates an informational syslog message containing `Loopback10 administratively down`.

The base OID of `ifAdminStatus` is:

```text
1.3.6.1.2.1.2.2.1.7
```

Its relevant values are:

- 1: Up
- 2: Down

Determine the ifIndex of Loopback10 and construct the appropriate OID instance.

<details>
<summary>Show Solution</summary>

Identify the interface index:

```text
show snmp mib ifmib ifindex
```

Assume Loopback10 has an ifIndex of 7.

The configuration would be:

```text
event manager applet SNMP-INTERFACE-MONITOR
 event snmp oid 1.3.6.1.2.1.2.2.1.7.7 get-type exact entry-op eq entry-val 2 entry-type value exit-op eq exit-val 1 exit-type value poll-interval 5
 action 0010 syslog msg "Loopback10 administratively down"
```

Replace the final `.7` with the actual ifIndex of Loopback10.

Test the applet by shutting down and reenabling Loopback10.

Wait for the polling interval to elapse after each state change.

Verification:

```text
show event manager policy registered
show event manager history events
show logging
```

</details>

### Exercise 5: OR Event Correlation

Configure Loopback10 and Loopback20.

Configure Track 10 and Track 20 to monitor their respective line protocol states.

Configure a single EEM applet named `LOOPBACK-FAILURE` that meets the following requirements:

1. It monitors both tracked objects.
2. It uses separate event tags for the two events.
3. It executes when either tracked object transitions to Down.
4. It generates a warning-level syslog message containing `A monitored loopback has failed`.

Test each event independently.

<details>
<summary>Show Solution</summary>

```text
interface Loopback10
 ip address 10.10.10.10 255.255.255.255
 no shutdown
!
interface Loopback20
 ip address 20.20.20.20 255.255.255.255
 no shutdown
!
track 10 interface Loopback10 line-protocol
track 20 interface Loopback20 line-protocol
!
event manager applet LOOPBACK-FAILURE
 event tag LO10 track 10 state down
 event tag LO20 track 20 state down
 trigger
  correlate event LO10 or event LO20
 action 0010 syslog priority warnings msg "A monitored loopback has failed"
```

Shut down Loopback10 and verify that the applet executes.

Reenable Loopback10.

Shut down Loopback20 and verify that the applet executes again.

Verification:

```text
show track
show event manager policy registered
show event manager history events
show logging
```

</details>

### Exercise 6: AND Event Correlation

Using the tracked objects from Exercise 5, configure an EEM applet named `DUAL-FAILURE` that meets the following requirements:

1. It monitors the Down transitions of Track 10 and Track 20.
2. Both events must occur within a 30-second period.
3. Neither event alone is sufficient to trigger the applet.
4. It generates a critical-level syslog message containing `Dual failure detected`.

Perform two independent tests:

1. Shut down both loopbacks within 30 seconds of each other.
2. Shut down the loopbacks more than 30 seconds apart.

Restore both loopbacks to the Up state between tests and allow any previous correlation window to expire.

<details>
<summary>Show Solution</summary>

```text
event manager applet DUAL-FAILURE
 event tag LO10 track 10 state down
 event tag LO20 track 20 state down
 trigger period 30
  correlate event LO10 and event LO20
 action 0010 syslog priority critical msg "Dual failure detected"
```

The applet should execute during the first test, but not during the second test.

Verification:

```text
show event manager policy registered
show event manager history events
show logging
```

</details>

---

## Key Concepts

- `event interface` monitors interface counters and operational statistics.
- `entry-type value` monitors the current value.
- `entry-type increment` monitors change relative to a reference value.
- `entry-type rate` monitors the average change in sampled values.
- `poll-interval` specifies how frequently a value is sampled.
- Entry criteria determine when an event is triggered.
- Exit criteria determine when monitoring is reenabled.
- Without exit criteria, monitoring is reenabled immediately.
- `exit-time` can prevent excessive applet executions.
- Different entry and exit thresholds provide hysteresis.
- `event track` monitors changes in the state of a tracked object.
- `state any` detects both Up and Down transitions.
- Track events provide the `$_track_number` and `$_track_state` variables.
- `event snmp` monitors the value of an SNMP OID.
- `get-type exact` retrieves a specific OID instance.
- SNMP interface OIDs commonly include the interface's ifIndex.
- Multiple event correlation requires tagged event statements.
- The `trigger` command enters trigger configuration mode.
- The `correlate` command defines the relationship between events.
- OR correlation requires either event.
- AND correlation requires both events.
- `trigger period` specifies the event correlation time window.
- `attribute tag <tag> occurs` specifies the required occurrence count of an individual event.
- `trigger occurs` specifies the required occurrence count of the complete correlation.
- Event correlation monitors event occurrences, whereas Boolean object tracking monitors operational states.
- A correlated applet has a single sequence of actions.

---

## References

- [Cisco IOS Embedded Event Manager Command Reference: E through event manager Commands](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-e1.html)
- [Cisco IOS Embedded Event Manager Command Reference: event mat through R Commands](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-e2.html)
- [Cisco IOS Embedded Event Manager Command Reference: S through Z Commands](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-s1.html)
- [Cisco IOS Embedded Event Manager Command Reference: action string through D Commands](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-a2.html)
- [Writing Embedded Event Manager Policies Using the Cisco IOS CLI](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/system-management/system-management/m_eem-policy-cli.html)