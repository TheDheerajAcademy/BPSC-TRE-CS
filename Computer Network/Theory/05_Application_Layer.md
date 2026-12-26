**The Dheeraj Academy | Computer Networks | BPSC TRE 4.0**

# Chapter-5: Application Layer

## 1. Introduction to Application Layer

The Application Layer is the topmost layer of the OSI Model. It provides network services directly to end-user applications.

It acts as an interface between user applications and the network.

**Examples:**
- Sending and receiving emails.
- Accessing websites.
- Transferring files.
- Remote login.
- Domain name resolution.
- Network management.

### Functions of Application Layer

1. Provides an interface between user applications and the network.
2. Supports email services.
3. Provides file transfer services.
4. Supports remote login.
5. Provides web services.
6. Provides name resolution through DNS.
7. Supports network management.
8. Supports resource sharing.

### Important Protocols

| Protocol | Full Form / Purpose | Default Port |
|---|---|---:|
| HTTP | Hypertext Transfer Protocol | 80 |
| HTTPS | HTTP Secure | 443 |
| FTP | File Transfer Protocol | 20, 21 |
| SMTP | Simple Mail Transfer Protocol | 25 |
| POP3 | Post Office Protocol Version 3 | 110 |
| IMAP | Internet Message Access Protocol | 143 |
| DNS | Domain Name System | 53 |
| Telnet | Remote Terminal Protocol | 23 |
| SSH | Secure Shell | 22 |
| SNMP | Simple Network Management Protocol | 161, 162 |
| DHCP | Dynamic Host Configuration Protocol | 67, 68 |
| TFTP | Trivial File Transfer Protocol | 69 |
| RPC | Remote Procedure Call | Depends on implementation |
| NTP | Network Time Protocol | 123 |

**Exam Point:** DNS generally uses UDP port 53 for ordinary queries and TCP port 53 for zone transfers and other cases requiring TCP.

---

## 2. Electronic Mail (E-Mail)

E-mail is an application-layer service used to exchange electronic messages over a network.

It allows users to send text, documents, images and other attachments.

### Components of E-Mail System

1. User Agent (UA)
2. Mail Transfer Agent (MTA)
3. Mail Delivery Agent (MDA)
4. Mail Access Agent

### 1. User Agent (UA)

A User Agent is an application used to compose, send, receive and read emails.

Examples:
- Gmail
- Microsoft Outlook
- Mozilla Thunderbird

### 2. Mail Transfer Agent (MTA)

MTA transfers email messages from one mail server to another.

It commonly uses SMTP.

### 3. Mail Delivery Agent (MDA)

MDA delivers received messages into the recipient's mailbox.

### Working of E-Mail

```text
Sender
   |
   v
User Agent
   |
   v
SMTP
   |
   v
Sender's Mail Server
   |
   v
Internet
   |
   v
Recipient's Mail Server
   |
   v
POP3 / IMAP
   |
   v
Recipient's User Agent
```

### E-Mail Protocols

| Protocol | Purpose |
|---|---|
| SMTP | Sending and transferring emails |
| POP3 | Downloading emails from a mail server |
| IMAP | Accessing and synchronizing emails on a mail server |
| MIME | Supporting multimedia content and attachments |

**Important:**
- SMTP is used for sending emails.
- POP3 and IMAP are used for retrieving or accessing emails.
- MIME supports attachments and non-ASCII content.

---

## 3. SMTP (Simple Mail Transfer Protocol)

SMTP is an application-layer protocol used to send emails from a client to a mail server and between mail servers.

It follows a push-based approach.

**Default Ports:**

| Port | Purpose |
|---|---|
| 25 | SMTP server-to-server transfer |
| 587 | Message submission, commonly with STARTTLS |
| 465 | SMTP submission over implicit TLS |

### Features of SMTP

1. Used for sending emails.
2. Works over TCP.
3. Provides reliable message transfer through TCP.
4. Uses a push mechanism.
5. Supports communication between mail servers.

### Basic SMTP Commands

| Command | Purpose |
|---|---|
| HELO | Identifies the client to the server |
| EHLO | Extended SMTP greeting |
| MAIL FROM | Specifies sender's email address |
| RCPT TO | Specifies recipient's email address |
| DATA | Starts message content |
| QUIT | Ends the SMTP session |

### SMTP Working

```text
Client                  Mail Server
  |                          |
  |-------- HELO ------------>|
  |-------- MAIL FROM ------->|
  |-------- RCPT TO --------->|
  |-------- DATA ------------>|
  |-------- Message -------->|
  |-------- QUIT ------------>|
```

**Exam Point:** SMTP uses TCP and is primarily a sending protocol.

---

## 4. POP3 (Post Office Protocol Version 3)

POP3 is an application-layer protocol used by an email client to retrieve emails from a mail server.

It generally downloads messages to the local device.

**Default Ports:**

- TCP 110: POP3
- TCP 995: POP3 over implicit TLS

### Features of POP3

1. Used for receiving or downloading emails.
2. Works over TCP.
3. Usually downloads emails to the local device.
4. Can be configured to leave copies on the server.
5. Suitable for simple email retrieval.

