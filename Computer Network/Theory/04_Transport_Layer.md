**The Dheeraj Academy | Computer Networks | BPSC TRE 4.0**

# Chapter 4: Transport Layer

## 1. Introduction to Transport Layer

The Transport Layer is the fourth layer of the OSI (Open Systems Interconnection) model.

It provides **process-to-process communication** between applications running on different hosts.

The Transport Layer receives data from the Application Layer, divides it into smaller units, and delivers them to the appropriate application at the destination.

### Main Functions of Transport Layer

1. Process-to-Process Delivery
2. Service Point Addressing (Port Number)
3. Segmentation and Reassembly
4. Connection Control
5. Flow Control
6. Error Control
7. Congestion Control
8. Multiplexing and Demultiplexing

### Protocol Data Unit (PDU)

| Protocol | PDU |
|---|---|
| TCP | Segment |
| UDP | Datagram |

### Main Transport Layer Protocols

| Protocol | Full Form |
|---|---|
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| SCTP | Stream Control Transmission Protocol |
| DCCP | Datagram Congestion Control Protocol |

**Important:** TCP and UDP are the two most commonly studied Transport Layer protocols.

---

## 2. Port Number

A port number is a 16-bit logical number used to identify a particular application or service running on a host.

An IP address identifies a host, whereas a port number identifies a communication endpoint associated with an application process.

### Characteristics of Port Numbers

- Port number size = 16 bits.
- Range = 0 to 65,535.
- Port numbers help deliver data to the correct application.
- TCP and UDP maintain separate port-number spaces.

### Types of Port Numbers

| Type | Range | Description |
|---|---:|---|
| Well-Known Ports | 0–1023 | Used by commonly known services |
| Registered Ports | 1024–49151 | Registered for particular applications |
| Dynamic / Private Ports | 49152–65535 | Commonly used as temporary client-side ports |

### Important Well-Known Port Numbers

| Protocol / Service | Port Number | Transport Protocol |
|---|---:|---|
| FTP Data | 20 | TCP |
| FTP Control | 21 | TCP |
| SSH | 22 | TCP |
| Telnet | 23 | TCP |
| SMTP | 25 | TCP |
| DNS | 53 | UDP and TCP |
| DHCP Server | 67 | UDP |
| DHCP Client | 68 | UDP |
| TFTP | 69 | UDP |
| HTTP | 80 | TCP |
| POP3 | 110 | TCP |
| NTP | 123 | UDP |
| IMAP | 143 | TCP |
| SNMP | 161 | UDP |
| SNMP Trap | 162 | UDP |
| HTTPS | 443 | TCP |
| SMB | 445 | TCP |
| SMTP Submission | 587 | TCP |
| LDAPS | 636 | TCP |
| IMAPS | 993 | TCP |
| POP3S | 995 | TCP |
| RDP | 3389 | TCP / UDP |

**Exam Tip:** Remember these frequently asked port numbers:

- FTP = 20, 21
- SSH = 22
- Telnet = 23
- SMTP = 25
- DNS = 53
- HTTP = 80
- POP3 = 110
- HTTPS = 443

---

## 3. Socket Addressing

A socket is a communication endpoint used by an application to send or receive data over a network.

A socket address combines an IP address and a port number.

### Socket Address Format

```text
IP Address + Port Number
```

Example:

```text
192.168.1.10:8080
```

Here:

- IP Address = 192.168.1.10
- Port Number = 8080

### Socket Pair

A TCP connection is commonly identified by a pair of socket endpoints:

```text
Source IP + Source Port
Destination IP + Destination Port
```

### Example

```text
Client                         Server
192.168.1.5:50000  -------->  192.168.1.10:80
```

### TCP Connection Identification

A TCP connection is uniquely identified by four values:

1. Source IP Address
2. Source Port Number
3. Destination IP Address
4. Destination Port Number

This combination is called a **4-tuple**.

**Important:** The same server port can support multiple simultaneous TCP connections because each connection can have a different source endpoint.

---

## 4. TCP (Transmission Control Protocol)

TCP stands for Transmission Control Protocol.

It is a connection-oriented and reliable Transport Layer protocol.

TCP establishes a connection before transferring application data.

### Characteristics of TCP

1. Connection-oriented protocol.
2. Reliable data delivery.
3. Provides error detection.
4. Uses acknowledgements.
5. Supports retransmission.
6. Provides flow control.
7. Provides congestion control.
8. Maintains data sequence.
9. Supports full-duplex communication.
10. Provides process-to-process communication through port numbers.

