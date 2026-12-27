**The Dheeraj Academy | Theory of Computation (TOC) | BPSC TRE 4.0**

# Chapter-5: Turing Machines and Recursive Function Theory

## 1. Introduction to Turing Machine

A **Turing Machine (TM)** is a mathematical model of computation introduced by Alan Turing in 1936.

It is more powerful than Finite Automata (FA) and Pushdown Automata (PDA) because it has an unlimited tape (in the standard model) that can be used as memory.

A Turing Machine can:
- Read symbols from its tape.
- Write new symbols on the tape.
- Move its read/write head left or right.
- Change its internal state.
- Accept or reject an input.
- Continue computation indefinitely in some cases.

### 1.1 Components of a Turing Machine

A standard Turing Machine consists of:

1. **Infinite Tape:** Divided into cells. It stores input and intermediate results.
2. **Read/Write Head:** Reads a symbol, writes a symbol and moves left or right.
3. **Finite Control:** Contains the states and controls the machine's operations.
4. **Input:** Initially written on the tape.
5. **Blank Symbol:** Represents an empty tape cell.

<escape> </escape>

### 1.2 Formal Definition

A Turing Machine is generally represented by a seven-tuple:

\[
M=(Q,\Sigma,\Gamma,\delta,q_0,B,F)
\]

Where:

| Component | Meaning |
|---|---|
| \(Q\) | Finite set of states |
| \(\Sigma\) | Input alphabet |
| \(\Gamma\) | Tape alphabet |
| \(\delta\) | Transition function |
| \(q_0\) | Initial state |
| \(B\) | Blank symbol |
| \(F\) | Set of final/accepting states |

**Important conditions:**

- \(\Sigma \subseteq \Gamma\).
- Blank symbol \(B\) is not a member of the input alphabet.
- The tape alphabet contains all input symbols and additional working symbols.
- The machine starts in state \(q_0\).

### 1.3 Transition Function

For a standard deterministic Turing Machine:

\[
\delta:Q\times\Gamma\rightarrow Q\times\Gamma\times\{L,R\}
\]

It means that the machine:

1. Reads the current tape symbol.
2. Changes its state.
3. Writes a new symbol.
4. Moves the head left (L) or right (R).

Some definitions also allow a stay-put movement (S).

**Example:**

\[
\delta(q_0,0)=(q_1,1,R)
\]

Meaning:

- Current state: \(q_0\)
- Read symbol: 0
- New state: \(q_1\)
- Write symbol: 1
- Move head one cell to the right.

### 1.4 Working of a Turing Machine

Suppose the tape contains:

`B 0 1 1 B B ...`

The head reads one symbol at a time. Depending on the transition function, it can modify the symbol, change state and move in either direction.

Unlike a DFA, a Turing Machine can revisit previously processed cells and modify their contents.

---

## 2. Representation of Turing Machines

A Turing Machine can be represented using:

1. Transition table
2. Transition diagram
3. Transition function
4. Instantaneous Description (ID)

### 2.1 Transition Table

A transition table describes the machine's action for each state and tape symbol.

Example:

| Current State | Read Symbol | New State | Write Symbol | Move |
|---|---|---|---|---|
| \(q_0\) | 0 | \(q_1\) | 1 | R |
| \(q_0\) | 1 | \(q_0\) | 1 | R |
| \(q_1\) | 0 | \(q_1\) | 0 | R |
| \(q_1\) | B | \(q_f\) | B | R |

The table is illustrative. It describes the transitions of a machine that changes the first 0 encountered in state \(q_0\), then scans the remaining tape.

### 2.2 Transition Diagram

A transition diagram represents states as circles and transitions as directed arrows.

A transition label is generally written as:

`Read Symbol / Write Symbol, Direction`

Example:

\[
0/1,R
\]

It means read 0, write 1 and move right.

### 2.3 Instantaneous Description (ID)

An **Instantaneous Description (ID)** represents the current configuration of a Turing Machine.

It includes:
- Current tape contents.
- Current state.
- Current head position.

A common notation is:

\[
\alpha q a\beta
\]

Where:
- \(\alpha\) = tape contents to the left of the head.
- \(q\) = current state.
- \(a\) = symbol currently scanned.
- \(\beta\) = tape contents to the right.

