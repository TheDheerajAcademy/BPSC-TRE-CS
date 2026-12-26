**The Dheeraj Academy | Computer Networks | BPSC TRE 4.0**

# Chapter 3: Network Layer

## 1. Introduction to Network Layer

The Network Layer is the third layer of the OSI (Open Systems Interconnection) model.

It is responsible for delivering packets from the source host to the destination host across multiple interconnected networks.

The Network Layer performs logical addressing and routing.

### Main Functions of Network Layer

1. Logical Addressing (IP Addressing)
2. Routing
3. Packet Forwarding
4. Internetworking
5. Fragmentation and Reassembly (IPv4)
6. Congestion Control (depending on the network architecture)
7. Error Reporting and Diagnostics through supporting protocols

### Data Unit

The Protocol Data Unit (PDU) of the Network Layer is called a **Packet**.

### Important Network Layer Devices

- Router
- Layer 3 Switch

### Network Layer Protocols

| Protocol | Full Form / Purpose |
|---|---|
| IPv4 | Internet Protocol Version 4 |
| IPv6 | Internet Protocol Version 6 |
| ARP | Address Resolution Protocol |
| RARP | Reverse Address Resolution Protocol |
| ICMP | Internet Control Message Protocol |
| IGMP | Internet Group Management Protocol |

---

## 2. IPv4 (Internet Protocol Version 4)

IPv4 is a connectionless network layer protocol used to identify devices and route packets across networks.

It uses a **32-bit logical address**.

### Characteristics of IPv4

1. Address size is 32 bits.
2. Uses dotted decimal notation.
3. Supports approximately 2^32 unique addresses.
4. Provides connectionless delivery.
5. Uses best-effort delivery.
6. Does not guarantee packet delivery.
7. Supports fragmentation.
8. Uses a variable header size of 20 to 60 bytes.

### IPv4 Address Representation

An IPv4 address consists of four octets.

Each octet contains 8 bits.

Example:

```text
192.168.1.10
```

Binary representation:

```text
11000000.10101000.00000001.00001010
```

Each octet can have a value from 0 to 255.

### IPv4 Address Structure

```text
32 Bits
+----------+----------+----------+----------+
| 8 Bits   | 8 Bits   | 8 Bits   | 8 Bits   |
+----------+----------+----------+----------+
| Octet 1  | Octet 2  | Octet 3  | Octet 4  |
+----------+----------+----------+----------+
```

Number of possible IPv4 addresses:

2^32 = 4,294,967,296

---

## 3. IPv4 Header

The IPv4 header contains information required for packet delivery and routing.

### IPv4 Header Format

```text
  0                   1                   2                   3
  0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
 +-------+-------+---------------+-------------------------------+
 |Version|  IHL  |   DSCP/ECN    |         Total Length           |
 +-------------------------------+-------------------------------+
 |         Identification        |Flags|      Fragment Offset     |
 +-------------------------------+-------------------------------+
 |  TTL  | Protocol |         Header Checksum                     |
 +---------------------------------------------------------------+
 |                    Source IP Address                           |
 +---------------------------------------------------------------+
 |                 Destination IP Address                         |
 +---------------------------------------------------------------+
 |                    Options and Padding                         |
 +---------------------------------------------------------------+
```

### IPv4 Header Fields

| Field | Size | Description |
|---|---:|---|
| Version | 4 bits | Identifies IP version |
| IHL | 4 bits | Internet Header Length |
| DSCP | 6 bits | Differentiated Services Code Point |
| ECN | 2 bits | Explicit Congestion Notification |
| Total Length | 16 bits | Total packet size |
| Identification | 16 bits | Identifies fragments of a packet |
| Flags | 3 bits | Controls fragmentation |
| Fragment Offset | 13 bits | Indicates fragment position |
| TTL | 8 bits | Time To Live |
| Protocol | 8 bits | Identifies upper-layer protocol |
| Header Checksum | 16 bits | Checks IPv4 header errors |
| Source Address | 32 bits | Sender's IP address |
| Destination Address | 32 bits | Receiver's IP address |
| Options | Variable | Optional control information |
| Padding | Variable | Aligns header to 32-bit boundary |

### Important IPv4 Header Facts

**1. Version**

- IPv4 version value = 4.
- Version field size = 4 bits.

**2. IHL (Internet Header Length)**

- Minimum IHL = 5.
- Maximum IHL = 15.
- Header length is measured in 32-bit words.

