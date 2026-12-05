# JSON Syntax and Data Types

JSON represents structured data using a relatively small set of data types and strict syntax rules.

Understanding these rules is important when reading API responses, constructing API request bodies, and troubleshooting network automation scripts.

---

## JSON Data Types

JSON supports six data types.

| Data Type | Description | Example |
|---|---|---|
| Object | Collection of key-value pairs | `{"hostname": "R1"}` |
| Array | Ordered collection of values | `["R1", "R2", "R3"]` |
| String | Sequence of characters | `"GigabitEthernet1"` |
| Number | Numeric value | `1500`, `3.14` |
| Boolean | True or false value | `true`, `false` |
| Null | Absence of a value | `null` |

Objects and arrays can contain values of any JSON data type, including other objects and arrays.

---

## Objects

A JSON **object** is an unordered collection of key-value pairs.

Objects are enclosed in curly braces (`{}`).

Each key-value pair consists of:

- A key enclosed in double quotes.
- A colon (`:`) separating the key from its value.
- A value of any valid JSON data type.

Multiple key-value pairs are separated by commas.

For example:

```json
{
  "hostname": "R1",
  "address": "192.168.1.1",
  "port": 22,
  "reachable": true
}
```

The object contains four key-value pairs.

| Key | Value | Value Type |
|---|---|---|
| `hostname` | `"R1"` | String |
| `address` | `"192.168.1.1"` | String |
| `port` | `22` | Number |
| `reachable` | `true` | Boolean |

Unlike Python dictionaries, JSON object keys must always be strings enclosed in double quotes.

Keys within an object should be unique. Duplicate keys can result in inconsistent behavior between JSON parsers.

For example, avoid the following:

```json
{
  "hostname": "R1",
  "hostname": "R2"
}
```

Some parsers retain only the last value associated with a duplicate key.

### Empty Objects

An object does not need to contain any key-value pairs.

An empty object is represented as:

```json
{}
```

---

## Arrays

A JSON **array** is an ordered collection of values.

Arrays are enclosed in square brackets (`[]`).

Individual values are separated by commas.

For example:

```json
[
  "R1",
  "R2",
  "R3"
]
```

Unlike objects, arrays do not associate keys with individual values.

Array elements are identified by their positions within the array.

Arrays can contain values of different data types:

```json
[
  "R1",
  1500,
  true,
  null
]
```

However, arrays commonly contain related values of the same type.

For example, the following array contains interface names:

```json
[
  "GigabitEthernet1",
  "GigabitEthernet2",
  "Loopback0"
]
```

### Empty Arrays

An empty array is represented as:

```json
[]
```

Empty arrays are commonly encountered in API responses when no matching resources exist.

For example:

```json
{
  "alarms": []
}
```

---

## Strings

A JSON **string** is a sequence of characters enclosed in double quotes.

For example:

```json
{
  "hostname": "R1",
  "description": "WAN Interface",
  "address": "192.168.1.1"
}
```

JSON strings must use double quotes.

Unlike Python, JSON does not support single quotes as string delimiters.

Valid JSON:

```json
{
  "hostname": "R1"
}
```

Invalid JSON:

```text
{
  'hostname': 'R1'
}
```

Numeric-looking values can also be represented as strings.

For example:

```json
{
  "vlan_id": "100",
  "mtu": 1500
}
```

In this example:

- `"100"` is a string.
- `1500` is a number.

The required data type depends on the API or data model.

### Escape Sequences

Certain characters within strings must be represented using **escape sequences**.

Common JSON escape sequences include:

| Escape Sequence | Description |
|---|---|
| `\"` | Double quote |
| `\\` | Backslash |
| `\n` | Newline |
| `\r` | Carriage return |
| `\t` | Tab |
| `\uXXXX` | Unicode character specified using four hexadecimal digits |

For example:

```json
{
  "description": "Connected to \"R2\""
}
```

The actual string value is:

```text
Connected to "R2"
```

Newline escape sequences are particularly relevant when JSON contains network device configurations or CLI output.

For example:

```json
{
  "configuration": "interface Loopback0\n ip address 1.1.1.1 255.255.255.255"
}
```

The decoded string contains two lines:

```text
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
```

Literal, unescaped newline characters are not permitted within JSON strings.

