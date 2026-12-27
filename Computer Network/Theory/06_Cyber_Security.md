The Dheeraj Academy | Cyber Security | BPSC TRE 4.0

# Chapter 1: Introduction to Cyber Security

## 1.1 Introduction to Cyber Security

Cyber Security refers to the practice of protecting computers, servers, networks, applications, digital devices, and data from unauthorized access, cyberattacks, damage, theft, or disruption.

It involves technologies, processes, policies, and practices designed to protect digital information and information systems.

**Definition:** Cyber Security is the protection of computer systems, networks, and data against cyber threats, unauthorized access, and malicious activities.

### Objectives of Cyber Security

1. To protect sensitive information from unauthorized access.
2. To prevent data theft and data modification.
3. To ensure the availability of computer systems and services.
4. To protect networks from cyberattacks.
5. To maintain privacy and confidentiality.
6. To prevent financial fraud and identity theft.
7. To ensure secure communication over networks.

### Importance of Cyber Security

- Protects personal and organizational information.
- Prevents financial losses caused by cybercrime.
- Protects government and military information.
- Ensures secure online transactions.
- Prevents unauthorized access to computer systems.
- Protects critical infrastructure such as banking, electricity, healthcare, and transportation.
- Maintains trust in digital services.

## 1.2 Information Security vs Cyber Security

| Basis | Information Security | Cyber Security |
|---|---|---|
| Meaning | Protects information in all forms. | Protects digital systems and information from cyber threats. |
| Scope | Broader information protection. | Primarily focuses on cyberspace. |
| Data | Digital and physical data. | Mainly digital data. |
| Examples | Protecting paper documents and digital records. | Protecting websites, networks, and databases. |

**Important:** Cyber Security is a part of the broader field of Information Security.

## 1.3 CIA Triad (Fundamental Principles of Cyber Security)

The CIA Triad is the fundamental security model consisting of three principles:

1. Confidentiality
2. Integrity
3. Availability

### A. Confidentiality

Confidentiality ensures that information is accessible only to authorized users.

**Examples:**
- Password protection.
- Data encryption.
- Access control.
- Biometric authentication.

### B. Integrity

Integrity ensures that data remains accurate, complete, and unaltered during storage or transmission unless modified by an authorized user.

**Examples:**
- Hash functions.
- Digital signatures.
- Checksums.
- Access permissions.

### C. Availability

Availability ensures that systems, services, and data remain accessible to authorized users whenever required.

**Examples:**
- Regular backups.
- Redundant servers.
- Disaster recovery.
- Protection against DoS attacks.

| Principle | Meaning | Example |
|---|---|---|
| Confidentiality | Prevent unauthorized access. | Encryption |
| Integrity | Prevent unauthorized modification. | Hashing |
| Availability | Ensure accessibility. | Backup and redundancy |

**Exam Facts:**
- CIA stands for Confidentiality, Integrity, and Availability.
- Encryption primarily supports confidentiality.
- Hashing helps verify data integrity.
- Backup and redundancy support availability.

## 1.4 AAA Security Model

AAA stands for:

1. Authentication
2. Authorization
3. Accounting

### A. Authentication

Authentication verifies the identity of a user or system.

**Example:** Logging into an account using a username and password.

### B. Authorization

Authorization determines what resources or operations an authenticated user is permitted to access.

**Example:** A student can view marks but cannot modify examination records.

### C. Accounting

Accounting records and monitors user activities and resource usage.

**Example:** Maintaining logs of user login times and activities.

| Term | Purpose |
|---|---|
| Authentication | Who are you? |
| Authorization | What are you allowed to do? |
| Accounting | What did you do? |

**Important:** Authentication comes before authorization in a typical access-control process.

---

# Chapter 2: Cyber Threats and Vulnerabilities

## 2.1 Cyber Threat

A cyber threat is any potential malicious activity that can exploit a vulnerability and cause damage to a computer system, network, or data.

Examples:
- Malware.
- Phishing.
- Ransomware.
- Password attacks.
- Denial of Service attacks.

## 2.2 Vulnerability

A vulnerability is a weakness or flaw in a computer system, software, network, or security configuration that can be exploited by an attacker.

Examples:
- Weak passwords.
- Outdated software.
- Unpatched operating systems.
- Improper access permissions.
- Misconfigured servers.

## 2.3 Exploit

An exploit is a technique, code, or method used to take advantage of a vulnerability in a system.

## 2.4 Risk

Cybersecurity risk refers to the possibility of loss or damage resulting from a cyber threat exploiting a vulnerability.

A simplified relationship is:

**Risk = Threat × Vulnerability × Impact**

This is a conceptual relationship; actual risk calculations depend on the risk assessment methodology.

## 2.5 Types of Cyber Threats

### A. Malware

Malware (Malicious Software) is software intentionally designed to damage, disrupt, steal information from, or gain unauthorized access to computer systems.

Major types of malware:

#### 1. Virus

A computer virus is malicious code that attaches itself to a legitimate file or program and replicates when the infected host is executed.

Characteristics:
- Requires a host file or program.
- Can spread through infected files.
- May corrupt or delete data.
- Usually requires user interaction or execution of the infected host.

#### 2. Worm

A worm is standalone malicious software that can self-replicate and spread across computer networks without attaching itself to another program.

Characteristics:
- Does not require a host file.
- Can spread automatically.
- May consume network bandwidth.
- Can infect multiple computers rapidly.

#### 3. Trojan Horse

A Trojan Horse is malware that disguises itself as legitimate or useful software to trick users into installing or executing it.

Characteristics:
- Appears to be genuine software.
- May steal sensitive information.
- Can create unauthorized access.
- Does not self-replicate like a worm.

#### 4. Ransomware

Ransomware is malware that encrypts or otherwise blocks access to a victim's data or systems and demands payment for restoration or release.

Example: An attacker encrypts organizational files and demands a ransom.

#### 5. Spyware

Spyware secretly monitors user activities and collects information without proper consent.

Examples:
- Tracking browsing activities.
- Stealing login credentials.
- Monitoring personal information.

