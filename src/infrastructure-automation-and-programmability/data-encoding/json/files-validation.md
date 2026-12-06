# JSON Files, Validation, and Troubleshooting

JSON files are commonly used in network automation to store device inventories, configuration parameters, API responses, and automation results.

This page covers practical JSON file operations, JSON validation, and troubleshooting common errors.

---

## Reading JSON Files

Consider the following file named `devices.json`:

```json
[
  {
    "hostname": "R1",
    "address": "192.168.1.1",
    "reachable": true
  },
  {
    "hostname": "R2",
    "address": "192.168.1.2",
    "reachable": false
  }
]
```

Use `json.load()` to read and decode the file:

```python
import json

with open("devices.json", "r") as f:
    devices = json.load(f)
```

The resulting Python objects can be processed directly.

For example, display the hostnames and addresses of unreachable devices:

```python
for device in devices:
    if not device["reachable"]:
        print(f"{device['hostname']}: {device['address']}")
```

Output:

```text
R2: 192.168.1.2
```

The file is automatically closed when execution leaves the `with` block.

---

## Modifying JSON Files

To modify an existing JSON file:

1. Read and decode the file.
2. Modify the resulting Python objects.
3. Encode the modified objects and write them back to the file.

For example, consider the following `devices.json` file:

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

The following script adds another device to the inventory:

```python
import json

with open("devices.json", "r") as f:
    devices = json.load(f)

devices.append({
    "hostname": "R3",
    "address": "192.168.1.3"
})

with open("devices.json", "w") as f:
    json.dump(devices, f, indent=2)
```

Updated contents of `devices.json`:

```json
[
  {
    "hostname": "R1",
    "address": "192.168.1.1"
  },
  {
    "hostname": "R2",
    "address": "192.168.1.2"
  },
  {
    "hostname": "R3",
    "address": "192.168.1.3"
  }
]
```

Opening the file in `w` mode erases its previous contents.

The entire modified data structure is then written to the file.

Alternatively, write the modified data to a different file to preserve the original:

```python
with open("devices-updated.json", "w") as f:
    json.dump(devices, f, indent=2)
```

---

## Appending to JSON Files

The `a` file mode is generally inappropriate when modifying standard JSON documents.

For example:

```python
import json

with open("devices.json", "w") as f:
    json.dump({"hostname": "R1"}, f)

with open("devices.json", "a") as f:
    json.dump({"hostname": "R2"}, f)
```

The resulting file contains:

```text
{"hostname": "R1"}{"hostname": "R2"}
```

This is not a valid JSON document because it contains two independent top-level values.

Instead, store multiple objects within an array and modify the array in Python before writing it back to the file.

```json
[
  {"hostname": "R1"},
  {"hostname": "R2"}
]
```

The same problem occurs if `json.dump()` is called multiple times on the same file object without constructing a single valid JSON document.

> Some applications use formats such as JSON Lines, which intentionally store separate JSON values on separate lines. However, such files are not single standard JSON documents.

---

## Validating and Formatting JSON from Linux

Python's standard `json` module includes a command-line utility named `json.tool`.

It can be used to validate and format JSON without writing a Python script.

### Validating a JSON File

Consider the following `device.json` file:

```json
{"hostname":"R1","address":"192.168.1.1","enabled":true}
```

Execute the following command:

```bash
python3 -m json.tool device.json
```

Output:

```json
{
    "hostname": "R1",
    "address": "192.168.1.1",
    "enabled": true
}
```

The `-m` option instructs Python to execute the specified module as a script.

If the file can be decoded successfully, `json.tool` displays formatted JSON.

If a decoding error occurs, it displays an error message.

For example, consider the following invalid JSON file:

```text
{
  "hostname": "R1",
  "enabled": true,
}
```

Execute:

```bash
python3 -m json.tool device.json
```

Example output:

```text
Expecting property name enclosed in double quotes: line 4 column 1 (char 41)
```

The error is caused by the trailing comma after the final object member.

