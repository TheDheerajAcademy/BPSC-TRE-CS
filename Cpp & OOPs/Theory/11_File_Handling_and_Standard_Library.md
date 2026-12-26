**The Dheeraj Academy | C++ & OOPs | BPSC TRE 4.0**

# Chapter 11: File Handling and Standard Library

## 1. Introduction to File Handling

File handling in C++ is used to store data permanently in files and retrieve it whenever required.

Normally, data stored in variables is lost when a program terminates. File handling allows data to be saved on secondary storage devices.

Examples:

- Creating a file.
- Reading data from a file.
- Writing data into a file.
- Appending data to a file.
- Updating existing file contents.
- Deleting a file.

### Advantages of File Handling

1. Provides permanent data storage.
2. Allows large amounts of data to be stored.
3. Supports reading and writing operations.
4. Makes data sharing easier.
5. Allows data to be reused in future program executions.

### Types of Files

C++ mainly supports two common types of files:

1. Text Files.
2. Binary Files.

---

## 2. File Stream Classes in C++

C++ provides file stream classes through the `<fstream>` header file.

The three important file stream classes are:

| Class | Purpose |
|---|---|
| `ifstream` | Used for reading data from files. |
| `ofstream` | Used for writing data into files. |
| `fstream` | Used for both reading and writing files. |

### File Stream Class Hierarchy

```text
             ios_base
                |
               ios
                |
       -------------------
       |                 |
     istream           ostream
       |                 |
   ifstream           ofstream
       \                 /
        \               /
             fstream
```

This is a simplified view of the inheritance relationships.

### Important Points

- `ifstream` stands for input file stream.
- `ofstream` stands for output file stream.
- `fstream` supports both input and output operations.
- These classes are available through `<fstream>`.

---

## 3. Opening and Closing Files

A file must be opened before performing file operations.

C++ provides two common ways to open a file:

1. Using a constructor.
2. Using the `open()` member function.

### 3.1 Opening a File Using Constructor

Example:

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ofstream fout("student.txt");

    fout << "Welcome to C++";

    fout.close();

    return 0;
}
```

Explanation:

- `ofstream` creates an output file stream.
- `"student.txt"` is the file name.
- `fout` is the file stream object.
- `close()` closes the file.

### 3.2 Opening a File Using open() Function

Example:

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ofstream fout;

    fout.open("student.txt");

    fout << "The Dheeraj Academy";

    fout.close();

    return 0;
}
```

Here, the `open()` function is used to open the file.

### Closing a File

The `close()` function is used to close an opened file.

Syntax:

```cpp
file_object.close();
```

Example:

```cpp
fout.close();
```

### Important Points

1. A file should be opened before reading or writing.
2. The `open()` function opens a file.
3. The `close()` function closes a file.
4. C++ file stream objects generally close their associated files automatically when they are destroyed.
5. Explicitly closing a file is useful when the program has finished working with it.

---

## 4. File Opening Modes

File opening modes specify how a file should be opened.

C++ provides several file opening modes.

| Mode | Meaning |
|---|---|
| `ios::in` | Opens a file for reading. |
| `ios::out` | Opens a file for writing. |
| `ios::app` | Writes data at the end of the file. |
| `ios::ate` | Opens the file and initially positions the file pointer at the end. |
| `ios::trunc` | Removes existing contents when the file is opened for output. |
| `ios::binary` | Opens a file in binary mode. |

### 4.1 ios::in

Used to open a file for reading.

```cpp
ifstream fin("student.txt", ios::in);
```

### 4.2 ios::out

Used to open a file for writing.

```cpp
ofstream fout("student.txt", ios::out);
```

### 4.3 ios::app

Used to append data at the end of an existing file.

```cpp
ofstream fout("student.txt", ios::app);
```

Existing contents are preserved.

### 4.4 ios::ate

Opens a file and initially positions the file pointer at the end.

```cpp
fstream file("student.txt", ios::in | ios::out | ios::ate);
```

Unlike `ios::app`, `ios::ate` does not force every write operation to occur at the end. The file position can be changed.

### 4.5 ios::trunc

Removes the existing contents of a file when it is opened in a truncating output mode.

```cpp
ofstream fout("student.txt", ios::out | ios::trunc);
```

### 4.6 ios::binary

Opens a file in binary mode.

```cpp
ofstream fout("data.dat", ios::out | ios::binary);
```

### Important Difference: ios::app vs ios::ate

