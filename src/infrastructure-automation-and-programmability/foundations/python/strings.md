# Strings, String Methods, and Formatting

A **string** (`str`) is an immutable sequence of Unicode characters representing textual data.

Strings are used extensively in network automation to represent hostnames, IP addresses, CLI commands, configuration files, URLs, and API responses.

This page focuses on the string operations and methods most useful for network automation.

---

## Creating Strings

Strings can be enclosed in single or double quotation marks.

```python
hostname = "R1"
address = '192.168.1.1'
```

Both quotation styles are equivalent.

Using different quotation styles is useful when a string contains quotation marks:

```python
message = 'The hostname is "R1"'
```

### Multiline Strings

Triple quotation marks allow strings to span multiple lines.

```python
config = """interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 description Router ID"""

print(config)
```

Output:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 description Router ID
```

Multiline strings are particularly useful for representing CLI output, device configurations, and structured data.

Whitespace and newline characters within a multiline string become part of the string.

---

## Escape Sequences

An **escape sequence** represents a special character within a string.

Escape sequences begin with a backslash (`\`).

| Escape Sequence | Description |
|---|---|
| `\n` | Newline |
| `\t` | Horizontal tab |
| `\r` | Carriage return |
| `\\` | Literal backslash |
| `\"` | Double quotation mark |
| `\'` | Single quotation mark |

For example:

```python
print("R1\nR2\nR3")
```

Output:

```text
R1
R2
R3
```

The `\n` escape sequence is particularly useful when generating multiline device configurations.

---

## Raw Strings

A **raw string** is created by prefixing a string literal with `r`.

Raw strings treat most backslashes as literal characters.

Compare the following examples:

```python
print("R1\nR2")
```

Output:

```text
R1
R2
```

```python
print(r"R1\nR2")
```

Output:

```text
R1\nR2
```

Raw strings are commonly used when defining regular expression patterns:

```python
pattern = r"\d+\.\d+\.\d+\.\d+"
```

Regular expressions are covered in [Regular Expressions](regex.md).

---

## String Length

The built-in `len()` function returns the number of characters (Unicode code points) in a string.

```python
hostname = "RTR1"

print(len(hostname))
```

Output:

```text
4
```

Whitespace characters are included in the length.

```python
print(len("R1 "))
print(len("R1\n"))
print(len(""))
```

Output:

```text
3
3
0
```

---

## String Indexing

Individual characters within a string can be accessed using an **index**.

Python uses zero-based indexing.

```python
hostname = "RTR1"
```

```text
Character:       R    T    R    1
               +----+----+----+----+
               | R  | T  | R  | 1  |
               +----+----+----+----+
Index:           0    1    2    3
Negative index: -4   -3   -2   -1
```

Examples:

```python
print(hostname[0])
print(hostname[1])
print(hostname[-1])
print(hostname[-2])
```

Output:

```text
R
T
1
R
```

Negative indexes access characters relative to the end of the string.

Attempting to access an index that does not exist results in an `IndexError`.

---

## String Slicing

**Slicing** extracts a portion of a string.

The general syntax is:

```python
string[start:stop:step]
```

| Component | Description |
|---|---|
| `start` | Starting index (inclusive) |
| `stop` | Ending index (exclusive) |
| `step` | Interval and direction between selected characters |

Consider the following string:

```python
hostname = "RTR123"
```

```text
Character:   R   T   R   1   2   3
Index:       0   1   2   3   4   5
```

Examples:

```python
print(hostname[0:3])
print(hostname[:3])
print(hostname[3:])
print(hostname[-3:])
print(hostname[:-1])
```

Output:

```text
RTR
RTR
123
123
RTR12
```

The start and stop indexes can be omitted.

For ordinary forward slicing:

- An omitted start index defaults to the beginning of the string.
- An omitted stop index defaults to the end of the string.

The default step is `1`.

A negative step can be used to reverse a string:

```python
print(hostname[::-1])
```

Output:

```text
321RTR
```

