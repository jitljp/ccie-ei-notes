# Operators, Comparisons, and Boolean Logic

An **operator** is a symbol or keyword that performs an operation on one or more values.

The values on which an operator operates are called **operands**.

For example:

```python
result = 10 + 20
```

In this example:

- `+` is the addition operator.
- `10` and `20` are the operands.
- The expression evaluates to `30`.
- The assignment operator (`=`) assigns the result to `result`.

Python provides several categories of operators:

- Arithmetic operators.
- Assignment operators.
- Comparison operators.
- Logical operators.
- Membership operators.
- Identity operators.
- Bitwise operators.

These operators are used extensively throughout network automation scripts to manipulate data, evaluate conditions, and control program execution.

---

## Arithmetic Operators

Arithmetic operators perform mathematical operations.

| Operator | Operation | Example | Result |
|---|---|---|---|
| `+` | Addition | `10 + 3` | `13` |
| `-` | Subtraction | `10 - 3` | `7` |
| `*` | Multiplication | `10 * 3` | `30` |
| `/` | Division | `10 / 3` | `3.333...` |
| `//` | Floor division | `10 // 3` | `3` |
| `%` | Modulo | `10 % 3` | `1` |
| `**` | Exponentiation | `10 ** 3` | `1000` |

### Addition, Subtraction, and Multiplication

For example, calculate the total number of received and transmitted packets:

```python
rx_packets = 1500
tx_packets = 2000

total_packets = rx_packets + tx_packets

print(total_packets)
```

Output:

```text
3500
```

Calculate the difference between two interface counter readings:

```python
previous_counter = 1000
current_counter = 1500

difference = current_counter - previous_counter

print(difference)
```

Output:

```text
500
```

Convert megabits per second to bits per second:

```python
bandwidth_mbps = 100
bandwidth_bps = bandwidth_mbps * 1_000_000

print(bandwidth_bps)
```

Output:

```text
100000000
```

### Division

The `/` operator performs division.

Dividing two integers using `/` produces a floating-point result.

```python
print(10 / 2)
print(10 / 3)
```

Output:

```text
5.0
3.3333333333333335
```

Even when the result has no fractional component, its type is `float`.

For example:

```python
print(type(10 / 2))
```

Output:

```text
<class 'float'>
```

### Floor Division

The `//` operator performs **floor division**, rounding the quotient down toward negative infinity.

```python
print(10 // 3)
```

Output:

```text
3
```

When both operands are integers, the result is an integer.

Floor division differs from truncation when negative values are involved:

```python
print(-10 // 3)
print(int(-10 / 3))
```

Output:

```text
-4
-3
```

Floor division rounds down, whereas `int()` truncates toward zero.

### Modulo

The `%` operator calculates the remainder associated with floor division.

```python
print(10 % 3)
```

Output:

```text
1
```

Modulo is commonly used to determine whether one number is evenly divisible by another.

```python
print(100 % 2)
print(101 % 2)
```

Output:

```text
0
1
```

An even integer has a remainder of zero when divided by two.

For example:

```python
vlan_id = 100

if vlan_id % 2 == 0:
    print("Even VLAN ID")
```

Output:

```text
Even VLAN ID
```

### Exponentiation

The `**` operator raises a number to a specified power.

```python
print(2 ** 8)
```

Output:

```text
256
```

For example, calculate the total number of IPv4 addresses in a subnet:

```python
prefix_length = 24
host_bits = 32 - prefix_length

addresses = 2 ** host_bits

print(addresses)
```

Output:

```text
256
```

This calculates the total number of addresses, not necessarily the number of usable host addresses.

---

## Operators with Non-Numeric Types

Some arithmetic operators also support non-numeric operands.

### String Concatenation

The `+` operator combines strings.

```python
interface = "GigabitEthernet" + "1"

print(interface)
```

Output:

```text
GigabitEthernet1
```

Python does not automatically convert integers to strings for concatenation.

```python
interface = "GigabitEthernet" + 1
```

This results in a `TypeError`.

