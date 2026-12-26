**The Dheeraj Academy | Computer Networks | BPSC TRE 4.0**

# Chapter 1: Basics of Computer Networks

## 1.1 What is a Computer Network?

A **Computer Network** is a collection of two or more interconnected computers and devices that communicate with each other to exchange data and share resources.

A network allows computers to share:

- Files and information.
- Printers and other hardware.
- Internet connections.
- Software and applications.
- Storage resources.

### Examples of Computer Networks

1. Computers connected in a school laboratory.
2. Computers connected in an office.
3. Banking networks.
4. Internet.
5. Railway reservation systems.
6. Mobile communication networks.

### Basic Components of a Computer Network

1. **Sender:** Device that sends data.
2. **Receiver:** Device that receives data.
3. **Message:** Information being transmitted.
4. **Transmission Medium:** Path through which data travels.
5. **Protocol:** Rules governing communication.

### Basic Communication Model

```text
+----------+       Transmission       +----------+
|  Sender  | -----------------------> | Receiver |
+----------+          Medium          +----------+
       |                                  |
       +------------ Message -------------+
```

---

## 1.2 Goals of Computer Networks

The major goals of computer networks are:

### 1. Resource Sharing

Allows users to share hardware, software and data.

Example: Multiple computers using the same printer.

### 2. Communication

Allows users to communicate through email, messaging and video conferencing.

### 3. High Reliability

Network services can remain available through backup systems and alternate paths.

### 4. Cost Reduction

Shared resources reduce the need to purchase separate hardware and software for every user.

### 5. Scalability

Networks can be expanded by adding more computers, servers and devices.

### 6. Distributed Processing

Tasks can be divided among multiple connected computers.

### 7. Data Sharing

Users can access and exchange information across different systems.

### 8. Remote Access

Users can access network resources from distant locations.

---

## 1.3 Applications of Computer Networks

Computer networks are used in almost every field.

| Application | Description |
|---|---|
| Business | Communication, data sharing and online transactions |
| Education | Online classes, digital libraries and examinations |
| Banking | ATM, online banking and fund transfers |
| Healthcare | Telemedicine and sharing medical records |
| E-Commerce | Online shopping and digital payments |
| Entertainment | Online gaming, video streaming and music |
| Government | E-Governance and online public services |
| Communication | Email, messaging and video conferencing |
| Transportation | Railway and airline reservation systems |
| Research | Sharing scientific data and computing resources |

### Important Examples

- E-mail: Electronic communication.
- E-commerce: Buying and selling products online.
- Video conferencing: Real-time audio and video communication.
- Cloud computing: Accessing computing resources over a network.
- Online banking: Performing financial transactions through networks.

---

## 1.4 Data Communication

**Data Communication** is the exchange of data between two or more devices through a transmission medium.

Data may be transmitted in the form of text, numbers, images, audio or video.

### Components of Data Communication

There are five basic components:

1. Sender.
2. Receiver.
3. Message.
4. Transmission Medium.
5. Protocol.

### Data Communication Model

```text
+--------+       +------------------+       +----------+
| Sender | ----> | Transmission     | ----> | Receiver |
|        |       | Medium           |       |          |
+--------+       +------------------+       +----------+
    |                                           |
    +---------------- Message ------------------+

             Protocol controls communication
```

### 1. Sender

The sender is the device that generates and transmits data.

Examples:

- Computer.
- Smartphone.
- Server.

### 2. Receiver

The receiver is the device that receives transmitted data.

Examples:

- Laptop.
- Printer.
- Mobile phone.

### 3. Message

The message is the information being communicated.

Examples:

- Text.
- Images.
- Audio.
- Video.

### 4. Transmission Medium

The transmission medium is the physical or wireless path through which data travels.

Examples:

- Twisted pair cable.
- Coaxial cable.
- Optical fibre.
- Radio waves.

### 5. Protocol

A protocol is a set of rules that governs data communication.

Examples:

- TCP.
- IP.
- HTTP.
- FTP.
- SMTP.

### Characteristics of Effective Data Communication

The four important characteristics are:

1. **Delivery:** Data must reach the correct destination.
2. **Accuracy:** Data must be delivered without errors.
3. **Timeliness:** Data must arrive within the required time.
4. **Jitter:** Variation in packet arrival time should be controlled, especially for audio and video.

---

## 1.5 Data Representation

Data can be represented in different forms during communication.

### 1. Text

Text is represented using character encoding schemes.

Examples:

- ASCII.
- Unicode.
- UTF-8.

### 2. Numbers

Numbers are represented in binary form.

Example:

Decimal 10 = Binary 1010.

### 3. Images

Images are represented using pixels.

Each pixel contains information about colour and intensity.

### 4. Audio

Audio is represented as digital samples after sampling and quantization.

### 5. Video

Video consists of a sequence of images or frames, usually accompanied by audio.

---

## 1.6 Transmission Modes

**Transmission Mode** defines the direction in which data can flow between two communicating devices.

There are three main transmission modes:

1. Simplex.
2. Half-Duplex.
3. Full-Duplex.

### 1. Simplex Mode

In Simplex Mode, communication takes place in only one direction.

One device sends data, and the other device receives it.

```text
+--------+       Data       +----------+
| Sender | ---------------> | Receiver |
+--------+                  +----------+
```

Examples:

- Traditional television broadcasting.
- Traditional radio broadcasting.
- Keyboard-to-computer communication as a simplified example.

Characteristics:

- One-way communication.
- No reverse data transmission.
- Simple communication arrangement.

### 2. Half-Duplex Mode

In Half-Duplex Mode, communication takes place in both directions, but only one direction at a time.

```text
+--------+    Data    +----------+
|   A    | ---------> |    B     |
|        | <--------- |          |
+--------+    Data    +----------+

Only one direction at a time
```

Examples:

- Walkie-talkie.
- Certain two-way radio systems.

Characteristics:

- Two-way communication.
- Both devices can transmit and receive.
- Simultaneous transmission is not possible.

### 3. Full-Duplex Mode

In Full-Duplex Mode, communication takes place in both directions simultaneously.

