**The Dheeraj Academy | Compiler Design | BPSC TRE 4.0**

# Chapter 4: Symbol Tables

## 1. Introduction to Symbol Tables

A **Symbol Table** is a data structure used by a compiler to store information about identifiers in a source program.

Identifiers include:
- Variable names
- Function names
- Procedure names
- Array names
- Class names
- Constants
- Labels

The compiler uses the symbol table during different phases of compilation, especially semantic analysis, intermediate code generation and code generation.

### Example

Consider the following program:

```c
int age;
float salary;
char grade;
```

A compiler may maintain the following symbol table:

| Identifier | Data Type | Scope | Size (Bytes) |
|---|---|---|---:|
| age | int | Global | 4 |
| salary | float | Global | 4 |
| grade | char | Global | 1 |

*Note: The sizes are illustrative and depend on the target system.*

### Information Stored in a Symbol Table

A symbol table may store:

1. Identifier name.
2. Data type.
3. Scope information.
4. Memory location or address.
5. Size of the identifier.
6. Number and types of function parameters.
7. Return type of a function.
8. Array dimensions.
9. Storage class.
10. Access or visibility information.

### Main Operations

| Operation | Meaning |
|---|---|
| Insert | Adds a new identifier |
| Lookup / Search | Finds an identifier |
| Update | Modifies identifier information |
| Delete | Removes an identifier when its scope ends |
| Begin Scope | Starts a new scope |
| End Scope | Ends the current scope |

### Example

```c
int a;
float b;
a = 10;
```

When the compiler encounters `a`, it searches the symbol table to determine whether `a` has been declared and to obtain its associated information.

---

## 2. Functions of Symbol Tables

The major functions of a symbol table are:

- Stores information about identifiers.
- Checks whether variables are declared.
- Helps detect duplicate declarations.
- Supports type checking.
- Maintains scope information.
- Helps in memory allocation.
- Supports function and procedure calls.
- Helps generate intermediate and target code.

### Role in Different Compiler Phases

| Compiler Phase | Use of Symbol Table |
|---|---|
| Lexical Analysis | Helps identify and classify identifiers |
| Syntax Analysis | Provides identifier-related information when required |
| Semantic Analysis | Type checking, declaration checking and scope checking |
| Intermediate Code Generation | Provides type and storage information |
| Code Optimization | Provides information useful for optimization |
| Code Generation | Helps determine addresses and storage locations |

**Important:** The symbol table is not necessarily a separate compiler phase. It is a data structure shared by multiple phases.

---

## 3. Data Structures for Symbol Tables

A compiler can implement a symbol table using different data structures.

The choice depends on the required search, insertion and deletion performance.

Important implementations include:

1. Linear List
2. Linked List
3. Hash Table
4. Binary Search Tree
5. Balanced Search Tree

### 3.1 Linear List

A linear list stores symbol-table entries sequentially.

Example:

| Index | Identifier |
|---:|---|
| 0 | a |
| 1 | b |
| 2 | count |
| 3 | total |

**Advantages:**
- Simple implementation.
- Easy insertion.
- Requires little implementation complexity.

**Disadvantages:**
- Searching can be slow.
- Lookup requires sequential checking.

Time complexity:

| Operation | Complexity |
|---|---|
| Search | O(n) |
| Insert at end | O(1), if space is available |
| Delete by search | O(n) |

### 3.2 Linked List

A linked list stores symbol-table entries as nodes connected through pointers.

Each node contains:
- Identifier information.
- Pointer to the next node.

**Advantages:**
- Dynamic memory allocation.
- Easy insertion and deletion.
- No need for a fixed-size array.

**Disadvantages:**
- Sequential search is required.
- Extra memory is needed for pointers.

Typical search complexity: **O(n)**.

### 3.3 Hash Table

A hash table is one of the most commonly used data structures for implementing symbol tables.

It uses a hash function to calculate an index for an identifier.

\[
Index = h(Key)
\]

Where:
- `Key` = Identifier name.
- `h` = Hash function.
- `Index` = Position in the hash table.

### Example

Suppose the hash function is:

\[
h(k)=k \bmod 10
\]

For a numerical key 25:

\[
h(25)=25 \bmod 10=5
\]