Unlike indexing, out-of-range slice boundaries generally do not cause an `IndexError`.

The same indexing and slicing concepts also apply to lists and tuples.

---

## String Immutability

Strings are **immutable**.

Their contents cannot be modified after creation.

For example:

```python
hostname = "R1"

hostname[1] = "2"
```

This results in a `TypeError`.

Instead, create a new string:

```python
hostname = hostname[0] + "2"

print(hostname)
```

Output:

```text
R2
```

Similarly, string transformation methods return a resulting string rather than modifying the original string.

```python
hostname = "r1"

hostname.upper()

print(hostname)
```

Output:

```text
r1
```

To retain the result, assign it to a variable:

```python
hostname = hostname.upper()

print(hostname)
```

Output:

```text
R1
```

---

## String Operators

As introduced in [Operators, Comparisons, and Boolean Logic](operators.md), several Python operators can be used with strings.

| Operator | Purpose |
|---|---|
| `+` | Concatenation |
| `*` | Repetition |
| `==` | Equality comparison |
| `!=` | Inequality comparison |
| `in` | Substring membership |
| `not in` | Negated substring membership |

Examples:

```python
print("GigabitEthernet" + "1")
print("=" * 10)
print("FULL" in "OSPF adjacency is FULL")
```

Output:

```text
GigabitEthernet1
==========
True
```

String comparisons and membership tests are case-sensitive.

---

## String Methods

A **method** is a callable operation associated with an object.

String methods are accessed using dot notation:

```python
string.method(arguments)
```

For example:

```python
hostname = "r1"

print(hostname.upper())
```

Output:

```text
R1
```

Different string methods return different data types.

For example:

- `upper()` returns a string.
- `split()` returns a list.
- `startswith()` returns a Boolean.

The following sections introduce the string methods most useful for network automation.

---

## Case Conversion

The `lower()` and `upper()` methods convert characters to lowercase and uppercase, respectively.

```python
hostname = "Router1"

print(hostname.lower())
print(hostname.upper())
```

Output:

```text
router1
ROUTER1
```

Case conversion is useful when comparing strings that might use inconsistent capitalization.

```python
status = "UP"

print(status.lower() == "up")
```

Output:

```text
True
```

---

## Removing Leading and Trailing Characters

The following methods remove surrounding whitespace by default:

| Method | Description |
|---|---|
| `strip()` | Remove leading and trailing whitespace |
| `lstrip()` | Remove leading whitespace |
| `rstrip()` | Remove trailing whitespace |

For example:

```python
hostname = "  R1  \n"

print(hostname.strip())
```

Output:

```text
R1
```

Whitespace within the string is not removed.

```python
command = "  show ip route  "

print(command.strip())
```

Output:

```text
show ip route
```

These methods are useful when processing CLI output and information read from files.

### Removing Specific Characters

An optional argument specifies characters to remove instead of whitespace.

For example, remove the trailing prompt character:

```python
prompt = "R1#"

print(prompt.rstrip("#"))
```

Output:

```text
R1
```

Note that the argument specifies individual characters to remove, not an exact substring.

```python
print("R1RR".strip("R"))
```

Output:

```text
1
```

All consecutive `R` characters at either end are removed.

Python 3.9 introduced the `removeprefix()` and `removesuffix()` methods for removing exact prefixes and suffixes. However, these methods might not be available in older Python environments.

---

## Searching Strings

The simplest way to determine whether a substring exists is to use the `in` operator.

```python
output = "OSPF adjacency is FULL"

print("FULL" in output)
```

Output:

```text
True
```

Python also provides several useful string methods for searching.

| Method | Description |
|---|---|
| `startswith()` | Check whether a string begins with a prefix |
| `endswith()` | Check whether a string ends with a suffix |
| `find()` | Return the index of the first occurrence of a substring |
| `count()` | Count non-overlapping occurrences of a substring |

### startswith() and endswith()

```python
interface = "GigabitEthernet1"

print(interface.startswith("GigabitEthernet"))
print(interface.startswith("Loopback"))
```

