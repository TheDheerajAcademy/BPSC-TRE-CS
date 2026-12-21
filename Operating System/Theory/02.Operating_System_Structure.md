
# **The Dheeraj Academy | Operating System | BPSC TRE 4.0**

# Chapter 2: Operating System Structure

## 1. Introduction to Operating System Structure

An Operating System (OS) is a large and complex software system. It manages hardware resources and provides services to application programs.

The internal organization of an operating system is known as its **Operating System Structure**.

The structure defines how different components of an operating system are organized and communicate with each other.

### Major Types of Operating System Structures

1. Monolithic Structure
2. Layered Structure
3. Microkernel Structure

Other modern approaches include modular kernels and hybrid kernels.

---

## 2. Layered Structure

A Layered Operating System is organized into multiple layers. Each layer performs a specific function and uses the services provided by the layer below it.

The lowest layer is generally the hardware, while the highest layer provides services to users and applications.

### 2.1 Basic Architecture

```text
+----------------------------------+
| Layer 5: User Applications       |
+----------------------------------+
| Layer 4: User Interface          |
+----------------------------------+
| Layer 3: File System             |
+----------------------------------+
| Layer 2: Memory and CPU          |
|          Management              |
+----------------------------------+
| Layer 1: Device Drivers          |
+----------------------------------+
| Layer 0: Hardware                |
+----------------------------------+
```

*Note: This is a conceptual example. The actual number and responsibilities of layers vary between operating systems.*

### 2.2 Working of Layered OS

- The OS is divided into different layers.
- Each layer has a specific responsibility.
- A layer uses services from the layer directly below it.
- It provides services to the layer above it.
- The hardware is located at the bottom.

**Example:**

When a user saves a file:

1. The application requests the file operation.
2. The file system processes the request.
3. The operating system manages the required storage operations.
4. Device drivers communicate with the storage hardware.

### 2.3 Advantages

1. **Modularity:** The OS is divided into smaller components.
2. **Easy debugging:** Errors can be identified within a particular layer.
3. **Easy maintenance:** Individual layers can be modified.
4. **Better organization:** Each layer has a specific responsibility.
5. **Simplified design:** Complex OS functionality is divided into manageable parts.

### 2.4 Disadvantages

1. Designing appropriate layers can be difficult.
2. Communication between layers may introduce overhead.
3. Strict layering can reduce performance.
4. Some operations may require passing through multiple layers.
5. It can be difficult to define the exact responsibility of every layer.

### 2.5 Important Points

- Each layer has a specific function.
- A layer generally interacts with adjacent layers.
- Hardware is at the lowest level.
- User applications are at the highest level.
- Layering improves modularity and maintainability.

---

## 3. Monolithic Operating System

A Monolithic Operating System is an OS architecture in which most operating system services execute within a single large kernel running in kernel mode.

These services generally include:

- Process management
- Memory management
- File system management
- Device drivers
- I/O management
- System call handling
- Networking

### 3.1 Architecture

```text
+--------------------------------------+
|          User Applications           |
+--------------------------------------+
|          System Call Interface        |
+--------------------------------------+
|                                      |
|          MONOLITHIC KERNEL           |
|                                      |
|  +--------------+  +--------------+  |
|  | Process      |  | Memory       |  |
|  | Management   |  | Management   |  |
|  +--------------+  +--------------+  |
|  | File System  |  | Device       |  |
|  |              |  | Drivers      |  |
|  +--------------+  +--------------+  |
|  | Networking   |  | I/O          |  |
|  |              |  | Management   |  |
|  +--------------+  +--------------+  |
|                                      |
+--------------------------------------+
|               Hardware               |
+--------------------------------------+
```

### 3.2 Working

- Most OS services are located inside the kernel.
- These services execute in kernel mode.
- Kernel components can communicate directly with one another.
- Applications access kernel services through system calls.

### 3.3 Advantages

1. High performance because kernel components communicate directly.
2. Less communication overhead between components.
3. Efficient execution of system services.
4. Direct access to kernel-level resources.

### 3.4 Disadvantages