| ios::app | ios::ate |
|---|---|
| Appends every write operation at the end. | Initially positions the file pointer at the end. |
| Writing is forced to the end. | File position can be changed later. |
| Used for appending data. | Used when initial end positioning is required. |

**Exam Point:** `ios::app` and `ios::ate` are not the same.

---

## 5. Reading and Writing Files

C++ provides stream operators and member functions to perform file operations.

### 5.1 Writing Data into a File

The insertion operator `<<` is used to write formatted data into a file.

Example:

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ofstream fout("data.txt");

    fout << "Hello C++";
    fout << "\nFile Handling";

    fout.close();

    return 0;
}
```

Contents of `data.txt`:

```text
Hello C++
File Handling
```

### 5.2 Reading Data from a File

The extraction operator `>>` is used to read formatted data from a file.

Example:

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ifstream fin("data.txt");

    string word;

    fin >> word;

    cout << word;

    fin.close();

    return 0;
}
```

If the file contains:

```text
Hello C++
```

Output:

```text
Hello
```

The extraction operator reads formatted input and stops at whitespace for a string.

### 5.3 Reading a Complete Line

The `getline()` function reads a complete line, including spaces, until the newline delimiter is encountered.

Example:

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main() {
    ifstream fin("data.txt");

    string line;

    getline(fin, line);

    cout << line;

    fin.close();

    return 0;
}
```

If the file contains:

```text
The Dheeraj Academy
```

Output:

```text
The Dheeraj Academy
```

### 5.4 Reading a File Until the End

Example:

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main() {
    ifstream fin("data.txt");

    string line;

    while (getline(fin, line)) {
        cout << line << endl;
    }

    fin.close();

    return 0;
}
```

**Important:** Using `while (getline(fin, line))` is generally preferred over checking `eof()` before reading.

---

## 6. Character-Based File Functions

C++ provides character-based input and output functions.

| Function | Purpose |
|---|---|
| `get()` | Reads a character from a stream. |
| `put()` | Writes a character to a stream. |
| `getline()` | Reads a line of text. |
| `peek()` | Observes the next character without extracting it. |
| `putback()` | Puts a character back into the input stream. |
| `ignore()` | Extracts and discards characters from the input stream. |

### Example: get() and put()

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ifstream fin("data.txt");

    char ch;

    while (fin.get(ch)) {
        cout.put(ch);
    }

    fin.close();

    return 0;
}
```

Here:

- `get()` reads one character at a time.
- `put()` writes one character at a time.

---

## 7. File Opening and Error Checking

It is important to check whether a file has been opened successfully.

Example:

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ifstream fin("data.txt");

    if (!fin) {
        cout << "File cannot be opened";
        return 1;
    }

    cout << "File opened successfully";

    fin.close();

    return 0;
}
```

### Important File Stream State Functions

| Function | Purpose |
|---|---|
| `good()` | Returns true if the stream has no error state flags set. |
| `eof()` | Returns true if the end-of-file state is set. |
| `fail()` | Returns true if an operation has failed. |
| `bad()` | Returns true if a serious stream error has occurred. |
| `is_open()` | Checks whether the associated file is open. |
| `clear()` | Clears the stream error state flags. |

**Exam Point:** `eof()` checks the end-of-file state. It does not itself read data or move the file pointer.

---

## 8. Sequential File Access

Sequential file access means reading or writing data in a sequential order.

Data is accessed from beginning to end, one after another.

Example:

```text
Record 1 → Record 2 → Record 3 → Record 4
```

### Characteristics

1. Data is accessed in sequence.
2. Records are generally processed one after another.
3. It is simple to implement.
4. Suitable for processing files from beginning to end.
5. Accessing a specific record may require reading previous records.

Examples:

- Reading a text file line by line.
- Processing employee records sequentially.
- Reading log files.

---

## 9. Random File Access

Random file access allows a program to directly move to a required position in a file.

It avoids reading all previous data sequentially.

C++ provides special functions to control file positions.

Important functions:

- `seekg()`
- `seekp()`
- `tellg()`
- `tellp()`

### Sequential vs Random File Access

| Sequential Access | Random Access |
|---|---|
| Data is accessed in sequence. | Data can be accessed at a selected position. |
| Previous records may need to be read. | Direct movement to a required position is possible. |
| Suitable for sequential processing. | Suitable for accessing specific records. |
| Generally simpler. | Requires file-position management. |

---

## 10. File Pointers

A file pointer represents the current position used for reading or writing data in a file.