**Example:**

\[
001q_1 01
\]

The machine is in state \(q_1\), and the head is scanning the first 0 after the state symbol.

### 2.4 Move Notation

If:

\[
\delta(q,a)=(p,b,R)
\]

Then:

\[
\alpha q a\beta \vdash \alpha b p\beta
\]

If:

\[
\delta(q,a)=(p,b,L)
\]

Then:

\[
\alpha q a\beta \vdash \alpha' p c b\beta
\]

Here, the scanned symbol is replaced by \(b\), and the head moves to the preceding symbol \(c\). The exact notation depends on the chosen ID convention.

The symbol \(\vdash\) represents one computation step.

---

## 3. Language Acceptability of Turing Machines

A Turing Machine can be used to recognize a formal language.

### 3.1 Language Accepted by a Turing Machine

The language accepted by a Turing Machine \(M\) is:

\[
L(M)=\{w\in\Sigma^* \mid M\text{ accepts }w\}
\]

It is the set of all input strings that are accepted by the machine.

### 3.2 Three Possible Outcomes

When a Turing Machine receives an input, three situations are possible:

| Outcome | Meaning |
|---|---|
| Accept | Machine enters an accepting state |
| Reject | Machine enters a rejecting state |
| Loop | Machine continues computation forever without halting |

**Important:** A Turing Machine is not guaranteed to halt on every input.

### 3.3 Turing Machine as a Recognizer

A Turing Machine is called a **recognizer** if:

- It accepts every string belonging to the language.
- For a string not belonging to the language, it may reject or loop forever.

### 3.4 Turing Machine as a Decider

A Turing Machine is called a **decider** if it halts on every possible input.

It:
- Accepts strings belonging to the language.
- Rejects strings not belonging to the language.

**Exam Point:** Every decider is a recognizer, but every recognizer is not necessarily a decider.

---

## 4. Techniques for Turing Machine Construction

Turing Machines can be designed using different techniques to solve computational problems.

### 4.1 Common Construction Techniques

| Technique | Explanation |
|---|---|
| Marking | Replace processed symbols with special symbols |
| Scanning | Move the head across the tape to find a particular symbol |
| Comparing | Compare symbols or groups of symbols |
| Counting | Use tape symbols to represent counting information |
| Shifting | Move tape contents left or right |
| Repeated scanning | Make multiple passes over the input |
| Copying | Create a copy of selected input symbols |

### 4.2 Marking Technique

Marking is one of the most commonly used techniques.

For example:
- Replace processed `0` with `X`.
- Replace processed `1` with `Y`.

This helps the machine identify which symbols have already been processed.

### 4.3 Example: Language \(L=\{0^n1^n\mid n\geq 0\}\)

The language contains strings having an equal number of 0s followed by an equal number of 1s.

Examples:

- \(\epsilon\)
- 01
- 0011
- 000111

**Basic construction idea:**

1. Scan the tape from left to right.
2. Find the first unmarked 0 and replace it with X.
3. Move right and find the first unmarked 1.
4. Replace that 1 with Y.
5. Return to the beginning.
6. Repeat until all 0s are marked.
7. Check whether any unmarked 1 remains.
8. Accept if all symbols are correctly matched; otherwise reject.

**Important:** A Turing Machine can use marking and repeated scanning to compare the number of symbols.

---

## 5. Modifications of Turing Machine

Different variations of Turing Machines have been developed to simplify machine construction.

Most commonly studied variations have the same computational power as the standard Turing Machine.

### 5.1 Multi-Tape Turing Machine

A Multi-Tape Turing Machine contains multiple tapes, and each tape has its own read/write head.

**Features:**
- Multiple tapes are available.
- Each tape has an independent head.
- A single transition can read and write on multiple tapes.
- It can simplify complex computations.

### 5.2 Multi-Track Turing Machine

A Multi-Track Turing Machine has a single tape divided into multiple tracks.

Each tape cell contains a tuple of symbols.

**Example:**

| Track 1 | Track 2 |
|---|---|
| 0 | X |
| 1 | Y |
| 0 | X |

It uses one head to read and write symbols across the tracks.

