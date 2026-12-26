**The Dheeraj Academy | Computer Networks | BPSC TRE 4.0**

# Chapter 2: Data Link Layer

## 1. Introduction to Data Link Layer

The Data Link Layer is the second layer of the OSI (Open Systems Interconnection) model.

It provides **node-to-node delivery** of data over a physical link.

It receives packets from the Network Layer and converts them into frames before transmitting them through the Physical Layer.

### Main Functions of Data Link Layer

1. Framing
2. Physical Addressing (MAC Address)
3. Flow Control
4. Error Control
5. Access Control
6. Reliable node-to-node delivery

### Data Unit

| OSI Layer | Data Unit |
|---|---|
| Application Layer | Data |
| Transport Layer | Segment / Datagram |
| Network Layer | Packet |
| Data Link Layer | Frame |
| Physical Layer | Bits |

**Important:** The Data Link Layer uses frames as its Protocol Data Unit (PDU).

### Sublayers of Data Link Layer

The IEEE 802 standard divides the Data Link Layer into two sublayers:

| Sublayer | Full Form | Function |
|---|---|---|
| LLC | Logical Link Control | Flow control, error control and interface with Network Layer |
| MAC | Media Access Control | Controls access to the transmission medium and handles MAC addressing |

---

## 2. Framing

Framing is the process of dividing a continuous stream of bits into manageable units called frames.

The receiver uses framing to identify the beginning and end of each frame.

### Methods of Framing

1. Character Count
2. Byte Stuffing
3. Bit Stuffing
4. Physical Layer Coding Violations

### 2.1 Character Count

In this method, a field in the frame header specifies the number of characters or bytes in the frame.

Example:

```text
+-------+----------------------+
| Count |       Data           |
+-------+----------------------+
|   5   | A B C D               |
+-------+----------------------+
```

**Disadvantage:** If the count field becomes corrupted, the receiver may lose synchronization and incorrectly identify frame boundaries.

### 2.2 Byte Stuffing (Character Stuffing)

Byte stuffing is used in byte-oriented framing.

Special bytes are used to indicate the beginning and end of a frame.

If a special control byte appears inside the data, an escape byte is inserted before it.

Example:

```text
FLAG | Data | ESC FLAG | Data | FLAG
```

Here:
- FLAG = Frame delimiter.
- ESC = Escape character.

**Important:** Byte stuffing inserts an escape byte before special data bytes.

### 2.3 Bit Stuffing

Bit stuffing is used in bit-oriented protocols.

A zero bit is inserted after every sequence of five consecutive 1s in the data.

The receiver removes the extra zero bit.

Example:

Original data:

```text
111111
```

After bit stuffing:

```text
1111101
```

**Important:** A 0 is inserted after every five consecutive 1s.

Bit stuffing is used in protocols such as HDLC.

### 2.4 Physical Layer Coding Violations

In this method, reserved or invalid signal patterns are used to identify frame boundaries.

It is possible only when the physical layer encoding scheme has unused signal patterns.

---

## 3. Multiple Access Protocols

When multiple devices share a common communication channel, a method is required to decide which device can transmit data.

These methods are called Multiple Access Protocols.

### Classification of Multiple Access Protocols

```text
Multiple Access Protocols
          |
          |----------------------|
          |                      |
     Random Access          Controlled Access
          |                      |
     ALOHA                  Reservation
     CSMA                   Polling
     CSMA/CD                Token Passing
     CSMA/CA
```

---

## 4. Random Access Protocols

In Random Access Protocols, all stations have equal rights to access the shared communication channel.

Any station can transmit whenever it has data to send.

However, collisions may occur when multiple stations transmit simultaneously.

### Characteristics

- No fixed transmission schedule.
- Stations compete for the shared channel.
- Collisions may occur.
- Retransmission may be required.
- Suitable for shared communication environments.

---

## 5. ALOHA Protocol

ALOHA is a random access protocol used for transmitting data over a shared communication channel.

It was developed at the University of Hawaii.

There are two types:

1. Pure ALOHA
2. Slotted ALOHA

### 5.1 Pure ALOHA

In Pure ALOHA, a station can transmit data whenever it has a frame to send.

If a collision occurs, the station waits for a random period and retransmits the frame.

**Vulnerable Time:**

Vulnerable Time = 2 × T

Where T is the frame transmission time.

**Maximum Throughput:**

S = G × e^(-2G)