C++ provides two logical file-position indicators:

1. Get pointer.
2. Put pointer.

### 10.1 Get Pointer

The get pointer indicates the position from which the next input operation will read data.

It is associated with input operations.

Important functions:

- `seekg()`
- `tellg()`

### 10.2 Put Pointer

The put pointer indicates the position where the next output operation will write data.

It is associated with output operations.

Important functions:

- `seekp()`
- `tellp()`

### Difference Between Get and Put Pointers

| Get Pointer | Put Pointer |
|---|---|
| Used for reading. | Used for writing. |
| Indicates the input position. | Indicates the output position. |
| Controlled by `seekg()`. | Controlled by `seekp()`. |
| Position obtained using `tellg()`. | Position obtained using `tellp()`. |

---

## 11. seekg() Function

The `seekg()` function is used to move the get pointer to a specified position.

Syntax:

```cpp
file_object.seekg(position);
```

It can also be used with a reference position:

```cpp
file_object.seekg(offset, direction);
```

Common reference positions:

| Reference | Meaning |
|---|---|
| `ios::beg` | Beginning of the file. |
| `ios::cur` | Current position. |
| `ios::end` | End of the file. |

Example:

```cpp
fin.seekg(0, ios::beg);
```

Moves the get pointer to the beginning of the file.

Another example:

```cpp
fin.seekg(5, ios::beg);
```

Moves the get pointer five positions from the beginning.

---

## 12. seekp() Function

The `seekp()` function is used to move the put pointer to a specified position.

Syntax:

```cpp
file_object.seekp(position);
```

It can also be used with a reference position:

```cpp
file_object.seekp(offset, direction);
```

Example:

```cpp
fout.seekp(0, ios::end);
```

Moves the put pointer to the end of the file.

---

## 13. tellg() Function

The `tellg()` function returns the current position of the get pointer.

Syntax:

```cpp
file_object.tellg();
```

Example:

```cpp
ifstream fin("data.txt");

cout << fin.tellg();
```

If the file is opened at the beginning, the initial position is commonly zero.

The function returns a stream-position value, not necessarily an ordinary integer in all contexts.

---

## 14. tellp() Function

The `tellp()` function returns the current position of the put pointer.

Syntax:

```cpp
file_object.tellp();
```

Example:

```cpp
ofstream fout("data.txt");

cout << fout.tellp();
```

It is commonly used to determine the current output position.

### Comparison of File Pointer Functions

| Function | Purpose | Pointer |
|---|---|---|
| `seekg()` | Changes file position for reading. | Get pointer |
| `seekp()` | Changes file position for writing. | Put pointer |
| `tellg()` | Returns current reading position. | Get pointer |
| `tellp()` | Returns current writing position. | Put pointer |

### Complete Example of File Position Functions

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    fstream file("data.txt",
                 ios::in | ios::out | ios::trunc);

    file << "ABCDE";

    cout << file.tellp() << endl;

    file.seekg(0, ios::beg);

    char ch;

    file.get(ch);

    cout << ch << endl;

    cout << file.tellg();

    file.close();

    return 0;
}
```

Output:

```text
5
A
1
```

Explanation:

- Five characters are written.
- `tellp()` reports the output position after writing.
- `seekg()` moves the input position to the beginning.
- `get()` reads the first character.
- `tellg()` reports the position after reading one character.

---

## 15. Text Files

A text file stores data in a human-readable character format.

Examples:

- `.txt`
- `.csv`
- `.cpp`
- `.md`

### Characteristics

1. Data is stored as characters.
2. It is generally human-readable.
3. Can be opened using a text editor.
4. Supports formatted input and output.
5. Numbers are commonly represented as character sequences.

Example:

```text
Name: Dheeraj
Age: 28
Marks: 90
```

---

## 16. Binary Files

A binary file stores data as a sequence of bytes.

The contents are not necessarily directly readable by humans.

Examples:

- `.dat`
- `.bin`
- Executable and image files.

### Characteristics

1. Data is stored in binary form.
2. Often suitable for storing structured data.
3. Can be efficient for certain input/output operations.
4. May preserve the in-memory representation of objects when raw bytes are written.
5. Raw object storage is not automatically portable across different systems or program versions.

### Text File vs Binary File

| Text File | Binary File |
|---|---|
| Stores data as characters. | Stores data as bytes. |
| Generally human-readable. | Usually not directly human-readable. |
| May require conversion between text and numeric values. | Can store raw byte representations. |
| Often larger for numeric data. | Can be more compact for some data. |
| Commonly opened in text editors. | Usually requires suitable software to interpret. |
| Example: `.txt`, `.csv` | Example: `.bin`, `.dat` |

---

## 17. Reading and Writing Binary Files

Binary files are generally opened using `ios::binary`.

The `read()` and `write()` functions are used for binary input and output.

### write() Function

Used to write bytes into a file.

Syntax:

```cpp
file_object.write((char*)&variable, sizeof(variable));
```

### read() Function

Used to read bytes from a file.

Syntax:

```cpp
file_object.read((char*)&variable, sizeof(variable));
```

Example:

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    int number = 100;

    ofstream fout("data.bin", ios::binary);

    fout.write(reinterpret_cast<const char*>(&number),
               sizeof(number));

    fout.close();

    int value = 0;

    ifstream fin("data.bin", ios::binary);

    fin.read(reinterpret_cast<char*>(&value),
             sizeof(value));

    cout << value;

    fin.close();

    return 0;
}
```

