**The Dheeraj Academy | Operating System | BPSC TRE 4.0**

# Chapter 12: File System

## 12.1 Introduction to File System

A **File System** is a method used by an operating system to organize, store, retrieve, manage and protect data on storage devices.

It provides a logical way to access data stored on secondary storage devices such as HDDs and SSDs.

A file system manages files, directories, metadata, storage allocation and free space.

### Main Functions of a File System

1. File creation and deletion.
2. Directory creation and deletion.
3. File reading and writing.
4. File naming and organization.
5. Storage space allocation.
6. Free-space management.
7. File sharing.
8. File protection and security.
9. Maintaining file metadata.
10. Managing access permissions.

### Advantages of File System

- Organizes data systematically.
- Makes data retrieval easier.
- Provides file protection.
- Supports file sharing.
- Manages available storage space.
- Provides a logical view of physical storage.

---

## 12.2 File Concept

A **File** is a named collection of related information stored on secondary storage.

Examples:

- `notes.txt`
- `program.c`
- `image.jpg`
- `document.pdf`
- `data.xlsx`

A file may contain text, images, audio, video, program code or other types of information.

### File Attributes

File attributes are the properties or metadata associated with a file.

| Attribute | Description |
|---|---|
| Name | Human-readable file name |
| Identifier | Unique internal identification |
| Type | Type or format of file |
| Location | Information about storage location |
| Size | Current file size |
| Protection | Access permissions |
| Time and Date | Creation, modification and access timestamps |
| Owner | User who owns the file |

### File Operations

Common file operations provided by an operating system include:

1. **Create:** Creates a new file.
2. **Open:** Opens a file for access.
3. **Read:** Reads data from a file.
4. **Write:** Writes data into a file.
5. **Append:** Adds data at the end of a file.
6. **Seek:** Changes the current file position.
7. **Close:** Closes an opened file.
8. **Delete:** Removes a file.
9. **Rename:** Changes the file name.
10. **Truncate:** Removes file contents while retaining the file.

---

## 12.3 File Types

A file type identifies the kind of information stored in a file.

### Common File Types

| File Type | Extension | Description |
|---|---|---|
| Text File | `.txt` | Stores plain text |
| Source File | `.c`, `.cpp`, `.java` | Stores source code |
| Executable File | `.exe` | Executable program in Windows |
| PDF File | `.pdf` | Portable document |
| Image File | `.jpg`, `.png` | Stores images |
| Audio File | `.mp3`, `.wav` | Stores audio |
| Video File | `.mp4`, `.avi` | Stores video |
| Spreadsheet | `.xlsx` | Stores spreadsheet data |

### File Structure

Files can be organized in different ways:

1. **Byte Sequence:** File is treated as a sequence of bytes.
2. **Record Sequence:** File is treated as a sequence of records.
3. **Tree Structure:** File contains records organized using a tree structure.

**Important:** Many modern operating systems treat files as byte sequences and leave the interpretation of file contents to applications.

---

## 12.4 File Access Methods

A file access method determines how data can be accessed from a file.

The main file access methods are:

1. Sequential Access
2. Direct Access
3. Indexed Access

### 1. Sequential Access

In **Sequential Access**, data is accessed in a sequential order, one record after another.

The next record is accessed after the current record.

Example:

- Reading a text file from beginning to end.
- Playing an audio file sequentially.

#### Operations

- Read next
- Write next
- Rewind
- Skip

#### Advantages

- Simple to implement.
- Suitable for sequential processing.
- Efficient when all records are processed in order.

#### Disadvantages

- Slow when a specific record in the middle must be accessed.
- Random access is difficult.

### 2. Direct Access

**Direct Access** allows a file to be accessed at any location without reading all previous records.

It is also known as Random Access.

Example:

- Accessing a particular record in a database.
- Reading a specific block of a file.

#### Advantages

- Faster access to specific records.
- Supports random access.
- Suitable for databases.

#### Disadvantages