Where:
- S = Throughput
- G = Average number of transmission attempts per frame time
- e = 2.718 approximately

Maximum throughput occurs at G = 0.5.

Maximum Throughput = 1 / (2e)

Maximum Throughput ≈ 0.184

Therefore, the maximum efficiency of Pure ALOHA is approximately **18.4%**.

### 5.2 Slotted ALOHA

Slotted ALOHA divides time into equal-sized slots.

A station can transmit only at the beginning of a time slot.

This reduces the probability of collisions.

**Vulnerable Time:**

Vulnerable Time = T

**Maximum Throughput:**

S = G × e^(-G)

Maximum throughput occurs at G = 1.

Maximum Throughput = 1 / e

Maximum Throughput ≈ 0.368

Therefore, the maximum efficiency of Slotted ALOHA is approximately **36.8%**.

### Pure ALOHA vs Slotted ALOHA

| Basis | Pure ALOHA | Slotted ALOHA |
|---|---|---|
| Transmission | Anytime | Beginning of a slot |
| Synchronization | Not required | Required |
| Vulnerable Time | 2T | T |
| Maximum Throughput | 18.4% | 36.8% |
| Collision Probability | Higher | Lower |
| Efficiency | Lower | Higher |

**Exam Tip:**

Slotted ALOHA has twice the maximum throughput of Pure ALOHA.

---

## 6. CSMA (Carrier Sense Multiple Access)

CSMA stands for Carrier Sense Multiple Access.

Before transmitting data, a station first senses the communication channel.

- If the channel is idle, the station may transmit.
- If the channel is busy, the station follows a waiting or backoff procedure.

CSMA reduces collisions compared with ALOHA.

However, collisions are still possible because of propagation delay.

### Types of CSMA

1. 1-Persistent CSMA
2. Non-Persistent CSMA
3. P-Persistent CSMA

### 6.1 1-Persistent CSMA

In 1-Persistent CSMA:

- A station continuously senses the channel.
- If the channel is idle, it transmits immediately with probability 1.
- If the channel is busy, it keeps sensing.
- As soon as the channel becomes idle, it transmits.

**Disadvantage:** Multiple stations waiting for the channel may transmit simultaneously, causing collisions.

### 6.2 Non-Persistent CSMA

In Non-Persistent CSMA:

- A station senses the channel.
- If the channel is idle, it transmits.
- If the channel is busy, it waits for a random period.
- After waiting, it senses the channel again.

**Advantage:** It reduces the probability of collisions.

**Disadvantage:** It may increase waiting time.

### 6.3 P-Persistent CSMA

P-Persistent CSMA is generally used with slotted channels.

When the channel is idle:

- The station transmits with probability P.
- It waits for the next slot with probability (1-P).
- The process continues until transmission occurs or another station occupies the channel.

### Comparison of CSMA Variants

| Feature | 1-Persistent | Non-Persistent | P-Persistent |
|---|---|---|---|
| Channel sensing | Continuous | Before transmission and after random waiting | At slot boundaries |
| If channel is idle | Transmits immediately | Transmits immediately | Transmits with probability P |
| If channel is busy | Keeps sensing | Waits randomly | Follows probabilistic procedure |
| Collision possibility | Higher under contention | Lower | Depends on P |
| Delay | Can be low | Can be high | Depends on P |

---

## 7. CSMA/CD

CSMA/CD stands for Carrier Sense Multiple Access with Collision Detection.

It is used in traditional shared, half-duplex Ethernet.

A station senses the channel before transmission and monitors the medium while transmitting to detect collisions.

### Working of CSMA/CD

1. A station senses the channel.
2. If the channel is idle, it starts transmitting.
3. If the channel is busy, it waits.
4. While transmitting, it detects whether a collision occurs.
5. If a collision occurs, it sends a jam signal.
6. It stops transmitting.
7. It waits for a random backoff period.
8. It attempts retransmission.

### Flow Diagram

```text
       Start
         |
         v
   Sense the Channel
         |
         v
   Is Channel Idle?
      /       \
    Yes        No
     |          |
     v          v
  Transmit   Wait and
   Frame      Sense Again
     |
     v
Collision Detected?
    /       \
   No        Yes
   |          |
   v          v
Successful  Send Jam Signal
Transmission     |
                 v
             Stop Transmission
                 |
                 v
             Backoff Period
                 |
                 v
              Retransmit
```

### Binary Exponential Backoff Algorithm

After a collision, the station waits for a random number of slot times before retransmitting.

