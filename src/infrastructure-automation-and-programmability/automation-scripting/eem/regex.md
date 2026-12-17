# EEM Regular Expressions and String Manipulation

EEM applets can use regular expressions to match and extract information from strings, including CLI command output and syslog messages.

This allows applets to make decisions and dynamically construct CLI commands based on the current state of the device.

---

## Regular Expression Syntax

The following regular expression elements are particularly useful in EEM applets:

| Syntax | Meaning |
|---|---|
| `^` | Beginning of a string |
| `$` | End of a string |
| `.` | Any single character |
| `*` | Zero or more occurrences |
| `+` | One or more occurrences |
| `?` | Zero or one occurrence |
| `[0-9]` | Any digit |
| `[A-Za-z]` | Any uppercase or lowercase letter |
| `[[:space:]]` | Any whitespace character |
| `[^[:space:]]` | Any non-whitespace character |
| `()` | Capturing group |
| `\|` | Alternation (OR) |

For example:

| Pattern | Matches |
|---|---|
| `[0-9]+` | One or more digits |
| `[[:space:]]+` | One or more whitespace characters |
| `[[:space:]]*` | Zero or more whitespace characters |
| `[^[:space:]]+` | A sequence of non-whitespace characters |
| `[0-9.]+` | A sequence of digits and periods |
| `up\|down` | Either `up` or `down` |

The `[0-9.]+` pattern is useful for extracting IPv4 addresses from CLI output, although it does not validate whether the address is valid.

---

## Matching CLI Commands

As discussed in [EEM Syslog and CLI Event Detectors](syslog-cli-events.md), the IOS XE CLI parser can append trailing whitespace to a parsed CLI command.

Therefore, the following pattern might fail to match:

```text
event cli pattern "^show ip interface brief$" sync yes
```

A more flexible pattern accommodates trailing whitespace:

```text
event cli pattern "^show ip interface brief[[:space:]]*$" sync yes
```

The `[[:space:]]*` expression matches zero or more whitespace characters, including spaces and tabs.

Unlike `.*`, it does not allow arbitrary additional command arguments before the end of the string.

---

## The action regexp Command

The `action regexp` command performs regular expression matching during applet execution.

```text
R1(config-applet)# action <label> regexp "<pattern>" "<input>" [match [submatch1 [submatch2 ...]]]
```

The parameters specify:

- `pattern`: The regular expression.
- `input`: The string against which the pattern is evaluated.
- `match`: A variable that stores the entire matched substring.
- `submatch1`, `submatch2`, etc.: Variables that store individual capturing groups.

EEM stores the success or failure of the match in the built-in variable `$_regexp_result`.

| Value | Meaning |
|---|---|
| `0` | No match |
| `1` | Match found |

For example:

```text
event manager applet REGEX-TEST
 event none
 action 0010 set message "Interface Ethernet0/0 is down"
 action 0020 regexp "down" "$message"
 action 0030 puts "$_regexp_result"
```

Output:

```text
R1# event manager run REGEX-TEST
1
```

The match and submatch variables are optional if the applet only needs to determine whether the pattern matches.

---

## Capturing Groups

Parentheses define capturing groups that allow specific portions of a matched string to be extracted.

For example:

```text
event manager applet REGEX-TEST
 event none
 action 0010 set message "Interface Ethernet0/0 is down"
 action 0020 regexp "Interface ([^[:space:]]+) is (up|down)" "$message" match interface status
 action 0030 puts "Match: $match"
 action 0040 puts "Interface: $interface"
 action 0050 puts "Status: $status"
```

Output:

```text
R1# event manager run REGEX-TEST
Match: Interface Ethernet0/0 is down
Interface: Ethernet0/0
Status: down
```

The variables contain the following values:

| Variable | Value |
|---|---|
| `$match` | `Interface Ethernet0/0 is down` |
| `$interface` | `Ethernet0/0` |
| `$status` | `down` |

Capturing groups are assigned to submatch variables in order, from left to right.