- Requires the ability to calculate or identify the required location.
- More complex than simple sequential access.

### 3. Indexed Access

In **Indexed Access**, an index is maintained to locate records quickly.

The index contains information about the location of records.

#### Working

1. Search for the required record in the index.
2. Find the corresponding location.
3. Access the required record directly.

#### Advantages

- Faster searching.
- Supports efficient record access.
- Useful for large files.

#### Disadvantages

- Requires additional storage for the index.
- Index maintenance creates overhead.

### Comparison of File Access Methods

| Sequential Access | Direct Access | Indexed Access |
|---|---|---|
| Accesses records in order | Accesses records directly | Uses an index to locate records |
| Simple | Supports random access | Efficient searching |
| Suitable for sequential processing | Suitable for databases | Suitable for large files |
| No index required | No separate index necessarily required | Requires index storage |

---

## 12.5 File Allocation Methods

**File Allocation** is the method used by an operating system to allocate disk blocks to files.

The main file allocation methods are:

1. Contiguous Allocation
2. Linked Allocation
3. Indexed Allocation

### 1. Contiguous Allocation

In **Contiguous Allocation**, all blocks of a file are stored in consecutive disk locations.

For example, if a file requires five blocks, they may be allocated as:

```text
File A

[10] [11] [12] [13] [14]
```

The directory stores:

- Starting block address.
- Length of the file.

#### Working

1. The operating system finds a continuous group of free blocks.
2. It allocates these blocks to the file.
3. The starting block and file length are stored in the directory.

#### Advantages

- Simple implementation.
- Fast sequential access.
- Fast direct access.
- Requires fewer disk head movements on HDDs when blocks are physically close.

#### Disadvantages

- Causes external fragmentation.
- File growth is difficult.
- May require compaction or relocation.

### 2. Linked Allocation

In **Linked Allocation**, file blocks can be stored anywhere on the disk.

Each block contains a pointer to the next block.

Example:

```text
File A

[7] → [19] → [4] → [25] → NULL
```

The directory stores the address of the first block and, in some implementations, the last block.

#### Working

1. The first block is allocated.
2. The next free block is allocated wherever available.
3. Each block points to the next block.
4. The last block contains a null pointer or an end marker.

#### Advantages

- No external fragmentation.
- Files can grow easily.
- Blocks can be allocated anywhere.

#### Disadvantages

- Random access is slow.
- Pointer storage creates overhead.
- A corrupted pointer may break access to subsequent blocks.
- Blocks may be scattered across the disk.

### FAT (File Allocation Table)

**FAT** is a file allocation method that keeps the links between file blocks in a separate table.

Instead of storing the next-block pointer inside each data block, the File Allocation Table maintains the block-chain information.

Example:

| Block Number | Next Block |
|---|---|
| 7 | 19 |
| 19 | 4 |
| 4 | 25 |
| 25 | EOF |

The directory stores the starting block of the file.

**Important:** FAT is a well-known implementation of linked allocation.

### 3. Indexed Allocation

In **Indexed Allocation**, each file has an index block containing the addresses of its data blocks.

Example:

```text
       Index Block
       ___________
      |  Block 7  |
      |  Block 19 |
      |  Block 4  |
      |  Block 25 |
      |___________|
           |
           v
       Data Blocks
```

#### Working

1. An index block is allocated to the file.
2. Addresses of the file's data blocks are stored in the index block.
3. The directory stores the address of the index block.
4. The operating system uses the index to access the required data block.

#### Advantages

- Supports direct access.
- No external fragmentation.
- File blocks can be located anywhere on disk.

#### Disadvantages

- Requires additional space for index blocks.
- Small files may waste index-block space.
- Large files may require multiple levels of indexing.

### Comparison of File Allocation Methods

| Feature | Contiguous | Linked | Indexed |
|---|---|---|---|
| Storage | Consecutive blocks | Blocks anywhere | Blocks anywhere |
| Sequential Access | Fast | Efficient | Efficient |
| Direct Access | Fast | Slow | Supported |
| External Fragmentation | Yes | No | No |
| File Growth | Difficult | Easy | Easy |
| Pointer Requirement | No block pointers | Pointer in each block | Addresses in index block |

