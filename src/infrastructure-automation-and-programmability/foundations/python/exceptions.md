# Exceptions and Error Handling

An **exception** is an error or other exceptional condition that occurs during program execution.

If an exception is not handled, it propagates through the program and can cause the script to terminate.

Exception handling is particularly useful in network automation because failures are common:

- A network device is unreachable.
- An API request times out.
- Authentication fails.
- A file does not exist.
- An API response does not contain an expected field.
- Received data cannot be converted to the expected data type.

Exception handling allows a script to respond appropriately to these failures.

---

## Common Exceptions

The following are common built-in Python exceptions.

| Exception | Common Cause |
|---|---|
| `ValueError` | An inappropriate value is provided |
| `TypeError` | An operation is performed on an inappropriate data type |
| `KeyError` | A dictionary key does not exist |
| `IndexError` | A sequence index is out of range |
| `NameError` | A referenced name is not defined |
| `AttributeError` | An object does not have the specified attribute or method |
| `FileNotFoundError` | A specified file does not exist |
| `PermissionError` | Insufficient permissions to perform an operation |
| `ZeroDivisionError` | Division by zero |
| `ModuleNotFoundError` | An imported module cannot be found |

For example, attempting to convert a nonnumeric string to an integer raises a `ValueError`.

```python
port = int("abc")

print(port)
```

Example error:

```text
ValueError: invalid literal for int() with base 10: 'abc'
```

The `print()` statement is not executed because the preceding statement raises an unhandled exception.

External packages can also define their own exceptions.

For example, the `requests` package defines exceptions related to HTTP requests, connection failures, and timeouts.

---

## try and except

The `try` and `except` statements are used to handle exceptions.

- `try`: Contains code that might raise an exception.
- `except`: Contains code to execute if a matching exception occurs in the `try` block.

For example:

```python
try:
    port = int("abc")
    print(port)
except ValueError:
    print("Invalid port number")

print("Script complete")
```

Output:

```text
Invalid port number
Script complete
```

When the `ValueError` occurs:

1. Execution of the `try` block stops immediately.
2. The matching `except` block is executed.
3. Execution continues after the `try`/`except` structure, assuming the handler completes normally.

Python does not return to the statement that raised the exception.

If no exception occurs, the `except` block is skipped.

```python
try:
    port = int("443")
    print(port)
except ValueError:
    print("Invalid port number")

print("Script complete")
```

Output:

```text
443
Script complete
```

---

## Handling Multiple Exception Types

Different exception types can be handled using separate `except` blocks.

```python
device = {
    "hostname": "R1",
    "port": "abc"
}

try:
    port = int(device["port"])
    print(port)
except KeyError:
    print("Port field is missing")
except ValueError:
    print("Invalid port number")
```

Output:

```text
Invalid port number
```

Python executes the first matching `except` block.

If multiple exception types should be handled in the same way, specify them in a tuple.

```python
try:
    port = int(device["port"])
    print(port)
except (KeyError, ValueError, TypeError):
    print("Missing or invalid port number")
```

---

## Accessing Exception Information

The `as` keyword can be used to assign the exception object to a variable.

```python
try:
    port = int("abc")
except ValueError as e:
    print(e)
```

Output:

```text
invalid literal for int() with base 10: 'abc'
```

The variable name `e` is commonly used, but any valid variable name can be specified.

Exception information can also be included in an f-string.

```python
try:
    port = int("abc")
except ValueError as e:
    print(f"Port conversion failed: {e}")
```

Output:

```text
Port conversion failed: invalid literal for int() with base 10: 'abc'
```

This is useful when displaying or logging information about automation failures.

---

## Catching General Exceptions

The `Exception` class is the base class of most ordinary Python exceptions.

It can be used to catch a broad range of exceptions.

```python
try:
    port = int("abc")
except Exception as e:
    print(f"An error occurred: {e}")
```

However, catching specific exception types is generally preferable because different failures might require different responses.

A general exception handler can unintentionally hide programming errors.

When combining specific and general exception handlers, place the specific handlers first.

```python
try:
    port = int(device["port"])
except KeyError:
    print("Port field is missing")
except ValueError:
    print("Invalid port number")
except Exception as e:
    print(f"Unexpected error: {e}")
```

A bare `except` statement catches all exceptions, including exceptions such as `KeyboardInterrupt`, which occurs when the user presses Ctrl+C.

```python
try:
    port = int("abc")
except:
    print("An error occurred")
```