Minimum Header Length = 5 × 4 = 20 bytes

Maximum Header Length = 15 × 4 = 60 bytes

**3. Total Length**

The Total Length field is 16 bits.

Maximum IPv4 packet size:

2^16 - 1 = 65,535 bytes

**4. TTL (Time To Live)**

TTL prevents packets from circulating indefinitely.

Each router decreases the TTL value. When it reaches zero, the packet is discarded.

**5. Protocol Field**

The Protocol field identifies the protocol carried in the IPv4 payload.

| Protocol | Protocol Number |
|---|---:|
| ICMP | 1 |
| IGMP | 2 |
| TCP | 6 |
| UDP | 17 |
| IPv6 encapsulation | 41 |
| OSPF | 89 |

**6. Header Checksum**

- Used to detect errors in the IPv4 header.
- Recalculated at every router because TTL changes.
- Does not cover the payload.

---

## 4. IPv4 Fragmentation

Fragmentation is the process of dividing a large IP packet into smaller fragments so that it can pass through a network with a smaller Maximum Transmission Unit (MTU).

### Important Terms

**MTU:** Maximum Transmission Unit is the maximum size of a packet that can be transmitted over a particular link without fragmentation.

**Identification:** Helps identify fragments belonging to the same original packet.

**Fragment Offset:** Indicates the position of a fragment in the original packet.

**MF Flag:** More Fragments flag. It is set to 1 when more fragments follow.

**DF Flag:** Don't Fragment flag. It indicates that the packet must not be fragmented.

### Fragmentation Example

Suppose:

- Original IPv4 packet size = 4000 bytes
- IPv4 header size = 20 bytes
- MTU = 1500 bytes

Maximum data per fragment:

1500 - 20 = 1480 bytes

Original data size:

4000 - 20 = 3980 bytes

Number of fragments:

3980 / 1480 = 2.69

Therefore, 3 fragments are required.

| Fragment | Data Size | Total Size | Fragment Offset |
|---|---:|---:|---:|
| 1 | 1480 bytes | 1500 bytes | 0 |
| 2 | 1480 bytes | 1500 bytes | 185 |
| 3 | 1020 bytes | 1040 bytes | 370 |

Fragment offset is measured in units of 8 bytes.

For example:

1480 / 8 = 185

**Important Facts:**

- IPv4 routers may fragment packets when permitted.
- Fragmentation occurs based on the outgoing link MTU.
- Fragmentation offset is measured in 8-byte units.
- Reassembly is normally performed at the destination host.
- IPv6 routers do not fragment packets; fragmentation is performed by the source using an extension header.

---

## 5. IPv6 (Internet Protocol Version 6)

IPv6 is the next-generation Internet Protocol designed to overcome the limitations of IPv4, especially address exhaustion.

It uses a **128-bit address**.

### Characteristics of IPv6

1. Address size is 128 bits.
2. Uses hexadecimal notation.
3. Provides a very large address space.
4. Has a fixed base header size of 40 bytes.
5. Does not use a header checksum.
6. Does not allow routers to fragment packets.
7. Supports extension headers.
8. Supports unicast, multicast and anycast addressing.
9. Does not use broadcast addressing.
10. Supports autoconfiguration.

### IPv6 Address Example

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

IPv6 uses eight groups of 16 bits each.

### IPv6 Address Shortening Rules

**Rule 1: Leading zeros can be removed.**

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

Becomes:

```text
2001:db8:0:0:0:ff00:42:8329
```

**Rule 2: One continuous sequence of zero groups can be replaced by ::**

```text
2001:db8:0:0:0:ff00:42:8329
```

Becomes:

```text
2001:db8::ff00:42:8329
```

**Important:** The `::` notation can be used only once in an IPv6 address.

### IPv6 Address Space

Number of possible IPv6 addresses:

2^128

This is significantly larger than the IPv4 address space.

---

## 6. IPv6 Header

IPv6 uses a simplified fixed-size base header of 40 bytes.

### IPv6 Header Format

```text
+---------+----------------+----------------+
| Version | Traffic Class  | Flow Label     |
+---------+----------------+----------------+
| Payload Length          | Next Header     |
+-------------------------+----------------+
| Hop Limit                                |
+------------------------------------------+
|                                          |
|           Source Address                 |
|              128 Bits                    |
|                                          |
+------------------------------------------+
|                                          |
|         Destination Address              |
|              128 Bits                    |
|                                          |
+------------------------------------------+
```