The variable storing the entire match must be specified before the submatch variables, even if the entire match is not needed.

---

## Extracting Information from CLI Output

Consider the following CLI output:

```text
R1# show ip interface brief | include Loopback200
Loopback200            200.200.200.200 YES manual up                    up
```

The following applet extracts the IPv4 address of Loopback200:

```text
event manager applet EXTRACT-IP
 event none
 action 0010 cli command "enable"
 action 0020 cli command "terminal length 0"
 action 0030 cli command "show ip interface brief | include Loopback200"
 action 0040 regexp "Loopback200[[:space:]]+([0-9.]+)" "$_cli_result" match ip_address
 action 0050 if $_regexp_result eq 1
 action 0060  puts "IPv4 address: $ip_address"
 action 0070 else
 action 0080  puts "IPv4 address not found"
 action 0090 end
```

Expected output:

```text
R1# event manager run EXTRACT-IP
IPv4 address: 200.200.200.200
```

The regular expression consists of three components:

- `Loopback200`: Matches the interface name.
- `[[:space:]]+`: Matches the whitespace following the interface name.
- `([0-9.]+)`: Captures the IPv4 address.

Always check `$_regexp_result` before relying on captured values. If the pattern does not match, the expected submatch variables might not be defined.

Conditional statements are covered in [EEM Conditional Logic, Loops, and Arithmetic](control-structures.md).

---

## String Manipulation

The `action string` command supports various string operations.

The result of these operations is stored in the built-in variable `$_string_result`.

Some useful operations include:

| Operation | Purpose |
|---|---|
| `string trim` | Remove leading and trailing whitespace |
| `string length` | Determine the length of a string |
| `string equal` | Determine whether two strings are equal |
| `string tolower` | Convert a string to lowercase |
| `string toupper` | Convert a string to uppercase |

### Removing Whitespace

```text
event manager applet TRIM-TEST
 event none
 action 0010 set message "  Hello  "
 action 0020 string trim "$message"
 action 0030 puts "<$_string_result>"
```

Output:

```text
R1# event manager run TRIM-TEST
<Hello>
```

The original variable is not modified.

To update the original variable, assign the result back to it:

```text
action 0040 set message "$_string_result"
```

### Determining String Length

```text
action 0010 set message "Hello"
action 0020 string length "$message"
action 0030 puts "$_string_result"
```

Output:

```text
5
```

Use CLI context-sensitive help to discover additional string operations:

```text
R1(config-applet)# action 0010 string ?
```

For CCIE EI, proficiency in regular expression matching and capturing groups is a higher priority than memorizing every available string operation.

---

## Practice Exercises

### Exercise 1: Extracting Information from Syslog Messages

Configure an EEM applet named `LINK-MONITOR` that meets the following requirements:

1. It is triggered by `%LINK-3-UPDOWN` syslog messages.
2. It extracts the interface name from `$_syslog_msg` using a regular expression.
3. It extracts the new interface state using another capturing group in the same regular expression.
4. It generates a syslog message in the following format:

```text
Interface Ethernet0/0 changed to down
```

Use actual syslog messages generated by your device to develop the regular expression.

Verify that the applet correctly handles different interfaces and states.

### Exercise 2: Extracting CLI Output

Configure an EEM applet named `INTERFACE-IP` that meets the following requirements:

1. It is triggered manually.
2. It executes `show ip interface brief` and filters the output for a selected interface.
3. It extracts the interface name and IPv4 address using capturing groups.
4. It displays both values if a match is found.
5. It displays an appropriate message if no match is found.

Test the applet with an interface that has an IPv4 address and one that does not.

---

## References

- [Cisco EEM Command Reference: action regexp](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-a1.html)
- [Cisco EEM Command Reference: action string](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/command/eem-cr-book/eem-cr-a2.html)
- [Cisco: Understand Best Practices and Useful Scripts for EEM](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-xe-16/216091-best-practices-and-useful-scripts-for-ee.html)