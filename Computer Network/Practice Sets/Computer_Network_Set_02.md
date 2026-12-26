
# BPSC TRE 4.0 – COMPUTER NETWORK
## Practice Test – Set 02 

**Total Questions:** 20  
**Target:** PGT Computer Science  
**Difficulty:** Easy to Moderate

---

## Question 01

Which OSI layer is responsible for encryption, decryption and data compression?

A. Network Layer  
B. Transport Layer  
C. Presentation Layer  
D. Session Layer  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Presentation Layer**

**Explanation:**

The Presentation Layer is the sixth layer of the OSI model.

Its major functions are:

- Data translation.
- Data encryption and decryption.
- Data compression and decompression.

It ensures that data is presented in a format understandable by the receiving system.

</details>

---

## Question 02

Which of the following protocols is used to transfer files between computers?

A. FTP  
B. SMTP  
C. SNMP  
D. ARP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. FTP**

**Explanation:**

FTP stands for File Transfer Protocol.

It is used to transfer files between a client and a server.

Default ports:

- TCP port 20 – Traditional FTP data connection.
- TCP port 21 – FTP control connection.

FTP does not encrypt data by default.

</details>

---

## Question 03

Which of the following is the default port number of HTTPS?

A. 21  
B. 25  
C. 80  
D. 443  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. 443**

**Explanation:**

HTTPS stands for Hypertext Transfer Protocol Secure.

It uses TLS to provide encrypted communication.

Important port numbers:

- HTTP – 80
- HTTPS – 443
- FTP – 20 and 21
- SMTP – 25 (commonly used for mail relay)

</details>

---

## Question 04

Which of the following protocols is used to automatically obtain an IP address?

A. DNS  
B. DHCP  
C. HTTP  
D. FTP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. DHCP**

**Explanation:**

DHCP stands for Dynamic Host Configuration Protocol.

It automatically assigns IP configuration to network devices.

The DHCP process is commonly called DORA:

1. Discover
2. Offer
3. Request
4. Acknowledge

DHCP uses UDP ports 67 and 68.

</details>

---

## Question 05

Which of the following is a valid IPv6 address length?

A. 32 bits  
B. 48 bits  
C. 64 bits  
D. 128 bits  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. 128 bits**

**Explanation:**

IPv6 addresses contain 128 bits.

IPv4 contains 32 bits.

IPv6 was developed to provide a much larger address space than IPv4.

Example of an IPv6 address:

`2001:db8::1`

</details>

---

## Question 06

Which of the following are valid private IPv4 address ranges?

A. 10.0.0.0/8  
B. 172.16.0.0/12  
C. 192.168.0.0/16  
D. All of the above  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. All of the above**

**Explanation:**

RFC 1918 defines three private IPv4 address blocks:

- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

These addresses are commonly used in home, office and institutional networks.

</details>

---

## Question 07

Which of the following protocols is used for network management?

A. SNMP  
B. SMTP  
C. FTP  
D. HTTP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. SNMP**

**Explanation:**

SNMP stands for Simple Network Management Protocol.

It is used to monitor and manage network devices such as:

- Routers.
- Switches.
- Servers.
- Network printers.

SNMP commonly uses UDP port 161 for requests and port 162 for traps.

</details>

---

## Question 08

Which OSI layer is responsible for logical addressing and routing?

A. Physical Layer  
B. Data Link Layer  
C. Network Layer  
D. Session Layer  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Network Layer**

**Explanation:**

The Network Layer is Layer 3 of the OSI model.

Its major functions include:

- Logical addressing.
- Routing.
- Packet forwarding.
- Path determination.

IP is the primary network-layer protocol.

</details>

---

## Question 09

Which of the following is a connectionless transport-layer protocol?

A. TCP  
B. UDP  
C. HTTP  
D. FTP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. UDP**

**Explanation:**

UDP stands for User Datagram Protocol.

Characteristics:

- Connectionless communication.
- No connection establishment.
- No guaranteed delivery.
- No guaranteed ordering.
- Low protocol overhead.

It is useful in real-time applications such as online gaming and live streaming.

</details>

---

## Question 10

Which device is used to regenerate weak signals in a network?

A. Router  
B. Gateway  
C. Repeater  
D. Firewall  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Repeater**

**Explanation:**

A repeater operates at the Physical Layer of the OSI model.

Its main function is to regenerate or reconstruct signals to extend the transmission distance.

It does not perform packet routing or filtering.

</details>

---

## Question 11

Which of the following protocols is used to retrieve emails from a mail server?

