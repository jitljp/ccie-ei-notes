# EEM Conditional Logic, Loops, and Arithmetic

EEM applets support conditional statements, loops, and basic arithmetic operations.

These features allow applets to make decisions, process multiple values, and perform repeated operations.

---

## Comparison Operators

EEM uses the following comparison operators in conditional statements:

| Operator | Meaning |
|---|---|
| `eq` | Equal to |
| `ne` | Not equal to |
| `gt` | Greater than |
| `ge` | Greater than or equal to |
| `lt` | Less than |
| `le` | Less than or equal to |

For example:

```text
action 0010 if $status eq "down"
action 0010 if $count gt 10
action 0010 if $_regexp_result eq 1
```

---

## Conditional Statements

EEM supports `if`, `elseif`, and `else` statements.

Unlike Python, EEM uses an explicit `end` statement to mark the end of a conditional block.

### if

```text
event manager applet IF-TEST
 event none
 action 0010 set status down
 action 0020 if $status eq "down"
 action 0030  puts "Interface is down"
 action 0040 end
```

Output:

```text
R1# event manager run IF-TEST
Interface is down
```

The actions within the `if` block are executed only if the condition is true.

### if, elseif, and else

```text
event manager applet IF-TEST
 event none
 action 0010 set utilization 85
 action 0020 if $utilization ge 90
 action 0030  puts "Critical utilization"
 action 0040 elseif $utilization ge 70
 action 0050  puts "High utilization"
 action 0060 else
 action 0070  puts "Normal utilization"
 action 0080 end
```

Output:

```text
R1# event manager run IF-TEST
High utilization
```

Conditions are evaluated in order. Only the first matching branch is executed.

If none of the conditions are true, the `else` block is executed.

Indentation improves readability but does not determine the boundaries of a conditional block.

### Nested Conditional Statements

Conditional statements can be nested.

```text
action 0010 if $status eq "up"
action 0020  if $utilization ge 90
action 0030   syslog priority warnings msg "High utilization detected"
action 0040  end
action 0050 end
```

Both conditions must be true for the syslog message to be generated.

Each `if` block requires its own `end` statement.

---

## foreach Loops

A `foreach` loop iterates over values extracted from an input string.

```text
R1(config-applet)# action <label> foreach <iterator> "<input>" ["<delimiter>"]
```

By default, whitespace is used to separate the values.

For example:

```text
event manager applet FOREACH-TEST
 event none
 action 0010 set interfaces "Ethernet0/0 Ethernet0/1 Ethernet0/2"
 action 0020 foreach interface "$interfaces"
 action 0030  puts "Interface: $interface"
 action 0040 end
```

Output:

```text
R1# event manager run FOREACH-TEST
Interface: Ethernet0/0
Interface: Ethernet0/1
Interface: Ethernet0/2
```

During each iteration, the next value is assigned to the iterator variable (`interface` in this example).

### Custom Delimiters

The optional delimiter specifies a regular expression used to separate the input string into values.

For example, iterate over comma-separated values:

```text
action 0010 set vlans "10,20,30"
action 0020 foreach vlan "$vlans" ","
action 0030  puts "VLAN: $vlan"
action 0040 end
```

Output:

```text
VLAN: 10
VLAN: 20
VLAN: 30
```

The newline character (`\n`) is particularly useful for processing CLI output one line at a time.

```text
event manager applet PROCESS-OUTPUT
 event none
 action 0010 cli command "enable"
 action 0020 cli command "terminal length 0"
 action 0030 cli command "show ip interface brief"
 action 0040 foreach line "$_cli_result" "\n"
 action 0050  regexp "administratively down" "$line"
 action 0060  if $_regexp_result eq 1
 action 0070   puts "$line"
 action 0080  end
 action 0090 end
```

This applet processes each line of CLI output and displays lines containing `administratively down`.

For simple filtering requirements, IOS XE output modifiers such as `| include` are generally easier to use. However, processing output line by line allows the applet to perform additional operations on each matching line.

---

## Arithmetic Operations

EEM provides the following basic arithmetic actions:

| Action | Operation |
|---|---|
| `add` | Addition |
| `subtract` | Subtraction |
| `multiply` | Multiplication |
| `divide` | Division |

