# pip and Virtual Environments

Python's standard library provides many useful modules, but some network automation tasks require third-party packages.

**pip** is Python's package installer.

A **virtual environment** is an isolated Python environment that allows packages to be installed independently of other Python environments on the same system.

---

## pip

Verify that pip is available:

```bash
python3 -m pip --version
```

Example output:

```text
pip 23.0.1 from /usr/lib/python3/dist-packages/pip (python 3.11)
```

Using `python3 -m pip` rather than simply `pip` ensures that pip is executed using the specified Python interpreter.

The `-m` option instructs Python to execute a module as a program.

---

## Installing Packages

Use `pip install` to install a Python package.

```bash
python3 -m pip install requests
```

Multiple packages can be installed using a single command.

```bash
python3 -m pip install requests PyYAML Jinja2
```

These packages are particularly relevant to CCIE EI:

| Package | Import Name | Purpose |
|---|---|---|
| Requests | `requests` | HTTP requests and REST APIs |
| PyYAML | `yaml` | YAML processing |
| Jinja2 | `jinja2` | Template rendering |

Note that a package's installation name and import name are not necessarily identical.

Package installation typically requires Internet connectivity or access to a local package source.

Do not assume that additional packages can be downloaded during the CCIE lab exam.

---

## Verifying Installed Packages

Display the packages installed in the current Python environment:

```bash
python3 -m pip list
```

Display information about a specific package:

```bash
python3 -m pip show requests
```

Verify that a package can be imported:

```bash
python3 -c "import requests"
```

Display its version, if it provides a `__version__` attribute:

```bash
python3 -c "import requests; print(requests.__version__)"
```

These commands are particularly useful when working with a preconfigured automation environment, such as the CCIE EI Host VM.

---

## Upgrading and Uninstalling Packages

Upgrade an installed package:

```bash
python3 -m pip install --upgrade requests
```

Uninstall a package:

```bash
python3 -m pip uninstall requests
```

Avoid unnecessarily upgrading or uninstalling packages in a preconfigured lab environment.

Scripts may depend on specific package versions.

---

## Virtual Environments

A Python virtual environment provides an isolated environment with its own installed packages.

For example, two projects can use different versions of the same package without interfering with each other.

Python's standard-library `venv` module can be used to create virtual environments.

### Creating a Virtual Environment

Create a virtual environment in a directory named `.venv`:

```bash
python3 -m venv .venv
```

The `.venv` directory contains a Python environment and its associated files.

On Debian-based Linux distributions, the `python3-venv` operating system package may need to be installed first.

```bash
sudo apt install python3-venv
```

### Activating a Virtual Environment

On Linux, activate the virtual environment:

```bash
source .venv/bin/activate
```

The shell prompt typically changes to indicate that the virtual environment is active.

```text
(.venv) user@host:~$
```

Activation modifies the shell's `PATH` so that commands such as `python` and `pip` use the virtual environment.

Verify the Python interpreter being used:

```bash
which python
```

Example output:

```text
/home/user/.venv/bin/python
```

### Installing Packages in a Virtual Environment

After activating the virtual environment, install packages normally.

```bash
python -m pip install requests
```

The package is installed within the virtual environment rather than the system Python environment.

By default, a virtual environment does not have access to third-party packages installed in the system Python environment.

### Deactivating a Virtual Environment

Deactivate the virtual environment:

```bash
deactivate
```

This restores the shell's previous environment.

Deactivation does not delete the virtual environment or its installed packages.

The virtual environment can be activated again later.

---

## Externally Managed Python Environments

Some Linux distributions prevent pip from installing packages directly into the system Python environment.

An attempted installation might produce the following error:

```text
error: externally-managed-environment
```

This restriction helps prevent conflicts between packages managed by pip and packages managed by the operating system.

A virtual environment is the preferred solution.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install requests
```

Do not unnecessarily bypass this protection or use `sudo pip install`.

---

## Troubleshooting Package Availability

Consider the following error:

```text
ModuleNotFoundError: No module named 'requests'
```

The package might not be installed, or the script might be using a different Python environment from the one in which the package was installed.

Verify the interpreter:

```bash
which python3
```

Verify the associated pip installation:

```bash
python3 -m pip --version
```

Check whether the package is installed:

```bash
python3 -m pip show requests
```

Verify that the interpreter can import it:

```bash
python3 -c "import requests"
```

Using the same Python interpreter for package installation and script execution helps prevent environment-related problems.

---

## Command Reference

| Task | Command |
|---|---|
| Verify pip | `python3 -m pip --version` |
| List installed packages | `python3 -m pip list` |
| Display package information | `python3 -m pip show <package>` |
| Install a package | `python3 -m pip install <package>` |
| Upgrade a package | `python3 -m pip install --upgrade <package>` |
| Uninstall a package | `python3 -m pip uninstall <package>` |
| Verify an import | `python3 -c "import <module>"` |
| Create a virtual environment | `python3 -m venv .venv` |
| Activate a virtual environment | `source .venv/bin/activate` |
| Deactivate a virtual environment | `deactivate` |

---

## Practice Exercise

### Exercise 1: Verify the Python Environment

Perform the following tasks on the CCIE EI Host VM:

1. Verify the Python version.
2. Verify the pip version.
3. Display all installed Python packages.
4. Display information about the `requests` package.
5. Verify that Requests, PyYAML, and Jinja2 can be imported.
6. Display the installed versions of these three packages.

Do not install or upgrade any packages during this exercise.

<details>
<summary>Show Solution</summary>

```bash
python3 --version
python3 -m pip --version
python3 -m pip list
python3 -m pip show requests

python3 -c "import requests"
python3 -c "import yaml"
python3 -c "import jinja2"

python3 -c "import requests; print(requests.__version__)"
python3 -c "import yaml; print(yaml.__version__)"
python3 -c "import jinja2; print(jinja2.__version__)"
```

If an import fails, verify whether the corresponding package is installed in the current Python environment.

</details>

---

## Key Concepts

- pip is Python's package installer.
- `python3 -m pip` executes pip using the specified Python interpreter.
- A package's installation name can differ from its import name.
- A virtual environment isolates installed Python packages.
- Activating a virtual environment modifies the shell's `PATH`.
- Deactivating a virtual environment does not delete it.
- Package installation and script execution should use the same Python environment.
- Verify which packages are already available before attempting to install additional packages.

---

## References

- [Python Tutorial: Virtual Environments and Packages](https://docs.python.org/3/tutorial/venv.html)
- [pip Documentation](https://pip.pypa.io/en/stable/)
- [Python Standard Library: venv](https://docs.python.org/3/library/venv.html)