The entry is stored at index 5.

In an actual compiler, identifiers are strings, so a hash function converts the identifier name into a hash value.

### Collision

A collision occurs when two or more keys generate the same hash-table index.

Example:

\[
h(25)=5
\]

\[
h(35)=5
\]

Both keys map to index 5. This is called a collision.

### Collision Resolution Techniques

**1. Separate Chaining**

Each hash-table index maintains a linked list or another collection of entries.

Example:

```text
Index 5 → 25 → 35 → 45
```

**2. Open Addressing**

When a collision occurs, another available position is searched within the hash table.

Common techniques:

- Linear Probing
- Quadratic Probing
- Double Hashing

### Linear Probing

If the calculated position is occupied, the next position is checked.

\[
h_i(k)=(h(k)+i)\bmod m
\]

Where:
- `h(k)` = Original hash value.
- `i` = Probe number.
- `m` = Hash-table size.

### Quadratic Probing

The next position is calculated using a quadratic function.

\[
h_i(k)=(h(k)+c_1i+c_2i^2)\bmod m
\]

### Double Hashing

A second hash function is used to calculate the probing interval.

\[
h_i(k)=(h_1(k)+i\times h_2(k))\bmod m
\]

### Advantages of Hash Tables

- Average search time is O(1).
- Average insertion time is O(1).
- Efficient for large symbol tables.
- Fast identifier lookup.

### Disadvantages

- Collisions may occur.
- Performance depends on the hash function.
- Worst-case search time can be O(n).
- Scope management requires additional handling.

### 3.4 Binary Search Tree (BST)

A Binary Search Tree stores identifiers according to an ordering rule.

For every node:
- Values smaller than the node are stored in the left subtree.
- Values greater than the node are stored in the right subtree.

**Time Complexity:**

| Operation | Average Case | Worst Case |
|---|---:|---:|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |

A badly unbalanced BST can behave like a linked list.

### 3.5 Balanced Search Tree

A balanced search tree maintains its height to avoid becoming highly unbalanced.

Examples:
- AVL Tree
- Red-Black Tree

Typical search, insertion and deletion complexity:

\[
O(\log n)
\]

### Comparison of Symbol Table Implementations

| Data Structure | Search | Insertion | Main Feature |
|---|---:|---:|---|
| Linear List | O(n) | O(1) at end | Simple |
| Linked List | O(n) | O(1) at head | Dynamic |
| Hash Table | O(1) average | O(1) average | Fast lookup |
| Binary Search Tree | O(log n) average | O(log n) average | Ordered data |
| Balanced Tree | O(log n) | O(log n) | Maintains balance |

**Exam Fact:** Hash tables are widely used for symbol-table implementation because they provide efficient average-case lookup.

---

## 4. Representing Scope Information

Scope determines the region of a program in which an identifier can be accessed.

A compiler must maintain scope information to identify which declaration of a variable is applicable at a particular point in the program.

### Types of Scope

1. Global Scope
2. Local Scope
3. Block Scope
4. Function Scope (in languages that support it)

### 4.1 Global Scope

A variable declared outside functions or blocks may have global scope.

Example:

```c
int x = 10;

int main()
{
    printf("%d", x);
}
```

Here, `x` is declared globally and can be accessed inside `main()`.

### 4.2 Local Scope

A variable declared inside a function generally has local scope.

Example:

```c
void display()
{
    int x = 20;
}
```

Here, `x` is local to the function `display()`.

### 4.3 Block Scope

A variable declared inside a block is generally accessible only within that block.

Example:

```c
int main()
{
    {
        int x = 10;
    }

    return 0;
}
```

The variable `x` is available only inside the inner block.

### Nested Scope

A scope can be nested inside another scope.

Example:

```c
int x = 10;

int main()
{
    int y = 20;

    {
        int z = 30;
    }
}
```

The scope structure can be represented as:

```text
Global Scope
    |
    |-- x
    |
    |-- main() Scope
            |
            |-- y
            |
            |-- Inner Block Scope
                    |
                    |-- z
```

### Variable Shadowing

Variable shadowing occurs when a variable declared in an inner scope has the same name as a variable in an outer scope.

Example:

```c
int x = 10;

int main()
{
    int x = 20;
    printf("%d", x);
}
```

Inside `main()`, the local variable `x` hides the global variable `x`.

The output is:

```text
20
```

### Methods of Representing Scope Information

**1. Separate Symbol Table for Each Scope**

Each scope maintains its own symbol table.

A child scope may have a link to its parent scope.

```text
Global Symbol Table
        |
        v
Function Symbol Table
        |
        v
Inner Block Symbol Table
```

**2. Stack of Symbol Tables**

A new symbol table is pushed when a new scope begins and popped when that scope ends.

Example:

```text
Begin Global Scope → Push
Begin Function Scope → Push
Begin Block Scope → Push
End Block Scope → Pop
End Function Scope → Pop
```

**3. Single Symbol Table with Scope Information**

A single table stores identifiers along with their scope level or scope identifier.

### Scope Resolution

When an identifier is used:
1. Search the current scope.
2. If not found, search the parent scope.
3. Continue until the identifier is found or the outermost scope is reached.
4. If no declaration is found, report an undeclared identifier error.

**Important:** Scope management is essential for resolving identifiers with the same name in different scopes.

---

## 5. Run-Time Administration

Run-time administration refers to the management of memory and execution-related information while a program is running.

A compiler generates code that works with run-time memory structures.

### Run-Time Memory Organization

A typical program memory organization contains:

```text
+-------------------------+
|      Code Segment       |
+-------------------------+
|      Static Data        |
+-------------------------+
|          Heap           |
|     (Grows as needed)   |
+-------------------------+
|                         |
|      Free Memory        |
|                         |
+-------------------------+
|          Stack          |
|     (Grows as needed)   |
+-------------------------+
```

The exact arrangement and growth direction depend on the system and implementation.

### Main Run-Time Memory Areas

| Memory Area | Purpose |
|---|---|
| Code Segment | Stores executable instructions |
| Static Data | Stores global and static variables |
| Stack | Stores activation records and local execution information |
| Heap | Stores dynamically allocated memory |

### 5.1 Code Segment

Contains the executable machine instructions of a program.

### 5.2 Static Data Area

Stores data whose lifetime is generally the entire execution of the program.

Examples:
- Global variables.
- Static variables.
- Other statically allocated data.

### 5.3 Stack

The stack is used for procedure and function calls.

It generally stores activation records.

Common operations:
- PUSH
- POP

### 5.4 Heap

The heap is used for dynamic memory allocation.

Examples:
- Dynamically allocated objects.
- Dynamically created data structures.
- Memory allocated using functions such as `malloc()` in C.

### Difference Between Stack and Heap

| Stack | Heap |
|---|---|
| Generally manages function-call information | Manages dynamically allocated memory |
| Uses stack-based allocation and deallocation | Allocation and deallocation may occur in different orders |
| Often automatically managed by the execution environment | May require explicit deallocation or garbage collection |
| Stores activation records | Stores dynamically allocated objects |
| Usually follows LIFO behavior for call frames | Does not generally follow LIFO allocation behavior |

---

## 6. Activation Record

An activation record is a block of memory associated with a single execution of a function or procedure.

It is also called a **Stack Frame** when stored on the run-time stack.

### Typical Contents of an Activation Record

1. Actual parameters.
2. Return value, if required by the calling convention.
3. Return address.
4. Control link (dynamic link).
5. Access link (static link), where required.
6. Saved registers.
7. Local variables.
8. Temporary values.

### Example

```c
int add(int a, int b)
{
    int sum;
    sum = a + b;
    return sum;
}
```

A simplified activation record may look like:

```text
+----------------------+
| Parameters (a, b)    |
+----------------------+
| Return Address       |
+----------------------+
| Control Link         |
+----------------------+
| Saved Registers      |
+----------------------+
| Local Variable (sum) |
+----------------------+
| Temporary Values     |
+----------------------+
```

The actual layout depends on the calling convention and target architecture.

### Important Links

**1. Control Link (Dynamic Link)**

Points to the activation record of the caller.

It helps restore the previous execution environment.

**2. Access Link (Static Link)**

Helps access non-local variables in lexically enclosing scopes.

It is useful in languages that support nested procedures or functions.

