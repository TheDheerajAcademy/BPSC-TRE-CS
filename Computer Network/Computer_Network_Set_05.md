
# BPSC TRE 4.0 – Computer Network
### PGT Computer Science 

**Total Questions:** 20  
**Topic:** Computer Networks  
**Instructions:** Select the most appropriate option. Answers and explanations are hidden until clicked.

---

### Q1. Which layer of the OSI model is responsible for end-to-end communication and reliability?

A. Network Layer  
B. Transport Layer  
C. Data Link Layer  
D. Physical Layer  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Transport Layer**

**Explanation:** The Transport Layer provides end-to-end communication between processes. It handles segmentation, flow control, error control and reliable delivery. TCP is a major Transport Layer protocol.

</details>

---

### Q2. Which device is primarily used to connect multiple networks?

A. Hub  
B. Switch  
C. Router  
D. Repeater  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Router**

**Explanation:** A router connects different networks and forwards packets based on IP addresses. It operates primarily at the Network Layer (Layer 3) of the OSI model.

</details>

---

### Q3. What is the default port number of HTTP?

A. 21  
B. 25  
C. 80  
D. 443  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. 80**

**Explanation:** HTTP (Hypertext Transfer Protocol) uses TCP port 80 by default. HTTPS generally uses TCP port 443.

</details>

---

### Q4. Which of the following protocols is connection-oriented?

A. UDP  
B. IP  
C. TCP  
D. ICMP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. TCP**

**Explanation:** TCP is connection-oriented. It establishes a connection before transmitting data using a three-way handshake. UDP is connectionless.

</details>

---

### Q5. What is the length of an IPv6 address?

A. 32 bits  
B. 64 bits  
C. 128 bits  
D. 256 bits  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. 128 bits**

**Explanation:** IPv6 uses 128-bit addresses, whereas IPv4 uses 32-bit addresses. IPv6 provides a much larger address space.

</details>

---

### Q6. Which of the following is a valid private IPv4 address?

A. 8.8.8.8  
B. 192.168.1.10  
C. 1.1.1.1  
D. 172.32.1.1  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. 192.168.1.10**

**Explanation:** The private IPv4 address ranges are:

- 10.0.0.0 – 10.255.255.255
- 172.16.0.0 – 172.31.255.255
- 192.168.0.0 – 192.168.255.255

Therefore, 192.168.1.10 is a private IP address.

</details>

---

### Q7. Which protocol is used to translate a domain name into an IP address?

A. FTP  
B. DNS  
C. SMTP  
D. DHCP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. DNS**

**Explanation:** DNS (Domain Name System) translates human-readable domain names, such as example.com, into IP addresses used by computers to communicate.

</details>

---

### Q8. Which protocol is used to automatically assign IP addresses to devices?

A. DNS  
B. FTP  
C. DHCP  
D. HTTP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. DHCP**

**Explanation:** DHCP (Dynamic Host Configuration Protocol) automatically assigns IP addresses and other network configuration details, such as subnet mask, default gateway and DNS server.

</details>

---

### Q9. Which of the following protocols is used for secure remote login?

A. Telnet  
B. SSH  
C. HTTP  
D. SMTP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. SSH**

**Explanation:** SSH (Secure Shell) provides encrypted remote login and command execution. It generally uses TCP port 22. Telnet does not provide encryption by default.

</details>

---

### Q10. Which layer of the OSI model is responsible for logical addressing?

A. Physical Layer  
B. Data Link Layer  
C. Network Layer  
D. Application Layer  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Network Layer**

**Explanation:** The Network Layer handles logical addressing through IP addresses and routing of packets between different networks.

</details>

---

### Q11. Which protocol is commonly used to send emails?

A. POP3  
B. IMAP  
C. SMTP  
D. FTP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. SMTP**

**Explanation:** SMTP (Simple Mail Transfer Protocol) is used for sending and relaying emails. POP3 and IMAP are commonly used to retrieve or access emails.

</details>

---

### Q12. Which of the following is the correct subnet mask for a /24 network?