### 5.3 Multi-Head Turing Machine

A Multi-Head Turing Machine has multiple read/write heads on the same tape.

Each head can access a different tape position.

### 5.4 Non-Deterministic Turing Machine

A Non-Deterministic Turing Machine (NTM) can have multiple possible transitions for a given state and tape symbol.

A string is accepted if at least one computation path accepts it.

**Important:** Nondeterministic and deterministic Turing Machines have equivalent language-recognition power.

### 5.5 Two-Way Infinite Tape Turing Machine

In this model, the tape is infinite in both left and right directions.

It has the same computational power as a standard Turing Machine.

### 5.6 Stay-Put Move

In this variation, the head can remain at its current position instead of moving left or right.

The movement set becomes:

\[
\{L,R,S\}
\]

It does not increase computational power.

### 5.7 Enumerator

An **Enumerator** is a Turing Machine with an output mechanism that prints strings of a language.

It may print the strings in any order and may print a string more than once.

**Important Result:** A language is Turing-recognizable if and only if some enumerator enumerates its strings.

### 5.8 Comparison of Turing Machine Variations

| Variation | Main Feature | Computational Power |
|---|---|---|
| Standard TM | Single tape and head | Standard |
| Multi-Tape TM | Multiple tapes | Equivalent |
| Multi-Track TM | Multiple tracks on one tape | Equivalent |
| Multi-Head TM | Multiple heads | Equivalent |
| Non-Deterministic TM | Multiple possible moves | Equivalent |
| Two-Way Infinite Tape TM | Infinite tape in both directions | Equivalent |
| Stay-Put TM | Head can remain stationary | Equivalent |

**Exam Point:** These variations may change the efficiency or convenience of computation, but they do not change the class of Turing-recognizable languages.

---

## 6. Turing Machine as a Computer of Integer Functions

A Turing Machine can compute functions, not just recognize languages.

A function is represented as:

\[
f:\mathbb{N}^k\rightarrow\mathbb{N}
\]

Where:
- \(\mathbb{N}\) is the set of natural numbers.
- \(k\) represents the number of input arguments.

### 6.1 Computation of a Function

A Turing Machine receives an encoded input and produces an encoded output.

For example:

\[
f(x)=x+1
\]

If the input is 3, the output is 4.

### 6.2 Total and Partial Functions

**Total Function:**

A function is total if it is defined for every input in its domain.

Example:

\[
f(x)=x+1
\]

**Partial Function:**

A function is partial if it is not defined for some inputs.

A Turing Machine computing a partial function may fail to halt for inputs where the function is undefined.

### 6.3 Example: Addition

Consider:

\[
f(x,y)=x+y
\]

For unary representation:

- 2 is represented as `11`.
- 3 is represented as `111`.
- 2 + 3 = 5 is represented as `11111`.

A Turing Machine can combine the unary representations and produce the result.

### 6.4 Important Points

- A Turing Machine can compute arithmetic functions.
- It can perform addition, multiplication and other computable operations.
- A total computable function has a machine that halts on every valid input.
- A partial computable function may have inputs for which computation does not halt.

---

## 7. Universal Turing Machine (UTM)

A **Universal Turing Machine** is a Turing Machine that can simulate any other Turing Machine.

It takes two inputs:

1. Encoding of a Turing Machine \(M\).
2. Encoding of an input string \(w\).

It simulates the execution of \(M\) on \(w\).

### 7.1 Formal Representation

\[
U(\langle M,w\rangle)
\]

Where:
- \(U\) = Universal Turing Machine.
- \(\langle M,w\rangle\) = encoded description of machine M and input w.

### 7.2 Working

1. Receive the encoded description of a machine.
2. Receive the encoded input string.
3. Interpret the machine's transition rules.
4. Simulate its computation.
5. Accept, reject or continue according to the simulated machine.

### 7.3 Importance of UTM

- It provides the theoretical foundation of general-purpose computers.
- It demonstrates the idea of programmable computation.
- One machine can simulate many different machines.
- It is an important concept in computability theory.

**Exam Point:** A Universal Turing Machine is a general-purpose simulator. It does not necessarily perform computations faster than the machine being simulated.

