# Objects, Attributes, and Methods

Every value in Python is an **object**.

Strings, integers, lists, dictionaries, and values returned by external libraries are all objects.

An object has a type and can provide attributes and methods that allow information to be accessed or operations to be performed.

Understanding objects is particularly important when working with network automation libraries.

---

## Objects and Classes

A **class** defines a type of object, including its behavior and available attributes and methods.

An **instance** is an individual object of a particular class.

For example:

```python
hostname = "R1"
devices = ["R1", "R2", "R3"]
```

- `hostname` references an instance of the `str` class.
- `devices` references an instance of the `list` class.

The built-in `type()` function identifies the type (class) of an object.

```python
print(type(hostname))
print(type(devices))
```

Output:

```text
<class 'str'>
<class 'list'>
```

Python libraries can define additional classes beyond the built-in types.

For example, the `requests` library defines a `Response` class representing an HTTP response.

---

## Attributes

An **attribute** is a named value associated with an object.

Attributes are accessed using dot notation.

```python
object.attribute
```

For example, the standard-library `ipaddress` module provides classes representing IP addresses and networks.

```python
import ipaddress

network = ipaddress.ip_network("192.168.1.0/24")

print(network.network_address)
print(network.broadcast_address)
print(network.prefixlen)
print(network.num_addresses)
```

Output:

```text
192.168.1.0
192.168.1.255
24
256
```

The `network` object provides several attributes.

| Attribute | Description |
|---|---|
| `network_address` | Network address |
| `broadcast_address` | Broadcast address |
| `prefixlen` | Prefix length |
| `num_addresses` | Total number of addresses |

Attributes can themselves reference other objects.

For example:

```python
print(type(network.network_address))
print(type(network.prefixlen))
```

Output:

```text
<class 'ipaddress.IPv4Address'>
<class 'int'>
```

Accessing an attribute that does not exist raises an `AttributeError`.

---

## Methods

A **method** is a callable operation associated with an object.

Methods are called using dot notation followed by parentheses.

```python
object.method()
```

Arguments can be supplied inside the parentheses when required.

Many methods have already been introduced in previous pages.

```python
hostname = "r1"

print(hostname.upper())
```

Output:

```text
R1
```

The `upper()` method is provided by string objects.

Similarly, list objects provide methods such as `append()`.

```python
devices = ["R1", "R2"]

devices.append("R3")

print(devices)
```

Output:

```text
['R1', 'R2', 'R3']
```

Different methods behave differently.

- `upper()` returns a string without modifying the original string.
- `append()` modifies the list and returns `None`.

The documentation of a method specifies its arguments, behavior, and return value.

---

## Attributes vs. Methods

Methods are accessed as attributes, but must be called using parentheses to perform their operation.

In practice, it is useful to distinguish between ordinary data attributes and methods.

| Expression | Description |
|---|---|
| `network.prefixlen` | Access an attribute |
| `hostname.upper()` | Call a method |
| `devices.append("R3")` | Call a method with an argument |

For example:

```python
import ipaddress

network = ipaddress.ip_network("192.168.1.0/24")

print(network.prefixlen)
print(network.with_netmask)
```

Output:

```text
24
192.168.1.0/255.255.255.0
```

The `prefixlen` and `with_netmask` attributes are accessed without parentheses.

Attempting to call a noncallable attribute results in a `TypeError`.

```python
network.prefixlen()
```

Similarly, omitting parentheses when calling a method does not execute it.

```python
hostname = "r1"

print(hostname.upper)
```

This displays a representation of the method itself rather than the uppercase hostname.

To execute the method:

```python
print(hostname.upper())
```

Output:

```text
R1
```

---

## Functions vs. Methods

A function can be called independently of an object.

A method is associated with an object and is typically called using dot notation.

For example:

```python
hostname = "R1"

print(len(hostname))
print(hostname.lower())
```

Output:

```text
2
r1
```