A. 255.255.0.0  
B. 255.255.255.0  
C. 255.0.0.0  
D. 255.255.255.255  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. 255.255.255.0**

**Explanation:** A /24 prefix means that the first 24 bits are set to 1 in the subnet mask.

Binary representation:
11111111.11111111.11111111.00000000

Decimal representation:
255.255.255.0

</details>

---

### Q13. Which protocol is used to test network connectivity using the ping command?

A. FTP  
B. ICMP  
C. SMTP  
D. ARP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. ICMP**

**Explanation:** ICMP (Internet Control Message Protocol) is used for network diagnostic and error-reporting functions. The ping utility commonly uses ICMP Echo Request and Echo Reply messages.

</details>

---

### Q14. Which topology connects all devices to a central device?

A. Bus Topology  
B. Ring Topology  
C. Star Topology  
D. Mesh Topology  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Star Topology**

**Explanation:** In star topology, every device is connected to a central hub or switch. If the central device fails, communication between connected devices is generally disrupted.

</details>

---

### Q15. What is the full form of MAC in MAC Address?

A. Media Access Control  
B. Machine Access Code  
C. Multiple Access Communication  
D. Media Allocation Channel  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Media Access Control**

**Explanation:** MAC stands for Media Access Control. A MAC address is a link-layer address commonly associated with a network interface. A traditional Ethernet MAC address is 48 bits long.

</details>

---

### Q16. Which transmission medium provides the highest bandwidth over long distances and is immune to electromagnetic interference?

A. Twisted Pair Cable  
B. Coaxial Cable  
C. Optical Fiber  
D. Radio Wave  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Optical Fiber**

**Explanation:** Optical fiber transmits data using light signals. It supports high bandwidth, low signal loss over long distances and is immune to electromagnetic interference.

</details>

---

### Q17. Which of the following is a connectionless transport layer protocol?

A. TCP  
B. UDP  
C. FTP  
D. SMTP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. UDP**

**Explanation:** UDP (User Datagram Protocol) is connectionless. It does not establish a connection before sending data and does not guarantee delivery, ordering or retransmission.

</details>

---

### Q18. Which routing algorithm is commonly associated with the OSPF protocol?

A. Distance Vector Algorithm  
B. Link State Algorithm  
C. Flooding only  
D. Random Routing Algorithm  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Link State Algorithm**

**Explanation:** OSPF (Open Shortest Path First) is a link-state routing protocol. It uses Dijkstra's Shortest Path First (SPF) algorithm to calculate the shortest paths.

</details>

---

### Q19. Which of the following protocols is used to transfer files between computers?

A. FTP  
B. SMTP  
C. DNS  
D. SNMP  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. FTP**

**Explanation:** FTP (File Transfer Protocol) is used to transfer files between a client and a server. Traditional FTP is not encrypted. Secure alternatives include SFTP and FTPS.

</details>

---

### Q20. Which of the following statements about TCP and UDP is correct?

A. TCP is connection-oriented.  
B. UDP is connectionless.  
C. TCP provides reliable data delivery.  
D. UDP has lower protocol overhead than TCP.  
E. More than one of the above  
F. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: E. More than one of the above**

**Explanation:** All four statements (A, B, C and D) are correct.

- TCP is connection-oriented.
- UDP is connectionless.
- TCP provides reliable and ordered delivery.
- UDP has a smaller header and generally lower protocol overhead.

Therefore, the correct option is "More than one of the above".

</details>

---

## Quick Revision 

| Topic | Important Fact |
|---|---|
| HTTP | TCP Port 80 |
| HTTPS | TCP Port 443 |
| SSH | TCP Port 22 |
| IPv4 | 32 bits |
| IPv6 | 128 bits |
| TCP | Connection-oriented |
| UDP | Connectionless |
| DNS | Domain name to IP address |
| DHCP | Automatic IP configuration |
| ICMP | Ping utility |
| SMTP | Sending emails |
| FTP | File transfer |
| OSPF | Link-state routing |
| MAC Address | 48 bits (traditional Ethernet) |
| /24 Subnet Mask | 255.255.255.0 |