### POP3 Working

```text
Mail Server
     |
     | POP3
     v
Email Client
     |
     v
Local Device
```

### POP3 Modes

**1. Download and Delete Mode**

After downloading an email, the client may delete it from the server.

**2. Download and Keep Mode**

The client downloads the email but keeps a copy on the server.

**Exam Point:** POP3 is commonly associated with downloading emails to a local device.

---

## 5. IMAP (Internet Message Access Protocol)

IMAP is an application-layer protocol used to access and manage emails stored on a mail server.

It allows users to access the same mailbox from multiple devices.

**Default Ports:**

- TCP 143: IMAP
- TCP 993: IMAP over implicit TLS

### Features of IMAP

1. Emails are generally stored on the server.
2. Supports synchronization across multiple devices.
3. Supports folders and mailbox management.
4. Allows users to read messages without downloading the entire mailbox.
5. Supports searching and managing messages on the server.

### POP3 vs IMAP

| POP3 | IMAP |
|---|---|
| Mainly downloads emails | Accesses emails on the server |
| Usually suited to local storage | Suited to multiple devices |
| Limited synchronization | Supports synchronization |
| Simple mailbox management | Advanced mailbox management |
| Port 110 | Port 143 |
| Secure port 995 | Secure port 993 |

**Exam Point:** IMAP is more suitable when the same email account is accessed from multiple devices.

---

## 6. MIME (Multipurpose Internet Mail Extensions)

MIME is an extension of the traditional email format.

It allows email messages to carry:
- Images
- Audio
- Video
- Documents
- Non-ASCII text
- File attachments

Traditional email was designed mainly for ASCII text. MIME extends its capabilities.

### Main MIME Headers

| Header | Purpose |
|---|---|
| MIME-Version | Specifies MIME version |
| Content-Type | Specifies the type of content |
| Content-Transfer-Encoding | Specifies encoding method |
| Content-Disposition | Indicates inline content or attachment |

### Common MIME Content Types

| Content Type | Meaning |
|---|---|
| text/plain | Plain text |
| text/html | HTML content |
| image/jpeg | JPEG image |
| image/png | PNG image |
| audio/mpeg | MPEG audio |
| video/mp4 | MP4 video |
| application/pdf | PDF document |
| multipart/mixed | Multiple content parts, often attachments |

### MIME Encoding

Common encoding methods include:

1. Base64
2. Quoted-Printable

**Base64:** Converts binary data into a text-safe representation using 64 characters.

**Exam Point:** MIME enables email systems to support multimedia content and file attachments.

---

## 7. Web-Based Mail

Web-based email allows users to access their email accounts through a web browser.

Examples:
- Gmail
- Outlook.com
- Yahoo Mail

### Working

```text
User
  |
  v
Web Browser
  |
  v
HTTPS
  |
  v
Web Mail Server
  |
  v
Mail Storage
```

### Features

1. Accessible through a web browser.
2. Does not require a dedicated desktop email client.
3. Uses HTTP or HTTPS for browser communication.
4. Usually uses SMTP for sending emails.
5. The webmail service communicates with mail storage and other mail services.

**Difference between E-Mail Client and Webmail**

| E-Mail Client | Web-Based Mail |
|---|---|
| Dedicated application | Accessed through browser |
| May use POP3 or IMAP | Browser communicates using HTTP/HTTPS |
| Can store emails locally | Usually stores messages on server |
| Example: Thunderbird | Example: Gmail Web |

---

## 8. FTP (File Transfer Protocol)

FTP is an application-layer protocol used to transfer files between a client and a server.

It follows a client-server architecture.

### Default Ports

| Port | Purpose |
|---|---|
| TCP 20 | Data transfer in traditional active FTP |
| TCP 21 | Control connection |

### Features of FTP

1. Used for file uploading and downloading.
2. Uses TCP.
3. Supports authentication.
4. Supports directory listing.
5. Supports file management operations.
6. Uses separate control and data connections.

### FTP Connections

FTP uses two connections:

**1. Control Connection**
- Used for commands and responses.
- Traditionally uses TCP port 21.

**2. Data Connection**
- Used for transferring files and directory listings.
- Uses a separate connection.

### Active FTP

In active FTP:
- Client establishes the control connection to server port 21.
- Client informs the server about the port for data transfer.
- Server initiates the data connection from its port 20 to the client.

```text
Client                    Server
  |                         |
  |------ Control ---------->| TCP 21
  |                         |
  |<----- Data --------------| TCP 20
```

### Passive FTP

In passive FTP:
- Client establishes the control connection.
- Server provides a port for data transfer.
- Client initiates the data connection to that server port.

### Active FTP vs Passive FTP

| Active FTP | Passive FTP |
|---|---|
| Server initiates data connection | Client initiates data connection |
| Traditionally uses server port 20 for data | Uses a server-selected data port |
| Can create firewall issues for clients | Generally easier for clients behind firewalls |
| Client opens control connection | Client opens control connection |

### Common FTP Commands