Output:

```text
True
False
```

```python
filename = "inventory.json"

print(filename.endswith(".json"))
```

Output:

```text
True
```

Multiple acceptable prefixes or suffixes can be specified using a tuple.

```python
filename = "inventory.yaml"

print(filename.endswith((".yaml", ".yml")))
```

Output:

```text
True
```

### find()

The `find()` method returns the index of the first occurrence of a substring.

```python
hostname = "RTR123"

print(hostname.find("123"))
print(hostname.find("SW"))
```

Output:

```text
3
-1
```

If the substring is absent, `find()` returns `-1`.

If only the presence or absence of a substring is required, use `in` instead.

### count()

The `count()` method counts non-overlapping occurrences of a substring.

```python
output = "R1 is down\nR2 is up\nR3 is down"

print(output.count("is down"))
```

Output:

```text
2
```

---

## Replacing Substrings

The `replace()` method returns a string in which occurrences of a specified substring have been replaced.

```python
string.replace(old, new)
```

For example:

```python
interface = "GigabitEthernet1"

print(interface.replace("GigabitEthernet", "Gi"))
```

Output:

```text
Gi1
```

Replace a substring with an empty string to remove it:

```python
mac_address = "00:11:22:33:44:55"

print(mac_address.replace(":", ""))
```

Output:

```text
001122334455
```

By default, `replace()` replaces all occurrences.

An optional third argument limits the number of replacements:

```python
print("R1 R1 R1".replace("R1", "R2", 1))
```

Output:

```text
R2 R1 R1
```

Remember that `replace()` does not modify the original string.

---

## Splitting Strings

The `split()` method divides a string into a list of strings.

It is particularly useful when parsing CLI output.

### Splitting on Whitespace

When no separator is specified, `split()` divides the string on whitespace.

```python
line = "GigabitEthernet1    192.168.1.1    up    up"

fields = line.split()

print(fields)
```

Output:

```text
['GigabitEthernet1', '192.168.1.1', 'up', 'up']
```

Consecutive whitespace characters are treated as a single separator.

Leading and trailing whitespace is ignored.

Individual fields can then be accessed using indexes:

```python
print(fields[0])
print(fields[1])
```

Output:

```text
GigabitEthernet1
192.168.1.1
```

### Specifying a Separator

A specific separator can also be supplied.

```python
address = "192.168.1.1"

print(address.split("."))
```

Output:

```text
['192', '168', '1', '1']
```

The resulting elements are strings, not integers.

### split() vs. split(" ")

Calling `split()` without an argument is different from explicitly specifying a space as the separator.

```python
text = "R1   R2"

print(text.split())
print(text.split(" "))
```

Output:

```text
['R1', 'R2']
['R1', '', '', 'R2']
```

For parsing space-aligned CLI output, `split()` without an argument is generally preferable.

### Limiting Splits

The optional `maxsplit` argument limits the number of splits.

```python
command = "description WAN connection to ISP1"

print(command.split(maxsplit=1))
```

Output:

```text
['description', 'WAN connection to ISP1']
```

This is useful when extracting a field that might contain spaces.

---

## Splitting Multiline Strings

The `splitlines()` method divides a string at line boundaries and returns a list of strings.

```python
output = """R1 is up
R2 is down
R3 is up"""

lines = output.splitlines()

print(lines)
```

Output:

```text
['R1 is up', 'R2 is down', 'R3 is up']
```

Each line can then be processed individually.

```python
for line in lines:
    print(line)
```

Output:

```text
R1 is up
R2 is down
R3 is up
```

The `splitlines()` method recognizes common line endings, including `\n` and `\r\n`.

It is generally preferable to `split("\n")` when processing multiline CLI output.

---

## Joining Strings

The `join()` method combines an iterable of strings into a single string.

The string on which `join()` is called specifies the separator.

```python
separator.join(iterable)
```

For example:

```python
devices = ["R1", "R2", "R3"]

print(", ".join(devices))
```

Output:

```text
R1, R2, R3
```

