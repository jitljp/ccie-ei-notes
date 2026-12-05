# JSON Encoding and Decoding with Python

Python provides the `json` module for converting between Python objects and JSON data.

The `json` module is included in the Python standard library, so no additional package installation is required.

Import the module:

```python
import json
```

The module provides four particularly important functions for network automation:

| Function | Purpose |
|---|---|
| `json.dumps()` | Serialize a Python object into a JSON string |
| `json.loads()` | Deserialize a JSON string into a Python object |
| `json.dump()` | Serialize a Python object and write the JSON to a file |
| `json.load()` | Read JSON from a file and deserialize it into a Python object |

These functions are commonly used when processing API responses, constructing API requests, and reading and writing structured data files.

---

## JSON Encoding: json.dumps()

The `json.dumps()` function serializes a Python object into a JSON-formatted string.

Syntax:

```python
json.dumps(object)
```

For example:

```python
import json

device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "reachable": True
}

encoded = json.dumps(device)

print(encoded)
print(type(encoded))
```

Output:

```text
{"hostname": "R1", "address": "192.168.1.1", "reachable": true}
<class 'str'>
```

The original `device` variable references a Python dictionary.

The `encoded` variable references a string containing the JSON representation of that dictionary.

```text
Python Dictionary
        |
        | json.dumps()
        v
    JSON String
```

Note that the Python Boolean value `True` is automatically converted to the JSON Boolean value `true`.

The original Python object is not modified.

### Encoding Lists

Python lists can also be serialized into JSON.

```python
import json

devices = ["R1", "R2", "R3"]

encoded = json.dumps(devices)

print(encoded)
```

Output:

```text
["R1", "R2", "R3"]
```

The Python list is serialized into a JSON array.

### Encoding Nested Data Structures

The `json.dumps()` function can serialize nested dictionaries and lists.

```python
import json

device = {
    "hostname": "R1",
    "interfaces": [
        {
            "name": "GigabitEthernet1",
            "enabled": True
        },
        {
            "name": "GigabitEthernet2",
            "enabled": False
        }
    ]
}

encoded = json.dumps(device)

print(encoded)
```

Output:

```text
{"hostname": "R1", "interfaces": [{"name": "GigabitEthernet1", "enabled": true}, {"name": "GigabitEthernet2", "enabled": false}]}
```

The nested Python data structures are automatically converted into nested JSON objects and arrays.

---

## JSON Decoding: json.loads()

The `json.loads()` function deserializes a JSON-formatted string into a Python object.

Syntax:

```python
json.loads(json_string)
```

For example:

```python
import json

encoded = '{"hostname": "R1", "address": "192.168.1.1", "reachable": true}'

device = json.loads(encoded)

print(device)
print(type(device))
```

Output:

```text
{'hostname': 'R1', 'address': '192.168.1.1', 'reachable': True}
<class 'dict'>
```

The JSON string is converted into a Python dictionary.

```text
    JSON String
        |
        | json.loads()
        v
Python Dictionary
```

Note that the JSON Boolean value `true` is automatically converted to the Python Boolean value `True`.

The resulting dictionary can be accessed using ordinary Python syntax.

```python
print(device["hostname"])
print(device["address"])
```

Output:

```text
R1
192.168.1.1
```

### Decoding JSON Arrays

If the top-level JSON value is an array, `json.loads()` returns a Python list.

```python
import json

encoded = '["R1", "R2", "R3"]'

devices = json.loads(encoded)

print(devices)
print(type(devices))
```

Output:

```text
['R1', 'R2', 'R3']
<class 'list'>
```

The type of object returned by `json.loads()` depends on the top-level JSON value.

### Decoding Multiline JSON Strings

Triple quotes can be used to store multiline JSON data in a Python string.

```python
import json

encoded = """
{
  "hostname": "R1",
  "address": "192.168.1.1",
  "reachable": true
}
"""

device = json.loads(encoded)

print(device["hostname"])
```

Output:

```text
R1
```

This is useful when copying JSON examples from API documentation or manually testing scripts with sample API responses.

---

## JSON and Python Data Type Conversion

The `json` module automatically converts between supported Python and JSON data types.

### Python to JSON

| Python Type | JSON Type |
|---|---|
| `dict` | Object |
| `list` | Array |
| `tuple` | Array |
| `str` | String |
| `int` | Number |
| `float` | Number |
| `True` | `true` |
| `False` | `false` |
| `None` | `null` |

### JSON to Python

| JSON Type | Python Type |
|---|---|
| Object | `dict` |
| Array | `list` |
| String | `str` |
| Number (integer form) | `int` |
| Number (fractional or exponential form) | `float` |
| `true` | `True` |
| `false` | `False` |
| `null` | `None` |

For example:

```python
import json

device = {
    "hostname": "R1",
    "mtu": 1500,
    "utilization": 25.5,
    "enabled": True,
    "description": None
}

print(json.dumps(device, indent=2))
```

Output:

```json
{
  "hostname": "R1",
  "mtu": 1500,
  "utilization": 25.5,
  "enabled": true,
  "description": null
}
```

### Unsupported Python Data Types

Not all Python data types can be serialized into JSON by default.

For example, JSON does not have a data type equivalent to a Python set.

```python
import json

devices = {"R1", "R2", "R3"}

encoded = json.dumps(devices)
```

Output:

```text
TypeError: Object of type set is not JSON serializable
```

The set can first be converted into a supported data type, such as a list.

```python
encoded = json.dumps(sorted(devices))

print(encoded)
```

Output:

```text
["R1", "R2", "R3"]
```

The `sorted()` function returns a sorted list.

### Loss of Type Information

Serialization and deserialization do not necessarily preserve the original Python data type.

For example:

```python
import json

original = ("R1", "R2", "R3")

encoded = json.dumps(original)
decoded = json.loads(encoded)

print(type(original))
print(encoded)
print(type(decoded))
```

Output:

```text
<class 'tuple'>
["R1", "R2", "R3"]
<class 'list'>
```

A Python tuple is serialized into a JSON array.

However, a JSON array is deserialized into a Python list.

---

## Formatting JSON Output

By default, `json.dumps()` produces JSON without indentation or line breaks between members.

Several optional arguments can control the formatting of the resulting JSON.

### indent

The `indent` argument specifies the number of spaces used for each indentation level.

```python
import json

device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "interfaces": [
        "GigabitEthernet1",
        "Loopback0"
    ]
}

print(json.dumps(device, indent=2))
```

Output:

```json
{
  "hostname": "R1",
  "address": "192.168.1.1",
  "interfaces": [
    "GigabitEthernet1",
    "Loopback0"
  ]
}
```

This is commonly referred to as **pretty-printing** JSON.

Common indentation values include `2` and `4`.

Pretty-printing is particularly useful when displaying complex API responses or saving JSON files for manual inspection.

### sort_keys

The `sort_keys` argument sorts object keys in ascending order.

```python
import json

device = {
    "hostname": "R1",
    "platform": "iosxe",
    "address": "192.168.1.1"
}

print(json.dumps(device, indent=2, sort_keys=True))
```

Output:

```json
{
  "address": "192.168.1.1",
  "hostname": "R1",
  "platform": "iosxe"
}
```

Sorting keys can make JSON documents easier to compare.

It does not change the meaning of the JSON object.

### separators

By default, `json.dumps()` includes spaces after commas and colons when indentation is not enabled.

```python
import json

device = {
    "hostname": "R1",
    "enabled": True
}

print(json.dumps(device))
```

Output:

```json
{"hostname": "R1", "enabled": true}
```

The `separators` argument can be used to remove unnecessary whitespace.

```python
print(json.dumps(device, separators=(",", ":")))
```

Output:

```json
{"hostname":"R1","enabled":true}
```

Both representations contain the same information.

### Formatting Argument Summary

| Argument | Purpose |
|---|---|
| `indent=2` | Format JSON using two-space indentation |
| `indent=4` | Format JSON using four-space indentation |
| `sort_keys=True` | Sort object keys |
| `separators=(",", ":")` | Remove unnecessary separator whitespace |

For CCIE EI, `indent` is the most important formatting argument.

---

## Pretty-Printing Existing JSON Data

The `json.loads()` and `json.dumps()` functions can be combined to format existing JSON data.

For example:

```python
import json

encoded = '{"hostname":"R1","interfaces":["GigabitEthernet1","Loopback0"]}'

decoded = json.loads(encoded)

formatted = json.dumps(decoded, indent=2)

print(formatted)
```

Output:

```json
{
  "hostname": "R1",
  "interfaces": [
    "GigabitEthernet1",
    "Loopback0"
  ]
}
```

The workflow is as follows:

```text
Compact JSON String
         |
         | json.loads()
         v
    Python Object
         |
         | json.dumps(indent=2)
         v
Formatted JSON String
```

The same operation can be performed in a single statement.

```python
print(json.dumps(json.loads(encoded), indent=2))
```

This is useful when inspecting JSON data returned by network APIs.

---

## Working with JSON Files

The `json` module provides two additional functions for working directly with files.

- `json.dump()`
- `json.load()`

Unlike `json.dumps()` and `json.loads()`, these functions operate on file-like objects.

### Writing JSON Files: json.dump()

The `json.dump()` function serializes a Python object and writes the resulting JSON to a file.

Syntax:

```python
json.dump(object, file)
```

For example:

```python
import json

device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "reachable": True
}

with open("device.json", "w") as f:
    json.dump(device, f, indent=2)
```