---

## 8. Linear Bounded Automata (LBA)

A **Linear Bounded Automaton (LBA)** is a restricted form of Turing Machine in which the usable tape space is bounded by a linear function of the input length.

The tape space is limited to:

\[
O(n)
\]

Where \(n\) is the input length.

### 8.1 Characteristics of LBA

- It is a restricted Turing Machine.
- Its tape space is limited.
- It cannot use an unrestricted amount of tape.
- It is more powerful than a PDA.
- It recognizes Context-Sensitive Languages (CSL) in the standard nondeterministic LBA model.

### 8.2 LBA and Context-Sensitive Languages

An important relationship is:

\[
\text{Nondeterministic LBA}\equiv\text{Context-Sensitive Languages}
\]

In complexity theory:

\[
NSPACE(n)=CSL
\]

### 8.3 Difference Between LBA and Turing Machine

| Basis | LBA | Standard TM |
|---|---|---|
| Tape | Linearly bounded | Unbounded |
| Memory | \(O(n)\) tape space | No fixed linear space bound |
| Power | Recognizes CSL in the nondeterministic model | Recognizes RE languages |
| Restriction | Tape usage is limited | No such linear tape restriction |
| Model | Restricted TM | General computational model |

**Important:** Do not confuse an LBA with a standard Turing Machine. An LBA has a restricted tape, while a standard Turing Machine has an unbounded tape.

---

## 9. Church-Turing Thesis

The **Church-Turing Thesis** states that:

"Any function that can be computed by an effective algorithm can also be computed by a Turing Machine."

In simple words, anything that can be calculated by a well-defined mechanical procedure can be computed by a Turing Machine.

### 9.1 Main Ideas

- It connects the informal idea of an algorithm with the formal Turing Machine model.
- It defines the widely accepted mathematical model of effective computation.
- Different computational models have been shown to have equivalent computational power.

### 9.2 Equivalent Models

The following models have equivalent computability power:

1. Turing Machines.
2. Lambda Calculus.
3. General Recursive Functions.
4. Other equivalent formal models of computation.

### 9.3 Is Church-Turing Thesis a Theorem?

**No.**

It is a thesis, not a mathematical theorem.

**Reason:** The term "effectively computable" is an informal concept. Therefore, the statement cannot be proved as a conventional mathematical theorem.

### 9.4 Extended Church-Turing Thesis

The extended version concerns the efficiency of computation and relates efficient computation to certain computational models.

For basic TOC examinations, the original Church-Turing Thesis is more important.

---

## 10. Recursive and Recursively Enumerable Languages

These are two important classes of languages in computability theory.

### 10.1 Recursive Language

A language is called **Recursive** or **Decidable** if there exists a Turing Machine that halts on every input.

It:
- Accepts every string belonging to the language.
- Rejects every string not belonging to the language.
- Always halts.

### 10.2 Recursively Enumerable Language

A language is called **Recursively Enumerable (RE)** or **Turing-Recognizable** if there exists a Turing Machine that accepts every string belonging to the language.

For strings not belonging to the language, the machine may:
- Reject, or
- Run forever.

### 10.3 Difference Between Recursive and RE Languages

| Basis | Recursive Language | Recursively Enumerable Language |
|---|---|---|
| Also called | Decidable | Turing-recognizable |
| Machine | Decider | Recognizer |
| Member string | Accepts and halts | Accepts and halts |
| Non-member string | Rejects and halts | May reject or loop |
| Always halts? | Yes | Not necessarily |
| Decision possible? | Yes | Not necessarily |

### 10.4 Relationship Between Recursive and RE Languages

\[
\text{Recursive}\subseteq\text{RE}
\]

Every recursive language is recursively enumerable.

However:

\[
\text{RE}\nsubseteq\text{Recursive}
\]

Not every recursively enumerable language is recursive.

### 10.5 Important Properties

**Property 1:**

The complement of a recursive language is also recursive.

If \(L\) is recursive, then:

\[
\overline{L}\text{ is recursive}
\]

**Property 2:**

A language is recursive if and only if both the language and its complement are recursively enumerable.

\[
L\text{ is recursive}
\iff
L\in RE\text{ and }\overline L\in RE
\]

