
# BPSC TRE 4.0 – COMPUTER NETWORK
## Practice Test – Set 03 

**Total Questions:** 20  
**Target:** PGT Computer Science  
**Difficulty:** Easy to Moderate

---

## Question 01

Which OSI layer is responsible for establishing, managing and terminating sessions between applications?

A. Physical Layer  
B. Data Link Layer  
C. Session Layer  
D. Network Layer  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Session Layer**

**Explanation:**

The Session Layer is the fifth layer of the OSI model.

Its major functions include:

- Establishing sessions.
- Managing communication sessions.
- Synchronization.
- Terminating sessions.

It manages dialogue between communicating applications.

</details>

---

## Question 02

Which of the following devices is commonly used to connect multiple computers within a LAN?

A. Switch  
B. Modem  
C. Scanner  
D. Plotter  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Switch**

**Explanation:**

A network switch connects multiple devices within a Local Area Network (LAN).

It generally operates at the Data Link Layer and forwards Ethernet frames using MAC addresses.

A switch helps reduce unnecessary traffic compared with a traditional hub.

</details>

---

## Question 03

What is the default port number of DNS?

A. 21  
B. 25  
C. 53  
D. 110  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. 53**

**Explanation:**

DNS stands for Domain Name System.

It generally uses:

- UDP port 53 for ordinary DNS queries.
- TCP port 53 for zone transfers and other cases requiring TCP.

DNS translates domain names into IP addresses and can also perform reverse lookups.

</details>

---

## Question 04

Which of the following protocols is used for secure web communication?

A. HTTP  
B. HTTPS  
C. FTP  
D. Telnet  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. HTTPS**

**Explanation:**

HTTPS stands for Hypertext Transfer Protocol Secure.

It uses TLS to provide:

- Encryption.
- Authentication.
- Data integrity.

HTTPS commonly uses TCP port 443.

</details>

---

## Question 05

What is the maximum theoretical number of usable host addresses in a traditional IPv4 /24 subnet?

A. 128  
B. 254  
C. 256  
D. 512  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. 254**

**Explanation:**

A /24 subnet contains 8 host bits.

Total addresses:

2⁸ = 256

In a traditional IPv4 subnet:

- One address represents the network address.
- One address represents the broadcast address.

Usable host addresses:

256 − 2 = 254

</details>

---

## Question 06

Which of the following is a valid Class C IPv4 address?

A. 192.168.1.10  
B. 10.0.0.1  
C. 172.16.1.1  
D. 224.0.0.1  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. 192.168.1.10**

**Explanation:**

In traditional classful IPv4 addressing:

- Class A: First octet 1–126.
- Class B: First octet 128–191.
- Class C: First octet 192–223.
- Class D: First octet 224–239.
- Class E: First octet 240–255.

The address 192.168.1.10 belongs to Class C.

Note: Modern networks primarily use CIDR rather than classful addressing.

</details>

---

## Question 07

Which protocol is used to map an IPv4 address to a MAC address?

A. DNS  
B. ARP  
C. DHCP  
D. SMTP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. ARP**

**Explanation:**

ARP stands for Address Resolution Protocol.

It discovers the MAC address corresponding to a known IPv4 address on a local network.

ARP request messages are generally broadcast, while ARP replies are generally unicast.

</details>

---

## Question 08

Which of the following is the smallest type of network based on geographical coverage?

A. WAN  
B. MAN  
C. LAN  
D. PAN  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. PAN**

**Explanation:**

PAN stands for Personal Area Network.

It covers a very small area around an individual.

Examples:

- Bluetooth connection.
- Smartphone connected to a smartwatch.
- Personal wireless devices.

Other network types:

- LAN – Local Area Network.
- MAN – Metropolitan Area Network.
- WAN – Wide Area Network.

</details>

---

## Question 09

Which protocol is used to send error and control messages in IP networks?

A. SMTP  
B. ICMP  
C. FTP  
D. POP3  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. ICMP**

**Explanation:**

ICMP stands for Internet Control Message Protocol.

It is used for:

- Error reporting.
- Network diagnostics.
- Destination unreachable messages.
- Echo request and reply.

The ping utility commonly uses ICMP Echo messages.

</details>

---

## Question 10

Which of the following is the correct default port number of SMTP for traditional message submission/relay?

A. 21  
B. 23  
C. 25  
D. 110  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. 25**

**Explanation:**

SMTP stands for Simple Mail Transfer Protocol.

Common SMTP ports include:

- 25 – Traditional SMTP relay.
- 587 – Message submission.
- 465 – Message submission using implicit TLS.