After the nth collision, the random value K is selected from:

K = 0 to 2^k - 1

Where:

k = min(n, 10)

Backoff Time = K × Slot Time

In traditional Ethernet:

Slot Time = 512 bit times.

The maximum backoff exponent is 10.

After 16 unsuccessful transmission attempts, Ethernet reports a transmission failure.

**Important Facts:**

- CSMA/CD detects collisions.
- It is associated with traditional shared Ethernet.
- It is not required in modern full-duplex switched Ethernet.
- A jam signal informs other stations about the collision.

---

## 8. CSMA/CA

CSMA/CA stands for Carrier Sense Multiple Access with Collision Avoidance.

It is commonly associated with wireless LANs (IEEE 802.11 Wi-Fi).

Wireless devices cannot reliably detect collisions while transmitting because of the limitations of wireless communication.

Therefore, CSMA/CA attempts to avoid collisions before transmission.

### Working of CSMA/CA

1. The station senses the wireless channel.
2. If the channel is busy, it waits.
3. If the channel is idle for the required time, it selects a random backoff value.
4. The backoff counter decreases while the channel remains idle.
5. If the channel becomes busy, the counter is frozen.
6. When the counter reaches zero, the station transmits.
7. The receiver sends an ACK if the frame is received successfully.
8. If ACK is not received, retransmission may be attempted.

### RTS/CTS Mechanism

RTS = Request to Send

CTS = Clear to Send

Working:

```text
Sender                  Receiver
  |                         |
  |-------- RTS ----------->|
  |<------- CTS -------------|
  |                         |
  |-------- DATA ---------->|
  |<------- ACK -------------|
```

RTS/CTS helps reduce the hidden terminal problem.

### CSMA/CD vs CSMA/CA

| Basis | CSMA/CD | CSMA/CA |
|---|---|---|
| Full Form | Collision Detection | Collision Avoidance |
| Main Purpose | Detect collisions | Reduce the chance of collisions |
| Common Use | Traditional shared Ethernet | Wireless LAN |
| Collision Handling | Detects after collision | Attempts to avoid before transmission |
| ACK | Not the basic collision-detection mechanism | Used in Wi-Fi |
| RTS/CTS | Not normally used | May be used |

**Exam Tip:** CSMA/CD is associated with traditional Ethernet, whereas CSMA/CA is associated with Wi-Fi.

---

## 9. Controlled Access Protocols

Controlled Access Protocols decide which station can transmit data using a coordinated mechanism.

Important methods:

1. Reservation
2. Polling
3. Token Passing

### 9.1 Reservation

A station reserves a time slot before transmitting data.

The reservation process helps avoid collisions.

### 9.2 Polling

A central controller asks each station whether it has data to transmit.

The station can transmit when it receives permission.

**Disadvantage:** If the central controller fails, communication may stop.

### 9.3 Token Passing

A special control frame called a token circulates among stations.

Only the station holding the token can transmit data.

**Advantages:**
- Avoids collisions.
- Provides controlled access.
- Can provide predictable access time.

---

## 10. Sliding Window Protocol

Sliding Window Protocol is used for flow control and reliable data transmission.

It allows multiple frames to be transmitted before receiving acknowledgements, depending on the window size.

A window represents the number of frames that can be sent or accepted at a particular time.

### Important Terms

**Sender Window:** The range of frames that the sender is allowed to transmit.

**Receiver Window:** The range of frames that the receiver is allowed to accept.

**Sequence Number:** A number assigned to each frame to identify it.

**Acknowledgement (ACK):** A message sent by the receiver to confirm successful reception.

### Advantages

1. Efficient use of bandwidth.
2. Supports flow control.
3. Supports error control.
4. Allows multiple outstanding frames.
5. Reduces idle waiting time.

### Types of Sliding Window Protocol

1. Stop-and-Wait ARQ
2. Go-Back-N ARQ
3. Selective Repeat ARQ

---

## 11. Stop-and-Wait Protocol

In Stop-and-Wait, the sender transmits one frame and waits for its acknowledgement before sending the next frame.

### Working

1. Sender sends Frame 0.
2. Receiver receives Frame 0.
3. Receiver sends ACK.
4. Sender receives ACK.
5. Sender sends the next frame.

```text
Sender                  Receiver
  |                         |
  |-------- Frame 0 ------->|
  |<--------- ACK ----------|
  |                         |
  |-------- Frame 1 ------->|
  |<--------- ACK ----------|
```