Explicit type conversion can be used:

```python
interface = "GigabitEthernet" + str(1)

print(interface)
```

Output:

```text
GigabitEthernet1
```

### String Repetition

The `*` operator repeats a string a specified number of times.

```python
print("=" * 20)
```

Output:

```text
====================
```

This is useful when generating formatted reports or CLI-style output.

### List Concatenation and Repetition

Lists also support the `+` and `*` operators.

```python
routers = ["R1", "R2"]
switches = ["SW1", "SW2"]

devices = routers + switches

print(devices)
```

Output:

```text
['R1', 'R2', 'SW1', 'SW2']
```

List repetition:

```python
print(["R1"] * 3)
```

Output:

```text
['R1', 'R1', 'R1']
```

Strings and lists are covered in detail in subsequent pages.

---

## Assignment Operators

The assignment operator (`=`) assigns a value to a variable.

```python
counter = 100
```

Python also provides **augmented assignment operators**, which combine an operation with assignment.

| Operator | Example | Equivalent Expression for Numbers |
|---|---|---|
| `=` | `x = 5` | `x = 5` |
| `+=` | `x += 5` | `x = x + 5` |
| `-=` | `x -= 5` | `x = x - 5` |
| `*=` | `x *= 5` | `x = x * 5` |
| `/=` | `x /= 5` | `x = x / 5` |
| `//=` | `x //= 5` | `x = x // 5` |
| `%=` | `x %= 5` | `x = x % 5` |
| `**=` | `x **= 5` | `x = x ** 5` |

For example:

```python
counter = 100

counter += 50

print(counter)
```

Output:

```text
150
```

This is equivalent to:

```python
counter = counter + 50
```

Augmented assignment operators are particularly useful when maintaining counters.

```python
successful_devices = 0

successful_devices += 1
successful_devices += 1

print(successful_devices)
```

Output:

```text
2
```

With mutable objects, augmented assignment can sometimes modify the existing object in place rather than create a new object.

This distinction is covered in the subsequent data structure pages.

### Incrementing and Decrementing

Unlike some programming languages, Python does not support `++` or `--` as increment and decrement operators.

Increment a variable by one:

```python
counter += 1
```

Decrement a variable by one:

```python
counter -= 1
```

---

## Comparison Operators

Comparison operators compare values and, for ordinary built-in values, produce Boolean results.

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `==` | Equal to | `10 == 10` | `True` |
| `!=` | Not equal to | `10 != 20` | `True` |
| `>` | Greater than | `20 > 10` | `True` |
| `<` | Less than | `20 < 10` | `False` |
| `>=` | Greater than or equal to | `10 >= 10` | `True` |
| `<=` | Less than or equal to | `20 <= 10` | `False` |

Comparison operators are commonly used to evaluate network conditions.

### Numeric Comparisons

For example, determine whether CPU utilization exceeds a threshold:

```python
cpu_utilization = 85
threshold = 80

print(cpu_utilization > threshold)
```

Output:

```text
True
```

Determine whether an HTTP response status code indicates a successful request with status code 200:

```python
status_code = 200

print(status_code == 200)
```

Output:

```text
True
```

### String Comparisons

Strings can also be compared.

```python
status = "up"

print(status == "up")
print(status == "down")
print(status != "down")
```

Output:

```text
True
False
True
```

String comparisons are case-sensitive.

```python
print("R1" == "r1")
```

Output:

```text
False
```

Strings can also be compared using ordering operators such as `<` and `>`.

Python compares strings lexicographically, based on the Unicode code points of their characters.

```python
print("R1" < "R2")
print("R10" < "R2")
```

Output:

```text
True
True
```

The second comparison is true because strings are compared character by character, not according to the numeric values embedded within them.

Similarly, comparing IP addresses as strings does not necessarily produce the expected numeric ordering.

The Python `ipaddress` module can be used when numeric IP address comparisons are required.

### Comparing Different Data Types

Values of different types are not necessarily equal, even if they have similar representations.

```python
print(100 == "100")
```