```text
+--------+  Data A to B  +----------+
|   A    | ------------> |    B     |
|        | <------------ |          |
+--------+  Data B to A  +----------+

Simultaneous communication
```

Examples:

- Telephone conversation.
- Modern switched Ethernet links.

Characteristics:

- Two-way communication.
- Simultaneous sending and receiving.
- Better communication efficiency for interactive applications.

### Comparison of Transmission Modes

| Feature | Simplex | Half-Duplex | Full-Duplex |
|---|---|---|---|
| Direction | One-way | Both ways | Both ways |
| Simultaneous communication | No | No | Yes |
| Return communication | Not available | Available at a different time | Available simultaneously |
| Example | Radio broadcast | Walkie-talkie | Telephone |

### Important Exam Facts

- Simplex: One-way communication.
- Half-Duplex: Both directions, one at a time.
- Full-Duplex: Both directions simultaneously.
- Walkie-talkie is a common example of Half-Duplex.
- Telephone communication is a common example of Full-Duplex.

---

## 1.7 Network Criteria

A computer network is generally evaluated using three major criteria:

1. Performance.
2. Reliability.
3. Security.

### 1. Performance

Performance refers to how efficiently a network transfers data.

It can be measured using:

- Bandwidth.
- Throughput.
- Delay.
- Response time.
- Latency.

### 2. Reliability

Reliability refers to the ability of a network to operate correctly and continuously.

It depends on:

- Failure frequency.
- Recovery time.
- Fault tolerance.
- Backup systems.

### 3. Security

Security protects network data and resources against unauthorized access and attacks.

Important security requirements:

- Confidentiality.
- Integrity.
- Availability.

These three requirements are known as the **CIA Triad**.

### CIA Triad

| Component | Meaning |
|---|---|
| Confidentiality | Data is accessible only to authorized users |
| Integrity | Data remains accurate and unmodified without authorization |
| Availability | Network resources remain accessible when required |

### Important Terms

#### Bandwidth

Bandwidth refers to the capacity of a communication channel.

It may be measured in bits per second or, in some contexts, in hertz.

#### Throughput

Throughput is the actual amount of data successfully transferred per unit of time.

#### Latency

Latency is the time taken for data to travel from source to destination.

#### Jitter

Jitter is the variation in packet delay.

### Bandwidth vs Throughput

| Bandwidth | Throughput |
|---|---|
| Maximum or rated channel capacity | Actual achieved data transfer rate |
| Represents potential capacity | Represents actual performance |
| Usually higher than throughput | Usually lower than or equal to effective capacity |

### Important Formulas

Throughput = Amount of Data Transferred / Time Taken

Transmission Delay = Packet Size in Bits / Transmission Rate in Bits per Second

Example:

Packet Size = 10,000 bits

Transmission Rate = 1,000,000 bits per second

Transmission Delay = 10,000 / 1,000,000

Transmission Delay = 0.01 seconds

---

## 1.8 Connection Types

A network connection can be classified according to the number of devices sharing a communication link.

The two basic types are:

1. Point-to-Point Connection.
2. Multipoint Connection.

### 1. Point-to-Point Connection

A dedicated link connects exactly two devices.

```text
+----------+                 +----------+
| Device A | --------------> | Device B |
+----------+                 +----------+
```

Characteristics:

- Dedicated communication link.
- Connects two devices.
- Link capacity is not shared with other devices.

Example:

A direct communication link between two routers.

### 2. Multipoint Connection

A single communication link is shared by multiple devices.

It is also called a Multidrop Connection.

```text
              +----------+
              | Device A |
              +-----+----+
                    |
      +-------------+-------------+
      |             |             |
+-----+----+   +----+-----+   +---+------+
| Device B |   | Device C |   | Device D |
+----------+   +----------+   +----------+
```

Characteristics:

- Multiple devices share a communication link.
- Channel capacity may be shared.
- Requires coordination among devices.

### Point-to-Point vs Multipoint

| Point-to-Point | Multipoint |
|---|---|
| Connects two devices | Connects multiple devices |
| Dedicated link | Shared link |
| Capacity is dedicated to the two endpoints | Capacity is shared |
| Simpler communication | Requires shared-medium coordination |

---

## 1.9 Network Topology

**Network Topology** refers to the physical or logical arrangement of devices and communication links in a network.

### Types of Network Topology

1. Bus Topology.
2. Star Topology.
3. Ring Topology.
4. Mesh Topology.
5. Tree Topology.
6. Hybrid Topology.

### 1. Bus Topology

In Bus Topology, all devices are connected to a single main communication cable called the backbone.

```text
        Backbone Cable
=================================
     |          |          |
     |          |          |
  +------+   +------+   +------+
  | PC 1 |   | PC 2 |   | PC 3 |
  +------+   +------+   +------+
```

Characteristics:

- Uses a common backbone cable.
- Data is transmitted through the shared medium.
- Terminators are used at both ends in traditional bus networks.
- Failure of the backbone can affect the entire network.

Advantages:

- Simple structure.
- Less cable required in small networks.
- Low installation cost for small setups.

Disadvantages:

- Backbone failure can stop communication.
- Difficult fault detection.
- Performance decreases as network traffic increases.
- Collisions may occur in shared-medium Ethernet.

### 2. Star Topology

In Star Topology, all devices are connected to a central device such as a switch or hub.

```text
             +------+
             | PC 1 |
             +--+---+
                |
                |
+------+    +---+----+    +------+
| PC 2 |----| Switch |----| PC 3 |
+------+    +---+----+    +------+
                |
             +--+---+
             | PC 4 |
             +------+
```

Characteristics:

- Uses a central connecting device.
- Easy to install and manage.
- Common in modern LANs.

Advantages:

- Easy fault detection.
- Failure of one cable generally affects only one device.
- Easy to add or remove devices.
- Centralized management.

Disadvantages:

- Failure of the central device affects the network.
- Requires more cable than some bus arrangements.

### 3. Ring Topology

In Ring Topology, each device is connected to two neighbouring devices, forming a closed loop.

```text
       +------+
       | PC 1 |
       +--+---+
          |
          |
+------+  |  +------+
| PC 4 |--+--| PC 2 |
+------+     +--+---+
                |
             +--+---+
             | PC 3 |
             +------+
```