### TCP Services

- Reliable byte-stream delivery.
- Ordered data delivery.
- Error detection and recovery.
- Flow control using a sliding window.
- Congestion control.
- Connection establishment and termination.

### TCP Communication

```text
Client                         Server
  |                               |
  |-------- Connection Setup ---->|
  |                               |
  |<--------- Acknowledgement ----|
  |                               |
  |-------- Data Transfer -------->|
  |<--------- ACK ----------------|
  |                               |
  |-------- Connection Close ----->|
```

**Important:** TCP provides a byte-stream service. It does not preserve application message boundaries.

---

## 5. TCP Header

The TCP header contains control information required for reliable communication.

### TCP Header Format

```text
  0                   1                   2                   3
  0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
 +-------------------------------+-------------------------------+
 |       Source Port             |       Destination Port        |
 +-------------------------------+-------------------------------+
 |                    Sequence Number                             |
 +---------------------------------------------------------------+
 |                 Acknowledgement Number                         |
 +-------+-------+-------------------+---------------------------+
 | Data  |Resvd. |       Flags       |       Window Size         |
 | Offset|       |                   |                           |
 +-------------------------------+-------------------------------+
 |          Checksum             |       Urgent Pointer           |
 +-------------------------------+-------------------------------+
 |                  Options and Padding                           |
 +---------------------------------------------------------------+
 |                         Data                                  |
 +---------------------------------------------------------------+
```

### TCP Header Fields

| Field | Size | Description |
|---|---:|---|
| Source Port | 16 bits | Sender's port number |
| Destination Port | 16 bits | Receiver's port number |
| Sequence Number | 32 bits | Identifies the sequence number of data bytes |
| Acknowledgement Number | 32 bits | Indicates the next byte expected |
| Data Offset | 4 bits | TCP header length |
| Reserved | 3 bits | Reserved for future use in the basic header layout |
| Flags | 9 bits | Control bits |
| Window Size | 16 bits | Receiver's advertised window |
| Checksum | 16 bits | Error detection |
| Urgent Pointer | 16 bits | Indicates urgent data boundary when URG is set |
| Options | Variable | Additional TCP parameters |
| Padding | Variable | Aligns header to 32-bit boundary |

### Important TCP Header Facts

**1. Minimum Header Size**

TCP minimum header size = 20 bytes.

**2. Maximum Header Size**

TCP maximum header size = 60 bytes.

**3. Sequence Number**

The sequence number identifies the position of the first data byte in a TCP segment.

**4. Acknowledgement Number**

It indicates the next byte expected from the other side when the ACK flag is set.

**5. Window Size**

It is used for flow control.

It indicates how many bytes the receiver is currently willing to accept beyond the acknowledged byte position.

**6. Checksum**

TCP checksum covers:

- TCP header
- TCP data
- IP pseudo-header

**7. Data Offset**

Data Offset specifies the TCP header length in 32-bit words.

Minimum value = 5

Maximum value = 15

Minimum header length = 5 × 4 = 20 bytes.

Maximum header length = 15 × 4 = 60 bytes.

---

## 6. TCP Control Flags

TCP uses control flags to manage connection establishment, data transfer and connection termination.

### Important TCP Flags

| Flag | Full Form | Purpose |
|---|---|---|
| SYN | Synchronize | Establishes connection and synchronizes sequence numbers |
| ACK | Acknowledgement | Acknowledges received data |
| FIN | Finish | Requests connection termination |
| RST | Reset | Resets a connection |
| PSH | Push | Requests prompt delivery of data to the receiving application |
| URG | Urgent | Indicates urgent data |
| ECE | ECN Echo | Supports Explicit Congestion Notification |
| CWR | Congestion Window Reduced | Indicates congestion window reduction |
| NS | Nonce Sum | Historical ECN-related flag |

**Important:** SYN, ACK and FIN are frequently asked in BPSC examinations.

---

## 7. TCP Three-Way Handshake

TCP uses a three-way handshake to establish a connection between a client and a server.

### Steps of Three-Way Handshake

**Step 1: SYN**

The client sends a SYN segment to the server to request a connection.

**Step 2: SYN + ACK**

The server responds with a SYN + ACK segment.

**Step 3: ACK**