### IPv6 Header Fields

| Field | Size | Description |
|---|---:|---|
| Version | 4 bits | IP version, value 6 |
| Traffic Class | 8 bits | Traffic priority and congestion information |
| Flow Label | 20 bits | Identifies packets belonging to a flow |
| Payload Length | 16 bits | Length of payload after base header |
| Next Header | 8 bits | Identifies next header or upper-layer protocol |
| Hop Limit | 8 bits | Limits packet lifetime |
| Source Address | 128 bits | Sender's IPv6 address |
| Destination Address | 128 bits | Receiver's IPv6 address |

### Important IPv6 Facts

- Fixed base header size = 40 bytes.
- Address size = 128 bits.
- No header checksum.
- TTL is replaced by Hop Limit.
- Protocol field is replaced by Next Header.
- Options are handled through extension headers.
- Routers do not fragment IPv6 packets.

---

## 7. IPv4 vs IPv6

| Basis | IPv4 | IPv6 |
|---|---|---|
| Address Size | 32 bits | 128 bits |
| Address Format | Decimal | Hexadecimal |
| Header Size | 20–60 bytes | Fixed 40 bytes |
| Checksum | Present | Absent |
| Fragmentation | Routers and source may fragment | Source only |
| Broadcast | Supported | Not supported |
| Multicast | Supported | Supported |
| Anycast | Not part of original IPv4 specification | Supported |
| Address Configuration | Manual or DHCP | SLAAC and DHCPv6 |
| TTL Field | TTL | Hop Limit |
| Header Options | Options field | Extension headers |
| Address Space | 2^32 | 2^128 |

---

## 8. ARP (Address Resolution Protocol)

ARP stands for Address Resolution Protocol.

It is used to find the MAC address corresponding to a known IPv4 address on a local network.

ARP works between the Network Layer and Data Link Layer.

### Why ARP is Required?

A device may know the destination IPv4 address but needs the destination MAC address to send an Ethernet frame on the local network.

ARP resolves the IPv4 address into a MAC address.

### Working of ARP

Suppose:

- Computer A wants to communicate with Computer B.
- Computer A knows B's IPv4 address.
- Computer A does not know B's MAC address.

Steps:

1. Computer A checks its ARP cache.
2. If the mapping is unavailable, A broadcasts an ARP Request.
3. All devices on the local network receive the request.
4. The device having the requested IPv4 address sends an ARP Reply.
5. The reply normally contains the target device's MAC address.
6. Computer A stores the mapping in its ARP cache.

### ARP Request and Reply

```text
Computer A                         Computer B
   |                                   |
   |-------- ARP Request ------------->|
   |      Who has IP 192.168.1.2?      |
   |                                   |
   |<--------- ARP Reply --------------|
   |      MAC = AA:BB:CC:DD:EE:FF      |
   |                                   |
```

### Important ARP Facts

- ARP resolves IPv4 addresses into MAC addresses.
- ARP Request is generally broadcast.
- ARP Reply is generally unicast.
- ARP works within a local broadcast domain.
- ARP cache stores IP-to-MAC mappings.
- ARP is not used in IPv6; IPv6 uses Neighbor Discovery Protocol (NDP).

---

## 9. RARP (Reverse Address Resolution Protocol)

RARP stands for Reverse Address Resolution Protocol.

It was used by a device to obtain its IPv4 address when it knew its own MAC address.

### Working

1. A device broadcasts a RARP request.
2. A RARP server receives the request.
3. The server checks its mapping table.
4. It sends the corresponding IP address to the device.

### ARP vs RARP

| Basis | ARP | RARP |
|---|---|---|
| Full Form | Address Resolution Protocol | Reverse Address Resolution Protocol |
| Mapping | IP to MAC | MAC to IP |
| Purpose | Find MAC address | Find IP address |
| Status | Still used in IPv4 networks | Obsolete |
| Replacement / Alternative | Not applicable | BOOTP and DHCP |

**Important:** RARP is an obsolete protocol and has been replaced by more flexible methods such as BOOTP and DHCP.

---

## 10. ICMP (Internet Control Message Protocol)

ICMP stands for Internet Control Message Protocol.

It is used for error reporting and diagnostic functions in IP networks.

ICMP messages are carried inside IP packets.

### Main Functions

