# Linux Networking and Troubleshooting Tools

A Linux automation workstation requires network connectivity to the devices and controllers it manages.

This page introduces the basic Linux networking commands useful for CCIE EI automation tasks:

- Displaying and configuring IP addresses.
- Displaying and configuring routes.
- Verifying network connectivity.
- Troubleshooting DNS resolution.
- Verifying access to management services.

Advanced Linux networking and system administration are outside the scope of this curriculum.

---

## ip

The `ip` command is the primary networking configuration and verification utility on modern Linux systems.

It provides functionality similar to various Cisco IOS XE configuration and show commands.

| Command | Purpose |
|---|---|
| `ip address` | Display and configure IP addresses |
| `ip link` | Display and configure network interfaces |
| `ip route` | Display and configure routes |
| `ip neigh` | Display and manage the neighbor table |

The `ip` command supports abbreviated syntax.

For example:

```bash
ip address
ip addr
ip a
```

These three commands are equivalent.

---

## Displaying IP Addresses

Display the IP addresses assigned to network interfaces:

```bash
ip address
```

Example output:

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536
    inet 127.0.0.1/8 scope host lo
    inet6 ::1/128 scope host

2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    link/ether 00:50:56:12:34:56
    inet 192.0.2.100/24 scope global eth0
```

| Field | Meaning |
|---|---|
| `lo` | Loopback interface |
| `eth0` | Ethernet interface |
| `UP` | Interface is administratively enabled |
| `LOWER_UP` | Lower-layer connectivity is available |
| `link/ether` | Ethernet MAC address |
| `inet` | IPv4 address |
| `inet6` | IPv6 address |

Interface names vary depending on the Linux environment. Common examples include `eth0`, `ens3`, and `enp0s3`.

### Brief Output

The `-br` (brief) option provides more concise output:

```bash
ip -br address
```

Example output:

```text
lo       UNKNOWN    127.0.0.1/8 ::1/128
eth0     UP         192.0.2.100/24
```

This is conceptually similar to `show ip interface brief` on Cisco IOS XE.

### Displaying a Specific Interface

```bash
ip address show dev eth0
```

### Displaying Only IPv4 or IPv6 Addresses

Display IPv4 addresses:

```bash
ip -4 address
```

Display IPv6 addresses:

```bash
ip -6 address
```

---

## Configuring Network Interfaces

The following examples use the basic topology introduced in [Automation Lab Environment and Tool Setup](../lab-environment.md).

```text
                  192.0.2.0/24

    192.0.2.100                 192.0.2.1
         HOST -------- SW1 -------- R1
         eth0                       G1
