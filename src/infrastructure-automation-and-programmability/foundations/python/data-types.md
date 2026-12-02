# Variables and Basic Data Types

Python programs use variables to reference values that can be accessed and manipulated throughout a script.

Every value in Python has a **data type**, which determines the kinds of operations that can be performed on it.

Understanding variables and data types is essential for processing network information, interpreting API responses, and generating device configurations.

---

## Variables

A **variable** is a name that references a value.

The assignment operator (`=`) is used to assign a value to a variable.

```python
hostname = "R1"
```

In this example:

- `hostname` is the variable name.
- `=` is the assignment operator.
- `"R1"` is the value assigned to the variable.

The variable can subsequently be used to access the value:

```python
hostname = "R1"

print(hostname)
```

Output:

```text
R1
```

Multiple variables can be used to represent information about a network device:

```python
hostname = "R1"
address = "192.168.1.1"
port = 443

print(hostname, address, port)
```

Output:

```text
R1 192.168.1.1 443
```

### Reassigning Variables

A variable can be assigned a different value after its initial assignment.

```python
hostname = "R1"
print(hostname)

hostname = "R2"
print(hostname)
```

Output:

```text
R1
R2
```

The second assignment replaces the variable's reference to the original value.

### Assigning Variables to Other Variables

The value referenced by one variable can be assigned to another variable.

```python
hostname = "R1"
device = hostname

print(device)
```

Output:

```text
R1
```

Reassigning `hostname` does not automatically reassign `device`:

```python
hostname = "R1"
device = hostname

hostname = "R2"

print(hostname)
print(device)
```

Output:

```text
R2
R1
```

Both variables initially referenced the same string object. Reassigning `hostname` causes it to reference a different object.

Assignment does not create an independent copy of an object. This distinction becomes particularly important when working with mutable data structures such as lists and dictionaries.

### Multiple Assignment

Python allows multiple variables to be assigned in a single statement:

```python
hostname, address, port = "R1", "192.168.1.1", 443

print(hostname)
print(address)
print(port)
```

Output:

```text
R1
192.168.1.1
443
```

Values are assigned to the corresponding variables from left to right.

The same value can also be assigned to multiple variables:

```python
hello_interval = hold_interval = 10

print(hello_interval)
print(hold_interval)
```

Output:

```text
10
10
```

---

## Variable Naming Rules

Python variable names must follow certain rules.

- A variable name can contain letters, digits, and underscores (`_`).
- A variable name cannot begin with a digit.
- A variable name cannot contain spaces or characters such as hyphens.
- Variable names are case-sensitive.
- Python keywords cannot be used as variable names.

Examples:

| Variable Name | Valid? |
|---|---|
| `hostname` | Yes |
| `ip_address` | Yes |
| `router1` | Yes |
| `_hostname` | Yes |
| `HOSTNAME` | Yes |
| `1router` | No |
| `ip-address` | No |
| `ip address` | No |
| `for` | No |

Python also supports certain Unicode characters in variable names, but conventional English variable names are used throughout this book.

### Naming Conventions

The standard Python convention is to use lowercase variable names, separating words with underscores.

This naming style is called **snake_case**.

Examples:

```python
hostname = "R1"
management_ip = "192.168.1.1"
interface_status = "up"
ospf_process_id = 100
```

Use descriptive variable names that indicate the purpose of the associated value.

For example:

```python
bgp_asn = 65001
```

This is generally more descriptive than:

```python
x = 65001
```

### Avoiding Built-In Names

Although Python allows variables to have the same names as built-in functions and types, doing so is generally discouraged.

For example:

```python
print = "R1"
```

This assignment hides the built-in `print()` function within the current scope.

Attempting to call it:

```python
print("R2")
```

Results in a `TypeError`.

Avoid using variable names such as:

- `print`
- `str`
- `int`
- `list`
- `dict`
- `type`

### Constants

A **constant** is a value that is intended to remain unchanged throughout a program.