1. Error reporting.
2. Network diagnostics.
3. Destination unreachable notification.
4. Time exceeded notification.
5. Echo request and echo reply.

### Important ICMP Messages

| Message | Purpose |
|---|---|
| Echo Request | Sent to test connectivity |
| Echo Reply | Response to Echo Request |
| Destination Unreachable | Destination or service cannot be reached |
| Time Exceeded | TTL or Hop Limit expired |
| Redirect | Informs a host about a better route |

### Ping Command

Ping uses ICMP Echo Request and Echo Reply messages.

Example:

```bash
ping 8.8.8.8
```

It is used to test network reachability and measure round-trip time.

### Traceroute

Traceroute helps identify the routers or hops along a path to a destination.

It commonly uses packets with gradually increasing TTL values in IPv4.

When TTL expires, routers send ICMP Time Exceeded messages.

**Important Facts:**

- ICMP is used for error reporting and diagnostics.
- Ping uses ICMP Echo Request and Echo Reply.
- Traceroute commonly uses ICMP Time Exceeded messages.
- ICMP does not provide reliable data delivery.

---

## 11. IGMP (Internet Group Management Protocol)

IGMP stands for Internet Group Management Protocol.

It is used in IPv4 networks to manage multicast group membership.

It allows hosts to inform nearby multicast routers about the multicast groups they want to join or leave.

### Main Functions

1. Join multicast groups.
2. Leave multicast groups.
3. Maintain multicast group membership.
4. Help routers manage multicast forwarding.

### Important Facts

- IGMP is associated with IPv4 multicast.
- It works between hosts and local multicast routers.
- IGMP is not used for unicast communication.
- IPv6 uses Multicast Listener Discovery (MLD) instead.

---

## 12. IPv4 Addressing

An IPv4 address is a 32-bit logical address assigned to a network interface.

It consists of two major parts:

1. Network ID
2. Host ID

### Example

```text
192.168.1.10
```

The network and host portions depend on the subnet mask or prefix length.

### Types of IPv4 Addresses

1. Public IP Address
2. Private IP Address
3. Static IP Address
4. Dynamic IP Address

### Private IPv4 Address Ranges

| Classful Range | Private Address Range |
|---|---|
| Class A | 10.0.0.0 – 10.255.255.255 |
| Class B | 172.16.0.0 – 172.31.255.255 |
| Class C | 192.168.0.0 – 192.168.255.255 |

These ranges are reserved for private networks.

**Important:** Private IP addresses are not directly routable on the public Internet.

---

## 13. IPv4 Address Notations

IPv4 addresses can be represented in different forms.

### 13.1 Binary Notation

Example:

```text
11000000.10101000.00000001.00000001
```

### 13.2 Dotted Decimal Notation

Example:

```text
192.168.1.1
```

### 13.3 Hexadecimal Notation

An IPv4 address can also be represented using hexadecimal digits.

Example:

```text
C0.A8.01.01
```

### Conversion Example

Convert 192 into binary.

192 = 128 + 64

Binary = 11000000

Convert 168 into binary.

168 = 128 + 32 + 8

Binary = 10101000

Therefore:

192.168.1.1

Binary:

```text
11000000.10101000.00000001.00000001
```

---

## 14. Classful Addressing

Classful addressing divides IPv4 addresses into five classes:

- Class A
- Class B
- Class C
- Class D
- Class E

### IPv4 Address Classes

| Class | First Octet Range | Default Subnet Mask | Purpose |
|---|---|---|---|
| A | 1–126 | 255.0.0.0 (/8) | Large networks |
| B | 128–191 | 255.255.0.0 (/16) | Medium networks |
| C | 192–223 | 255.255.255.0 (/24) | Small networks |
| D | 224–239 | Not applicable | Multicasting |
| E | 240–255 | Not applicable | Experimental / Reserved |

Note:
- 0.0.0.0 is reserved for special use.
- 127.0.0.0/8 is reserved for loopback.
- Therefore, Class A unicast networks commonly begin with first octet 1 and end at 126.

### 14.1 Class A

- First bit: 0
- First octet range: 1–126 for ordinary classful unicast addresses.
- Default mask: 255.0.0.0
- Network bits: 8
- Host bits: 24

Number of network bits = 7 usable classful network bits after the leading 0.

Number of networks = 2^7 - 2 = 126

Number of host addresses per network = 2^24 - 2