---

## Numbers

JSON supports numeric values without quotation marks.

For example:

```json
{
  "mtu": 1500,
  "bandwidth": 1000000,
  "temperature": 35.5,
  "offset": -10
}
```

JSON supports:

- Integers.
- Negative numbers.
- Fractional numbers.
- Exponential notation.

For example:

```json
{
  "value1": 100,
  "value2": -100,
  "value3": 3.14,
  "value4": 1e6
}
```

JSON defines a single number type rather than separate integer and floating-point types.

Programming languages can map JSON numbers to different native numeric types when decoding them.

For example, Python typically decodes integer-form numbers into `int` objects and numbers containing fractions or exponents into `float` objects.

### Numbers vs. Strings

The following values are not equivalent:

```json
{
  "value1": 1500,
  "value2": "1500"
}
```

- `value1` is a number.
- `value2` is a string.

When constructing JSON request bodies, use the data type required by the API.

### Invalid Numbers

JSON numbers cannot contain:

- Unnecessary leading zeros.
- A leading plus sign.
- Hexadecimal notation.
- Special values such as `NaN` or `Infinity`.

For example:

| Valid | Invalid |
|---|---|
| `10` | `010` |
| `100` | `+100` |
| `0.5` | `.5` |
| `1.0` | `1.` |
| `255` | `0xff` |

---

## Booleans

A JSON **Boolean** represents one of two logical values:

- `true`
- `false`

For example:

```json
{
  "enabled": true,
  "reachable": false
}
```

Boolean values are commonly used to represent administrative states, feature states, and other binary conditions.

JSON Boolean values must be lowercase and must not be enclosed in quotation marks.

| Value | Description |
|---|---|
| `true` | Boolean |
| `false` | Boolean |
| `"true"` | String |
| `"false"` | String |
| `True` | Invalid JSON |
| `False` | Invalid JSON |

Unlike Python, which uses `True` and `False`, JSON uses `true` and `false`.

---

## Null

The JSON value **`null`** represents the absence of a value.

For example:

```json
{
  "hostname": "R1",
  "serial_number": null
}
```

Depending on the application, `null` might indicate that information is unavailable, unknown, or not applicable.

The meaning of a null value depends on the API or data model.

JSON uses `null`, whereas Python uses `None`.

### Null vs. Empty Values

The following values are distinct:

```json
{
  "value1": null,
  "value2": "",
  "value3": [],
  "value4": {},
  "value5": 0,
  "value6": false
}
```

| Value | Meaning |
|---|---|
| `null` | Absence of a value |
| `""` | Empty string |
| `[]` | Empty array |
| `{}` | Empty object |
| `0` | Numeric zero |
| `false` | Boolean false |

A key with a null value is also different from a key that is entirely absent.

For example:

```json
{
  "hostname": "R1",
  "description": null
}
```

The `description` key exists but has a null value.

In the following object, the `description` key does not exist:

```json
{
  "hostname": "R1"
}
```

This distinction can be important when constructing API requests and processing API responses.

---

## Nested JSON Structures

Objects and arrays can contain other objects and arrays.

Nested structures are particularly common in network automation because devices, interfaces, routing protocols, and other resources have hierarchical relationships.

### Objects Containing Objects

```json
{
  "hostname": "R1",
  "management": {
    "address": "192.168.1.1",
    "port": 22
  }
}
```

The value associated with the `management` key is another object.

```text
Object
 |
 +-- hostname: R1
 |
 +-- management (object)
      |
      +-- address: 192.168.1.1
      +-- port: 22
```

### Objects Containing Arrays

```json
{
  "hostname": "R1",
  "interfaces": [
    "GigabitEthernet1",
    "GigabitEthernet2",
    "Loopback0"
  ]
}
```

The value associated with the `interfaces` key is an array.

```text
Object
 |
 +-- hostname: R1
 |
 +-- interfaces (array)
      |
      +-- GigabitEthernet1
      +-- GigabitEthernet2
      +-- Loopback0
```

### Arrays Containing Objects

Arrays of objects are particularly common in API responses.

For example:

```json
[
  {
    "hostname": "R1",
    "address": "192.168.1.1"
  },
  {
    "hostname": "R2",
    "address": "192.168.1.2"
  }
]
```