Python does not enforce constant variables through ordinary assignment.

However, uppercase variable names conventionally indicate constants:

```python
HTTPS_PORT = 443
SSH_PORT = 22
API_TIMEOUT = 30
```

These variables can technically be reassigned, but their uppercase names indicate that they are intended to remain unchanged.

---

## Python Data Types

Every Python value has a data type.

The following built-in types are particularly relevant to network automation:

| Type | Description | Example |
|---|---|---|
| `str` | String (text) | `"R1"` |
| `int` | Integer | `65001` |
| `float` | Floating-point number | `25.5` |
| `bool` | Boolean | `True` |
| `NoneType` | Absence of a value | `None` |
| `list` | Ordered, mutable collection | `["R1", "R2"]` |
| `tuple` | Ordered, immutable sequence | `("R1", "R2")` |
| `dict` | Collection of key-value pairs | `{"hostname": "R1"}` |
| `set` | Unordered collection of unique elements | `{"R1", "R2"}` |
| `bytes` | Immutable sequence of bytes | `b"R1"` |

This page focuses primarily on strings, integers, floating-point numbers, Boolean values, and `None`.

Collection types are covered in subsequent pages.

---

## Dynamic Typing

Python is a **dynamically typed** language.

Variable types do not need to be explicitly declared before assigning values.

For example:

```python
hostname = "R1"
port = 443
enabled = True
```

Python determines the type of each value:

- `"R1"` is a string.
- `443` is an integer.
- `True` is a Boolean.

A variable can subsequently be reassigned to a value of a different type.

```python
value = 100
value = "R1"
value = True
```

All three assignments are valid.

Strictly speaking, Python objects have types, and variables are names that reference those objects.

Dynamic typing does not mean that Python automatically converts between incompatible types.

For example:

```python
print("Port: " + 443)
```

This results in a `TypeError` because Python does not automatically convert the integer `443` into a string for concatenation.

Type conversion is covered later in this page.

---

## Strings (str)

A **string** represents textual data.

Strings can be enclosed in single or double quotation marks:

```python
hostname = "R1"
address = '192.168.1.1'
```

Both quotation styles create strings.

Strings are commonly used to represent:

- Hostnames.
- IP addresses.
- Interface names.
- URLs.
- CLI commands.
- Configuration text.
- API authentication tokens.

For example:

```python
hostname = "R1"
interface = "GigabitEthernet1"
address = "192.168.1.1"
command = "show ip interface brief"

print(hostname)
print(interface)
print(address)
print(command)
```

Output:

```text
R1
GigabitEthernet1
192.168.1.1
show ip interface brief
```

A string can also contain numeric characters:

```python
vlan_id = "100"
```

Although the string contains digits, its type is `str`, not `int`.

The quotation marks determine that the value is a string literal.

An empty string contains no characters:

```python
description = ""
```

An empty string is different from `None`.

String operations, methods, indexing, slicing, and formatting are covered in [Strings, String Methods, and Formatting](strings.md).

---

## Integers (int)

An **integer** represents a whole number without a fractional component.

Integers can be positive, negative, or zero.

```python
vlan_id = 100
bgp_asn = 65001
port = 443
offset = -10
counter = 0
```

Integers are commonly used to represent:

- VLAN IDs.
- TCP and UDP port numbers.
- BGP AS numbers.
- OSPF process IDs.
- Interface counters.
- Timers.
- Prefix lengths.

Integers support arithmetic operations:

```python
received_packets = 100
additional_packets = 50

total_packets = received_packets + additional_packets

print(total_packets)
```

Output:

```text
150
```

Arithmetic operators are covered in the next page.

### Numeric Separators

Underscores can be included in numeric literals to improve readability:

```python
bandwidth = 1_000_000_000

print(bandwidth)
```

Output:

```text
1000000000
```

The underscores do not affect the value.

### Binary and Hexadecimal Integers

Python supports multiple representations of integer literals.

