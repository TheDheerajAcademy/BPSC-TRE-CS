**The Dheeraj Academy | Compiler Design | BPSC TRE 4.0**

# Chapter 3: Syntax-Directed Translation

## 1. Introduction to Syntax-Directed Translation

Syntax-Directed Translation (SDT) is a compiler technique in which translation is performed using the grammatical structure of a source program.

It associates semantic information and translation actions with grammar productions.

**Main purpose:**
- Generate intermediate code.
- Perform type checking.
- Construct syntax trees.
- Manage declarations.
- Translate expressions and statements.
- Generate code for control-flow statements.

### Example

Consider the expression:

```text
a = b + c
```

A syntax-directed translator can generate the intermediate code:

```text
t1 = b + c
a = t1
```

Here, `t1` is a temporary variable.

### Important Terms

| Term | Meaning |
|---|---|
| Syntax | Structure or grammar of a program |
| Semantics | Meaning of a program |
| Translation | Converting source code into another representation |
| Semantic Action | An operation performed during parsing |
| Attribute | Information associated with a grammar symbol |

---

## 2. Syntax-Directed Definition (SDD)

A Syntax-Directed Definition (SDD) is a context-free grammar associated with a set of attributes and semantic rules.

It specifies how semantic information is calculated for grammar symbols.

**SDD = Context-Free Grammar + Attributes + Semantic Rules**

### Example

Consider the grammar:

```text
E → E1 + T
E → T
T → num
```

Semantic rules:

```text
E.val = E1.val + T.val
E.val = T.val
T.val = num.lexval
```

For the expression:

```text
5 + 3
```

The calculated value is:

```text
E.val = 5 + 3 = 8
```

Here, `val` is an attribute that stores the value of an expression.

### Types of Attributes

There are two major types of attributes:

1. Synthesized Attributes
2. Inherited Attributes

### 2.1 Synthesized Attributes

A synthesized attribute is calculated using the attributes of the children of a node in a parse tree.

Information flows from children to parent.

**Direction:** Bottom-up (upward).

Example:

```text
E → E1 + T
E.val = E1.val + T.val
```

The value of `E` is calculated using the values of `E1` and `T`.

<text>**Key Point:** Synthesized attributes are generally suitable for bottom-up parsing.</text>

### 2.2 Inherited Attributes

An inherited attribute is calculated using attributes of the parent or siblings of a grammar symbol.

Information flows from parent or siblings to the child.

**Direction:** Top-down or sideways.

Example:

```text
D → T L
L.in = T.type
```

Here, the type information of `T` is passed to `L`.

<text>**Key Point:** Inherited attributes are commonly used to pass information such as data types, scope and declaration details.</text>

### Difference Between Synthesized and Inherited Attributes

| Synthesized Attribute | Inherited Attribute |
|---|---|
| Calculated from children | Calculated from parent or siblings |
| Information flows upward | Information flows downward or sideways |
| Generally bottom-up | Often top-down or left-to-right |
| Suitable for bottom-up evaluation | Useful for passing contextual information |
| Example: Expression value | Example: Variable data type |

---

## 3. S-Attributed and L-Attributed Definitions

### 3.1 S-Attributed Definition

An S-attributed definition is an SDD that uses only synthesized attributes.

Features:
- Uses only synthesized attributes.
- Information flows from children to parent.
- Can be evaluated using postorder traversal.
- Suitable for bottom-up parsing.
- Commonly associated with LR parsing.

### 3.2 L-Attributed Definition

An L-attributed definition allows both synthesized and inherited attributes, subject to a restriction.

For a production:

```text
A → X1 X2 X3 ... Xn
```

An inherited attribute of `Xi` can depend on:
- Inherited attributes of `A`.
- Attributes of symbols to the left of `Xi`, such as `X1, X2, ..., Xi-1`.

It cannot depend on attributes of symbols to its right.