Characteristics:

- Devices form a closed loop.
- Data travels around the ring.
- Some ring networks use token passing.
- Traditional ring designs may be disrupted by a link or device failure unless protection is provided.

Advantages:

- Predictable access in token-based networks.
- Can avoid collisions through controlled access.

Disadvantages:

- Traditional single-ring failure can affect the network.
- Adding or removing devices may disrupt communication.
- Troubleshooting can be difficult.

### 4. Mesh Topology

In Mesh Topology, devices are connected through multiple links.

There are two types:

- Full Mesh.
- Partial Mesh.

#### Full Mesh Topology

Every device is directly connected to every other device.

```text
       A -------- B
       |\        /|
       | \      / |
       |  \    /  |
       |   \  /   |
       |    \/    |
       |    /\    |
       |   /  \   |
       |  /    \  |
       | /      \ |
       |/        \|
       C -------- D
```

Number of links in a full mesh:

n(n - 1) / 2

Where n = Number of devices.

Example:

For 4 devices:

Number of Links = 4(4 - 1) / 2

= 4 × 3 / 2

= 6 links

#### Partial Mesh Topology

Only some devices have direct connections to other devices.

Advantages:

- High reliability.
- Multiple communication paths.
- Better fault tolerance.

Disadvantages:

- High installation cost.
- Requires more cabling.
- Complex maintenance.

### 5. Tree Topology

Tree Topology is a hierarchical topology that combines characteristics of star and bus topologies.

```text
                Root
                 |
          +------+------+
          |             |
        Switch A      Switch B
          |             |
       +--+--+       +--+--+
       |     |       |     |
      PC1   PC2     PC3   PC4
```

Characteristics:

- Hierarchical arrangement.
- Uses a root or central backbone structure.
- Suitable for large networks.

Advantages:

- Easy to expand.
- Supports hierarchical management.
- Suitable for large organizations.

Disadvantages:

- Failure of the main backbone can affect multiple segments.
- Requires more cabling.
- Configuration can be complex.

### 6. Hybrid Topology

Hybrid Topology combines two or more different network topologies.

Examples:

- Star-Bus.
- Star-Ring.
- Star-Mesh.

Advantages:

- Flexible.
- Scalable.
- Can be designed according to network requirements.

Disadvantages:

- Complex design.
- Higher cost.
- Maintenance may be difficult.

### Comparison of Network Topologies

| Topology | Structure | Main Advantage | Main Disadvantage |
|---|---|---|---|
| Bus | Common backbone | Simple and inexpensive for small setups | Backbone failure |
| Star | Central device | Easy management | Central device failure |
| Ring | Closed loop | Controlled access in token networks | Traditional ring failure |
| Mesh | Multiple links | High reliability | High cost |
| Tree | Hierarchical | Scalable | Backbone dependency |
| Hybrid | Combination | Flexible | Complex design |

### Important Mesh Formula

Number of links in Full Mesh = n(n - 1) / 2

Number of Ports Required per Device in Full Mesh = n - 1

Example:

For 5 devices:

Number of Links = 5(5 - 1) / 2

= 10 links

Ports per Device = 5 - 1

= 4 ports

---

## 1.10 Types of Networks: LAN, MAN and WAN

Networks can be classified according to their geographical coverage.

The major types are:

1. LAN.
2. MAN.
3. WAN.

### 1. LAN (Local Area Network)

A **Local Area Network** connects computers and devices within a limited geographical area.

Examples:

- Home network.
- School computer laboratory.
- Office network.
- College campus network.

Characteristics:

- Covers a small geographical area.
- Usually offers high data transfer rates.
- Generally privately managed.
- Commonly uses Ethernet or Wi-Fi.

Advantages:

- High-speed communication.
- Resource sharing.
- Low operating cost for a small area.
- Easy administration.

Disadvantages:

- Limited geographical coverage.
- Requires network maintenance.
- Security risks if not properly configured.

### 2. MAN (Metropolitan Area Network)

A **Metropolitan Area Network** connects multiple LANs across a city or metropolitan area.

Examples:

- City-wide university network.
- Municipal communication network.
- Network connecting multiple offices across a city.

Characteristics:

- Larger than LAN.
- Smaller than WAN.
- Covers a city or metropolitan region.
- May be operated by service providers or large organizations.

### 3. WAN (Wide Area Network)

A **Wide Area Network** connects networks over large geographical areas.

Examples:

- Banking networks across countries.
- National railway reservation networks.
- The Internet.

Characteristics:

- Covers large geographical areas.
- Connects multiple LANs and MANs.
- May use leased lines, fibre, satellite and other communication technologies.
- Often uses service-provider infrastructure.

### Comparison of LAN, MAN and WAN

| Feature | LAN | MAN | WAN |
|---|---|---|---|
| Full Form | Local Area Network | Metropolitan Area Network | Wide Area Network |
| Coverage | Small area | City or metropolitan area | Large geographical area |
| Ownership | Often private | Private or service-provider operated | Often involves multiple service providers |
| Speed | Usually high | Depends on technology | Depends on technology |
| Example | Office network | City-wide network | Internet |

### Other Network Types

#### PAN (Personal Area Network)

A Personal Area Network connects personal devices over a short distance.

Examples:

- Bluetooth connection.
- Smartphone connected to wireless earbuds.
- Personal hotspot.

#### WLAN (Wireless Local Area Network)

A WLAN is a LAN that uses wireless communication, commonly Wi-Fi.

#### CAN (Campus Area Network)

A Campus Area Network connects multiple LANs within a campus or institutional area.

Examples:

- University campus.
- Large corporate campus.

#### SAN (Storage Area Network)

A Storage Area Network is a specialized high-speed network that provides access to shared storage devices.

---

## 1.11 OSI Model

**OSI stands for Open Systems Interconnection.**

The OSI Model is a seven-layer reference model developed by the International Organization for Standardization (ISO).

It describes how data communication takes place between networked systems.

The OSI Model divides network communication into seven layers.

### Seven Layers of OSI Model

From top to bottom:

1. Application Layer.
2. Presentation Layer.
3. Session Layer.
4. Transport Layer.
5. Network Layer.
6. Data Link Layer.
7. Physical Layer.