Output:

```text
False
```

The first value is an integer, and the second is a string.

However, compatible numeric types can compare as equal:

```python
print(100 == 100.0)
```

Output:

```text
True
```

Ordering comparisons between incompatible types can result in a `TypeError`.

For example:

```python
print("100" > 50)
```

The string must first be converted to a compatible numeric type:

```python
print(int("100") > 50)
```

Output:

```text
True
```

### Assignment vs. Equality

Do not confuse the assignment operator (`=`) with the equality operator (`==`).

```python
status = "up"
```

This assigns the string `"up"` to `status`.

```python
status == "up"
```

This compares the value referenced by `status` to `"up"`.

For example, the following conditional statement is invalid:

```python
if status = "up":
    print("Interface is up")
```

Correct:

```python
if status == "up":
    print("Interface is up")
```

### Chained Comparisons

Python supports chaining multiple comparison operators.

For example, determine whether a VLAN ID is within the range 1 through 4094:

```python
vlan_id = 100

print(1 <= vlan_id <= 4094)
```

Output:

```text
True
```

For this example, the chained comparison is equivalent to:

```python
print(vlan_id >= 1 and vlan_id <= 4094)
```

Chained comparisons provide a concise way to validate numeric ranges.

For example, determine whether an HTTP status code belongs to the successful 2xx category:

```python
status_code = 201

print(200 <= status_code < 300)
```

Output:

```text
True
```

---

## Logical Operators

Logical operators combine or negate conditions.

Python provides three logical operators:

| Operator | Description |
|---|---|
| `and` | Logical AND |
| `or` | Logical OR |
| `not` | Logical NOT |

Python uses the keywords `and`, `or`, and `not`, rather than the `&&`, `||`, and `!` operators used by some other programming languages.

### Logical AND

When both operands are Boolean values, `and` produces `True` only if both operands are `True`.

| A | B | A and B |
|---|---|---|
| `False` | `False` | `False` |
| `False` | `True` | `False` |
| `True` | `False` | `False` |
| `True` | `True` | `True` |

For example:

```python
admin_status = "up"
oper_status = "up"

print(admin_status == "up" and oper_status == "up")
```

Output:

```text
True
```

Both conditions must be true.

If either condition is false, the combined condition is false.

### Logical OR

When both operands are Boolean values, `or` produces `True` if at least one operand is `True`.

| A | B | A or B |
|---|---|---|
| `False` | `False` | `False` |
| `False` | `True` | `True` |
| `True` | `False` | `True` |
| `True` | `True` | `True` |

For example, determine whether either CPU or memory utilization exceeds its threshold:

```python
cpu_utilization = 85
memory_utilization = 60

print(cpu_utilization > 80 or memory_utilization > 80)
```

Output:

```text
True
```

Only one of the two conditions needs to be true.

Logical OR is inclusive: if both conditions are true, the result is also true.

### Logical NOT

The `not` operator negates the truth value of its operand.

| A | not A |
|---|---|
| `False` | `True` |
| `True` | `False` |

For example:

```python
reachable = False

print(not reachable)
```

Output:

```text
True
```

Logical NOT is useful when checking for undesirable conditions.

```python
reachable = False

if not reachable:
    print("Device is unreachable")
```

Output:

```text
Device is unreachable
```

### Combining Logical Operators

Multiple logical operators can be combined within an expression.

```python
reachable = True
authenticated = True
maintenance_mode = False

print(reachable and authenticated and not maintenance_mode)
```

Output:

```text
True
```

Parentheses can be used to group related conditions:

```python
cpu_high = False
memory_high = True
maintenance_mode = False

alert = (cpu_high or memory_high) and not maintenance_mode

print(alert)
```

Output:

```text
True
```

An alert is generated if:

- CPU or memory utilization is high.
- The device is not in maintenance mode.

---

## Logical Operators and Truthiness

As introduced in [Variables and Basic Data Types](data-types.md), Python can evaluate non-Boolean values in a Boolean context.

Common falsy values include:

- `False`
- `None`
- Numeric zero
- Empty strings
- Empty collections

Nonzero numbers and nonempty built-in collections and strings are truthy.

For example:

```python
description = ""

print(not description)
```

Output:

```text
True
```

The empty string is falsy, so negating its truth value produces `True`.

### Return Values of and and or

Although `and` and `or` are logical operators, they do not necessarily return Boolean values.

They return one of their operands.

#### and

The expression `A and B`:

- Returns `A` if `A` is falsy.
- Otherwise, returns `B`.

For example:

```python
print("R1" and "R2")
print("" and "R2")
print(0 and 100)
```

Output:

```text
R2

0
```

The second expression returns an empty string, producing a blank line.

#### or

The expression `A or B`:

- Returns `A` if `A` is truthy.
- Otherwise, returns `B`.

For example:

```python
print("R1" or "R2")
print("" or "R2")
print(None or 100)
```

Output:

```text
R1
R2
100
```

This behavior is useful when providing default values.

```python
hostname = ""

hostname = hostname or "UNKNOWN"

print(hostname)
```

Output:

```text
UNKNOWN
```

If `hostname` contains a nonempty string, its original value is retained.

However, be careful when falsy values are valid.

```python
packet_loss = 0

packet_loss = packet_loss or "UNKNOWN"

print(packet_loss)
```

Output:

```text
UNKNOWN
```

Zero is a valid packet loss measurement, but it is replaced because it is falsy.

If only `None` should be replaced, explicitly check for `None` instead.

#### not

Unlike `and` and `or`, the `not` operator always returns a Boolean value.

```python
print(not "")
print(not "R1")
print(not 0)
print(not 100)
```

Output:

```text
True
False
True
False
```

---

## Short-Circuit Evaluation

Python uses **short-circuit evaluation** when evaluating expressions involving `and` and `or`.

The second operand is evaluated only if necessary.

### Short-Circuit Evaluation with and

If the first operand is falsy, the second operand is not evaluated.

```python
print(False and True)
```

The result is already determined by the first operand.

This behavior can be used to avoid invalid operations.

```python
total_packets = 0
lost_packets = 10

if total_packets > 0 and lost_packets / total_packets > 0.1:
    print("High packet loss")
```

The expression `total_packets > 0` evaluates to `False`.

Therefore, Python does not evaluate:

```python
lost_packets / total_packets > 0.1
```

This prevents a `ZeroDivisionError`.

### Short-Circuit Evaluation with or

If the first operand is truthy, the second operand is not evaluated.

```python
print(True or False)
```

The result is already determined by the first operand.

For example:

```python
reachable = True

print(reachable or undefined_variable)
```

Output:

```text
True
```

Although `undefined_variable` has not been defined, no `NameError` occurs because the second operand is never evaluated.

### Practical Example

Consider a dictionary that represents interface information:

```python
interface = None
```

The following expression safely checks whether interface information is available and whether the interface is up:

```python
if interface is not None and interface["status"] == "up":
    print("Interface is up")
```

Because `interface` is `None`, the first condition is false.

Python does not attempt to access `interface["status"]`.

Without short-circuit evaluation, attempting to access a dictionary key on `None` would cause an error.

Short-circuit evaluation is particularly useful when processing optional or incomplete data returned by APIs.

---

## Membership Operators

Membership operators determine whether a value exists within another object, such as a string or collection.

| Operator | Description |
|---|---|
| `in` | Tests whether a value is present |
| `not in` | Tests whether a value is absent |

### String Membership

When used with strings, membership operators test for substrings.

```python
command_output = "Interface GigabitEthernet1 is down"

print("down" in command_output)
print("up" in command_output)
```

Output:

```text
True
False
```

This is useful when processing CLI output and log messages.

```python
syslog = "%LINK-3-UPDOWN: Interface GigabitEthernet1, changed state to down"

if "changed state to down" in syslog:
    print("Interface failure detected")
```

Output:

```text
Interface failure detected
```

String membership tests are case-sensitive.

