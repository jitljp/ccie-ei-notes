# Python Syntax, Indentation, and Comments

**Syntax** refers to the rules that define how code must be written in a programming language.

Python uses relatively simple, readable syntax. However, code must follow certain rules to be interpreted correctly.

This page introduces the fundamental syntax rules used throughout the subsequent Python tutorials.

---

## Statements and Expressions

A **statement** is an instruction that performs an action.

For example, the following assignment statement assigns a value to a variable:

```python
hostname = "R1"
```

An **expression** is a piece of code that evaluates to a value.

For example:

```python
10 + 20
```

This expression evaluates to `30`.

Expressions can be used within statements:

```python
total = 10 + 20
```

The expression `10 + 20` is evaluated, and the resulting value is assigned to the variable `total`.

---

## The print() Function

The built-in `print()` function displays information.

For example:

```python
print("Hello, world!")
```

Output:

```text
Hello, world!
```

The `print()` function can display literal values:

```python
print(100)
print("R1")
```

Output:

```text
100
R1
```

It can also display the values of variables and expressions:

```python
hostname = "R1"

print(hostname)
print(10 + 20)
```

Output:

```text
R1
30
```

Multiple values can be passed to `print()` by separating them with commas:

```python
hostname = "R1"
address = "192.168.1.1"

print(hostname, address)
```

Output:

```text
R1 192.168.1.1
```

By default, `print()` separates multiple values with a space and ends its output with a newline.

The `sep` argument modifies the separator:

```python
print("R1", "R2", "R3", sep=", ")
```

Output:

```text
R1, R2, R3
```

The `end` argument modifies what is displayed at the end of the output:

```python
print("R1", end=" ")
print("R2")
```

Output:

```text
R1 R2
```

The `print()` function is used extensively throughout this section to display values, inspect data structures, and verify script behavior.

---

## Case Sensitivity

Python is **case-sensitive**.

For example, the following are three distinct variables:

```python
hostname = "R1"
Hostname = "R2"
HOSTNAME = "R3"

print(hostname)
print(Hostname)
print(HOSTNAME)
```

Output:

```text
R1
R2
R3
```

Python keywords and built-in function names are also case-sensitive.

Correct:

```python
print("R1")
```

Incorrect:

```python
Print("R1")
```

The second example results in a `NameError` because `Print` is not defined.

---

## Lines and Statements

Python statements are normally written on separate lines.

```python
hostname = "R1"
address = "192.168.1.1"
print(hostname)
print(address)
```

Unlike some programming languages, Python does not require a semicolon at the end of each statement.

Multiple simple statements can be written on the same line by separating them with semicolons:

```python
hostname = "R1"; print(hostname)
```

However, this is generally discouraged because it reduces readability.

Write each statement on a separate line instead.

### Blank Lines

Blank lines can be used to separate related sections of code.

```python
hostname = "R1"
address = "192.168.1.1"

print(hostname)
print(address)
```

Blank lines generally do not affect script execution.

They are used to improve readability and organize code.

---

## Indentation

One of the most important characteristics of Python syntax is its use of **indentation** to define blocks of code.

Many programming languages use braces (`{}`) to define code blocks.

Python instead uses leading whitespace.

Consider the following example:

```python
status = "down"

if status == "down":
    print("Interface is down")
    print("Troubleshooting required")

print("Check completed")
```

Output:

```text
Interface is down
Troubleshooting required
Check completed
```

The `if` statement introduces a block of code.

The two indented statements belong to the `if` block.

The final statement is not indented and therefore does not belong to the block.

```text
if status == "down":
    print("Interface is down")          ┐
    print("Troubleshooting required")   ┘ if block

print("Check completed")                  Outside if block
```

If the value of `status` is changed to `"up"`:

```python
status = "up"

if status == "down":
    print("Interface is down")
    print("Troubleshooting required")

print("Check completed")
```

Output:

```text
Check completed
```

The indented statements are skipped because the condition is false.

The final statement executes regardless of the condition.

Indentation is therefore part of Python syntax, not merely a formatting preference.

Conditional statements are covered in detail later in this section.

### Indentation Levels

The standard Python convention is to use **four spaces per indentation level**.

```python
if condition:
    statement
```

Python does not strictly require four spaces. However, statements belonging to the same block must be indented consistently.

Blocks can also be nested within other blocks.

```python
devices = ["R1", "R2", "R3"]

for device in devices:
    print(device)

    if device == "R2":
        print("Target device")
```

Output:

```text
R1
R2
Target device
R3
```

The indentation levels are:

| Indentation | Code |
|---|---|
| 0 spaces | Variable assignment and `for` statement |
| 4 spaces | Statements within the `for` block |
| 8 spaces | Statement within the nested `if` block |