### Characteristics

- Only one frame can be outstanding.
- Simple to implement.
- Requires less buffer space.
- Inefficient for long-distance or high-speed links.

### Stop-and-Wait ARQ

ARQ stands for Automatic Repeat reQuest.

In Stop-and-Wait ARQ:

- The sender starts a timer after transmitting a frame.
- If ACK arrives, it sends the next frame.
- If ACK does not arrive before timeout, the frame is retransmitted.
- Sequence numbers help identify duplicate frames.

Usually, 1-bit sequence numbers (0 and 1) are sufficient.

### Stop-and-Wait Efficiency

Let:

- Tt = Frame transmission time
- Tp = One-way propagation time
- a = Tp / Tt

Ignoring ACK transmission time and processing delay:

Efficiency = 1 / (1 + 2a)

Where:

a = Propagation Time / Transmission Time

If ACK transmission time is significant, it must also be included in the total cycle time.

**Example:**

If propagation time is 10 ms and transmission time is 5 ms:

a = 10 / 5 = 2

Efficiency = 1 / (1 + 2 × 2)

Efficiency = 1 / 5

Efficiency = 20%

---

## 12. Go-Back-N ARQ

Go-Back-N is a sliding window protocol in which the sender can transmit multiple frames without waiting for individual acknowledgements.

If a frame is lost or damaged, the sender retransmits that frame and all subsequent outstanding frames.

### Working Example

Suppose the sender transmits:

```text
Frame 0
Frame 1
Frame 2
Frame 3
Frame 4
```

Assume Frame 2 is lost.

The receiver accepts Frames 0 and 1 but discards out-of-order Frames 3 and 4.

The sender retransmits:

```text
Frame 2
Frame 3
Frame 4
```

### Characteristics

- Uses cumulative acknowledgements.
- Receiver window size is normally 1.
- Out-of-order frames are discarded.
- Retransmits the erroneous or lost frame and all following outstanding frames.
- Uses a sender window greater than 1.

### Window Size Formula

For m-bit sequence numbers:

Maximum Sender Window Size = 2^m - 1

Receiver Window Size = 1

**Example:**

If m = 3:

Sequence numbers = 2^3 = 8

Maximum Sender Window Size = 8 - 1 = 7

---

## 13. Selective Repeat ARQ

Selective Repeat ARQ is a sliding window protocol in which only lost or damaged frames are retransmitted.

The receiver accepts and buffers correctly received out-of-order frames.

### Working Example

Suppose the sender transmits:

```text
Frame 0
Frame 1
Frame 2
Frame 3
Frame 4
```

Assume Frame 2 is lost.

The receiver accepts Frames 0, 1, 3 and 4.

It stores Frames 3 and 4 in its buffer.

The sender retransmits only Frame 2.

After receiving Frame 2, the receiver can deliver the frames in the correct order.

### Characteristics

- Only erroneous or lost frames are retransmitted.
- Receiver can accept out-of-order frames.
- Requires more buffer space.
- More efficient than Go-Back-N in many error-prone situations.
- More complex to implement.

### Window Size Formula

For m-bit sequence numbers:

Maximum Sender Window Size = 2^(m-1)

Maximum Receiver Window Size = 2^(m-1)

**Example:**

If m = 3:

Sequence numbers = 2^3 = 8

Maximum Sender Window Size = 2^(3-1) = 4

Maximum Receiver Window Size = 4

### Stop-and-Wait vs Go-Back-N vs Selective Repeat

| Basis | Stop-and-Wait | Go-Back-N | Selective Repeat |
|---|---|---|---|
| Frames sent at a time | One | Multiple | Multiple |
| Sender window | 1 | Up to 2^m - 1 | Up to 2^(m-1) |
| Receiver window | 1 | 1 | Up to 2^(m-1) |
| Retransmission | Lost/damaged frame | Lost frame and subsequent outstanding frames | Only lost/damaged frames |
| Out-of-order acceptance | No | No | Yes |
| Buffer requirement | Low | Low at receiver | Higher |
| Complexity | Low | Medium | High |
| Efficiency | Low | Higher | Often highest |

---

## 14. Error Detection and Error Correction

Errors may occur during data transmission because of noise, interference or signal distortion.

### Types of Errors

**1. Single-Bit Error**

Only one bit changes from 0 to 1 or from 1 to 0.

Example:

Sent: 1011001