Features:
- Supports inherited and synthesized attributes.
- Can be evaluated in a left-to-right traversal.
- Suitable for top-down parsing.
- Useful for passing type and scope information.

### Difference Between S-Attributed and L-Attributed Definitions

| S-Attributed | L-Attributed |
|---|---|
| Uses only synthesized attributes | Uses synthesized and restricted inherited attributes |
| Bottom-up evaluation | Left-to-right evaluation |
| Suitable for LR parsing | Suitable for recursive-descent parsing |
| Simpler attribute evaluation | More flexible attribute evaluation |
| Subset of L-attributed definitions | More general class |

**Important:** Every S-attributed definition is L-attributed, but every L-attributed definition is not necessarily S-attributed.

---

## 4. Dependency Graph

A dependency graph represents the dependencies between attributes in a syntax tree.

It helps determine the correct order for evaluating attributes.

### Example

Consider:

```text
E → E1 + T
E.val = E1.val + T.val
```

The dependencies are:

```text
E1.val ──┐
         ├──> E.val
T.val ───┘
```

Both child values must be calculated before calculating `E.val`.

### Important Points

- Each attribute is represented by a node.
- A directed edge represents dependency.
- The graph must be acyclic for a valid evaluation order.
- A topological ordering gives a valid attribute evaluation sequence.
- A cycle indicates a circular dependency.

**Exam Fact:** Attribute evaluation order can be determined using a topological sort of the dependency graph.

---

## 5. Syntax-Directed Translation Scheme (SDT)

A Syntax-Directed Translation Scheme is a context-free grammar in which semantic actions are embedded directly into production bodies.

These actions are executed during parsing.

### Example

```text
E → E1 + T { print("+") }
E → T
T → num { print(num.lexeme) }
```

For the expression:

```text
5 + 3
```

The output can be:

```text
5 3 +
```

This is postfix notation.

### Important Features

- Semantic actions are written inside grammar productions.
- Actions are generally enclosed in braces.
- Their position determines when they are executed.
- They can generate intermediate code or perform semantic checks.
- SDT is useful for implementing syntax-directed translators.

### Difference Between SDD and SDT

| SDD | SDT |
|---|---|
| Uses semantic rules associated with productions | Uses semantic actions embedded in productions |
| Describes how attributes are calculated | Specifies when actions are executed |
| More declarative | More implementation-oriented |
| Focuses on attributes and dependencies | Focuses on action placement and execution |

---

## 6. Implementation of Syntax-Directed Translators

A syntax-directed translator combines parsing with semantic processing.

Common implementation approaches include:

### 6.1 Recursive-Descent Parser

A recursive-descent parser uses a set of recursive procedures, usually one for each non-terminal.

Semantic actions can be placed inside these procedures.

Example:

```text
E():
    parse T()
    while next token is '+':
        match('+')
        parse T()
        generate('+')
```

### 6.2 Predictive Parser

A predictive parser selects the correct production using lookahead tokens.

Semantic actions can be executed during the parsing process.

### 6.3 Bottom-Up Parser

A bottom-up parser constructs the parse tree from leaves to root.

Semantic actions can be executed when a production is reduced.

**Important:** S-attributed definitions are particularly convenient for bottom-up parsing because synthesized attributes are calculated from child nodes.

---

## 7. Intermediate Code

Intermediate Code (IC) is a machine-independent representation of a source program generated during compilation.

It is generally produced after syntax and semantic analysis and before target code generation.

### Why Is Intermediate Code Required?

- Makes compiler design easier.
- Supports machine independence.
- Helps in code optimization.
- Allows the same front end to support multiple target machines.
- Allows multiple source languages to share a common back end.

### General Compiler Structure

```text
Source Program
      |
      v
Lexical Analysis
      |
      v
Syntax Analysis
      |
      v
Semantic Analysis
      |
      v
Intermediate Code Generation
      |
      v
Code Optimization
      |
      v
Target Code Generation
      |
      v
Target Program
```

### Common Intermediate Representations