| Representation | Prefix | Example |
|---|---|---|
| Decimal | None | `255` |
| Binary | `0b` | `0b11111111` |
| Octal | `0o` | `0o377` |
| Hexadecimal | `0x` | `0xFF` |

For example:

```python
decimal = 255
binary = 0b11111111
octal = 0o377
hexadecimal = 0xFF

print(decimal)
print(binary)
print(octal)
print(hexadecimal)
```

Output:

```text
255
255
255
255
```

All four values are integers with the same numeric value.

Binary and hexadecimal representations can be useful when working with subnet masks, bit fields, protocol values, and other networking-related data.

The built-in `bin()` and `hex()` functions convert integers into their binary and hexadecimal string representations:

```python
print(bin(255))
print(hex(255))
```

Output:

```text
0b11111111
0xff
```

---

## Floating-Point Numbers (float)

A **floating-point number** represents a real number using a finite-precision numeric representation.

Floating-point numbers are commonly used to represent values containing fractional components.

```python
cpu_utilization = 25.5
latency = 12.75
packet_loss = 0.5
```

For example:

```python
latency = 12.5

print(latency)
```

Output:

```text
12.5
```

A number containing a decimal point is normally interpreted as a floating-point literal, even if its fractional component is zero.

```python
integer = 100
floating_point = 100.0
```

The two values have different data types.

Floating-point numbers can also be represented using scientific notation:

```python
value = 1e3

print(value)
```

Output:

```text
1000.0
```

### Floating-Point Precision

Floating-point numbers cannot represent all decimal fractions exactly.

For example:

```python
print(0.1 + 0.2)
```

Output:

```text
0.30000000000000004
```

This behavior is a consequence of binary floating-point representation and is not specific to Python.

It is generally not a major concern for basic network automation, but it can affect calculations and comparisons involving fractional values.

---

## Boolean Values (bool)

A **Boolean** represents one of two logical values:

- `True`
- `False`

Boolean values are commonly used to represent conditions and states.

```python
interface_enabled = True
authentication_required = True
device_reachable = False
```

For example:

```python
interface_enabled = True

print(interface_enabled)
```

Output:

```text
True
```

Boolean literals are case-sensitive.

Correct:

```python
enabled = True
```

Incorrect:

```python
enabled = true
```

Python interprets `true` as an ordinary name rather than a Boolean literal. If the name has not been defined, a `NameError` occurs.

### Comparison Results

Comparison operations produce Boolean values.

```python
status = "up"

print(status == "up")
print(status == "down")
```

Output:

```text
True
False
```

The `==` operator compares two values.

Comparison operators and Boolean logic are covered in the next page.

### Boolean Values vs. Strings

The Boolean value `False` is different from the string `"False"`.

```python
enabled = False
enabled_string = "False"
```

The first value is a Boolean.

The second value is a string containing five characters.

This distinction is particularly important when processing JSON, YAML, and API responses.

---

## None (NoneType)

Python provides the special value `None` to represent the absence of a value.

For example:

```python
interface_description = None
```

This might indicate that no interface description has been provided.

Other examples include:

```python
serial_number = None
management_ip = None
api_token = None
```

The type of `None` is `NoneType`.

`None` is different from the following values:

| Value | Meaning |
|---|---|
| `None` | Absence of a value |
| `0` | Integer zero |
| `False` | Boolean false |
| `""` | Empty string |
| `"None"` | String containing the text `None` |

To determine whether a value is `None`, use the `is` operator:

```python
description = None

print(description is None)
```

Output:

```text
True
```

To determine whether a value is not `None`:

```python
description = "WAN connection"

print(description is not None)
```

Output:

```text
True
```

The value `None` is frequently encountered when processing optional fields, API responses, and function return values.

It corresponds to the `null` value when encoding or decoding JSON.

---

## Identifying Data Types

### type()

The built-in `type()` function identifies the type of an object.

