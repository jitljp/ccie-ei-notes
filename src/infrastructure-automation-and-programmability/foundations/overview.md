# Automation Foundations

Network automation and programmability enable network engineers to perform configuration, monitoring, verification, and troubleshooting tasks programmatically rather than relying exclusively on manual CLI interaction.

Although traditional network engineering skills remain essential, modern network engineers must also understand how to work with structured data, write scripts, interact with application programming interfaces (APIs), and automate operational tasks.

The Infrastructure Automation and Programmability section of the CCIE Enterprise Infrastructure blueprint builds upon these skills.

Unlike the other sections of this book, which assume a foundation in networking, this section assumes **no previous programming or automation experience**.

The objective is to develop the knowledge and practical skills required to complete CCIE EI automation tasks independently.

---

## Prerequisite Knowledge

This section assumes familiarity with traditional networking concepts, including:

- IPv4 and IPv6 addressing.
- Routing and switching.
- Cisco IOS XE configuration and verification.
- Network management protocols.
- Cisco SD-WAN and SD-Access fundamentals.

However, no previous experience with the following is required:

- Linux.
- Python or other programming languages.
- JSON, XML, or YAML.
- Configuration templates.
- HTTP-based APIs.
- Network automation tools.

These topics are introduced progressively throughout this section.

---

## Why Learn Network Automation?

Consider a network consisting of 100 routers. An engineer is required to perform the following tasks:

1. Retrieve the hostname and interface information from each router.
2. Identify interfaces that are operationally down.
3. Generate a report containing the results.
4. Apply configuration changes to selected devices.
5. Verify that the changes were successfully applied.

Using traditional CLI-based management, the engineer could manually connect to each device and execute the required commands.

Alternatively, an automation script could perform these tasks programmatically.

```text
          Manual Network Management

              Network Engineer
                     |
            Individual CLI Sessions
                     |
           +---------+---------+
           |         |         |
          R1        R2        R3 ... R100


          Automated Network Management

              Network Engineer
                     |
             Automation Script
                     |
           +---------+---------+
           |         |         |
          R1        R2        R3 ... R100
```

Network automation can provide several benefits:

- **Efficiency:** Reduce the time required to perform repetitive tasks.
- **Consistency:** Apply standardized configurations and procedures.
- **Scalability:** Manage large numbers of devices.
- **Repeatability:** Execute the same operational procedure multiple times.
- **Accuracy:** Reduce errors associated with repetitive manual operations.
- **Visibility:** Collect and analyze operational data from multiple devices.
- **Responsiveness:** Automatically respond to network events.

However, automation does not eliminate the need for networking knowledge.

An incorrectly written automation script can introduce configuration errors across many devices in a short period of time. Network engineers must understand both the automation mechanism and the network technologies being automated.

---

## Automation and Programmability Technologies

This section introduces several technologies used to automate and manage enterprise networks.

| Technology | Purpose |
|---|---|
| Linux | Provides an environment for executing scripts and automation tools |
| Python | Provides a programming language for implementing automation logic |
| JSON | Represents structured data |
| XML | Represents structured data using elements and attributes |
| YAML | Represents structured data in a human-readable format |
| Jinja | Generates text and configuration files from templates and input data |
| EEM | Automates tasks in response to events on Cisco network devices |
| Guest Shell | Provides a Linux execution environment on supported Cisco IOS XE devices |
| REST APIs | Provide programmatic access to applications and network controllers |
| Postman | Provides an interactive environment for constructing and testing API requests |
| YANG | Defines the structure and characteristics of modeled data |
| Model-driven telemetry | Provides subscription-based delivery of network data to collectors |
| gRPC | Provides a communication framework used by various network programmability technologies |

These technologies are often used together rather than independently.

For example, an automation script might:

1. Read device information from a YAML file.
2. Use Python to process the information.
3. Use Jinja to generate device configurations.
4. Submit configuration information to a network controller through an API.
5. Parse the JSON responses returned by the controller.
6. Verify that the intended configuration changes were successfully applied.

Each component performs a different function within the automation workflow.

---

## Learning Path

The topics in this section are organized so that each stage builds upon knowledge acquired in previous stages.

```text
        Automation Foundations
                  |
         Linux Fundamentals
                  |
         Python Fundamentals
                  |
      5.1 Data Encoding Formats
                  |
      5.2 Automation and Scripting
                  |
          5.3 Programmability
                  |
       Integrated Automation Labs
```

### Automation Foundations

The foundational topics introduce the environments, tools, and concepts used throughout the automation curriculum.

This includes:

- Network automation and programmability concepts.
- Setting up an automation lab environment.
- Operating a Linux command-line environment.
- Writing and troubleshooting Python scripts.

These foundational skills support the explicit automation objectives in the CCIE EI blueprint.

### Linux Fundamentals

Linux is commonly used as an execution environment for network automation tools.

Cisco IOS XE also provides a Linux environment called Guest Shell on supported platforms.

The Linux fundamentals section covers the practical skills required to work with these environments:

- Navigating the filesystem.
- Creating, editing, copying, and deleting files.
- Understanding basic file permissions.
- Installing software packages.
- Processing command output.
- Troubleshooting network connectivity.
- Executing scripts and applications.

The objective is not to become a Linux system administrator, but to become comfortable operating a Linux environment for network automation purposes.

### Python Fundamentals

Python is a general-purpose programming language widely used for network automation.

The Python fundamentals section introduces programming concepts from scratch using networking-related examples.

Topics include:

- Variables and data types.
- Strings, lists, and dictionaries.
- Nested data structures.
- Conditional statements and loops.
- Functions and modules.
- Reading and writing files.
- Exception handling.
- Regular expressions.
- Installing external Python packages.
- Debugging and troubleshooting scripts.

For example, the following Python script processes a collection of network devices:

```python
devices = ["R1", "R2", "R3"]

for device in devices:
    print(device)
```

Output:

```text
R1
R2
R3
```

Although this is a simple example, the same fundamental concept can be used to perform operations on hundreds of network devices.

The syntax and operation of this script will be explained in the Python fundamentals section.

### 5.1 Data Encoding Formats

Automation tools require mechanisms for representing and exchanging data.

This section introduces the data encoding formats and templating technology specified in the CCIE EI blueprint:

- **JSON:** JavaScript Object Notation.
- **XML:** Extensible Markup Language.
- **YAML:** YAML Ain't Markup Language.
- **Jinja:** A text templating engine.

The section covers both the syntax of these technologies and their practical use with Python.

By the end of this section, the reader should be able to interpret structured data, extract specific information, modify data, and generate network device configurations from templates.

### 5.2 Automation and Scripting

This section focuses on automation mechanisms available directly on Cisco IOS XE devices.

The two primary technologies are:

- **Embedded Event Manager (EEM):** Executes actions in response to specified events.
- **Guest Shell:** Provides a Linux environment in which applications and Python scripts can execute.

For example, EEM can detect the failure of a routing protocol adjacency and automatically execute diagnostic commands.

Guest Shell allows Python scripts to interact with IOS XE through Cisco-provided Python modules.

This section covers:

- EEM applet configuration.
- Event detectors and actions.
- EEM variables and conditional logic.
- Guest Shell configuration and operation.
- Executing IOS XE commands from Python.
- Applying IOS XE configuration from Python.
- Integrating Python scripts with EEM.

### 5.3 Programmability

This section focuses on programmatic interaction with network controllers and the collection of model-driven telemetry data.

Before introducing controller-specific APIs, the section explains the foundational concepts required to interact with HTTP-based APIs:

- HTTP requests and responses.
- REST architecture.
- HTTP methods and status codes.
- API authentication.
- API documentation.
- Python's `requests` library.
- Postman.

These skills are subsequently applied to:

- Cisco SD-WAN vManage APIs.
- Cisco DNA Center APIs.
- Model-driven telemetry using gRPC.

Cisco vManage is now known as Cisco Catalyst SD-WAN Manager, and Cisco DNA Center is now known as Cisco Catalyst Center. This book generally retains the product names used in the CCIE EI v1.1 blueprint.

NETCONF and RESTCONF are covered separately in [4.3.a (iii) RESTCONF, NETCONF](../../infrastructure-security-and-services/system-management/device-management/restconf-netconf/overview.md). Relevant concepts from that section will be revisited where necessary.

### Integrated Automation Labs

The final section combines the technologies introduced throughout the automation curriculum.

The labs require the reader to independently perform tasks such as:

- Processing network inventory data using Python.
- Generating IOS XE configurations using YAML and Jinja.
- Configuring event-driven EEM applets.
- Executing Python scripts within Guest Shell.
- Retrieving operational information through controller APIs.
- Applying configuration changes through controller APIs.
- Configuring and verifying model-driven telemetry.

The labs are intended to develop practical problem-solving skills rather than simply reinforce memorization of commands and syntax.

---

## On-Device vs. Off-Device Automation

Network automation can be performed directly on a network device or from an external system.

### On-Device Automation

On-device automation executes within the network device itself.

Examples include:

- EEM applets.
- Python scripts running within Guest Shell.

```text
+----------------------------------+
|             IOS XE               |
|                                  |
|   +--------+    +------------+   |
|   |  EEM   |    | Guest Shell|   |
|   | Applet |    |   Python   |   |
|   +--------+    +------------+   |
|        |              |          |
|        +------+-------+          |
|               |                  |
|          IOS XE CLI              |
|                                  |
+----------------------------------+
```

On-device automation is particularly useful for responding to local network events without requiring an external automation server.

### Off-Device Automation

Off-device automation executes on a system external to the managed network devices.

Examples include:

- A Python script running on a Linux workstation.
- An application interacting with the vManage API.
- A script interacting with the DNA Center API.
- An external application accessing devices through NETCONF or RESTCONF.

```text
+-----------------------+
|    Automation Host    |
|                       |
|    Python / Tools     |
+-----------+-----------+
            |
            | Management Network
            |
   +--------+--------+
   |        |        |
  R1       R2    Controller
```