The client sends an ACK segment.

After these three steps, the TCP connection is established.

### Three-Way Handshake Diagram

```text
Client                              Server
  |                                    |
  |------------ SYN ------------------>|
  |                                    |
  |<---------- SYN + ACK --------------|
  |                                    |
  |------------ ACK ------------------>|
  |                                    |
  |       Connection Established       |
```

### Sequence Number Example

Suppose:

Client Initial Sequence Number = 100

Server Initial Sequence Number = 500

| Step | Segment | Sequence Number | Acknowledgement Number |
|---|---|---:|---:|
| 1 | SYN | 100 | — |
| 2 | SYN + ACK | 500 | 101 |
| 3 | ACK | 101 | 501 |

**Why is the acknowledgement number increased by 1?**

Because SYN consumes one sequence number.

### Purpose of Three-Way Handshake

1. Establishes a connection.
2. Synchronizes initial sequence numbers.
3. Confirms that both sides can send and receive.
4. Negotiates connection parameters such as options.

**Exam Tip:** TCP connection establishment requires three-way handshaking.

---

## 8. TCP Connection Termination

TCP generally uses a four-segment exchange to terminate a connection because each direction is closed independently.

### Steps

1. One side sends FIN.
2. The other side acknowledges it with ACK.
3. The other side sends its own FIN when ready.
4. The first side sends ACK.

### Four-Way Termination Diagram

```text
Client                              Server
  |                                    |
  |------------- FIN ---------------->|
  |                                    |
  |<------------ ACK -----------------|
  |                                    |
  |<------------ FIN -----------------|
  |                                    |
  |------------- ACK ---------------->|
  |                                    |
  |          Connection Closed        |
```

### TIME_WAIT State

The active closer usually enters the TIME_WAIT state after sending the final ACK.

It waits for a period of 2 × MSL (Maximum Segment Lifetime) in the traditional TCP model.

Purpose:

- Allows retransmission of the final ACK if required.
- Helps prevent delayed duplicate segments from affecting a later connection.

**Important:** TCP connection establishment normally uses three-way handshake, while normal termination commonly uses four segments.

---

## 9. TCP Flow Control

Flow control prevents a fast sender from overwhelming a slow receiver.

TCP uses a sliding-window mechanism for flow control.

The receiver advertises its available buffer space using the Window Size field.

### Working

1. Receiver informs the sender about available buffer space.
2. Sender sends data within the advertised window.
3. Receiver acknowledges received bytes.
4. Receiver updates the advertised window.
5. Sender adjusts the amount of outstanding data.

### Receiver Window

The advertised receiver window is commonly represented as:

rwnd = Receiver Advertised Window

The sender must respect the receiver's advertised capacity.

### Important Fact

TCP flow control is receiver-based.

---

## 10. TCP Congestion Control

Congestion occurs when too much traffic enters a network, causing increased delay and packet loss.

TCP uses congestion control mechanisms to reduce network congestion.

### Important Terms

**Congestion Window (cwnd):** A sender-side limit on the amount of unacknowledged data that can be in the network.

**Slow Start Threshold (ssthresh):** A threshold used to determine whether TCP should use slow start or congestion avoidance.

**Effective Sending Window:**

Effective Window = min(rwnd, cwnd)

Where:

- rwnd = Receiver Window
- cwnd = Congestion Window

### Main TCP Congestion Control Mechanisms

1. Slow Start
2. Congestion Avoidance
3. Fast Retransmit
4. Fast Recovery

### 10.1 Slow Start

In Slow Start, TCP increases the congestion window rapidly.

It generally starts with a small initial congestion window and increases approximately exponentially per round-trip time while acknowledgements arrive successfully.

Simplified example:

```text
RTT 1: 1 MSS
RTT 2: 2 MSS
RTT 3: 4 MSS
RTT 4: 8 MSS
```

Here, MSS = Maximum Segment Size.

### 10.2 Congestion Avoidance

When cwnd reaches ssthresh, TCP generally enters congestion avoidance.

The congestion window increases approximately linearly, commonly by about one MSS per RTT in the traditional additive-increase model.

### 10.3 Fast Retransmit

TCP may retransmit a missing segment after receiving three duplicate ACKs, without waiting for the retransmission timer to expire.

### 10.4 Fast Recovery

After fast retransmit, TCP may reduce its congestion window and continue transmission without returning completely to the initial slow-start state.