| Command | Purpose |
|---|---|
| USER | Specifies username |
| PASS | Specifies password |
| LIST | Lists directory contents |
| RETR | Retrieves a file |
| STOR | Stores/uploads a file |
| DELE | Deletes a file |
| PWD | Displays current directory |
| CWD | Changes working directory |
| QUIT | Closes FTP session |

### FTP vs TFTP

| FTP | TFTP |
|---|---|
| File Transfer Protocol | Trivial File Transfer Protocol |
| Uses TCP | Uses UDP |
| Ports 20 and 21 traditionally | Port 69 initially |
| Supports authentication | No standard user authentication |
| More features | Simple file transfer |
| More complex | Lightweight |

**Exam Point:** FTP uses TCP, whereas TFTP uses UDP.

**Security Note:** Traditional FTP does not encrypt credentials or data. Secure alternatives include SFTP and FTPS.

---

## 9. WWW (World Wide Web)

WWW stands for World Wide Web.

It is a collection of interlinked web pages and resources accessible through the Internet.

The Web was invented by Tim Berners-Lee.

### Main Components of WWW

1. Web Browser
2. Web Server
3. Web Pages
4. URL
5. HTTP/HTTPS
6. HTML

### Web Browser

A web browser is software used to access and display web pages.

Examples:
- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari

### Web Server

A web server stores, processes and delivers web content to clients.

Examples:
- Apache HTTP Server
- Nginx
- Microsoft IIS

### Web Page

A web page is a document available on the World Wide Web.

It is commonly created using HTML.

### Website

A website is a collection of related web pages under a common domain or web address.

### URL (Uniform Resource Locator)

URL is the address used to identify and access a resource on the Web.

**Example:**

```text
https://www.example.com:443/course/index.html
```

Components:

| Component | Value |
|---|---|
| Scheme/Protocol | https |
| Domain name | www.example.com |
| Port | 443 |
| Path | /course/index.html |

### Working of WWW

```text
User
  |
  v
Web Browser
  |
  v
DNS Resolution
  |
  v
Web Server
  |
  v
HTTP / HTTPS Response
  |
  v
Web Browser displays page
```

**Exam Point:** The World Wide Web is a service that operates over the Internet. The Internet and WWW are not the same thing.

---

## 10. Cookies

A cookie is a small piece of data stored by a web browser on behalf of a website.

Cookies help websites remember information about users and their activities.

### Uses of Cookies

1. Maintaining login sessions.
2. Remembering user preferences.
3. Shopping cart management.
4. Personalization.
5. Tracking website activity.

### Types of Cookies

**1. Session Cookie**

- Usually exists for a browser session.
- Often deleted when the browser session ends.
- Used for temporary session management.

**2. Persistent Cookie**

- Remains stored until its expiry time or deletion.
- Used to remember preferences and login-related information.

**3. First-Party Cookie**

- Set by the website the user is visiting.

**4. Third-Party Cookie**

- Set by a domain different from the website being visited.
- Often used for advertising or cross-site tracking.

### Cookie Working

```text
Browser                  Web Server
   |                         |
   |------ HTTP Request ---->|
   |                         |
   |<----- Set-Cookie -------|
   |                         |
   | Stores Cookie           |
   |                         |
   |------ Cookie ---------->|
```

### Important Cookie Attributes

| Attribute | Purpose |
|---|---|
| Secure | Sends cookie only over secure connections |
| HttpOnly | Prevents access through JavaScript |
| SameSite | Controls cross-site cookie sending |
| Expires | Specifies expiration date |
| Max-Age | Specifies lifetime in seconds |
| Domain | Defines applicable domain |
| Path | Defines applicable URL path |

**Exam Point:** Cookies are stored by the browser, while sessions are commonly maintained on the server.

---

## 11. HTTP (Hypertext Transfer Protocol)

HTTP is an application-layer protocol used for communication between web clients and web servers.

It follows a request-response model.

HTTP is stateless by default.

**Default Port:** TCP 80.

### Features of HTTP

1. Application-layer protocol.
2. Uses a request-response model.
3. Stateless protocol.
4. Used to transfer web pages and resources.
5. Supports methods such as GET and POST.
6. Commonly uses TCP; HTTP/3 uses QUIC over UDP.

### HTTP Request-Response Model

```text
Client                    Web Server
  |                           |
  |------ HTTP Request ------>|
  |                           |
  |<----- HTTP Response ------|
  |                           |
```

### HTTP Request Methods

| Method | Purpose |
|---|---|
| GET | Retrieves a resource |
| POST | Submits data for processing |
| PUT | Creates or replaces a resource |
| PATCH | Partially updates a resource |
| DELETE | Deletes a resource |
| HEAD | Retrieves headers without response body |
| OPTIONS | Identifies supported communication options |
| CONNECT | Establishes a tunnel to a server |
| TRACE | Performs a diagnostic loop-back request |

### Safe and Idempotent Methods

**Safe methods:** Do not request a change in server state.

Examples: GET, HEAD, OPTIONS, TRACE.

**Idempotent methods:** Repeating the same request has the same intended effect as making it once.

Examples: GET, HEAD, PUT, DELETE, OPTIONS.

**Important:** POST is generally neither safe nor idempotent.

### HTTP Status Codes