<badge color="success">Important for BPSC TRE</badge>

- Contiguous Allocation suffers from external fragmentation.
- Linked Allocation does not suffer from external fragmentation.
- Indexed Allocation supports direct access.
- FAT is based on linked allocation.

---

## 12.6 Free-Space Management

**Free-Space Management** is the process of keeping track of unused disk blocks so that they can be allocated to files when required.

The operating system maintains information about available disk blocks.

### Methods of Free-Space Management

1. Bit Vector (Bitmap)
2. Linked List
3. Grouping
4. Counting

### 1. Bit Vector (Bitmap)

In the Bit Vector method, each disk block is represented by one bit.

A bit indicates whether a block is free or allocated.

For example, assume:

- 0 = Free block
- 1 = Allocated block

```text
Block:  0 1 2 3 4 5 6 7
Bit:    1 0 1 0 0 1 1 0
```

Here, blocks 1, 3, 4 and 7 are free.

#### Advantages

- Simple representation.
- Easy to find free blocks.
- Efficient for finding contiguous free blocks using bitmap operations.

#### Disadvantages

- Bitmap requires memory.
- A very large disk may require a large bitmap.

### 2. Linked List

In this method, all free disk blocks are linked together.

Each free block contains a pointer to the next free block.

```text
Free Block List

[5] → [9] → [14] → [20] → NULL
```

#### Advantages

- No need for a large bitmap.
- Simple free-block tracking.

#### Disadvantages

- Difficult to find contiguous free blocks.
- Traversing the list may be slow.

### 3. Grouping

In the Grouping method, the first free block contains the addresses of several other free blocks.

The last entry points to another block containing additional free-block addresses.

#### Advantages

- Several free blocks can be identified together.
- More efficient than following a simple linked list one block at a time.

### 4. Counting

In the Counting method, the operating system stores:

- Starting address of a group of free blocks.
- Number of consecutive free blocks.

Example:

```text
Starting Block = 20
Number of Free Blocks = 10
```

This represents free blocks 20 to 29.

#### Advantages

- Efficient when free blocks are available in consecutive groups.
- Requires less metadata than storing every free block separately.

### Comparison of Free-Space Management Methods

| Method | Working Principle |
|---|---|
| Bit Vector | One bit represents each block |
| Linked List | Free blocks are linked together |
| Grouping | One block stores addresses of multiple free blocks |
| Counting | Stores starting block and count of consecutive free blocks |

---

## 12.7 File Organization

**File Organization** refers to the way records are arranged within a file.

It determines how records are stored and retrieved.

### Common File Organization Methods

#### 1. Heap File Organization

Records are stored in no particular order.

New records are generally inserted wherever space is available, often at the end.

Advantages:
- Simple insertion.
- Suitable for bulk storage.

Disadvantages:
- Searching may require scanning the entire file.

#### 2. Sequential File Organization

Records are stored in a particular sequence, often according to a key field.

Advantages:
- Efficient sequential processing.
- Suitable for batch processing.

Disadvantages:
- Insertion and deletion may be costly when maintaining order.

#### 3. Hashed File Organization

A hash function is used to determine the location of a record.

\[
Address = h(Key)
\]

Advantages:
- Fast access for exact-key searches.
- Useful for record retrieval.

Disadvantages:
- Collisions may occur.
- Not suitable for efficient range queries in a basic hash organization.

#### 4. Indexed File Organization

An index is maintained to locate records quickly.

Advantages:
- Faster searching.
- Supports efficient access.

Disadvantages:
- Requires additional storage.
- Index maintenance creates overhead.

---

## 12.8 Directory Structure

A **Directory** is a special structure maintained by the file system to organize files and store information about them.

It helps users locate and manage files.

### Directory Operations