### Saving Formatted JSON

Use output redirection to save the formatted JSON to another file:

```bash
python3 -m json.tool device.json > device-formatted.json
```

Alternatively, specify the output filename directly:

```bash
python3 -m json.tool device.json device-formatted.json
```

When using shell redirection, do not specify the input file as the output file.

For example, avoid the following:

```bash
python3 -m json.tool device.json > device.json
```

The shell truncates the output file before Python reads it, resulting in the loss of the original contents.

### Validating JSON Received Through a Pipe

The utility can also read JSON from standard input.

```bash
echo '{"hostname":"R1","enabled":true}' | python3 -m json.tool
```

Output:

```json
{
    "hostname": "R1",
    "enabled": true
}
```

This is particularly useful when inspecting JSON returned by command-line tools such as `curl`.

### Checking the Exit Status

The exit status indicates whether the command completed successfully.

```bash
python3 -m json.tool device.json

echo $?
```

| Exit Status | Meaning |
|---|---|
| `0` | Successful decoding |
| Nonzero | An error occurred |

The `json.tool` utility is useful for identifying common JSON syntax errors. However, Python's JSON decoder accepts certain nonstandard values, such as `NaN` and `Infinity`, so successful decoding does not guarantee strict compliance with every JSON standard requirement.

---

## Handling JSON Decoding Errors

The `json.load()` and `json.loads()` functions can raise a `json.JSONDecodeError` exception if JSON data cannot be decoded.

For example:

```python
import json

response = '{"hostname": "R1", "enabled": true,}'

data = json.loads(response)
```

Example error:

```text
json.decoder.JSONDecodeError: Expecting property name enclosed in double quotes: line 1 column 36 (char 35)
```

The error is caused by the trailing comma.

### Handling Exceptions

Use a `try`/`except` structure to handle JSON decoding errors.

```python
import json

response = '{"hostname": "R1", "enabled": true,}'

try:
    data = json.loads(response)
except json.JSONDecodeError:
    print("Invalid JSON data")
```

Output:

```text
Invalid JSON data
```

### Displaying Error Information

Assign the exception object to a variable to access additional information.

```python
try:
    data = json.loads(response)
except json.JSONDecodeError as e:
    print(f"Invalid JSON: {e}")
```

The `JSONDecodeError` exception provides several useful attributes.

| Attribute | Description |
|---|---|
| `e.msg` | Error message |
| `e.lineno` | Line number where the error was detected |
| `e.colno` | Column number where the error was detected |
| `e.pos` | Zero-based character position in the JSON document |

For example:

```python
try:
    data = json.loads(response)
except json.JSONDecodeError as e:
    print(f"Error: {e.msg}")
    print(f"Line: {e.lineno}")
    print(f"Column: {e.colno}")
```

The reported location identifies where the parser detected the error, which is not necessarily where the underlying mistake occurred.

For example, a missing comma might cause an error to be reported at the beginning of the next object member.

---

## Handling JSON File Errors

When reading JSON from a file, errors can occur while opening the file or while decoding its contents.

Consider the following script:

```python
import json
import sys

try:
    with open("devices.json", "r") as f:
        devices = json.load(f)

except FileNotFoundError:
    print("Device inventory file not found")
    sys.exit(1)

except json.JSONDecodeError as e:
    print(f"Invalid JSON: {e}")
    sys.exit(1)

print("Device inventory loaded successfully")
```

The script handles two different conditions:

- The specified file does not exist.
- The file exists but contains JSON that cannot be decoded.

Other file-related exceptions are also possible.

| Exception | Possible Cause |
|---|---|
| `FileNotFoundError` | The file does not exist |
| `PermissionError` | Insufficient permission to access the file |
| `json.JSONDecodeError` | Invalid or empty JSON data |
| `UnicodeDecodeError` | The file's bytes cannot be decoded using the specified character encoding |

Use `encoding="utf-8"` when explicitly specifying UTF-8 character encoding:

```python
with open("devices.json", "r", encoding="utf-8") as f:
    devices = json.load(f)
```

For CCIE EI, handling `FileNotFoundError` and `json.JSONDecodeError` is generally sufficient for basic JSON file processing.

---

## Syntax Validation vs. Data Validation

Successfully decoding JSON does not guarantee that the data contains the information required by an application.

Consider the following valid JSON document:

```json
{
  "hostname": "R1",
  "port": "22"
}
```

The document can be decoded successfully.

However, an automation script might require:

- A `hostname` field containing a string.
- An `address` field containing a string.
- A `port` field containing an integer.

The JSON document does not satisfy these requirements because the `address` field is missing and the `port` field contains a string.

### Checking Required Fields

The `in` operator can be used to verify that required dictionary keys exist.

```python
required = ["hostname", "address", "port"]

for field in required:
    if field not in device:
        print(f"Missing field: {field}")
```

Output:

```text
Missing field: address
```

### Checking Data Types

The `isinstance()` function can be used to verify the type of a decoded value.

```python
if not isinstance(device.get("port"), int):
    print("Port must be an integer")
```

Output:

```text
Port must be an integer
```

Note that Python treats `bool` as a subclass of `int`. If Boolean values must also be rejected, check the exact type:

```python
if type(device.get("port")) is not int:
    print("Port must be an integer")
```

### Checking the Top-Level Data Type

An automation script might expect a JSON array containing device objects.

However, a file could contain a JSON object instead.

Check the decoded object's type before processing it:

```python
if not isinstance(devices, list):
    print("Expected a list of devices")
    sys.exit(1)
```

This prevents the script from attempting to process an unexpected data structure.

### JSON Schema

**JSON Schema** provides a standardized mechanism for defining and validating the expected structure and constraints of JSON data.

A schema can define requirements such as:

- Required fields.
- Permitted data types.
- Minimum and maximum numeric values.
- Permitted string values.
- The structure of nested objects and arrays.

Detailed JSON Schema syntax and dedicated schema validation libraries are outside the scope of this section.

For basic CCIE EI automation tasks, ordinary Python validation is generally sufficient.

---

## Common JSON Troubleshooting Scenarios

### Invalid JSON Syntax

Common causes include:

- Missing commas.
- Trailing commas.
- Single quotes instead of double quotes.
- Unquoted object keys.
- Missing closing braces or brackets.
- Python values such as `True`, `False`, and `None` instead of `true`, `false`, and `null`.
- Comments.

Use the following command to identify common syntax errors in a JSON file:

```bash
python3 -m json.tool device.json
```

### Extra Data

Consider the following JSON string:

```python
response = '{"hostname": "R1"}{"hostname": "R2"}'
```

Attempting to decode it:

```python
data = json.loads(response)
```

Results in an error similar to:

```text
json.decoder.JSONDecodeError: Extra data: line 1 column 19 (char 18)
```

The string contains multiple independent top-level values.

This error commonly occurs when JSON data has been incorrectly appended to a file.

### Empty JSON Data

An empty string is not a valid JSON document.

```python
data = json.loads("")
```

Example error:

```text
json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
```

An empty JSON file produces a similar error when read using `json.load()`.

However, the following are valid JSON documents:

```json
{}
```

```json
[]
```

```json
null
```

### Treating JSON Strings as Dictionaries

Consider the following code:

```python
response = '{"hostname": "R1"}'

print(response["hostname"])
```

The operation fails because `response` references a string rather than a dictionary.

Decode the JSON first:

```python
data = json.loads(response)

print(data["hostname"])
```

Output:

```text
R1
```

### Unexpected Data Structure

Consider the following JSON data:

```python
response = '[{"hostname": "R1"}, {"hostname": "R2"}]'

data = json.loads(response)
```

The following operation is incorrect:

```python
print(data["hostname"])
```

The decoded object is a list rather than a dictionary.

Access an individual list element before accessing its dictionary keys:

```python
print(data[0]["hostname"])
```

Output:

```text
R1
```

Use `type()` to identify unexpected object types:

```python
print(type(data))
```

Output:

```text
<class 'list'>
```

### Missing Fields

Consider the following decoded JSON data:

```python
device = {
    "hostname": "R1"
}
```

Attempting to access a nonexistent key raises a `KeyError`.

```python
print(device["address"])
```

If the field is optional, use `get()`:

```python
print(device.get("address", "UNKNOWN"))
```

Output:

```text
UNKNOWN
```

If the field is required, report an error rather than silently substituting a default value.

### Non-JSON API Responses

An API request does not necessarily return JSON.

For example, an authentication failure might return an HTML document:

```html
<html>
  <body>Unauthorized</body>
</html>
```

Attempting to decode the HTML as JSON results in a JSON decoding error.

When an API response cannot be decoded, inspect:

- The HTTP status code.
- The Content-Type header.
- The raw response body.

For example, when using the `requests` library:

```python
print(response.status_code)
print(response.headers.get("Content-Type"))
print(response.text)
```

Possible causes include:

- Incorrect API endpoint.
- Authentication failure.
- Server-side error.
- An empty response body.
- An API that returns XML or another data format instead of JSON.

API response troubleshooting is covered in greater detail in Section 5.3.

---

## Troubleshooting Summary

| Error | Common Cause |
|---|---|
| `JSONDecodeError: Expecting value` | Empty or invalid JSON data |
| `JSONDecodeError: Extra data` | Multiple top-level JSON values |
| `JSONDecodeError: Expecting property name enclosed in double quotes` | Unquoted keys, single quotes, or trailing commas |
| `FileNotFoundError` | Incorrect filename or path |
| `PermissionError` | Insufficient file permissions |
| `KeyError` | Missing dictionary key |
| `IndexError` | Invalid list index |
| `TypeError` | Incorrect object type or unsupported operation |

When troubleshooting JSON processing, identify which stage is failing:

```text
Read File / Receive Response
            |
            v
       Decode JSON
            |
            v
 Validate Data Structure
            |
            v
       Process Data
            |
            v
       Encode JSON
            |
            v
 Write File / Send Request
```

A failure during JSON decoding indicates a different problem from a failure while processing successfully decoded Python objects.

---

## Practice Exercises

### Exercise 1: Update a JSON Inventory File

Create a file named `devices.json` containing the following data:

```json
[
  {
    "hostname": "R1",
    "address": "192.168.1.1",
    "reachable": true
  },
  {
    "hostname": "R2",
    "address": "192.168.1.2",
    "reachable": false
  }
]
```

Write a Python script that performs the following tasks:

1. Read and decode the JSON file.
2. Set the `reachable` field of every device to `True`.
3. Add R3 with address `192.168.1.3` and a `reachable` value of `True`.
4. Write the modified data to `devices-updated.json` using two-space indentation.
5. Preserve the original file.
6. Validate the updated file using `json.tool`.

Expected contents of `devices-updated.json`:

```json
[
  {
    "hostname": "R1",
    "address": "192.168.1.1",
    "reachable": true
  },
  {
    "hostname": "R2",
    "address": "192.168.1.2",
    "reachable": true
  },
  {
    "hostname": "R3",
    "address": "192.168.1.3",
    "reachable": true
  }
]
```

<details>
<summary>Show Solution</summary>

```python
import json

with open("devices.json", "r") as f:
    devices = json.load(f)

for device in devices:
    device["reachable"] = True

devices.append({
    "hostname": "R3",
    "address": "192.168.1.3",
    "reachable": True
})

with open("devices-updated.json", "w") as f:
    json.dump(devices, f, indent=2)
```

Validate the resulting file:

```bash
python3 -m json.tool devices-updated.json
```

Verify the exit status:

```bash
echo $?
```

Expected output:

```text
0
```

</details>

### Exercise 2: Handle JSON File and Decoding Errors

Create a script named `validate.py` that accepts a JSON filename as a command-line argument.