```

Modifying network interfaces normally requires administrative privileges.

### Enabling an Interface

```bash
sudo ip link set dev eth0 up
```

This is conceptually equivalent to the Cisco IOS XE `no shutdown` command.

### Disabling an Interface

```bash
sudo ip link set dev eth0 down
```

This is conceptually equivalent to the Cisco IOS XE `shutdown` command.

Be careful when disabling an interface through which you are remotely accessing the Linux system.

### Assigning an IP Address

Assign an IPv4 address to `eth0`:

```bash
sudo ip address add 192.0.2.100/24 dev eth0
```

Linux uses prefix-length notation rather than dotted-decimal subnet masks with this command.

Verify:

```bash
ip -br address
```

Example output:

```text
lo       UNKNOWN    127.0.0.1/8 ::1/128
eth0     UP         192.0.2.100/24
```

The `ip address add` command adds an IP address without removing existing addresses.

Multiple IP addresses can be assigned to a single Linux network interface.

### Removing an IP Address

```bash
sudo ip address del 192.0.2.100/24 dev eth0
```

### Removing All IPv4 Addresses

To remove all IPv4 addresses from an interface:

```bash
sudo ip -4 address flush dev eth0
```

Use this command carefully because it can disrupt existing connectivity.

### Temporary Configuration

IP addresses and interface settings configured directly using the `ip` command are not normally persistent across reboots.

Persistent network configuration depends on the Linux distribution and its network management software.

Temporary configuration is generally sufficient for the automation labs in this curriculum.

---

## Displaying the Routing Table

Display the IPv4 routing table:

```bash
ip route
```

Example output:

```text
default via 192.0.2.1 dev eth0
192.0.2.0/24 dev eth0 proto kernel scope link src 192.0.2.100
```

The routing table contains:

- A default route via `192.0.2.1`.
- A directly connected route to `192.0.2.0/24`.

Display the IPv6 routing table:

```bash
ip -6 route
```

### Route Lookup

The `ip route get` command displays the routing decision for a particular destination.

```bash
ip route get 198.51.100.1
```

Example output:

```text
198.51.100.1 via 192.0.2.1 dev eth0 src 192.0.2.100
```

This identifies the next hop, outgoing interface, and selected source IP address.

It is useful for troubleshooting connectivity from hosts with multiple interfaces.

---

## Configuring Routes

### Default Route

Configure a default route via R1:

```bash
sudo ip route add default via 192.0.2.1
```

Verify:

```bash
ip route
```

Example output:

```text
default via 192.0.2.1 dev eth0
192.0.2.0/24 dev eth0 proto kernel scope link src 192.0.2.100
```

The next-hop IP address must normally be directly reachable.

If a default route already exists, it can be added or replaced using:

```bash
sudo ip route replace default via 192.0.2.1
```

### Specific Static Route

Configure a static route to `198.51.100.0/24`:

```bash
sudo ip route add 198.51.100.0/24 via 192.0.2.1
```

### Removing Routes

Remove the static route:

```bash
sudo ip route del 198.51.100.0/24 via 192.0.2.1
```

Remove the default route:

```bash
sudo ip route del default via 192.0.2.1
```

Like IP addresses configured using the `ip` command, these routes are not normally persistent across reboots.

---

## Displaying the Neighbor Table

The `ip neigh` command displays the neighbor table.

```bash
ip neigh
```

Example output:

```text
192.0.2.1 dev eth0 lladdr 00:11:22:33:44:55 REACHABLE
```

For IPv4, the neighbor table contains ARP information.

For IPv6, it contains IPv6 Neighbor Discovery information.

Common neighbor states include:

| State | Meaning |
|---|---|
| `REACHABLE` | Neighbor reachability has recently been confirmed |
| `STALE` | A cached entry exists but has not recently been confirmed |
| `INCOMPLETE` | Address resolution is in progress |
| `FAILED` | Address resolution failed |

A `STALE` entry does not necessarily indicate a connectivity problem.

Display only IPv4 neighbors:

```bash
ip -4 neigh
```

Display only IPv6 neighbors:

```bash
ip -6 neigh
```

---

## Legacy Networking Commands

Older Linux environments might provide the following networking utilities:

| Legacy Command | Modern Equivalent |
|---|---|
| `ifconfig` | `ip address` |
| `route -n` | `ip route` |
| `arp -n` | `ip neigh` |
| `netstat` | `ss` |

The legacy commands are provided by the `net-tools` package on Debian-based systems.

Although they might be encountered on the CCIE EI Host VM or within Guest Shell, the modern commands are recommended.

---

## ping

The `ping` command verifies IP connectivity using ICMP Echo Request and Echo Reply messages.

```bash
ping 192.0.2.1
```

Unlike the default Cisco IOS XE ping operation, Linux ping normally continues sending packets until it is stopped.

Press `Ctrl+C` to stop it.

### Specifying the Number of Packets

The `-c` (count) option specifies the number of packets to send:

```bash
ping -c 4 192.0.2.1
```

Example output:

```text
64 bytes from 192.0.2.1: icmp_seq=1 ttl=255 time=1.20 ms
64 bytes from 192.0.2.1: icmp_seq=2 ttl=255 time=1.14 ms
64 bytes from 192.0.2.1: icmp_seq=3 ttl=255 time=1.08 ms
64 bytes from 192.0.2.1: icmp_seq=4 ttl=255 time=1.16 ms