**Property 3:**

Recursive languages are closed under:
- Union
- Intersection
- Complement
- Difference
- Concatenation
- Kleene Star

**Property 4:**

RE languages are closed under:
- Union
- Intersection
- Concatenation
- Kleene Star
- Homomorphism
- Inverse homomorphism

RE languages are not closed under complement in general.

### 10.6 Important Relationship Diagram

\[
\boxed{\text{Recursive}\subsetneq\text{RE}}
\]

There are recursively enumerable languages that are not recursive.

---

## 11. Halting Problem

The **Halting Problem** asks whether a given Turing Machine will eventually halt on a particular input.

In simple words:

"Given a program and its input, can we always determine whether the program will stop or run forever?"

### 11.1 Formal Representation

The halting problem language is:

\[
HALT_{TM}=
\{\langle M,w\rangle\mid M\text{ halts on input }w\}
\]

Where:
- \(M\) = Turing Machine.
- \(w\) = Input string.

### 11.2 Is the Halting Problem Decidable?

**No. The Halting Problem is undecidable.**

There is no Turing Machine that can correctly determine for every possible pair \(\langle M,w\rangle\) whether M halts on w and always halt with an answer.

### 11.3 Basic Idea of Undecidability Proof

The proof uses contradiction and self-reference.

Assume that a machine \(H\) can decide whether any machine \(M\) halts on input \(w\).

Now construct another machine \(D\) that behaves oppositely to the prediction made by \(H\) when given its own description.

- If H predicts that D halts, D loops forever.
- If H predicts that D loops, D halts.

This creates a contradiction when D is run on its own description.

Therefore, the assumed decider cannot exist.

### 11.4 Important Properties

| Property | Halting Problem |
|---|---|
| Decidable? | No |
| Recursive? | No |
| Recursively Enumerable? | Yes |
| Recognizable? | Yes |
| Complement RE? | No |

**Why is it RE?**

A machine can simulate M on input w:
- If M halts, accept.
- If M never halts, the simulation continues forever.

Therefore, the Halting Problem is recognizable but undecidable.

### 11.5 Acceptance Problem vs Halting Problem

| Acceptance Problem | Halting Problem |
|---|---|
| Checks whether M accepts w | Checks whether M halts on w |
| \(A_{TM}\) | \(HALT_{TM}\) |
| Undecidable | Undecidable |
| RE | RE |
| May reject or loop for non-members | May reject or loop for non-members |

**Important:** A machine may halt by either accepting or rejecting. Therefore, acceptance and halting are not the same problem.

---

## 12. Post's Correspondence Problem (PCP)

The **Post's Correspondence Problem (PCP)** is an important undecidable problem in Theory of Computation.

It was introduced by Emil Post.

### 12.1 Basic Idea

PCP consists of a collection of domino-like tiles.

Each tile contains:
- A top string.
- A bottom string.

The objective is to find a non-empty sequence of tile indices such that the concatenation of top strings equals the concatenation of bottom strings.

### 12.2 Example

Consider the following tiles:

| Tile | Top | Bottom |
|---|---|---|
| 1 | a | ab |
| 2 | ba | a |

Choose the sequence:

\[
(1,2)
\]

Top concatenation:

\[
a+ba=aba
\]

Bottom concatenation:

\[
ab+a=aba
\]

Since both concatenations are equal, this PCP instance has a solution.

### 12.3 Formal Definition

Given a collection of pairs:

\[
(x_1,y_1),(x_2,y_2),\ldots,(x_n,y_n)
\]

Find a non-empty sequence of indices:

\[
i_1,i_2,\ldots,i_k
\]

Such that:

\[
x_{i_1}x_{i_2}\cdots x_{i_k}
=
y_{i_1}y_{i_2}\cdots y_{i_k}
\]

The same index can be used more than once.

### 12.4 Important Properties of PCP

- PCP is undecidable.
- Repetition of tile indices is allowed.
- The sequence must be non-empty.
- The top and bottom concatenations must be exactly equal.
- A solution may use one or multiple tiles.

### 12.5 Modified PCP (MPCP)

In **Modified Post's Correspondence Problem (MPCP)**, the solution must begin with the first tile.