Output:

```text
100
```

**Important:** Writing raw object bytes is suitable only for appropriate types and controlled formats. It is not a safe general-purpose serialization method for objects containing pointers, strings, virtual functions or other non-trivial members.

---

# Standard Template Library (STL)

## 18. Introduction to Standard Template Library

The Standard Template Library (STL) is a part of the C++ Standard Library that provides reusable generic components.

It contains ready-made data structures and algorithms.

STL helps programmers avoid implementing common data structures and operations from scratch.

### Main Components of STL

The three major components commonly taught in STL are:

1. Containers.
2. Iterators.
3. Algorithms.

Other important STL components include function objects, allocators and adapters.

### Advantages of STL

1. Provides reusable data structures.
2. Reduces programming effort.
3. Supports generic programming.
4. Provides efficient algorithms.
5. Improves code readability.
6. Supports multiple data types through templates.

---

## 19. Containers in STL

A container is an object that stores and manages a collection of elements.

Containers are implemented using class templates.

### Types of Containers

STL containers are commonly classified into the following groups:

1. Sequence Containers.
2. Associative Containers.
3. Unordered Associative Containers.
4. Container Adapters.

### 19.1 Sequence Containers

Sequence containers store elements in a linear sequence.

| Container | Description |
|---|---|
| `vector` | Dynamic array. |
| `list` | Doubly linked list. |
| `deque` | Double-ended queue. |
| `array` | Fixed-size array. |
| `forward_list` | Singly linked list. |

### 19.2 Associative Containers

Associative containers store elements according to keys, generally in sorted order.

| Container | Description |
|---|---|
| `set` | Stores unique keys in sorted order. |
| `multiset` | Stores duplicate keys in sorted order. |
| `map` | Stores unique key-value pairs in sorted order of keys. |
| `multimap` | Stores multiple values for the same key in sorted order of keys. |

### 19.3 Unordered Associative Containers

These containers use hash-based organization.

| Container | Description |
|---|---|
| `unordered_set` | Stores unique keys without sorted order. |
| `unordered_multiset` | Stores duplicate keys without sorted order. |
| `unordered_map` | Stores unique key-value pairs using hashing. |
| `unordered_multimap` | Stores multiple values for the same key using hashing. |

### 19.4 Container Adapters

Container adapters provide restricted interfaces over underlying containers.

| Container Adapter | Description |
|---|---|
| `stack` | Follows LIFO order. |
| `queue` | Follows FIFO order. |
| `priority_queue` | Provides access to the highest-priority element. |

---

## 20. Vector in STL

A vector is a dynamic array provided by the STL.

It can grow or shrink automatically when elements are inserted or removed.

Header file:

```cpp
#include <vector>
```

### Characteristics

1. Stores elements in contiguous memory.
2. Supports random access.
3. Automatically manages its size.
4. Allows insertion and deletion of elements.
5. Supports dynamic memory management.