Each element in the array is an object representing a network device.

### Complex Nested Structures

Consider the following simplified network controller API response:

```json
{
  "data": [
    {
      "hostname": "R1",
      "system-ip": "1.1.1.1",
      "interfaces": [
        {
          "name": "GigabitEthernet1",
          "status": "up"
        },
        {
          "name": "GigabitEthernet2",
          "status": "down"
        }
      ]
    },
    {
      "hostname": "R2",
      "system-ip": "2.2.2.2",
      "interfaces": [
        {
          "name": "GigabitEthernet1",
          "status": "up"
        }
      ]
    }
  ]
}
```

The structure can be visualized as follows:

```text
Object
 |
 +-- data (array)
      |
      +-- [0] (object)
      |    |
      |    +-- hostname: R1
      |    +-- system-ip: 1.1.1.1
      |    +-- interfaces (array)
      |         |
      |         +-- [0] (object)
      |         |    +-- name: GigabitEthernet1
      |         |    +-- status: up
      |         |
      |         +-- [1] (object)
      |              +-- name: GigabitEthernet2
      |              +-- status: down
      |
      +-- [1] (object)
           |
           +-- hostname: R2
           +-- system-ip: 2.2.2.2
           +-- interfaces (array)
                |
                +-- [0] (object)
                     +-- name: GigabitEthernet1
                     +-- status: up
```

These structures correspond closely to the nested dictionaries and lists introduced in [Nested Data Structures](../../foundations/python/nested-data.md).

---

## Top-Level JSON Values

A JSON document contains a single top-level JSON value.

The top-level value can be any valid JSON data type.

For example, each of the following is a valid JSON document:

```json
{
  "hostname": "R1"
}
```

```json
["R1", "R2", "R3"]
```

```json
"R1"
```

```json
1500
```

```json
true
```

```json
null
```

In network automation, the top-level value is typically an object or array.

Multiple independent top-level values are not permitted in a single standard JSON document.

For example, the following is invalid:

```text
{"hostname": "R1"}
{"hostname": "R2"}
```

The objects can instead be placed within an array:

```json
[
  {"hostname": "R1"},
  {"hostname": "R2"}
]
```

---

## Whitespace and Formatting

JSON permits insignificant whitespace around structural characters.

Spaces, tabs, carriage returns, and newline characters can be used to improve readability.

For example, the following representations are equivalent:

```json
{"hostname":"R1","interfaces":["GigabitEthernet1","Loopback0"]}
```

```json
{
  "hostname": "R1",
  "interfaces": [
    "GigabitEthernet1",
    "Loopback0"
  ]
}
```

Unlike Python and YAML, indentation does not determine the structure of JSON data.

Instead, the structure is determined by curly braces, square brackets, colons, and commas.

However, whitespace within strings is significant.

For example:

```json
{
  "value1": "R1",
  "value2": "R1 "
}
```

The two strings are different because the second contains a trailing space.

---

## JSON Syntax Rules

The following syntax rules are particularly important when manually constructing or modifying JSON data.

### Double Quotes

Object keys and string values must be enclosed in double quotes.

Invalid:

```text
{
  hostname: 'R1'
}
```

Valid:

```json
{
  "hostname": "R1"
}
```

### Colons

A colon separates each object key from its associated value.

Invalid:

```text
{
  "hostname" = "R1"
}
```

Valid:

```json
{
  "hostname": "R1"
}
```

### Commas

Object members and array elements must be separated by commas.

Invalid:

```text
{
  "hostname": "R1"
  "address": "192.168.1.1"
}
```

Valid:

```json
{
  "hostname": "R1",
  "address": "192.168.1.1"
}
```

### No Trailing Commas

Unlike Python, JSON does not permit a trailing comma after the final member of an object or the final element of an array.

Invalid:

```text
{
  "hostname": "R1",
  "address": "192.168.1.1",
}
```

Valid:

```json
{
  "hostname": "R1",
  "address": "192.168.1.1"
}
```

The same rule applies to arrays.

Invalid:

```text
["R1", "R2", "R3",]
```

Valid:

```json
["R1", "R2", "R3"]
```

### Lowercase Literal Values

JSON uses lowercase Boolean and null values.

Invalid:

```text
{
  "enabled": True,
  "description": None
}
```