### Difference Between Control Link and Access Link

| Control Link | Access Link |
|---|---|
| Points to the caller's activation record | Points to a lexically enclosing activation record |
| Related to dynamic calling sequence | Related to lexical scope |
| Helps restore caller environment | Helps access non-local variables |

---

## 7. Implementation of Simple Stack Allocation Scheme

Stack allocation is a run-time memory allocation technique in which memory for function calls is managed using a stack.

It is suitable for procedures whose activation and return follow a last-in, first-out order.

### Working

1. A function is called.
2. A new activation record is pushed onto the stack.
3. The function executes.
4. Local variables and temporary data are accessed.
5. The function returns.
6. Its activation record is removed from the stack.

### Example

```c
void A()
{
    B();
}

void B()
{
    // Statements
}

int main()
{
    A();
}
```

Call sequence:

```text
main() calls A()
A() calls B()
B() returns
A() returns
main() continues
```

Stack behavior:

```text
Step 1: main()
        [main]

Step 2: A() called
        [main]
        [A]

Step 3: B() called
        [main]
        [A]
        [B]

Step 4: B() returns
        [main]
        [A]

Step 5: A() returns
        [main]
```

### Advantages

- Simple memory management.
- Efficient function-call handling.
- Supports recursion.
- Automatic allocation and deallocation of activation records.

### Limitation

Stack allocation alone is not suitable for objects that must remain alive after the function that created them has returned.

Such objects may require heap allocation or another storage mechanism.

---

## 8. Storage Allocation in Block-Structured Languages

A block-structured language allows statements and declarations to be grouped into blocks.

Blocks can be nested inside other blocks.

Example:

```c
int main()
{
    int a;

    {
        int b;

        {
            int c;
        }
    }
}
```

Here:
- `a` belongs to the outer function block.
- `b` belongs to the first inner block.
- `c` belongs to the second inner block.

### Storage Allocation

The compiler assigns storage locations or offsets to variables.

For a simple stack-based implementation, local variables can be assigned offsets within an activation record.

Example:

| Variable | Size | Offset |
|---|---:|---:|
| a | 4 bytes | 0 |
| b | 4 bytes | 4 |
| c | 4 bytes | 8 |

These are illustrative offsets without considering alignment or target-specific layout.

### Static Allocation vs Stack Allocation vs Heap Allocation

| Static Allocation | Stack Allocation | Heap Allocation |
|---|---|---|
| Memory assigned for the program's lifetime | Memory assigned during function execution | Memory allocated dynamically |
| Lifetime generally fixed | Usually follows function-call lifetime | Can outlive the function that allocated it |
| Suitable for global/static data | Suitable for local variables and activation records | Suitable for dynamic objects |
| Limited flexibility | Supports recursion | Supports flexible lifetimes |

### Important Point: Nested Blocks

In a simple stack-based implementation, memory for a block's local variables can be allocated when entering the block and released when leaving it.

However, actual implementations may reuse offsets, optimize storage, or use other allocation strategies.

---

## 9. Error Detection and Recovery

An error occurs when a program violates the rules of a programming language.

A compiler detects errors during different phases of compilation.

### Main Types of Compiler Errors

1. Lexical Errors
2. Syntactic Errors
3. Semantic Errors

### 9.1 Lexical Errors

Lexical errors occur during lexical analysis.

They happen when the input contains invalid tokens or character sequences.

Examples:

```c
int @value;
```

Here, `@` may be an invalid character in the identifier position under the language's lexical rules.

Other examples:
- Invalid character.
- Invalid numeric constant.
- Unterminated string literal.
- Invalid identifier format.

### 9.2 Syntactic Errors

Syntactic errors occur during syntax analysis.

They happen when the sequence of tokens does not follow the grammar of the programming language.

Examples:

```c
int a
```

A semicolon is missing.

Another example:

```c
if (a > b
{
    printf("Hello");
}
```

A closing parenthesis is missing.

### 9.3 Semantic Errors

Semantic errors occur when a program follows the grammar but violates language meaning or semantic rules.

Examples:

**Undeclared Variable**

```c
x = 10;
```

If `x` has not been declared, the compiler may report an undeclared-variable error.