### OSI Model Diagram

```text
+-----------------------------+
| 7. Application Layer        |
+-----------------------------+
| 6. Presentation Layer       |
+-----------------------------+
| 5. Session Layer            |
+-----------------------------+
| 4. Transport Layer          |
+-----------------------------+
| 3. Network Layer            |
+-----------------------------+
| 2. Data Link Layer          |
+-----------------------------+
| 1. Physical Layer           |
+-----------------------------+
```

### Mnemonic to Remember OSI Layers

Top to Bottom:

**A P S T N D P**

All People Seem To Need Data Processing.

Bottom to Top:

**P D N T S P A**

Please Do Not Throw Sausage Pizza Away.

### Layer 1: Physical Layer

The Physical Layer is the lowest layer of the OSI Model.

It is responsible for transmitting raw bits over a physical communication medium.

Functions:

- Bit transmission.
- Defines electrical and optical signals.
- Defines connectors and cables.
- Defines data transmission rate.
- Defines physical topology.
- Defines transmission modes.
- Handles physical signalling.

Examples of technologies and standards associated with this layer:

- Ethernet physical standards.
- Fibre-optic transmission.
- RS-232 physical signalling.
- Physical connectors.

**Data Unit:** Bits.

### Layer 2: Data Link Layer

The Data Link Layer provides node-to-node delivery over a link.

Functions:

- Framing.
- Physical addressing.
- Error detection.
- Error handling and flow control in protocols that provide these functions.
- Media access control.
- Link management.

It is commonly divided into two sublayers:

1. LLC (Logical Link Control).
2. MAC (Media Access Control).

**Data Unit:** Frame.

Examples:

- Ethernet.
- PPP.
- HDLC.
- IEEE 802.11 MAC.

### Layer 3: Network Layer

The Network Layer is responsible for logical addressing and routing packets between different networks.

Functions:

- Logical addressing.
- Routing.
- Packet forwarding.
- Internetworking.
- Fragmentation in IPv4.

Examples:

- IPv4.
- IPv6.
- Routing protocols such as OSPF and RIP.

**Data Unit:** Packet.

### Layer 4: Transport Layer

The Transport Layer provides process-to-process communication between applications on different hosts.

Functions:

- Segmentation and reassembly.
- Port addressing.
- Multiplexing and demultiplexing.
- Connection management.
- Flow control.
- Error recovery and reliable delivery when provided by the protocol.

Examples:

- TCP.
- UDP.

**Data Unit:** Segment (TCP) or Datagram (UDP).

### Layer 5: Session Layer

The Session Layer manages sessions or dialogues between communicating applications.

Functions:

- Session establishment.
- Session maintenance.
- Session termination.
- Dialog control.
- Synchronization and checkpoints.

Examples of session-related functions may be implemented by application protocols or libraries in real networks.

**Data Unit:** Data.

### Layer 6: Presentation Layer

The Presentation Layer is responsible for data representation and transformation.

Functions:

- Data translation.
- Character encoding conversion.
- Data compression.
- Data encryption and decryption.

Examples:

- ASCII.
- Unicode.
- JPEG.
- MPEG.
- Data serialization formats.

**Data Unit:** Data.

### Layer 7: Application Layer

The Application Layer provides network services to end-user applications.

Functions:

- Email services.
- File transfer.
- Web access.
- Name resolution.
- Network management.

Examples:

- HTTP.
- FTP.
- SMTP.
- DNS.
- SNMP.

**Data Unit:** Data.

### Summary of OSI Layers

| Layer Number | Layer Name | Main Function | Data Unit |
|---|---|---|---|
| 7 | Application | Network services for applications | Data |
| 6 | Presentation | Translation, encryption, compression | Data |
| 5 | Session | Session management | Data |
| 4 | Transport | Process-to-process delivery | Segment/Datagram |
| 3 | Network | Logical addressing and routing | Packet |
| 2 | Data Link | Framing and node-to-node delivery | Frame |
| 1 | Physical | Transmission of raw bits | Bits |

### Important OSI Layer Devices

| Layer | Commonly Associated Device |
|---|---|
| Physical | Repeater, Hub |
| Data Link | Bridge, Layer 2 Switch |
| Network | Router |
| Transport | Layer 4 Firewall or Gateway functionality |
| Application | Application Gateway, Proxy |

**Note:** Modern switches, routers and firewalls may operate across multiple layers. The table gives common exam associations, not strict limitations.

### Important OSI Layer Protocols

| Layer | Examples |
|---|---|
| Application | HTTP, FTP, SMTP, DNS, SNMP |
| Presentation | Data encoding, encryption and compression formats |
| Session | Session management services |
| Transport | TCP, UDP |
| Network | IPv4, IPv6, ICMP |
| Data Link | Ethernet MAC, PPP, HDLC |
| Physical | Ethernet PHY, fibre-optic signalling |

**Important:** Some protocols and technologies do not fit perfectly into one OSI layer. The table represents common teaching classifications.

---

## 1.12 Functions of All OSI Layers

### Physical Layer Duties

- Transmits bits.
- Defines signal characteristics.
- Defines physical connectors.
- Defines transmission media.
- Defines bit rate.
- Defines physical topology.

### Data Link Layer Duties

- Framing.
- MAC addressing.
- Error detection.
- Link-level flow control where supported.
- Media access control.

### Network Layer Duties

- Logical addressing.
- Routing.
- Packet forwarding.
- Internetworking.

### Transport Layer Duties

- Process-to-process delivery.
- Port addressing.
- Segmentation.
- Reassembly.
- Flow control.
- Error recovery where supported.

### Session Layer Duties

- Establishes sessions.
- Maintains sessions.
- Terminates sessions.
- Dialog control.
- Synchronization.

### Presentation Layer Duties

- Translation.
- Encryption.
- Decryption.
- Compression.
- Data formatting.

### Application Layer Duties

- File transfer.
- Email.
- Web services.
- Name resolution.
- Network management services.

---

## 1.13 Encapsulation and Decapsulation

**Encapsulation** is the process of adding protocol-related information to data as it moves down the network layers before transmission.