#### 6. Adware

Adware is software that automatically displays unwanted advertisements.

Some adware also tracks user activities or redirects browsers.

#### 7. Rootkit

A rootkit is malicious software designed to hide its presence and maintain privileged or unauthorized access to a computer system.

#### 8. Keylogger

A keylogger records keystrokes made by a user.

It may be used to steal:
- Passwords.
- Banking credentials.
- Personal information.

#### 9. Bot and Botnet

A bot is a compromised computer or device controlled remotely by an attacker.

A botnet is a collection of compromised devices controlled by an attacker, often used for DDoS attacks, spam distribution, and other malicious activities.

### Difference Between Virus, Worm, and Trojan Horse

| Basis | Virus | Worm | Trojan Horse |
|---|---|---|---|
| Host requirement | Requires a host file/program | No host required | Disguises itself as legitimate software |
| Self-replication | Yes | Yes | No |
| Spread | Through infected files/programs | Automatically through networks | Through deception and execution |
| Main characteristic | Infects files | Spreads independently | Tricks users |

**Exam Tip:** A worm can spread without attaching itself to a host program, whereas a virus generally requires a host.

## 2.6 Social Engineering

Social Engineering is a psychological manipulation technique used by attackers to trick people into revealing confidential information or performing actions that compromise security.

Common types:

### 1. Phishing

Phishing is a cyberattack in which attackers send fraudulent emails, messages, or websites pretending to be legitimate organizations to steal sensitive information.

Example: A fake bank email asking users to verify their account credentials.

### 2. Spear Phishing

A targeted phishing attack directed toward a specific individual or organization.

### 3. Whaling

A phishing attack specifically targeting senior executives or high-profile individuals.

### 4. Smishing

Phishing conducted through SMS or text messages.

### 5. Vishing

Phishing conducted through voice calls.

### 6. Pharming

An attack that redirects users from legitimate websites to fraudulent websites, often through DNS manipulation or other redirection techniques.

### 7. Baiting

An attacker offers something attractive, such as free software or an infected USB drive, to trick users into compromising their systems.

### 8. Shoulder Surfing

An attacker observes a person's screen or keyboard to steal confidential information such as passwords or PINs.

### 9. Tailgating

An unauthorized person gains physical access to a restricted area by following an authorized person.

## 2.7 Password Attacks

Password attacks are techniques used to obtain or compromise user passwords.

Major types:

1. Brute Force Attack: Trying many possible password combinations until the correct password is found.
2. Dictionary Attack: Trying passwords from a predefined list of commonly used words and passwords.
3. Credential Stuffing: Using previously leaked username-password combinations on other websites.
4. Password Spraying: Trying a small number of common passwords against many user accounts.
5. Rainbow Table Attack: Using precomputed tables of password hashes to recover weak passwords.
6. Keylogging: Capturing keystrokes to obtain passwords.

## 2.8 Insider Threat

An insider threat originates from a person who has authorized access to an organization's systems or information.

Types:
- Malicious Insider: Intentionally steals or damages information.
- Negligent Insider: Accidentally exposes information due to careless behavior.
- Compromised Insider: An authorized account or device is taken over by an attacker.

---

# Chapter 3: Types of Cyberattacks

## 3.1 Denial of Service (DoS) Attack

A Denial of Service attack attempts to make a computer system, server, or network unavailable to legitimate users by overwhelming it with requests or exploiting resource limitations.

## 3.2 Distributed Denial of Service (DDoS) Attack

A DDoS attack is a DoS attack launched from multiple compromised devices or systems simultaneously.

| DoS | DDoS |
|---|---|
| Usually originates from one attacking source. | Originates from multiple distributed sources. |
| Comparatively easier to identify the source. | More difficult to identify and mitigate the sources. |
| Limited attack resources. | Uses resources from multiple devices. |

## 3.3 Man-in-the-Middle (MITM) Attack

A MITM attack occurs when an attacker secretly intercepts or potentially modifies communication between two parties who believe they are communicating directly.

Example: Intercepting communication over an insecure public Wi-Fi network.

## 3.4 Replay Attack

A replay attack occurs when an attacker captures valid communication data and retransmits it later to gain unauthorized access or repeat an authorized action.

Prevention:
- Nonces.
- Timestamps.
- Session tokens.
- Challenge-response authentication.

## 3.5 SQL Injection (SQLi)

SQL Injection is an attack in which malicious SQL statements are inserted into application inputs to manipulate database queries.

Possible consequences:
- Unauthorized data access.
- Data modification.
- Data deletion.
- Authentication bypass.

Prevention:
- Prepared statements.
- Parameterized queries.
- Input validation.
- Least-privilege database accounts.

## 3.6 Cross-Site Scripting (XSS)

Cross-Site Scripting is a web security vulnerability in which attackers inject malicious scripts into web pages viewed by other users.

Types:
1. Stored XSS: Malicious script is stored on the server and delivered to users.
2. Reflected XSS: Malicious script is reflected through an immediate server response.
3. DOM-Based XSS: Vulnerability occurs due to insecure client-side JavaScript handling of data.

Prevention:
- Output encoding.
- Input validation.
- Content Security Policy (CSP).
- Secure coding practices.

## 3.7 Cross-Site Request Forgery (CSRF)

CSRF is an attack that tricks an authenticated user's browser into sending an unwanted request to a website where the user is already logged in.

Prevention:
- CSRF tokens.
- SameSite cookies.
- Origin and Referer validation.
- Reauthentication for sensitive operations.

## 3.8 Session Hijacking

Session hijacking occurs when an attacker obtains or takes control of a valid user's session identifier to impersonate that user.

Prevention:
- HTTPS.
- Secure session cookies.
- Session expiration.
- Session ID regeneration after authentication.

## 3.9 Zero-Day Attack

A zero-day attack exploits a software vulnerability that is unknown to the vendor or for which no effective patch is available at the time of exploitation.

**Important:** A zero-day vulnerability is a previously unknown or unpatched security flaw; a zero-day exploit is the method used to exploit it.

## 3.10 Spoofing