```python
hostname = "R1"
vlan_id = 100
latency = 12.5
enabled = True
description = None

print(type(hostname))
print(type(vlan_id))
print(type(latency))
print(type(enabled))
print(type(description))
```

Output:

```text
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
<class 'NoneType'>
```

The `type()` function is particularly useful when troubleshooting scripts that process data retrieved from external sources.

For example, an API response might provide an interface counter as a string rather than an integer.

```python
counter = "1000"

print(type(counter))
```

Output:

```text
<class 'str'>
```

The value must be converted to an integer before it can be used in certain numeric operations.

### isinstance()

The built-in `isinstance()` function checks whether an object is an instance of a specified type or one of its subclasses.

```python
hostname = "R1"
vlan_id = 100

print(isinstance(hostname, str))
print(isinstance(hostname, int))
print(isinstance(vlan_id, int))
```

Output:

```text
True
False
True
```

Multiple acceptable types can be specified using a tuple:

```python
latency = 12.5

print(isinstance(latency, (int, float)))
```

Output:

```text
True
```

This checks whether `latency` is an integer or a floating-point number.

Note that Boolean values are instances of a subclass of `int`:

```python
print(isinstance(True, int))
```

Output:

```text
True
```

However:

```python
print(type(True) == int)
```

Output:

```text
False
```

The `isinstance()` function is generally preferable when checking whether an object belongs to an acceptable type, including subclasses.

---

## Type Conversion

**Type conversion** is the process of converting a value from one data type to another.

This is particularly important when processing information obtained from:

- CLI output.
- User input.
- Text files.
- JSON, XML, and YAML documents.
- Network controller API responses.

Python provides several built-in types that can be called to perform conversions.

| Operation | Purpose |
|---|---|
| `str()` | Convert to a string |
| `int()` | Convert to an integer |
| `float()` | Convert to a floating-point number |
| `bool()` | Convert to a Boolean |
| `list()` | Convert an iterable to a list |
| `tuple()` | Convert an iterable to a tuple |
| `set()` | Convert an iterable to a set |
| `dict()` | Construct a dictionary from compatible input |

### Converting to a String

The `str()` function can convert numbers and other values to strings.

```python
port = 443

port_string = str(port)

print(port_string)
print(type(port_string))
```

Output:

```text
443
<class 'str'>
```

This can be useful when combining text with numeric values:

```python
vlan_id = 100

command = "vlan " + str(vlan_id)

print(command)
```

Output:

```text
vlan 100
```

Without `str()`, the concatenation would result in a `TypeError`.

Formatted strings provide another convenient way to combine values of different types and are covered in a subsequent page.

### Converting to an Integer

The `int()` function can convert compatible values to integers.

```python
vlan_id = "100"

vlan_id = int(vlan_id)

print(vlan_id)
print(type(vlan_id))
```

Output:

```text
100
<class 'int'>
```

The converted value can now be used in arithmetic operations:

```python
vlan_id = "100"

print(int(vlan_id) + 1)
```

Output:

```text
101
```

#### Converting Floating-Point Numbers

Converting a floating-point number to an integer discards its fractional component.

```python
print(int(12.9))
print(int(-12.9))
```

Output:

```text
12
-12
```

The conversion truncates toward zero rather than rounding to the nearest integer.

#### Converting Strings with Different Numeric Bases

The `int()` function can interpret strings representing numbers in different bases.

```python
print(int("11111111", 2))
print(int("377", 8))
print(int("FF", 16))
```

Output:

```text
255
255
255
```

The second argument specifies the numeric base.

#### Invalid Integer Conversions

Not all strings can be converted to integers.

```python
int("R1")
```

This results in a `ValueError`.

The following also results in a `ValueError`:

```python
int("12.5")
```

The string represents a floating-point number rather than an integer.

If truncation is intended, it can first be converted to a floating-point number:

```python
print(int(float("12.5")))
```

Output:

```text
12
```

### Converting to a Floating-Point Number

The `float()` function converts compatible values to floating-point numbers.