Valid:

```json
{
  "enabled": true,
  "description": null
}
```

### No Comments

Standard JSON does not support comments.

Invalid:

```text
{
  "hostname": "R1",
  // Management address
  "address": "192.168.1.1"
}
```

Python-style comments and multiline comments are also unsupported.

Comments can exist within string values because they are treated as ordinary text rather than JSON syntax.

---

## JSON and Python Data Type Mapping

When JSON is decoded using Python's standard `json` module, JSON values are converted into corresponding Python objects.

| JSON Type | Python Type |
|---|---|
| Object | `dict` |
| Array | `list` |
| String | `str` |
| Number (integer form) | `int` |
| Number (fractional or exponential form) | `float` |
| `true` | `True` (`bool`) |
| `false` | `False` (`bool`) |
| `null` | `None` (`NoneType`) |

For example, consider the following JSON document:

```json
{
  "hostname": "R1",
  "mtu": 1500,
  "enabled": true,
  "description": null,
  "interfaces": [
    "GigabitEthernet1",
    "Loopback0"
  ]
}
```

The corresponding Python dictionary can be represented as:

```python
{
    "hostname": "R1",
    "mtu": 1500,
    "enabled": True,
    "description": None,
    "interfaces": [
        "GigabitEthernet1",
        "Loopback0"
    ]
}
```

Although the representations are similar, JSON text and Python objects are not the same.

The process of converting between them is covered in [JSON Encoding and Decoding with Python](python-json.md).

---

## Practice Exercises

### Exercise 1

Create a valid JSON document representing the following network device:

| Field | Value | Data Type |
|---|---|---|
| `hostname` | R1 | String |
| `address` | 192.168.1.1 | String |
| `port` | 22 | Number |
| `reachable` | True | Boolean |
| `description` | No value | Null |

<details>
<summary>Solution</summary>

```json
{
  "hostname": "R1",
  "address": "192.168.1.1",
  "port": 22,
  "reachable": true,
  "description": null
}
```

</details>

### Exercise 2

Correct all syntax errors in the following JSON document:

```text
{
  'hostname': 'R1',
  "address": "192.168.1.1"
  "enabled": True,
  "description": None,
  "interfaces": [
    "GigabitEthernet1",
    "Loopback0",
  ],
}
```

<details>
<summary>Solution</summary>

```json
{
  "hostname": "R1",
  "address": "192.168.1.1",
  "enabled": true,
  "description": null,
  "interfaces": [
    "GigabitEthernet1",
    "Loopback0"
  ]
}
```

</details>

### Exercise 3

Create a JSON document containing an object with a `devices` key.

The value associated with `devices` must be an array containing two device objects.

Use the following information:

| Hostname | Address | Reachable | Interfaces |
|---|---|---|---|
| R1 | 192.168.1.1 | True | GigabitEthernet1, Loopback0 |
| R2 | 192.168.1.2 | False | GigabitEthernet1, GigabitEthernet2 |

Each device object must contain the following keys:

- `hostname`
- `address`
- `reachable`
- `interfaces`

<details>
<summary>Solution</summary>

```json
{
  "devices": [
    {
      "hostname": "R1",
      "address": "192.168.1.1",
      "reachable": true,
      "interfaces": [
        "GigabitEthernet1",
        "Loopback0"
      ]
    },
    {
      "hostname": "R2",
      "address": "192.168.1.2",
      "reachable": false,
      "interfaces": [
        "GigabitEthernet1",
        "GigabitEthernet2"
      ]
    }
  ]
}
```

</details>

---

## Summary

- JSON supports six data types: objects, arrays, strings, numbers, Booleans, and null.
- Objects contain key-value pairs and are enclosed in curly braces.
- Arrays contain ordered collections of values and are enclosed in square brackets.
- Object keys and string values must use double quotes.
- Colons separate keys from values.
- Commas separate object members and array elements.
- Trailing commas and comments are not permitted.
- Boolean and null values must be lowercase.
- Objects and arrays can contain nested objects and arrays.
- JSON structure is independent of indentation.
- JSON objects and arrays typically correspond to Python dictionaries and lists.

---

## References

- [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
- [Introducing JSON](https://www.json.org/)
- [Python json Module](https://docs.python.org/3/library/json.html)