The exact behaviour depends on the TCP congestion-control algorithm.

### Slow Start vs Congestion Avoidance

| Basis | Slow Start | Congestion Avoidance |
|---|---|---|
| Growth | Approximately exponential | Approximately linear |
| Main Purpose | Quickly discover available capacity | Avoid congestion |
| Trigger | Initial phase or after certain congestion events | Usually when cwnd reaches ssthresh |
| Window Growth | Roughly doubles each RTT | Roughly one MSS per RTT |

---

## 11. UDP (User Datagram Protocol)

UDP stands for User Datagram Protocol.

It is a connectionless Transport Layer protocol.

UDP sends data without establishing a connection before transmission.

### Characteristics of UDP

1. Connectionless protocol.
2. No connection establishment.
3. No guaranteed delivery.
4. No guaranteed ordering.
5. No retransmission mechanism built into UDP.
6. No built-in flow control.
7. No built-in congestion control.
8. Low protocol overhead.
9. Supports process-to-process delivery.
10. Suitable for real-time and delay-sensitive applications.

### Applications of UDP

- DNS queries
- DHCP
- VoIP
- Online gaming
- Live audio and video
- Video conferencing
- Streaming applications

**Important:** Applications using UDP can implement their own reliability or congestion-control mechanisms if required.

---

## 12. UDP Header

UDP has a simple header of only 8 bytes.

### UDP Header Format

```text
+-------------------------------+
|       Source Port             |
+-------------------------------+
|       Destination Port        |
+-------------------------------+
|          Length               |
+-------------------------------+
|          Checksum             |
+-------------------------------+
|            Data               |
+-------------------------------+
```

### UDP Header Fields

| Field | Size | Description |
|---|---:|---|
| Source Port | 16 bits | Sender's port number |
| Destination Port | 16 bits | Receiver's port number |
| Length | 16 bits | Length of UDP header and data |
| Checksum | 16 bits | Error detection |

### Important UDP Facts

- UDP header size = 8 bytes.
- Source Port = 16 bits.
- Destination Port = 16 bits.
- Length = 16 bits.
- Checksum = 16 bits.
- Minimum UDP datagram size = 8 bytes.
- Maximum UDP length field value = 65,535 bytes.

The practical maximum UDP payload depends on the IP version and packet-size limits.

---

## 13. TCP vs UDP

| Basis | TCP | UDP |
|---|---|---|
| Full Form | Transmission Control Protocol | User Datagram Protocol |
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery mechanism | No built-in reliability |
| Ordering | Maintains ordered byte stream | No ordering guarantee |
| Acknowledgement | Yes | No built-in ACK |
| Retransmission | Yes | No built-in retransmission |
| Flow Control | Yes | No built-in flow control |
| Congestion Control | Yes | No built-in congestion control |
| Header Size | 20–60 bytes | 8 bytes |
| Speed / Overhead | More overhead | Lower overhead |
| Data Type | Byte stream | Message/datagram oriented |
| Handshake | Three-way handshake | No handshake |
| Broadcast / Multicast | Not supported directly by TCP | Can be used with IP broadcast and multicast |
| Applications | HTTP/1.1, HTTPS over TCP, FTP, SSH | DNS, DHCP, VoIP, streaming, gaming |

**Important:** HTTP/3 uses QUIC over UDP, whereas HTTP/1.1 and HTTP/2 normally use TCP.

---

## 14. Multiplexing and Demultiplexing

### Multiplexing

Multiplexing is the process of accepting data from multiple applications and passing it to the Transport Layer for transmission.

The Transport Layer uses port numbers to identify different application processes.

### Demultiplexing

Demultiplexing is the process of delivering received transport-layer data to the correct application using port numbers and connection information.

### Diagram

```text
 Application 1     Application 2     Application 3
      |                  |                 |
      +------------------+-----------------+
                         |
                  Multiplexing
                         |
                  Transport Layer
                         |
                      Network
                         |
                  Transport Layer
                         |
                 Demultiplexing
                         |
      +------------------+-----------------+
      |                  |                 |
 Application 1     Application 2     Application 3
```

---

## 15. Data Compression

Data Compression is the process of reducing the size of data so that it requires less storage space and transmission bandwidth.

### Objectives of Data Compression

1. Reduce data size.
2. Save storage space.
3. Reduce transmission time.
4. Reduce bandwidth requirements.
5. Improve transmission efficiency.

