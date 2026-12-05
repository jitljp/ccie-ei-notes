# Structured Data, Serialization, and Deserialization

Network automation frequently involves transferring information between network devices, controllers, applications, and files.

Understanding how data is structured and converted between different representations is fundamental to working with network automation tools and APIs.

---

## Unstructured vs. Structured Data

### Unstructured Data

Traditional network device CLI output is primarily designed to be read by humans.

For example:

```text
R1# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet1       192.168.1.1     YES manual up                    up
GigabitEthernet2       192.168.2.1     YES manual administratively down down
Loopback0              1.1.1.1         YES manual up                    up
```

Although this output is organized into columns, a Python script generally receives it as a string rather than a collection of individually accessible data fields.

Extracting specific information from the output might require:

- String methods.
- Regular expressions.
- Specialized CLI output parsers.

Changes to the formatting of CLI output can cause scripts that depend on that formatting to fail.

### Structured Data

**Structured data** organizes information according to a defined structure that applications can interpret programmatically.

For example, consider the following JSON representation of similar interface information:

```json
{
  "interfaces": [
    {
      "name": "GigabitEthernet1",
      "address": "192.168.1.1",
      "status": "up",
      "protocol": "up"
    },
    {
      "name": "GigabitEthernet2",
      "address": "192.168.2.1",
      "status": "administratively down",
      "protocol": "down"
    },
    {
      "name": "Loopback0",
      "address": "1.1.1.1",
      "status": "up",
      "protocol": "up"
    }
  ]
}
```

The relationships between the data elements are explicitly represented.

After decoding the JSON into Python data structures, a script can access individual fields using dictionary keys and list indexes.

Assuming the decoded data is stored in a variable named `data`:

```python
print(data["interfaces"][0]["address"])
```

Output:

```text
192.168.1.1
```

The script does not need to determine the position of the IP address within a line of CLI output.

Structured data is particularly useful when working with network device and controller APIs.

> Formats such as JSON, XML, and YAML are often classified as **semi-structured data** because they support flexible, self-describing structures. This book generally uses the term structured data to distinguish such formats from ordinary CLI text.

---

## Native Data Structures vs. Encoded Data

A programming language's native data structures are not the same as their encoded representations.

Consider the following Python dictionary:

```python
device = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "reachable": True
}
```

The variable `device` references a Python dictionary object in memory.

The same information can be represented in JSON:

```json
{
  "hostname": "R1",
  "address": "192.168.1.1",
  "reachable": true
}
```

Although the two representations look similar, they are different.

| Characteristic | Python Dictionary | JSON |
|---|---|---|
| Representation | Python object | Encoded text |
| Boolean values | `True`, `False` | `true`, `false` |
| Null value | `None` | `null` |
| Directly manipulated using Python dictionary methods | Yes | No |
| Programming-language independent format | No | Yes |

A Python dictionary can be manipulated directly within a Python program.

However, to transmit its contents through an API or store them in a standardized text format, the dictionary can be converted into JSON.

This conversion is an example of serialization.

---

## Serialization

**Serialization** is the process of converting an object or data structure into a representation suitable for storage or transmission.

For example, a Python dictionary can be serialized into JSON text.

```text
+-------------------+
| Python Dictionary |
+---------+---------+
          |
          | Serialization
          v
+-------------------+
|     JSON Text     |
+-------------------+
```

The resulting JSON can be:

- Written to a file.
- Included in an HTTP request.
- Transmitted to another application.
- Stored for later use.

### Python Example

Python's standard `json` module provides functions for serializing Python objects into JSON.

```python
import json

device = {
    "hostname": "R1",
    "reachable": True
}

encoded = json.dumps(device)

print(encoded)
print(type(encoded))
```

Output:

```text
{"hostname": "R1", "reachable": true}
<class 'str'>
```

The `json.dumps()` function serializes the Python dictionary into a JSON-formatted string.

The original `device` variable still references a dictionary.

The new `encoded` variable references a string containing its JSON representation.

---

## Deserialization

**Deserialization** is the process of reconstructing objects or data structures from a serialized representation.

For example, JSON text can be deserialized into Python data structures.

```text
+-------------------+
|     JSON Text     |
+---------+---------+
          |
          | Deserialization
          v
+-------------------+
| Python Dictionary |
+-------------------+
```

Deserialization is commonly performed when:

- Reading JSON or YAML configuration files.
- Receiving API responses.
- Retrieving previously stored automation results.

### Python Example

```python
import json

encoded = '{"hostname": "R1", "reachable": true}'

device = json.loads(encoded)

print(device)
print(type(device))
```

Output:

```text
{'hostname': 'R1', 'reachable': True}
<class 'dict'>
```

The `json.loads()` function deserializes the JSON-formatted string into a Python dictionary.

The resulting dictionary can be accessed and manipulated using ordinary Python syntax.

For example:

```python
print(device["hostname"])

device["reachable"] = False
```

Serialization and deserialization do not necessarily preserve every characteristic of the original object. Each data encoding format has its own supported data types and rules for representing information.

The functions used to serialize and deserialize JSON and YAML data, as well as the methods used to process XML documents, are covered in subsequent pages.