```python
latency = "12.5"

latency = float(latency)

print(latency)
print(type(latency))
```

Output:

```text
12.5
<class 'float'>
```

Integers can also be converted:

```python
print(float(100))
```

Output:

```text
100.0
```

### Implicit Numeric Conversion

When arithmetic operations involve both integers and floating-point numbers, Python generally converts the integer to a floating-point value as part of the operation.

```python
result = 10 + 2.5

print(result)
print(type(result))
```

Output:

```text
12.5
<class 'float'>
```

However, Python does not automatically convert numeric strings into numbers for arithmetic operations.

```python
result = "10" + 2.5
```

This results in a `TypeError`.

An explicit conversion is required:

```python
result = int("10") + 2.5

print(result)
```

Output:

```text
12.5
```

### Conversion Does Not Modify the Original Value

Type conversion returns a converted value.

It does not automatically reassign the original variable.

```python
port = "443"

int(port)

print(type(port))
```

Output:

```text
<class 'str'>
```

To retain the converted value, assign the result to a variable:

```python
port = int(port)

print(type(port))
```

Output:

```text
<class 'int'>
```

---

## Truthy and Falsy Values

Python can evaluate objects of various types in a Boolean context.

A value that evaluates to `True` is commonly called **truthy**.

A value that evaluates to `False` is commonly called **falsy**.

The `bool()` function explicitly converts a value to its Boolean representation.

### Falsy Values

The following common Python values are falsy:

| Value | Description |
|---|---|
| `False` | Boolean false |
| `None` | Absence of a value |
| `0` | Integer zero |
| `0.0` | Floating-point zero |
| `""` | Empty string |
| `b""` | Empty bytes object |
| `[]` | Empty list |
| `()` | Empty tuple |
| `{}` | Empty dictionary |
| `set()` | Empty set |

For example:

```python
print(bool(0))
print(bool(""))
print(bool(None))
print(bool([]))
```

Output:

```text
False
False
False
False
```

### Truthy Values

Nonzero numbers, nonempty strings, and nonempty built-in collections are truthy.

```python
print(bool(100))
print(bool(-1))
print(bool("R1"))
print(bool(["R1", "R2"]))
```

Output:

```text
True
True
True
True
```

### Boolean Conversion of Strings

A common mistake is assuming that `bool()` interprets the textual meaning of a string.

Consider the following examples:

```python
print(bool("True"))
print(bool("False"))
print(bool("0"))
print(bool("down"))
print(bool(""))
```

Output:

```text
True
True
True
True
False
```

All nonempty strings are truthy, regardless of their contents.

Therefore, the following does not correctly convert the textual value `"False"` into the Boolean value `False`:

```python
enabled = "False"

enabled = bool(enabled)

print(enabled)
```

Output:

```text
True
```

Instead, compare the string to the expected value:

```python
enabled = "False"

enabled = enabled.lower() == "true"

print(enabled)
```

Output:

```text
False
```

This assumes that the input is a valid textual Boolean value (`"true"` or `"false"`). Unexpected input should be validated when necessary.

The `lower()` string method is covered in a subsequent page.

### Truthiness in Conditional Statements

Python automatically evaluates values in a Boolean context when using conditional statements.

For example:

```python
description = ""

if description:
    print("Description configured")
else:
    print("No description configured")
```

Output:

```text
No description configured
```

The empty string is falsy, so the `else` block executes.

Truthiness is particularly useful when checking whether an API response contains data or whether a collection contains any elements.

However, be careful when zero is a valid value.

For example:

```python
packet_loss = 0

if packet_loss:
    print("Packet loss information available")
```

The message is not displayed because zero is falsy.

If the intention is to determine whether a value is available, checking for `None` is more appropriate:

```python
packet_loss = 0

if packet_loss is not None:
    print("Packet loss information available")
```

Output:

```text
Packet loss information available
```

Conditional statements are covered in detail later in this section.

---

## Bytes vs. Strings

Python distinguishes between textual data and binary data.

