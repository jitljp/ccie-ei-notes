# Conditional Statements

**Conditional statements** allow a Python script to execute different blocks of code depending on whether specified conditions are satisfied.

Conditional statements are frequently used in network automation to:

- Evaluate HTTP response status codes.
- Identify unreachable devices.
- Verify interface and routing protocol states.
- Generate configurations based on device attributes.
- Determine whether corrective actions are required.

Python provides three keywords for conditional execution: `if`, `elif`, and `else`.

---

## if Statements

An `if` statement executes a block of code if its condition evaluates to a truthy value.

Syntax:

```python
if condition:
    statements
```

For example:

```python
status = "down"

if status == "down":
    print("Interface is down")
```

Output:

```text
Interface is down
```

If the condition is false, the indented block is skipped.

Execution then continues with the next statement outside the block.

```python
status = "up"

if status == "down":
    print("Interface is down")

print("Check complete")
```

Output:

```text
Check complete
```

Remember that the condition must be followed by a colon, and the associated code block must be indented.

---

## if-else Statements

An `else` block executes if the preceding `if` condition is false.

Syntax:

```python
if condition:
    statements
else:
    statements
```

For example:

```python
status_code = 200

if 200 <= status_code < 300:
    print("Request successful")
else:
    print("Request unsuccessful")
```

Output:

```text
Request successful
```

Exactly one of the two blocks is executed.

The `else` keyword does not specify a condition.

---

## if-elif-else Statements

The `elif` keyword (short for **else if**) allows additional conditions to be evaluated.

Syntax:

```python
if condition1:
    statements
elif condition2:
    statements
elif condition3:
    statements
else:
    statements
```

For example:

```python
status_code = 404

if 200 <= status_code < 300:
    print("Success")
elif 400 <= status_code < 500:
    print("Client error")
elif 500 <= status_code < 600:
    print("Server error")
else:
    print("Other response")
```

Output:

```text
Client error
```

Python evaluates the conditions from top to bottom.

- The first block whose condition is true is executed.
- Remaining conditions in the same chain are not evaluated.
- The `else` block executes only if all preceding conditions are false.

An `if` statement can have multiple `elif` blocks.

Both `elif` and `else` are optional.

---

## Independent if Statements vs. elif

Multiple independent `if` statements behave differently from an `if-elif` chain.

Consider the following example:

```python
cpu = 95

if cpu >= 70:
    print("Warning")

if cpu >= 90:
    print("Critical")
```

Output:

```text
Warning
Critical
```

Both conditions are evaluated independently, and both blocks are executed.

Now consider the following example:

```python
cpu = 95

if cpu >= 70:
    print("Warning")
elif cpu >= 90:
    print("Critical")
```

Output:

```text
Warning
```

Although both conditions are true, only the first matching block is executed.

This illustrates why the order of conditions is important.

To correctly classify CPU utilization, evaluate the higher threshold first:

```python
cpu = 95

if cpu >= 90:
    print("Critical")
elif cpu >= 70:
    print("Warning")
else:
    print("Normal")
```

Output:

```text
Critical
```

Use independent `if` statements when multiple conditions should be evaluated independently.

Use `if-elif-else` when only one of several alternative blocks should be executed.

---

## Combining Conditions

The logical operators `and`, `or`, and `not` can be used to construct more complex conditions.

For example:

```python
admin_status = "up"
oper_status = "down"

if admin_status == "up" and oper_status == "down":
    print("Unexpected interface failure")
```

Output:

```text
Unexpected interface failure
```

Membership tests are also useful in conditional statements.

```python
hostname = "R2"
targets = ["R1", "R2", "R3"]

if hostname in targets:
    print("Target device")
```

Output:

```text
Target device
```

Comparison and logical operators are covered in [Operators, Comparisons, and Boolean Logic](operators.md).

---

## Truthiness in Conditional Statements

A condition does not need to explicitly compare two values.

Python evaluates the truthiness of the condition.

For example:

```python
unreachable_devices = ["R2", "R4"]

if unreachable_devices:
    print("Unreachable devices detected")
else:
    print("All devices are reachable")
```

Output:

```text
Unreachable devices detected
```

A nonempty list is truthy, whereas an empty list is falsy.

The following pattern checks whether a collection is empty:

```python
unreachable_devices = []

if not unreachable_devices:
    print("All devices are reachable")
```

Output:

```text
All devices are reachable
```

### Boolean Variables

Boolean variables can be evaluated directly.

```python
reachable = True

if reachable:
    print("Device is reachable")
```

There is generally no need to explicitly compare a Boolean variable to `True` or `False`.

Preferred:

```python
if reachable:
    print("Device is reachable")
```

```python
if not reachable:
    print("Device is unreachable")
```

### Checking for None

Truthiness tests should not be confused with checks for missing values.

For example:

```python
packet_loss = 0
```

The following condition is false because `0` is falsy:

```python
if packet_loss:
    print("Measurement available")
```

However, `0` is a valid packet loss measurement.

To determine whether a measurement is available, explicitly check for `None`.

```python
if packet_loss is not None:
    print("Measurement available")
```

Output:

```text
Measurement available
```

Use `is None` and `is not None` when checking specifically for missing values.

---

## Nested Conditional Statements

Conditional statements can be placed inside other conditional statements.

```python
reachable = True
cpu = 95

if reachable:
    if cpu >= 90:
        print("Critical CPU utilization")
    else:
        print("CPU utilization acceptable")
else:
    print("Device unreachable")
```

Output:

```text
Critical CPU utilization
```

The inner conditional statement is evaluated only if the outer condition is true.

Each nested block requires an additional indentation level.

When only a single action depends on multiple conditions, logical operators can often simplify nested conditional statements.

For example:

```python
if reachable:
    if cpu >= 90:
        print("Critical CPU utilization")
```

Equivalent:

```python
if reachable and cpu >= 90:
    print("Critical CPU utilization")
```

Use whichever structure makes the intended logic clearer.

---

## Conditional Expressions

A **conditional expression** selects one of two values based on a condition.

It is sometimes called a **ternary expression**.

Syntax:

```python
value_if_true if condition else value_if_false
```

For example:

```python
reachable = True

status = "up" if reachable else "down"

print(status)
```

Output:

```text
up
```

This is equivalent to:

```python
if reachable:
    status = "up"
else:
    status = "down"
```

Conditional expressions are useful for simple value assignments.

For example:

```python
enabled = False

command = "no shutdown" if enabled else "shutdown"

print(command)
```

Output:

```text
shutdown
```

For more complex conditional logic, ordinary `if-elif-else` statements are generally easier to read.

---

## Example: Conditional Configuration Generation

Consider the following dictionary representing an interface configuration:

```python
interface = {
    "name": "GigabitEthernet1",
    "description": "WAN connection",
    "address": "192.168.1.1",
    "mask": "255.255.255.0",
    "enabled": True
}
```

The following script generates a configuration based on the values in the dictionary:

```python
commands = []

commands.append(f"interface {interface['name']}")

if interface.get("description"):
    commands.append(f" description {interface['description']}")

if interface.get("address") and interface.get("mask"):
    commands.append(
        f" ip address {interface['address']} {interface['mask']}"
    )

if interface["enabled"]:
    commands.append(" no shutdown")
else:
    commands.append(" shutdown")

print("\n".join(commands))
```

Output:

```text
interface GigabitEthernet1
 description WAN connection
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

The script uses independent `if` statements to determine whether optional configuration commands should be included.

The `if-else` statement determines whether the interface should be enabled or disabled.

This example combines several previously studied concepts:

- Dictionary access.
- Optional fields and the `get()` method.
- Conditional execution.
- Boolean variables and truthiness.
- List manipulation.
- F-strings.
- The `join()` method.

Similar conditional configuration generation can also be performed using Jinja templates, which are covered in Section 5.1.d.

---

## Practice Exercises

### Exercise 1: Classify HTTP Responses

Given the following variable:

```python
status_code = 401
```

Write a conditional statement that classifies HTTP response status codes as follows:

| Status Code | Classification |
|---|---|
| 200–299 | Success |
| 300–399 | Redirection |
| 400–499 | Client error |
| 500–599 | Server error |
| Other | Other response |

Expected output:

```text
Client error
```

<details>
<summary>Show Solution</summary>

```python
if 200 <= status_code < 300:
    print("Success")