The script must:

1. Verify that exactly one user-supplied argument was provided.
2. Display a usage message and exit with status 1 if the argument count is incorrect.
3. Attempt to open and decode the specified file.
4. Handle `FileNotFoundError`.
5. Handle `json.JSONDecodeError`.
6. Display the line and column numbers if a decoding error occurs.
7. Exit with status 1 if an error occurs.
8. Display `JSON decoded successfully` if decoding succeeds.

Test the script using a valid JSON file, an invalid JSON file, and a nonexistent file.

Example execution:

```bash
python3 validate.py devices.json
```

Expected output:

```text
JSON decoded successfully
```

<details>
<summary>Show Solution</summary>

```python
import json
import sys

if len(sys.argv) != 2:
    print("Usage: python3 validate.py <filename>")
    sys.exit(1)

filename = sys.argv[1]

try:
    with open(filename, "r") as f:
        data = json.load(f)

except FileNotFoundError:
    print("File not found")
    sys.exit(1)

except json.JSONDecodeError as e:
    print(f"Invalid JSON: {e.msg}")
    print(f"Line: {e.lineno}")
    print(f"Column: {e.colno}")
    sys.exit(1)

print("JSON decoded successfully")
```

The script handles file access and JSON decoding as separate error conditions.

The script checks whether Python can decode the JSON, but it does not validate the resulting data structure against an application-specific schema.

</details>

### Exercise 3: Validate a JSON Device Inventory

Given the following JSON string:

```python
response = """
[
  {
    "hostname": "R1",
    "address": "192.168.1.1",
    "port": 22
  },
  {
    "hostname": "R2",
    "port": 22
  },
  {
    "hostname": "R3",
    "address": "192.168.1.3",
    "port": "22"
  },
  {
    "hostname": "R4",
    "address": "192.168.1.4",
    "port": 70000
  }
]
"""
```

Write a Python script that performs the following tasks:

1. Decode the JSON string.
2. Iterate over the device objects.
3. Verify that each device contains an `address` field.
4. Verify that each device's `port` is an integer.
5. Verify that each port number is between 1 and 65535.
6. Display whether each device is valid or invalid.
7. Continue processing the remaining devices if an invalid device is encountered.

Assume that every device contains a valid `hostname` field.

Expected output:

```text
R1: Valid
R2: Address missing
R3: Invalid port type
R4: Port out of range
```

<details>
<summary>Show Solution</summary>

```python
import json

devices = json.loads(response)

for device in devices:
    hostname = device["hostname"]

    if "address" not in device:
        print(f"{hostname}: Address missing")
        continue

    port = device.get("port")

    if type(port) is not int:
        print(f"{hostname}: Invalid port type")
        continue

    if not 1 <= port <= 65535:
        print(f"{hostname}: Port out of range")
        continue

    print(f"{hostname}: Valid")
```

The JSON string is syntactically valid and can be decoded successfully.

However, some of the decoded objects do not satisfy the application's requirements.

This demonstrates the difference between JSON syntax validation and application-specific data validation.

</details>

---

## Summary

- Use `json.load()` to read and decode JSON files.
- Use `json.dump()` to encode Python objects and write JSON files.
- Modify JSON files by decoding, modifying, and re-encoding their contents.
- Avoid appending independent JSON objects to standard JSON documents.
- Use `python3 -m json.tool` to format JSON and identify common syntax errors.
- Handle invalid JSON using `json.JSONDecodeError`.
- Use the exception's `lineno` and `colno` attributes to locate decoding errors.
- Successfully decoded JSON does not necessarily satisfy an application's data requirements.
- Use dictionary operations, type checks, and conditional statements to validate decoded data.
- Inspect the HTTP status code and raw response body when troubleshooting non-JSON API responses.

---

## References

- [Python json Module](https://docs.python.org/3/library/json.html)
- [Python Built-in Exceptions](https://docs.python.org/3/library/exceptions.html)
- [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
- [JSON Schema](https://json-schema.org/)