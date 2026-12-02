
# BPSC TRE 4.0 – COMPUTER NETWORK
## Practice Test – Set 04 

**Exam:** BPSC TRE 4.0  
**Post:** PGT Computer Science  
**Subject:** Computer Network  
**Total Questions:** 20  
**Difficulty:** Easy to Moderate

---

## Question 01

Which layer of the OSI model is responsible for framing and physical addressing?

A. Physical Layer  
B. Data Link Layer  
C. Network Layer  
D. Transport Layer  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Data Link Layer**

**Explanation:**

The Data Link Layer is the second layer of the OSI model.

Its major functions include:

- Framing.
- Physical addressing (MAC addressing).
- Error detection.
- Media access control.
- Node-to-node delivery.

It receives packets from the Network Layer and encapsulates them into frames.

</details>

---

## Question 02

Which protocol is used to securely browse websites?

A. FTP  
B. HTTP  
C. HTTPS  
D. Telnet  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. HTTPS**

**Explanation:**

HTTPS stands for Hypertext Transfer Protocol Secure.

It uses TLS to provide secure communication between a browser and a web server.

Important ports:

- HTTP – 80
- HTTPS – 443

</details>

---

## Question 03

Which of the following is the default port number of POP3?

A. 25  
B. 53  
C. 110  
D. 143  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. 110**

**Explanation:**

POP3 stands for Post Office Protocol Version 3.

It is used to retrieve emails from a mail server.

Important email ports:

- SMTP – 25
- POP3 – 110
- IMAP – 143

POP3 over implicit TLS commonly uses port 995.

</details>

---

## Question 04

Which of the following is a Class A IPv4 address under traditional classful addressing?

A. 192.168.1.1  
B. 10.1.1.1  
C. 172.16.1.1  
D. 224.0.0.1  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. 10.1.1.1**

**Explanation:**

Traditional classful IPv4 addressing:

- Class A: First octet 1–126.
- Class B: First octet 128–191.
- Class C: First octet 192–223.
- Class D: First octet 224–239.
- Class E: First octet 240–255.

The first octet of 10.1.1.1 is 10, so it belongs to Class A.

Note: Modern IP networks primarily use CIDR.

</details>

---

## Question 05

Which of the following protocols is used to synchronize time between computers over a network?

A. FTP  
B. NTP  
C. SMTP  
D. ARP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. NTP**

**Explanation:**

NTP stands for Network Time Protocol.

It synchronizes the clocks of computers and network devices.

Important fact:

- NTP uses UDP port 123.

It is important for log management, authentication and distributed systems.

</details>

---

## Question 06

What is the maximum number of bits in a standard IPv4 subnet mask?

A. 8  
B. 16  
C. 24  
D. 32  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. 32**

**Explanation:**

IPv4 addresses contain 32 bits.

An IPv4 subnet mask also contains 32 bits.

Example:

`255.255.255.0`

Binary representation:

`11111111.11111111.11111111.00000000`

This represents a /24 subnet mask.

</details>

---

## Question 07

Which of the following is a connectionless network-layer protocol?

A. TCP  
B. UDP  
C. IP  
D. FTP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. IP**

**Explanation:**

IP stands for Internet Protocol.

It is a connectionless protocol operating at the Internet/Network Layer.

It provides best-effort packet delivery.

IP does not guarantee packet delivery, ordering or retransmission.

TCP provides reliable transport-layer communication.

</details>

---

## Question 08

Which of the following devices is used to connect two networks that may use different protocols?

A. Repeater  
B. Hub  
C. Gateway  
D. Bridge  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Gateway**

**Explanation:**

A gateway connects different networks and can perform protocol conversion.

It allows communication between systems using different protocols or architectures.

A router primarily forwards packets between IP networks.

A bridge connects LAN segments at the Data Link Layer.

</details>

---

## Question 09

Which of the following is the correct default port number of SSH?

A. 21  
B. 22  
C. 23  
D. 25  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. 22**

**Explanation:**

SSH stands for Secure Shell.

It provides encrypted remote login and command execution.

Important port comparison:

- FTP – 21 (control)
- SSH – 22
- Telnet – 23
- SMTP – 25

</details>

---

## Question 10

Which of the following routing protocols is a link-state routing protocol?

A. RIP  
B. OSPF  
C. BGP  
D. All of the above  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. OSPF**

**Explanation:**

OSPF stands for Open Shortest Path First.

It is a link-state interior gateway routing protocol.

Important routing protocols:

- RIP – Distance Vector.
- OSPF – Link State.
- BGP – Path Vector.

OSPF uses Dijkstra's Shortest Path First algorithm.

</details>

---

## Question 11

Which of the following is the correct default port number of IMAP?

A. 110  
B. 143  
C. 161  
D. 443  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. 143**

**Explanation:**

IMAP stands for Internet Message Access Protocol.

It is used to access and synchronize emails stored on a mail server.

Important ports:

- POP3 – 110
- IMAP – 143
- IMAP over implicit TLS – 993

</details>

---

## Question 12

Which of the following is a valid private IPv4 address?

A. 8.8.8.8  
B. 172.20.10.5  
C. 1.1.1.1  
D. 200.1.1.1  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. 172.20.10.5**

**Explanation:**

The private IPv4 ranges are:

- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

172.20.10.5 belongs to the range 172.16.0.0–172.31.255.255.

The other listed addresses are not RFC 1918 private addresses.

</details>

---

## Question 13

Which of the following is the primary function of a modem?

A. Routing packets  
B. Modulation and demodulation  
C. Encrypting data  
D. Assigning MAC addresses  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Modulation and demodulation**

**Explanation:**

Modem stands for Modulator-Demodulator.

Its primary functions are:

- Modulation – Converting digital data into signals suitable for transmission.
- Demodulation – Recovering digital data from received signals.

Modems are commonly used in communication systems to connect users to network services.

</details>

---

## Question 14

Which of the following protocols is used for automatic address assignment in IPv6?

A. DHCPv4  
B. DHCPv6  
C. ARP  
D. FTP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. DHCPv6**

**Explanation:**

DHCPv6 stands for Dynamic Host Configuration Protocol for IPv6.

It can provide IPv6 configuration information to network devices.

IPv6 also supports Stateless Address Autoconfiguration (SLAAC), which allows devices to configure their own addresses using router advertisements.

</details>

---

## Question 15

Which of the following is the correct full form of LAN?

A. Local Area Network  
B. Large Access Network  
C. Logical Area Node  
D. Long Area Network  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Local Area Network**

**Explanation:**

LAN stands for Local Area Network.

It connects computers and devices within a limited geographical area.

Examples:

- School computer laboratory.
- Office network.
- Home network.

LAN generally provides high-speed communication within a limited area.

</details>

---

## Question 16

Which of the following is the standard minimum Ethernet frame size, excluding the preamble and Start Frame Delimiter?

A. 32 bytes  
B. 46 bytes  
C. 64 bytes  
D. 128 bytes  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. 64 bytes**

**Explanation:**

The minimum standard Ethernet frame size is 64 bytes.

It includes:

- Destination MAC address – 6 bytes.
- Source MAC address – 6 bytes.
- Type/Length field – 2 bytes.
- Data and padding – 46 bytes minimum.
- Frame Check Sequence – 4 bytes.

Total = 64 bytes.

The preamble and Start Frame Delimiter are excluded.

</details>

---

## Question 17

Which of the following are examples of application-layer protocols?

A. HTTP  
B. FTP  
C. SMTP  
D. All of the above  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. All of the above**

**Explanation:**

HTTP, FTP and SMTP are application-layer protocols.

Their functions:

- HTTP – Web communication.
- FTP – File transfer.
- SMTP – Email sending and relay.

These protocols provide services to applications and users.

</details>

---

## Question 18

Which technique is used by Ethernet switches to forward frames based on MAC addresses?

A. IP routing table  
B. MAC address table  
C. DNS table  
D. Routing algorithm only  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. MAC address table**

**Explanation:**

An Ethernet switch maintains a MAC address table, also called a forwarding database.

It learns source MAC addresses from incoming frames and associates them with switch ports.

The switch uses the destination MAC address to decide where to forward a frame.

</details>

---

## Question 19

Which of the following is the correct subnet mask for a /30 IPv4 network?

A. 255.255.255.0  
B. 255.255.255.128  
C. 255.255.255.252  
D. 255.255.255.248  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. 255.255.255.252**

**Explanation:**

A /30 subnet uses 30 bits for the network portion.

Binary representation:

`11111111.11111111.11111111.11111100`

Decimal representation:

`255.255.255.252`

It contains:

- Total addresses – 4.
- Traditional usable host addresses – 2.

It is commonly used for small point-to-point IPv4 subnets.

</details>

---

## Question 20

Which of the following statements about a computer network are correct?

A. A LAN covers a limited geographical area.  
B. A WAN can connect networks over large geographical distances.  
C. A PAN is generally used for personal devices.  
D. All of the above.  
E. More than one of the above.  
F. None of the above.

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. All of the above**

**Explanation:**

Different networks cover different geographical areas.

- PAN – Personal Area Network.
- LAN – Local Area Network.
- MAN – Metropolitan Area Network.
- WAN – Wide Area Network.

The Internet is the largest example of an interconnected global network.

</details>

---

## Quick Revision – Important Facts

1. OSI Data Link Layer – Layer 2.
2. SSH – Port 22.
3. HTTPS – Port 443.
4. POP3 – Port 110.
5. IMAP – Port 143.
6. NTP – UDP Port 123.
7. OSPF – Link-State Routing Protocol.
8. RIP – Distance Vector Routing Protocol.
9. Ethernet Minimum Frame – 64 Bytes.
10. /30 Subnet Mask – 255.255.255.252.