### Types of Data Compression

1. Lossless Compression
2. Lossy Compression

### 15.1 Lossless Compression

In lossless compression, the original data can be reconstructed exactly after decompression.

Examples:

- ZIP
- GZIP
- PNG
- FLAC

### Techniques of Lossless Compression

**Run-Length Encoding (RLE)**

RLE replaces consecutive repeated symbols with the symbol and its repetition count.

Example:

Original:

```text
AAAAABBBCC
```

Compressed representation:

```text
A5B3C2
```

**Huffman Coding**

Huffman Coding assigns variable-length codes to symbols based on their frequencies.

- Frequently occurring symbols get shorter codes.
- Less frequently occurring symbols get longer codes.
- It uses a prefix-free code.

**Lempel-Ziv-Welch (LZW)**

LZW is a dictionary-based lossless compression algorithm.

It replaces repeated patterns with dictionary references.

### 15.2 Lossy Compression

In lossy compression, some information is permanently removed to reduce file size.

The original data cannot be reconstructed exactly.

Examples:

- JPEG
- MP3
- AAC
- MPEG video

### Lossless vs Lossy Compression

| Basis | Lossless | Lossy |
|---|---|---|
| Data Recovery | Exact recovery possible | Exact recovery not possible |
| Information Loss | No | Yes |
| Compression Ratio | Generally lower | Generally higher |
| Quality | Preserved exactly | May reduce |
| Examples | ZIP, PNG, FLAC | JPEG, MP3, AAC |

**Important:** ZIP is lossless, whereas JPEG and MP3 are commonly lossy formats.

---

## 16. Cryptography

Cryptography is the technique of protecting information by converting readable data into an unreadable or protected form.

It helps provide confidentiality, integrity, authentication and other security services.

### Important Terms

| Term | Meaning |
|---|---|
| Plaintext | Original readable message |
| Ciphertext | Encrypted message |
| Encryption | Converting plaintext into ciphertext |
| Decryption | Converting ciphertext into plaintext |
| Key | Value used by a cryptographic algorithm |
| Cipher | Algorithm used for encryption and decryption |
| Cryptanalysis | Study of analysing and breaking cryptographic systems |

### Basic Cryptographic Process

```text
Plaintext
    |
    v
Encryption + Key
    |
    v
Ciphertext
    |
    v
Decryption + Key
    |
    v
Plaintext
```

### Main Objectives of Cryptography

1. Confidentiality
2. Integrity
3. Authentication
4. Non-repudiation

### 16.1 Confidentiality

Ensures that only authorized users can read the information.

### 16.2 Integrity

Ensures that data has not been modified without authorization.

### 16.3 Authentication

Verifies the identity of a user or system.

### 16.4 Non-Repudiation

Provides evidence that a party performed a particular action, such as signing a message.

---

## 17. Types of Cryptography

Cryptography is broadly divided into:

1. Symmetric Key Cryptography
2. Asymmetric Key Cryptography

| Basis | Symmetric Key | Asymmetric Key |
|---|---|---|
| Keys | Same shared secret key | Public and private key pair |
| Speed | Generally faster | Generally slower |
| Key Distribution | Secure sharing is required | Public key can be distributed openly |
| Scalability | Key management can be difficult | Easier public-key distribution |
| Examples | DES, AES | RSA, ECC |

---

## 18. Symmetric Key Cryptography

Symmetric Key Cryptography uses the same secret key for encryption and decryption.

### Working

1. Sender and receiver share a secret key.
2. Sender encrypts plaintext using the secret key.
3. Ciphertext is transmitted.
4. Receiver decrypts ciphertext using the same key.

### Diagram

```text
             Secret Key
                 |
                 v
Plaintext --> Encryption
                 |
                 v
             Ciphertext
                 |
                 v
             Decryption
                 |
                 v
             Plaintext
                 |
          Same Secret Key
```

### Characteristics

- Same secret key is used for encryption and decryption.
- Generally faster than asymmetric cryptography.
- Suitable for bulk data encryption.
- Secure key distribution is an important challenge.

### Examples

- DES
- 3DES
- AES
- Blowfish
- Twofish

---

## 19. DES (Data Encryption Standard)

DES stands for Data Encryption Standard.

It is a symmetric-key block cipher.

It was developed by IBM and adopted as a U.S. federal standard in 1977.