**Decapsulation** is the process of removing and interpreting this information as data moves up the layers at the receiver.

### Encapsulation Diagram

```text
Sender:

Application Layer
       |
       v
     Data
       |
       v
Transport Layer
       |
       v
  Segment
       |
       v
Network Layer
       |
       v
   Packet
       |
       v
Data Link Layer
       |
       v
    Frame
       |
       v
Physical Layer
       |
       v
     Bits
```

### Protocol Data Units (PDUs)

| Layer | PDU |
|---|---|
| Application | Data |
| Presentation | Data |
| Session | Data |
| Transport | Segment / Datagram |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

### Example

When a user opens a website:

1. Application layer creates application data.
2. Transport layer adds transport information.
3. Network layer adds IP information.
4. Data Link layer adds frame information.
5. Physical layer transmits bits.

At the receiver, the reverse process takes place.

---

## 1.14 TCP/IP Model

**TCP/IP stands for Transmission Control Protocol / Internet Protocol.**

The TCP/IP Model is the practical networking model used by the Internet.

It describes communication through a set of network protocols.

A common teaching version contains four layers:

1. Application Layer.
2. Transport Layer.
3. Internet Layer.
4. Network Access Layer.

### TCP/IP Model Diagram

```text
+-----------------------------+
|  Application Layer          |
+-----------------------------+
|  Transport Layer            |
+-----------------------------+
|  Internet Layer             |
+-----------------------------+
|  Network Access Layer       |
+-----------------------------+
```

### 1. Application Layer

Provides services to user applications.

Functions:

- Web communication.
- Email.
- File transfer.
- Name resolution.
- Network management.

Examples:

- HTTP.
- HTTPS.
- FTP.
- SMTP.
- DNS.
- DHCP.
- SNMP.

### 2. Transport Layer

Provides communication between processes running on different hosts.

Functions:

- Segmentation.
- Port addressing.
- Multiplexing.
- Connection management.
- Reliable delivery when provided.
- Flow control.

Examples:

- TCP.
- UDP.

### 3. Internet Layer

Responsible for logical addressing and packet delivery across interconnected networks.

Functions:

- IP addressing.
- Routing.
- Packet forwarding.
- Fragmentation in IPv4.

Examples:

- IPv4.
- IPv6.
- ICMP.

### 4. Network Access Layer

Also called the Link Layer in many descriptions.

Responsible for communication over the local network link.

Functions:

- Framing.
- Link addressing.
- Media access.
- Physical transmission over the medium.

Examples:

- Ethernet.
- Wi-Fi.
- PPP.

### Summary of TCP/IP Model

| Layer | Main Function | Examples |
|---|---|---|
| Application | Application network services | HTTP, FTP, SMTP, DNS |
| Transport | Process-to-process communication | TCP, UDP |
| Internet | Logical addressing and routing | IP, ICMP |
| Network Access | Local link communication | Ethernet, Wi-Fi, PPP |

---

## 1.15 OSI Model vs TCP/IP Model

| OSI Model | TCP/IP Model |
|---|---|
| Seven layers | Commonly four layers |
| Developed by ISO | Developed through the DARPA/ARPANET research tradition |
| Reference model | Practical protocol suite and model |
| Separates Session and Presentation layers | Includes their functions in Application layer protocols and implementations |
| Separates Data Link and Physical layers | Combines them in Network Access layer in the four-layer model |
| Protocol-independent reference model | Built around the TCP/IP protocol suite |

### Layer Mapping

| OSI Model | TCP/IP Model |
|---|---|
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link | Network Access |
| Physical | Network Access |

### Important Facts

- OSI has 7 layers.
- The common TCP/IP model has 4 layers.
- OSI was developed by ISO.
- TCP/IP is the foundation of Internet communication.
- Session and Presentation functions are included in the TCP/IP Application layer.
- Data Link and Physical layers are combined in the common four-layer TCP/IP model.

**Note:** Some textbooks use a five-layer TCP/IP teaching model by separating the Data Link and Physical layers. Follow the four-layer model above unless a question specifies otherwise.

---

## 1.16 Transmission Media

**Transmission Media** refers to the physical or wireless path through which data travels from sender to receiver.

Transmission media are classified into two major categories:

1. Guided Media.
2. Unguided Media.

### Classification of Transmission Media

```text
             Transmission Media
                     |
          +----------+----------+
          |                     |
          v                     v
     Guided Media         Unguided Media
          |                     |
    +-----+------+       +------+------+
    |     |      |       |      |      |
 Twisted Coaxial Optical  Radio  Microwave Infrared
 Pair    Cable   Fibre   Waves
```

### A. Guided Transmission Media

Guided media use a physical path to transmit signals.

Types:

1. Twisted Pair Cable.
2. Coaxial Cable.
3. Optical Fibre Cable.

### 1. Twisted Pair Cable

Twisted Pair Cable consists of two insulated copper wires twisted together.

Twisting helps reduce electromagnetic interference and crosstalk.

Types:

- UTP (Unshielded Twisted Pair).
- STP (Shielded Twisted Pair).

#### UTP

- Does not have additional metallic shielding around the pairs.
- Generally cheaper.
- Easy to install.
- Commonly used in Ethernet LANs.

#### STP

- Uses additional shielding.
- Provides better protection against certain types of interference.
- More expensive than UTP.
- Requires appropriate grounding and installation.

Advantages:

- Low cost.
- Easy installation.
- Widely available.
- Suitable for LAN communication.

Disadvantages:

- Limited distance compared with fibre.
- More susceptible to interference than optical fibre.
- Performance depends on cable category and installation quality.

### 2. Coaxial Cable

Coaxial Cable consists of a central conductor surrounded by insulation, metallic shielding and an outer protective covering.

Components:

1. Inner conductor.
2. Insulating layer.
3. Metallic shield.
4. Outer jacket.

Advantages:

- Better shielding than ordinary unshielded twisted pair.
- Suitable for certain broadband and RF applications.
- Can support relatively long cable runs depending on type.

Disadvantages:

- Thicker and less flexible than twisted pair.
- More difficult to install.
- Less commonly used for modern office Ethernet LAN cabling.