Each additional indentation level identifies a nested block of code.

### Colons and Code Blocks

Several Python constructs introduce a code block using a colon (`:`).

Examples include:

```python
if condition:
    statement
```

```python
for item in items:
    statement
```

```python
while condition:
    statement
```

```python
def function_name():
    statement
```

In these examples, the colon is followed by an indented block of code.

Each construct is covered individually later in this section.

### Spaces vs. Tabs

Python supports indentation using spaces or tabs.

However, mixing tabs and spaces can result in indentation errors.

The recommended practice is to:

- Use spaces for indentation.
- Use four spaces per indentation level.
- Configure the text editor to insert spaces when the Tab key is pressed.

This avoids problems when editing scripts using different text editors.

### Empty Code Blocks

Python does not allow a required code block to be empty.

For example, the following is invalid:

```python
if status == "down":
```

The `pass` statement can be used as a placeholder:

```python
if status == "down":
    pass
```

`pass` performs no action.

It is useful when creating a code structure that will be implemented later.

---

## Line Continuation

Long statements can be split across multiple lines to improve readability.

### Implicit Line Continuation

Python allows statements to span multiple lines within:

- Parentheses (`()`)
- Square brackets (`[]`)
- Curly braces (`{}`)

For example:

```python
devices = [
    "R1",
    "R2",
    "R3"
]
```

The following is another example:

```python
router = {
    "hostname": "R1",
    "address": "192.168.1.1",
    "platform": "IOS XE"
}
```

Function calls can also span multiple lines:

```python
print(
    "R1",
    "192.168.1.1",
    "IOS XE"
)
```

Python recognizes that these statements are incomplete until the corresponding closing character is encountered.

This is called **implicit line continuation**.

It is particularly useful when working with large lists, dictionaries, and API requests.

### Explicit Line Continuation