Off-device automation is particularly useful for centralized management, collecting information from multiple devices, and coordinating network-wide operations.

| Characteristic | On-Device Automation | Off-Device Automation |
|---|---|---|
| Execution location | Network device | External system |
| Common technologies | EEM, Guest Shell | Python, REST APIs, NETCONF, RESTCONF |
| Typical scope | Individual device | Multiple devices or controllers |
| External connectivity | Not always required | Usually required |
| Common use cases | Local event handling and troubleshooting | Centralized monitoring and configuration |

Both approaches are covered in the CCIE EI automation curriculum.

---

## Lab Environment

The examples and exercises in this section use several types of systems.

| Component | Purpose |
|---|---|
| Linux automation host | Python development and off-device automation |
| Cisco IOS XE devices | EEM, Guest Shell, and model-driven telemetry |
| Cisco SD-WAN environment | vManage API exercises |
| Cisco DNA Center environment | DNA Center API exercises |
| Telemetry collector | Receiving and inspecting streamed telemetry data |
| Postman | Interactive API testing |
| Text editor or IDE | Writing and editing scripts and templates |

Not every component is required at the beginning of the course.

Linux, Python, data encoding, and templating exercises can initially be completed without connecting to any network devices.

Additional components are introduced as they become necessary.

The initial lab environment is covered in [Automation Lab Environment and Tool Setup](lab-environment.md).

---

## How to Study Automation

Automation is a practical skill that cannot be developed through reading and memorization alone.

When studying the examples in this section:

1. Read the explanation and understand the purpose of the example.
2. Enter the commands or write the script yourself.
3. Execute the example and examine its output.
4. Modify the example to perform a different task.
5. Investigate any errors that occur.
6. Attempt the practice exercises without referring to the solutions.

For example, after learning how to retrieve information about network devices through an API, try modifying the script to:

- Display only selected devices.
- Extract different fields from the response.
- Filter devices based on their operational state.
- Save the results to a file.
- Handle unsuccessful API requests.

This approach develops the ability to adapt existing knowledge to unfamiliar tasks.

### Reading Documentation

An important automation skill is the ability to interpret technical documentation.

It is impractical to memorize every Python function, API endpoint, request parameter, and response field.

Instead, the reader should become comfortable using:

- Python documentation.
- Python module documentation.
- Cisco configuration guides.
- Cisco command references.
- API documentation.
- YANG data models.
- Built-in help mechanisms.

However, documentation should supplement foundational knowledge rather than replace it. Basic programming constructs and commonly used automation operations should become familiar enough to use without constantly consulting references.

The resources available during the CCIE lab exam may also differ from those available during normal study. Practice should therefore include completing tasks without unrestricted Internet access.

---

## Safe Automation Practices

Automation can amplify both correct and incorrect operations.

A script that performs an incorrect configuration change on one device might cause a localized problem. The same script applied to hundreds of devices could cause a widespread outage.

The following practices should be followed throughout the automation exercises:

- Understand the intended operation before executing a script.
- Test scripts in an isolated lab environment.
- Begin with read-only operations when learning a new API.
- Inspect generated configurations before applying them.
- Back up existing configurations before making significant changes.
- Limit the initial scope of configuration changes.
- Verify the results of automated operations.
- Handle errors rather than assuming every operation succeeds.
- Avoid embedding real credentials in scripts or configuration files shared with others.
- Understand how to reverse unintended configuration changes.

These practices are applicable to both CCIE lab tasks and real-world network operations.

---

## Learning Objectives

After completing this section, the reader should be able to:

- Operate a Linux command-line environment.
- Write, execute, and troubleshoot Python scripts.
- Process strings and nested data structures.
- Read and write JSON, XML, and YAML data.
- Generate network device configurations using Jinja templates.
- Configure and troubleshoot EEM applets.
- Configure and operate Cisco IOS XE Guest Shell.
- Execute IOS XE commands using Python.
- Integrate Python scripts with EEM.
- Interpret HTTP requests, responses, and API documentation.
- Interact with REST APIs using Python and Postman.
- Authenticate to Cisco network controller APIs.
- Retrieve operational information through vManage APIs.
- Perform configuration operations through vManage APIs.
- Interact with DNA Center APIs.
- Configure and verify on-change model-driven telemetry using gRPC.
- Independently troubleshoot automation scripts and configurations.

The objective is not to become a professional software developer. It is to develop the programming and automation skills required of a CCIE Enterprise Infrastructure engineer.

---

## Key Concepts

- Network automation reduces the manual effort required to configure, monitor, verify, and troubleshoot networks.
- Automation does not replace traditional networking knowledge.
- Linux provides an execution environment for many network automation tools.
- Python provides the programming logic used to implement automation workflows.
- JSON, XML, and YAML represent structured data.
- Jinja generates text and configurations from templates and input data.
- EEM and Guest Shell enable on-device automation.
- External scripts and controller APIs enable off-device automation.
- Model-driven telemetry enables subscription-based delivery of network data.
- Practical exercises and independent problem-solving are essential for developing automation skills.
- Automation scripts must be tested and their results verified to avoid unintended network changes.