### 14.2 Class B

- First two bits: 10
- First octet range: 128–191.
- Default mask: 255.255.0.0
- Network bits: 16
- Host bits: 16

Number of networks = 2^14 = 16,384

Number of host addresses per network = 2^16 - 2 = 65,534

### 14.3 Class C

- First three bits: 110
- First octet range: 192–223.
- Default mask: 255.255.255.0
- Network bits: 24
- Host bits: 8

Number of networks = 2^21 = 2,097,152

Number of host addresses per network = 2^8 - 2 = 254

### 14.4 Class D

- First four bits: 1110
- Address range: 224.0.0.0 to 239.255.255.255
- Used for multicast communication.
- Does not use the normal network-host division of Classes A, B and C.

### 14.5 Class E

- First four bits: 1111
- Address range: 240.0.0.0 to 255.255.255.255
- Reserved for experimental and special purposes.
- Not used for normal classful host addressing.

---

## 15. Types of Casting in IPv4

Casting refers to the method of delivering data to one or more destinations.

### 15.1 Unicast

One sender communicates with one receiver.

```text
Sender ----------> Receiver
```

### 15.2 Broadcast

One sender communicates with all hosts in a broadcast domain.

```text
             Host 1
               ^
               |
Host 2 <---- Sender ----> Host 3
               |
               v
             Host 4
```

IPv4 supports broadcast.

### 15.3 Multicast

One sender communicates with a selected group of receivers.

```text
              Host 1
                ^
                |
Sender ---------+------> Host 2
                |
                v
              Host 3
```

IPv4 multicast addresses belong to Class D.

### 15.4 Anycast

Data is delivered to one member of a group, usually the nearest according to routing metrics.

Anycast is commonly associated with IPv6, although it can also be implemented using IPv4 routing arrangements.

### Comparison

| Type | Communication |
|---|---|
| Unicast | One-to-One |
| Broadcast | One-to-All |
| Multicast | One-to-Selected Group |
| Anycast | One-to-Nearest / Best-Matched Group Member |

---

## 16. Subnetting

Subnetting is the process of dividing a large network into smaller logical networks called subnets.

It improves address management, network organization and routing efficiency.

### Advantages of Subnetting

1. Efficient IP address utilization.
2. Better network management.
3. Reduced broadcast domains.
4. Improved security through network segmentation.
5. Easier troubleshooting.

### Important Terms

**Subnet Mask:** A 32-bit value used to identify the network and host portions of an IPv4 address.

**Network Address:** The first address of a subnet, where all host bits are 0.

**Broadcast Address:** The last address of a subnet, where all host bits are 1.

**Usable Host Addresses:** Addresses available for assigning to ordinary hosts.

### Important Subnetting Formulas

Number of Subnets = 2^s

Number of Host Addresses per Subnet = 2^h

Usable Host Addresses = 2^h - 2

Where:
- s = Number of borrowed host bits.
- h = Number of remaining host bits.

The traditional formula subtracts two addresses for the network and directed broadcast addresses. Special cases such as /31 point-to-point links and /32 host routes have different rules.

### Example 1: Subnetting a Class C Network

Given:

Network = 192.168.1.0/24

Borrow 2 bits from the host portion.

New prefix:

/24 + 2 = /26

Number of subnets:

2^2 = 4

Remaining host bits:

32 - 26 = 6

Total addresses per subnet:

2^6 = 64

Usable host addresses:

64 - 2 = 62

### Subnet Table

| Subnet | Network Address | First Host | Last Host | Broadcast |
|---|---|---|---|---|
| 1 | 192.168.1.0/26 | 192.168.1.1 | 192.168.1.62 | 192.168.1.63 |
| 2 | 192.168.1.64/26 | 192.168.1.65 | 192.168.1.126 | 192.168.1.127 |
| 3 | 192.168.1.128/26 | 192.168.1.129 | 192.168.1.190 | 192.168.1.191 |
| 4 | 192.168.1.192/26 | 192.168.1.193 | 192.168.1.254 | 192.168.1.255 |

### Example 2: Find the Number of Hosts

Given:

IP Address = 192.168.10.1/27

Host bits:

32 - 27 = 5

Total addresses:

2^5 = 32

Usable host addresses:

32 - 2 = 30

Answer = 30 usable hosts.

### Subnet Mask Table