| PCP | Modified PCP |
|---|---|
| Any tile may be selected first | First tile must be selected first |
| Repetition is allowed | Repetition is allowed |
| Undecidable | Undecidable |

### 12.6 Decidability of PCP

PCP is undecidable.

However, it is recognizable (RE) because we can enumerate all possible non-empty sequences of indices and check whether any sequence produces equal concatenations.

If a solution exists, this process eventually finds it. If no solution exists, the process may continue forever.

---

## 13. Introduction to Recursive Function Theory

Recursive Function Theory studies functions that can be defined using mathematical rules and computed by formal computational models.

It is closely related to computability theory.

Two important classes are:

1. Primitive Recursive Functions.
2. General Recursive Functions (also called μ-recursive functions in the standard terminology).

### 13.1 Primitive Recursive Functions

Primitive Recursive Functions are built using basic initial functions and a limited set of construction rules.

They are always total functions.

### 13.2 Initial Functions

There are three basic initial functions.

**1. Zero Function**

\[
Z(x)=0
\]

It always returns zero.

**2. Successor Function**

\[
S(x)=x+1
\]

It returns the next natural number.

**3. Projection Function**

\[
P_i^n(x_1,x_2,\ldots,x_n)=x_i
\]

It returns the ith argument from n arguments.

### 13.3 Construction Rules

Primitive recursive functions are generated using:

1. Composition.
2. Primitive Recursion.

**Composition:**

A new function can be constructed by combining existing functions.

Example:

\[
f(x)=g(h(x))
\]

**Primitive Recursion:**

A function can be defined using a base case and a recursive rule.

\[
f(0,\vec{x})=g(\vec{x})
\]

\[
f(n+1,\vec{x})=h(n,f(n,\vec{x}),\vec{x})
\]

### 13.4 Examples of Primitive Recursive Functions

- Addition
- Multiplication
- Exponentiation
- Factorial
- Constant functions
- Many common arithmetic functions

### 13.5 General Recursive Functions

General Recursive Functions extend primitive recursive functions by allowing the **unbounded minimization operator**, also called the μ-operator.

It searches for the smallest value satisfying a condition.

\[
\mu y[P(x,y)]
\]

It returns the smallest y for which the predicate \(P(x,y)\) is true, if such a value exists and the search terminates.

If no such value is found, the computation may continue forever.

### 13.6 Primitive Recursive vs General Recursive Functions

| Basis | Primitive Recursive | General Recursive / μ-Recursive |
|---|---|---|
| Basic functions | Zero, successor, projection | Includes primitive recursive functions |
| Construction | Composition and primitive recursion | Also includes minimization |
| Totality | Always total | May be partial |
| Computational power | Less expressive | More expressive |
| Example | Addition, multiplication, factorial | General computable functions, including partial ones |

### 13.7 Ackermann Function

The **Ackermann Function** is a famous example of a total computable function that is not primitive recursive.

It demonstrates that primitive recursive functions do not include every total computable function.

**Important:**

\[
\text{Primitive Recursive}
\subsetneq
\text{Total Computable Functions}
\]

General recursive functions, when understood as partial μ-recursive functions, correspond to partial computable functions.

### 13.8 Total and Partial Computable Functions

| Total Computable Function | Partial Computable Function |
|---|---|
| Defined for every input | May be undefined for some inputs |
| Computation halts for every valid input | Computation may not halt for some inputs |
| Always returns an output | May fail to produce an output |

---

## 14. Important Comparison Tables

### 14.1 DFA vs PDA vs Turing Machine

| Basis | DFA | PDA | Turing Machine |
|---|---|---|---|
| Memory | Finite states | Stack | Tape |
| Memory capacity | Finite | Unbounded stack | Unbounded tape |
| Input processing | Generally one-way | Generally one-way | Can move left and right |
| Language class | Regular | Context-Free | Recursively Enumerable |
| Computational power | Lowest | Higher than DFA | Most powerful of these three |

### 14.2 PDA vs LBA vs Turing Machine

