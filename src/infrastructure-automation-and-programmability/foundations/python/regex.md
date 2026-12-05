# Regular Expressions

A **regular expression (regex)** is a pattern used to match text.

Regular expressions are useful in network automation for extracting information from CLI output, configuration files, and log messages.

Python provides regular expression functionality through the standard-library `re` module.

```python
import re
```

For simple text processing, ordinary string methods such as `split()`, `replace()`, and `startswith()` are often sufficient.

---

## Regular Expression Syntax

Many regex characters are shared with the Cisco IOS XE regular expressions introduced in the BGP section.

However, Python and Cisco IOS XE regular expressions are not identical. For example, the underscore (`_`) is a literal underscore in Python, not a special AS_PATH delimiter.

### Common Characters

| Pattern | Description |
|---|---|
| `.` | Any single character except a newline, by default |
| `^` | Beginning of the string |
| `$` | End of the string, or immediately before a final newline |
| `[]` | Any single character from a set or range |
| `[^...]` | Any single character not in the specified set |
| `()` | Capturing group |
| `\|` | Alternation (OR) |
| `\` | Escape a special character or introduce a special sequence |
| `\d` | Digit |
| `\w` | Alphanumeric character or underscore |
| `\s` | Whitespace character |
| `\S` | Nonwhitespace character |
| `\b` | Word boundary |

### Quantifiers

Quantifiers specify how many times the preceding character, character class, or group may occur.

| Quantifier | Description |
|---|---|
| `*` | Zero or more occurrences |
| `+` | One or more occurrences |
| `?` | Zero or one occurrence |
| `{n}` | Exactly n occurrences |
| `{n,m}` | Between n and m occurrences |

Examples:

| Pattern | Matches |
|---|---|
| `R\d+` | R1, R12, R123 |
| `Loopback\d+` | Loopback0, Loopback100 |
| `[A-Fa-f0-9]+` | One or more hexadecimal digits |
| `\s+` | One or more whitespace characters |
| `\d{1,3}` | Between one and three digits |
| `\bdown\b` | The complete word down |
| `.*` | Zero or more characters, excluding newlines by default |

---

## Raw Strings

Regular expression patterns are typically defined using **raw strings**.

```python
pattern = r"\d+"
```

The `r` prefix prevents Python from interpreting most backslashes as string escape sequences.

The following patterns are equivalent:

```python
pattern = r"\d+"
pattern = "\\d+"
```

Using raw strings is generally preferable when defining regular expressions.

To match a literal special character, escape it with a backslash.

For example, the following pattern matches an IPv4 address-like string:

```python
pattern = r"\d+\.\d+\.\d+\.\d+"
```

Each `\.` matches a literal period rather than an arbitrary character.

---

## re.search()

The `re.search()` function searches for the first match anywhere in a string.

Syntax:

```python
re.search(pattern, string)
```

It returns:

- A match object if a match is found.
- `None` if no match is found.

For example:

```python
import re

output = "Router ID: 1.1.1.1"

match = re.search(r"\d+\.\d+\.\d+\.\d+", output)

if match:
    print(match.group())
```

Output:

```text
1.1.1.1
```

The `group()` method returns the matched text.

Always consider the possibility that no match is found. Calling `group()` on `None` results in an `AttributeError`.

### search(), match(), and fullmatch()

Python provides three functions that return a match object or `None`.

| Function | Matching Requirement |
|---|---|
| `re.search()` | Match anywhere in the string |
| `re.match()` | Match at the beginning of the string |
| `re.fullmatch()` | Match the entire string |

For CCIE EI, prioritize `re.search()`.

---

## Capturing Groups

Parentheses create **capturing groups**, allowing individual portions of a match to be extracted.

```python
import re

output = "Router ID: 1.1.1.1"

match = re.search(r"Router ID: (\S+)", output)

if match:
    print(match.group(0))
    print(match.group(1))
```

Output:

```text
Router ID: 1.1.1.1
1.1.1.1
```

- `group()` or `group(0)` returns the entire match.
- `group(1)` returns the first capturing group.
- `group(2)` returns the second capturing group.
- `groups()` returns all capturing groups as a tuple.

For example:

```python
line = "GigabitEthernet1 is down"

match = re.search(r"(\S+) is (\w+)", line)

if match:
    interface, status = match.groups()

    print(interface)
    print(status)
```

Output:

```text
GigabitEthernet1
down
```

---

## re.findall()

The `re.findall()` function returns a list of all non-overlapping matches.

```python
import re

output = "Neighbors: 192.168.1.1, 192.168.1.2"

addresses = re.findall(r"\d+\.\d+\.\d+\.\d+", output)

print(addresses)
```

Output:

```text
['192.168.1.1', '192.168.1.2']
```

If no matches are found, `findall()` returns an empty list.

### Capturing Groups with findall()

The presence of capturing groups affects the contents of the returned list.

| Capturing Groups | Returned List Contains |
|---|---|
| None | Complete matching strings |
| One | Captured strings |
| Multiple | Tuples of captured strings |

For example:

```python
output = """GigabitEthernet1 is up
GigabitEthernet2 is down
Loopback0 is up"""

matches = re.findall(r"(\S+) is (\w+)", output)