Spoofing is the act of pretending to be a trusted person, device, or system by falsifying identity information.

Types:
- IP Spoofing.
- Email Spoofing.
- DNS Spoofing.
- MAC Spoofing.
- Website Spoofing.

## 3.11 Sniffing

Sniffing is the process of capturing and analyzing network traffic.

- Passive Sniffing: Monitoring network traffic without modifying it.
- Active Sniffing: Involves manipulating or injecting traffic to capture information.

## 3.12 Eavesdropping

Eavesdropping refers to secretly listening to or intercepting private communication.

## 3.13 Session Fixation

Session fixation is an attack in which an attacker makes a victim use a session identifier known to the attacker, allowing the attacker to hijack the authenticated session.

---

# Chapter 4: Cryptography

## 4.1 Introduction to Cryptography

Cryptography is the science of securing information by transforming readable data into an unreadable form so that only authorized parties can access or understand it.

It is widely used in:
- Secure communication.
- Online banking.
- Digital signatures.
- Password protection.
- E-commerce.
- Secure data storage.

## 4.2 Basic Terminology

| Term | Meaning |
|---|---|
| Plaintext | Original readable message. |
| Ciphertext | Encrypted unreadable message. |
| Encryption | Converting plaintext into ciphertext. |
| Decryption | Converting ciphertext back into plaintext. |
| Cipher | Algorithm used for encryption and decryption. |
| Key | Information used by a cryptographic algorithm. |
| Cryptanalysis | Study of techniques to break cryptographic systems. |
| Cryptology | Study of cryptography and cryptanalysis. |

## 4.3 Types of Cryptography

Cryptography is broadly classified into:

1. Symmetric Key Cryptography.
2. Asymmetric Key Cryptography.
3. Hash Functions.

### A. Symmetric Key Cryptography

Symmetric encryption uses the same secret key for both encryption and decryption.

**Working:**
- Sender encrypts plaintext using a secret key.
- Receiver decrypts ciphertext using the same secret key.

Examples:
- DES.
- 3DES.
- AES.
- Blowfish.
- RC4 (stream cipher; obsolete and insecure for modern use).

Advantages:
- Fast encryption and decryption.
- Suitable for large amounts of data.
- Lower computational overhead.

Disadvantages:
- Secure key distribution is difficult.
- Key management becomes complicated when many users communicate.

### B. Asymmetric Key Cryptography

Asymmetric cryptography uses two mathematically related keys:

1. Public Key.
2. Private Key.

The public key can be shared openly, whereas the private key must remain secret.

**For confidentiality:**
- Sender encrypts data using the receiver's public key.
- Receiver decrypts data using their private key.

**For digital signatures:**
- The sender signs using their private key.
- The receiver verifies using the sender's public key.

Examples:
- RSA.
- ECC.
- ElGamal.
- Diffie-Hellman (key agreement mechanism).

Advantages:
- Supports secure key establishment.
- Enables digital signatures.
- Reduces the need to share a secret encryption key beforehand.

Disadvantages:
- Generally slower than symmetric encryption.
- Requires more computational resources.

### Difference Between Symmetric and Asymmetric Cryptography

| Basis | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared secret key | Public-private key pair |
| Speed | Generally faster | Generally slower |
| Key distribution | Secret key must be securely shared | Public key can be shared openly |
| Main use | Bulk data encryption | Key establishment and digital signatures |
| Examples | AES, DES | RSA, ECC |

## 4.4 Important Symmetric Encryption Algorithms

### 1. DES (Data Encryption Standard)

- Symmetric block cipher.
- Block size: 64 bits.
- Key size: 56 effective bits.
- Uses 16 rounds of Feistel structure.
- Considered insecure against modern brute-force attacks.

### 2. 3DES (Triple DES)

- Applies DES encryption operations three times.
- Uses 64-bit block size.
- Has an effective security strength dependent on its keying option.
- Largely deprecated for modern applications.

### 3. AES (Advanced Encryption Standard)

AES is a widely used symmetric block encryption algorithm.

Features:
- Block size: 128 bits.
- Key sizes: 128, 192, and 256 bits.
- Number of rounds: 10, 12, and 14 respectively.

| AES Key Size | Number of Rounds |
|---|---|
| 128 bits | 10 |
| 192 bits | 12 |
| 256 bits | 14 |

**Important:** AES is based on a substitution-permutation network, not a Feistel network.

### 4. Blowfish

- Symmetric block cipher.
- Block size: 64 bits.
- Variable key length: 32 to 448 bits.
- Uses a 16-round Feistel structure.

### 5. RC4

- Symmetric stream cipher.
- Generates a pseudorandom keystream.
- Historically used in protocols such as WEP.
- Considered insecure and should not be used in modern applications.

## 4.5 Important Asymmetric Algorithms

### 1. RSA (Rivest-Shamir-Adleman)

RSA is an asymmetric cryptographic algorithm based on the mathematical difficulty of factoring large integers.

Uses:
- Encryption.
- Digital signatures.
- Key establishment in certain protocols.

### 2. Diffie-Hellman Key Exchange

Diffie-Hellman is a key agreement algorithm that allows two parties to establish a shared secret over an insecure communication channel.

**Important:** Basic Diffie-Hellman does not itself provide authentication and can be vulnerable to MITM attacks without additional protection.

### 3. ECC (Elliptic Curve Cryptography)

ECC is based on mathematical operations involving elliptic curves over finite fields.

Advantages:
- Provides strong security with relatively smaller key sizes.
- Lower storage and bandwidth requirements.
- Suitable for mobile and resource-constrained devices.

## 4.6 Hash Functions

A cryptographic hash function converts input data of arbitrary length into a fixed-length output called a hash value or message digest.

Properties:
1. Deterministic: Same input produces the same hash.
2. Fixed-length output.
3. Preimage resistance.
4. Second-preimage resistance.
5. Collision resistance.
6. Efficient computation.

Examples:
- MD5.
- SHA-1.
- SHA-256.
- SHA-512.

