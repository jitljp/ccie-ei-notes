# 5.1.a JSON

**JSON (JavaScript Object Notation)** is a lightweight, text-based data interchange format used to represent and exchange structured data.

Although JSON originated from JavaScript, it is programming-language independent and is widely supported by programming languages such as Python.

JSON is one of the most commonly encountered data formats in network automation, particularly when interacting with REST APIs.

---

## JSON Structure

JSON represents data using six data types:

- Objects.
- Arrays.
- Strings.
- Numbers.
- Booleans.
- Null.

For example, the following JSON document represents information about a network device:

```json
{
  "hostname": "R1",
  "management_ip": "192.168.1.1",
  "platform": "iosxe",
  "reachable": true,
  "interfaces": [
    {
      "name": "GigabitEthernet1",
      "mtu": 1500,
      "enabled": true
    },
    {
      "name": "GigabitEthernet2",
      "mtu": 1500,
      "enabled": false
    }
  ]
}
```

This example contains:

- An object containing device information.
- Strings representing the hostname, management IP address, and platform.
- Boolean values representing device reachability and interface state.
- Numbers representing interface MTUs.
- An array containing interface objects.

JSON supports nested data structures, allowing complex relationships between data elements to be represented.

The relatively simple syntax and support for nested data structures make JSON well suited for exchanging information between applications.

---

## JSON Characteristics

Some important characteristics of JSON include:

- **Text-based:** JSON represents information as text rather than as a binary format.
- **Language-independent:** JSON can be generated and processed by applications written in different programming languages.
- **Human-readable:** JSON can be formatted to make its contents easy to read.
- **Machine-readable:** Applications can parse JSON using standardized syntax rules.
- **Hierarchical:** Objects and arrays can contain other objects and arrays.
- **Strict syntax:** JSON requires specific formatting rules, such as double quotes around object keys.
- **No comments:** Standard JSON does not support comments.

JSON documents are commonly stored in files with the `.json` filename extension.

JSON can also be transmitted directly between applications without being stored in a file.

---

## Compact vs. Formatted JSON

Whitespace outside of strings is generally insignificant in JSON.

For example, the following two JSON representations contain the same information.

### Compact JSON

```json
{"hostname":"R1","address":"192.168.1.1","reachable":true}
```

### Formatted JSON

```json
{
  "hostname": "R1",
  "address": "192.168.1.1",
  "reachable": true
}
```

Formatting JSON using indentation and line breaks to improve readability is commonly referred to as **pretty-printing**.

Compact JSON is useful for reducing the amount of data stored or transmitted.

Formatted JSON is useful when manually inspecting, editing, or troubleshooting JSON data.

Both representations are interpreted identically by a JSON parser.

Unlike YAML, indentation does not determine the structure of JSON data.

---

## JSON in Network Automation

JSON is particularly relevant when interacting with network devices and controllers through APIs.

Some examples include:

| Technology | Application of JSON |
|---|---|
| Cisco SD-WAN Manager | Retrieving device information, operational statistics, and configuration data through REST APIs |
| Cisco Catalyst Center | Interacting with network management and automation APIs |
| RESTCONF | Retrieving and modifying YANG-modeled data |
| Python automation scripts | Storing, exchanging, and processing structured data |
| Device inventory files | Storing device addresses, platforms, and other parameters |

### API Responses

A network controller might return a JSON response containing information about managed devices.

For example, the following is a simplified, illustrative API response:

```json
{
  "data": [
    {
      "hostname": "R1",
      "system-ip": "1.1.1.1",
      "reachability": "reachable"
    },
    {
      "hostname": "R2",
      "system-ip": "2.2.2.2",
      "reachability": "unreachable"
    }
  ]
}
```

An automation script can process this response to identify unreachable devices, generate reports, or perform additional operations.

```text
+--------------------+
| Network Controller |
+---------+----------+
          |
          | JSON Response
          v
+--------------------+
|   Python Script    |
+---------+----------+
          |
          | Process Device Data
          v
+--------------------+
| Unreachable: R2    |
+--------------------+
```

### API Requests

JSON is also commonly used to provide data to APIs.

For example, an API request might contain the following JSON data describing an interface configuration:

```json
{
  "name": "GigabitEthernet1",
  "description": "WAN Interface",
  "enabled": true
}
```

The specific structure and required fields depend on the API being used.

JSON defines how the information is represented, but the API or its underlying data model defines what information is required.

---

## JSON and HTTP

When JSON data is exchanged through HTTP, the standard media type is:

```text
application/json
```

Two HTTP headers are particularly relevant:

| Header | Purpose |
|---|---|
| `Content-Type` | Identifies the format of the message body |
| `Accept` | Indicates the response media types that the client accepts |

For example:

```text
Content-Type: application/json
Accept: application/json
```

These headers indicate that the request body contains JSON and that the client accepts a JSON response.

Some APIs use more specific JSON-based media types.

For example, RESTCONF uses the following media type for JSON-encoded YANG data:

```text
application/yang-data+json
```

HTTP headers, REST APIs, and RESTCONF operations are covered in greater detail in subsequent sections.

---

## JSON and Python

Python provides the `json` module as part of its standard library.

No additional package installation is required.

```python
import json
```

The module provides functionality for:

- Serializing Python objects into JSON strings.
- Deserializing JSON strings into Python objects.
- Writing JSON data to files.
- Reading JSON data from files.
- Formatting JSON output.

JSON objects and arrays are particularly convenient to work with in Python because they correspond closely to Python dictionaries and lists.

```text
JSON Object  <-------->  Python Dictionary

JSON Array   <-------->  Python List
```

The following pages cover how to convert between JSON and Python data structures and how to process the resulting data.

---

## JSON vs. JavaScript vs. Python

Despite similarities in syntax, JSON is not a programming language.

JSON represents data and does not support programming constructs such as:

- Variables.
- Functions.
- Conditional statements.
- Loops.
- Arithmetic expressions.

For example, the following is valid Python:

```python
device = {
    "hostname": "R1",
    "mtu": 1000 + 500,
    "enabled": True
}
```

However, the following is not valid JSON:

```text
{
  "hostname": "R1",
  "mtu": 1000 + 500,
  "enabled": True
}
```

JSON requires literal values that conform to its syntax rules.

The valid JSON representation is:

```json
{
  "hostname": "R1",
  "mtu": 1500,
  "enabled": true
}
```

JSON represents the result of a calculation or operation rather than instructions for performing that calculation or operation.

---

## CCIE EI Learning Objectives

CCIE EI candidates should be comfortable performing the following tasks:

- Reading and interpreting JSON documents.
- Identifying JSON objects, arrays, and individual values.
- Writing syntactically valid JSON data.
- Recognizing and correcting JSON syntax errors.
- Converting between JSON and Python data structures.
- Extracting information from nested JSON data.
- Modifying data and serializing it back into JSON.
- Reading and writing JSON files.
- Processing JSON-formatted API responses.

The following pages develop these skills:

- [JSON Syntax and Data Types](syntax.md)
- [JSON Encoding and Decoding with Python](python-json.md)
- [Extracting and Manipulating JSON Data](data-manipulation.md)
- [JSON Files, Validation, and Troubleshooting](files-validation.md)

---

## References

- [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
- [RFC 7951: JSON Encoding of Data Modeled with YANG](https://www.rfc-editor.org/rfc/rfc7951)
- [Introducing JSON](https://www.json.org/)
- [Python json Module](https://docs.python.org/3/library/json.html)