1. Search for a file.
2. Create a file.
3. Delete a file.
4. List directory contents.
5. Rename a file.
6. Traverse the file system.
7. Create and delete directories.

### Types of Directory Structures

1. Single-Level Directory
2. Two-Level Directory
3. Tree-Structured Directory
4. Acyclic-Graph Directory
5. General Graph Directory

### 1. Single-Level Directory

In a Single-Level Directory, all files are stored in a single directory.

```text
        Root Directory
        /     |      \
     File1  File2   File3
```

#### Advantages

- Simple to implement.
- Easy to understand.

#### Disadvantages

- File-name conflicts may occur.
- Difficult to manage a large number of files.
- No grouping of files.

### 2. Two-Level Directory

In a Two-Level Directory, each user has a separate directory.

```text
          Master File Directory
                   |
          -------------------
          |                 |
       User 1             User 2
          |                 |
       -------           -------
       |     |           |     |
      F1    F2          F3    F4
```

#### Advantages

- Different users can have files with the same name.
- Provides better organization than a single-level directory.
- Supports user separation.

#### Disadvantages

- File sharing between users is difficult.
- Limited directory hierarchy within each user's directory.

### 3. Tree-Structured Directory

In a Tree-Structured Directory, directories can contain files and subdirectories.

It forms a hierarchical structure.

```text
             Root
              |
       ----------------
       |              |
     Home           System
       |
    --------
    |      |
  User1  User2
    |
  -------
  |     |
 File1 File2
```

#### Advantages

- Supports hierarchical organization.
- Easy file management.
- Supports absolute and relative paths.
- Suitable for large file systems.

#### Disadvantages

- Sharing files across branches may be difficult without additional mechanisms.

### 4. Acyclic-Graph Directory

An Acyclic-Graph Directory allows files or directories to be shared through links without creating cycles.

```text
          Root
           |
       ----------
       |        |
      Dir A    Dir B
       |        |
       ----File X
```

Here, File X can be shared by both directories.

#### Advantages

- Supports file sharing.
- Avoids unnecessary duplication.
- No cycles are allowed.

#### Disadvantages

- Requires link management.
- Deletion and reference management become more complex.

### 5. General Graph Directory

A General Graph Directory allows links that may create cycles.

```text
       Directory A
            |
            v
       Directory B
            |
            v
       Directory C
            |
            |
            v
       Directory A
```

#### Advantages

- Supports flexible sharing.
- Allows links between directories.

#### Disadvantages

- Cycles may cause infinite traversal.
- Requires cycle detection or garbage collection.
- More complex to manage.

### Comparison of Directory Structures

| Structure | Main Feature |
|---|---|
| Single-Level | One directory for all files |
| Two-Level | Separate directory for each user |
| Tree-Structured | Hierarchical directory structure |
| Acyclic Graph | Sharing without cycles |
| General Graph | Sharing with possible cycles |

---

## 12.9 File Paths

A **File Path** specifies the location of a file or directory in the file system.

### 1. Absolute Path

An absolute path specifies the complete path from the root directory to the required file.

Example:

```text
/home/user/documents/notes.txt
```

### 2. Relative Path

A relative path specifies the location of a file with respect to the current working directory.

Example:

```text
documents/notes.txt
```

### Absolute Path vs Relative Path

| Absolute Path | Relative Path |
|---|---|
| Starts from root directory | Starts from current working directory |
| Specifies complete location | Specifies location relative to current directory |
| Independent of current working directory | Depends on current working directory |

---

## 12.10 File Sharing

**File Sharing** allows multiple users or processes to access the same file.

Operating systems provide mechanisms to control shared file access.

### Advantages

- Supports collaboration.
- Avoids unnecessary duplication.
- Allows common data access.
- Improves resource utilization.

### File Sharing Issues

1. Simultaneous access.
2. Data consistency.
3. File locking.
4. Access permissions.
5. Concurrent modification.

### File Locking

File locking controls access to a file when multiple processes attempt to use it.

#### 1. Shared Lock

A shared lock allows multiple processes to read a file simultaneously.