### Example

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> v;

    v.push_back(10);
    v.push_back(20);
    v.push_back(30);

    for (int x : v) {
        cout << x << " ";
    }

    return 0;
}
```

Output:

```text
10 20 30
```

### Important Vector Functions

| Function | Purpose |
|---|---|
| `push_back()` | Adds an element at the end. |
| `pop_back()` | Removes the last element. |
| `size()` | Returns the number of elements. |
| `capacity()` | Returns the allocated storage capacity. |
| `at()` | Accesses an element with bounds checking. |
| `front()` | Returns the first element. |
| `back()` | Returns the last element. |
| `clear()` | Removes all elements. |
| `empty()` | Checks whether the vector is empty. |
| `begin()` | Returns an iterator to the first element. |
| `end()` | Returns an iterator to the position after the last element. |

### Size vs Capacity

| Size | Capacity |
|---|---|
| Number of elements currently stored. | Number of elements that can be stored without reallocation. |
| Changes when elements are inserted or removed. | Usually changes when additional storage is allocated. |
| Obtained using `size()`. | Obtained using `capacity()`. |

---

## 21. List in STL

A list is a sequence container generally implemented as a doubly linked list.

Header file:

```cpp
#include <list>
```

### Characteristics

1. Stores elements as linked nodes.
2. Supports bidirectional traversal.
3. Efficient insertion and deletion at known positions.
4. Does not support direct random access using an index.
5. Elements are not stored in contiguous memory.

### Example

```cpp
#include <iostream>
#include <list>
using namespace std;

int main() {
    list<int> l;

    l.push_back(10);
    l.push_back(20);
    l.push_front(5);

    for (int x : l) {
        cout << x << " ";
    }

    return 0;
}
```

Output:

```text
5 10 20
```

### Important List Functions

| Function | Purpose |
|---|---|
| `push_back()` | Inserts at the end. |
| `push_front()` | Inserts at the beginning. |
| `pop_back()` | Removes the last element. |
| `pop_front()` | Removes the first element. |
| `insert()` | Inserts an element at a specified position. |
| `erase()` | Removes an element or range of elements. |
| `sort()` | Sorts the list. |
| `reverse()` | Reverses the list. |
| `size()` | Returns the number of elements. |
| `empty()` | Checks whether the list is empty. |

### Vector vs List

| Vector | List |
|---|---|
| Dynamic array. | Doubly linked list. |
| Contiguous memory. | Non-contiguous memory. |
| Supports random access. | Does not support random access. |
| Fast direct element access. | Requires traversal to access a position. |
| Insertion in the middle may require shifting elements. | Insertion and deletion at a known position are generally efficient. |

---

## 22. Stack in STL

A stack is a linear data structure that follows the LIFO principle.

LIFO stands for Last In, First Out.

The element inserted last is removed first.

Header file:

```cpp
#include <stack>
```

### Example

```cpp
#include <iostream>
#include <stack>
using namespace std;

int main() {
    stack<int> s;

    s.push(10);
    s.push(20);
    s.push(30);

    cout << s.top() << endl;

    s.pop();

    cout << s.top();

    return 0;
}
```

Output:

```text
30
20
```

### Important Stack Functions

| Function | Purpose |
|---|---|
| `push()` | Inserts an element. |
| `pop()` | Removes the top element. |
| `top()` | Returns the top element. |
| `size()` | Returns the number of elements. |
| `empty()` | Checks whether the stack is empty. |

### Stack Principle

```text
       TOP
      -----
      | 30 |  ← Last inserted
      -----
      | 20 |
      -----
      | 10 |  ← First inserted
      -----

      LIFO
```

**Important:** The STL `stack` adapter does not provide direct indexing or iterator-based traversal.

---

## 23. Queue in STL

A queue is a linear data structure that follows the FIFO principle.

FIFO stands for First In, First Out.

The element inserted first is removed first.

Header file:

```cpp
#include <queue>
```

### Example

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {
    queue<int> q;

    q.push(10);
    q.push(20);
    q.push(30);

    cout << q.front() << endl;

    q.pop();

    cout << q.front();

    return 0;
}
```

Output:

```text
10
20
```

### Important Queue Functions

| Function | Purpose |
|---|---|
| `push()` | Inserts an element at the rear. |
| `pop()` | Removes the front element. |
| `front()` | Returns the front element. |
| `back()` | Returns the rear element. |
| `size()` | Returns the number of elements. |
| `empty()` | Checks whether the queue is empty. |

### Queue Principle

```text
FRONT                         REAR
  |                             |
  v                             v
---------------------------------
| 10 | 20 | 30 | 40 |
---------------------------------

Deletion ←                 ← Insertion

FIFO
```

---

## 24. Priority Queue in STL

A priority queue is a container adapter that provides access to the highest-priority element.

By default, a C++ `priority_queue` behaves as a max-heap.

Header file:

```cpp
#include <queue>
```