---

## Encoding and Decoding

The terms **encoding** and **decoding** are frequently used in the context of data serialization.

- **Encoding:** Converting data into a particular representation.
- **Decoding:** Interpreting data in an encoded representation.

In the context of JSON:

- JSON encoding refers to serialization into JSON.
- JSON decoding refers to deserialization from JSON.

```text
                  Serialization
                     Encoding
              +-------------------->
Python Object                         JSON Text
              <--------------------+
                 Deserialization
                     Decoding
```

However, encoding and decoding can also refer to other processes.

For example, **character encoding** represents text as bytes using a character encoding standard such as UTF-8.

Serialization and character encoding are separate operations.

A Python object can be serialized into JSON text, and that text can subsequently be encoded into bytes for network transmission.

```text
Python Object
     |
     | Serialization
     v
JSON Text
     |
     | UTF-8 Encoding
     v
Bytes
```

Python libraries frequently handle character encoding and decoding automatically.

---

## Serialization in Network Automation

Serialization and deserialization are commonly performed when interacting with network device and controller APIs.

### Retrieving Information

Consider a Python script that retrieves device information from a controller API.

```text
+--------------------+
| Network Controller |
+---------+----------+
          |
          | HTTP Response
          | (JSON)
          v
+--------------------+
|   Python Script    |
|                    |
|  Deserialization   |
|         |          |
|         v          |
| Python Dictionary  |
+--------------------+
```

The script:

1. Sends an HTTP request to the controller.
2. Receives an HTTP response containing JSON data.
3. Deserializes the JSON into Python data structures.
4. Extracts and processes the required information.

### Sending Configuration

The reverse process can be used to send configuration information to a controller.

```text
+--------------------+
|   Python Script    |
|                    |
| Python Dictionary  |
|         |          |
|         v          |
|   Serialization    |
+---------+----------+
          |
          | HTTP Request
          | (JSON)
          v
+--------------------+
| Network Controller |
+--------------------+
```

The script:

1. Creates a Python dictionary containing configuration parameters.
2. Serializes the dictionary into JSON.
3. Sends an HTTP request containing the JSON data.
4. Processes the controller's response.

Many Python libraries provide functionality to perform serialization and deserialization without requiring explicit calls to serialization functions.

For example, the `requests` library provides functionality to send Python data structures as JSON and deserialize JSON responses into Python objects.

API interaction using Python is covered in Section 5.3.

---

## Data Formats vs. Data Models

A **data encoding format** defines how information is represented.

A **data model** defines the structure, meaning, relationships, and constraints of the information.

For example, a data model might specify that an interface has:

- A name represented as a string.
- An MTU represented as an integer.
- An enabled state represented as a Boolean.

The information could be encoded using JSON:

```json
{
  "name": "GigabitEthernet1",
  "mtu": 1500,
  "enabled": true
}
```

Alternatively, it could be encoded using XML:

```xml
<interface>
  <name>GigabitEthernet1</name>
  <mtu>1500</mtu>
  <enabled>true</enabled>
</interface>
```

The encoding format changes, but the underlying information can remain the same.

This distinction is particularly important when working with **YANG**.

YANG is a data modeling language used to define the structure and constraints of network configuration and operational data.

YANG-modeled data can be represented using XML or JSON according to standardized encoding rules.

| Technology | Role |
|---|---|
| JSON | Data encoding format |
| XML | Data encoding format |
| YAML | Data serialization format |
| YANG | Data modeling language |
| NETCONF | Network management protocol |
| RESTCONF | HTTP-based network management protocol |
| Jinja | Templating engine |

### Syntax vs. Data Model Validation

Syntactically valid data does not necessarily satisfy the requirements of a data model.

For example, the following is syntactically valid JSON:

```json
{
  "name": "GigabitEthernet1",
  "mtu": "1500"
}
```

However, the MTU is represented as a string rather than a number.

If the data model requires the MTU to be an integer, this representation does not satisfy the model.

Correcting the data type resolves this issue:

```json
{
  "name": "GigabitEthernet1",
  "mtu": 1500
}
```

When working with network automation, distinguish between:

- **Syntax validation:** Determines whether data follows the rules of its encoding format.
- **Data model validation:** Determines whether data satisfies the structure, data types, and constraints defined by a data model.

Data can pass syntax validation but fail data model validation.

---

## Summary

| Term | Description |
|---|---|
| Structured data | Information organized into programmatically identifiable data elements |
| Serialization | Converting objects into representations suitable for storage or transmission |
| Deserialization | Reconstructing objects from serialized representations |
| Encoding | Converting data into a particular representation |
| Decoding | Interpreting an encoded representation |
| Data encoding format | Defines how information is represented |
| Data model | Defines the structure, meaning, and constraints of information |
| Templating engine | Generates text from templates and input data |

JSON, XML, and YAML provide different ways of representing structured data.

Jinja serves a different purpose: generating text, such as network device configurations, from templates and input data.

---

## References

- [Python json Module](https://docs.python.org/3/library/json.html)
- [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
- [RFC 7950: The YANG 1.1 Data Modeling Language](https://www.rfc-editor.org/rfc/rfc7950)