HTTP status codes are three-digit numbers returned by a server.

| Code Range | Category | Meaning |
|---|---|---|
| 1xx | Informational | Request received, processing continues |
| 2xx | Success | Request successfully processed |
| 3xx | Redirection | Further action required |
| 4xx | Client Error | Problem with the request |
| 5xx | Server Error | Server failed to process request |

### Important HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 408 | Request Timeout |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 501 | Not Implemented |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### HTTP Versions

| Version | Important Feature |
|---|---|
| HTTP/0.9 | Simple early protocol |
| HTTP/1.0 | Added headers and broader request methods |
| HTTP/1.1 | Persistent connections by default |
| HTTP/2 | Binary framing and multiplexing streams |
| HTTP/3 | Uses QUIC over UDP |

### Persistent vs Non-Persistent HTTP

**Non-Persistent HTTP:**
- A separate TCP connection is used for each object or transaction in the basic model.
- Connection closes after the response.

**Persistent HTTP:**
- Multiple requests and responses can use the same connection.
- Reduces connection setup overhead.

### HTTP vs HTTPS

| HTTP | HTTPS |
|---|---|
| Hypertext Transfer Protocol | HTTP Secure |
| Not encrypted by itself | Uses TLS encryption |
| Default port 80 | Default port 443 |
| Data can be exposed in transit | Protects data in transit |
| No TLS certificate required | Uses TLS certificates for server authentication |

**Exam Point:** HTTPS is HTTP communication protected using TLS.

---

## 12. DNS (Domain Name System)

DNS stands for Domain Name System.

It is a hierarchical and distributed naming system that translates domain names into IP addresses.

Humans remember domain names more easily than IP addresses.

**Example:**

```text
www.google.com
       |
       v
DNS Resolution
       |
       v
IP Address
```

### Functions of DNS

1. Converts domain names into IP addresses.
2. Supports reverse lookup.
3. Provides mail server information.
4. Supports load distribution.
5. Maintains distributed domain name records.

### DNS Hierarchy

DNS follows a hierarchical structure.

```text
             Root (.)
                |
       -------------------
       |        |        |
      .com     .org     .in
       |
     google
       |
      www
```

### Levels of DNS

**1. Root Domain**

- Represented by a dot (.).
- It is the highest level of the DNS hierarchy.

**2. Top-Level Domain (TLD)**

Examples:
- .com
- .org
- .net
- .edu
- .gov
- .in

**3. Second-Level Domain**

Example: `google` in `google.com`.

**4. Subdomain / Host Name**

Example: `www` in `www.google.com`.

### Types of TLD

| Type | Example |
|---|---|
| Generic TLD (gTLD) | .com, .org, .net |
| Country Code TLD (ccTLD) | .in, .uk, .us |
| Sponsored TLD | .edu, .gov (special eligibility rules apply) |

### DNS Name Space

DNS name space is a hierarchical arrangement of domain names.

It is divided into zones for administrative management.

A fully qualified domain name (FQDN) identifies a complete domain name in the DNS hierarchy.

Example:

```text
www.example.com.
```

### DNS Servers

| Server | Function |
|---|---|
| Root Name Server | Directs queries toward TLD servers |
| TLD Name Server | Directs queries toward authoritative servers |
| Authoritative Name Server | Provides records for a domain |
| Recursive Resolver | Finds the answer on behalf of the client |

### DNS Resolution Process

```text
User enters www.example.com
             |
             v
       DNS Resolver
             |
             v
        Root Server
             |
             v
        .com Server
             |
             v
 Authoritative Name Server
             |
             v
       IP Address
             |
             v
       Web Browser
```

A recursive resolver may use cached results and skip some of these steps.

### Types of DNS Queries

**1. Recursive Query**

The DNS server is expected to return a final answer or an error.

**2. Iterative Query**

The DNS server may return the best information it has, such as a referral to another DNS server.

### Important DNS Records

| Record | Purpose |
|---|---|
| A | Maps domain name to IPv4 address |
| AAAA | Maps domain name to IPv6 address |
| CNAME | Canonical name / alias |
| MX | Mail exchange server |
| NS | Name server |
| PTR | Reverse DNS lookup |
| SOA | Start of Authority |
| TXT | Text information |
| SRV | Service location |
| CAA | Specifies permitted certificate authorities |

### DNS Port Number

- UDP 53: Common DNS queries.
- TCP 53: Zone transfers and other DNS operations requiring TCP.

**Exam Point:** DNS is a distributed and hierarchical naming system.

---

## 13. Telnet

Telnet is an application-layer protocol used for remote login and command-line access to another computer.

It allows a user to access a remote system through a terminal.

**Default Port:** TCP 23.

### Features of Telnet

1. Supports remote login.
2. Uses TCP.
3. Provides a command-line interface.
4. Uses Network Virtual Terminal (NVT) concept.
5. Sends data in plaintext.

### Telnet Working

```text
Local Computer
      |
      | TCP Port 23
      |
      v
Remote Computer
```

### Limitations of Telnet

- Does not encrypt communication.
- Usernames and passwords can be exposed.
- Vulnerable to eavesdropping.