Example:

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {
    priority_queue<int> pq;

    pq.push(10);
    pq.push(30);
    pq.push(20);

    cout << pq.top();

    return 0;
}
```

Output:

```text
30
```

### Max-Heap vs Min-Heap

| Max-Heap | Min-Heap |
|---|---|
| Largest element has the highest priority. | Smallest element has the highest priority. |
| Default behaviour of `priority_queue`. | Created using `greater<T>`. |
| `priority_queue<int> pq;` | `priority_queue<int, vector<int>, greater<int>> pq;` |

---

## 25. Map in STL

A map is an associative container that stores elements as key-value pairs.

Each key is unique, and elements are arranged in sorted order of keys by default.

Header file:

```cpp
#include <map>
```

### Characteristics

1. Stores key-value pairs.
2. Keys are unique.
3. Keys are stored in sorted order by default.
4. Supports efficient searching, insertion and deletion.
5. Usually implemented using a balanced search tree.

### Example

```cpp
#include <iostream>
#include <map>
using namespace std;

int main() {
    map<int, string> m;

    m[1] = "Dheeraj";
    m[2] = "Amit";
    m[3] = "Rahul";

    for (auto x : m) {
        cout << x.first << " "
             << x.second << endl;
    }

    return 0;
}
```

Output:

```text
1 Dheeraj
2 Amit
3 Rahul
```

### Important Map Functions

| Function | Purpose |
|---|---|
| `insert()` | Inserts a key-value pair. |
| `erase()` | Removes an element. |
| `find()` | Searches for a key. |
| `count()` | Returns the number of elements matching a key. |
| `size()` | Returns the number of elements. |
| `empty()` | Checks whether the map is empty. |
| `clear()` | Removes all elements. |
| `begin()` | Returns an iterator to the first element. |
| `end()` | Returns an iterator to the position after the last element. |

**Important:** In a `map`, duplicate keys are not allowed.

---

## 26. Set in STL

A set is an associative container that stores unique elements in sorted order by default.

Header file:

```cpp
#include <set>
```

### Characteristics

1. Stores unique elements.
2. Maintains sorted order by default.
3. Duplicate values are not allowed.
4. Supports searching, insertion and deletion.
5. Usually implemented using a balanced search tree.

### Example

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {
    set<int> s;

    s.insert(30);
    s.insert(10);
    s.insert(20);
    s.insert(10);

    for (int x : s) {
        cout << x << " ";
    }

    return 0;
}
```

Output:

```text
10 20 30
```

The duplicate value `10` is stored only once.

### Important Set Functions

| Function | Purpose |
|---|---|
| `insert()` | Inserts an element. |
| `erase()` | Removes an element. |
| `find()` | Searches for an element. |
| `count()` | Returns the number of matching elements. |
| `size()` | Returns the number of elements. |
| `empty()` | Checks whether the set is empty. |
| `clear()` | Removes all elements. |
| `begin()` | Returns an iterator to the first element. |
| `end()` | Returns an iterator to the position after the last element. |

---

## 27. Map vs Set

| Map | Set |
|---|---|
| Stores key-value pairs. | Stores individual keys. |
| Each key is unique. | Each element is unique. |
| Elements are accessed using keys. | Elements are accessed through iterators. |
| Example: `map<int, string>` | Example: `set<int>` |
| Uses `first` and `second` for key and value. | Stores only the element itself. |

---

## 28. Iterator in STL

An iterator is an object that is used to access and traverse elements of a container.

It behaves similarly to a pointer.

Iterators provide a common way to access elements in different STL containers.

### Types of Iterators

C++ iterator categories are commonly classified into five traditional categories, with contiguous iterators added in modern C++.

| Iterator Type | Description |
|---|---|
| Input Iterator | Reads elements in a forward direction. |
| Output Iterator | Writes elements in a forward direction. |
| Forward Iterator | Reads and writes elements in a forward direction and supports multipass traversal. |
| Bidirectional Iterator | Supports forward and backward movement. |
| Random Access Iterator | Supports direct access and arithmetic operations. |
| Contiguous Iterator | Provides random access to contiguous elements. |

### Iterator Direction

```text
Input / Output Iterator:
       ----->

Forward Iterator:
       ----->

Bidirectional Iterator:
       <----->

Random Access Iterator:
       <----->  Direct position access
```