Received: 1010001

**2. Burst Error**

Two or more bits in a data unit are affected.

Example:

Sent: 101100101

Received: 100011101

The burst length is measured from the first corrupted bit to the last corrupted bit, including any unchanged bits in between.

### Error Detection vs Error Correction

| Error Detection | Error Correction |
|---|---|
| Identifies whether an error occurred | Identifies and corrects errors |
| Usually requires retransmission for recovery | May correct errors without retransmission |
| Examples: Parity, Checksum, CRC | Example: Hamming Code |

---

## 15. Parity Check

Parity Check is a simple error detection technique.

An additional bit called a parity bit is added to the data.

There are two types:

1. Even Parity
2. Odd Parity

### 15.1 Even Parity

The parity bit is selected so that the total number of 1s becomes even.

Example:

Data = 1011001

Number of 1s = 4

Since the number of 1s is already even:

Parity Bit = 0

Transmitted Data = 10110010

### 15.2 Odd Parity

The parity bit is selected so that the total number of 1s becomes odd.

Example:

Data = 1011001

Number of 1s = 4

To make the total number of 1s odd:

Parity Bit = 1

Transmitted Data = 10110011

### Limitation of Parity Check

- Detects all odd numbers of bit errors.
- Cannot detect an even number of bit errors.
- Cannot correct errors by itself.

**Important:** Two-dimensional parity can detect and locate many single-bit errors and can correct a single-bit error under suitable conditions.

---

## 16. Hamming Code

Hamming Code is an error detection and correction technique.

It adds redundant parity bits to the original data.

It is commonly used for single-bit error correction.

### Number of Parity Bits Formula

For m data bits and r parity bits:

2^r >= m + r + 1

Where:
- m = Number of data bits
- r = Number of parity bits

### Example

Suppose the number of data bits is 4.

Find the number of parity bits.

For r = 2:

2^2 >= 4 + 2 + 1

4 >= 7 (False)

For r = 3:

2^3 >= 4 + 3 + 1

8 >= 8 (True)

Therefore:

Number of Parity Bits = 3

Total Bits = 4 + 3 = 7

Hence, Hamming (7,4) code is used.

### Position of Parity Bits

Parity bits are placed at positions that are powers of 2.

For Hamming (7,4):

| Position | Bit Type |
|---|---|
| 1 | P1 |
| 2 | P2 |
| 3 | D1 |
| 4 | P4 |
| 5 | D2 |
| 6 | D3 |
| 7 | D4 |

Parity bit positions:

1, 2, 4, 8, 16, ...

### Parity Bit Coverage

For a Hamming (7,4) code:

- P1 checks positions 1, 3, 5, 7.
- P2 checks positions 2, 3, 6, 7.
- P4 checks positions 4, 5, 6, 7.

### Error Detection Using Syndrome

The receiver calculates the parity checks.

The resulting syndrome identifies the position of a single-bit error.

Example:

Syndrome = 101 (binary)

Binary 101 = Decimal 5

Therefore, bit position 5 is erroneous.

**Important Facts:**

- Standard Hamming Code provides single-bit error correction.
- Hamming (7,4) contains 4 data bits and 3 parity bits.
- Adding an overall parity bit can provide SECDED.

SECDED = Single Error Correction and Double Error Detection.

---

## 17. Checksum

Checksum is an error detection technique used in computer networks.

The sender divides data into fixed-size words and adds them using one's complement arithmetic.

The complement of the sum is transmitted as the checksum.

### Working

1. Divide data into equal-sized words.
2. Add all words using one's complement addition.
3. Take the one's complement of the sum.
4. Send the checksum along with data.
5. Receiver adds all words, including the checksum.
6. If the final result is all 1s, no error is detected.

### Example

Suppose two 8-bit words are:

```text
Word 1 = 10011001
Word 2 = 11100010
```

Add them:

```text
  10011001
+ 11100010
-----------
1 01111011
```

There is a carry beyond 8 bits.

Add the carry back:

```text
  01111011
+ 00000001
-----------
  01111100
```

Take one's complement:

```text
Checksum = 10000011
```

**Important:** Checksum is used in protocols such as IP, TCP and UDP, although the exact checksum rules differ by protocol.

---

## 18. CRC (Cyclic Redundancy Check)

CRC stands for Cyclic Redundancy Check.

It is a powerful error detection technique based on modulo-2 binary division.

CRC uses a generator polynomial.

### Important Concepts