Use an empty string to concatenate elements without a separator:

```python
octets = ["00", "11", "22", "33", "44", "55"]

print("".join(octets))
```

Output:

```text
001122334455
```

### Joining Configuration Commands

The `join()` method is particularly useful when converting a list of configuration commands into a multiline string.

```python
commands = [
    "interface Loopback0",
    " ip address 1.1.1.1 255.255.255.255",
    " no shutdown"
]

config = "\n".join(commands)

print(config)
```

Output:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

The separator is inserted between elements, not after the final element.

All elements supplied to `join()` must be strings. Attempting to join integers directly results in a `TypeError`.

### split() vs. join()

```text
       "R1,R2,R3"
            |
       split(",")
            |
            v
    ["R1", "R2", "R3"]
            |
       ",".join(...)
            |
            v
       "R1,R2,R3"
```

| Method | Input | Output |
|---|---|---|
| `split()` | String | List of strings |
| `join()` | Iterable of strings | String |

---

## Formatted String Literals (f-strings)

A **formatted string literal**, commonly called an **f-string**, allows Python expressions to be embedded directly within a string.

An f-string is created by prefixing a string literal with `f`.

Expressions are enclosed in curly braces (`{}`).

```python
hostname = "R1"
address = "192.168.1.1"

print(f"{hostname} has IP address {address}")
```

Output:

```text
R1 has IP address 192.168.1.1
```

Unlike ordinary string concatenation, f-strings do not require explicit conversion of integers to strings.

```python
vlan_id = 100

print(f"vlan {vlan_id}")
```

Output:

```text
vlan 100
```

Expressions and method calls can also be included:

```python
hostname = "r1"
rx_packets = 100
tx_packets = 200

print(f"Hostname: {hostname.upper()}")
print(f"Total packets: {rx_packets + tx_packets}")
```

Output:

```text
Hostname: R1
Total packets: 300
```

F-strings are generally the preferred method of constructing formatted strings in modern Python code.

### Generating Multiline Configurations

F-strings can be combined with triple-quoted strings.

```python
interface = "Loopback0"
address = "1.1.1.1"
mask = "255.255.255.255"

config = f"""interface {interface}
 ip address {address} {mask}
 no shutdown"""

print(config)
```

Output:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 no shutdown
```

For more complex configurations, Jinja provides more powerful templating functionality.

Jinja is covered in Section 5.1.d.

---

## Basic Format Specifiers

F-strings support **format specifiers**, which control how values are displayed.

The general syntax is:

```python
f"{expression:format_specifier}"
```

### Decimal Precision

Display a floating-point number with two digits after the decimal point:

```python
latency = 12.345678

print(f"Latency: {latency:.2f} ms")
```

Output:

```text
Latency: 12.35 ms
```

The displayed value is rounded, but the original variable is not modified.

### Field Width and Alignment

A minimum field width can be specified to align output.

| Specifier | Description |
|---|---|
| `<` | Left-align |
| `>` | Right-align |
| `^` | Center-align |

For example:

```python
print(f"{'Hostname':<12}{'Status':<10}")
print(f"{'R1':<12}{'up':<10}")
print(f"{'R2':<12}{'down':<10}")
```

Output:

```text
Hostname    Status
R1          up
R2          down
```

This technique is useful when generating tabular output similar to CLI command output.

There are many additional format specifiers, but extensive knowledge of them is not necessary for CCIE EI.

---

## Other String Formatting Methods

Existing Python scripts might use older string formatting mechanisms.

For example, the `format()` method inserts values into placeholders:

```python
hostname = "R1"
port = 443

print("Connecting to {} on port {}".format(hostname, port))
```

Python also supports percent-style formatting:

```python
print("Connecting to %s on port %d" % (hostname, port))
```

Both examples produce the following output:

```text
Connecting to R1 on port 443
```

The equivalent f-string is:

```python
print(f"Connecting to {hostname} on port {port}")
```

It is sufficient to recognize the older formatting methods. F-strings are generally preferable when writing new automation scripts.

---

## Method Chaining

Multiple methods can be called sequentially on the result of a previous method.

This is called **method chaining**.

For example:

```python
hostname = "  r1  "