Port 25 is the traditional default SMTP port.

</details>

---

## Question 11

Which of the following transmission media provides the highest bandwidth and is immune to electromagnetic interference?

A. Twisted Pair Cable  
B. Coaxial Cable  
C. Optical Fiber  
D. Radio Waves  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Optical Fiber**

**Explanation:**

Optical Fiber transmits data using light signals.

Advantages:

- Very high bandwidth.
- Low signal attenuation.
- Immunity to electromagnetic interference.
- Suitable for long-distance communication.

It is widely used in high-speed Internet and backbone networks.

</details>

---

## Question 12

Which of the following is the size of a UDP header?

A. 8 bytes  
B. 16 bytes  
C. 20 bytes  
D. 32 bytes  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. 8 bytes**

**Explanation:**

UDP has a fixed header size of 8 bytes.

It contains four fields:

1. Source Port – 16 bits.
2. Destination Port – 16 bits.
3. Length – 16 bits.
4. Checksum – 16 bits.

Total = 64 bits = 8 bytes.

</details>

---

## Question 13

Which of the following is the correct full form of MAC?

A. Media Access Control  
B. Machine Access Communication  
C. Multiple Address Connection  
D. Media Application Control  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Media Access Control**

**Explanation:**

MAC stands for Media Access Control.

It is a sublayer of the Data Link Layer.

Its functions include:

- Controlling access to the transmission medium.
- Handling MAC addressing.
- Supporting frame transmission over a local link.

</details>

---

## Question 14

Which protocol is used to securely transfer files?

A. TFTP  
B. FTP  
C. SFTP  
D. HTTP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. SFTP**

**Explanation:**

SFTP stands for SSH File Transfer Protocol.

It transfers files securely over an SSH connection.

Important distinction:

- FTP – File Transfer Protocol; not encrypted by default.
- TFTP – Trivial File Transfer Protocol; simple file transfer over UDP.
- SFTP – Secure file transfer over SSH.

</details>

---

## Question 15

Which of the following is a valid IPv4 loopback address?

A. 192.168.0.1  
B. 127.0.0.1  
C. 10.10.10.1  
D. 172.16.0.1  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. 127.0.0.1**

**Explanation:**

127.0.0.1 is the commonly used IPv4 loopback address.

It refers to the local machine.

The complete 127.0.0.0/8 block is reserved for loopback.

It is useful for testing network applications locally.

</details>

---

## Question 16

Which of the following protocols is used for secure remote administration of network devices?

A. Telnet  
B. SSH  
C. HTTP  
D. POP3  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. SSH**

**Explanation:**

SSH stands for Secure Shell.

It provides encrypted remote access to network devices and computers.

SSH commonly uses TCP port 22.

Telnet is an older remote login protocol that does not encrypt communication by default.

</details>

---

## Question 17

Which of the following are examples of unguided transmission media?

A. Radio Waves  
B. Microwaves  
C. Infrared  
D. All of the above  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. All of the above**

**Explanation:**

Unguided transmission media transmit electromagnetic signals without a physical cable.

Examples:

- Radio Waves.
- Microwaves.
- Infrared.

These media are commonly used in wireless communication systems.

</details>

---

## Question 18

Which of the following algorithms is commonly used by link-state routing protocols?

A. Dijkstra's Algorithm  
B. Kruskal's Algorithm  
C. Prim's Algorithm  
D. Binary Search  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Dijkstra's Algorithm**

**Explanation:**

Dijkstra's Shortest Path First (SPF) algorithm is used by link-state routing protocols.

Examples:

- OSPF.
- IS-IS.

It calculates shortest paths using a network topology database.

</details>

---

## Question 19

Which of the following protocols is commonly associated with email retrieval?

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

POP3 and IMAP are email retrieval/access protocols.

POP3 downloads messages from the server.

IMAP synchronizes email messages and folders across multiple devices.

SMTP is used to send and relay email.

</details>

---

## Question 20

Which of the following statements about TCP are correct?

A. TCP is connection-oriented.  
B. TCP provides reliable data delivery.  
C. TCP supports ordered data delivery.  
D. All of the above.  
E. More than one of the above.  
F. None of the above.

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. All of the above**

**Explanation:**

TCP stands for Transmission Control Protocol.

Its important features include:

- Connection-oriented communication.
- Reliable delivery.
- Ordered byte-stream delivery.
- Flow control.
- Congestion control.
- Error detection and retransmission.

TCP is widely used in web communication, email and file transfer.

</details>

---