**Type Mismatch**

```c
int a;
a = "Hello";
```

Assigning a string to an integer variable is invalid in a language with these type rules.

**Duplicate Declaration**

```c
int a;
float a;
```

This is an error when both declarations occur in the same scope and the language does not permit such redeclaration.

**Incorrect Function Arguments**

```c
int add(int a, int b)
{
    return a + b;
}

int main()
{
    add(10);
}
```

The function requires two arguments, but only one is supplied.

### Difference Between Lexical, Syntactic and Semantic Errors

| Lexical Error | Syntactic Error | Semantic Error |
|---|---|---|
| Occurs during lexical analysis | Occurs during syntax analysis | Occurs during semantic analysis |
| Invalid token or character sequence | Invalid grammatical structure | Invalid meaning or language-rule violation |
| Example: Invalid character | Example: Missing semicolon | Example: Type mismatch |
| Detected by lexical analyzer | Detected by parser | Detected by semantic analyzer |

---

## 10. Error Recovery Techniques

Error recovery allows a compiler to continue processing after detecting an error.

The main objective is to report errors and identify additional errors without terminating compilation immediately.

Important techniques include:

1. Panic Mode Recovery
2. Phrase-Level Recovery
3. Error Productions
4. Global Correction

### 10.1 Panic Mode Recovery

In panic mode recovery, the parser discards input symbols until it finds a synchronizing token.

Common synchronizing tokens include:

- Semicolon (`;`)
- Closing brace (`}`)
- End of input (`EOF`)

Example:

```c
int a = ;
int b = 10;
```

If an error occurs in the first statement, the parser may skip input until it reaches the semicolon and then continue parsing the next statement.

**Advantages:**
- Simple to implement.
- Prevents the parser from getting stuck.
- Commonly used in practical parser designs.

**Disadvantages:**
- May skip a large portion of valid input.
- Can miss some errors.

### 10.2 Phrase-Level Recovery

In phrase-level recovery, the parser performs a small local correction to continue parsing.

Possible corrections:
- Insert a missing token.
- Delete an unexpected token.
- Replace an incorrect token.

Example:

```c
int a = 10
int b = 20;
```

The parser may assume that a semicolon is missing after `10`.

**Advantage:** Can preserve more input than panic mode.

**Disadvantage:** A wrong correction may lead to misleading follow-up errors.

### 10.3 Error Productions

The grammar is extended with special productions that represent common programming mistakes.

These productions help the parser recognize known error patterns and generate meaningful error messages.

### 10.4 Global Correction

Global correction attempts to find a minimum-cost sequence of changes that makes the input syntactically valid.

It may involve:
- Inserting tokens.
- Deleting tokens.
- Replacing tokens.

**Limitation:** It can be computationally expensive and is not commonly used in ordinary production compilers.

### Comparison of Error Recovery Techniques

| Technique | Main Idea | Feature |
|---|---|---|
| Panic Mode | Skip input until a synchronizing token | Simple and widely used |
| Phrase-Level | Make a local correction | Local recovery |
| Error Productions | Add known error patterns to grammar | Better error messages |
| Global Correction | Find minimum-cost correction | Computationally expensive |

---

## 11. Error Detection in Different Compiler Phases

| Compiler Phase | Error Examples |
|---|---|
| Lexical Analysis | Invalid character, malformed token |
| Syntax Analysis | Missing semicolon, unmatched parenthesis |
| Semantic Analysis | Undeclared variable, type mismatch |
| Intermediate Code Generation | Invalid or inconsistent intermediate representation |
| Code Generation | Target-specific code-generation limitations or errors |

Not all errors are necessarily caused by the source program. Some may arise from compiler implementation limitations or target-system constraints.

---

## 12. Important Differences for Exams

### Symbol Table vs Literal Table

| Symbol Table | Literal Table |
|---|---|
| Stores information about identifiers | Stores literal constants |
| Contains names, types, scope and location | Contains constant values and related information |
| Used for identifier management | Used for literal management |

### Stack vs Heap

| Stack | Heap |
|---|---|
| Manages function-call frames | Manages dynamic memory |
| LIFO behavior for call frames | Flexible allocation and deallocation |
| Usually automatic for function calls | May require explicit management or garbage collection |
| Stores local execution information | Stores dynamically allocated objects |