- Dataword: Original data.
- Generator: Divisor used in CRC calculation.
- Remainder: Result obtained after modulo-2 division.
- Codeword: Dataword combined with CRC remainder.

### Modulo-2 Arithmetic

Modulo-2 addition is equivalent to XOR operation.

| A | B | A XOR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

There is no carry or borrow in modulo-2 arithmetic.

### CRC Calculation Steps

1. Identify the dataword.
2. Identify the generator.
3. If the generator has degree r, append r zeros to the dataword.
4. Divide the resulting bit sequence by the generator using modulo-2 division.
5. Obtain the remainder.
6. Replace the appended zeros with the remainder.
7. Transmit the resulting codeword.

### Example

Dataword = 1101

Generator = 1011

The generator has 4 bits.

Therefore, its degree is 3.

Append 3 zeros:

```text
1101000
```

Perform modulo-2 division by 1011.

Remainder = 001

Therefore:

CRC = 001

Codeword = 1101001

**Important:** The receiver divides the received codeword by the same generator. A non-zero remainder indicates that an error is detected.

### Parity vs Checksum vs CRC

| Basis | Parity | Checksum | CRC |
|---|---|---|---|
| Technique | Parity bit | One's complement addition | Modulo-2 division |
| Complexity | Low | Medium | Higher |
| Error detection capability | Limited | Better than simple parity | Strong |
| Common use | Simple error detection | IP, TCP, UDP | Ethernet and other link protocols |
| Error correction | No | No | No |

---

## 19. Ethernet

Ethernet is a widely used LAN technology.

It is standardized under IEEE 802.3.

Ethernet commonly uses MAC addresses to identify devices on a local network.

### Ethernet Frame Format

A standard Ethernet II frame contains:

| Field | Size |
|---|---:|
| Preamble | 7 bytes |
| Start Frame Delimiter (SFD) | 1 byte |
| Destination MAC Address | 6 bytes |
| Source MAC Address | 6 bytes |
| Type | 2 bytes |
| Data and Padding | 46–1500 bytes |
| Frame Check Sequence (FCS) | 4 bytes |

**Important:** The minimum Ethernet frame size is 64 bytes and the maximum is 1518 bytes, excluding the preamble and SFD.

If VLAN tagging is used, the maximum frame size is generally 1522 bytes, excluding preamble and SFD.

### Ethernet Frame Structure

```text
+----------+-----+-------------+----------+------+-------------+------+
| Preamble | SFD | Destination | Source   | Type | Data/Pad    | FCS  |
+----------+-----+-------------+----------+------+-------------+------+
| 7 bytes  | 1 B | 6 bytes     | 6 bytes  | 2 B  | 46-1500 B   | 4 B  |
+----------+-----+-------------+----------+------+-------------+------+
```

### MAC Address

MAC stands for Media Access Control.

A standard MAC address is 48 bits (6 bytes).

Example:

```text
00:1A:2B:3C:4D:5E
```

### Characteristics of Ethernet

- Standard: IEEE 802.3
- MAC address: 48 bits
- Frame-based communication
- Uses CSMA/CD in traditional shared half-duplex Ethernet.
- Modern switched full-duplex Ethernet does not use CSMA/CD.

---

## 20. Token Bus

Token Bus is a LAN access method standardized under IEEE 802.4.

It uses a physical bus topology but a logical ring for token passing.

### Working

1. A token circulates among stations in a logical sequence.
2. Only the station holding the token can transmit.
3. After transmission, the station passes the token to the next station.

### Characteristics

- Physical topology: Bus
- Logical topology: Ring
- Access method: Token Passing
- Collisions are avoided through controlled access.

---

## 21. Token Ring

Token Ring is a LAN technology standardized under IEEE 802.5.

It uses token passing to control access to the network.

### Working

1. A token circulates around the ring.
2. A station waits until it receives the free token.
3. The station captures the token and transmits data.
4. The frame travels around the ring.
5. The destination copies the data.
6. The frame returns to the sender, which removes it and releases a new token.

### Characteristics

- Uses token passing.
- Logical ring topology.
- Avoids collisions.
- Provides controlled access to the network.

### Token Bus vs Token Ring

| Basis | Token Bus | Token Ring |
|---|---|---|
| IEEE Standard | 802.4 | 802.5 |
| Physical Topology | Bus | Ring |
| Logical Topology | Ring | Ring |
| Access Method | Token Passing | Token Passing |
| Collision | Avoided | Avoided |