The result is stored in the built-in variable `$_result`.

For example:

```text
event manager applet MATH-TEST
 event none
 action 0010 set x 10
 action 0020 set y 5
 action 0030 add $x $y
 action 0040 puts "$_result"
```

Output:

```text
R1# event manager run MATH-TEST
15
```

Arithmetic operations do not modify their operands. To update a variable with the result, use `action set`:

```text
action 0030 add $x $y
action 0040 set x "$_result"
```

EEM arithmetic operations use integers, not floating-point numbers.

Division stores the integer quotient in `$_result` and the remainder in `$_remainder`.

For example:

```text
action 0010 divide 10 3
action 0020 puts "Quotient: $_result"
action 0030 puts "Remainder: $_remainder"
```

Output:

```text
Quotient: 3
Remainder: 1
```

### Incrementing and Decrementing Variables

The `increment` and `decrement` actions directly modify an existing variable.

```text
R1(config-applet)# action <label> increment <variable-name> <value>
R1(config-applet)# action <label> decrement <variable-name> <value>
```

For example:

```text
action 0010 set count 10
action 0020 increment count 1
action 0030 puts "$count"
action 0040 decrement count 5
action 0050 puts "$count"
```

Output:

```text
11
6
```

Unlike `add` and `subtract`, these actions directly update the specified variable.

Do not include the `$` prefix when specifying the variable to increment or decrement.

---

## while Loops

A `while` loop repeatedly executes a block of actions while a condition is true.

```text
event manager applet WHILE-TEST
 event none
 action 0010 set count 1
 action 0020 while $count le 5
 action 0030  puts "$count"
 action 0040  increment count 1
 action 0050 end
```

Output:

```text
R1# event manager run WHILE-TEST
1
2
3
4
5
```

The condition is evaluated before each iteration.

Ensure that the loop eventually terminates. In this example, incrementing `count` eventually causes the condition to become false.

### Loop Control

Two additional actions can control loop execution:

| Action | Purpose |
|---|---|
| `break` | Exit the current loop |
| `continue` | Skip the remaining actions in the current iteration and proceed to the next iteration |

For example:

```text
action 0010 set count 0
action 0020 while $count lt 10
action 0030  increment count 1
action 0040  if $count eq 5
action 0050   break
action 0060  end
action 0070  puts "$count"
action 0080 end
```

Output:

```text
1
2
3
4
```

Avoid unnecessarily long or infinite loops. EEM applets are subject to a maximum execution time, which is covered in [EEM Authorization, Execution, and Troubleshooting](authorization-execution.md).

---

## Practice Exercises

### Exercise 1: Counting Interfaces

Configure an EEM applet named `COUNT-INTERFACES` that meets the following requirements:

1. It is triggered manually.
2. It executes `show ip interface brief`.
3. It processes the command output one line at a time using a `foreach` loop.
4. It counts the number of interfaces that are administratively down.
5. It displays the total count.

Example output:

```text
Administratively down interfaces: 3
```

Use `action regexp`, `if`, and `increment` to count the matching lines.

Change the administrative state of an interface and verify that the reported count changes accordingly.

### Exercise 2: Configuring Multiple Interfaces

Configure an EEM applet named `CONFIGURE-LOOPBACKS` that meets the following requirements:

1. It is triggered manually.
2. It defines a variable containing the values `101 102 103`.
3. It uses a `foreach` loop to create Loopback101, Loopback102, and Loopback103.
4. It assigns the addresses 10.0.0.101/32, 10.0.0.102/32, and 10.0.0.103/32, respectively.
5. It configures the description `Configured by EEM` on each interface.

Use variable substitution within CLI actions. Do not configure separate sets of CLI actions for each interface.

Execute the applet and verify the resulting interface configurations.

---

## References

- [Cisco IOS XE 17.x: Writing Embedded Event Manager Policies Using the Cisco IOS CLI](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/syst-mgmt/b-system-management/m_eem-policy-cli.html)
- [Cisco EEM Command Reference: A through action snmp Commands](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-a1.html)
- [Cisco EEM Command Reference: action string through D Commands](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-a2.html)