### Static Link vs Dynamic Link

| Static Link | Dynamic Link |
|---|---|
| Related to lexical nesting | Related to calling sequence |
| Helps access non-local variables | Points to caller's activation record |
| Also called access link | Also called control link |

### Lexical vs Syntax vs Semantic Analysis

| Lexical Analysis | Syntax Analysis | Semantic Analysis |
|---|---|---|
| Converts characters into tokens | Checks grammatical structure | Checks meaning and language rules |
| Uses regular expressions and finite automata | Uses context-free grammar and parsing | Uses type rules, scope rules and semantic checks |
| Produces tokens | Produces parse tree or syntax tree | Produces annotated representation |

---

## 13. Important Exam Facts for BPSC TRE 4.0

1. A symbol table stores information about identifiers.
2. Common symbol-table operations include insertion, lookup, update and deletion.
3. Hash tables are widely used for symbol-table implementation.
4. Average hash-table lookup time is O(1).
5. Worst-case hash-table lookup time can be O(n).
6. A collision occurs when two keys map to the same hash-table index.
7. Separate chaining and open addressing are collision-resolution techniques.
8. Linear probing is a form of open addressing.
9. Scope determines where an identifier can be accessed.
10. A stack of symbol tables can be used to manage nested scopes.
11. Shadowing occurs when an inner-scope declaration hides an outer-scope declaration.
12. Run-time memory commonly includes code, static data, stack and heap areas.
13. Activation records are associated with function or procedure calls.
14. An activation record is also called a stack frame when stored on the stack.
15. The control link is also called the dynamic link.
16. The access link is also called the static link.
17. The control link helps connect a function's activation record to its caller.
18. The access link helps access variables in lexically enclosing scopes.
19. Stack allocation supports recursion.
20. Heap allocation is useful for dynamically allocated objects.
21. Lexical errors are detected during lexical analysis.
22. Syntactic errors are detected during syntax analysis.
23. Semantic errors are detected during semantic analysis.
24. Panic mode recovery skips input until a synchronizing token is found.
25. Phrase-level recovery performs local corrections.
26. Error productions help identify common syntax mistakes.
27. Global correction attempts to find a minimum-cost correction to the input.

---

## 14. Quick Revision Table

| Topic | Key Point |
|---|---|
| Symbol Table | Stores identifier information |
| Insert | Adds an identifier |
| Lookup | Searches for an identifier |
| Hash Table | Average O(1) lookup |
| Collision | Two keys map to the same index |
| Separate Chaining | Uses linked collections |
| Linear Probing | Checks next available positions |
| Scope | Region where identifier is accessible |
| Shadowing | Inner declaration hides outer declaration |
| Run-Time Administration | Manages execution-related memory |
| Code Segment | Executable instructions |
| Static Data | Global and static variables |
| Stack | Function-call information |
| Heap | Dynamic memory |
| Activation Record | Function-call memory structure |
| Control Link | Dynamic link |
| Access Link | Static link |
| Stack Allocation | Follows function-call lifetime |
| Lexical Error | Invalid token |
| Syntax Error | Grammar violation |
| Semantic Error | Meaning or language-rule violation |
| Panic Mode | Skip until synchronizing token |
| Phrase-Level | Local correction |
| Error Productions | Grammar-based error handling |
| Global Correction | Minimum-cost input correction |

---

## 15. Most Important Topics for Revision

Give special attention to the following topics:

1. Symbol Table: Definition, Functions and Operations.
2. Data Structures for Symbol Tables.
3. Hashing and Collision Resolution Techniques.
4. Linear Probing, Quadratic Probing and Double Hashing.
5. Scope and Variable Shadowing.
6. Run-Time Memory Organization.
7. Activation Records and Stack Frames.
8. Static Link vs Dynamic Link.
9. Stack Allocation Scheme.
10. Storage Allocation in Block-Structured Languages.
11. Lexical, Syntactic and Semantic Errors.
12. Panic Mode, Phrase-Level, Error Productions and Global Correction.
---

**The Dheeraj Academy | Learn Concepts, Practice Questions, Achieve Excellence.**