**Important:**
- MD5 produces a 128-bit hash.
- SHA-1 produces a 160-bit hash.
- SHA-256 produces a 256-bit hash.
- SHA-512 produces a 512-bit hash.

MD5 and SHA-1 are not considered secure against collision attacks for modern security applications.

### Applications of Hash Functions

- Data integrity verification.
- Digital signatures.
- Message authentication.
- File verification.
- Password storage (using specialized password-hashing algorithms).

**Note:** Passwords should be stored using password-hashing algorithms such as Argon2id, bcrypt, scrypt, or PBKDF2 with appropriate salts and parameters, rather than plain SHA-256 or MD5.

## 4.7 Digital Signature

A digital signature is a cryptographic mechanism used to verify the authenticity and integrity of a digital message or document and provide evidence of the signer's identity.

Working:
1. The sender generates a hash of the message.
2. The sender signs the hash using their private key.
3. The receiver verifies the signature using the sender's public key.
4. The receiver independently calculates the message hash.
5. The hashes are compared to verify integrity.

Objectives:
- Authentication.
- Integrity.
- Non-repudiation.

**Important:** Digital signatures do not automatically provide confidentiality.

## 4.8 Digital Certificate

A digital certificate is an electronic document that binds an entity's identity to a public key.

It is generally issued and digitally signed by a trusted Certificate Authority (CA).

Important components:
- Subject identity.
- Public key.
- Issuer information.
- Validity period.
- Serial number.
- Digital signature of the issuer.

## 4.9 Public Key Infrastructure (PKI)

PKI is a framework of hardware, software, policies, procedures, and people used to create, manage, distribute, store, and revoke digital certificates and public keys.

Important components:
- Certificate Authority (CA).
- Registration Authority (RA).
- Digital Certificates.
- Public and Private Keys.
- Certificate Revocation List (CRL).

---

# Chapter 5: Authentication and Access Control

## 5.1 Authentication

Authentication is the process of verifying the identity of a user, device, or system before granting access.

### Types of Authentication Factors

1. Something You Know: Password, PIN.
2. Something You Have: Smart card, security token, mobile phone.
3. Something You Are: Fingerprint, face recognition, iris scan.
4. Somewhere You Are: Geographic location.
5. Something You Do: Behavioral patterns such as typing rhythm.

## 5.2 Multi-Factor Authentication (MFA)

MFA requires two or more independent authentication factors from different categories.

Example:
- Password + OTP sent to a registered device.
- Password + Fingerprint.

**Important:** Two passwords are not two-factor authentication because both belong to the same factor category.

## 5.3 Biometric Authentication

Biometric authentication identifies a person using unique biological or behavioral characteristics.

Types:

**Physiological Biometrics:**
- Fingerprint.
- Iris recognition.
- Retina recognition.
- Facial recognition.
- Hand geometry.

**Behavioral Biometrics:**
- Voice patterns.
- Typing rhythm.
- Signature dynamics.
- Gait recognition.

## 5.4 Access Control

Access control is a security mechanism that determines which users can access particular resources and what operations they can perform.

### Types of Access Control

#### 1. DAC (Discretionary Access Control)

In DAC, the owner of a resource determines who can access it and what permissions they receive.

#### 2. MAC (Mandatory Access Control)

In MAC, access is controlled through centrally defined security policies and classification levels.

Example:
- Top Secret.
- Secret.
- Confidential.
- Public.

#### 3. RBAC (Role-Based Access Control)

Access permissions are assigned according to a user's organizational role.

Example:
- Administrator.
- Teacher.
- Student.

#### 4. ABAC (Attribute-Based Access Control)

Access decisions are based on attributes of the user, resource, action, and environment.

Example: Allowing access only to a teacher who belongs to a particular department and is accessing the system during permitted hours.

### Difference Between DAC, MAC, and RBAC

| Type | Access Based On |
|---|---|
| DAC | Resource owner permissions |
| MAC | Security policies and classification |
| RBAC | User roles |
| ABAC | Attributes and contextual rules |

## 5.5 Principle of Least Privilege

The Principle of Least Privilege states that users and systems should receive only the minimum permissions necessary to perform their assigned tasks.

## 5.6 Single Sign-On (SSO)

SSO allows a user to access multiple related applications using one authentication process.

Advantages:
- Reduces repeated logins.
- Improves user convenience.
- Simplifies access management.

## 5.7 Kerberos Authentication

Kerberos is a network authentication protocol that uses secret-key cryptography and tickets to authenticate users and services over an insecure network.

Important components:
- Client.
- Authentication Server (AS).
- Ticket Granting Server (TGS).
- Key Distribution Center (KDC).

**Important:** Kerberos is a ticket-based authentication protocol.

---

# Chapter 6: Network Security

## 6.1 Introduction to Network Security

Network Security refers to the protection of computer networks and their resources against unauthorized access, misuse, modification, and cyberattacks.

Objectives:
- Protect network infrastructure.
- Secure data transmission.
- Prevent unauthorized access.
- Monitor network activities.
- Maintain network availability.

## 6.2 Firewall

A firewall is a hardware device, software program, or combination of both that monitors and controls incoming and outgoing network traffic according to predefined security rules.

Types of Firewalls:

### 1. Packet Filtering Firewall

Examines packets based on information such as:
- Source IP address.
- Destination IP address.
- Port number.
- Protocol.

### 2. Stateful Inspection Firewall

Tracks active network connections and makes filtering decisions based on the state of connections.

### 3. Proxy Firewall

Acts as an intermediary between clients and external servers.

### 4. Next-Generation Firewall (NGFW)

Provides advanced security features such as:
- Deep packet inspection.
- Application awareness.
- Intrusion prevention.
- Threat intelligence integration.

## 6.3 IDS (Intrusion Detection System)

An IDS monitors network or system activities to identify suspicious behavior or possible security violations and generates alerts.

Types:
- NIDS: Network-based Intrusion Detection System.
- HIDS: Host-based Intrusion Detection System.

## 6.4 IPS (Intrusion Prevention System)

An IPS monitors traffic or system activities and can automatically block or prevent detected malicious activities.

### Difference Between IDS and IPS

