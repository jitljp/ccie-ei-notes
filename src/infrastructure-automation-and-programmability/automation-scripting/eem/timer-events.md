# EEM Timer Events

The **timer event detector** triggers EEM applets based on elapsed time or scheduled dates and times.

Timer events are useful for automating tasks such as:

- Periodically collecting diagnostic information.
- Saving the device configuration at scheduled times.
- Performing delayed configuration changes.
- Generating periodic status reports.
- Performing administrative tasks outside business hours.

EEM supports four timer types:

| Timer Type | Trigger Condition | Repeating? |
|---|---|---|
| Countdown | A specified time interval expires | No |
| Watchdog | A specified time interval expires | Yes |
| Cron | The current time matches a configured schedule | Yes |
| Absolute | A specified absolute date and time occurs | No |

---

## Countdown Timer

A **countdown timer** triggers an EEM applet once after a specified time interval expires.

Configure a countdown timer:

```text
R1(config-applet)# event timer countdown time <seconds>
```

For example:

```text
event manager applet COUNTDOWN-TEST
 event timer countdown time 30
 action 0010 syslog msg "Countdown timer expired"
```

The timer starts when the applet is registered.

After 30 seconds, the timer expires and the applet executes once.

```text
Time (seconds)

0                           30
|----------------------------|
Timer starts                 |
                             v
                       Applet executes
```

The countdown timer does not automatically reset after expiration.

To restart the timer, the applet can be removed and recreated.

Countdown timers are useful when a task must be performed once after a specified delay.

---

## Watchdog Timer

A **watchdog timer** triggers an EEM applet repeatedly at a specified time interval.

Configure a watchdog timer:

```text
R1(config-applet)# event timer watchdog time <seconds>
```

For example:

```text
event manager applet WATCHDOG-TEST
 event timer watchdog time 30
 action 0010 syslog msg "Watchdog timer expired"
```

The timer starts when the applet is registered.

Whenever the timer expires, it triggers the applet and automatically resets to its initial value.

```text
Time (seconds)

0              30             60             90
|---------------|--------------|--------------|
Timer starts    |              |              |
                v              v              v
             Execute        Execute        Execute
```

Unlike a countdown timer, a watchdog timer continues to generate events at regular intervals.

For example, configure a watchdog timer that expires every five minutes:

```text
R1(config-applet)# event timer watchdog time 300
```

Watchdog timers are useful for periodically collecting information, checking device state, and performing maintenance tasks.

Avoid configuring unnecessarily short watchdog intervals, particularly for applets that execute resource-intensive operations.

---

## Countdown vs. Watchdog

Both countdown and watchdog timers measure elapsed time.

The difference is whether the timer automatically resets after expiration.

| Characteristic | Countdown | Watchdog |
|---|---|---|
| Measures elapsed time | Yes | Yes |
| Triggers on expiration | Yes | Yes |
| Automatically resets | No | Yes |
| Generates repeated events | No | Yes |

Both timers support fractional seconds with millisecond precision.

For example:

```text
event timer countdown time 2.5
```

The timer expires after 2.5 seconds.

```text
event timer watchdog time 0.500
```

The timer expires every 500 milliseconds.

---

## Cron Timer

A **cron timer** triggers an EEM applet according to a schedule based on the device's local date and time.

Unlike countdown and watchdog timers, cron timers are not based on the amount of time elapsed since the applet was registered.

Configure a cron timer:

```text
R1(config-applet)# event timer cron cron-entry "<schedule>"
```

For example:

```text
event manager applet DAILY-TASK
 event timer cron cron-entry "0 3 * * *"
 action 0010 syslog msg "Daily scheduled task executed"
```

The applet is triggered every day at 03:00.

### Cron Syntax

EEM cron timers use standard five-field UNIX cron syntax.

```text
* * * * *
| | | | |
| | | | +---- Day of week
| | | +------ Month
| | +-------- Day of month
| +---------- Hour
+------------ Minute
```

| Field | Allowed Values |
|---|---|
| Minute | 0-59 |
| Hour | 0-23 |
| Day of month | 1-31 |
| Month | 1-12 |
| Day of week | 0-6 (Sunday = 0) |

The fields are separated by spaces.

Cron schedules use 24-hour time and have a resolution of one minute.

### Wildcards

An asterisk (`*`) matches any allowed value in a field.

For example:

```text
event timer cron cron-entry "* * * * *"
```

The applet is triggered every minute.

The following schedule triggers the applet at 15 minutes past every hour:

```text
event timer cron cron-entry "15 * * * *"
```

The following schedule triggers the applet every day at 22:30:

```text
event timer cron cron-entry "30 22 * * *"
```

### Ranges

A hyphen (`-`) specifies an inclusive range of values.