### Telnet vs SSH

| Telnet | SSH |
|---|---|
| Port 23 | Port 22 |
| Unencrypted | Encrypted |
| Less secure | More secure |
| Remote login | Secure remote login |
| Uses plaintext | Uses cryptographic protection |

**Exam Point:** SSH is generally preferred over Telnet for secure remote access.

---

## 14. ARPANET

ARPANET stands for Advanced Research Projects Agency Network.

It was an early packet-switching computer network developed under the United States Department of Defense's ARPA.

It is considered an important predecessor of the modern Internet.

### Important Facts

1. ARPANET was developed in the late 1960s.
2. It used packet switching.
3. It initially connected research institutions.
4. It played an important role in the development of computer networking.
5. The first ARPANET message was sent in 1969.
6. ARPANET adopted TCP/IP on 1 January 1983.

### ARPANET vs Internet

| ARPANET | Internet |
|---|---|
| Early research network | Global network of networks |
| Developed under ARPA | Developed through many organizations and standards |
| Limited connected institutions initially | Connects billions of devices |
| Important predecessor of Internet | Modern global communication infrastructure |

**Exam Point:** ARPANET is considered a predecessor of the Internet.

---

## 15. X.25

X.25 is a packet-switched network protocol standard developed by ITU-T.

It defines communication between a Data Terminal Equipment (DTE) and Data Circuit-terminating Equipment (DCE) through a packet-switched network.

### Features of X.25

1. Connection-oriented packet-switched service.
2. Uses virtual circuits.
3. Provides reliable data delivery.
4. Includes error and flow control mechanisms.
5. Designed for networks with relatively high error rates.
6. Uses packet-level and link-level control.

### X.25 Architecture

```text
DTE
 |
 v
DCE
 |
 v
X.25 Packet-Switched Network
 |
 v
DCE
 |
 v
DTE
```

### X.25 Layers

X.25 traditionally defines three protocol layers:

| X.25 Layer | Function |
|---|---|
| Physical Layer | Physical connection |
| Frame Layer | Link access and error control |
| Packet Layer | Packet transfer and virtual circuit management |

### X.25 vs Internet Packet Switching

| X.25 | IP Network |
|---|---|
| Connection-oriented service using virtual circuits | IP is connectionless at the network layer |
| Network provides reliability features | Reliability is commonly provided by higher layers such as TCP |
| More control overhead | Generally lower network-layer overhead |
| Designed for older packet-switched networks | Used in modern Internet architecture |

**Exam Point:** X.25 is a connection-oriented packet-switched network standard.

---

## 16. SNMP (Simple Network Management Protocol)

SNMP is an application-layer protocol used for monitoring and managing network devices.

Examples of devices:
- Routers
- Switches
- Servers
- Printers
- Firewalls

**Default Ports:**
- UDP 161: SNMP requests and responses.
- UDP 162: SNMP traps and notifications.

### Components of SNMP

**1. SNMP Manager**

The management system that monitors network devices.

**2. SNMP Agent**

Software running on a managed device that provides management information.

**3. Managed Device**

A network device being monitored or managed.

**4. MIB (Management Information Base)**

A structured collection of management information represented as objects.

### SNMP Architecture

```text
       SNMP Manager
             |
             | Request
             v
        SNMP Agent
             |
             v
        Managed Device
```

### Important SNMP Operations

| Operation | Purpose |
|---|---|
| GET | Retrieves a value |
| GET-NEXT | Retrieves the next object |
| GET-BULK | Retrieves multiple values efficiently |
| SET | Changes a value |
| RESPONSE | Returns a response |
| TRAP | Sends an unsolicited notification |
| INFORM | Sends a notification that is acknowledged |

### SNMP Versions

| Version | Features |
|---|---|
| SNMPv1 | Original version |
| SNMPv2c | Improved operations and community-based security |
| SNMPv3 | Supports authentication, integrity and encryption |

**Exam Point:** SNMPv3 provides stronger security than SNMPv1 and SNMPv2c.

---

## 17. VoIP (Voice over Internet Protocol)

VoIP is a technology that allows voice communication over IP networks.

It converts voice signals into digital data packets and transmits them over an IP network.

Examples:
- Internet-based voice calls.
- IP telephony.
- Voice calls through communication applications.

### Working of VoIP

```text
Speaker
   |
   v
Microphone
   |
   v
Analog-to-Digital Conversion
   |
   v
Voice Codec
   |
   v
IP Packets
   |
   v
Internet
   |
   v
IP Packets
   |
   v
Digital-to-Analog Conversion
   |
   v
Listener
```

### Important VoIP Protocols

| Protocol | Purpose |
|---|---|
| SIP | Session Initiation Protocol; establishes and manages sessions |
| RTP | Real-time Transport Protocol; carries real-time media |
| RTCP | Monitors quality of RTP transmission |
| SDP | Describes multimedia session parameters |
| H.323 | Protocol suite for multimedia communication |

### Advantages of VoIP

1. Lower communication cost in many cases.
2. Supports voice communication over IP networks.
3. Easy integration with other communication services.
4. Supports video and multimedia communication.
5. Can be used across different locations.