| Basis | PDA | LBA | Turing Machine |
|---|---|---|---|
| Memory | Stack | Linearly bounded tape | Unbounded tape |
| Language class | CFL | CSL (nondeterministic LBA) | RE |
| Tape restriction | Not applicable | Linear bound | No fixed linear bound |
| Computational power | Lower | Higher than PDA | General model |

### 14.3 Recursive vs RE Languages

| Recursive | RE |
|---|---|
| Always halts | May not halt |
| Decidable | Recognizable |
| Complement is recursive | Complement may not be RE |
| Subset of RE | Includes recursive languages and some non-recursive languages |

### 14.4 Decidable vs Undecidable Problems

| Decidable Problem | Undecidable Problem |
|---|---|
| A machine exists that always halts with the correct answer | No such machine exists for all inputs |
| Membership can be decided | General membership decision cannot always be made |
| Example: Membership for a DFA | Example: Halting Problem |

### 14.5 Primitive Recursive vs General Recursive

| Primitive Recursive | General Recursive |
|---|---|
| Uses composition and primitive recursion | Also uses minimization |
| Always total | May be partial |
| Does not include Ackermann function | Includes Ackermann function |
| Strictly less expressive | Corresponds to partial computable functions |

---

## 15. Important Formulas and Concepts for BPSC TRE

| Topic | Important Result |
|---|---|
| Turing Machine | \(M=(Q,\Sigma,\Gamma,\delta,q_0,B,F)\) |
| Transition Function | \(\delta:Q\times\Gamma\rightarrow Q\times\Gamma\times\{L,R\}\) |
| Accepted Language | \(L(M)=\{w\mid M\text{ accepts }w\}\) |
| Recursive Language | TM halts on every input |
| RE Language | TM accepts members; may loop on non-members |
| Relationship | Recursive \(\subsetneq\) RE |
| Recursive Complement | Complement of recursive language is recursive |
| RE Characterization | L is recursive iff L and its complement are RE |
| Halting Problem | Undecidable and RE |
| Complement of Halting Problem | Not RE |
| PCP | Undecidable |
| Modified PCP | Undecidable |
| LBA | Recognizes CSL in the nondeterministic model |
| Universal TM | Simulates any encoded TM |
| Church-Turing Thesis | Effective computation can be performed by a TM |
| Primitive Recursive | Always total |
| Ackermann Function | Total computable but not primitive recursive |

---

## 16. Most Important Topics for Exam Revision

Focus especially on the following topics for BPSC TRE 4.0 PGT Computer Science:

1. Formal definition and components of Turing Machine.
2. Transition function and Instantaneous Description (ID).
3. Language accepted by a Turing Machine.
4. Recognizer vs Decider.
5. Modifications of Turing Machine.
6. Universal Turing Machine.
7. Linear Bounded Automata and Context-Sensitive Languages.
8. Church-Turing Thesis.
9. Recursive vs Recursively Enumerable Languages.
10. Closure properties of recursive and RE languages.
11. Halting Problem and its undecidability.
12. Acceptance Problem vs Halting Problem.
13. Post's Correspondence Problem (PCP) and Modified PCP.
14. Primitive Recursive and General Recursive Functions.
15. Ackermann Function.

---

## 17. Quick Revision

- A Turing Machine is a mathematical model of computation.
- It consists of a tape, read/write head and finite control.
- A standard TM can read, write and move its head in both directions.
- An Instantaneous Description represents the current configuration of a TM.
- A recognizer may loop on non-member strings.
- A decider always halts.
- Multi-tape, multi-track and nondeterministic Turing Machines have equivalent computational power to the standard TM.
- A Universal Turing Machine simulates other Turing Machines.
- LBA is a restricted TM with linearly bounded tape.
- Nondeterministic LBA recognizes Context-Sensitive Languages.
- Church-Turing Thesis is not a mathematical theorem.
- Recursive languages are decidable.
- RE languages are recognizable.
- Every recursive language is RE, but not every RE language is recursive.
- The Halting Problem is undecidable but recognizable.
- PCP and Modified PCP are undecidable.
- Primitive Recursive Functions are always total.
- Ackermann Function is total computable but not primitive recursive.
- General μ-recursive functions correspond to partial computable functions.

---

**The Dheeraj Academy | Learn Concepts. Practice Questions. Achieve Excellence.**