A. SMTP  
B. POP3  
C. IMAP  
D. Both B and C  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. Both B and C**

**Explanation:**

POP3 and IMAP are used for email retrieval and access.

**POP3:**
- Downloads emails from the mail server.
- Traditionally may remove downloaded messages from the server, depending on configuration.

**IMAP:**
- Synchronizes emails across multiple devices.
- Keeps messages on the server by default.

SMTP is used for sending and relaying emails.

</details>

---

## Question 12

What is the size of the TCP header without options?

A. 8 bytes  
B. 12 bytes  
C. 20 bytes  
D. 32 bytes  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. 20 bytes**

**Explanation:**

The minimum TCP header size is 20 bytes.

The TCP header can increase up to 60 bytes when options are included.

Important comparison:

- TCP minimum header – 20 bytes.
- UDP header – 8 bytes.

</details>

---

## Question 13

Which of the following is the correct order of the TCP three-way handshake?

A. SYN → ACK → FIN  
B. SYN → SYN-ACK → ACK  
C. ACK → SYN → FIN  
D. FIN → ACK → SYN  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. SYN → SYN-ACK → ACK**

**Explanation:**

TCP uses a three-way handshake to establish a connection.

Steps:

1. Client sends SYN.
2. Server responds with SYN-ACK.
3. Client sends ACK.

After these steps, the TCP connection is established.

</details>

---

## Question 14

Which of the following is the loopback IPv4 address?

A. 192.168.1.1  
B. 10.0.0.1  
C. 127.0.0.1  
D. 172.16.0.1  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. 127.0.0.1**

**Explanation:**

127.0.0.1 is the commonly used IPv4 loopback address.

It refers to the local computer itself.

The entire IPv4 block 127.0.0.0/8 is reserved for loopback purposes.

It is useful for testing network software without communicating with an external network.

</details>

---

## Question 15

Which protocol is commonly used by the ping command?

A. FTP  
B. ICMP  
C. SMTP  
D. DHCP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. ICMP**

**Explanation:**

ICMP stands for Internet Control Message Protocol.

The ping command commonly uses:

- ICMP Echo Request.
- ICMP Echo Reply.

It helps test network reachability and measure round-trip time.

</details>

---

## Question 16

How many layers are present in the OSI reference model?

A. 4  
B. 5  
C. 6  
D. 7  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. 7**

**Explanation:**

The OSI model consists of seven layers.

From top to bottom:

1. Application
2. Presentation
3. Session
4. Transport
5. Network
6. Data Link
7. Physical

Remember: OSI = Open Systems Interconnection.

</details>

---

## Question 17

Which of the following are guided transmission media?

A. Twisted Pair Cable  
B. Coaxial Cable  
C. Optical Fiber  
D. All of the above  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. All of the above**

**Explanation:**

Guided media transmit signals through a physical path.

Examples:

- Twisted Pair Cable.
- Coaxial Cable.
- Optical Fiber.

Unguided media include radio waves, microwaves and infrared transmission.

</details>

---

## Question 18

Which switching technique divides data into smaller units called packets?

A. Circuit Switching  
B. Packet Switching  
C. Message Switching  
D. Frequency Switching  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Packet Switching**

**Explanation:**

Packet switching divides data into smaller units called packets.

Each packet is transmitted through the network.

Advantages:

- Efficient use of network resources.
- Multiple users can share network links.
- Suitable for computer networks and the Internet.

</details>

---

## Question 19

Which of the following is the correct subnet mask for a /16 network?

A. 255.0.0.0  
B. 255.255.0.0  
C. 255.255.255.0  
D. 255.255.255.252  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. 255.255.0.0**

**Explanation:**

A /16 prefix means that the first 16 bits are network bits.

Binary representation:

`11111111.11111111.00000000.00000000`

Decimal representation:

`255.255.0.0`

A /16 network contains 65,536 total IPv4 addresses.

</details>

---

## Question 20

Which of the following statements about a firewall are correct?

A. It can filter incoming network traffic.  
B. It can filter outgoing network traffic.  
C. It can help protect a network against unauthorized access.  
D. All of the above.  
E. More than one of the above.  
F. None of the above.

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. All of the above**

**Explanation:**

A firewall is a network security system that monitors and controls network traffic according to defined security rules.

Its functions include:

- Filtering incoming traffic.
- Filtering outgoing traffic.
- Blocking unauthorized connections.
- Enforcing network security policies.

Firewalls can be implemented in hardware, software or both.

</details>

---