### Limitations of VoIP

1. Depends on network availability.
2. Delay can affect call quality.
3. Packet loss can reduce voice quality.
4. Power or Internet failure can interrupt service.

**Exam Point:** SIP is used for session establishment and management, whereas RTP carries real-time media.

---

## 18. RPC (Remote Procedure Call)

RPC stands for Remote Procedure Call.

It is a communication mechanism that allows a program to execute a procedure on another computer as if it were a local procedure call.

### Features of RPC

1. Supports communication between distributed applications.
2. Hides many details of network communication.
3. Uses client-server architecture.
4. Uses stubs to handle communication details.
5. Supports distributed computing.

### RPC Architecture

```text
Client Program
      |
      v
Client Stub
      |
      v
RPC Runtime
      |
      v
Network
      |
      v
RPC Runtime
      |
      v
Server Stub
      |
      v
Server Procedure
```

### RPC Working

1. Client calls a local procedure.
2. Client stub receives the call.
3. Parameters are marshalled into a message.
4. Message is sent over the network.
5. Server stub receives and unmarshals parameters.
6. Server procedure executes.
7. Result is returned to the client.

### Important Terms

**Marshalling:** Converting procedure parameters into a format suitable for transmission.

**Unmarshalling:** Converting received data back into usable parameters.

**Stub:** A helper component that hides communication details.

### RPC vs Local Procedure Call

| RPC | Local Procedure Call |
|---|---|
| Executes procedure on remote machine | Executes procedure locally |
| Uses network communication | Does not require network communication |
| Network delay is involved | Usually much faster |
| Can experience network failures | Does not face network communication failures |

**Exam Point:** RPC makes remote procedure execution appear similar to a local procedure call.

---

## 19. Firewall

A firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

It acts as a barrier between trusted and untrusted networks.

### Functions of Firewall

1. Controls network traffic.
2. Blocks unauthorized access.
3. Allows permitted communication.
4. Helps protect internal networks.
5. Monitors network connections.
6. Can log suspicious activity.

### Types of Firewall

**1. Packet Filtering Firewall**

- Examines packet header information.
- Uses IP addresses, port numbers and protocols.
- Makes decisions based on predefined rules.

**2. Stateful Inspection Firewall**

- Tracks the state of active connections.
- Makes decisions using connection context.

**3. Application-Level Gateway (Proxy Firewall)**

- Operates at the application level.
- Acts as an intermediary between clients and servers.
- Can inspect application data.

**4. Circuit-Level Gateway**

- Monitors TCP or similar session establishment.
- Checks whether connections are legitimate.
- Does not necessarily inspect application payload.

**5. Next-Generation Firewall (NGFW)**

- Provides advanced inspection.
- May include application awareness, intrusion prevention and threat intelligence.

### Firewall Architecture

```text
        Internet
            |
            v
        Firewall
            |
            v
     Internal Network
            |
            v
     Private Computers
```

### Hardware vs Software Firewall

| Hardware Firewall | Software Firewall |
|---|---|
| Dedicated network device or appliance | Program running on a computer or server |
| Protects multiple devices | Commonly protects an individual host |
| Often deployed at network boundaries | Often deployed on endpoints |

**Exam Point:** A firewall controls network traffic according to security policies.

---

## 20. Network Devices

Network devices are hardware components used to connect computers and manage data communication.

Important devices include:

1. Repeater
2. Hub
3. Bridge
4. Switch
5. Router
6. Gateway

### 20.1 Repeater

A repeater is a physical-layer device used to regenerate weakened signals.

### Functions

- Regenerates signals.
- Extends the communication distance.
- Does not filter traffic based on MAC or IP addresses.

**OSI Layer:** Physical Layer (Layer 1).

### 20.2 Hub

A hub is a basic networking device used to connect multiple computers in a LAN.

It broadcasts incoming signals to all other connected ports.

### Features

1. Operates at the Physical Layer.
2. Does not understand MAC addresses.
3. Sends incoming data to all other ports.
4. Creates a single collision domain.
5. Generally operates in half-duplex mode in traditional Ethernet.

**OSI Layer:** Physical Layer (Layer 1).

### Types of Hub

- Passive Hub
- Active Hub
- Intelligent Hub

### 20.3 Bridge

A bridge connects two or more LAN segments.

It uses MAC addresses to filter and forward frames.

### Features

1. Operates at the Data Link Layer.
2. Uses MAC addresses.
3. Separates collision domains.
4. Filters unnecessary traffic.
5. Traditionally connects LAN segments.

**OSI Layer:** Data Link Layer (Layer 2).

### 20.4 Switch

A switch connects multiple devices in a LAN.

It forwards frames based on MAC addresses.

### Features

1. Commonly operates at Layer 2.
2. Maintains a MAC address table.
3. Sends frames to the appropriate destination port.
4. Each switch port is a separate collision domain.
5. Supports full-duplex communication.
6. Some switches also perform Layer 3 routing.

### MAC Address Learning

A switch learns MAC addresses by examining the source MAC address of incoming frames.

### Switching Methods

**1. Store-and-Forward**