Contents of `device.json`:

```json
{
  "hostname": "R1",
  "address": "192.168.1.1",
  "reachable": true
}
```

The `indent` and `sort_keys` arguments can also be used with `json.dump()`.

### Reading JSON Files: json.load()

The `json.load()` function reads JSON data from a file and deserializes it into a Python object.

Syntax:

```python
json.load(file)
```

For example:

```python
import json

with open("device.json", "r") as f:
    device = json.load(f)

print(device)
print(type(device))
```

Output:

```text
{'hostname': 'R1', 'address': '192.168.1.1', 'reachable': True}
<class 'dict'>
```

There is no need to explicitly call the file's `read()` method before calling `json.load()`.

Additional JSON file operations, validation, and file-related troubleshooting are covered in [JSON Files, Validation, and Troubleshooting](files-validation.md).

---

## dump() vs. dumps() and load() vs. loads()

It is important to distinguish between the four primary functions provided by the `json` module.

| Function | Input | Result |
|---|---|---|
| `json.dumps()` | Python object | Returns a JSON string |
| `json.loads()` | JSON string | Returns a Python object |
| `json.dump()` | Python object and file | Writes JSON to the file |
| `json.load()` | File containing JSON | Returns a Python object |

The trailing `s` in `dumps()` and `loads()` can be remembered as referring to a **string**.

```text
                      json.dumps()
                +-------------------->
Python Object                            JSON String
                <--------------------+
                      json.loads()


                      json.dump()
                +-------------------->
Python Object                            JSON File
                <--------------------+
                      json.load()
```

### Equivalent Operations

The following two examples perform equivalent operations.

Serialize a Python object into a JSON string and then write the string to a file:

```python
with open("device.json", "w") as f:
    f.write(json.dumps(device, indent=2))
```

Serialize the object directly to a file:

```python
with open("device.json", "w") as f:
    json.dump(device, f, indent=2)
```

Similarly, the following two examples perform equivalent operations.

Read a JSON file as a string and then deserialize the string:

```python
with open("device.json", "r") as f:
    device = json.loads(f.read())
```

Read and deserialize the JSON file directly:

```python
with open("device.json", "r") as f:
    device = json.load(f)
```

When working with JSON files, using `json.dump()` and `json.load()` is generally simpler.

---

## Common Errors

### Invalid JSON Syntax

If `json.loads()` receives a string that does not contain valid JSON, it raises a `json.JSONDecodeError` exception.

For example:

```python
import json

encoded = "{'hostname': 'R1'}"

device = json.loads(encoded)
```

Example error:

```text
json.decoder.JSONDecodeError: Expecting property name enclosed in double quotes: line 1 column 2 (char 1)
```

The string is invalid because JSON requires double quotes around object keys and string values.

Corrected example:

```python
encoded = '{"hostname": "R1"}'

device = json.loads(encoded)
```

### Passing a Python Dictionary to json.loads()

The `json.loads()` function expects encoded JSON data, not an already-decoded Python dictionary.

Incorrect:

```python
import json

device = {"hostname": "R1"}

decoded = json.loads(device)
```

Example error:

```text
TypeError: the JSON object must be str, bytes or bytearray, not dict
```

The dictionary does not need to be deserialized because it is already a Python object.

If the objective is to convert the dictionary into JSON, use `json.dumps()` instead.

```python
encoded = json.dumps(device)
```

### Using str() Instead of json.dumps()

The built-in `str()` function is not a JSON serialization function.

For example:

```python
import json

device = {
    "hostname": "R1",
    "enabled": True,
    "description": None
}

print(str(device))
print(json.dumps(device))
```

Output:

```text
{'hostname': 'R1', 'enabled': True, 'description': None}
{"hostname": "R1", "enabled": true, "description": null}
```

The string returned by `str()` uses Python's representation of the dictionary.

It does not necessarily conform to JSON syntax.

Use `json.dumps()` to generate JSON data from Python objects.

### Double Encoding

Be careful not to serialize a string that already contains JSON when the objective is to transmit or store the original JSON document.

For example:

```python
import json

encoded = '{"hostname": "R1"}'

double_encoded = json.dumps(encoded)

print(double_encoded)
```

Output:

```text
"{\"hostname\": \"R1\"}"
```

The `json.dumps()` function serializes the supplied Python string into a JSON string value.

It does not recognize the contents of the string as a JSON object and automatically deserialize it.

Consequently, decoding the result once returns a Python string rather than a dictionary.

```python
decoded = json.loads(double_encoded)

print(decoded)
print(type(decoded))
```

Output:

```text
{"hostname": "R1"}
<class 'str'>
```

This is a common mistake when constructing API request bodies.

Always be aware of whether a variable contains a Python data structure or an encoded JSON string.

---