```python
print("DOWN" in "Interface is down")
```

Output:

```text
False
```

Membership tests do not inherently distinguish complete words from substrings.

```python
print("up" in "backup")
```

Output:

```text
True
```

Regular expressions and other string-processing techniques can be used when more precise matching is required.

### List Membership

When used with lists, membership operators test whether an equal element is present.

```python
devices = ["R1", "R2", "R3"]

print("R2" in devices)
print("R4" in devices)
print("R4" not in devices)
```

Output:

```text
True
False
True
```

Unlike string membership, list membership does not perform substring matching against each element.

```python
print("R" in ["R1", "R2"])
```

Output:

```text
False
```

### Dictionary Membership

When used with a dictionary, membership operators test for **keys**, not values.

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1"
}

print("hostname" in device)
print("R1" in device)
```

Output:

```text
True
False
```

To test whether a value exists in a dictionary, use the `values()` method:

```python
print("R1" in device.values())
```

Output:

```text
True
```

Membership operators are particularly useful when determining whether an expected field exists in an API response.

```python
if "hostname" in device:
    print(device["hostname"])
```

Output:

```text
R1
```

Lists and dictionaries are covered in detail in subsequent pages.

---

## Identity Operators

Identity operators determine whether two expressions reference the same object.

| Operator | Description |
|---|---|
| `is` | Tests whether both operands reference the same object |
| `is not` | Tests whether the operands reference different objects |

### Equality vs. Identity

The equality operator (`==`) compares values.

The identity operator (`is`) compares object identity.

Consider the following example:

```python
devices1 = ["R1", "R2"]
devices2 = ["R1", "R2"]
devices3 = devices1
```

Compare the values:

```python
print(devices1 == devices2)
print(devices1 == devices3)
```

Output:

```text
True
True
```

All three variables reference lists with equal contents.

Compare the identities:

```python
print(devices1 is devices2)
print(devices1 is devices3)
```

Output:

```text
False
True
```

`devices1` and `devices2` reference separate list objects with equal contents.

`devices1` and `devices3` reference the same list object.

```text
devices1 ------+
               |
               v
          ["R1", "R2"]
               ^
               |
devices3 ------+


devices2 ----> ["R1", "R2"]
```

Do not use `is` to compare ordinary string or numeric values.

For example:

```python
hostname == "R1"
```

Is preferable to:

```python
hostname is "R1"
```

Python might reuse certain immutable objects internally, so identity comparisons can sometimes produce seemingly unexpected results.

Use `==` when comparing values.

### Checking for None

The most common use of identity operators in basic network automation is checking whether a value is `None`.

```python
description = None

print(description is None)
```

Output:

```text
True
```

To check whether a value is not `None`:

```python
description = "WAN connection"

print(description is not None)
```

Output:

```text
True
```

Python provides only one instance of `NoneType`: `None` itself.

Therefore, identity comparisons are the preferred method of checking for `None`.

---

## Bitwise Operators

Bitwise operators perform operations on the binary representations of integers.

| Operator | Operation |
|---|---|
| `&` | Bitwise AND |
| `\|` | Bitwise OR |
| `^` | Bitwise XOR |
| `~` | Bitwise NOT |
| `<<` | Left shift |
| `>>` | Right shift |

Bitwise operators can be useful when working with subnet masks, protocol flags, and other binary data.

However, extensive knowledge of bitwise operations is not necessary for most CCIE EI automation tasks.

### Bitwise AND

Bitwise AND produces a `1` bit wherever both corresponding operand bits are `1`.

```text
  1100
& 1010
------
  1000
```

Python example:

```python
result = 0b1100 & 0b1010

print(bin(result))
```

Output:

```text
0b1000
```

### Bitwise OR

Bitwise OR produces a `1` bit wherever at least one of the corresponding operand bits is `1`.

```text
  1100
| 1010
------
  1110
```

Python example:

```python
result = 0b1100 | 0b1010

print(bin(result))
```

Output:

```text
0b1110
```

### Bitwise XOR

Bitwise XOR produces a `1` bit wherever the corresponding operand bits differ.

```text
  1100