hostname = hostname.strip().upper()

print(hostname)
```

Output:

```text
R1
```

The operations are performed in order:

1. `strip()` removes surrounding whitespace.
2. `upper()` converts the resulting string to uppercase.

Another example:

```python
mac_address = "00:AA:BB:CC:DD:EE"

print(mac_address.lower().replace(":", ""))
```

Output:

```text
00aabbccddee
```

Remember that not all string methods return strings.

For example, the following is invalid:

```python
text.split().upper()
```

The `split()` method returns a list, which does not provide an `upper()` method.

---

## Example: Parsing IOS XE CLI Output

Consider the following simplified output of the `show ip interface brief` command:

```python
output = """Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet1       192.168.1.1     YES manual up                    up
GigabitEthernet2       192.168.2.1     YES manual administratively down down
Loopback0              1.1.1.1         YES manual up                    up"""
```

The following script extracts the interface name, IP address, status, and protocol from each line:

```python
for line in output.splitlines()[1:]:
    fields = line.split()

    interface = fields[0]
    address = fields[1]
    status = " ".join(fields[4:-1])
    protocol = fields[-1]

    print(f"{interface:<20}{address:<18}{status:<24}{protocol}")
```

Output:

```text
GigabitEthernet1    192.168.1.1       up                      up
GigabitEthernet2    192.168.2.1       administratively down   down
Loopback0           1.1.1.1           up                      up
```

The script performs the following operations:

1. `splitlines()` divides the output into individual lines.
2. `[1:]` excludes the header line.
3. `split()` divides each line into individual fields.
4. Indexing extracts specific fields.
5. `" ".join(fields[4:-1])` extracts the complete interface status, which might contain multiple words.
6. An f-string formats the resulting output.

The script assumes that the CLI output follows the expected format.

Structured API responses are generally easier to process because they do not require this type of text parsing.

---

## String Method Reference

The following string methods are particularly useful for CCIE EI automation tasks.

| Method | Purpose | Return Type |
|---|---|---|
| `lower()` | Convert to lowercase | `str` |
| `upper()` | Convert to uppercase | `str` |
| `strip()` | Remove surrounding whitespace | `str` |
| `lstrip()` | Remove leading whitespace | `str` |
| `rstrip()` | Remove trailing whitespace | `str` |
| `startswith(prefix)` | Check for a prefix | `bool` |
| `endswith(suffix)` | Check for a suffix | `bool` |
| `find(substring)` | Find a substring's index | `int` |
| `count(substring)` | Count substring occurrences | `int` |
| `replace(old, new)` | Replace substrings | `str` |
| `split()` | Split on whitespace | `list` |
| `split(separator)` | Split using a separator | `list` |
| `splitlines()` | Split at line boundaries | `list` |
| `join(iterable)` | Combine strings | `str` |

As introduced in [Variables and Basic Data Types](data-types.md), the `encode()` and `decode()` methods convert between strings and bytes.

It is not necessary to memorize every available string method or all optional arguments.

---

## Accessing Python Documentation

Python provides built-in documentation that can be accessed without Internet connectivity.

Start the Python interactive interpreter:

```bash
python3
```

Display the documentation for a specific string method:

```python
help(str.split)
```

This displays information about the method, including its arguments and behavior.

Display the available attributes and methods of the string type:

```python
dir(str)
```

These functions are useful when you forget the name or arguments of a particular method.

---

## Practice Exercises

### Exercise 1: Indexing and Slicing

Determine the output of the following statements:

```python
hostname = "RTR123"

print(hostname[0])
print(hostname[-1])
print(hostname[:3])
print(hostname[3:])
print(hostname[-2:])
```

<details>
<summary>Show Solution</summary>

```text
R
3
RTR
123
23
```

</details>

### Exercise 2: Normalize a Hostname

Given the following variable:

```python
hostname = "  r1  \n"
```

Remove the surrounding whitespace and convert the hostname to uppercase.

Expected output:

```text
R1
```

<details>
<summary>Show Solution</summary>

```python
hostname = hostname.strip().upper()