elif 300 <= status_code < 400:
    print("Redirection")
elif 400 <= status_code < 500:
    print("Client error")
elif 500 <= status_code < 600:
    print("Server error")
else:
    print("Other response")
```

</details>

### Exercise 2: Classify CPU Utilization

Given the following variable:

```python
cpu = 85
```

Classify CPU utilization according to the following thresholds:

- 90 or higher: Critical
- 70 or higher, but below 90: Warning
- Below 70: Normal

Expected output:

```text
Warning
```

<details>
<summary>Show Solution</summary>

```python
if cpu >= 90:
    print("Critical")
elif cpu >= 70:
    print("Warning")
else:
    print("Normal")
```

The order of the conditions is important because only the first matching block is executed.

</details>

### Exercise 3: Verify Interface State

Given the following dictionary:

```python
interface = {
    "name": "GigabitEthernet1",
    "admin_status": "up",
    "oper_status": "down"
}
```

Classify the interface according to the following rules:

- If the administrative status is `down`, display `Administratively down`.
- Otherwise, if the operational status is `down`, display `Interface failure`.
- Otherwise, if the operational status is `up`, display `Operational`.
- Otherwise, display `Unknown status`.

Expected output:

```text
GigabitEthernet1: Interface failure
```

<details>
<summary>Show Solution</summary>

```python
if interface["admin_status"] == "down":
    status = "Administratively down"
elif interface["oper_status"] == "down":
    status = "Interface failure"
elif interface["oper_status"] == "up":
    status = "Operational"
else:
    status = "Unknown status"

print(f"{interface['name']}: {status}")
```

</details>

### Exercise 4: Generate an Interface Configuration

Given the following dictionary:

```python
interface = {
    "name": "GigabitEthernet1",
    "description": "WAN",
    "enabled": False
}
```

Generate an interface configuration according to the following requirements:

1. Always include the interface declaration.
2. Include a description command only if the description exists and is nonempty.
3. Include `no shutdown` if the interface is enabled, or `shutdown` otherwise.
4. Store the commands in a list before joining them into a multiline string.

Expected output:

```text
interface GigabitEthernet1
 description WAN
 shutdown
```

Test your solution again after removing the `"description"` key and setting `"enabled"` to `True`.

<details>
<summary>Show Solution</summary>

```python
commands = [f"interface {interface['name']}"]

if interface.get("description"):
    commands.append(f" description {interface['description']}")

if interface["enabled"]:
    commands.append(" no shutdown")
else:
    commands.append(" shutdown")

print("\n".join(commands))
```

Alternatively, use a conditional expression for the final command:

```python
commands.append(
    " no shutdown" if interface["enabled"] else " shutdown"
)
```

</details>

---

## Key Concepts

- An `if` block executes if its condition is truthy.
- An `elif` block specifies an additional condition.
- An `else` block executes if all preceding conditions in the chain are false.
- Only the first matching block in an `if-elif-else` chain is executed.
- Independent `if` statements are evaluated independently.
- The order of conditions in an `if-elif-else` chain is important.
- Empty collections, zero, and `None` are falsy.
- Use `is None` or `is not None` when checking specifically for missing values.
- Conditional statements can be nested.
- Conditional expressions select between two values based on a condition.

---

## References

- [Python Tutorial: More Control Flow Tools](https://docs.python.org/3/tutorial/controlflow.html)
- [Python Language Reference: The if Statement](https://docs.python.org/3/reference/compound_stmts.html#the-if-statement)
- [Python Language Reference: Conditional Expressions](https://docs.python.org/3/reference/expressions.html#conditional-expressions)