For example:

```text
event timer cron cron-entry "0 9 * * 1-5"
```

The applet is triggered at 09:00 every Monday through Friday.

The following schedule triggers the applet every hour from 09:00 through 17:00:

```text
event timer cron cron-entry "0 9-17 * * *"
```

### Lists

A comma (`,`) separates multiple values or ranges within a field.

For example:

```text
event timer cron cron-entry "0 8,12,18 * * *"
```

The applet is triggered every day at:

- 08:00
- 12:00
- 18:00

### Step Values

A slash (`/`) specifies a step value within a range.

For example:

```text
event timer cron cron-entry "*/5 * * * *"
```

The applet is triggered every five minutes.

The minute field matches:

```text
0, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55
```

The following schedule triggers the applet every two hours:

```text
event timer cron cron-entry "0 */2 * * *"
```

The applet is triggered at 00:00, 02:00, 04:00, and so on.

### Day of Month and Day of Week

If both the day-of-month and day-of-week fields are restricted, a match in either field is sufficient to satisfy the day requirement.

For example:

```text
event timer cron cron-entry "0 9 1 * 1"
```

The applet is triggered at 09:00:

- On the first day of every month.
- On every Monday.

It does not require both conditions to be satisfied simultaneously.

To schedule an applet based on only one of these fields, set the other field to `*`.

### Cron Schedule Examples

| Cron Entry | Schedule |
|---|---|
| `* * * * *` | Every minute |
| `*/10 * * * *` | Every 10 minutes |
| `0 * * * *` | At the beginning of every hour |
| `0 */2 * * *` | Every two hours |
| `30 8 * * *` | Every day at 08:30 |
| `0 9 * * 1-5` | Monday through Friday at 09:00 |
| `0 0 * * 0` | Every Sunday at midnight |
| `0 0 1 * *` | First day of every month at midnight |
| `0 0 1 1 *` | January 1 every year at midnight |
| `0 8,20 * * *` | Every day at 08:00 and 20:00 |

### Special Cron Strings

EEM also supports several predefined cron schedules.

| String | Equivalent Cron Entry | Schedule |
|---|---|---|
| `@hourly` | `0 * * * *` | Every hour |
| `@daily` | `0 0 * * *` | Every day at midnight |
| `@midnight` | `0 0 * * *` | Every day at midnight |
| `@weekly` | `0 0 * * 0` | Every Sunday at midnight |
| `@monthly` | `0 0 1 * *` | First day of every month |
| `@yearly` | `0 0 1 1 *` | January 1 every year |
| `@annually` | `0 0 1 1 *` | January 1 every year |

For example:

```text
event manager applet HOURLY-TASK
 event timer cron cron-entry "@hourly"
 action 0010 syslog msg "Hourly scheduled task executed"
```

For CCIE EI, understanding the standard five-field cron syntax is more important than memorizing these special strings.

---

## Watchdog vs. Cron

Both watchdog and cron timers support repeated applet execution.

However, their execution times are determined differently.

Consider an applet registered at 10:02.

A watchdog timer configured with a 300-second interval:

```text
event timer watchdog time 300
```

Generates events at approximately:

```text
10:07
10:12
10:17
10:22
...
```

A cron timer configured to trigger every five minutes:

```text
event timer cron cron-entry "*/5 * * * *"
```

Generates events at approximately:

```text
10:05
10:10
10:15
10:20
...
```

| Characteristic | Watchdog | Cron |
|---|---|---|
| Based on elapsed time | Yes | No |
| Based on calendar time | No | Yes |
| Supports subsecond intervals | Yes | No |
| Supports specific times of day | No | Yes |
| Supports specific days of the week | No | Yes |

Use a watchdog timer when a task must be performed at regular elapsed-time intervals.

Use a cron timer when a task must be performed according to a calendar-based schedule.

---

## Absolute Timer

An **absolute timer** is intended to trigger an EEM applet once at a specified absolute date and time.

The IOS EEM command reference documents the following numeric syntax:

```text
R1(config-applet)# event timer absolute time <time-value>
```

An absolute time is conceptually different from a countdown interval. It represents a specific point in calendar time rather than a delay.

Cisco's EEM scripting documentation represents absolute expiration times using the number of seconds since January 1, 1970 (Unix epoch time).

However, Cisco's applet command reference is ambiguous about the interpretation of this parameter, and unexpected behavior has been reported on some IOS releases.

Verify absolute timer syntax and behavior on the specific software version before relying on it.

For most practical CCIE EI scenarios, countdown, watchdog, and cron timers are more useful.

---

## Named Timers

The optional `name` keyword assigns a name to a timer.

For example:

```text
event manager applet TIMER-TEST
 event timer watchdog time 60 name PERIODIC-TIMER
 action 0010 syslog msg "Periodic timer expired"
```

The timer name is separate from the applet name.

A timer name is not required for basic timer-based applets.

---

## Timer Interval vs. Maximum Runtime

The timer interval determines when an applet is triggered.

The `maxrun` parameter determines how long the applet is permitted to execute after being triggered.

For example:

```text
event manager applet PERIODIC-TASK
 event timer watchdog time 300 maxrun 60
 action 0010 syslog msg "Periodic task started"
```

In this example:

- `time 300` triggers the applet every 300 seconds.
- `maxrun 60` permits each applet execution to run for up to 60 seconds.

The two parameters are independent.

By default, an EEM applet has a maximum runtime of 20 seconds unless otherwise specified.

When configuring a periodic applet, consider how long its actions take to complete. If the timer interval is shorter than the execution duration, additional events may be generated before previous executions have finished.

Execution limits are covered in [EEM Authorization, Execution, and Troubleshooting](authorization-execution.md).

---

## Example: Periodic Configuration Save

The following applet saves the running configuration every day at 03:00:

```text
event manager applet DAILY-SAVE
 event timer cron cron-entry "0 3 * * *"
 action 0010 cli command "enable"
 action 0020 cli command "write memory"
 action 0030 syslog msg "Scheduled configuration save finished"
```

The cron timer determines when the applet is triggered.

The CLI actions execute the commands required to save the configuration.

CLI actions are subject to the device's authorization configuration.

CLI actions are covered in [EEM CLI Actions and Command Output](cli-actions.md).

---

## Verification and Troubleshooting

### Verifying the System Clock

Cron and absolute timers depend on the device's system clock.

Verify the current date and time:

```text
R1# show clock
```

Verify the clock source and additional information:

```text
R1# show clock detail
```

Ensure that the system clock and time zone are configured correctly.

NTP can be used to maintain an accurate system clock.

### Verifying Applet Registration

Display registered EEM policies:

```text
R1# show event manager policy registered
```

Verify that the applet is registered with the intended timer event detector.

### Verifying Applet Execution

Display the EEM execution history:

```text
R1# show event manager history events
```

Use the timestamps in the execution history to verify the timer's behavior.

Display EEM-generated syslog messages:

```text
R1# show logging | include HA_EM
```

For initial testing, configure short countdown or watchdog intervals, or a cron schedule that triggers every minute.

After verifying the applet's behavior, configure the required production interval or schedule.

Remember to remove test applets when they are no longer needed.

---

## Practice Exercises

### Exercise 1: Countdown Timer

Configure an EEM applet named `DELAYED-TASK` that meets the following requirements:

1. It executes once, 15 seconds after registration.
2. It generates an informational syslog message containing `Delayed task executed`.
3. It does not automatically execute again.

Verify the applet's execution history and syslog output.

### Exercise 2: Watchdog Timer

Configure an EEM applet named `PERIODIC-TASK` that meets the following requirements:

1. It executes every 10 seconds.
2. It generates an informational syslog message containing `Periodic task executed`.

Verify at least three executions.

Then modify the applet to execute every 30 seconds.

Verify the new execution interval and remove the applet.

### Exercise 3: Cron Schedules

Write a cron entry for each of the following requirements:

1. Every minute.
2. Every 15 minutes.
3. Every day at 02:30.
4. Every Monday through Friday at 18:00.
5. Every Sunday at 09:00.
6. Every day at 08:00 and 20:00.
7. The first day of every month at midnight.
8. Every hour from 09:00 through 17:00 on weekdays.

Configure an EEM applet named `CRON-TEST` that generates a syslog message every minute.

Verify at least two executions and remove the applet.

### Exercise 4: Scheduled Configuration Save

Configure an EEM applet named `SCHEDULED-SAVE` that meets the following requirements:

1. It executes at 23:30 every day.
2. It saves the running configuration to the startup configuration.
3. It generates an informational syslog message containing `Scheduled configuration save finished`.
4. It has a maximum permitted runtime of 60 seconds.

Temporarily modify the cron schedule to test the applet without waiting until 23:30.

Verify the configuration save and restore the required schedule.

---

## References

- [Cisco EEM Command Reference: event timer](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-e2.html)
- [Cisco IOS XE: Embedded Event Manager Overview](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/configuration/xe-16/eem-xe-16-book/eem-overview.html)
- [Cisco IOS XE: EEM Event Registration Tcl Command Extensions](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/configuration/xe-16-12/eem-xe-16-12-book/eem-event-reg-tcl.html)
- [Cisco: Understand Best Practices and Useful Scripts for EEM](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-xe-16/216091-best-practices-and-useful-scripts-for-ee.html)