Applications:

- Cable television.
- Broadband cable networks.
- RF communication.

### 3. Optical Fibre Cable

Optical Fibre uses light signals to transmit data through thin strands of glass or plastic.

Main Components:

1. Core.
2. Cladding.
3. Protective coating or jacket.

Working Principle:

Optical fibre uses the principle of **Total Internal Reflection** to guide light through the core.

Types:

#### Single-Mode Fibre

- Has a very small core.
- Supports one principal propagation mode.
- Suitable for long-distance communication.
- Commonly used in telecommunications.

#### Multimode Fibre

- Has a larger core.
- Supports multiple propagation modes.
- Commonly used for shorter-distance links.
- Available in step-index and graded-index types.

Advantages:

- Very high bandwidth.
- Low signal attenuation over long distances.
- Immune to electromagnetic interference.
- Difficult to tap without detection compared with ordinary copper links.
- Suitable for long-distance communication.

Disadvantages:

- Higher initial installation cost in some applications.
- Requires specialized equipment and skills.
- Fibre can be damaged by improper bending or handling.

### Comparison of Guided Media

| Feature | Twisted Pair | Coaxial Cable | Optical Fibre |
|---|---|---|---|
| Signal | Electrical | Electrical | Light |
| Material | Copper wires | Copper conductor | Glass or plastic |
| Bandwidth | Depends on category | Depends on type | Very high |
| EMI Immunity | Limited | Better shielding | Immune to EMI |
| Cost | Generally low | Moderate | Varies by installation |
| Common Use | LAN | Cable TV, RF | Backbone, WAN, high-speed links |

### B. Unguided Transmission Media

Unguided media transmit electromagnetic signals through air or space without a physical cable.

Types:

1. Radio Waves.
2. Microwaves.
3. Infrared.
4. Satellite Communication.

### 1. Radio Waves

Radio waves are electromagnetic waves used for wireless communication.

Characteristics:

- Can travel through air.
- Some frequency bands can penetrate buildings.
- Can support communication over large areas.
- Used in broadcasting and wireless networks.

Applications:

- Radio broadcasting.
- Wi-Fi.
- Bluetooth.
- Mobile communication.

### 2. Microwaves

Microwaves are high-frequency electromagnetic waves.

Characteristics:

- Often require line-of-sight communication.
- Used for point-to-point wireless links.
- Can support high data rates.
- May be affected by obstacles and weather conditions, depending on frequency.

Applications:

- Cellular networks.
- Point-to-point links.
- Satellite communication.

### 3. Infrared

Infrared communication uses infrared electromagnetic radiation.

Characteristics:

- Generally used for short-range communication.
- Often requires line of sight or reflection.
- Does not normally pass through walls.

Applications:

- Television remote controls.
- Short-range device communication.

### 4. Satellite Communication

Satellite communication uses satellites to relay signals between distant ground stations.

Types of satellite orbits commonly discussed in networking:

- GEO: Geostationary Earth Orbit.
- MEO: Medium Earth Orbit.
- LEO: Low Earth Orbit.

Applications:

- Television broadcasting.
- Satellite Internet.
- Navigation.
- Remote communication.

### Guided vs Unguided Media

| Guided Media | Unguided Media |
|---|---|
| Uses physical cables | Uses wireless propagation |
| Signal follows a guided path | Signal travels through air or space |
| Examples: Twisted pair, coaxial, fibre | Examples: Radio, microwave, infrared |
| Physical cable installation required | Antennas and wireless equipment required |
| Less exposed to radio interference in fibre | Can be affected by interference and obstacles |

---

## 1.17 Switching Techniques

**Switching** is the process of transferring data from a source to a destination through intermediate network devices.

Switching techniques determine how communication paths and network resources are used.

The three major switching techniques are:

1. Circuit Switching.
2. Message Switching.
3. Packet Switching.

### 1. Circuit Switching

Circuit Switching establishes a dedicated communication path between the sender and receiver before data transmission begins.

The path remains reserved for the duration of the connection.

#### Phases of Circuit Switching

1. Connection Establishment.
2. Data Transfer.
3. Connection Termination.

Diagram:

```text
Sender ---- Switch 1 ---- Switch 2 ---- Receiver
             Dedicated Path
```

Characteristics:

- Dedicated path.
- Resources are reserved.
- Predictable performance after setup.
- Setup time is required.
- Reserved resources may remain unused during silence.

Advantages:

- Predictable bandwidth.
- Suitable for continuous communication.
- Low variation in delay after connection establishment in a properly provisioned network.

Disadvantages:

- Resource wastage when no data is being transmitted.
- Connection setup required.
- Less flexible for bursty data traffic.

Example:

Traditional telephone networks using circuit switching.

### 2. Message Switching

In Message Switching, the entire message is transmitted from one intermediate node to another.

Each intermediate node stores the complete message before forwarding it.

This is called **Store-and-Forward Switching**.

Diagram:

```text
Sender
   |
   v
+----------+
| Switch 1 |
| Stores   |
| Message  |
+----------+
   |
   v
+----------+
| Switch 2 |
| Stores   |
| Message  |
+----------+
   |
   v
Receiver
```

Characteristics:

- No dedicated path is required.
- Complete message is stored at intermediate nodes.
- Each node forwards the message when resources are available.
- Requires sufficient storage capacity.

Advantages:

- Efficient sharing of communication links.
- No dedicated circuit required.
- Messages can be routed through different paths.

Disadvantages:

- High delay for large messages.
- Requires large storage at intermediate nodes.
- Not suitable for real-time communication.

### 3. Packet Switching

In Packet Switching, a message is divided into smaller units called packets.

Each packet is transmitted through the network and reassembled at the destination.

Diagram:

```text
Original Message
       |
       v
+------+------+------+
| P1   | P2   | P3   |
+------+------+------+
       |
       v
   Network
       |
       v
+------+------+------+
| P1   | P2   | P3   |
+------+------+------+
       |
       v
Reassembled Message
```

Characteristics:

- Message is divided into packets.
- Network resources are shared.
- No dedicated path is required in datagram packet switching.
- Packets may experience different delays.

Types of Packet Switching:

#### A. Datagram Packet Switching

- Each packet is treated independently.
- Packets may follow different routes.
- Packets may arrive out of order.
- Each packet carries sufficient destination information.

Example:

IP-based Internet communication.

#### B. Virtual Circuit Packet Switching

- A logical path is established before packet transfer.
- Packets generally follow the same logical route.
- Packets are associated with a virtual circuit identifier.

### Comparison of Switching Techniques

| Feature | Circuit Switching | Message Switching | Packet Switching |
|---|---|---|---|
| Dedicated Path | Yes | No | No in datagram networks |
| Data Unit | Continuous stream | Complete message | Packets |
| Storage | Limited intermediate storage | Complete message stored | Packets stored |
| Delay | Setup delay, then predictable transfer | High | Usually lower than message switching for large messages |
| Resource Use | Reserved | Shared | Shared |
| Example | Traditional telephone network | Historical store-and-forward systems | Internet |

### Important Exam Facts

- Circuit switching uses a dedicated path.
- Message switching stores the complete message.
- Packet switching divides data into packets.
- Store-and-forward is associated with message and packet switching.
- The Internet uses packet switching.
- IP uses a connectionless datagram service.

---

## 1.18 ISDN

**ISDN stands for Integrated Services Digital Network.**

ISDN is a set of standards for transmitting voice, data and other services digitally over traditional telephone network infrastructure.

It was developed to provide integrated digital communication services.

### Features of ISDN

- Digital transmission.
- Supports voice and data.
- Integrates multiple communication services.
- Uses standardized interfaces.
- Supports circuit-switched and packet-oriented services depending on the channel and service.

### ISDN Channels

Important ISDN channels:

1. B Channel.
2. D Channel.
3. H Channel.

### 1. B Channel (Bearer Channel)

- Carries user information.
- Can carry voice or data.
- Basic rate B channel commonly operates at 64 kbps.

### 2. D Channel (Delta Channel)

- Carries signalling information.
- Used for call control and signalling.
- In some ISDN configurations, it can also carry packet data.

### 3. H Channel

- Provides higher-rate user information channels.
- Used for applications requiring higher bandwidth.

### Types of ISDN

There are two major types:

1. BRI (Basic Rate Interface).
2. PRI (Primary Rate Interface).

### 1. BRI (Basic Rate Interface)

BRI provides:

2B + D

Where:

- 2 B channels, each of 64 kbps.
- 1 D channel, commonly 16 kbps.

Total channel rate:

64 + 64 + 16 = 144 kbps.

The physical line rate is commonly 192 kbps after accounting for framing and other overhead.

### 2. PRI (Primary Rate Interface)

PRI provides:

- T1-based PRI: 23B + D.
- E1-based PRI: 30B + D.

For T1-based PRI:

23 × 64 kbps + 64 kbps

= 1,536 kbps

For E1-based PRI:

30 × 64 kbps + 64 kbps

= 1,984 kbps

### ISDN BRI vs PRI

| Feature | BRI | PRI |
|---|---|---|
| Full Form | Basic Rate Interface | Primary Rate Interface |
| Channels | 2B + D | 23B + D or 30B + D |
| B Channel Rate | 64 kbps | 64 kbps |
| D Channel Rate | 16 kbps | 64 kbps |
| Common Use | Small offices and residential users | Large organizations |

### Important ISDN Facts

- ISDN stands for Integrated Services Digital Network.
- B channel carries user data.
- D channel carries signalling.
- B channel rate is 64 kbps.
- BRI = 2B + D.
- PRI = 23B + D for T1 or 30B + D for E1.
- ISDN supports integrated digital voice and data services.

---

## 1.19 Important Network Devices

Network devices are used to connect computers and manage data communication.

Some devices are covered in detail in Chapter 5, but their basic functions are important here.

| Device | Main Function |
|---|---|
| Repeater | Regenerates or retimes signals |
| Hub | Connects multiple devices and broadcasts incoming bits to other ports |
| Bridge | Connects LAN segments at the Data Link Layer |
| Switch | Forwards frames using MAC addresses |
| Router | Forwards packets using IP addresses |
| Gateway | Connects networks or systems using different protocols or architectures |
| Modem | Modulates and demodulates signals for a communication link |

### Important Device Associations

- Repeater: Physical Layer.
- Hub: Physical Layer.
- Bridge: Data Link Layer.
- Switch: Usually Data Link Layer.
- Router: Network Layer.
- Gateway: May operate at multiple layers depending on its function.

---

## 1.20 Important Network Formulas

### 1. Transmission Delay

Transmission Delay = Packet Size / Transmission Rate

Where:

- Packet Size is measured in bits.
- Transmission Rate is measured in bits per second.

### 2. Propagation Delay

Propagation Delay = Distance / Propagation Speed

Where:

- Distance is the length of the link.
- Propagation Speed is the speed at which the signal travels through the medium.

### 3. Total Delay

A simplified network delay model:

Total Delay = Processing Delay + Queuing Delay + Transmission Delay + Propagation Delay

### 4. Bandwidth-Delay Product

Bandwidth-Delay Product = Bandwidth × Propagation Delay

It represents the amount of data that can be present in transit on a link.

### 5. Full Mesh Links

Number of Links = n(n - 1) / 2

Where n = Number of devices.

### 6. Full Mesh Ports

Ports Required per Device = n - 1

### 7. Addressable Locations

For n address bits:

Number of Addressable Locations = 2^n

---

## 1.21 Important Differences for BPSC TRE

### LAN vs MAN vs WAN

| LAN | MAN | WAN |
|---|---|---|
| Local Area Network | Metropolitan Area Network | Wide Area Network |
| Small area | City-level area | Large geographical area |
| Office, school | City network | Internet |
| Usually privately managed | Private or provider-operated | Often multiple service providers |

### Simplex vs Half-Duplex vs Full-Duplex

| Simplex | Half-Duplex | Full-Duplex |
|---|---|---|
| One-way | Two-way, one at a time | Two-way simultaneously |
| Radio broadcast | Walkie-talkie | Telephone |

### Circuit Switching vs Packet Switching