1. Postfix Notation
2. Syntax Trees
3. Directed Acyclic Graphs (DAG)
4. Three-Address Code (TAC)

---

## 8. Postfix Notation

Postfix notation is a way of writing expressions in which the operator appears after its operands.

It is also called Reverse Polish Notation (RPN).

### Types of Expression Notations

| Notation | Operator Position | Example |
|---|---|---|
| Infix | Between operands | `A + B` |
| Prefix | Before operands | `+ A B` |
| Postfix | After operands | `A B +` |

### Examples

| Infix | Prefix | Postfix |
|---|---|---|
| `A + B` | `+ A B` | `A B +` |
| `A - B` | `- A B` | `A B -` |
| `A * B` | `* A B` | `A B *` |
| `A + B * C` | `+ A * B C` | `A B C * +` |
| `(A + B) * C` | `* + A B C` | `A B + C *` |

### Operator Precedence

| Operator | Precedence | Associativity |
|---|---:|---|
| `()` | Highest | — |
| `^` | High | Right to Left |
| `*`, `/`, `%` | Medium | Left to Right |
| `+`, `-` | Low | Left to Right |

### Conversion of Infix to Postfix Using Stack

Consider:

```text
A + B * C
```

Steps:

1. Read `A`: Add it to output.
2. Read `+`: Push it onto the stack.
3. Read `B`: Add it to output.
4. Read `*`: Push it because it has higher precedence than `+`.
5. Read `C`: Add it to output.
6. End of expression: Pop `*` and `+`.

Result:

```text
A B C * +
```

### Another Example

Convert:

```text
(A + B) * (C - D)
```

Postfix:

```text
A B + C D - *
```

### Advantages of Postfix Notation

- No need for parentheses.
- No ambiguity due to operator precedence.
- Easy to evaluate using a stack.
- Useful in compiler intermediate representations.

### Postfix Evaluation Using Stack

Consider:

```text
5 3 + 2 *
```

Steps:

| Token | Operation | Stack |
|---|---|---|
| 5 | Push 5 | 5 |
| 3 | Push 3 | 5, 3 |
| + | 5 + 3 = 8 | 8 |
| 2 | Push 2 | 8, 2 |
| * | 8 × 2 = 16 | 16 |

**Final Answer = 16**

---

## 9. Parse Tree and Syntax Tree

### 9.1 Parse Tree

A parse tree is a tree representation of the syntactic structure of an input string according to a grammar.

Features:
- Root represents the start symbol.
- Internal nodes represent non-terminals.
- Leaves represent terminals or ε.
- Shows the complete grammatical derivation.

### 9.2 Syntax Tree (Abstract Syntax Tree)

A syntax tree represents the essential structure of an expression or program.

It removes unnecessary grammatical details such as extra non-terminals and parentheses.

Example:

```text
a + b * c
```

Simplified syntax tree:

```text
        +
       / \
      a   *
         / \
        b   c
```

### Difference Between Parse Tree and Syntax Tree

| Parse Tree | Syntax Tree |
|---|---|
| Represents complete grammatical structure | Represents essential program structure |
| Contains non-terminals | Usually omits unnecessary non-terminals |
| Contains grammar-related details | More compact |
| Useful in syntax analysis | Useful in semantic analysis and code generation |
| Usually larger | Usually smaller |

**Exam Fact:** A syntax tree is generally more compact than a parse tree.

---

## 10. Three-Address Code (TAC)

Three-Address Code is an intermediate representation in which each instruction contains at most three addresses.

It generally uses two operands and one result.

### Example

Source expression:

```text
a = b + c * d
```

Three-address code:

```text
t1 = c * d
t2 = b + t1
a = t2
```

Here:
- `t1` and `t2` are temporary variables.
- Multiplication is performed before addition.
- Each instruction performs a simple operation.

### Common Forms of Three-Address Code