| CIDR | Subnet Mask | Total Addresses | Usable Hosts |
|---|---|---:|---:|
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
| /31 | 255.255.255.254 | 2 | Special point-to-point use |
| /32 | 255.255.255.255 | 1 | Single host route |

---

## 17. Classless Addressing (CIDR)

CIDR stands for Classless Inter-Domain Routing.

It was introduced to overcome the limitations of classful addressing.

CIDR allows flexible allocation of IP addresses using variable-length network prefixes.

### Characteristics

1. Does not depend on fixed address classes.
2. Uses prefix notation.
3. Supports efficient IP address allocation.
4. Reduces routing table size through route aggregation.
5. Supports Variable Length Subnet Masking (VLSM).

### CIDR Notation

Example:

```text
192.168.1.0/24
```

Here:

- 192.168.1.0 = Network address.
- /24 = First 24 bits represent the network prefix.
- Remaining 8 bits represent the host portion.

### CIDR vs Classful Addressing

| Classful Addressing | Classless Addressing |
|---|---|
| Fixed classes A, B and C | No fixed classes |
| Fixed default masks | Variable prefix length |
| Less flexible | More flexible |
| Can waste addresses | More efficient allocation |
| Does not support VLSM in its original form | Supports VLSM |

---

## 18. Routing

Routing is the process of selecting a path for packets to travel from source to destination across interconnected networks.

Routers use routing tables to determine the next hop or outgoing interface.

### Main Functions

1. Path determination.
2. Packet forwarding.
3. Route selection.
4. Maintaining routing information.
5. Connecting different networks.

### Routing Table

A routing table stores information required to forward packets.

Common fields include:

| Field | Meaning |
|---|---|
| Destination Network | Target network |
| Subnet Mask / Prefix | Network prefix |
| Next Hop | Next router |
| Interface | Outgoing interface |
| Metric | Cost of the route |

### Types of Routing

1. Static Routing
2. Dynamic Routing

**Static Routing:** Routes are manually configured by the network administrator.

**Dynamic Routing:** Routers automatically learn and update routes using routing protocols.

---

## 19. Flooding

Flooding is a routing technique in which a router forwards an incoming packet through all outgoing links except the link on which it arrived.

### Working

1. A router receives a packet.
2. It creates copies of the packet.
3. It forwards copies through eligible outgoing links.
4. The process continues until the packet reaches its destination or a stopping condition occurs.

### Advantages

- Simple routing method.
- Does not require complete routing information.
- Can help ensure delivery when a path exists, subject to packet lifetime and network conditions.

### Disadvantages

- Generates duplicate packets.
- Wastes bandwidth.
- Can cause congestion.
- Requires controls such as TTL or sequence numbers.

**Important:** Flooding is not the same as broadcasting at the application level.

---

## 20. Intra-Domain and Inter-Domain Routing

### Intra-Domain Routing

Routing performed within a single Autonomous System (AS).

An Autonomous System is a group of IP networks under a common administrative routing policy.

Examples:

- RIP
- OSPF
- IS-IS
- EIGRP

### Inter-Domain Routing

Routing performed between different Autonomous Systems.

The main Internet inter-domain routing protocol is BGP.

### Comparison

| Basis | Intra-Domain | Inter-Domain |
|---|---|---|
| Meaning | Routing within one AS | Routing between different ASes |
| Scope | Internal network | Between autonomous systems |
| Protocols | RIP, OSPF, IS-IS, EIGRP | BGP |
| Main Concern | Internal path selection | Policy and reachability between ASes |

---

## 21. Distance Vector Routing

Distance Vector Routing is a dynamic routing algorithm.

Each router maintains information about the distance and direction (next hop) to reach different destinations.

Routers exchange routing information with their immediate neighbours.

### Working

1. Each router maintains a routing table.
2. It knows the cost to directly connected networks.
3. Routers exchange distance vectors with neighbours.
4. They update their routing tables using received information.
5. The process continues until routes converge.

### Bellman-Ford Equation

D_x(y) = min_v [c(x,v) + D_v(y)]

Where:

- D_x(y) = Distance from router x to destination y.
- c(x,v) = Cost from router x to neighbour v.
- D_v(y) = Distance from neighbour v to destination y.

### Example

Suppose:

- Router A to B cost = 2
- Router B to C cost = 3
- Router A to C direct cost = 10

Possible paths from A to C:

Direct path = 10

Via B = 2 + 3 = 5

Best path = 5 through B.