#### 2. Exclusive Lock

An exclusive lock allows only one process to access the protected file or region for writing, according to the locking mechanism.

### Shared Lock vs Exclusive Lock

| Shared Lock | Exclusive Lock |
|---|---|
| Allows multiple readers | Allows one exclusive writer |
| Supports concurrent reading | Prevents conflicting access |
| Used for read operations | Used for write operations |

---

## 12.11 File System Implementation

File system implementation refers to the internal structures and methods used by an operating system to manage files and directories.

### Layered File System Structure

A file system can be organized into multiple layers.

```text
        User Programs
              |
              v
       Logical File System
              |
              v
       File Organization
              |
              v
        Basic File System
              |
              v
        I/O Control
              |
              v
       Storage Devices
```

### 1. Logical File System

- Manages metadata.
- Manages directories.
- Handles file permissions.
- Maintains file control information.

### 2. File Organization Module

- Manages file allocation.
- Maps logical file blocks to physical blocks.
- Manages free disk space.

### 3. Basic File System

- Issues general block read and write requests.
- Transfers blocks between memory and storage.

### 4. I/O Control

- Contains device drivers and interrupt handlers.
- Communicates with storage controllers.

### File Control Block (FCB)

A **File Control Block (FCB)** is a data structure containing information about a file.

It may contain:

- File identifier.
- File size.
- File permissions.
- File ownership.
- Timestamps.
- Disk block locations.

In Unix-like systems, a similar role is performed by the **inode**.

### Inode

An **Inode** is a data structure used by Unix-like file systems to store metadata about a file.

It commonly stores:

- File type.
- File permissions.
- Owner and group information.
- File size.
- Timestamps.
- Pointers or references to data blocks.

**Important:** In traditional Unix file systems, the filename is stored in a directory entry, not inside the inode itself.

---

## 12.12 Virtual File System (VFS)

A **Virtual File System (VFS)** is an abstraction layer that provides a common interface for different file system types.

It allows applications to access files without needing to know the internal implementation of the underlying file system.

### Advantages

- Supports multiple file system types.
- Provides a common interface.
- Simplifies file access.
- Separates applications from file system implementation details.

Example:

An operating system may support multiple file systems such as FAT32, NTFS, ext4 and others through a common file system interface.

---

## 12.13 File System Mounting

**Mounting** is the process of making a file system accessible at a specific location in the directory hierarchy.

The location where the file system is attached is called the **Mount Point**.

Example in Linux:

```bash
mount /dev/sdb1 /mnt/data
```

Here:

- `/dev/sdb1` = Storage device or partition.
- `/mnt/data` = Mount point.

### Unmounting

Unmounting is the process of detaching a mounted file system from the directory hierarchy.

Example:

```bash
umount /mnt/data
```

**Important:** A file system generally must be mounted before its files can be accessed through the normal directory hierarchy.

---

## 12.14 File System Protection and Security

File system protection ensures that files are accessed only by authorized users or processes.

### Main Objectives

1. Prevent unauthorized access.
2. Protect data from modification.
3. Maintain confidentiality.
4. Maintain integrity.
5. Support controlled file sharing.

### File Access Rights

Common access rights include:

- Read (R)
- Write (W)
- Execute (X)
- Delete
- Append
- List

### Access Control

Access control determines which users or processes can access a file and what operations they can perform.

### Access Control List (ACL)

An **Access Control List** specifies which users or groups have permission to access a particular file or directory.

Example:

| User | Permission |
|---|---|
| User A | Read, Write |
| User B | Read |
| User C | No Access |

### UNIX File Permissions

Unix-like systems commonly use three permission categories:

1. Owner
2. Group
3. Others

The three basic permissions are:

| Permission | Symbol | Numeric Value |
|---|---|---:|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |

### Example

```bash
chmod 754 file.txt
```

Meaning:

- Owner = 7 = Read + Write + Execute
- Group = 5 = Read + Execute
- Others = 4 = Read only