^ 1010
------
  0110
```

Python example:

```python
result = 0b1100 ^ 0b1010

print(bin(result))
```

Output:

```text
0b110
```

### Bit Shifts

The left-shift operator (`<<`) shifts bits to the left.

```python
print(1 << 8)
```

Output:

```text
256
```

For integers, shifting left by `n` bits is equivalent to multiplying by `2 ** n`.

The right-shift operator (`>>`) shifts bits to the right.

```python
print(256 >> 8)
```

Output:

```text
1
```

For integers, shifting right by `n` bits is equivalent to floor division by `2 ** n`.

### Bitwise vs. Logical Operators

Do not confuse bitwise operators with logical operators.

| Logical Operator | Bitwise Operator |
|---|---|
| `and` | `&` |
| `or` | `\|` |
| `not` | `~` |

Logical operators evaluate truthiness.

Bitwise operators operate on integer bits when used with integers.

For example:

```python
print(12 and 10)
print(12 & 10)
```

Output:

```text
10
8
```

The logical expression returns `10` because both operands are truthy.

The bitwise expression performs AND on the binary representations of the integers.

Unlike `and` and `or`, the bitwise operators `&` and `|` do not perform short-circuit evaluation.

For ordinary conditional logic, use `and`, `or`, and `not`.

---

## Operator Precedence

**Operator precedence** determines the order in which operations within an expression are grouped.

For example:

```python
print(10 + 2 * 3)
```

Output:

```text
16
```

Multiplication has higher precedence than addition.

Parentheses can be used to explicitly group operations:

```python
print((10 + 2) * 3)
```

Output:

```text
36
```

The following table summarizes the relative precedence of operators introduced in this page, from highest to lowest.

| Precedence | Operators |
|---|---|
| Highest | Parenthesized expressions |
| | `**` |
| | Unary `+`, unary `-`, `~` |
| | `*`, `/`, `//`, `%` |
| | `+`, `-` |
| | `<<`, `>>` |
| | `&` |
| | `^` |
| | `\|` |
| | `==`, `!=`, `<`, `>`, `<=`, `>=`, `is`, `is not`, `in`, `not in` |
| | `not` |
| | `and` |
| Lowest | `or` |

Ordinary assignment using `=` is a statement rather than an expression operator and is therefore not included in this table.

### Logical Operator Precedence

For logical operators, the precedence order is:

1. `not`
2. `and`
3. `or`

For example:

```python
print(True or False and False)
```

Output:

```text
True
```

Because `and` has higher precedence than `or`, the expression is grouped as follows:

```python
print(True or (False and False))
```

Using parentheses changes the grouping:

```python
print((True or False) and False)
```

Output:

```text
False
```

### Comparison and Logical Operators

Comparison operators have higher precedence than logical operators.

For example:

```python
cpu = 85
memory = 60

print(cpu > 80 or memory > 80)
```

This expression is grouped as follows:

```python
print((cpu > 80) or (memory > 80))
```

Output:

```text
True
```

Although parentheses are not required in this example, they can improve readability in more complex expressions.

It is not necessary to memorize the complete Python operator precedence table for CCIE EI.

When the intended grouping is unclear, use parentheses explicitly.

---

## Common Errors

### Comparing Strings and Numbers

Incorrect:

```python
status_code = "200"

print(status_code == 200)
```

Output:

```text
False
```

Correct:

```python
print(int(status_code) == 200)
```

Output:

```text
True
```

### Incorrect Logical OR Expression

Consider the following expression:

```python
hostname = "R3"

print(hostname == "R1" or "R2")
```

Output:

```text
R2
```

This expression does not compare `hostname` to both `"R1"` and `"R2"`.

Instead, Python evaluates:

```python
(hostname == "R1") or "R2"
```

Because the first operand is false, `or` returns the second operand.

The nonempty string `"R2"` is truthy, so this expression also behaves unexpectedly when used in an `if` statement.

Correct:

```python
print(hostname == "R1" or hostname == "R2")
```

Output:

```text
False
```

Alternatively, use a membership test:

```python
print(hostname in ["R1", "R2"])
```

Output:

```text
False
```

The membership test is generally more concise and readable.

### Using Identity Instead of Equality

Incorrect:

```python
hostname is "R1"
```

Correct:

```python
hostname == "R1"
```

Use identity operators to compare object identity, not ordinary values.

### Division by Zero

The following expression results in a `ZeroDivisionError`:

```python
print(100 / 0)
```

Ensure that the divisor is nonzero before performing division.

For example:

```python
total_packets = 0
lost_packets = 10

if total_packets != 0:
    print(lost_packets / total_packets)
```

---

## Example: Evaluating Network Device Health

Consider the following device information:

```python
hostname = "R1"
reachable = True
cpu_utilization = 85
memory_utilization = 65
maintenance_mode = False

cpu_threshold = 80
memory_threshold = 80
```

Determine whether resource utilization exceeds either threshold:

```python
high_utilization = (
    cpu_utilization > cpu_threshold
    or memory_utilization > memory_threshold
)

print(high_utilization)
```

Output:

```text
True
```

Determine whether an alert should be generated:

```python
alert = (
    reachable
    and high_utilization
    and not maintenance_mode
)

print(alert)
```

Output:

```text
True
```

The alert condition requires that:

- The device is reachable.
- CPU or memory utilization exceeds its threshold.
- The device is not in maintenance mode.

This example demonstrates how comparison and logical operators can be combined to implement practical network monitoring logic.

Conditional statements, covered later in this section, allow scripts to perform actions based on the results of these expressions.

---

## Practice Exercises

### Exercise 1: Arithmetic Operators

Determine the output of the following statements:

```python
print(10 / 3)
print(10 // 3)
print(10 % 3)
print(2 ** 8)
```

<details>
<summary>Show Solution</summary>

```text
3.3333333333333335
3
1
256
```

- `/` performs division.
- `//` performs floor division.
- `%` calculates the remainder associated with floor division.
- `**` performs exponentiation.

</details>

### Exercise 2: Assignment Operators

Determine the output of the following script:

```python
counter = 100

counter += 50
counter -= 25
counter *= 2

print(counter)
```

<details>
<summary>Show Solution</summary>

```text
250
```

The value changes as follows:

1. `100 + 50 = 150`
2. `150 - 25 = 125`
3. `125 * 2 = 250`

</details>

### Exercise 3: VLAN ID Validation

Given the following variable:

```python
vlan_id = 100
```

Write an expression that evaluates to `True` if the VLAN ID is between 1 and 4094, inclusive.

<details>
<summary>Show Solution</summary>

```python
print(1 <= vlan_id <= 4094)
```

Output:

```text
True
```

Alternatively:

```python
print(vlan_id >= 1 and vlan_id <= 4094)
```

</details>

### Exercise 4: HTTP Status Code Validation

Given the following variable:

```python
status_code = 201
```

Write an expression that determines whether the status code belongs to the successful 2xx category.

<details>
<summary>Show Solution</summary>

```python
print(200 <= status_code < 300)
```

Output:

```text
True
```

</details>

### Exercise 5: Logical Operators

Determine the output of the following statements:

```python
print(True and False)
print(True or False)
print(not True)
print(False or True and False)
print(not (True and False))
```

<details>
<summary>Show Solution</summary>

```text
False
True
False
False
True
```

The `and` operator has higher precedence than `or`.

</details>

### Exercise 6: Truthiness and Logical Operators

Determine the output of the following statements:

```python
print("R1" or "R2")
print("" or "UNKNOWN")
print("R1" and "R2")
print(0 and 100)
print(not "False")
```

<details>
<summary>Show Solution</summary>

```text
R1
UNKNOWN
R2
0
False
```

Remember that `and` and `or` return one of their operands, whereas `not` always returns a Boolean.

The string `"False"` is truthy because it is nonempty.

</details>

### Exercise 7: Membership Operators