### Characteristics

- Routers exchange information with neighbours.
- Uses distance and next-hop information.
- Based on the Bellman-Ford algorithm.
- Can suffer from routing loops and count-to-infinity problems.
- RIP is a distance vector routing protocol.

---

## 22. Two-Node Instability and Count-to-Infinity Problem

Two-node instability is a routing problem that can occur in distance vector routing.

It is also related to the count-to-infinity problem.

### How It Occurs

Suppose Router A and Router B are connected.

Both routers have a route to Network X.

If the route to X fails, one router may incorrectly believe that the other router still has a valid route.

They may keep increasing the distance metric to the failed destination.

This can create a routing loop.

### Example

Initially:

- A reaches X directly with cost 1.
- B reaches X through A with cost 2.

If the direct route from A to X fails, B may still advertise its old route.

A may then believe that X is reachable through B.

Both routers keep increasing the metric.

This is called the count-to-infinity problem.

### Solutions

1. Split Horizon
2. Route Poisoning
3. Poison Reverse
4. Hold-Down Timer
5. Triggered Updates

---

## 23. Split Horizon

Split Horizon is a technique used to prevent routing loops in distance vector routing.

A router does not advertise a route back through the interface from which it learned that route.

### Example

Suppose:

- Router A learns a route to Network X from Router B.
- Router A does not advertise that route back to Router B.

This helps prevent routing loops.

### Split Horizon with Poison Reverse

In Poison Reverse, a router advertises a route back to the neighbour from which it was learned, but marks the route as unreachable by assigning it an infinite metric.

### Split Horizon vs Poison Reverse

| Split Horizon | Poison Reverse |
|---|---|
| Does not advertise route back on the incoming interface | Advertises route back with infinite metric |
| Helps prevent routing loops | Helps prevent routing loops |
| Suppresses the route | Explicitly marks it unreachable |

---

## 24. Link State Routing

Link State Routing is a dynamic routing algorithm in which each router builds a map of the network topology.

Routers distribute link-state information to other routers in the routing domain.

Each router independently calculates the shortest path to every destination.

### Working

1. Discover neighbouring routers.
2. Measure the cost of links.
3. Create Link State Advertisements (LSAs).
4. Flood LSAs throughout the routing area.
5. Build a link-state database.
6. Run Dijkstra's shortest path algorithm.
7. Construct the routing table.

### Dijkstra's Algorithm

Dijkstra's algorithm finds the shortest path from a source node to other nodes in a weighted graph with non-negative edge costs.

### Characteristics

- Maintains a topology map.
- Uses link-state advertisements.
- Uses Dijkstra's algorithm.
- Generally converges faster than basic distance vector routing.
- Requires more memory and processing.
- OSPF is a link-state routing protocol.
- IS-IS is also a link-state routing protocol.

### Distance Vector vs Link State Routing

| Basis | Distance Vector | Link State |
|---|---|---|
| Network Knowledge | Distance and direction to destinations | Network topology map |
| Information Exchange | Mainly with neighbours | Link-state information is flooded |
| Algorithm | Bellman-Ford | Dijkstra |
| Convergence | Generally slower | Generally faster |
| Memory Requirement | Lower | Higher |
| Complexity | Lower | Higher |
| Example | RIP | OSPF, IS-IS |

---

## 25. Important Routing Protocols

| Protocol | Type | Algorithm / Approach |
|---|---|---|
| RIP | Interior Gateway Protocol | Distance Vector |
| OSPF | Interior Gateway Protocol | Link State |
| IS-IS | Interior Gateway Protocol | Link State |
| EIGRP | Interior Gateway Protocol | Advanced Distance Vector / Hybrid |
| BGP | Exterior Gateway Protocol | Path Vector |

**Important:** BGP is the main inter-domain routing protocol used on the Internet.

---

## 26. Important Formulas for BPSC TRE

| Topic | Formula |
|---|---|
| IPv4 Address Size | 32 bits |
| IPv6 Address Size | 128 bits |
| IPv4 Total Addresses | 2^32 |
| IPv6 Total Addresses | 2^128 |
| IPv4 Minimum Header | 20 bytes |
| IPv4 Maximum Header | 60 bytes |
| IPv6 Base Header | 40 bytes |
| IPv4 Maximum Packet Size | 65,535 bytes |
| Number of Subnets | 2^s |
| Total Addresses per Subnet | 2^h |
| Usable Hosts per Subnet | 2^h - 2 |
| Hamming / Subnetting Parity Formula | Not applicable to IP subnetting |