Calculation:

\[
7=4+2+1
\]

\[
5=4+1
\]

\[
4=4
\]

### File Encryption

File encryption converts readable data into an unreadable form using cryptographic techniques.

Only authorized users with the required decryption key can recover the original data.

### Backup and Recovery

- Backup creates copies of important data.
- Recovery restores data after failure or accidental deletion.
- Journaling can help recover file system consistency after unexpected shutdowns.

---

## 12.15 Journaling File System

A **Journaling File System** maintains a log (journal) of intended file system changes before applying them to the main file system structures.

It helps maintain file system consistency after a crash or power failure.

### Working

1. A file system operation is prepared.
2. The operation is recorded in the journal.
3. The changes are applied to the main file system.
4. The journal transaction is marked as complete.

### Advantages

- Helps recover from unexpected shutdowns.
- Reduces the risk of file system metadata corruption.
- Improves consistency.

**Important:** Journaling does not replace backups and does not guarantee protection against every type of data loss.

---

## 12.16 Important Differences

### File vs Directory

| File | Directory |
|---|---|
| Stores data | Organizes files and subdirectories |
| Has file contents | Contains directory entries |
| Can contain text, images, programs, etc. | Helps locate files |

### FCB vs Inode

| FCB | Inode |
|---|---|
| General file metadata structure | Unix-like file system metadata structure |
| Used in different file system designs | Used in Unix-like file systems |
| Stores file information | Stores metadata and data-block references |

### Sequential vs Direct Access

| Sequential Access | Direct Access |
|---|---|
| Accesses records in sequence | Accesses a specific location directly |
| Suitable for sequential processing | Suitable for random retrieval |
| Earlier records may need to be processed first | Does not require reading all previous records |

### Contiguous vs Linked vs Indexed Allocation

| Feature | Contiguous | Linked | Indexed |
|---|---|---|---|
| Blocks | Consecutive | Scattered | Scattered |
| Direct Access | Fast | Slow | Supported |
| External Fragmentation | Yes | No | No |
| File Growth | Difficult | Easy | Easy |

---

## 12.17 Important Formulas and Commands

### 1. Number of Blocks Required

\[
Number\ of\ Blocks =
\left\lceil
\frac{File\ Size}{Block\ Size}
\right\rceil
\]

### Example

File Size = 10 KB

Block Size = 4 KB

\[
Number\ of\ Blocks =
\left\lceil\frac{10}{4}\right\rceil
\]

\[
=\lceil2.5\rceil
\]

\[
\boxed{3\ Blocks}
\]

### 2. Internal Fragmentation in Last Block

For a file stored using fixed-size blocks:

\[
Internal\ Fragmentation =
(Number\ of\ Blocks\times Block\ Size)-File\ Size
\]

Using the previous example:

\[
=(3\times4)-10
\]

\[
\boxed{2\ KB}
\]

### 3. UNIX Permission Values

\[
Read=4,\quad Write=2,\quad Execute=1
\]

### Common Linux Commands

| Command | Purpose |
|---|---|
| `touch` | Creates an empty file |
| `cat` | Displays file contents |
| `cp` | Copies files |
| `mv` | Moves or renames files |
| `rm` | Deletes files |
| `mkdir` | Creates a directory |
| `rmdir` | Removes an empty directory |
| `ls` | Lists directory contents |
| `chmod` | Changes permissions |
| `chown` | Changes file ownership |
| `pwd` | Displays current working directory |
| `mount` | Mounts a file system |
| `umount` | Unmounts a file system |

---

## 12.18 Important Facts for BPSC TRE 4.0