### Characteristics of DES

| Feature | Value |
|---|---|
| Algorithm Type | Symmetric Key |
| Cipher Type | Block Cipher |
| Block Size | 64 bits |
| Effective Key Size | 56 bits |
| Key Input Size | 64 bits, including 8 parity bits |
| Number of Rounds | 16 |
| Structure | Feistel Network |

### Working of DES

1. Plaintext of 64 bits is given.
2. Initial Permutation is performed.
3. Data is divided into two 32-bit halves.
4. Sixteen Feistel rounds are performed.
5. Final Permutation is applied.
6. A 64-bit ciphertext is produced.

### DES Structure

```text
       64-bit Plaintext
               |
               v
       Initial Permutation
               |
               v
       +---------------+
       |  L0   |  R0   |
       +---------------+
               |
               v
        16 Feistel Rounds
               |
               v
       Final Permutation
               |
               v
       64-bit Ciphertext
```

### Feistel Round

In each round:

L(i) = R(i-1)

R(i) = L(i-1) XOR F(R(i-1), K(i))

Where:

- L = Left half
- R = Right half
- F = Round function
- K(i) = Round key
- XOR = Exclusive OR

### Important DES Facts

- DES is a symmetric-key algorithm.
- DES is a block cipher.
- Block size = 64 bits.
- Effective key size = 56 bits.
- Number of rounds = 16.
- DES uses a Feistel structure.
- DES is considered insecure against modern brute-force attacks because of its short effective key.
- AES replaced DES in modern applications.

---

## 20. Asymmetric Key Cryptography

Asymmetric Key Cryptography uses two mathematically related keys:

1. Public Key
2. Private Key

The public key can be shared openly, whereas the private key must remain secret.

### Working for Confidentiality

1. Receiver generates a public-private key pair.
2. Receiver shares the public key.
3. Sender encrypts the message using the receiver's public key.
4. Receiver decrypts it using the corresponding private key.

### Diagram

```text
Sender                              Receiver
  |                                    |
  |        Receiver's Public Key       |
  |<-----------------------------------|
  |                                    |
  | Encrypt Message                    |
  | Using Public Key                   |
  |                                    |
  |---------- Ciphertext ------------->|
  |                                    |
  |                         Decrypt Using
  |                         Private Key
  |                                    |
  |                         Original Message
```

### Characteristics

- Uses a public-private key pair.
- Solves the problem of distributing a shared secret key.
- Generally slower than symmetric encryption.
- Supports digital signatures.
- Commonly used for key exchange and authentication.

### Examples

- RSA
- ECC
- ElGamal
- Diffie-Hellman (key exchange algorithm)

**Important:** Diffie-Hellman is primarily a key-agreement algorithm, not a direct encryption algorithm.

---

## 21. RSA Algorithm

RSA is an asymmetric-key cryptographic algorithm.

RSA stands for Rivest-Shamir-Adleman, named after its inventors.

It is based on the mathematical difficulty of factoring large composite integers.

### Steps of RSA Algorithm

**Step 1: Choose Two Prime Numbers**

Select two prime numbers:

p = 3

q = 11

**Step 2: Calculate n**

n = p × q

n = 3 × 11

n = 33

**Step 3: Calculate Euler's Totient Function**

φ(n) = (p - 1)(q - 1)

φ(33) = (3 - 1)(11 - 1)

φ(33) = 2 × 10

φ(33) = 20

**Step 4: Select Public Exponent (e)**

Choose e such that:

1 < e < φ(n)

gcd(e, φ(n)) = 1

Choose:

e = 3

**Step 5: Calculate Private Exponent (d)**

Find d such that:

(d × e) mod φ(n) = 1

Here:

(d × 3) mod 20 = 1

Choose:

d = 7

Because:

7 × 3 = 21

21 mod 20 = 1

**Step 6: Public and Private Keys**

Public Key = (e, n)

Public Key = (3, 33)

Private Key = (d, n)

Private Key = (7, 33)

### RSA Encryption

Encryption formula:

C = M^e mod n

Suppose:

M = 4

e = 3

n = 33

C = 4^3 mod 33

C = 64 mod 33

C = 31

Ciphertext = 31

### RSA Decryption

Decryption formula:

M = C^d mod n

M = 31^7 mod 33

M = 4

Original Message = 4

### Important RSA Facts