print(matches)
```

Output:

```text
[('GigabitEthernet1', 'up'), ('GigabitEthernet2', 'down'), ('Loopback0', 'up')]
```

The resulting list can be iterated over directly.

```python
for interface, status in matches:
    if status == "down":
        print(interface)
```

Output:

```text
GigabitEthernet2
```

---

## re.sub()

The `re.sub()` function replaces matching text.

Syntax:

```python
re.sub(pattern, replacement, string)
```

For example, replace consecutive whitespace characters with a single space:

```python
import re

line = "GigabitEthernet1    192.168.1.1    up    up"

normalized = re.sub(r"\s+", " ", line)

print(normalized)
```

Output:

```text
GigabitEthernet1 192.168.1.1 up up
```

By default, `re.sub()` replaces all non-overlapping matches.

It returns a new string rather than modifying the original string.

---

## Regular Expression Flags

Flags modify regular expression matching behavior.

| Flag | Description |
|---|---|
| `re.MULTILINE` (`re.M`) | Allow `^` and `$` to match individual line boundaries |
| `re.IGNORECASE` (`re.I`) | Perform case-insensitive matching |
| `re.DOTALL` (`re.S`) | Allow `.` to match newline characters |

The `re.MULTILINE` flag is particularly useful when processing multiline CLI output and configuration files.

For example:

```python
import re

config = """hostname R1
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
interface GigabitEthernet1
 ip address 192.168.1.1 255.255.255.0"""

interfaces = re.findall(r"^interface (\S+)", config, re.M)

print(interfaces)
```

Output:

```text
['Loopback0', 'GigabitEthernet1']
```

Without `re.MULTILINE`, the `^` anchor only matches the beginning of the entire string.

With `re.MULTILINE`, it also matches the beginning of each line.

---

## Practice Exercises

### Exercise 1: Parse Interface Status

Given the following simplified CLI output:

```python
output = """GigabitEthernet1 is up, line protocol is up
GigabitEthernet2 is down, line protocol is down
GigabitEthernet3 is administratively down, line protocol is down
Loopback0 is up, line protocol is up"""
```

Write a script that performs the following tasks:

1. Use `re.findall()` with three capturing groups to extract the interface name, interface status, and line protocol status.
2. Iterate over the results.
3. Display interfaces whose status or line protocol is `down`.
4. Exclude administratively down interfaces.

Expected output:

```text
GigabitEthernet2: down/down
```

<details>
<summary>Show Solution</summary>

```python
import re

pattern = r"^(\S+) is (.+), line protocol is (\w+)$"

interfaces = re.findall(pattern, output, re.M)

for interface, status, protocol in interfaces:
    if status == "administratively down":
        continue

    if status == "down" or protocol == "down":
        print(f"{interface}: {status}/{protocol}")
```

The three capturing groups cause `findall()` to return a list of tuples containing three strings each.

The `(.+)` group allows the interface status to contain multiple words.

</details>

### Exercise 2: Extract Configuration Information

Given the following configuration:

```python
config = """hostname R1
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
!
interface GigabitEthernet1
 ip address 192.168.1.1 255.255.255.0
!
interface GigabitEthernet2
 ip address 192.168.2.1 255.255.255.0
!
router ospf 1
 router-id 1.1.1.1"""
```

Write a script that performs the following tasks:

1. Use `re.search()` to extract the hostname.
2. Use `UNKNOWN` if the hostname is not found.
3. Use `re.findall()` to extract all interface names.
4. Use `re.findall()` to extract all interface IP addresses, excluding subnet masks and the OSPF router ID.
5. Display the results.

Expected output:

```text
Hostname: R1
Interfaces: ['Loopback0', 'GigabitEthernet1', 'GigabitEthernet2']
Addresses: ['1.1.1.1', '192.168.1.1', '192.168.2.1']
```

<details>
<summary>Show Solution</summary>

```python
import re

match = re.search(r"^hostname (\S+)", config, re.M)

if match:
    hostname = match.group(1)
else:
    hostname = "UNKNOWN"

interfaces = re.findall(r"^interface (\S+)", config, re.M)

addresses = re.findall(
    r"^[ \t]+ip address (\d+\.\d+\.\d+\.\d+)",
    config,
    re.M
)

print(f"Hostname: {hostname}")
print(f"Interfaces: {interfaces}")
print(f"Addresses: {addresses}")
```

The `[ \t]+` pattern matches one or more spaces or tabs without matching newline characters.

Capturing groups allow the desired values to be extracted without including the configuration commands themselves.

</details>

---

## Key Concepts

- Python provides regular expression functionality through the `re` module.
- Raw strings are generally preferable when defining regex patterns.
- `re.search()` returns the first match object or `None`.
- `re.findall()` returns a list of all non-overlapping matches.
- Parentheses create capturing groups.
- `group(0)` returns the entire match.
- `group(n)` returns the specified capturing group.
- `groups()` returns all capturing groups as a tuple.
- Capturing groups affect the contents of the list returned by `findall()`.
- `re.sub()` replaces matching text.
- `re.MULTILINE` allows `^` and `$` to match individual line boundaries.
- Matching an IP address format does not necessarily validate the IP address.

---

## References

- [Python Regular Expression Operations (re)](https://docs.python.org/3/library/re.html)
- [Python Regular Expression HOWTO](https://docs.python.org/3/howto/regex.html)