| Statement Type | General Form |
|---|---|
| Binary operation | `x = y op z` |
| Unary operation | `x = op y` |
| Copy assignment | `x = y` |
| Unconditional jump | `goto L` |
| Conditional jump | `if x relop y goto L` |
| Indexed assignment | `x = y[i]` |
| Indexed storage | `x[i] = y` |
| Address assignment | `x = &y` |
| Pointer access | `x = *y` |
| Pointer update | `*x = y` |
| Parameter passing | `param x` |
| Procedure call | `call p, n` |
| Return | `return x` |

### Example 1: Arithmetic Expression

Source:

```text
x = (a + b) * (c - d)
```

TAC:

```text
t1 = a + b
t2 = c - d
t3 = t1 * t2
x = t3
```

### Example 2: Unary Operation

Source:

```text
x = -a
```

TAC:

```text
t1 = -a
x = t1
```

### Example 3: Conditional Statement

Source:

```text
if (a < b)
    x = 10;
else
    x = 20;
```

TAC:

```text
if a < b goto L1
goto L2

L1:
x = 10
goto L3

L2:
x = 20

L3:
```

### Advantages of TAC

- Easy to generate.
- Easy to optimize.
- Suitable for machine-independent representation.
- Simplifies code generation.
- Makes control flow explicit.

---

## 11. Representations of Three-Address Code

Three common representations are:

1. Quadruples
2. Triples
3. Indirect Triples

Consider:

```text
a = b + c * d
```

TAC:

```text
t1 = c * d
t2 = b + t1
a = t2
```

### 11.1 Quadruples

A quadruple contains four fields:

```text
(operator, argument1, argument2, result)
```

Example:

| No. | Operator | Arg1 | Arg2 | Result |
|---:|---|---|---|---|
| 0 | `*` | c | d | t1 |
| 1 | `+` | b | t1 | t2 |
| 2 | `=` | t2 | — | a |

**Important:** Quadruples explicitly store the result field.

Advantages:
- Easy to rearrange instructions.
- Easy to perform code optimization.
- Temporary variables are explicitly represented.

Disadvantage:
- Requires extra storage for temporary names.

### 11.2 Triples

A triple contains three fields:

```text
(operator, argument1, argument2)
```

The result is identified by the position (index) of the instruction.

Example:

| No. | Operator | Arg1 | Arg2 |
|---:|---|---|---|
| 0 | `*` | c | d |
| 1 | `+` | b | (0) |
| 2 | `=` | (1) | a |

Here:
- `(0)` refers to the result of instruction 0.
- `(1)` refers to the result of instruction 1.

Advantages:
- Does not require explicit temporary variable names.
- Uses fewer result fields.

Disadvantage:
- Moving instructions can be difficult because references depend on instruction positions.

### 11.3 Indirect Triples

Indirect triples use a separate pointer list to refer to triple instructions.

The pointer list determines the execution order.

Example:

**Pointer List**

| Pointer Position | Triple Reference |
|---:|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 2 |

**Triple Table**

| No. | Operator | Arg1 | Arg2 |
|---:|---|---|---|
| 0 | `*` | c | d |
| 1 | `+` | b | (0) |
| 2 | `=` | (1) | a |

Advantages:
- Instructions can be reordered by changing pointers.
- Reduces the difficulty of moving triples during optimization.

### Difference Between Quadruples, Triples and Indirect Triples

| Quadruples | Triples | Indirect Triples |
|---|---|---|
| Four fields | Three fields | Triples + pointer list |
| Explicit result field | Result identified by position | Result identified by triple reference |
| Uses temporary names | Usually avoids temporary names | Uses pointer references |
| Easier to rearrange | Rearrangement is difficult | Easier to rearrange than ordinary triples |

**Important PYQ Point:** Quadruples contain four fields, whereas triples contain three fields.

---

## 12. Translation of Assignment Statements

Assignment statements are translated into intermediate code by evaluating the right-hand-side expression and storing the result in the left-hand-side variable.

### Example 1

Source:

```text
x = a + b
```

TAC:

```text
t1 = a + b
x = t1
```

### Example 2

Source:

```text
x = a * b + c / d
```

TAC:

```text
t1 = a * b
t2 = c / d
t3 = t1 + t2
x = t3
```

### Type Conversion

If operands have different data types, the compiler may need to insert type-conversion instructions.

Example:

```text
int a;
float b;
float c;

c = a + b;
```

Possible TAC:

```text
t1 = inttofloat(a)
t2 = t1 + b
c = t2
```

The exact conversion instructions depend on the language and compiler.

---

## 13. Translation of Boolean Expressions

Boolean expressions evaluate to either:

```text
TRUE or FALSE
```

Common Boolean operators:

| Operator | Meaning |
|---|---|
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |
| `==` | Equal to |
| `!=` | Not equal to |
| `<` | Less than |
| `>` | Greater than |
| `<=` | Less than or equal to |
| `>=` | Greater than or equal to |

### 13.1 Short-Circuit Evaluation

Short-circuit evaluation means that the second operand is evaluated only when necessary.

**Logical AND (`A && B`):**
- If A is false, the entire expression is false.
- B is evaluated only if A is true.

**Logical OR (`A || B`):**
- If A is true, the entire expression is true.
- B is evaluated only if A is false.

### Truth Tables

**AND**

| A | B | A AND B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**OR**

| A | B | A OR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

### Example: Boolean AND

Source:

```text
if (a < b && c < d)
    x = 1;
```

Possible TAC:

```text
if a < b goto L1
goto L2

L1:
if c < d goto L3
goto L2

L3:
x = 1

L2:
```

The second condition is checked only if the first condition is true.

---

## 14. Translation of Statements That Alter Control Flow

Control-flow statements change the normal sequence of program execution.

Important examples:
- if
- if-else
- while
- do-while
- for
- break
- continue

### 14.1 If Statement

Source:

```text
if (a < b)
    x = 10;
```

TAC:

```text
if a < b goto L1
goto L2

L1:
x = 10

L2:
```

### 14.2 If-Else Statement

Source:

```text
if (a < b)
    x = 10;
else
    x = 20;
```

TAC:

```text
if a < b goto L1
goto L2

L1:
x = 10
goto L3

L2:
x = 20

L3:
```

### 14.3 While Loop

Source:

```text
while (i < 5)
{
    i = i + 1;
}
```

TAC:

```text
L1:
if i < 5 goto L2
goto L3

L2:
t1 = i + 1
i = t1
goto L1

L3:
```

### 14.4 Do-While Loop

Source:

```text
do
{
    i = i + 1;
}
while (i < 5);
```

TAC:

```text
L1:
t1 = i + 1
i = t1
if i < 5 goto L1

L2:
```

**Important:** A do-while loop executes its body at least once.

### 14.5 For Loop

Source:

```text
for (i = 0; i < 5; i++)
{
    sum = sum + i;
}
```

TAC:

```text
i = 0

L1:
if i < 5 goto L2
goto L3

L2:
t1 = sum + i
sum = t1

t2 = i + 1
i = t2
goto L1

L3:
```

---

## 15. Backpatching

Backpatching is a technique used during intermediate-code generation to fill in incomplete jump targets later.

It is especially useful for Boolean expressions and control-flow statements.

Sometimes, the compiler generates a jump instruction before knowing the exact target address.

In such cases, the target is left blank and filled later.

### Important Backpatching Functions

| Function | Meaning |
|---|---|
| `makelist(i)` | Creates a list containing instruction number `i` |
| `merge(p1, p2)` | Combines two lists |
| `backpatch(p, i)` | Fills the target of all instructions in list `p` with target `i` |

### Important Lists

| List | Purpose |
|---|---|
| `truelist` | Stores incomplete jumps when a Boolean expression is true |
| `falselist` | Stores incomplete jumps when a Boolean expression is false |
| `nextlist` | Stores incomplete jumps to the next statement |