1. Large kernel size increases complexity.
2. A bug in one kernel component can affect the entire system.
3. Debugging and maintenance can be difficult.
4. A failure in a kernel component may crash the entire system.
5. Extending the kernel can be complicated.

### 3.5 Examples

- Traditional UNIX
- Linux

**Important:** Linux is generally classified as a monolithic kernel with modular support. Its kernel modules can be loaded and unloaded dynamically.

---

## 4. Microkernel Operating System

A Microkernel Operating System uses a small kernel that provides only the most essential operating system services.

Other services, such as file systems, device drivers and networking, generally execute as separate user-space processes or servers.

### 4.1 Basic Architecture

```text
+--------------------------------------+
|          User Applications           |
+--------------------------------------+
|                                      |
|        User Space Services           |
|                                      |
|  +------------+  +----------------+  |
|  | File       |  | Device         |  |
|  | Server     |  | Drivers        |  |
|  +------------+  +----------------+  |
|  | Network    |  | Other OS       |  |
|  | Server     |  | Services       |  |
|  +------------+  +----------------+  |
|                                      |
+--------------------------------------+
|             MICROKERNEL              |
|                                      |
|  - Basic Scheduling                  |
|  - Basic Memory Management           |
|  - Inter-Process Communication       |
|  - Interrupt Handling                |
+--------------------------------------+
|               Hardware               |
+--------------------------------------+
```

### 4.2 Main Functions of Microkernel

A microkernel generally provides:

1. Basic process and thread management.
2. Low-level memory management.
3. Inter-Process Communication (IPC).
4. Interrupt handling.
5. Basic CPU scheduling.

The exact responsibilities depend on the microkernel design.

### 4.3 Working

- The microkernel executes in kernel mode.
- Most operating system services execute in user mode.
- Different services communicate through Inter-Process Communication (IPC).
- Applications request services through the appropriate system interfaces.

**Example:**

When an application requests a file:

1. The application sends a request to the file server.
2. The file server communicates with the required device service.
3. The device driver interacts with the hardware.
4. The result is returned to the application.

### 4.4 Advantages

1. **Small kernel:** Only essential functions are included.
2. **Reliability:** Failure of a user-space service may not crash the entire kernel.
3. **Security:** A smaller kernel reduces the trusted computing base.
4. **Modularity:** Services can be developed and maintained independently.
5. **Portability:** A small hardware-dependent kernel can simplify porting.

### 4.5 Disadvantages

1. IPC communication can introduce overhead.
2. Performance may be lower than a monolithic kernel for some workloads.
3. Communication between multiple services can be complex.
4. Designing and managing service interactions can be difficult.

### 4.6 Examples

- MINIX 3
- QNX
- Mach (microkernel architecture)

---

## 5. Difference Between Monolithic and Microkernel

| Basis | Monolithic Kernel | Microkernel |
|---|---|---|
| Kernel size | Generally large | Generally small |
| Architecture | Most OS services inside kernel | Only essential services inside kernel |
| Execution | Most services execute in kernel mode | Many services execute in user mode |
| Communication | Direct function calls between kernel components | IPC/message passing between services |
| Performance | Generally faster due to lower communication overhead | IPC may introduce overhead |
| Reliability | Kernel component failure can affect the whole system | User-space service failure can often be isolated |
| Security | Larger kernel attack surface | Smaller kernel attack surface |
| Maintenance | More complex | More modular |
| Examples | Linux, traditional UNIX | MINIX 3, QNX |

### Important Exam Point

- Monolithic kernel: Most OS services are part of the kernel.
- Microkernel: Only essential services are part of the kernel.
- IPC is an important mechanism in microkernel architecture.

---

## 6. Difference Between Layered, Monolithic and Microkernel

| Basis | Layered | Monolithic | Microkernel |
|---|---|---|---|
| Organization | Multiple layers | Large kernel | Small kernel with user-space services |
| Main concept | Layer-based organization | Services inside kernel | Minimal kernel |
| Modularity | High | Comparatively low | High |
| Communication | Between layers | Direct kernel communication | IPC |
| Performance | Layer crossing may add overhead | Generally high | IPC may add overhead |
| Maintenance | Easier | More difficult | Easier for independent services |