| Type | Description |
|---|---|
| `str` | Unicode text |
| `bytes` | Sequence of bytes |

For example:

```python
text = "R1"
binary_data = b"R1"

print(type(text))
print(type(binary_data))
```

Output:

```text
<class 'str'>
<class 'bytes'>
```

The `b` prefix creates a bytes literal.

Bytes objects are commonly encountered when working with network communication, HTTP responses, and binary files.

### Encoding Strings

The `encode()` method converts a string to bytes using a specified character encoding.

```python
text = "R1"

binary_data = text.encode("utf-8")

print(binary_data)
```

Output:

```text
b'R1'
```

### Decoding Bytes

The `decode()` method converts bytes to a string using a specified character encoding.

```python
binary_data = b"R1"

text = binary_data.decode("utf-8")

print(text)
```

Output:

```text
R1
```

UTF-8 is a widely used character encoding.

For basic network automation, it is sufficient to understand that:

- Encoding converts text to bytes.
- Decoding converts bytes to text.
- Strings and bytes are different data types.

Many high-level Python libraries handle these conversions automatically.

---

## Mutable and Immutable Types

Python data types can be classified as **mutable** or **immutable**.

- **Mutable:** An object's contents can be modified after creation.
- **Immutable:** An object's value cannot be modified after creation.

| Type | Mutable or Immutable |
|---|---|
| `str` | Immutable |
| `int` | Immutable |
| `float` | Immutable |
| `bool` | Immutable |
| `NoneType` | Immutable |
| `bytes` | Immutable |
| `list` | Mutable |
| `tuple` | Immutable |
| `dict` | Mutable |
| `set` | Mutable |

Reassigning a variable that references an immutable object does not modify the original object.

For example:

```python
hostname = "R1"
hostname = "R2"
```

The variable now references a different string object.

The original string `"R1"` was not modified.

Mutable objects, such as lists and dictionaries, can be modified without reassigning the variable.

For example:

```python
devices = ["R1", "R2"]

devices.append("R3")

print(devices)
```

Output:

```text
['R1', 'R2', 'R3']
```

The existing list object was modified.

The distinction between mutable and immutable objects becomes particularly important when multiple variables reference the same object.

This behavior is covered in more detail in the subsequent data structure pages.

---

## Example: Processing Network Device Information

Consider the following script:

```python
hostname = "R1"
vlan_id = "100"
cpu_utilization = "25.5"
interface_enabled = True
description = None

vlan_id = int(vlan_id)
cpu_utilization = float(cpu_utilization)

print("Hostname:", hostname)
print("VLAN ID:", vlan_id)
print("CPU utilization:", cpu_utilization)
print("Interface enabled:", interface_enabled)
print("Description:", description)
```

Output:

```text
Hostname: R1
VLAN ID: 100
CPU utilization: 25.5
Interface enabled: True
Description: None
```

The original VLAN ID and CPU utilization values are strings.

After conversion, they can be used in numeric operations and comparisons:

```python
print(vlan_id + 1)
print(cpu_utilization > 80)
```

Output:

```text
101
False
```

Similar type conversions are frequently required when processing information retrieved from network devices and controllers.

---

## Practice Exercises

### Exercise 1: Identify Data Types

Identify the data type of each value:

```python
hostname = "R1"
vlan = 100
latency = 5.0
enabled = False
description = None
port = "443"
```

<details>
<summary>Show Solution</summary>

| Variable | Data Type |
|---|---|
| `hostname` | `str` |
| `vlan` | `int` |
| `latency` | `float` |
| `enabled` | `bool` |
| `description` | `NoneType` |
| `port` | `str` |

Verify using `type()`:

```python
print(type(hostname))
print(type(vlan))
print(type(latency))
print(type(enabled))
print(type(description))
print(type(port))
```

</details>

### Exercise 2: Variable Assignment

Determine the output of the following script:

```python
router = "R1"
device = router

router = "R2"

print(router)
print(device)
```