| IDS | IPS |
|---|---|
| Detects suspicious activities. | Detects and can prevent malicious activities. |
| Generates alerts. | Can automatically block threats. |
| Generally operates passively or out-of-band. | Commonly deployed inline. |

## 6.5 VPN (Virtual Private Network)

A VPN creates a protected communication channel over an untrusted network, commonly the Internet.

Uses:
- Secure remote access.
- Protecting communication over public Wi-Fi.
- Connecting remote offices.
- Protecting data in transit.

Types:
1. Remote Access VPN.
2. Site-to-Site VPN.

Common VPN technologies and protocols:
- IPsec.
- OpenVPN.
- WireGuard.
- SSL/TLS-based VPN solutions.

## 6.6 SSL and TLS

SSL (Secure Sockets Layer) and TLS (Transport Layer Security) are cryptographic protocols designed to secure communication over networks.

**Important:**
- TLS is the successor to SSL.
- SSL is obsolete and insecure.
- HTTPS uses HTTP over TLS.

TLS provides:
- Confidentiality.
- Integrity.
- Server authentication.
- Optional client authentication.

## 6.7 HTTPS

HTTPS stands for Hypertext Transfer Protocol Secure.

It uses HTTP over TLS to protect communication between a web browser and a web server.

Default port: 443.

## 6.8 HTTP vs HTTPS

| HTTP | HTTPS |
|---|---|
| Hypertext Transfer Protocol | Hypertext Transfer Protocol Secure |
| Does not provide TLS encryption by itself. | Uses TLS protection. |
| Default port 80 | Default port 443 |
| No TLS-based server authentication. | Supports server authentication using certificates. |
| Less suitable for sensitive communication. | Suitable for secure web communication. |

## 6.9 Important Network Security Protocols

| Protocol | Purpose | Port |
|---|---|---|
| HTTP | Web communication | 80 |
| HTTPS | Secure web communication | 443 |
| FTP | File Transfer Protocol | 20, 21 |
| SFTP | Secure File Transfer over SSH | 22 |
| SSH | Secure remote login | 22 |
| Telnet | Remote terminal access | 23 |
| SMTP | Sending email | 25 |
| DNS | Domain name resolution | 53 |
| DHCP | Dynamic IP configuration | 67, 68 |
| POP3 | Receiving email | 110 |
| IMAP | Accessing email | 143 |
| SNMP | Network management | 161, 162 |
| LDAP | Directory services | 389 |
| LDAPS | LDAP over TLS | 636 |
| RDP | Remote Desktop Protocol | 3389 |

**Exam Facts:**
- SSH is more secure than Telnet for remote login.
- HTTPS uses port 443 by default.
- HTTP uses port 80 by default.
- DNS commonly uses port 53.
- SSH commonly uses port 22.

## 6.10 Secure Wi-Fi

Common wireless security standards:

1. WEP: Wired Equivalent Privacy; obsolete and insecure.
2. WPA: Wi-Fi Protected Access; introduced as an improvement over WEP.
3. WPA2: Uses AES-based CCMP for strong wireless protection.
4. WPA3: Provides improved wireless security and stronger protection against password-guessing attacks.

**Important:** WEP is considered insecure and should not be used.

---

# Chapter 7: Security Mechanisms and Techniques

## 7.1 Antivirus Software

Antivirus software detects, prevents, and removes malicious software from computer systems.

Common detection techniques:
- Signature-based detection.
- Heuristic-based detection.
- Behavior-based detection.

## 7.2 Encryption

Encryption converts readable plaintext into ciphertext using a cryptographic algorithm and key.

Applications:
- Disk encryption.
- Email encryption.
- Secure web communication.
- Database protection.

## 7.3 Data Backup

Backup is the process of creating additional copies of data so that it can be restored after data loss, corruption, hardware failure, or cyberattacks.

Types:

1. Full Backup: Copies all selected data.
2. Incremental Backup: Copies data changed since the most recent backup of any type.
3. Differential Backup: Copies data changed since the last full backup.

### Difference Between Incremental and Differential Backup

| Incremental Backup | Differential Backup |
|---|---|
| Backs up changes since the last backup. | Backs up changes since the last full backup. |
| Requires the last full backup and subsequent incremental backups for complete restoration. | Requires the last full backup and the latest differential backup. |
| Usually uses less storage. | Backup size generally increases until the next full backup. |

## 7.4 Data Loss Prevention (DLP)

DLP refers to technologies and policies designed to prevent sensitive information from being lost, misused, or accessed by unauthorized individuals.

## 7.5 Security Patch

A security patch is a software update designed to fix security vulnerabilities or weaknesses.

## 7.6 Security Audit

A security audit is a systematic examination of an organization's security policies, systems, procedures, and controls.

## 7.7 Security Logs

Security logs record events related to system access, authentication, network activities, and security incidents.

They help in:
- Detecting suspicious activity.
- Investigating incidents.
- Monitoring user behavior.
- Maintaining accountability.

## 7.8 Honeypot

A honeypot is a decoy system or resource designed to attract attackers and observe their activities.

Purpose:
- Detect attacks.
- Study attacker behavior.
- Gather threat intelligence.
- Divert attackers from real systems.

## 7.9 Sandbox

A sandbox is an isolated environment used to execute or test potentially unsafe programs without exposing the main system.

---

# Chapter 8: Cyber Security Standards and Best Practices

## 8.1 ISO/IEC 27001

ISO/IEC 27001 is an international standard that specifies requirements for establishing, implementing, maintaining, and continually improving an Information Security Management System (ISMS).

Main objectives:
- Manage information security risks.
- Protect confidentiality.
- Maintain integrity.
- Ensure availability.
- Improve security management.

## 8.2 NIST Cybersecurity Framework

The NIST Cybersecurity Framework provides guidance for managing cybersecurity risks.

Its six core functions in CSF 2.0 are:

1. Govern.
2. Identify.
3. Protect.
4. Detect.
5. Respond.
6. Recover.

**Important:** The earlier NIST Cybersecurity Framework 1.1 had five core functions. Govern was added in CSF 2.0.