---

## 22. FDDI

FDDI stands for Fiber Distributed Data Interface.

It is a high-speed LAN technology that uses optical fibre.

### Characteristics

- Uses optical fibre.
- Data rate: 100 Mbps.
- Uses token passing.
- Uses dual counter-rotating rings.
- Provides fault tolerance through its dual-ring architecture.
- Can be used for campus backbone networks.

### Dual Ring Architecture

```text
        Primary Ring
   ----------------------->
  /                         \
 A                           B
  \                         /
   <-----------------------
        Secondary Ring
```

The secondary ring can provide an alternate path if the primary ring fails, depending on the network configuration.

### Important Facts

- FDDI uses a dual-ring architecture.
- Standard data rate is 100 Mbps.
- It commonly uses optical fibre.
- It uses token passing.

---

## 23. Manchester Encoding

Manchester Encoding is a digital line coding technique.

Each bit is represented by a transition in the middle of the bit period.

The transition direction represents whether the bit is 0 or 1.

There are two commonly discussed conventions:

- IEEE 802.3 convention: 0 = High-to-Low transition; 1 = Low-to-High transition.
- Some textbook conventions use the opposite mapping.

**Important:** Always check the convention specified in the question.

### Characteristics

1. Every bit has a mid-bit transition.
2. Provides clock synchronization.
3. It is self-clocking.
4. Requires more signal transitions than some other encoding methods.
5. It uses more bandwidth than NRZ encoding in many comparisons.

### Manchester vs Differential Manchester

| Basis | Manchester | Differential Manchester |
|---|---|---|
| Mid-bit transition | Always present | Always present |
| Bit representation | Transition direction | Presence or absence of transition at beginning |
| Clock synchronization | Yes | Yes |
| Polarity sensitivity | More sensitive | Less sensitive |

---

## 24. Important Formulas for BPSC TRE

| Topic | Formula |
|---|---|
| Pure ALOHA Throughput | S = G × e^(-2G) |
| Pure ALOHA Maximum Throughput | 1 / (2e) ≈ 0.184 |
| Pure ALOHA Vulnerable Time | 2T |
| Slotted ALOHA Throughput | S = G × e^(-G) |
| Slotted ALOHA Maximum Throughput | 1 / e ≈ 0.368 |
| Slotted ALOHA Vulnerable Time | T |
| Hamming Parity Bits | 2^r >= m + r + 1 |
| Go-Back-N Maximum Window | 2^m - 1 |
| Selective Repeat Maximum Window | 2^(m-1) |
| Stop-and-Wait Efficiency | 1 / (1 + 2a) |
| Propagation Ratio | a = Tp / Tt |
| Ethernet MAC Address | 48 bits |
| FDDI Data Rate | 100 Mbps |

Where:

- G = Offered load
- S = Throughput
- T = Frame transmission time
- e = 2.718 approximately
- m = Number of sequence number bits
- r = Number of parity bits
- Tp = One-way propagation time
- Tt = Frame transmission time

---

## 25. Important Differences for Quick Revision

### ALOHA vs CSMA

| ALOHA | CSMA |
|---|---|
| Transmits without sensing the channel first | Senses the channel before transmission |
| Higher collision possibility | Lower collision possibility |
| Simpler | More efficient under suitable conditions |

### CSMA/CD vs CSMA/CA

| CSMA/CD | CSMA/CA |
|---|---|
| Collision Detection | Collision Avoidance |
| Traditional Ethernet | Wireless LAN |
| Detects collision | Attempts to prevent collision |
| Uses jam signal | Uses mechanisms such as backoff and ACK |

### Go-Back-N vs Selective Repeat

| Go-Back-N | Selective Repeat |
|---|---|
| Retransmits multiple frames after an error | Retransmits only affected frames |
| Receiver window = 1 | Receiver window can be greater than 1 |
| Less receiver buffering | More receiver buffering |
| Simpler | More complex |

### Error Detection vs Error Correction

| Error Detection | Error Correction |
|---|---|
| Detects errors | Detects and corrects errors |
| Parity, Checksum, CRC | Hamming Code |

---

## 26. Important One-Liner Facts for BPSC TRE