### Example of Iterator

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> v = {10, 20, 30};

    vector<int>::iterator it;

    for (it = v.begin(); it != v.end(); it++) {
        cout << *it << " ";
    }

    return 0;
}
```

Output:

```text
10 20 30
```

Explanation:

- `begin()` returns an iterator to the first element.
- `end()` returns an iterator to the position after the last element.
- `*it` accesses the element pointed to by the iterator.
- `it++` moves the iterator forward.

### Important Points

1. Iterators provide a common interface for container traversal.
2. `begin()` returns the beginning iterator.
3. `end()` returns the past-the-end iterator.
4. `*it` accesses the current element.
5. Not all iterators support random access.
6. A list provides bidirectional iterators.
7. A vector provides random-access and contiguous iterators.

---

## 29. Algorithms in STL

STL provides ready-made algorithms for common operations.

Most commonly used STL algorithms are available through the `<algorithm>` header.

Examples:

- Sorting.
- Searching.
- Reversing.
- Counting.
- Finding minimum and maximum values.

### Important STL Algorithms

| Algorithm | Purpose |
|---|---|
| `sort()` | Sorts elements. |
| `reverse()` | Reverses the order of elements. |
| `find()` | Searches for an element. |
| `count()` | Counts occurrences of an element. |
| `min()` | Returns the smaller value. |
| `max()` | Returns the larger value. |
| `binary_search()` | Searches in a sorted range. |
| `swap()` | Exchanges two values. |
| `accumulate()` | Calculates the sum of a range. |

**Note:** `accumulate()` is available through the `<numeric>` header.

### Example: sort()

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> v = {40, 10, 30, 20};

    sort(v.begin(), v.end());

    for (int x : v) {
        cout << x << " ";
    }

    return 0;
}
```

Output:

```text
10 20 30 40
```

### Example: reverse()

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> v = {10, 20, 30};

    reverse(v.begin(), v.end());

    for (int x : v) {
        cout << x << " ";
    }

    return 0;
}
```

Output:

```text
30 20 10
```

### Example: find()

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> v = {10, 20, 30};

    auto it = find(v.begin(), v.end(), 20);

    if (it != v.end()) {
        cout << "Found";
    }
    else {
        cout << "Not Found";
    }

    return 0;
}
```

Output:

```text
Found
```

### Important Point

`sort()` requires random-access iterators. It works with containers such as `vector` and `array`, but not directly with `list`.

A `list` provides its own member function:

```cpp
l.sort();
```

---

## 30. Containers vs Iterators vs Algorithms

| Component | Purpose | Example |
|---|---|---|
| Containers | Store data. | `vector`, `list`, `map` |
| Iterators | Access and traverse data. | `begin()`, `end()` |
| Algorithms | Perform operations on data. | `sort()`, `find()`, `reverse()` |

### Working of STL

```text
          STL
           |
    -----------------
    |       |       |
    v       v       v
Container Iterator Algorithm
    |       |       |
    v       v       v
 Stores   Accesses Performs
  Data     Data   Operations
```

---

## 31. Important Header Files in C++

| Header File | Purpose |
|---|---|
| `<iostream>` | Input and output operations. |
| `<fstream>` | File handling. |
| `<string>` | String operations. |
| `<vector>` | Vector container. |
| `<list>` | List container. |
| `<stack>` | Stack adapter. |
| `<queue>` | Queue and priority queue adapters. |
| `<map>` | Map and multimap containers. |
| `<set>` | Set and multiset containers. |
| `<algorithm>` | Common algorithms. |
| `<iterator>` | Iterator utilities. |
| `<numeric>` | Numeric algorithms such as `accumulate()`. |
| `<exception>` | Base standard exception class. |

---

## 32. Important BPSC TRE Exam Facts