Bare `except` statements should generally be avoided.

---

## else and finally

Two additional optional blocks can be used with exception handling.

- `else`: Executes if the `try` block completes normally without raising an exception.
- `finally`: Executes when leaving the `try`/`except` structure, regardless of whether an exception occurred or was handled.

### else

```python
try:
    port = int("443")
except ValueError:
    print("Invalid port number")
else:
    print(f"Port: {port}")
```

Output:

```text
Port: 443
```

The `else` block can contain operations that should only be performed if the operation in the `try` block succeeds.

Exceptions raised in the `else` block are not handled by the preceding `except` blocks.

### finally

```python
try:
    port = int("abc")
except ValueError:
    print("Invalid port number")
finally:
    print("Operation complete")
```

Output:

```text
Invalid port number
Operation complete
```

The `finally` block is commonly used for cleanup operations, such as closing network connections or releasing resources.

When working with files, a `with` statement automatically closes the file, so a separate `finally` block is generally unnecessary.

### Exception Handling Summary

| Block | Purpose |
|---|---|
| `try` | Execute code that might raise an exception |
| `except` | Handle a matching exception |
| `else` | Execute code if the `try` block completes normally |
| `finally` | Perform cleanup regardless of whether an exception occurs |

For CCIE EI, prioritize `try` and `except`.

---

## Raising Exceptions

The `raise` statement explicitly raises an exception.

For example:

```python
def validate_vlan(vlan):
    if not 1 <= vlan <= 4094:
        raise ValueError("VLAN ID must be between 1 and 4094")

    return vlan
```

The function can be called within a `try` block.

```python
try:
    vlan = validate_vlan(5000)
    print(vlan)
except ValueError as e:
    print(e)
```

Output:

```text
VLAN ID must be between 1 and 4094
```

This allows a function to indicate that an operation failed rather than returning an invalid result.

A `raise` statement without an argument can also be used inside an `except` block to re-raise the exception currently being handled.

```python
try:
    port = int("abc")
except ValueError:
    print("Port conversion failed")
    raise
```

In this example, the error message is displayed, but the exception continues to propagate.

---

## Exception Handling in Loops

Network automation scripts often perform the same operation on multiple devices.

If a failure occurs while processing one device, it might be desirable to continue processing the remaining devices.

To achieve this, place the `try`/`except` structure inside the loop.

```python
devices = [
    {"hostname": "R1", "port": "443"},
    {"hostname": "R2", "port": "abc"},
    {"hostname": "R3", "port": "830"}
]

for device in devices:
    hostname = device["hostname"]

    try:
        port = int(device["port"])
        print(f"{hostname}: Port {port}")
    except ValueError:
        print(f"{hostname}: Invalid port")
```

Output:

```text
R1: Port 443
R2: Invalid port
R3: Port 830
```

Although processing R2 fails, the script continues processing R3.

If additional statements in the current iteration should be skipped after an exception, use `continue` in the `except` block.

```python
for device in devices:
    hostname = device["hostname"]

    try:
        port = int(device["port"])
    except ValueError:
        print(f"{hostname}: Invalid port")
        continue

    print(f"Processing {hostname} on port {port}")
```

Output:

```text
Processing R1 on port 443
R2: Invalid port
Processing R3 on port 830
```

If the `try`/`except` structure is placed outside the loop instead, an exception can cause the entire loop to terminate.

---

## Exception Handling in Network Automation

### Reading Files

Attempting to open a nonexistent file in read mode raises a `FileNotFoundError`.

```python
try:
    with open("devices.txt", "r") as f:
        devices = f.read().splitlines()
except FileNotFoundError:
    print("Device inventory file not found")
else:
    for device in devices:
        print(f"Processing {device}")
```

In this example, device processing only occurs if the inventory file is successfully read.

### HTTP Requests

The `requests` package defines its own exception classes.

| Exception | Common Cause |
|---|---|
| `requests.exceptions.ConnectionError` | A connection could not be established or maintained |
| `requests.exceptions.Timeout` | A request timed out |
| `requests.exceptions.HTTPError` | An unsuccessful HTTP status was detected by `raise_for_status()` |
| `requests.exceptions.RequestException` | Base class for Requests-specific exceptions |

For example:

```python
import requests

url = "https://192.168.1.100/api/devices"

try:
    response = requests.get(url, timeout=5)
    response.raise_for_status()
except requests.exceptions.Timeout:
    print("Request timed out")
except requests.exceptions.ConnectionError:
    print("Connection failed")
except requests.exceptions.HTTPError as e:
    print(f"HTTP error: {e}")
except requests.exceptions.RequestException as e:
    print(f"Request failed: {e}")
else:
    print("Request successful")
```

An important distinction is that receiving an HTTP error status code, such as `401`, `404`, or `500`, does not normally cause `requests.get()` to raise an exception.

The `raise_for_status()` method raises an `HTTPError` if the response has a 4xx or 5xx status code.

The `timeout` argument limits how long Requests waits during connection and read operations. It is not necessarily a limit on the total request duration.

The `requests` package is covered in more detail in the subsequent programmability sections.

---

## Practice Exercises

### Exercise 1: Validate VLAN IDs

Given the following list:

```python
vlans = ["10", "20", "abc", "5000", "30"]
```

Write a script that performs the following tasks:

1. Iterate over the list.
2. Attempt to convert each VLAN ID to an integer.
3. Handle any `ValueError` exceptions.
4. Reject VLAN IDs outside the range 1 through 4094.
5. Continue processing the remaining VLAN IDs if an invalid value is encountered.

Expected output:

```text
VLAN 10: Valid
VLAN 20: Valid
VLAN abc: Invalid format
VLAN 5000: Out of range
VLAN 30: Valid
```

<details>
<summary>Show Solution</summary>

```python
vlans = ["10", "20", "abc", "5000", "30"]

for vlan in vlans:
    try:
        vlan_id = int(vlan)
    except ValueError:
        print(f"VLAN {vlan}: Invalid format")
        continue

    if 1 <= vlan_id <= 4094:
        print(f"VLAN {vlan_id}: Valid")
    else:
        print(f"VLAN {vlan_id}: Out of range")
```

</details>

### Exercise 2: Process an Incomplete Device Inventory

Given the following list of dictionaries:

```python
devices = [
    {"hostname": "R1", "address": "192.168.1.1"},
    {"hostname": "R2"},
    {"hostname": "R3", "address": "192.168.1.3"},
    {"hostname": "R4"},
    {"hostname": "R5", "address": "192.168.1.5"}
]
```

Write a script that performs the following tasks:

1. Iterate over the devices.
2. Attempt to access each device's address.
3. Handle any `KeyError` exceptions.
4. Display an appropriate error message if the address is missing.
5. Continue processing the remaining devices.
6. Display the total number of devices with missing addresses.

Expected output:

```text
R1: 192.168.1.1
R2: Address missing
R3: 192.168.1.3
R4: Address missing
R5: 192.168.1.5
Missing addresses: 2
```

<details>
<summary>Show Solution</summary>

```python
devices = [
    {"hostname": "R1", "address": "192.168.1.1"},
    {"hostname": "R2"},
    {"hostname": "R3", "address": "192.168.1.3"},
    {"hostname": "R4"},
    {"hostname": "R5", "address": "192.168.1.5"}
]

missing = 0

for device in devices:
    hostname = device["hostname"]

    try:
        address = device["address"]
    except KeyError:
        print(f"{hostname}: Address missing")
        missing += 1
        continue

    print(f"{hostname}: {address}")

print(f"Missing addresses: {missing}")
```

This particular problem could also be solved using the dictionary `get()` method or the `in` operator without exception handling.

</details>

---

## Key Concepts

- An unhandled exception can cause a script to terminate.
- `try` contains code that might raise an exception.
- `except` handles matching exceptions.
- When an exception occurs, the remaining statements in the `try` block are skipped.
- Multiple exception types can be handled using separate `except` blocks or a tuple of exception types.
- `except Exception as e` catches most ordinary exceptions and provides access to the exception object.
- Catching specific exception types is generally preferable.
- `else` executes if the `try` block completes normally.
- `finally` is used for cleanup regardless of whether an exception occurs.
- `raise` explicitly raises an exception.
- Exception handling inside a loop allows a script to continue processing other devices after a failure.
- The `requests` package defines its own exception types.
- `response.raise_for_status()` raises an `HTTPError` for 4xx and 5xx HTTP responses.

---

## References

- [Python Tutorial: Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html)
- [Python Built-in Exceptions](https://docs.python.org/3/library/exceptions.html)
- [Requests: Errors and Exceptions](https://requests.readthedocs.io/en/latest/user/quickstart/#errors-and-exceptions)