## JSON and the requests Library

The third-party `requests` library provides functionality that automatically serializes and deserializes JSON data when interacting with HTTP APIs.

For example, the following statement retrieves JSON data from an API response and deserializes it into a Python object:

```python
data = response.json()
```

This generally eliminates the need to explicitly call `json.loads()` on the response body.

Similarly, the `json` argument of a `requests` function automatically serializes a Python object into JSON.

For example:

```python
payload = {
    "hostname": "R1",
    "enabled": True
}

response = requests.post(url, json=payload)
```

The `requests` library serializes the dictionary and sets the appropriate JSON Content-Type header if one has not already been specified.

Do not unnecessarily serialize the dictionary before passing it to the `json` argument.

Incorrect:

```python
response = requests.post(url, json=json.dumps(payload))
```

This results in double encoding.

Detailed usage of the `requests` library is covered in Section 5.3.

---

## Practice Exercises

### Exercise 1

Create a Python script containing a dictionary with the following device information:

| Key | Value |
|---|---|
| `hostname` | R1 |
| `address` | 192.168.1.1 |
| `port` | 22 |
| `reachable` | True |
| `description` | None |

Perform the following tasks:

1. Serialize the dictionary into a JSON string.
2. Display the JSON string using four-space indentation.
3. Display the type of the serialized object.
4. Deserialize the JSON string into a new Python object.
5. Display the type of the deserialized object.

Expected output:

```text
{
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 22,
    "reachable": true,
    "description": null
}
<class 'str'>
<class 'dict'>
```

<details>
<summary>Solution</summary>

```python
import json

device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 22,
    "reachable": True,
    "description": None
}

encoded = json.dumps(device, indent=4)

print(encoded)
print(type(encoded))

decoded = json.loads(encoded)

print(type(decoded))
```

</details>

### Exercise 2

Consider the following compact JSON string representing a simplified API response:

```python
response = '{"data":[{"hostname":"R1","reachable":true},{"hostname":"R2","reachable":false}]}'
```

Perform the following tasks:

1. Deserialize the JSON string into a Python object.
2. Display the type of the resulting object.
3. Serialize the object into formatted JSON using two-space indentation and sorted keys.
4. Display the formatted JSON.

Expected output:

```text
<class 'dict'>
{
  "data": [
    {
      "hostname": "R1",
      "reachable": true
    },
    {
      "hostname": "R2",
      "reachable": false
    }
  ]
}
```

<details>
<summary>Solution</summary>

```python
import json

response = '{"data":[{"hostname":"R1","reachable":true},{"hostname":"R2","reachable":false}]}'

data = json.loads(response)

print(type(data))
print(json.dumps(data, indent=2, sort_keys=True))
```

</details>

### Exercise 3

Create a Python script containing the following list of dictionaries:

```python
devices = [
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

Perform the following tasks:

1. Write the list to a file named `devices.json` using `json.dump()`.
2. Format the JSON file using two-space indentation.
3. Open the file and deserialize its contents using `json.load()`.
4. Display the resulting Python object and its type.

Expected contents of `devices.json`:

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

Expected script output:

```text
[{'hostname': 'R1', 'address': '192.168.1.1'}, {'hostname': 'R2', 'address': '192.168.1.2'}]
<class 'list'>
```

<details>
<summary>Solution</summary>

```python
import json

devices = [
    {
        "hostname": "R1",
        "address": "192.168.1.1"
    },
    {
        "hostname": "R2",
        "address": "192.168.1.2"
    }
]

with open("devices.json", "w") as f:
    json.dump(devices, f, indent=2)

with open("devices.json", "r") as f:
    decoded = json.load(f)

print(decoded)
print(type(decoded))
```

</details>

---

## Summary

| Function or Argument | Purpose |
|---|---|
| `import json` | Import the standard JSON module |
| `json.dumps(obj)` | Serialize a Python object into a JSON string |
| `json.loads(s)` | Deserialize a JSON string into a Python object |
| `json.dump(obj, f)` | Serialize a Python object and write JSON to a file |
| `json.load(f)` | Read and deserialize JSON from a file |
| `indent=2` | Pretty-print JSON using two-space indentation |
| `sort_keys=True` | Sort JSON object keys |
| `separators=(",", ":")` | Produce JSON without unnecessary separator whitespace |

For CCIE EI, the most important skills are:

- Distinguishing Python objects from JSON strings.
- Using `json.dumps()` and `json.loads()`.
- Using `json.dump()` and `json.load()`.
- Pretty-printing JSON data.
- Understanding automatic data type conversion.
- Avoiding double encoding.

---

## References

- [Python json Module](https://docs.python.org/3/library/json.html)
- [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
- [Requests Documentation: Quickstart](https://requests.readthedocs.io/en/latest/user/quickstart/)