- Receives the complete frame.
- Checks the frame for errors.
- Forwards the frame if valid.

**2. Cut-Through**

- Begins forwarding after reading the destination MAC address.
- Has lower latency.
- May forward corrupted frames.

**3. Fragment-Free**

- Reads the first 64 bytes before forwarding.
- Attempts to avoid forwarding collision fragments.

### 20.5 Router

A router connects different networks and forwards packets based on IP addresses.

### Features

1. Operates at the Network Layer.
2. Uses IP addresses.
3. Maintains a routing table.
4. Selects paths for packet forwarding.
5. Separates broadcast domains by default.
6. Connects different IP networks.

**OSI Layer:** Network Layer (Layer 3).

### 20.6 Gateway

A gateway connects networks that may use different protocols or architectures.

It can perform protocol conversion and data-format translation.

### Features

1. Connects dissimilar networks.
2. Performs protocol conversion when required.
3. Can operate at multiple OSI layers.
4. Provides an entry and exit point between networks.

**Exam Point:** A gateway is often described as a protocol converter.

---

## 21. Comparison of Network Devices

| Device | OSI Layer | Main Address Used | Main Function |
|---|---|---|---|
| Repeater | Physical | None | Regenerates signals |
| Hub | Physical | None | Broadcasts signals to all ports |
| Bridge | Data Link | MAC | Connects LAN segments |
| Switch | Data Link (commonly) | MAC | Forwards frames |
| Router | Network | IP | Routes packets |
| Gateway | Multiple layers | Depends on function | Connects dissimilar networks |

### Hub vs Switch

| Hub | Switch |
|---|---|
| Layer 1 | Commonly Layer 2 |
| Does not use MAC addresses | Uses MAC addresses |
| Sends data to all other ports | Forwards frames to destination port |
| One collision domain | Each port is a separate collision domain |
| Shared bandwidth in traditional hub | Dedicated link bandwidth per port |
| Generally half-duplex | Commonly full-duplex |

### Switch vs Router

| Switch | Router |
|---|---|
| Commonly operates at Layer 2 | Operates at Layer 3 |
| Uses MAC addresses | Uses IP addresses |
| Connects devices within a LAN | Connects different networks |
| Forwards frames | Forwards packets |
| Separates collision domains | Separates broadcast domains by default |

### Bridge vs Switch

| Bridge | Switch |
|---|---|
| Connects LAN segments | Connects multiple network devices |
| Traditionally has fewer ports | Usually has many ports |
| Uses MAC addresses | Uses MAC addresses |
| Layer 2 | Commonly Layer 2 |
| Software-based forwarding in many traditional designs | Commonly hardware-based forwarding |

---

## 22. Important Application Layer Protocols: Quick Comparison

| Protocol | Full Form | Default Port | Transport Protocol |
|---|---|---:|---|
| HTTP | Hypertext Transfer Protocol | 80 | TCP |
| HTTPS | HTTP Secure | 443 | TCP; HTTP/3 uses QUIC over UDP |
| FTP | File Transfer Protocol | 20, 21 | TCP |
| SMTP | Simple Mail Transfer Protocol | 25 | TCP |
| POP3 | Post Office Protocol Version 3 | 110 | TCP |
| IMAP | Internet Message Access Protocol | 143 | TCP |
| DNS | Domain Name System | 53 | UDP/TCP |
| Telnet | Remote Terminal Protocol | 23 | TCP |
| SSH | Secure Shell | 22 | TCP |
| SNMP | Simple Network Management Protocol | 161, 162 | UDP |
| TFTP | Trivial File Transfer Protocol | 69 | UDP |
| DHCP | Dynamic Host Configuration Protocol | 67, 68 | UDP |
| NTP | Network Time Protocol | 123 | UDP |

**Note:** Port numbers listed are standard default ports. Actual deployments may use different ports.

---

## 23. Important Comparisons for BPSC TRE

### SMTP vs POP3 vs IMAP

| SMTP | POP3 | IMAP |
|---|---|---|
| Sends email | Retrieves email | Accesses and manages email |
| Push protocol | Download-oriented | Server-based access |
| Port 25 | Port 110 | Port 143 |
| TCP | TCP | TCP |

### FTP vs HTTP

| FTP | HTTP |
|---|---|
| Designed for file transfer | Designed for web resource transfer |
| Uses separate control and data connections | Uses request-response communication |
| TCP ports 20 and 21 traditionally | TCP port 80 |
| Supports file management operations | Supports web methods |

### DNS vs DHCP

| DNS | DHCP |
|---|---|
| Resolves domain names | Assigns network configuration |
| Port 53 | Ports 67 and 68 |
| Uses UDP and TCP | Uses UDP |
| Name resolution | Dynamic host configuration |

### Telnet vs SSH

| Telnet | SSH |
|---|---|
| Port 23 | Port 22 |
| Unencrypted | Encrypted |
| Less secure | More secure |
| Remote terminal access | Secure remote access |

---

## 24. Important One-Liners for BPSC TRE 4.0