- RSA is an asymmetric-key algorithm.
- It uses public and private keys.
- It is based on integer factorization difficulty.
- Encryption uses the public key for confidentiality.
- Decryption uses the corresponding private key.
- Digital signatures use the private key for signing and public key for verification.
- Real RSA systems use much larger keys and secure padding schemes; the small numbers above are only for educational demonstration.

---

## 22. Digital Signature

A Digital Signature is a cryptographic mechanism used to verify the authenticity and integrity of a digital message.

It also supports non-repudiation.

### Working

1. Sender creates a hash of the message.
2. Sender signs the hash using the sender's private key.
3. The message and digital signature are sent to the receiver.
4. Receiver verifies the signature using the sender's public key.
5. Receiver compares the verified hash with the hash of the received message.

### Important Facts

- Digital signatures provide authentication and integrity.
- They support non-repudiation.
- The sender signs using a private key.
- The receiver verifies using the corresponding public key.
- A digital signature does not provide confidentiality by itself.

---

## 23. Block Cipher and Stream Cipher

### Block Cipher

A block cipher encrypts data in fixed-size blocks.

Examples:

- DES
- AES

### Stream Cipher

A stream cipher encrypts data one bit or byte at a time using a generated keystream.

Examples:

- ChaCha20
- RC4 (obsolete and insecure)

### Comparison

| Block Cipher | Stream Cipher |
|---|---|
| Encrypts fixed-size blocks | Encrypts a continuous stream |
| Works on blocks of data | Works bit-by-bit or byte-by-byte |
| Examples: DES, AES | Examples: ChaCha20, RC4 |
| May require a mode of operation | Uses a keystream |

---

## 24. Block-Transposition Cipher

A Transposition Cipher is a classical encryption technique in which the positions of plaintext characters are rearranged according to a particular rule.

The characters are not replaced; their positions are changed.

### Example: Simple Columnar Transposition

Suppose the plaintext is:

```text
COMPUTERNETWORK
```

Write the plaintext into rows under a selected number of columns.

For a simple illustration, use 5 columns:

```text
C O M P U
T E R N E
T W O R K
```

Now read the columns from top to bottom:

```text
CTT OEW MRO PNR UEK
```

Ciphertext:

```text
CTTOEWMROPNRUEK
```

### Characteristics

- Rearranges the positions of characters.
- Does not change the characters themselves.
- Uses a permutation or rearrangement key.
- It is a classical cryptographic technique.
- It is not secure for modern communication.

### Transposition vs Substitution Cipher

| Transposition Cipher | Substitution Cipher |
|---|---|
| Rearranges character positions | Replaces characters with other symbols |
| Characters remain unchanged | Characters are changed |
| Example: Rail Fence Cipher | Example: Caesar Cipher |

---

## 25. Symmetric vs Asymmetric Cryptography

| Basis | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared secret key | Public and private keys |
| Speed | Faster | Generally slower |
| Key Distribution | Difficult | Public key can be shared openly |
| Encryption | Same key | Public key for confidentiality |
| Decryption | Same key | Corresponding private key |
| Examples | DES, AES | RSA, ECC |
| Main Use | Bulk data encryption | Key exchange, signatures, authentication |

---

## 26. Important Formulas for BPSC TRE

| Topic | Formula |
|---|---|
| Port Number Size | 16 bits |
| Port Number Range | 0–65,535 |
| TCP Minimum Header | 20 bytes |
| TCP Maximum Header | 60 bytes |
| UDP Header Size | 8 bytes |
| TCP Effective Window | min(rwnd, cwnd) |
| DES Block Size | 64 bits |
| DES Effective Key Size | 56 bits |
| DES Rounds | 16 |
| RSA Modulus | n = p × q |
| RSA Totient | φ(n) = (p - 1)(q - 1) |
| RSA Public Key | (e, n) |
| RSA Private Key | (d, n) |
| RSA Encryption | C = M^e mod n |
| RSA Decryption | M = C^d mod n |
| RSA Key Relation | (d × e) mod φ(n) = 1 |

---

## 27. Important One-Liner Facts for BPSC TRE