1. Data Link Layer is the second layer of the OSI model.
2. The PDU of the Data Link Layer is Frame.
3. Data Link Layer provides node-to-node delivery.
4. MAC stands for Media Access Control.
5. LLC stands for Logical Link Control.
6. Framing divides a bit stream into frames.
7. Byte stuffing is used in byte-oriented protocols.
8. Bit stuffing is used in bit-oriented protocols.
9. A zero is inserted after five consecutive 1s in bit stuffing.
10. ALOHA was developed at the University of Hawaii.
11. Pure ALOHA has a maximum throughput of approximately 18.4%.
12. Slotted ALOHA has a maximum throughput of approximately 36.8%.
13. Vulnerable time of Pure ALOHA is 2T.
14. Vulnerable time of Slotted ALOHA is T.
15. CSMA stands for Carrier Sense Multiple Access.
16. 1-Persistent CSMA transmits immediately when the channel becomes idle.
17. Non-Persistent CSMA waits for a random time when the channel is busy.
18. P-Persistent CSMA is generally used with slotted channels.
19. CSMA/CD stands for Carrier Sense Multiple Access with Collision Detection.
20. CSMA/CA stands for Carrier Sense Multiple Access with Collision Avoidance.
21. Traditional shared Ethernet uses CSMA/CD.
22. Wi-Fi uses CSMA/CA.
23. RTS stands for Request to Send.
24. CTS stands for Clear to Send.
25. Sliding Window Protocol supports flow control and error control.
26. Stop-and-Wait sends one frame at a time.
27. ARQ stands for Automatic Repeat reQuest.
28. Go-Back-N uses cumulative acknowledgements.
29. Go-Back-N receiver window size is 1.
30. Selective Repeat retransmits only lost or damaged frames.
31. Selective Repeat accepts and buffers out-of-order frames.
32. For m-bit sequence numbers, Go-Back-N maximum sender window size is 2^m - 1.
33. For m-bit sequence numbers, Selective Repeat maximum window size is 2^(m-1).
34. Parity Check uses an additional parity bit.
35. Even parity makes the total number of 1s even.
36. Odd parity makes the total number of 1s odd.
37. Hamming Code is used for error correction.
38. Hamming (7,4) has 4 data bits and 3 parity bits.
39. Hamming parity bits are placed at powers of 2.
40. SECDED means Single Error Correction and Double Error Detection.
41. Checksum uses one's complement arithmetic.
42. CRC stands for Cyclic Redundancy Check.
43. CRC uses modulo-2 binary division.
44. XOR is used in modulo-2 arithmetic.
45. Ethernet is standardized under IEEE 802.3.
46. Token Bus is standardized under IEEE 802.4.
47. Token Ring is standardized under IEEE 802.5.
48. FDDI stands for Fiber Distributed Data Interface.
49. FDDI commonly uses optical fibre.
50. FDDI has a standard data rate of 100 Mbps.
51. FDDI uses dual counter-rotating rings.
52. Ethernet MAC address is 48 bits.
53. A standard Ethernet II frame has a minimum size of 64 bytes.
54. A standard Ethernet II frame has a maximum size of 1518 bytes without VLAN tagging.
55. Manchester Encoding has a transition in the middle of every bit period.
56. Manchester Encoding is self-clocking.
57. Token Passing avoids collisions through controlled access.
58. Token Bus has a physical bus and logical ring topology.
59. Token Ring uses a logical ring.
60. Modern full-duplex switched Ethernet does not require CSMA/CD.

---

## 27. Quick Revision Table

| Topic | Most Important Point |
|---|---|
| Data Link Layer | Second OSI layer |
| PDU | Frame |
| Main Functions | Framing, flow control, error control |
| Sublayers | LLC and MAC |
| Byte Stuffing | Inserts escape byte |
| Bit Stuffing | Inserts 0 after five consecutive 1s |
| Pure ALOHA | 18.4% maximum efficiency |
| Slotted ALOHA | 36.8% maximum efficiency |
| CSMA | Senses the channel |
| CSMA/CD | Traditional shared Ethernet |
| CSMA/CA | Wireless LAN |
| Stop-and-Wait | One frame at a time |
| Go-Back-N | Retransmits subsequent outstanding frames |
| Selective Repeat | Retransmits only affected frames |
| Parity | Simple error detection |
| Hamming Code | Error correction |
| Checksum | One's complement addition |
| CRC | Modulo-2 division |
| Ethernet | IEEE 802.3 |
| Token Bus | IEEE 802.4 |
| Token Ring | IEEE 802.5 |
| FDDI | 100 Mbps, dual ring |
| Manchester | Mid-bit transition |

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Excellence.**