---

## 7. Operating System Interface

An Interface provides a way for users or programs to communicate with the operating system.

There are different types of interfaces in an operating system.

### 7.1 User Interface

A User Interface (UI) allows users to interact with the operating system.

Major types:

**A. Command Line Interface (CLI)**

CLI allows users to interact with the OS by entering text-based commands.

Examples:

- Linux Terminal
- Windows Command Prompt
- PowerShell
- UNIX Shell

Example:

```bash
mkdir test
```

This command creates a directory named `test`.

**Advantages:**

- Fast for experienced users.
- Supports scripting and automation.
- Requires fewer system resources than a graphical interface.

**Disadvantages:**

- Users must remember commands.
- Not always beginner-friendly.

**B. Graphical User Interface (GUI)**

GUI allows users to interact through graphical elements such as:

- Windows
- Icons
- Menus
- Buttons
- Pointers

Examples:

- Microsoft Windows
- macOS
- Ubuntu Desktop

**Advantages:**

- User-friendly.
- Easy to learn.
- Supports visual interaction.

**Disadvantages:**

- Generally consumes more system resources.
- Some advanced operations may be slower than CLI commands.

### 7.2 Application Programming Interface (API)

An API provides a set of functions and rules through which application programs access operating system services or other software functionality.

Examples:

- POSIX API
- Windows API
- Java API

A program may use an API function that internally invokes one or more system calls.

### 7.3 System Call Interface

The System Call Interface provides a controlled mechanism through which user programs request services from the operating system kernel.

Examples:

- `read()`
- `write()`
- `open()`
- `close()`
- `fork()`

---

## 8. System Calls

### 8.1 Definition

A System Call is a programmatic mechanism through which a user-level process requests a service from the operating system kernel.

System calls provide an interface between user programs and the kernel.

**Examples:**

- Creating a process.
- Reading a file.
- Writing data into a file.
- Allocating memory.
- Communicating with another process.

### 8.2 Why Are System Calls Required?

User programs generally execute in user mode and cannot directly perform privileged operations.

System calls allow programs to request privileged services from the OS in a controlled manner.

### 8.3 Working of System Calls

```text
+-----------------------------+
|      User Application       |
+-----------------------------+
              |
              v
+-----------------------------+
|    Library / API Function   |
+-----------------------------+
              |
              v
+-----------------------------+
|    System Call Interface    |
+-----------------------------+
              |
              v
+-----------------------------+
|     Switch to Kernel Mode   |
+-----------------------------+
              |
              v
+-----------------------------+
|       Kernel Service        |
+-----------------------------+
              |
              v
+-----------------------------+
|     Return to User Mode     |
+-----------------------------+
              |
              v
+-----------------------------+
|      User Application       |
+-----------------------------+
```

### 8.4 Steps Involved in a System Call

1. A user program requests an OS service.
2. The program invokes a library or API function.
3. The system call number and arguments are prepared.
4. A trap or equivalent controlled entry mechanism transfers control to the kernel.
5. The CPU enters kernel mode.
6. The kernel identifies and executes the requested service.
7. The result or error status is returned.
8. Execution resumes in user mode.

**Important:** The exact mechanism depends on the processor architecture and operating system.

---

## 9. Categories of System Calls

System calls are commonly divided into six major categories.

### 9.1 Process Control

These system calls are used to create, execute and terminate processes.

Operations:

- Create a process.
- Terminate a process.
- Load and execute a program.
- Wait for a process.
- Send signals.
- Allocate or release process-related resources.

Examples in UNIX/Linux:

| System Call | Purpose |
|---|---|
| `fork()` | Creates a child process |
| `exec()` family | Replaces the current process image with a new program |
| `wait()` | Waits for a child process |
| `exit()` | Terminates a process |
| `getpid()` | Returns the process ID |

**Important:** `fork()` creates a new process by duplicating the calling process. The `exec()` family replaces the current process image; it does not create a new process by itself.

### 9.2 File Management

These system calls perform file-related operations.

Operations:

- Create a file.
- Delete a file.
- Open a file.
- Close a file.
- Read data.
- Write data.
- Reposition the file pointer.
- Get or set file attributes.

Examples:

| System Call | Purpose |
|---|---|
| `open()` | Opens a file |
| `read()` | Reads data from a file descriptor |
| `write()` | Writes data to a file descriptor |
| `close()` | Closes a file descriptor |
| `unlink()` | Removes a file name |

### 9.3 Device Management

These system calls are used to access and control hardware devices.

Operations:

- Request a device.
- Release a device.
- Read from a device.
- Write to a device.
- Get or set device attributes.

Example:

- `ioctl()` – performs device-specific control operations in UNIX/Linux.

### 9.4 Information Maintenance

These system calls obtain or modify system and process information.

Operations:

- Get system date and time.
- Get process information.
- Get system information.
- Get or set file attributes.
- Obtain resource usage.

Examples:

- `getpid()`
- `uname()`
- `gettimeofday()` (legacy interface; newer time APIs are also available)

### 9.5 Communication

These system calls allow processes to exchange information.

Operations:

- Create communication connections.
- Send messages.
- Receive messages.
- Establish shared memory.
- Create pipes and sockets.

Examples:

| System Call | Purpose |
|---|---|
| `pipe()` | Creates a pipe for inter-process communication |
| `socket()` | Creates a communication endpoint |
| `send()` | Sends data through a socket |
| `recv()` | Receives data through a socket |
| `shmget()` | Creates or obtains a System V shared memory segment |

### 9.6 Protection

These system calls control access to system resources.

Operations:

- Set permissions.
- Change ownership.
- Check access rights.
- Control user and group identity.

Examples:

| System Call | Purpose |
|---|---|
| `chmod()` | Changes file permissions |
| `chown()` | Changes file ownership |
| `access()` | Checks access permissions |
| `setuid()` | Sets the user ID of a process, subject to permission rules |

---

## 10. Classification of System Calls – Quick Table

| Category | Main Purpose | Examples |
|---|---|---|
| Process Control | Process creation and termination | `fork()`, `exec()`, `wait()`, `exit()` |
| File Management | File operations | `open()`, `read()`, `write()`, `close()` |
| Device Management | Device control | `ioctl()` |
| Information Maintenance | System and process information | `getpid()`, `uname()` |
| Communication | Inter-process communication | `pipe()`, `socket()`, `send()`, `recv()` |
| Protection | Access control | `chmod()`, `chown()`, `setuid()` |

---

## 11. Difference Between API and System Call

| Basis | API | System Call |
|---|---|---|
| Full Form | Application Programming Interface | System Call |
| Meaning | Interface used by application programs | Mechanism to request kernel services |
| Level | Generally used at application/library level | Kernel service interface |
| Execution | May execute entirely in user mode | Enters the kernel when a kernel service is requested |
| Purpose | Provides convenient programming functions | Provides access to OS kernel services |
| Examples | POSIX API, Windows API | `read()`, `write()`, `fork()` |

**Important:** Not every API function results in a system call. Some API functions are implemented entirely in user space.

---

## 12. Difference Between Function Call and System Call

| Basis | Ordinary Function Call | System Call |
|---|---|---|
| Purpose | Calls a function in a program or library | Requests a kernel service |
| Mode | Usually remains in user mode | Transfers execution to kernel mode |
| Privilege | Does not automatically require kernel privileges | Allows controlled access to privileged services |
| Overhead | Generally lower | Generally higher |
| Control transfer | Within the current execution environment | Crosses the user-kernel boundary |
| Example | `printf()` as a library function | `write()` |

**Note:** A library function such as `printf()` may internally invoke a system call such as `write()` to display output.

---

## 13. User Mode and Kernel Mode

Modern operating systems use processor privilege levels to protect the system.

### 13.1 User Mode

User mode is a restricted execution mode in which application programs generally run.

Characteristics:

- Restricted access to hardware.
- Cannot execute privileged instructions.
- Cannot directly access protected kernel memory.
- Must request OS services through controlled interfaces.

### 13.2 Kernel Mode

Kernel mode is a privileged execution mode in which the operating system kernel runs.