1. Transport Layer is the fourth layer of the OSI model.
2. Transport Layer provides process-to-process delivery.
3. TCP and UDP are major Transport Layer protocols.
4. TCP stands for Transmission Control Protocol.
5. UDP stands for User Datagram Protocol.
6. TCP is connection-oriented.
7. UDP is connectionless.
8. TCP provides reliable and ordered byte-stream delivery.
9. UDP does not guarantee delivery or ordering.
10. Port number size is 16 bits.
11. Port number range is 0 to 65,535.
12. Well-known port range is 0–1023.
13. Registered port range is 1024–49151.
14. Dynamic/private port range is 49152–65535.
15. HTTP uses port 80 over TCP.
16. HTTPS uses port 443 over TCP.
17. FTP uses ports 20 and 21 in its traditional TCP mode.
18. SSH uses port 22.
19. Telnet uses port 23.
20. SMTP commonly uses port 25.
21. DNS uses port 53 over UDP and TCP.
22. POP3 uses port 110.
23. IMAP uses port 143.
24. TCP connection is identified by a 4-tuple.
25. TCP minimum header size is 20 bytes.
26. TCP maximum header size is 60 bytes.
27. TCP sequence number field is 32 bits.
28. TCP acknowledgement number field is 32 bits.
29. TCP window size field is 16 bits.
30. TCP checksum field is 16 bits.
31. TCP uses a three-way handshake for connection establishment.
32. Three-way handshake uses SYN, SYN-ACK and ACK.
33. TCP normally uses four segments for connection termination.
34. TCP uses a sliding-window mechanism for flow control.
35. TCP congestion control uses cwnd and ssthresh.
36. Effective TCP sending window is min(rwnd, cwnd).
37. Three duplicate ACKs commonly trigger fast retransmit.
38. UDP header size is 8 bytes.
39. UDP contains four fields.
40. UDP is commonly used for DNS, DHCP, VoIP and real-time applications.
41. TCP provides byte-stream service.
42. UDP preserves individual datagram boundaries.
43. Multiplexing combines data from multiple applications.
44. Demultiplexing delivers data to the correct application.
45. Data compression reduces data size.
46. Lossless compression allows exact reconstruction.
47. Lossy compression permanently removes some information.
48. ZIP is a lossless compression format.
49. JPEG is commonly a lossy image format.
50. Huffman Coding is a lossless compression technique.
51. RLE stands for Run-Length Encoding.
52. Cryptography protects information using cryptographic techniques.
53. Plaintext is the original readable message.
54. Ciphertext is the encrypted message.
55. Symmetric cryptography uses the same secret key for encryption and decryption.
56. Asymmetric cryptography uses public and private keys.
57. DES stands for Data Encryption Standard.
58. DES is a symmetric block cipher.
59. DES block size is 64 bits.
60. DES effective key size is 56 bits.
61. DES uses 16 Feistel rounds.
62. DES is considered insecure against modern brute-force attacks.
63. AES is the modern successor commonly used instead of DES.
64. RSA is an asymmetric cryptographic algorithm.
65. RSA stands for Rivest-Shamir-Adleman.
66. RSA is based on the difficulty of factoring large composite integers.
67. RSA public key is represented as (e, n).
68. RSA private key is represented as (d, n).
69. Digital signatures provide integrity and authentication.
70. Digital signatures do not provide confidentiality by themselves.
71. A transposition cipher rearranges character positions.
72. A substitution cipher replaces characters with other symbols.
73. AES and DES are block ciphers.
74. ChaCha20 is a stream cipher.
75. Diffie-Hellman is a key-agreement algorithm.

---

## 28. Quick Revision Table

| Topic | Important Point |
|---|---|
| Transport Layer | Fourth OSI Layer |
| Main Function | Process-to-process delivery |
| PDU | TCP Segment / UDP Datagram |
| Port Number | 16 bits |
| Well-Known Ports | 0–1023 |
| TCP | Connection-oriented and reliable |
| UDP | Connectionless |
| TCP Header | 20–60 bytes |
| UDP Header | 8 bytes |
| Three-Way Handshake | SYN, SYN-ACK, ACK |
| TCP Termination | Normally four segments |
| Flow Control | Receiver Window |
| Congestion Control | Congestion Window |
| Effective Window | min(rwnd, cwnd) |
| Lossless Compression | Exact recovery |
| Lossy Compression | Information loss |
| Symmetric Cryptography | Same secret key |
| Asymmetric Cryptography | Public-private key pair |
| DES | 64-bit block, 56-bit effective key |
| RSA | Asymmetric cryptography |
| Digital Signature | Authentication and integrity |
| Transposition Cipher | Rearranges characters |

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Excellence.**