### Example

Suppose the compiler generates:

```text
100: if a < b goto _
101: goto _
```

The target addresses are not yet known.

Later, if:
- True target = 105
- False target = 110

After backpatching:

```text
100: if a < b goto 105
101: goto 110
```

### Advantages

- Supports one-pass intermediate-code generation.
- Avoids the need to know all jump targets in advance.
- Useful for translating Boolean expressions and control-flow statements.

**Exam Fact:** Backpatching is associated with filling incomplete jump instructions during intermediate-code generation.

---

## 16. Postfix Translation

Postfix translation converts expressions into postfix form using grammar-based semantic actions.

Consider the grammar:

```text
E → E + T
E → T
T → T * F
T → F
F → (E)
F → id
```

Semantic actions:

```text
E → E + T { print("+") }
E → T
T → T * F { print("*") }
T → F
F → (E)
F → id { print(id.lexeme) }
```

For the expression:

```text
a + b * c
```

The output is:

```text
a b c * +
```

### Why?

1. `a` is printed first.
2. `b` is printed.
3. `c` is printed.
4. Multiplication action prints `*`.
5. Addition action prints `+`.

The result is postfix notation.

---

## 17. Translation with a Top-Down Parser

A top-down parser starts from the start symbol and attempts to derive the input string.

Semantic actions can be included in recursive-descent procedures.

### Example

Grammar:

```text
E → T E'
E' → + T E' | ε
T → id
```

A simplified translation procedure:

```text
E():
    T()
    Eprime()

Eprime():
    if next token is '+':
        match('+')
        T()
        print('+')
        Eprime()

T():
    match(id)
    print(id.lexeme)
```

For:

```text
a + b
```

Output:

```text
a b +
```

**Important:** A top-down parser generally constructs a leftmost derivation.

---

## 18. Array References in Arithmetic Expressions

Array references are translated into memory addresses.

The compiler calculates the location of an array element using:
- Base address.
- Index.
- Size of each element.
- Number of rows or columns.
- Lower bounds of array dimensions.

### 18.1 One-Dimensional Array

For an array `A[i]`:

\[
LOC(A[i]) = Base + (i-L)\times w
\]

Where:

- `Base` = Base address of array.
- `i` = Required index.
- `L` = Lower bound of the array.
- `w` = Size of each element in bytes.

### Example

Suppose:
- Base address = 1000
- Lower bound = 0
- Element size = 4 bytes
- Required index = 3

Then:

\[
LOC(A[3]) = 1000 + (3-0)\times4
\]

\[
= 1012
\]

### 18.2 Two-Dimensional Array

A two-dimensional array can be stored in two common ways:

1. Row-Major Order
2. Column-Major Order

### Row-Major Order

In row-major order, elements of the same row are stored continuously in memory.

Formula:

\[
LOC(A[i][j]) = Base + [(i-L_1)\times N_2+(j-L_2)]\times w
\]

Where:
- `Base` = Base address.
- `L1` = Lower bound of row index.
- `L2` = Lower bound of column index.
- `N2` = Number of columns.
- `w` = Size of each element.

### Column-Major Order

In column-major order, elements of the same column are stored continuously.

Formula:

\[
LOC(A[i][j]) = Base + [(j-L_2)\times N_1+(i-L_1)]\times w
\]

Where `N1` is the number of rows.

### Example

Consider an array:

```text
A[3][4]
```

Assume:
- Base address = 1000
- Lower bounds = 0, 0
- Element size = 4 bytes
- Required element = A[1][2]

**Row-Major Calculation**

\[
LOC(A[1][2])=1000+[(1\times4)+2]\times4
\]

\[
=1000+24=1024
\]

**Column-Major Calculation**

\[
LOC(A[1][2])=1000+[(2\times3)+1]\times4
\]

\[
=1000+28=1028
\]

### Difference Between Row-Major and Column-Major