--- 192.0.2.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss
```

### Specifying a Source

The `-I` option can specify a source interface:

```bash
ping -I eth0 -c 4 192.0.2.1
```

Alternatively, specify a source IP address:

```bash
ping -I 192.0.2.100 -c 4 192.0.2.1
```

### IPv4 and IPv6

Force IPv4:

```bash
ping -4 192.0.2.1
```

Force IPv6:

```bash
ping -6 2001:db8::1
```

A successful ping verifies basic IP connectivity.

It does not necessarily indicate that a particular management service, such as SSH or HTTPS, is accessible.

---

## traceroute

The `traceroute` command identifies hops along the path toward a destination.

```bash
traceroute 198.51.100.1
```

The default Linux traceroute commonly uses UDP probes.

To use ICMP Echo Request probes instead:

```bash
sudo traceroute -I 198.51.100.1
```

The `-n` option disables hostname resolution for displayed hops:

```bash
traceroute -n 198.51.100.1
```

This can prevent DNS lookups from delaying the output.

The traceroute utility might not be installed by default.

On Debian-based systems, it can be installed using:

```bash
sudo apt install traceroute
```

---

## DNS Resolution

DNS resolution is necessary when accessing services using hostnames rather than IP addresses.

For example:

- Accessing a Cisco Catalyst SD-WAN Manager API.
- Accessing a Catalyst Center API.
- Downloading Python packages.
- Accessing software repositories.

### Displaying DNS Resolver Configuration

```bash
cat /etc/resolv.conf
```

Example output:

```text
nameserver 8.8.8.8
nameserver 1.1.1.1
```

The `nameserver` entries identify DNS resolvers used by the system. Depending on the environment, these might be local DNS stub resolvers rather than upstream DNS servers.

### Configuring DNS Servers

On a simple lab system that directly uses `/etc/resolv.conf`, the file can be edited manually:

```bash
sudo nano /etc/resolv.conf
```

For example:

```text
nameserver 8.8.8.8
nameserver 1.1.1.1
```

These are example public DNS servers. Use DNS servers appropriate for the network.

Some Linux systems automatically manage `/etc/resolv.conf` using services such as NetworkManager or systemd-resolved.

Manual changes might therefore be overwritten.

### Testing DNS Resolution

The `nslookup` command performs a DNS lookup:

```bash
nslookup example.com
```

Another useful DNS utility is `dig`:

```bash
dig example.com
```

Display concise results:

```bash
dig +short example.com
```

Query a specific DNS server:

```bash
dig @8.8.8.8 example.com
```

On Debian-based systems, `dig` and `nslookup` can be installed using:

```bash
sudo apt install dnsutils
```

Alternatively, use `getent` to test hostname resolution through the system's configured name resolution mechanisms:

```bash
getent hosts example.com
```

### Troubleshooting DNS Connectivity

If a remote IP address is reachable but its corresponding hostname cannot be resolved, DNS resolution might be the problem.

For example:

```bash
ping -c 4 8.8.8.8
nslookup example.com
```

If the first command succeeds but the second fails, investigate DNS configuration and connectivity to the configured DNS servers.

---

## SSH

The `ssh` command establishes an SSH connection to a remote device.

Syntax:

```bash
ssh username@hostname
```

For example:

```bash
ssh admin@192.0.2.1
```

The default SSH destination port is TCP/22.

### Specifying a Destination Port

The `-p` option specifies a nondefault destination port:

```bash
ssh -p 2222 admin@192.0.2.1
```

### Verbose Output

The `-v` option enables verbose diagnostic output:

```bash
ssh -v admin@192.0.2.1
```

Additional verbosity can be enabled using `-vv` or `-vvv`.

Verbose output is useful when troubleshooting SSH connection establishment and authentication.

---

## SCP

The `scp` command securely transfers files between systems using SSH.

### Uploading a File

Transfer a local file to a remote Linux host:

```bash
scp script.py cisco@192.0.2.200:/home/cisco/
```

### Downloading a File

Transfer a remote file to the current local directory:

```bash
scp cisco@192.0.2.200:/home/cisco/script.py .
```

### Specifying a Destination Port

The `-P` option specifies the SSH destination port:

```bash
scp -P 2222 script.py cisco@192.0.2.200:/home/cisco/
```

Note the difference:

- SSH uses lowercase `-p`.
- SCP uses uppercase `-P`.

Recent OpenSSH versions use SFTP by default for the `scp` command. When connecting to a device that requires the legacy SCP protocol, the `-O` option can be used on clients that support it.

---

## Testing TCP Port Connectivity

The `nc` (netcat) utility can test connectivity to a specific TCP port.

For example, test SSH connectivity:

```bash
nc -zv 192.0.2.1 22
```

| Option | Meaning |
|---|---|
| `-z` | Test connectivity without exchanging application data |
| `-v` | Enable verbose output |

Test several common network management services:

```bash
nc -zv 192.0.2.1 22
nc -zv 192.0.2.1 443
nc -zv 192.0.2.1 830
```

| Port | Typical Service |
|---:|---|
| 22 | SSH / SCP |
| 443 | HTTPS / RESTCONF / HTTPS-based APIs |
| 830 | NETCONF over SSH |

A successful TCP connection does not necessarily indicate that authentication or the application protocol is functioning correctly.

However, it confirms that a TCP connection can be established to the specified address and port.

On Debian-based systems, netcat can be installed using:

```bash
sudo apt install netcat-openbsd
```

---

## Displaying Network Sockets

The `ss` (socket statistics) command displays information about local network sockets.

Display listening TCP and UDP sockets:

```bash
ss -tuln
```

| Option | Meaning |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-l` | Listening or bound server sockets |
| `-n` | Display numeric addresses and port numbers |