## 8.3 Zero Trust Security

Zero Trust is a security model based on the principle of "Never Trust, Always Verify."

Main principles:
- Verify every access request.
- Apply least privilege.
- Continuously evaluate trust.
- Monitor users and devices.
- Assume that threats may exist inside and outside the network.

## 8.4 Defense in Depth

Defense in Depth is a security strategy that uses multiple layers of security controls to protect systems and data.

Examples:
- Firewall.
- Antivirus.
- Encryption.
- Access control.
- IDS/IPS.
- Physical security.
- Backup.

## 8.5 Cyber Hygiene

Cyber Hygiene refers to regular practices that help maintain the security and health of digital devices and systems.

Best practices:
1. Use strong and unique passwords.
2. Enable MFA.
3. Install software updates regularly.
4. Avoid suspicious links and attachments.
5. Use trusted antivirus software.
6. Back up important data.
7. Use secure Wi-Fi networks.
8. Avoid sharing confidential information.
9. Use HTTPS websites.
10. Lock devices when not in use.

---

# Chapter 9: Cybercrime and Cyber Laws in India

## 9.1 Cybercrime

Cybercrime refers to illegal activities involving computers, digital devices, networks, or the Internet.

Examples:
- Hacking.
- Identity theft.
- Online financial fraud.
- Phishing.
- Cyberstalking.
- Data theft.
- Ransomware attacks.
- Website defacement.

## 9.2 Types of Cybercrime

### 1. Hacking

Hacking involves identifying and exploiting weaknesses in computer systems or networks to gain access or perform other actions.

### 2. Identity Theft

Identity theft occurs when someone illegally obtains and uses another person's personal information.

### 3. Cyberstalking

Cyberstalking involves repeatedly using digital communication technologies to harass, threaten, or monitor an individual.

### 4. Cyberbullying

Cyberbullying refers to using digital platforms to threaten, humiliate, or harass another person.

### 5. Online Financial Fraud

Fraudulent activities carried out through digital platforms to steal money or financial information.

### 6. Data Breach

A data breach occurs when sensitive, confidential, or protected information is accessed or disclosed without authorization.

### 7. Website Defacement

Website defacement involves unauthorized modification of a website's appearance or content.

## 9.3 Information Technology Act, 2000

The Information Technology Act, 2000 is the primary Indian legislation that provides a legal framework for electronic records, electronic signatures, and certain cyber offences.

It came into force on 17 October 2000.

The Information Technology (Amendment) Act, 2008 introduced several important changes.

### Important Sections of the IT Act

| Section | Subject |
|---|---|
| Section 43 | Unauthorized access, downloading, introducing viruses, and other specified acts involving computer resources; civil liability. |
| Section 43A | Compensation for failure to protect sensitive personal data or information; its current legal status must be read with subsequent data protection legislation and notifications. |
| Section 65 | Tampering with computer source documents. |
| Section 66 | Computer-related offences involving dishonest or fraudulent acts under Section 43. |
| Section 66B | Receiving stolen computer resource or communication device. |
| Section 66C | Identity theft. |
| Section 66D | Cheating by personation using computer resources. |
| Section 66E | Violation of privacy. |
| Section 66F | Cyber terrorism. |
| Section 67 | Publishing or transmitting obscene material in electronic form. |
| Section 67A | Publishing or transmitting sexually explicit material in electronic form. |
| Section 67B | Child sexual abuse material-related offences. |
| Section 69 | Government power to intercept, monitor, or decrypt information subject to legal conditions. |
| Section 69A | Blocking public access to information through computer resources under specified conditions. |
| Section 70 | Protected systems. |
| Section 70A | National nodal agency for protection of Critical Information Infrastructure. |
| Section 70B | CERT-In and its functions. |
| Section 72 | Breach of confidentiality and privacy. |
| Section 72A | Disclosure of information in breach of lawful contract. |
| Section 79 | Certain exemptions from liability of intermediaries, subject to conditions. |

**Important Exam Facts:**
- Section 66C: Identity theft.
- Section 66D: Cheating by personation.
- Section 66F: Cyber terrorism.
- Section 67: Obscene electronic material.
- Section 69A: Blocking of online information.
- Section 70: Protected systems.
- Section 70B: CERT-In.

**Important:** Section 66A was struck down by the Supreme Court in Shreya Singhal v. Union of India (2015). It is not a valid offence provision.

## 9.4 CERT-In

CERT-In stands for Indian Computer Emergency Response Team.

It is the national agency for responding to computer security incidents in India, established under Section 70B of the IT Act.

Major functions:
- Collection and analysis of cybersecurity incidents.
- Issuing cybersecurity alerts and advisories.
- Coordinating incident response.
- Publishing vulnerability information.
- Supporting organizations in cybersecurity incident management.

Official website: https://www.cert-in.org.in/

## 9.5 NCIIPC

NCIIPC stands for National Critical Information Infrastructure Protection Centre.

It is the national nodal agency for protecting India's Critical Information Infrastructure under Section 70A of the IT Act.

Critical Information Infrastructure includes systems whose destruction or incapacitation may have a debilitating impact on national security, economy, public health, or safety.

## 9.6 Digital Personal Data Protection Act, 2023

The Digital Personal Data Protection (DPDP) Act, 2023 provides a legal framework for processing digital personal data in India.

Key concepts:
- Data Principal: Individual to whom personal data relates.
- Data Fiduciary: Person or entity determining the purpose and means of processing personal data.
- Consent: A legally recognized basis for processing personal data.
- Data Protection Board of India: Statutory body established under the Act.
- Data Principal Rights: Includes rights such as access to information about personal data, correction, erasure, and grievance redressal, subject to the Act.

**Important:** The DPDP Act, 2023 is different from the Information Technology Act, 2000.

---

# Chapter 10: Cyber Security in Emerging Technologies

## 10.1 Cloud Security

Cloud Security refers to policies, technologies, and controls used to protect cloud-based data, applications, and infrastructure.

Major risks:
- Data breaches.
- Account hijacking.
- Misconfiguration.
- Insecure APIs.
- Data loss.
- Insider threats.