| Row-Major | Column-Major |
|---|---|
| Stores rows continuously | Stores columns continuously |
| Common in C and C++ | Common in Fortran |
| Uses number of columns in the main index calculation | Uses number of rows in the main index calculation |

**Exam Tip:** Always identify the storage order, lower bounds, element width and dimensions before calculating an array address.

---

## 19. Procedure Calls

A procedure call transfers control from the calling procedure to the called procedure.

Example:

```text
result = add(a, b)
```

The compiler generates intermediate instructions to pass arguments, call the procedure and receive the result.

### Common TAC Instructions

```text
param a
param b
t1 = call add, 2
result = t1
```

Here:
- `param a` passes the first argument.
- `param b` passes the second argument.
- `call add, 2` calls procedure `add` with two arguments.
- `t1` stores the returned value.

### Procedure Calling Sequence

A typical procedure call may involve:

1. Passing arguments.
2. Saving the return address.
3. Saving required registers.
4. Creating or setting up the activation record.
5. Transferring control to the called procedure.
6. Executing the procedure.
7. Returning the result.
8. Restoring the caller's execution state.

### Activation Record

An activation record is a memory structure associated with a procedure call.

It may contain:

- Actual parameters.
- Return address.
- Local variables.
- Temporary variables.
- Saved machine registers.
- Control link (dynamic link).
- Access link (static link), where required.

### Parameter Passing Methods

| Method | Meaning |
|---|---|
| Call by Value | Copy of the argument value is passed |
| Call by Reference | Reference or address of the argument is passed |

**Important:** The exact activation-record layout and parameter-passing mechanism depend on the programming language and compiler.

---

## 20. Translation of Declarations

Declarations provide information about identifiers, such as:
- Name.
- Data type.
- Scope.
- Memory size.
- Storage location.

The compiler stores this information in the symbol table.

### Example

Source:

```text
int a;
float b;
```

Possible symbol table:

| Identifier | Data Type | Size (Bytes) |
|---|---|---:|
| a | int | 4 |
| b | float | 4 |

The sizes shown are illustrative and depend on the target system.

### Offset Calculation

Suppose:
- `int` requires 4 bytes.
- `char` requires 1 byte.
- `float` requires 4 bytes.

Declarations:

```text
int a;
char b;
float c;
```

A simplified unaligned offset layout:

| Variable | Size | Offset |
|---|---:|---:|
| a | 4 bytes | 0 |
| b | 1 byte | 4 |
| c | 4 bytes | 5 |

Actual compilers may insert padding to satisfy alignment requirements.

**Important:** Declaration translation helps the compiler calculate storage requirements and update symbol-table information.

---

## 21. Translation of Case Statements

A case statement is used for multiway selection.

Example:

```text
switch (x)
{
    case 1:
        y = 10;
        break;

    case 2:
        y = 20;
        break;

    default:
        y = 0;
}
```

It can be translated using chained conditional jumps.

### TAC Using Conditional Jumps

```text
if x == 1 goto L1
if x == 2 goto L2
goto L3

L1:
y = 10
goto L4

L2:
y = 20
goto L4

L3:
y = 0

L4:
```

### Jump Table

For a sufficiently dense set of case values, the compiler may use a jump table.

A jump table stores addresses of different case blocks.

Advantages:
- Can provide efficient multiway branching.
- Avoids checking every case sequentially in suitable situations.

### Difference Between Chained Tests and Jump Table

| Chained Conditional Tests | Jump Table |
|---|---|
| Uses multiple comparisons | Uses indexed address lookup |
| Suitable for sparse or small case sets | Often suitable for dense case values |
| May require several comparisons | Can provide fast dispatch |
| Simple to implement | Requires jump-table storage |

---

## 22. Important Comparison Tables

### SDD vs SDT

| SDD | SDT |
|---|---|
| Semantic rules | Embedded semantic actions |
| Describes attribute computation | Specifies action execution |
| Declarative approach | Translation-oriented approach |