Example output:

```text
Netid State  Local Address:Port
udp   UNCONN 0.0.0.0:162
tcp   LISTEN 0.0.0.0:22
```

The output indicates that the Linux host has a UDP socket bound to port 162 and a TCP socket listening on port 22.

This is useful when verifying that a service or telemetry collector is running on a Linux host.

To also display associated process information:

```bash
sudo ss -tulnp
```

Display established TCP connections:

```bash
ss -tn state established
```

---

## curl

The `curl` command is useful for interacting with HTTP-based services and APIs.

For example:

```bash
curl https://192.0.2.1
```

The `-v` option displays verbose connection and protocol information:

```bash
curl -v https://192.0.2.1
```

This can help troubleshoot:

- TCP connection establishment.
- TLS certificate validation.
- HTTP requests and responses.

The `-k` option disables TLS certificate verification:

```bash
curl -k https://192.0.2.1
```

This can be useful in an isolated lab when a device uses a self-signed certificate.

However, TLS certificate verification should normally remain enabled in production environments.

HTTP methods, headers, authentication, request bodies, and other curl operations will be covered in the API fundamentals section.

---

## Basic Connectivity Troubleshooting

Suppose a Python script on the Host VM cannot connect to a network device.

The following troubleshooting workflow can help identify the cause.

### Step 1: Verify Interface Status and Addressing

```bash
ip -br address
```

Verify that the correct interface is operational and has the expected IP address.

### Step 2: Verify Routing

```bash
ip route
ip route get 192.0.2.1
```

Verify that the destination is reachable through the expected interface and next hop.

### Step 3: Verify IP Connectivity

```bash
ping -c 4 192.0.2.1
```

If the destination is directly connected, check the neighbor table:

```bash
ip neigh
```

### Step 4: Verify DNS Resolution

If the script uses a hostname rather than an IP address:

```bash
nslookup example.com
```

### Step 5: Verify Transport-Layer Connectivity

For example, if the script uses an HTTPS-based API:

```bash
nc -zv 192.0.2.1 443
```

### Step 6: Verify the Application Protocol

For an HTTPS-based API:

```bash
curl -v https://192.0.2.1
```

For SSH:

```bash
ssh -v admin@192.0.2.1
```

If the management service is accessible, investigate application-specific issues such as credentials, authentication, certificates, API endpoints, or errors in the Python script.

---

## Command Reference