Security measures:
- Encryption.
- MFA.
- Identity and access management.
- Regular backups.
- Security monitoring.
- Secure configuration.

## 10.2 IoT Security

IoT Security refers to protecting Internet of Things devices and their communication networks.

Examples:
- Smart cameras.
- Smart TVs.
- Smart home devices.
- Wearable devices.
- Industrial sensors.

Common threats:
- Weak default passwords.
- Insecure firmware.
- Unencrypted communication.
- Unauthorized access.
- Botnet attacks.

## 10.3 Mobile Security

Mobile security protects smartphones, tablets, mobile applications, and associated data.

Common threats:
- Malicious applications.
- Mobile phishing.
- Spyware.
- Insecure Wi-Fi.
- SIM swapping.
- Device theft.

## 10.4 Artificial Intelligence and Cyber Security

AI can be used in cybersecurity to:
- Detect abnormal network behavior.
- Identify malware.
- Analyze security logs.
- Detect phishing attempts.
- Automate threat monitoring.

AI can also be misused by attackers to:
- Generate convincing phishing messages.
- Automate attacks.
- Create deepfakes.
- Improve social engineering.

## 10.5 Blockchain Security

Blockchain is a distributed ledger technology in which records are maintained across a network of participants.

Security-related features:
- Cryptographic hashing.
- Digital signatures.
- Distributed consensus.
- Tamper-evident records.

**Important:** Blockchain is not automatically immune to all cyberattacks. Smart contract vulnerabilities, compromised private keys, and implementation flaws can create security risks.

---

# Chapter 11: Cyber Security Incident Management

## 11.1 Cyber Security Incident

A cybersecurity incident is an event that actually or potentially compromises the confidentiality, integrity, or availability of an information system or its data.

Examples:
- Malware infection.
- Unauthorized access.
- Data breach.
- Ransomware attack.
- DDoS attack.

## 11.2 Incident Response Lifecycle

A commonly used incident response lifecycle includes:

1. Preparation.
2. Detection and Analysis.
3. Containment.
4. Eradication.
5. Recovery.
6. Post-Incident Activity / Lessons Learned.

### Explanation

**Preparation:** Establish policies, tools, teams, and response plans.

**Detection and Analysis:** Identify and investigate suspicious activities.

**Containment:** Limit the impact and prevent further damage.

**Eradication:** Remove malware, malicious access, and root causes.

**Recovery:** Restore affected systems and services safely.

**Lessons Learned:** Review the incident and improve security controls.

## 11.3 Digital Forensics

Digital Forensics is the process of identifying, collecting, preserving, examining, analyzing, and presenting digital evidence.

Types:
- Computer Forensics.
- Network Forensics.
- Mobile Device Forensics.
- Database Forensics.
- Cloud Forensics.

### Chain of Custody

Chain of Custody is the documented process that records the collection, handling, transfer, and storage of digital evidence to maintain its integrity and authenticity.

---

# Chapter 12: Important Cyber Security Differences

## 12.1 Virus vs Malware

| Virus | Malware |
|---|---|
| A specific type of malicious software. | General term for malicious software. |
| Usually attaches to a host file or program. | Includes viruses, worms, Trojans, ransomware, etc. |

## 12.2 Encryption vs Hashing

| Encryption | Hashing |
|---|---|
| Converts plaintext into ciphertext. | Converts input into a fixed-length digest. |
| Reversible with the correct decryption key. | Designed to be one-way. |
| Used for confidentiality. | Used for integrity verification and other applications. |
| Examples: AES, RSA. | Examples: SHA-256, SHA-512. |

## 12.3 Encoding vs Encryption vs Hashing

| Basis | Encoding | Encryption | Hashing |
|---|---|---|---|
| Purpose | Data representation | Confidentiality | Integrity and verification |
| Key required | No secret key required | Yes | No secret key in ordinary hash functions |
| Reversible | Yes | Yes, with correct key | Designed to be one-way |
| Example | Base64 | AES | SHA-256 |

**Important:** Base64 is encoding, not encryption.

## 12.4 Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Verifies identity. | Determines access permissions. |
| Answers: Who are you? | Answers: What can you access? |
| Example: Password verification. | Example: Read-only or admin access. |

## 12.5 Firewall vs Antivirus

| Firewall | Antivirus |
|---|---|
| Controls network traffic. | Detects and removes malicious software. |
| Protects network boundaries and systems. | Protects devices and files. |
| Can block unauthorized connections. | Can detect infected files and malware. |

## 12.6 IDS vs IPS

| IDS | IPS |
|---|---|
| Intrusion Detection System. | Intrusion Prevention System. |
| Detects suspicious activity. | Detects and blocks malicious activity. |
| Generates alerts. | Can automatically prevent attacks. |

## 12.7 DoS vs DDoS

| DoS | DDoS |
|---|---|
| Usually one source. | Multiple distributed sources. |
| Comparatively limited resources. | Can use large botnets. |
| Comparatively easier to trace. | Often harder to mitigate. |

---

# Chapter 13: Important One-Liners for BPSC TRE 4.0