print(hostname)
```

</details>

### Exercise 3: Normalize a MAC Address

Given the following variable:

```python
mac = "00:AA:BB:CC:DD:EE"
```

Convert the MAC address to lowercase and remove the colons.

Expected output:

```text
00aabbccddee
```

<details>
<summary>Show Solution</summary>

```python
mac = mac.lower().replace(":", "")

print(mac)
```

</details>

### Exercise 4: Extract Interface Information

Given the following string:

```python
line = "GigabitEthernet1    192.168.1.1    up    up"
```

Extract the interface name and IP address.

Expected output:

```text
Interface: GigabitEthernet1
Address: 192.168.1.1
```

<details>
<summary>Show Solution</summary>

```python
fields = line.split()

print(f"Interface: {fields[0]}")
print(f"Address: {fields[1]}")
```

</details>

### Exercise 5: Extract a Description

Given the following string:

```python
command = "description WAN connection to ISP1"
```

Split the command into two elements:

```text
['description', 'WAN connection to ISP1']
```

<details>
<summary>Show Solution</summary>

```python
print(command.split(maxsplit=1))
```

</details>

### Exercise 6: Generate a Configuration

Given the following variables:

```python
vlan_id = 100
vlan_name = "USERS"
```

Generate the following configuration using an f-string:

```text
vlan 100
 name USERS
```

<details>
<summary>Show Solution</summary>

```python
config = f"""vlan {vlan_id}
 name {vlan_name}"""

print(config)
```

Alternatively:

```python
print(f"vlan {vlan_id}\n name {vlan_name}")
```

</details>

### Exercise 7: Join Configuration Commands

Given the following list:

```python
commands = [
    "router ospf 1",
    " router-id 1.1.1.1",
    " passive-interface default"
]
```

Convert the list to a single multiline configuration string.

<details>
<summary>Show Solution</summary>

```python
config = "\n".join(commands)

print(config)
```

Output:

```text
router ospf 1
 router-id 1.1.1.1
 passive-interface default
```

</details>

### Exercise 8: Parse Multiline Output

Given the following simplified CLI output:

```python
output = """Interface          Status
GigabitEthernet1   up
GigabitEthernet2   down
GigabitEthernet3   up
Loopback0          down"""
```

Write a script that displays the names of interfaces whose status is `down`.

Expected output:

```text
GigabitEthernet2
Loopback0
```

<details>
<summary>Show Solution</summary>

```python
for line in output.splitlines()[1:]:
    fields = line.split()

    if fields[1] == "down":
        print(fields[0])
```

The script splits the output into lines, excludes the header, and checks the status of each interface.

</details>

---

## Key Concepts

- Strings are immutable sequences of Unicode characters.
- Triple quotation marks allow strings to span multiple lines.
- Escape sequences represent special characters such as newlines and tabs.
- Raw strings are particularly useful when defining regular expressions.
- String indexing is zero-based, and negative indexes count backward from the end.
- Slicing includes the start index and excludes the stop index.
- String transformation methods do not modify the original string.
- `strip()` removes surrounding whitespace by default.
- `split()` divides a string into a list of strings.
- `splitlines()` divides a string at line boundaries.
- `join()` combines strings using a specified separator.
- `replace()` replaces occurrences of a substring.
- F-strings allow Python expressions to be embedded within strings.
- Method chaining performs multiple operations on successive return values.
- `help()` and `dir()` provide access to built-in Python documentation and object information.

---

## References

- [Python Tutorial: An Informal Introduction to Python](https://docs.python.org/3/tutorial/introduction.html)
- [Python Tutorial: Input and Output](https://docs.python.org/3/tutorial/inputoutput.html)
- [Python Standard Library: String Methods](https://docs.python.org/3/library/stdtypes.html#string-methods)