1. The Application Layer is the seventh layer of the OSI Model.
2. The Application Layer is the topmost OSI layer.
3. HTTP stands for Hypertext Transfer Protocol.
4. HTTPS is HTTP protected by TLS.
5. HTTP uses port 80 by default.
6. HTTPS uses port 443 by default.
7. SMTP is used for sending emails.
8. SMTP traditionally uses TCP port 25.
9. POP3 is used for retrieving emails.
10. POP3 uses TCP port 110.
11. IMAP is used to access and manage emails on a mail server.
12. IMAP uses TCP port 143.
13. MIME supports multimedia email content.
14. FTP stands for File Transfer Protocol.
15. FTP uses TCP.
16. FTP control connection traditionally uses port 21.
17. Traditional active FTP uses server port 20 for data transfer.
18. TFTP uses UDP port 69.
19. DNS stands for Domain Name System.
20. DNS translates domain names into IP addresses.
21. DNS uses port 53.
22. An A record maps a name to an IPv4 address.
23. An AAAA record maps a name to an IPv6 address.
24. An MX record identifies mail exchange servers.
25. A CNAME record represents an alias.
26. A PTR record is used for reverse DNS lookup.
27. The root domain is represented by a dot (.).
28. DNS is hierarchical and distributed.
29. Telnet uses TCP port 23.
30. SSH uses TCP port 22.
31. Telnet sends data in plaintext.
32. SSH provides encrypted remote access.
33. ARPANET was an important predecessor of the Internet.
34. ARPANET used packet switching.
35. ARPANET adopted TCP/IP on 1 January 1983.
36. X.25 is a connection-oriented packet-switched standard.
37. SNMP is used for network management.
38. SNMP uses UDP port 161 for requests and responses.
39. SNMP uses UDP port 162 for traps and notifications.
40. MIB stands for Management Information Base.
41. SNMPv3 provides authentication and encryption features.
42. VoIP stands for Voice over Internet Protocol.
43. SIP is used for session initiation and management.
44. RTP carries real-time media.
45. RPC stands for Remote Procedure Call.
46. RPC supports distributed computing.
47. Marshalling converts parameters into a transferable format.
48. A firewall controls network traffic according to security rules.
49. A repeater operates at the Physical Layer.
50. A hub operates at the Physical Layer.
51. A bridge operates at the Data Link Layer.
52. A traditional Layer 2 switch uses MAC addresses.
53. A router uses IP addresses.
54. A router operates at the Network Layer.
55. A gateway can perform protocol conversion.
56. A hub creates a single collision domain.
57. Each switch port is a separate collision domain.
58. A router separates broadcast domains by default.
59. HTTP is stateless by default.
60. Cookies help maintain state across HTTP requests.
61. GET is used to retrieve a resource.
62. POST is commonly used to submit data.
63. PUT is an idempotent HTTP method.
64. DELETE is an idempotent HTTP method.
65. HTTP status code 200 means OK.
66. HTTP status code 301 means Moved Permanently.
67. HTTP status code 404 means Not Found.
68. HTTP status code 500 means Internal Server Error.
69. HTTP status code 503 means Service Unavailable.
70. HTTP/2 supports multiplexing.
71. HTTP/3 uses QUIC.
72. QUIC uses UDP.
73. The World Wide Web was invented by Tim Berners-Lee.
74. URL stands for Uniform Resource Locator.
75. FTP uses separate control and data connections.

---

## 25. Quick Revision Table

| Topic | Most Important Fact |
|---|---|
| Application Layer | Layer 7 of OSI |
| SMTP | Email sending |
| POP3 | Email retrieval/download |
| IMAP | Server-based email access |
| MIME | Multimedia email |
| FTP | File transfer |
| WWW | Collection of interlinked web resources |
| Cookie | Small browser-stored data |
| HTTP | Stateless request-response protocol |
| HTTPS | HTTP over TLS |
| DNS | Domain name resolution |
| Telnet | Unsecured remote login |
| ARPANET | Predecessor of Internet |
| X.25 | Connection-oriented packet switching |
| SNMP | Network management |
| VoIP | Voice communication over IP |
| RPC | Remote procedure execution |
| Firewall | Network traffic filtering |
| Repeater | Signal regeneration |
| Hub | Broadcasts to all ports |
| Bridge | Connects LAN segments |
| Switch | MAC-based frame forwarding |
| Router | IP-based packet forwarding |
| Gateway | Connects dissimilar networks |

---

## 26. Most Important Topics for BPSC TRE 4.0

Give special attention to these topics while preparing for the examination:

1. SMTP, POP3 and IMAP differences.
2. MIME and its functions.
3. FTP active and passive modes.
4. HTTP methods and status codes.
5. HTTP vs HTTPS.
6. DNS hierarchy and name resolution.
7. DNS record types: A, AAAA, MX, CNAME, NS and PTR.
8. Telnet vs SSH.
9. ARPANET history and TCP/IP adoption.
10. X.25 architecture and characteristics.
11. SNMP components, operations and port numbers.
12. VoIP protocols: SIP, RTP and RTCP.
13. RPC architecture and marshalling.
14. Firewall types.
15. Repeater, Hub, Bridge, Switch, Router and Gateway differences.
16. Common application-layer protocol port numbers.

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Excellence.**