Given the following variables:

```python
devices = ["R1", "R2", "R3"]
output = "OSPF adjacency is FULL"
```

Write expressions that determine whether:

1. `R2` exists in the device list.
2. `R4` does not exist in the device list.
3. The string `FULL` appears in the output.

<details>
<summary>Show Solution</summary>

```python
print("R2" in devices)
print("R4" not in devices)
print("FULL" in output)
```

Output:

```text
True
True
True
```

</details>

### Exercise 8: Equality and Identity

Determine the output of the following script:

```python
a = ["R1", "R2"]
b = ["R1", "R2"]
c = a

print(a == b)
print(a is b)
print(a == c)
print(a is c)
```

<details>
<summary>Show Solution</summary>

```text
True
False
True
True
```

The variables `a` and `b` reference separate objects with equal contents.

The variables `a` and `c` reference the same object.

</details>

### Exercise 9: Short-Circuit Evaluation

Determine whether the following script produces an error:

```python
packets = 0

print(packets != 0 and 100 / packets > 10)
```

<details>
<summary>Show Solution</summary>

No error occurs.

Output:

```text
False
```

The first condition is false, so Python does not evaluate the second condition.

Short-circuit evaluation prevents division by zero.

</details>

### Exercise 10: Correct a Logical Expression

The following script is intended to determine whether the hostname is `R1` or `R2`.

```python
hostname = "R3"

if hostname == "R1" or "R2":
    print("Target device")
```

Correct the conditional expression.

<details>
<summary>Show Solution</summary>

```python
if hostname == "R1" or hostname == "R2":
    print("Target device")
```

Alternatively:

```python
if hostname in ["R1", "R2"]:
    print("Target device")
```

Neither corrected version displays a message because the hostname is `R3`.

</details>

### Exercise 11: Interface Verification

Given the following variables:

```python
admin_status = "up"
oper_status = "down"
maintenance_mode = False
```

Write an expression that evaluates to `True` if:

- The interface is administratively up.
- The interface is operationally down.
- The device is not in maintenance mode.

<details>
<summary>Show Solution</summary>

```python
failure = (
    admin_status == "up"
    and oper_status == "down"
    and not maintenance_mode
)

print(failure)
```

Output:

```text
True
```

</details>

---

## Key Concepts

- Operators perform operations on operands.
- Arithmetic operators perform mathematical operations.
- `/` performs division and produces a floating-point result when dividing integers.
- `//` performs floor division.
- `%` calculates the remainder associated with floor division.
- `**` performs exponentiation.
- Augmented assignment operators combine an operation with assignment.
- Python does not support `++` or `--` as increment and decrement operators.
- `=` performs assignment, whereas `==` tests equality.
- Comparison operators normally produce Boolean results when comparing built-in values.
- Python supports chained comparisons.
- `and` requires both operands to be truthy for the combined expression to be truthy.
- `or` requires at least one operand to be truthy.
- `not` negates the truth value of its operand.
- `and` and `or` return one of their operands, not necessarily a Boolean.
- `not` always returns a Boolean.
- Short-circuit evaluation can prevent unnecessary or invalid operations.
- `in` and `not in` perform membership tests.
- String membership tests for substrings.
- Dictionary membership tests for keys by default.
- `==` compares values, whereas `is` compares object identity.
- `is None` and `is not None` are the preferred methods of checking for `None`.
- Bitwise operators manipulate integer bits.
- Logical operators and bitwise operators perform different operations.
- The precedence order of logical operators is `not`, `and`, and then `or`.
- Parentheses can be used to explicitly group operations.

---

## References

- [Python Tutorial: An Informal Introduction to Python](https://docs.python.org/3/tutorial/introduction.html)
- [Python Standard Library: Built-in Types](https://docs.python.org/3/library/stdtypes.html)
- [Python Language Reference: Expressions](https://docs.python.org/3/reference/expressions.html)
- [Python Language Reference: Operator Precedence](https://docs.python.org/3/reference/expressions.html#operator-precedence)