1. A file is a named collection of related information.
2. A file system organizes and manages files on storage devices.
3. File attributes include name, identifier, type, location, size and protection.
4. Sequential Access processes records in order.
5. Direct Access allows access to a specific location.
6. Indexed Access uses an index to locate records.
7. Contiguous Allocation stores file blocks in consecutive locations.
8. Contiguous Allocation suffers from external fragmentation.
9. Linked Allocation stores blocks at different locations using pointers.
10. Linked Allocation does not suffer from external fragmentation.
11. Linked Allocation supports easy file growth.
12. FAT stands for File Allocation Table.
13. FAT maintains links between file blocks in a separate table.
14. Indexed Allocation uses an index block.
15. Indexed Allocation supports direct access.
16. Bit Vector is also called Bitmap.
17. Bitmap uses one bit to represent each disk block.
18. Linked List maintains free blocks through pointers.
19. Grouping stores addresses of multiple free blocks together.
20. Counting stores the starting block and number of consecutive free blocks.
21. Heap File Organization stores records without a specific order.
22. Sequential File Organization stores records in a particular order.
23. Hashed File Organization uses a hash function.
24. Indexed File Organization uses an index to locate records.
25. A directory organizes files and stores information about them.
26. Single-Level Directory has one directory for all files.
27. Two-Level Directory provides a separate directory for each user.
28. Tree-Structured Directory supports hierarchical organization.
29. Acyclic-Graph Directory supports sharing without cycles.
30. General Graph Directory may contain cycles.
31. An absolute path starts from the root directory.
32. A relative path is based on the current working directory.
33. Shared locks allow multiple readers.
34. Exclusive locks provide exclusive access for writing.
35. FCB stands for File Control Block.
36. Inode is used in Unix-like file systems.
37. In traditional Unix file systems, filenames are stored in directory entries, not in inodes.
38. VFS stands for Virtual File System.
39. VFS provides a common interface for different file systems.
40. Mounting makes a file system accessible in the directory hierarchy.
41. The location where a file system is attached is called a mount point.
42. ACL stands for Access Control List.
43. UNIX permissions include Read, Write and Execute.
44. Read permission has numeric value 4.
45. Write permission has numeric value 2.
46. Execute permission has numeric value 1.
47. `chmod` changes file permissions.
48. `chown` changes file ownership.
49. Journaling File Systems maintain a log of file system changes.
50. Journaling helps improve file system consistency after a crash.

---

## 12.19 Quick Revision

| Topic | Key Point |
|---|---|
| File System | Organizes and manages files |
| File | Named collection of related information |
| File Attribute | Metadata about a file |
| Sequential Access | Accesses data in order |
| Direct Access | Accesses a specific location |
| Indexed Access | Uses an index |
| Contiguous Allocation | Consecutive disk blocks |
| Linked Allocation | Blocks connected through pointers |
| Indexed Allocation | Uses an index block |
| FAT | File Allocation Table |
| Bitmap | One bit per disk block |
| Grouping | Stores multiple free-block addresses |
| Counting | Stores starting block and count |
| Single-Level Directory | One directory |
| Two-Level Directory | Separate directory for each user |
| Tree Directory | Hierarchical structure |
| Acyclic Graph | Sharing without cycles |
| General Graph | May contain cycles |
| Absolute Path | Starts from root |
| Relative Path | Starts from current directory |
| FCB | File Control Block |
| Inode | Unix-like file metadata structure |
| VFS | Common interface for file systems |
| Mounting | Attaching file system to directory hierarchy |
| ACL | Access Control List |
| Journaling | Logs file system changes |

### Most Important Exam Points

- **Contiguous Allocation:** Suffers from external fragmentation.
- **Linked Allocation:** Uses pointers to connect blocks.
- **Indexed Allocation:** Uses an index block and supports direct access.
- **Bitmap:** One bit represents one disk block.
- **Counting:** Stores the starting block and count of free blocks.
- **Two-Level Directory:** Separate directory for each user.
- **Tree Directory:** Supports hierarchical organization.
- **Acyclic-Graph Directory:** Supports sharing without cycles.
- **Inode:** Stores file metadata in Unix-like systems.
- **VFS:** Provides a common interface for different file systems.
- **ACL:** Controls access permissions.
- **Journaling:** Helps maintain file system consistency.

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Success.**

**Keep Learning, Keep Growing!**