A backslash (`\`) at the end of a line explicitly indicates that the statement continues on the next line.

```python
total = 10 + 20 + \
        30 + 40
```

However, implicit line continuation using parentheses is generally preferable:

```python
total = (
    10 + 20 +
    30 + 40
)
```

---

## Comments

A **comment** is text within source code that is not executed as a Python instruction.

Comments are used to explain code, document its purpose, and provide information to anyone reading the script.

### Single-Line Comments

Python comments begin with the hash character (`#`) and continue to the end of the line.

```python
# Define the router hostname
hostname = "R1"

# Display the hostname
print(hostname)
```

Output:

```text
R1
```

The comments do not affect the output.

### Inline Comments

A comment can also appear after a statement on the same line.

```python
hostname = "R1"  # Router hostname
port = 443       # HTTPS port
```

Everything following the `#` is treated as a comment, provided the `#` is not part of a string.

For example:

```python
print("R1#")
```

Output:

```text
R1#
```

The hash character is part of the string and is therefore not interpreted as the beginning of a comment.

### Multiline Comments

Python does not have a dedicated multiline comment syntax.

To write a multiline comment, prefix each line with `#`.

```python
# This script retrieves interface information
# from a network device and identifies
# interfaces that are operationally down.
```

### Triple-Quoted Strings and Docstrings

Triple quotes can be used to create strings that span multiple lines:

```python
message = """Router: R1
Address: 192.168.1.1
Platform: IOS XE"""

print(message)
```

Output:

```text
Router: R1
Address: 192.168.1.1
Platform: IOS XE
```

Triple-quoted strings are sometimes used as a substitute for multiline comments.

However, they are strings, not comments.

A string appearing as the first statement of a module, function, or class can serve as a **docstring** (documentation string).

For example:

```python
def check_device():
    """Perform basic device verification."""
    print("Checking device")
```

The docstring describes the purpose of the function.

Functions are covered later in this section.

---

## Python Keywords

Python reserves certain words that have special meanings within the language.

These are called **keywords**.

Some common Python keywords include:

| Keyword | Purpose |
|---|---|
| `if` | Conditional execution |
| `elif` | Additional condition |
| `else` | Alternative execution block |
| `for` | Iteration |
| `while` | Repeated conditional execution |
| `break` | Exit a loop |
| `continue` | Skip to the next loop iteration |
| `def` | Define a function |
| `return` | Return from a function |
| `import` | Import a module |
| `from` | Import from a module |
| `try` | Introduce an exception-handling block |
| `except` | Handle an exception |
| `with` | Manage a context, such as an open file |
| `pass` | Perform no action |
| `and` | Logical AND |
| `or` | Logical OR |
| `not` | Logical negation |
| `in` | Membership testing or iteration |
| `True` | Boolean true value |
| `False` | Boolean false value |
| `None` | Represents the absence of a value |

Keywords cannot be used as ordinary variable names.

For example, the following is invalid:

```python
if = "R1"
```

It is not necessary to memorize every Python keyword.

The relevant keywords are introduced throughout the subsequent tutorials.

---

## Common Syntax Errors

### Missing Parenthesis

Incorrect:

```python
print("R1"
```

Correct:

```python
print("R1")
```

### Missing Quotation Mark

Incorrect:

```python
hostname = "R1
```

Correct:

```python
hostname = "R1"
```

### Missing Colon

Incorrect:

```python
if status == "down"
    print("Interface is down")
```

Correct:

```python
if status == "down":
    print("Interface is down")
```

### Missing Indentation

Incorrect:

```python
if status == "down":
print("Interface is down")
```

Correct:

```python
if status == "down":
    print("Interface is down")
```

### Inconsistent Indentation

Incorrect:

```python
if status == "down":
    print("Interface is down")
  print("Troubleshooting required")
```

Correct:

```python
if status == "down":
    print("Interface is down")
    print("Troubleshooting required")
```

### Common Error Types

| Error | Description |
|---|---|
| `SyntaxError` | Code violates Python syntax rules |
| `IndentationError` | Incorrect or inconsistent indentation |
| `TabError` | Inconsistent use of tabs and spaces for indentation |
| `NameError` | A referenced name is not defined |

`IndentationError` is a subclass of `SyntaxError`, and `TabError` is a subclass of `IndentationError`.

Unlike the other errors in this table, `NameError` normally occurs during execution rather than during syntax parsing.

When Python reports an error, examine the reported line and the preceding lines.

For example, a missing closing parenthesis on one line might cause Python to report a syntax error on a subsequent line.

Python error handling and debugging are covered in more detail later in this section.

---

## Practice Exercises

### Exercise 1: Display Information

Write a Python script that produces the following output:

```text
Hostname: R1
Management IP: 192.168.1.1
Platform: IOS XE
```

Include a comment describing the purpose of the script.

<details>
<summary>Show Solution</summary>

```python
# Display device information
print("Hostname: R1")
print("Management IP: 192.168.1.1")
print("Platform: IOS XE")
```

</details>

### Exercise 2: Case Sensitivity

Determine the output of the following script:

```python
hostname = "R1"
HOSTNAME = "R2"

print(hostname)
print(HOSTNAME)
```

<details>
<summary>Show Solution</summary>

```text
R1
R2
```

Python is case-sensitive, so `hostname` and `HOSTNAME` are distinct variables.

</details>

### Exercise 3: Indentation

Determine the output of the following script:

```python
status = "up"

if status == "down":
    print("Interface failure")

print("Verification completed")
```

<details>
<summary>Show Solution</summary>

```text
Verification completed
```

The condition is false, so the indented statement is skipped.

The final statement is outside the `if` block and executes regardless of the condition.

</details>

### Exercise 4: Correct Syntax Errors

Identify and correct the errors in the following script:

```python
hostname = "R1
status = "down"

if status == "down"
print(hostname)
    print("Interface is down")
```

<details>
<summary>Show Solution</summary>

```python
hostname = "R1"
status = "down"

if status == "down":
    print(hostname)
    print("Interface is down")
```

Output:

```text
R1
Interface is down
```

Three corrections are required:

1. Add the missing closing quotation mark.
2. Add the missing colon after the `if` condition.
3. Correct the indentation of `print(hostname)`.

</details>

### Exercise 5: Comments

Modify the following script so that it displays only `R1` and `R3`, without deleting any statements.

```python
print("R1")
print("R2")
print("R3")
```

<details>
<summary>Show Solution</summary>

```python
print("R1")
# print("R2")
print("R3")
```

Output:

```text
R1
R3
```

Commenting out a statement prevents it from being executed.

This technique is useful when testing and troubleshooting scripts.

</details>

---

## Key Concepts

- Python is case-sensitive.
- Statements perform actions, while expressions evaluate to values.
- The built-in `print()` function displays information.
- Python does not require semicolons at the end of statements.
- Python uses indentation to define blocks of code.
- Four spaces per indentation level is the standard convention.
- Avoid mixing tabs and spaces for indentation.
- Code blocks are commonly introduced using a colon.
- The `pass` statement performs no action and can serve as a placeholder.
- Statements can span multiple lines within parentheses, square brackets, and curly braces.
- Comments begin with `#` and continue to the end of the line.
- Python does not have a dedicated multiline comment syntax.
- Triple-quoted strings are not comments.
- Python keywords cannot be used as ordinary variable names.

---

## References

- [Python Tutorial: An Informal Introduction to Python](https://docs.python.org/3/tutorial/introduction.html)
- [Python Language Reference: Lexical Analysis](https://docs.python.org/3/reference/lexical_analysis.html)
- [PEP 8: Style Guide for Python Code](https://peps.python.org/pep-0008/)