| Circuit Switching | Packet Switching |
|---|---|
| Dedicated path | Shared network resources |
| Connection setup required | Datagram communication does not require a dedicated path |
| Resources reserved | Resources shared |
| Traditional telephone network | Internet |

### Guided vs Unguided Media

| Guided | Unguided |
|---|---|
| Physical medium | Wireless medium |
| Twisted pair | Radio waves |
| Coaxial cable | Microwaves |
| Optical fibre | Infrared |

### OSI vs TCP/IP

| OSI | TCP/IP |
|---|---|
| Seven layers | Commonly four layers |
| ISO | DARPA/Internet protocol tradition |
| Reference model | Practical protocol suite and model |
| Session and Presentation are separate | Their functions are included in Application |

---

## 1.22 Important Facts for BPSC TRE 4.0

1. A computer network connects two or more devices.
2. Resource sharing is a major goal of networking.
3. Data communication has five basic components.
4. The five components are Sender, Receiver, Message, Medium and Protocol.
5. Delivery, Accuracy, Timeliness and Jitter are characteristics of effective data communication.
6. Simplex communication is one-way.
7. Half-Duplex communication is two-way but one direction at a time.
8. Full-Duplex communication is simultaneous in both directions.
9. Walkie-talkie is an example of Half-Duplex.
10. Telephone communication is an example of Full-Duplex.
11. Network criteria include Performance, Reliability and Security.
12. CIA stands for Confidentiality, Integrity and Availability.
13. A Point-to-Point link connects two devices.
14. A Multipoint link is shared by multiple devices.
15. Bus Topology uses a common backbone cable.
16. Star Topology uses a central connecting device.
17. Ring Topology forms a closed loop.
18. Full Mesh connects every device to every other device.
19. Full Mesh requires n(n - 1) / 2 links.
20. Tree Topology has a hierarchical structure.
21. Hybrid Topology combines different topologies.
22. LAN stands for Local Area Network.
23. MAN stands for Metropolitan Area Network.
24. WAN stands for Wide Area Network.
25. PAN stands for Personal Area Network.
26. OSI stands for Open Systems Interconnection.
27. OSI Model has seven layers.
28. OSI was developed by ISO.
29. Physical Layer is the lowest OSI layer.
30. Application Layer is the highest OSI layer.
31. Physical Layer transmits bits.
32. Data Link Layer performs framing.
33. Network Layer performs routing.
34. Transport Layer provides process-to-process communication.
35. Session Layer manages sessions.
36. Presentation Layer performs translation, encryption and compression.
37. Application Layer provides network services to applications.
38. Data Link Layer PDU is Frame.
39. Network Layer PDU is Packet.
40. Transport Layer PDU is Segment for TCP and Datagram for UDP.
41. TCP/IP stands for Transmission Control Protocol / Internet Protocol.
42. The common TCP/IP model has four layers.
43. TCP/IP Application Layer includes Session and Presentation functions.
44. TCP/IP Internet Layer handles logical addressing and routing.
45. Guided media uses physical cables.
46. Unguided media uses wireless electromagnetic signals.
47. Twisted Pair Cable consists of twisted insulated copper wires.
48. UTP stands for Unshielded Twisted Pair.
49. STP stands for Shielded Twisted Pair.
50. Coaxial cable has a central conductor and shielding.
51. Optical Fibre transmits data using light.
52. Optical Fibre works on Total Internal Reflection.
53. Single-Mode Fibre is suitable for long-distance communication.
54. Multimode Fibre supports multiple propagation modes.
55. Radio Waves are used in wireless communication.
56. Microwaves commonly use line-of-sight links.
57. Infrared is commonly used for short-range communication.
58. Circuit Switching establishes a dedicated path.
59. Message Switching stores the complete message at intermediate nodes.
60. Packet Switching divides messages into packets.
61. Datagram Packet Switching treats each packet independently.
62. Virtual Circuit Packet Switching uses a logical path.
63. The Internet uses packet switching.
64. ISDN stands for Integrated Services Digital Network.
65. B Channel carries user information.
66. D Channel carries signalling information.
67. ISDN B channel rate is 64 kbps.
68. BRI = 2B + D.
69. PRI = 23B + D for T1.
70. PRI = 30B + D for E1.
71. Repeater is associated with the Physical Layer.
72. Hub is associated with the Physical Layer.
73. Bridge is associated with the Data Link Layer.
74. Switch commonly operates at the Data Link Layer.
75. Router is associated with the Network Layer.

---

## 1.23 Quick Revision Table

| Topic | Key Point |
|---|---|
| Computer Network | Interconnection of devices |
| Data Communication | Exchange of data |
| Communication Components | Sender, Receiver, Message, Medium, Protocol |
| Simplex | One-way |
| Half-Duplex | Two-way, one at a time |
| Full-Duplex | Simultaneous two-way |
| Network Criteria | Performance, Reliability, Security |
| CIA Triad | Confidentiality, Integrity, Availability |
| Point-to-Point | Two devices |
| Multipoint | Shared link |
| Bus | Common backbone |
| Star | Central device |
| Ring | Closed loop |
| Mesh | Multiple direct links |
| Tree | Hierarchical |
| Hybrid | Combination of topologies |
| Full Mesh Formula | n(n - 1) / 2 |
| LAN | Local Area Network |
| MAN | Metropolitan Area Network |
| WAN | Wide Area Network |
| OSI | 7 Layers |
| TCP/IP | Commonly 4 Layers |
| Physical Layer | Bits |
| Data Link Layer | Frames |
| Network Layer | Packets |
| Transport Layer | Segments / Datagrams |
| Guided Media | Physical cable |
| Unguided Media | Wireless |
| Optical Fibre | Light transmission |
| Total Internal Reflection | Principle of optical fibre |
| Circuit Switching | Dedicated path |
| Message Switching | Complete message storage |
| Packet Switching | Data divided into packets |
| ISDN | Integrated Services Digital Network |
| B Channel | User information |
| D Channel | Signalling |
| BRI | 2B + D |
| PRI (T1) | 23B + D |
| PRI (E1) | 30B + D |

---

**The Dheeraj Academy | BPSC TRE 4.0 | PGT Computer Science**

**Keep Learning, Keep Growing!**