Characteristics:

- Access to privileged CPU instructions.
- Access to kernel memory.
- Can manage hardware resources.
- Can execute privileged operations.

### 13.3 Comparison

| Basis | User Mode | Kernel Mode |
|---|---|---|
| Privilege | Restricted | Privileged |
| Access to hardware | Limited/indirect | Direct control through kernel mechanisms |
| Memory access | Restricted | Access to kernel memory |
| Applications | Generally execute here | Kernel code executes here |
| Privileged instructions | Not permitted | Permitted |
| Failure impact | Usually limited to the process | Can affect the entire system |

---

## 14. Mode Switching

Mode Switching is the transition of the CPU between user mode and kernel mode.

Example:

When an application invokes a system call:

1. The application executes in user mode.
2. It requests an OS service.
3. The CPU transfers control to the kernel.
4. The CPU enters kernel mode.
5. The kernel performs the requested operation.
6. Control returns to the application in user mode.

### Important Point

A system call generally causes a mode switch, but it does not necessarily cause a process context switch.

---

## 15. Context Switching vs Mode Switching

### Context Switching

Context Switching is the process of saving the execution state of one process or thread and restoring the state of another.

It allows the CPU to switch between processes or threads.

### Comparison

| Basis | Context Switching | Mode Switching |
|---|---|---|
| Meaning | Switches CPU execution from one process/thread to another | Switches CPU privilege mode |
| State | Saves and restores execution context | Changes privilege level |
| Process change | Usually involves a process/thread change | Does not necessarily change process |
| Overhead | Generally higher | Generally lower |
| Example | Switching from Process P1 to P2 | User mode to kernel mode during a system call |

**Exam Point:** A mode switch does not always mean a context switch.

---

## 16. Trap, Interrupt and Exception

These terms are important for understanding how control transfers to the operating system.

### 16.1 Trap

A Trap is a synchronous, software-generated transfer of control to a handler.

It may occur due to:

- A system call.
- A breakpoint instruction.
- Certain processor-detected conditions.

### 16.2 Interrupt

An Interrupt is an event that causes the CPU to suspend its current execution and transfer control to an interrupt handler.

Hardware interrupts are generally asynchronous.

Example:

- Keyboard input.
- Timer interrupt.
- Network interface notification.

### 16.3 Exception

An Exception is a synchronous event generated during instruction execution due to a condition detected by the processor.

Examples:

- Divide-by-zero.
- Invalid opcode.
- Page fault.

### Comparison

| Basis | Trap | Interrupt | Exception |
|---|---|---|---|
| Nature | Synchronous software-generated transfer | Usually asynchronous for hardware interrupts | Synchronous processor-detected event |
| Cause | System call or breakpoint | External hardware event | Error or special condition during execution |
| Example | System call trap | Timer interrupt | Divide-by-zero |

**Important:** Terminology can vary across processor architectures. A system call is commonly implemented using a special trap or system-call instruction.

---

## 17. Inter-Process Communication (IPC)

Inter-Process Communication is a mechanism that allows processes to exchange data and coordinate their activities.

IPC is particularly important in microkernel architecture because many OS services run as separate processes.

### Major IPC Methods

1. Shared Memory
2. Message Passing
3. Pipes
4. Message Queues
5. Sockets
6. Signals

### 17.1 Shared Memory

In shared memory, multiple processes access a common memory region.

Advantages:

- Fast communication after setup.
- Suitable for transferring large amounts of data.

Disadvantages:

- Requires synchronization.
- Improper access can cause race conditions.

### 17.2 Message Passing

In message passing, processes communicate by sending and receiving messages.

Advantages:

- Provides a structured communication mechanism.
- Useful for distributed and microkernel systems.

Disadvantages:

- Message copying and communication can introduce overhead.

### Shared Memory vs Message Passing

| Basis | Shared Memory | Message Passing |
|---|---|---|
| Communication | Common memory area | Send and receive messages |
| Speed | Generally faster for large data transfers | May involve copying and IPC overhead |
| Synchronization | Must be managed carefully | Often integrated into communication mechanisms |
| Use | Multiprocessor applications | Microkernels and distributed systems |