1. Cyber Security protects computer systems, networks, and data from cyber threats.
2. CIA stands for Confidentiality, Integrity, and Availability.
3. AAA stands for Authentication, Authorization, and Accounting.
4. A virus generally requires a host file or program.
5. A worm can spread independently without a host program.
6. A Trojan Horse disguises itself as legitimate software.
7. Ransomware demands payment after restricting access to data or systems.
8. Spyware secretly monitors user activities.
9. A keylogger records keystrokes.
10. A botnet is a network of compromised devices controlled by an attacker.
11. Phishing is a social engineering attack.
12. Smishing uses SMS messages.
13. Vishing uses voice calls.
14. Whaling targets senior executives or high-profile individuals.
15. DDoS attacks originate from multiple distributed sources.
16. SQL Injection targets database queries.
17. XSS involves injecting malicious scripts into web pages.
18. CSRF tricks an authenticated user's browser into making unwanted requests.
19. A zero-day attack exploits an unknown or unpatched vulnerability.
20. AES is a symmetric block cipher.
21. RSA is an asymmetric cryptographic algorithm.
22. DES uses a 56-bit effective key.
23. DES uses a 64-bit block size.
24. AES uses a 128-bit block size.
25. AES-128 uses 10 rounds.
26. AES-192 uses 12 rounds.
27. AES-256 uses 14 rounds.
28. MD5 produces a 128-bit digest.
29. SHA-1 produces a 160-bit digest.
30. SHA-256 produces a 256-bit digest.
31. SHA-512 produces a 512-bit digest.
32. Diffie-Hellman is a key agreement algorithm.
33. Digital signatures provide authentication, integrity, and non-repudiation.
34. Digital certificates bind identities to public keys.
35. PKI stands for Public Key Infrastructure.
36. CA stands for Certificate Authority.
37. MFA stands for Multi-Factor Authentication.
38. DAC stands for Discretionary Access Control.
39. MAC stands for Mandatory Access Control.
40. RBAC stands for Role-Based Access Control.
41. Firewall monitors and controls network traffic.
42. IDS detects suspicious activities.
43. IPS can detect and prevent malicious activities.
44. VPN stands for Virtual Private Network.
45. HTTPS uses TLS for secure communication.
46. HTTP uses port 80 by default.
47. HTTPS uses port 443 by default.
48. DNS uses port 53.
49. SSH uses port 22.
50. Telnet uses port 23.
51. FTP uses ports 20 and 21.
52. WEP is an obsolete wireless security protocol.
53. WPA3 is a modern Wi-Fi security standard.
54. Honeypot is a decoy system used to attract attackers.
55. Sandbox provides an isolated environment for testing programs.
56. ISO/IEC 27001 relates to Information Security Management Systems.
57. Zero Trust follows the principle "Never Trust, Always Verify."
58. NIST CSF 2.0 has six core functions.
59. CERT-In operates under Section 70B of the IT Act.
60. NCIIPC is associated with protection of Critical Information Infrastructure.
61. Section 66C of the IT Act deals with identity theft.
62. Section 66D deals with cheating by personation using computer resources.
63. Section 66F deals with cyber terrorism.
64. Section 66A was struck down by the Supreme Court in 2015.
65. The IT Act was enacted in 2000.
66. The DPDP Act was enacted in 2023.
67. Section 70 deals with protected systems.
68. Section 69A deals with blocking public access to information.
69. Section 65 deals with tampering with computer source documents.
70. Digital forensics deals with the investigation and analysis of digital evidence.

---

# Chapter 14: Important Full Forms

| Abbreviation | Full Form |
|---|---|
| CIA | Confidentiality, Integrity, Availability |
| AAA | Authentication, Authorization, Accounting |
| AES | Advanced Encryption Standard |
| DES | Data Encryption Standard |
| RSA | Rivest-Shamir-Adleman |
| SHA | Secure Hash Algorithm |
| MD5 | Message Digest 5 |
| PKI | Public Key Infrastructure |
| CA | Certificate Authority |
| RA | Registration Authority |
| SSL | Secure Sockets Layer |
| TLS | Transport Layer Security |
| HTTPS | Hypertext Transfer Protocol Secure |
| VPN | Virtual Private Network |
| IDS | Intrusion Detection System |
| IPS | Intrusion Prevention System |
| DDoS | Distributed Denial of Service |
| DoS | Denial of Service |
| SQLi | SQL Injection |
| XSS | Cross-Site Scripting |
| CSRF | Cross-Site Request Forgery |
| MFA | Multi-Factor Authentication |
| OTP | One-Time Password |
| DAC | Discretionary Access Control |
| MAC | Mandatory Access Control |
| RBAC | Role-Based Access Control |
| ABAC | Attribute-Based Access Control |
| SSH | Secure Shell |
| FTP | File Transfer Protocol |
| SFTP | SSH File Transfer Protocol |
| DNS | Domain Name System |
| HTTP | Hypertext Transfer Protocol |
| WEP | Wired Equivalent Privacy |
| WPA | Wi-Fi Protected Access |
| IDS | Intrusion Detection System |
| DLP | Data Loss Prevention |
| ISMS | Information Security Management System |
| CERT-In | Indian Computer Emergency Response Team |
| NCIIPC | National Critical Information Infrastructure Protection Centre |
| IT | Information Technology |
| DPDP | Digital Personal Data Protection |
| NIST | National Institute of Standards and Technology |
| IoT | Internet of Things |
| PKCS | Public-Key Cryptography Standards |

---

# Chapter 15: Most Important Topics for BPSC TRE 4.0

The following topics should receive special attention during revision and MCQ practice:

1. CIA Triad and AAA Model.
2. Virus, Worm, Trojan Horse, Ransomware, and Spyware.
3. Phishing and Types of Social Engineering.
4. DoS and DDoS Attacks.
5. SQL Injection, XSS, and CSRF.
6. Symmetric and Asymmetric Cryptography.
7. DES, AES, RSA, and Diffie-Hellman.
8. MD5, SHA-1, and SHA-256.
9. Digital Signature and Digital Certificate.
10. Authentication and Multi-Factor Authentication.
11. DAC, MAC, RBAC, and ABAC.
12. Firewall, IDS, IPS, and VPN.
13. SSL, TLS, HTTP, and HTTPS.
14. Important Network Ports and Protocols.
15. WEP, WPA, WPA2, and WPA3.
16. ISO/IEC 27001 and NIST Cybersecurity Framework.
17. IT Act, 2000 and Important Sections.
18. CERT-In and NCIIPC.
19. Digital Personal Data Protection Act, 2023.
20. Digital Forensics and Incident Response.

**Preparation Strategy:** Focus especially on definitions, differences between similar concepts, cryptographic algorithms and their key sizes, network ports, attack identification, and important sections of the Indian IT Act. These areas are particularly suitable for objective-type examination questions.

---

**The Dheeraj Academy | BPSC TRE 4.0 Computer Science**

*Learn Concepts. Understand Logic. Crack the Examination.*