| Task | Command |
|---|---|
| Display IP addresses | `ip address` |
| Display brief interface information | `ip -br address` |
| Display interface information | `ip link` |
| Enable an interface | `sudo ip link set dev eth0 up` |
| Disable an interface | `sudo ip link set dev eth0 down` |
| Add an IP address | `sudo ip addr add 192.0.2.100/24 dev eth0` |
| Remove an IP address | `sudo ip addr del 192.0.2.100/24 dev eth0` |
| Display the routing table | `ip route` |
| Perform a route lookup | `ip route get 192.0.2.1` |
| Configure a default route | `sudo ip route add default via 192.0.2.1` |
| Configure a static route | `sudo ip route add 198.51.100.0/24 via 192.0.2.1` |
| Display the neighbor table | `ip neigh` |
| Send four ICMP Echo Requests | `ping -c 4 192.0.2.1` |
| Trace a network path | `traceroute 192.0.2.1` |
| Display DNS configuration | `cat /etc/resolv.conf` |
| Perform a DNS lookup | `nslookup example.com` |
| Establish an SSH connection | `ssh admin@192.0.2.1` |
| Test TCP port connectivity | `nc -zv 192.0.2.1 443` |
| Display listening sockets | `ss -tuln` |
| Send an HTTP(S) request | `curl https://192.0.2.1` |

---

## Practice Exercises

Use the following topology:

```text
                  192.0.2.0/24

    192.0.2.100                 192.0.2.1
         HOST -------- SW1 -------- R1
         eth0                       G1
```

Replace `eth0` with the actual interface name on your Linux host.

If the interface is already configured correctly, there is no need to add the IP address again.

### Exercise 1: Interface Configuration

Perform the following tasks on HOST:

1. Identify the connected Ethernet interface.
2. Administratively enable the interface.
3. Assign `192.0.2.100/24` to the interface.
4. Verify the configuration using brief output.

<details>
<summary>Show Solution</summary>

```bash
ip -br address
sudo ip link set dev eth0 up
sudo ip address add 192.0.2.100/24 dev eth0
ip -br address
```

</details>

### Exercise 2: Routing Configuration

Configure a default route via `192.0.2.1`.

Verify the routing table and perform a route lookup for `198.51.100.1`.

<details>
<summary>Show Solution</summary>

```bash
sudo ip route add default via 192.0.2.1
ip route
ip route get 198.51.100.1
```

If an existing default route must be replaced:

```bash
sudo ip route replace default via 192.0.2.1
```

</details>

### Exercise 3: Connectivity Verification

Send four ICMP Echo Requests to R1.

Then display the IPv4 neighbor table and identify R1's MAC address.

<details>
<summary>Show Solution</summary>

```bash
ping -c 4 192.0.2.1
ip -4 neigh
```

</details>

### Exercise 4: Management Service Verification

Determine whether the following TCP ports are accessible on R1:

- TCP/22 (SSH)
- TCP/443 (HTTPS)
- TCP/830 (NETCONF)

<details>
<summary>Show Solution</summary>

```bash
nc -zv 192.0.2.1 22
nc -zv 192.0.2.1 443
nc -zv 192.0.2.1 830
```

The results depend on which management services are enabled on R1.

</details>

### Exercise 5: Local Services

Display all listening TCP sockets and bound UDP server sockets on HOST.

Also display the associated processes.

<details>
<summary>Show Solution</summary>

```bash
sudo ss -tulnp
```

</details>

---

## Key Concepts

- The `ip` command is the primary Linux networking configuration and verification utility.
- `ip address` displays IP addresses, while `ip -br address` provides concise output.
- `ip link set` modifies interface administrative state.
- `ip address add` assigns an IP address without removing existing addresses.
- `ip route` displays the routing table.
- `ip route get` displays the routing decision for a specific destination.
- `ip neigh` displays IPv4 ARP and IPv6 Neighbor Discovery information.
- Network configuration performed directly using the `ip` command is not normally persistent across reboots.
- Linux ping normally continues sending packets until stopped. The `-c` option limits the number of packets.
- DNS resolver information can be examined using `/etc/resolv.conf`.
- `ssh` and `scp` provide remote device access and file transfers.
- `nc -zv` tests TCP port connectivity.
- `ss -tuln` displays listening TCP and bound UDP server sockets.
- `curl` provides a convenient method of testing HTTP-based services and APIs.