---

## 18. Important System Call Examples in Linux/UNIX

| System Call | Purpose |
|---|---|
| `fork()` | Creates a child process |
| `exec()` | Replaces process image with a new program |
| `wait()` | Waits for a child process |
| `exit()` | Terminates a process |
| `getpid()` | Returns process ID |
| `open()` | Opens a file |
| `read()` | Reads data |
| `write()` | Writes data |
| `close()` | Closes a file descriptor |
| `pipe()` | Creates a pipe |
| `socket()` | Creates a socket |
| `chmod()` | Changes file permissions |
| `ioctl()` | Performs device-specific control operations |

---

## 19. Important Differences for BPSC TRE

### 19.1 Monolithic vs Layered Architecture

- Monolithic architecture organizes most services within one large kernel.
- Layered architecture organizes OS functionality into layers.
- Layered design emphasizes separation of responsibilities.
- Monolithic design emphasizes direct communication between kernel components.

### 19.2 Microkernel vs Layered Architecture

- Microkernel focuses on minimizing kernel functionality.
- Layered architecture focuses on organizing functionality into levels.
- A system can use both microkernel and layered design principles.

### 19.3 API vs Library Function

- An API is a defined interface for software interaction.
- A library function is an implementation that provides functionality.
- A library function may invoke a system call, but not every library function does.

---

## 20. Important Exam Facts

1. Operating system structure defines the internal organization of an OS.
2. Layered OS divides the operating system into multiple layers.
3. Hardware is generally at the lowest layer.
4. User applications are generally at the highest layer.
5. Layered architecture improves modularity.
6. Monolithic kernels contain most OS services within the kernel.
7. Monolithic kernel components generally execute in kernel mode.
8. Linux is a monolithic kernel with modular support.
9. Microkernel contains only essential OS functions.
10. Microkernel services commonly execute in user space.
11. IPC is important in microkernel architecture.
12. MINIX 3 and QNX are examples of microkernel-based systems.
13. System calls provide an interface between user programs and the kernel.
14. `fork()` creates a child process in UNIX/Linux.
15. The `exec()` family replaces the current process image.
16. `wait()` is used to wait for a child process.
17. `open()` is used to open a file.
18. `read()` reads data from a file descriptor.
19. `write()` writes data to a file descriptor.
20. `close()` closes a file descriptor.
21. `pipe()` supports inter-process communication.
22. `socket()` creates a communication endpoint.
23. `chmod()` changes file permissions.
24. `ioctl()` performs device-specific control operations.
25. Process control is a major category of system calls.
26. File management is a major category of system calls.
27. Device management is a major category of system calls.
28. Information maintenance is a major category of system calls.
29. Communication is a major category of system calls.
30. Protection is a major category of system calls.
31. CLI stands for Command Line Interface.
32. GUI stands for Graphical User Interface.
33. API stands for Application Programming Interface.
34. User applications generally execute in user mode.
35. Kernel code executes in kernel mode.
36. System calls generally involve a user-to-kernel mode switch.
37. A mode switch does not necessarily involve a context switch.
38. Context switching involves saving and restoring process or thread state.
39. Shared memory and message passing are IPC mechanisms.
40. A system call is not the same as an ordinary function call.

---

## 21. Quick Revision

| Topic | Key Point |
|---|---|
| Layered OS | OS divided into multiple layers |
| Monolithic OS | Most services inside kernel |
| Microkernel | Minimal kernel with services in user space |
| IPC | Communication between processes |
| CLI | Command-based interface |
| GUI | Graphical interface |
| API | Application Programming Interface |
| System Call | Request for kernel service |
| User Mode | Restricted execution mode |
| Kernel Mode | Privileged execution mode |
| Mode Switching | Change in CPU privilege mode |
| Context Switching | Change of executing process/thread |
| Trap | Synchronous software-generated transfer |
| Interrupt | Event that transfers CPU control |
| Exception | Synchronous processor-detected event |

---

**The Dheeraj Academy | Learn Concepts. Practice Questions. Achieve Excellence.**