Where:

- s = Number of borrowed subnet bits.
- h = Number of remaining host bits.

---

## 27. Important One-Liner Facts for BPSC TRE

1. Network Layer is the third layer of the OSI model.
2. The PDU of the Network Layer is Packet.
3. Network Layer provides logical addressing.
4. Router operates primarily at the Network Layer.
5. IPv4 uses a 32-bit address.
6. IPv6 uses a 128-bit address.
7. IPv4 uses dotted decimal notation.
8. IPv6 uses hexadecimal notation.
9. IPv4 has a minimum header size of 20 bytes.
10. IPv4 has a maximum header size of 60 bytes.
11. IPv6 has a fixed base header size of 40 bytes.
12. IPv4 Total Length field is 16 bits.
13. IPv4 TTL field is 8 bits.
14. IPv6 uses Hop Limit instead of TTL.
15. IPv4 uses Header Checksum.
16. IPv6 does not have a base-header checksum.
17. IPv4 routers may fragment packets.
18. IPv6 routers do not fragment packets.
19. Fragment Offset is measured in units of 8 bytes.
20. ARP resolves IPv4 addresses into MAC addresses.
21. ARP Request is generally broadcast.
22. ARP Reply is generally unicast.
23. RARP resolves a MAC address into an IPv4 address.
24. RARP is obsolete.
25. ICMP is used for error reporting and diagnostics.
26. Ping uses ICMP Echo Request and Echo Reply.
27. Traceroute commonly uses ICMP Time Exceeded messages.
28. IGMP manages IPv4 multicast group membership.
29. IPv6 uses MLD for multicast listener management.
30. Class A first octet range is 1–126 for ordinary classful unicast.
31. Class B first octet range is 128–191.
32. Class C first octet range is 192–223.
33. Class D is used for multicast.
34. Class E is reserved for experimental and special purposes.
35. Class A default subnet mask is 255.0.0.0.
36. Class B default subnet mask is 255.255.0.0.
37. Class C default subnet mask is 255.255.255.0.
38. 127.0.0.1 is the IPv4 loopback address.
39. 10.0.0.0/8 is a private IPv4 range.
40. 172.16.0.0/12 is a private IPv4 range.
41. 192.168.0.0/16 is a private IPv4 range.
42. CIDR stands for Classless Inter-Domain Routing.
43. CIDR uses prefix notation.
44. Subnetting divides a network into smaller networks.
45. Network address has all host bits set to 0.
46. Broadcast address has all host bits set to 1.
47. Unicast means one-to-one communication.
48. Broadcast means one-to-all communication within a broadcast domain.
49. Multicast means one-to-selected-group communication.
50. Anycast delivers data to one member of a group, usually the best-matched one.
51. Flooding forwards packets through multiple outgoing links.
52. Distance Vector Routing is based on the Bellman-Ford algorithm.
53. Link State Routing uses Dijkstra's algorithm.
54. RIP is a distance vector protocol.
55. OSPF is a link-state protocol.
56. IS-IS is a link-state protocol.
57. BGP is a path-vector routing protocol.
58. BGP is used for inter-domain routing.
59. Split Horizon helps prevent routing loops.
60. Poison Reverse advertises an unreachable route back with an infinite metric.

---

## 28. Quick Revision Table

| Topic | Important Point |
|---|---|
| Network Layer | Third OSI Layer |
| PDU | Packet |
| Main Function | Routing and logical addressing |
| IPv4 | 32-bit |
| IPv6 | 128-bit |
| IPv4 Header | 20–60 bytes |
| IPv6 Header | 40 bytes |
| ARP | IP to MAC |
| RARP | MAC to IP |
| ICMP | Error reporting and diagnostics |
| IGMP | IPv4 multicast management |
| Class A | 1–126 |
| Class B | 128–191 |
| Class C | 192–223 |
| Class D | Multicast |
| Class E | Experimental / Reserved |
| CIDR | Classless addressing |
| Subnetting | Dividing a network |
| Flooding | Forwarding through multiple links |
| Distance Vector | Bellman-Ford |
| Link State | Dijkstra |
| RIP | Distance Vector |
| OSPF | Link State |
| BGP | Path Vector |
| Split Horizon | Prevents routing loops |

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Excellence.**