1. File handling is used for permanent data storage.
2. The `<fstream>` header is used for file handling.
3. `ifstream` is used for reading files.
4. `ofstream` is used for writing files.
5. `fstream` supports both reading and writing.
6. `open()` is used to open a file.
7. `close()` is used to close a file.
8. `ios::in` opens a file for reading.
9. `ios::out` opens a file for writing.
10. `ios::app` appends data at the end of a file.
11. `ios::ate` initially positions the file pointer at the end.
12. `ios::trunc` removes existing contents when opened in truncating output mode.
13. `ios::binary` opens a file in binary mode.
14. `ios::app` and `ios::ate` have different behaviours.
15. `<<` is used to write formatted data into a file.
16. `>>` is used to read formatted data from a file.
17. `getline()` reads a complete line.
18. `get()` reads a character.
19. `put()` writes a character.
20. `peek()` observes the next character without extracting it.
21. `putback()` puts a character back into the input stream.
22. `ignore()` extracts and discards characters.
23. `good()` checks whether the stream has no error flags set.
24. `eof()` checks the end-of-file state.
25. `fail()` checks whether an operation has failed.
26. `bad()` checks for a serious stream error.
27. `is_open()` checks whether a file is open.
28. `clear()` clears stream error flags.
29. Sequential access processes data in sequence.
30. Random access allows movement to a selected file position.
31. `seekg()` moves the get pointer.
32. `seekp()` moves the put pointer.
33. `tellg()` returns the get pointer position.
34. `tellp()` returns the put pointer position.
35. `ios::beg` represents the beginning of a file.
36. `ios::cur` represents the current position.
37. `ios::end` represents the end of a file.
38. Text files generally store human-readable character data.
39. Binary files store data as bytes.
40. `read()` reads bytes from a file.
41. `write()` writes bytes into a file.
42. STL stands for Standard Template Library.
43. STL supports generic programming.
44. Containers store collections of elements.
45. Iterators provide access to container elements.
46. Algorithms perform operations on data.
47. `vector` is a dynamic array.
48. `list` is generally implemented as a doubly linked list.
49. `deque` is a double-ended queue.
50. `forward_list` is generally implemented as a singly linked list.
51. `stack` follows LIFO.
52. `queue` follows FIFO.
53. `priority_queue` is a max-heap by default.
54. `map` stores unique keys with associated values.
55. `set` stores unique elements.
56. `multimap` allows duplicate keys.
57. `multiset` allows duplicate elements.
58. `unordered_map` uses hash-based organization.
59. `unordered_set` uses hash-based organization.
60. `begin()` returns an iterator to the first element.
61. `end()` returns an iterator to the position after the last element.
62. `sort()` sorts a range.
63. `reverse()` reverses a range.
64. `find()` searches for an element.
65. `count()` counts occurrences of an element.
66. `binary_search()` requires a sorted range.
67. `accumulate()` is available in `<numeric>`.
68. `sort()` requires random-access iterators.
69. `list` provides its own `sort()` member function.
70. `vector` supports random access.
71. `list` does not support direct random access.
72. `vector::size()` returns the number of elements.
73. `vector::capacity()` returns the allocated storage capacity.
74. `push_back()` inserts an element at the end of a vector.
75. `pop_back()` removes the last element of a vector.

---

## 33. Quick Revision Table

| Topic | Important Point |
|---|---|
| File Handling Header | `<fstream>` |
| Reading File | `ifstream` |
| Writing File | `ofstream` |
| Read and Write | `fstream` |
| Open File | `open()` |
| Close File | `close()` |
| Read Mode | `ios::in` |
| Write Mode | `ios::out` |
| Append Mode | `ios::app` |
| At End Initially | `ios::ate` |
| Truncate Mode | `ios::trunc` |
| Binary Mode | `ios::binary` |
| Read Character | `get()` |
| Write Character | `put()` |
| Read Line | `getline()` |
| Get Pointer | Reading position |
| Put Pointer | Writing position |
| Move Get Pointer | `seekg()` |
| Move Put Pointer | `seekp()` |
| Get Position | `tellg()` |
| Put Position | `tellp()` |
| Text File | Human-readable character data |
| Binary File | Byte-oriented data |
| STL | Standard Template Library |
| Container | Stores data |
| Iterator | Accesses and traverses data |
| Algorithm | Performs operations |
| Vector | Dynamic array |
| List | Doubly linked list |
| Stack | LIFO |
| Queue | FIFO |
| Priority Queue | Max-heap by default |
| Map | Unique key-value pairs |
| Set | Unique sorted elements |
| Sort | `sort()` |
| Search | `find()` |
| Reverse | `reverse()` |

---

## 34. Important Practice Points

- Learn the differences among `ifstream`, `ofstream` and `fstream`.
- Understand all file opening modes.
- Remember the difference between `ios::app` and `ios::ate`.
- Practise reading and writing text files.
- Understand `read()` and `write()` for binary files.
- Memorise the purpose of `seekg()`, `seekp()`, `tellg()` and `tellp()`.
- Learn the differences between text and binary files.
- Understand the three major STL components: containers, iterators and algorithms.
- Remember the differences between vector and list.
- Learn LIFO and FIFO principles.
- Understand map, set, multimap and multiset.
- Practise identifying the default behaviour of `priority_queue`.
- Remember important STL algorithms and their header files.

---

**The Dheeraj Academy | Learn • Practice • Succeed**