- `len()` is a built-in function that accepts the string as an argument.
- `lower()` is a method provided by the string object.

Note that dot notation does not always indicate a method.

For example:

```python
import json

data = json.loads('{"hostname": "R1"}')
```

The `loads()` function is provided by the `json` module.

---

## Objects in Network Automation

### HTTP Response Objects

The `requests` library returns a `Response` object when an HTTP request receives a response.

For example:

```python
import requests

response = requests.get("https://example.com", timeout=5)
```

The response object provides attributes and methods for accessing and processing the HTTP response.

| Attribute or Method | Description |
|---|---|
| `response.status_code` | HTTP status code |
| `response.text` | Response body decoded as text |
| `response.headers` | Response headers |
| `response.content` | Response body as bytes |
| `response.json()` | Decode a JSON response body into Python objects |
| `response.raise_for_status()` | Raise an exception for a 4xx or 5xx status code |

For example:

```python
print(response.status_code)
```

Example output:

```text
200
```

If an API returns JSON data, the `json()` method can be used to decode it.

```python
data = response.json()
```

Note that this method should only be used when the response contains valid JSON data.

The resulting object might be a dictionary, list, or another Python data type, depending on the contents of the JSON response.

The `requests` library is covered in detail in the programmability section.

### Session Objects

The `requests` library also provides a `Session` class.

```python
import requests

session = requests.Session()
```

The resulting object provides methods for sending HTTP requests.

```python
response = session.get("https://example.com", timeout=5)

print(response.status_code)

session.close()
```

A session allows settings and cookies to be maintained across multiple HTTP requests.

Session objects are particularly relevant when interacting with APIs that use cookie-based authentication, such as the vManage API.

---

## Inspecting Objects

Python provides several built-in functions that are useful when working with unfamiliar objects.

| Function | Description |
|---|---|
| `type()` | Identify the type of an object |
| `dir()` | List available attribute and method names |
| `help()` | Display documentation |
| `isinstance()` | Check whether an object is an instance of a specified class |

### dir()

The `dir()` function is useful for discovering the attributes and methods provided by an object.

```python
import ipaddress

network = ipaddress.ip_network("192.168.1.0/24")

print(dir(network))
```

The resulting list includes names such as:

```text
broadcast_address
hosts
netmask
network_address
num_addresses
prefixlen
subnets
```

Many additional names are also displayed.

Names beginning and ending with double underscores, such as `__init__`, are generally associated with Python's internal protocols.

It is not necessary to memorize them for CCIE EI.

### help()

The `help()` function displays documentation for an object, function, class, or method.

```python
help(network)
```

Documentation for a specific method can also be displayed.

```python
help(network.hosts)
```

Notice that parentheses are not included after `hosts`.

The method itself is passed to `help()` rather than being executed.

Press `q` to exit the help display when a pager is used.

### isinstance()

The `isinstance()` function checks whether an object is an instance of a specified class or one of its subclasses.

```python
data = {"hostname": "R1"}

print(isinstance(data, dict))
print(isinstance(data, list))
```

Output:

```text
True
False
```

This is useful when processing structured data whose type might vary.

```python
if isinstance(data, dict):
    print(data.get("hostname"))
```

Output:

```text
R1
```

---

## Defining Classes

Python allows custom classes to be defined using the `class` keyword.

The following is a simple example of a class representing a network device.

```python
class Device:
    def __init__(self, hostname, address):
        self.hostname = hostname
        self.address = address

    def display(self):
        print(f"{self.hostname}: {self.address}")
```

Create two instances of the class:

```python
r1 = Device("R1", "192.168.1.1")
r2 = Device("R2", "192.168.1.2")
```

Access their attributes and call their methods:

```python
print(r1.hostname)
print(r2.address)

r1.display()
r2.display()
```

Output:

```text
R1
192.168.1.2
R1: 192.168.1.1
R2: 192.168.1.2
```

In this example:

- `class Device:` defines the class.
- `__init__()` initializes a newly created instance.
- `self` references the instance on which a method is called.
- `self.hostname` and `self.address` are instance attributes.
- `display()` is an instance method.
- `r1` and `r2` reference separate instances of the same class.

For CCIE EI, understanding how to use existing classes and objects is considerably more important than learning how to design custom classes.

Advanced object-oriented programming is outside the scope of this section.

---

## Practice Exercises

### Exercise 1: Extract IPv4 Network Information

Given the following list:

```python
prefixes = [
    "192.168.1.0/24",
    "10.1.1.0/30",
    "172.16.0.0/16"
]
```

Write a script that performs the following tasks:

1. Import the `ipaddress` module.
2. Iterate over the list of prefixes.
3. Convert each prefix into a network object using `ipaddress.ip_network()`.
4. Display the network address, subnet mask, broadcast address, and total number of addresses.

Expected output:

```text
Prefix: 192.168.1.0/24
Network: 192.168.1.0
Mask: 255.255.255.0
Broadcast: 192.168.1.255
Addresses: 256

Prefix: 10.1.1.0/30
Network: 10.1.1.0
Mask: 255.255.255.252
Broadcast: 10.1.1.3
Addresses: 4

Prefix: 172.16.0.0/16
Network: 172.16.0.0
Mask: 255.255.0.0
Broadcast: 172.16.255.255
Addresses: 65536
```

<details>
<summary>Show Solution</summary>

```python
import ipaddress

for prefix in prefixes:
    network = ipaddress.ip_network(prefix)

    print(f"Prefix: {network}")
    print(f"Network: {network.network_address}")
    print(f"Mask: {network.netmask}")
    print(f"Broadcast: {network.broadcast_address}")
    print(f"Addresses: {network.num_addresses}")
    print()
```

The network object provides attributes that can be accessed directly without manually calculating network information.

Use `dir(network)` and `help(network)` to explore the other available attributes and methods.

</details>

### Exercise 2: Verify IP Address Membership

Given the following variables:

```python
prefix = "192.168.1.0/24"

addresses = [
    "192.168.1.1",
    "192.168.2.1",
    "192.168.1.100",
    "10.1.1.1"
]
```

Write a script that performs the following tasks:

1. Convert the prefix into a network object using `ipaddress.ip_network()`.
2. Convert each address into an address object using `ipaddress.ip_address()`.
3. Use the `in` operator to determine whether each address belongs to the network.
4. Display the results.

Expected output:

```text
192.168.1.1: True
192.168.2.1: False
192.168.1.100: True
10.1.1.1: False
```

<details>
<summary>Show Solution</summary>

```python
import ipaddress

network = ipaddress.ip_network(prefix)

for address in addresses:
    ip = ipaddress.ip_address(address)

    print(f"{ip}: {ip in network}")
```

The `ipaddress` module provides objects that support network-specific operations.

Unlike ordinary strings, IP address and network objects can be used directly to perform subnet membership tests.

</details>

---

## Key Concepts

- Every value in Python is an object.
- A class defines a type of object.
- An instance is an individual object of a class.
- Attributes and methods are accessed using dot notation.
- Ordinary data attributes are accessed without parentheses.
- Methods are called using parentheses.
- Accessing a nonexistent attribute raises an `AttributeError`.
- `type()` identifies the type of an object.
- `dir()` lists attribute and method names.
- `help()` displays documentation.
- `isinstance()` checks whether an object is an instance of a specified class or one of its subclasses.
- Network automation libraries provide objects with specialized attributes and methods.
- For CCIE EI, prioritize using existing classes rather than defining custom classes.

---

## References

- [Python Tutorial: Classes](https://docs.python.org/3/tutorial/classes.html)
- [Python Standard Library: ipaddress](https://docs.python.org/3/library/ipaddress.html)
- [Python Built-in Functions](https://docs.python.org/3/library/functions.html)
- [Requests: Developer Interface](https://requests.readthedocs.io/en/latest/api/)