### Parse Tree vs Syntax Tree

| Parse Tree | Syntax Tree |
|---|---|
| Complete grammatical representation | Essential structure |
| More detailed | More compact |
| Includes grammar symbols | Removes unnecessary grammar details |

### Intermediate Code Representations

| Representation | Main Feature |
|---|---|
| Postfix | Operator follows operands |
| Syntax Tree | Tree-based representation |
| DAG | Shares common subexpressions |
| Three-Address Code | Simple instructions with at most three addresses |

### Attribute Definitions

| Type | Attribute Used | Evaluation |
|---|---|---|
| S-Attributed | Synthesized only | Bottom-up |
| L-Attributed | Synthesized and restricted inherited | Left-to-right |

---

## 23. Important Exam Facts for BPSC TRE 4.0

1. Syntax-Directed Definition consists of grammar, attributes and semantic rules.
2. Synthesized attributes are calculated from child nodes.
3. Inherited attributes receive information from parent or sibling nodes.
4. S-attributed definitions use only synthesized attributes.
5. L-attributed definitions allow restricted inherited attributes.
6. Every S-attributed definition is L-attributed.
7. Dependency graphs represent attribute dependencies.
8. A topological order can be used for attribute evaluation.
9. SDT embeds semantic actions in grammar productions.
10. Postfix notation is also called Reverse Polish Notation.
11. In postfix notation, the operator appears after operands.
12. A syntax tree is generally smaller than a parse tree.
13. Three-address code contains at most three addresses per instruction.
14. Quadruples contain four fields.
15. Triples contain three fields.
16. Indirect triples use a separate pointer list.
17. Backpatching fills incomplete jump targets.
18. `makelist()`, `merge()` and `backpatch()` are important backpatching functions.
19. `truelist`, `falselist` and `nextlist` are used in backpatching.
20. Row-major order stores rows continuously.
21. Column-major order stores columns continuously.
22. A procedure call may use an activation record.
23. A jump table is useful for efficient multiway branching.
24. S-attributed definitions are particularly suitable for bottom-up parsing.
25. L-attributed definitions support left-to-right attribute evaluation.

---

## 24. Quick Revision

| Topic | Remember |
|---|---|
| SDD | Grammar + Attributes + Semantic Rules |
| SDT | Grammar + Embedded Semantic Actions |
| Synthesized Attribute | Child to Parent |
| Inherited Attribute | Parent/Sibling to Child |
| S-Attributed | Only Synthesized |
| L-Attributed | Restricted Inherited + Synthesized |
| Dependency Graph | Attribute dependencies |
| Postfix | Operator after operands |
| Prefix | Operator before operands |
| Infix | Operator between operands |
| Parse Tree | Complete grammatical structure |
| Syntax Tree | Compact representation |
| TAC | At most three addresses |
| Quadruple | Four fields |
| Triple | Three fields |
| Indirect Triple | Pointer list + Triples |
| Backpatching | Filling incomplete jump targets |
| Row-Major | Row-wise storage |
| Column-Major | Column-wise storage |
| Activation Record | Procedure-call memory structure |
| Jump Table | Multiway branch implementation |

---

## 25. Most Important Topics for Revision

Give special attention to these topics:

1. Synthesized vs Inherited Attributes.
2. S-Attributed vs L-Attributed Definitions.
3. Syntax-Directed Definition vs Translation Scheme.
4. Postfix Expression Conversion and Evaluation.
5. Parse Tree vs Syntax Tree.
6. Three-Address Code Generation.
7. Quadruples, Triples and Indirect Triples.
8. Translation of Boolean Expressions.
9. Backpatching and its Functions.
10. TAC for If-Else and Loop Statements.
11. Row-Major and Column-Major Address Calculation.
12. Procedure Calls and Activation Records.
13. Translation of Declarations and Case Statements.
---

**The Dheeraj Academy | Learn Concepts, Practice Questions, Achieve Excellence.**