<details>
<summary>Show Solution</summary>

```text
R2
R1
```

Reassigning `router` does not reassign `device`.

</details>

### Exercise 3: Type Conversion

Correct the following script so that it displays `101`:

```python
vlan_id = "100"

print(vlan_id + 1)
```

<details>
<summary>Show Solution</summary>

```python
vlan_id = "100"

print(int(vlan_id) + 1)
```

Output:

```text
101
```

Alternatively, convert and reassign the variable before performing the operation:

```python
vlan_id = int(vlan_id)

print(vlan_id + 1)
```

</details>

### Exercise 4: Configuration Generation

Use the following variables to generate an IOS XE VLAN configuration:

```python
vlan_id = 100
vlan_name = "USERS"
```

Expected output:

```text
vlan 100
 name USERS
```

Use string concatenation and type conversion.

<details>
<summary>Show Solution</summary>

```python
vlan_id = 100
vlan_name = "USERS"

print("vlan " + str(vlan_id))
print(" name " + vlan_name)
```

Output:

```text
vlan 100
 name USERS
```

</details>

### Exercise 5: Boolean Conversion

Determine the output of the following statements:

```python
print(bool(0))
print(bool(-1))
print(bool("False"))
print(bool(""))
print(bool(None))
print(bool("0"))
print(bool([]))
print(bool([0]))
```

<details>
<summary>Show Solution</summary>

```text
False
True
True
False
False
True
False
True
```

All nonempty strings and nonempty lists are truthy, regardless of their contents.

</details>

### Exercise 6: Numeric Conversion

Determine the output of the following statements:

```python
print(int(12.9))
print(int(-12.9))
print(float("12.5"))
print(int("FF", 16))
print(str(True))
```

<details>
<summary>Show Solution</summary>

```text
12
-12
12.5
255
True
```

Note that the final value is a string, not a Boolean, even though its displayed representation is the same.

</details>

### Exercise 7: Missing Values

Given the following variables:

```python
description = None
packet_loss = 0
```

Write expressions that determine:

1. Whether `description` is `None`.
2. Whether `packet_loss` is not `None`.

<details>
<summary>Show Solution</summary>

```python
print(description is None)
print(packet_loss is not None)
```

Output:

```text
True
True
```

The value `0` is a valid integer and is not equivalent to `None`.

</details>

---

## Key Concepts

- A variable is a name that references an object.
- The `=` operator assigns a value to a variable.
- Python is dynamically typed.
- Python variable names are case-sensitive.
- Snake case is the standard variable naming convention.
- Uppercase names conventionally indicate constants.
- Strings (`str`) represent textual data.
- Integers (`int`) represent whole numbers.
- Floating-point numbers (`float`) represent numbers using finite precision.
- Boolean values (`bool`) are either `True` or `False`.
- `None` represents the absence of a value.
- The `type()` function identifies an object's type.
- The `isinstance()` function checks whether an object is an instance of a specified type or one of its subclasses.
- The `str()`, `int()`, `float()`, and `bool()` functions perform type conversions.
- Converting a floating-point number to an integer truncates toward zero.
- Type conversion does not automatically reassign the original variable.
- Zero, `None`, empty strings, and empty built-in collections are falsy.
- Nonempty strings are truthy, including `"False"` and `"0"`.
- The `is None` and `is not None` expressions explicitly check for the absence of a value.
- Encoding converts strings to bytes, and decoding converts bytes to strings.
- Immutable objects cannot be modified after creation.
- Mutable objects can be modified after creation.

---

## References

- [Python Tutorial: An Informal Introduction to Python](https://docs.python.org/3/tutorial/introduction.html)
- [Python Standard Library: Built-in Types](https://docs.python.org/3/library/stdtypes.html)
- [Python Standard Library: Built-in Functions](https://docs.python.org/3/library/functions.html)
- [PEP 8: Style Guide for Python Code](https://peps.python.org/pep-0008/)