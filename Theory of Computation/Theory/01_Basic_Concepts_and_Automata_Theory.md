**The Dheeraj Academy | Theory of Computation (TOC) | BPSC TRE 4.0**

# Chapter 1: Basic Concepts and Automata Theory

## 1. Introduction to Theory of Computation

### 1.1 What is Theory of Computation?

Theory of Computation (TOC) is a branch of Computer Science that studies the mathematical foundations of computation.

It deals with:
- What problems can be solved by computers.
- How problems can be solved using computational models.
- How much time and memory are required to solve problems.
- What limitations exist in computation.

TOC mainly studies three important areas:

1. **Automata Theory:** Studies abstract machines and their computational capabilities.
2. **Computability Theory:** Studies which problems can or cannot be solved by algorithms.
3. **Complexity Theory:** Studies the resources, such as time and space, required to solve computational problems.

### 1.2 Three Major Areas of TOC

| Area | Main Focus | Example |
|---|---|---|
| Automata Theory | Mathematical models of computation | DFA, NFA, PDA |
| Computability Theory | Solvability of computational problems | Halting Problem |
| Complexity Theory | Time and space requirements | P, NP, NP-Complete |

**Important Exam Facts:**
- TOC provides the mathematical foundation of Computer Science.
- Automata Theory deals with abstract machines.
- Computability Theory studies decidability.
- Complexity Theory studies computational resources.

## 2. Basic Terminologies

Before studying finite automata, it is important to understand the basic terms used in Theory of Computation.

### 2.1 Symbol

A Symbol is a single, indivisible element of an alphabet.

Examples:
- `a`
- `b`
- `0`
- `1`

A symbol is the smallest building block used to construct strings.

### 2.2 Alphabet

An Alphabet is a finite, non-empty set of symbols.

It is generally represented by the Greek letter Sigma (Σ).

Examples:

\[
\Sigma = \{0,1\}
\]

\[
\Sigma = \{a,b,c\}
\]

\[
\Sigma = \{0,1,2,3,4,5,6,7,8,9\}
\]

**Important Properties:**
- An alphabet must be finite.
- An alphabet must be non-empty.
- Symbols in an alphabet are distinct elements.
- An alphabet is generally represented by Σ.

### 2.3 String

A String is a finite sequence of symbols taken from an alphabet.

Examples:

If:

\[
\Sigma = \{0,1\}
\]

Then possible strings are:

- `0`
- `1`
- `00`
- `01`
- `10`
- `11`
- `101`
- `1101`

A string is generally represented by lowercase letters such as w, x, y, or z.

### 2.4 Length of a String

The length of a string is the total number of symbols present in that string.

It is represented by:

\[
|w|
\]

Examples:

| String | Length |
|---|---:|
| `a` | 1 |
| `ab` | 2 |
| `abc` | 3 |
| `10101` | 5 |
| `ε` | 0 |

For example:

\[
w = 1011
\]

\[
|w| = 4
\]

### 2.5 Empty String (ε)

An Empty String is a string that contains no symbols.

It is represented by:

\[
\epsilon
\]

Properties:
- Length of the empty string is zero.
- It is not the same as an empty language.
- It belongs to every language that explicitly contains it.
- It acts as the identity element for string concatenation.

\[
|\epsilon|=0
\]

Example:

\[
a\epsilon = \epsilon a = a
\]

### 2.6 Empty Language (∅)

An Empty Language is a language that contains no strings.

It is represented by:

\[
\emptyset
\]

Example:

\[
L = \emptyset
\]

It contains zero strings.

**Important Difference:**

| Empty String (ε) | Empty Language (∅) |
|---|---|
| A string containing no symbols | A language containing no strings |
| Length is zero | Contains zero elements |
| It is one string | It is a set with no elements |
| `{ε}` contains one string | `∅` contains no strings |

**Very Important Exam Point:**

\[
\epsilon \neq \emptyset
\]

\[
|\epsilon|=0
\]

\[
|\emptyset|=0
\]

The length of a string and the number of elements in a language are different concepts.

### 2.7 Concatenation of Strings

Concatenation is the operation of joining two strings to form a new string.

If:

\[
x = ab,\quad y = cd
\]

Then:

\[
xy = abcd
\]

Properties:

**1. Associative Property**

\[
(xy)z=x(yz)
\]

**2. Identity Property**

\[
x\epsilon=\epsilon x=x
\]

**3. Non-Commutative Property**

Generally:

\[
xy\neq yx
\]

Example:

\[
ab\neq ba
\]

**4. Length Property**

\[
|xy|=|x|+|y|
\]

### 2.8 Prefix of a String

A Prefix is a substring that appears at the beginning of a string.

For:

\[
w=abcd
\]

Prefixes are:

\[
\epsilon,\ a,\ ab,\ abc,\ abcd
\]

### 2.9 Suffix of a String

A Suffix is a substring that appears at the end of a string.

For:

\[
w=abcd
\]

Suffixes are:

\[
\epsilon,\ d,\ cd,\ bcd,\ abcd
\]

### 2.10 Substring

A Substring is a sequence of consecutive symbols appearing within a string.

For:

\[
w=abcd
\]

Examples of substrings:

- `a`
- `b`
- `ab`
- `bc`
- `cd`
- `abc`
- `bcd`

### 2.11 Reverse of a String

The reverse of a string is obtained by writing its symbols in the opposite order.

It is represented by:

\[
w^R
\]

Example:

\[
w=abcd
\]

\[
w^R=dcba
\]

For the empty string:

\[
\epsilon^R=\epsilon
\]

## 3. Power of an Alphabet

The power of an alphabet represents the set of all strings of a particular length formed using its symbols.

If:

\[
\Sigma=\{0,1\}
\]

Then:

### 3.1 Zero Power

\[
\Sigma^0=\{\epsilon\}
\]

It contains only the empty string.

### 3.2 First Power

\[
\Sigma^1=\{0,1\}
\]

It contains all strings of length 1.

### 3.3 Second Power

\[
\Sigma^2=\{00,01,10,11\}
\]

It contains all strings of length 2.

### 3.4 Third Power

\[
\Sigma^3=\{000,001,010,011,100,101,110,111\}
\]

It contains all strings of length 3.

### 3.5 General Formula

If an alphabet contains n symbols, then the number of strings of length k is:

\[
|\Sigma^k|=n^k
\]

For example, if:

\[
\Sigma=\{a,b,c\}
\]

Then:

\[
|\Sigma^3|=3^3=27
\]

**Important Exam Facts:**

- \(\Sigma^0=\{\epsilon\}\)
- \(\Sigma^1=\Sigma\)
- If \(|\Sigma|=n\), then \(|\Sigma^k|=n^k\).
- The number of strings of length k over a binary alphabet is \(2^k\).

## 4. Kleene Star and Positive Closure

### 4.1 Kleene Star (Σ*)

Kleene Star represents the set of all possible finite strings, including the empty string, that can be formed using an alphabet.

It is represented by:

\[
\Sigma^*
\]

If:

\[
\Sigma=\{a,b\}
\]

Then:

\[
\Sigma^*=
\{\epsilon,a,b,aa,ab,ba,bb,aaa,\ldots\}
\]

Properties:
- Includes the empty string.
- Contains strings of every finite length.
- Contains infinitely many strings if the alphabet is non-empty.

### 4.2 Positive Closure (Σ+)

Positive Closure represents the set of all non-empty finite strings that can be formed using an alphabet.

It is represented by:

\[
\Sigma^+
\]

If:

\[
\Sigma=\{a,b\}
\]

Then:

\[
\Sigma^+=\{a,b,aa,ab,ba,bb,aaa,\ldots\}
\]

It does not contain the empty string.

### 4.3 Relationship Between Kleene Star and Positive Closure

\[
\Sigma^*=\Sigma^+\cup\{\epsilon\}
\]

\[
\Sigma^+=\Sigma^*-\{\epsilon\}
\]

### 4.4 Kleene Star vs Positive Closure

| Kleene Star (Σ*) | Positive Closure (Σ+) |
|---|---|
| Includes empty string | Does not include empty string |
| Zero or more symbols | One or more symbols |
| Includes strings of length 0 | Contains only strings of length 1 or more |
| \(\Sigma^*=\Sigma^+\cup\{\epsilon\}\) | \(\Sigma^+=\Sigma^*-\{\epsilon\}\) |

**Important Exam Point:** For every non-empty alphabet, both Σ* and Σ+ contain infinitely many strings.

## 5. Formal Languages

### 5.1 Definition

A Formal Language is a set of strings formed using an alphabet.

If:

\[
\Sigma=\{0,1\}
\]

Then one possible language is:

\[
L=\{0,01,101,111\}
\]

Another possible language is:

\[
L=\{w\mid w\text{ contains an even number of 0s}\}
\]

A language can contain:
- No strings.
- A finite number of strings.
- An infinite number of strings.

### 5.2 Types of Languages

**1. Empty Language**

\[
L=\emptyset
\]

Contains no strings.

**2. Finite Language**

A language containing a finite number of strings.

Example:

\[
L=\{a,ab,abc\}
\]

**3. Infinite Language**

A language containing infinitely many strings.

Example:

\[
L=\{a,aa,aaa,aaaa,\ldots\}
\]

**4. Universal Language over an Alphabet**

The language containing all possible strings over an alphabet is:

\[
L=\Sigma^*
\]

### 5.3 Language Operations

Let:

\[
L_1=\{a,b\}
\]

\[
L_2=\{b,c\}
\]

**1. Union**

Union contains strings belonging to either language or both.

\[
L_1\cup L_2=\{a,b,c\}
\]

**2. Intersection**

Intersection contains strings common to both languages.

\[
L_1\cap L_2=\{b\}
\]

**3. Difference**

Difference contains strings belonging to the first language but not the second.

\[
L_1-L_2=\{a\}
\]

**4. Concatenation**

Concatenation combines every string of the first language with every string of the second language.

\[
L_1L_2=\{ab,ac,bb,bc\}
\]

**5. Kleene Star**

\[
L^*=\bigcup_{i=0}^{\infty}L^i
\]

It includes the empty string.

**6. Complement**

If L is a language over Σ, its complement is:

\[
\overline{L}=\Sigma^*-L
\]

It contains all strings over Σ that are not in L.

## 6. Introduction to Automata

### 6.1 What is Automata?

An Automaton is an abstract mathematical machine that reads input symbols and changes its state according to predefined transition rules.

It is used to recognize or accept languages.

The word Automata is the plural of Automaton.

### 6.2 Basic Components of an Automaton

A finite automaton generally contains:

1. A finite set of states.
2. An input alphabet.
3. A transition function.
4. An initial state.
5. A set of final or accepting states.

### 6.3 Types of Automata

| Automaton | Full Name / Description | Language Class |
|---|---|---|
| FA | Finite Automaton | Regular Language |
| PDA | Pushdown Automaton | Context-Free Language |
| LBA | Linear Bounded Automaton | Context-Sensitive Language |
| TM | Turing Machine | Recursively Enumerable Language |

**Important Exam Fact:** Finite Automata are used to recognize Regular Languages.

## 7. Deterministic Finite Automaton (DFA)

### 7.1 Introduction

A Deterministic Finite Automaton (DFA) is a finite-state machine in which exactly one transition exists for every state and every input symbol.

It means that for a given current state and input symbol, the next state is uniquely determined.

### 7.2 Formal Definition of DFA

A DFA is represented by a five-tuple:

\[
M=(Q,\Sigma,\delta,q_0,F)
\]

Where:

| Symbol | Meaning |
|---|---|
| Q | Finite set of states |
| Σ | Input alphabet |
| δ | Transition function |
| \(q_0\) | Initial state |
| F | Set of final or accepting states |

The transition function of a DFA is:

\[
\delta:Q\times\Sigma\rightarrow Q
\]

It means that for every state and input symbol, exactly one next state is defined.

### 7.3 Characteristics of DFA

1. It has a finite number of states.
2. It has exactly one initial state.
3. It may have zero or more final states.
4. It has exactly one transition for each state-input pair.
5. It does not allow ε-transitions.
6. It does not allow multiple choices for the same state and input symbol.
7. It recognizes Regular Languages.

### 7.4 Example of DFA

Construct a DFA over:

\[
\Sigma=\{0,1\}
\]

The DFA should accept all strings ending with `1`.

Define:

\[
Q=\{q_0,q_1\}
\]

\[
\Sigma=\{0,1\}
\]

Initial state:

\[
q_0
\]

Final state:

\[
F=\{q_1\}
\]

Transition function:

| Current State | Input 0 | Input 1 |
|---|---|---|
| → q0 | q0 | q1 |
| * q1 | q0 | q1 |

Here:
- q0 is the initial state.
- q1 is the final state.
- `→` indicates the initial state.
- `*` indicates a final state.

### 7.5 State Diagram of DFA

```text
                 1
            +---------+
            |         v
        --> q0 -----> ((q1))
             ^         |
             |         |
             +---------+
                 0

       q0 --0--> q0
       q0 --1--> q1
       q1 --0--> q0
       q1 --1--> q1
```

The machine accepts a string if its last symbol is `1`.

Examples:

| Input String | Result | Reason |
|---|---|---|
| `1` | Accepted | Ends with 1 |
| `01` | Accepted | Ends with 1 |
| `101` | Accepted | Ends with 1 |
| `11` | Accepted | Ends with 1 |
| `0` | Rejected | Ends with 0 |
| `10` | Rejected | Ends with 0 |
| `1100` | Rejected | Ends with 0 |
| `ε` | Rejected | Does not end with 1 |

## 8. Representation of Finite Automata

A Finite Automaton can be represented in different ways.

### 8.1 Transition Diagram

A Transition Diagram is a directed graph representing states and transitions.

Components:
- Circles represent states.
- Directed arrows represent transitions.
- An arrow entering a state from nowhere indicates the initial state.
- Double circles represent final states.
- Labels on arrows represent input symbols.

### 8.2 Transition Table

A Transition Table represents transitions in tabular form.

Rows represent current states, while columns represent input symbols.

Example:

| State | 0 | 1 |
|---|---|---|
| → q0 | q0 | q1 |
| * q1 | q0 | q1 |

### 8.3 Mathematical Representation

A DFA can also be represented using the five-tuple:

\[
M=(Q,\Sigma,\delta,q_0,F)
\]

### 8.4 Comparison of Representations

| Representation | Description |
|---|---|
| Transition Diagram | Graphical representation |
| Transition Table | Tabular representation |
| Mathematical Representation | Five-tuple representation |

## 9. Acceptability of a String by DFA

### 9.1 Extended Transition Function

The transition function δ processes one input symbol at a time.

To process a complete string, an extended transition function is used.

It is represented by:

\[
\delta^*
\]

For a DFA:

\[
\delta^*:Q\times\Sigma^*\rightarrow Q
\]

It gives the final state reached after processing an entire string.

### 9.2 Recursive Definition

For an empty string:

\[
\delta^*(q,\epsilon)=q
\]

For a string \(w\) followed by a symbol \(a\):

\[
\delta^*(q,wa)=\delta(\delta^*(q,w),a)
\]

### 9.3 Acceptability Condition

A string w is accepted by a DFA if the machine reaches a final state after reading the complete string.

Mathematically:

\[
\delta^*(q_0,w)\in F
\]

If:

\[
\delta^*(q_0,w)\notin F
\]

Then the string is rejected.

### 9.4 Example

Consider the DFA that accepts strings ending with 1.

Input:

\[
w=1011
\]

Processing:

| Step | Input Read | Current State |
|---|---|---|
| Start | ε | q0 |
| 1 | 1 | q1 |
| 2 | 0 | q0 |
| 3 | 1 | q1 |
| 4 | 1 | q1 |

Final state:

\[
q_1
\]

Since q1 is a final state:

**String 1011 is Accepted.**

### 9.5 Language Accepted by DFA

The language accepted by a DFA is the set of all strings accepted by that DFA.

It is represented by:

\[
L(M)=\{w\in\Sigma^*\mid\delta^*(q_0,w)\in F\}
\]

**Important Exam Point:** A DFA accepts a string if the final state reached after consuming the complete input belongs to F.

## 10. Non-Deterministic Finite Automaton (NFA)

### 10.1 Introduction

A Non-Deterministic Finite Automaton (NFA) is a finite-state machine in which a state and input symbol may have zero, one, or multiple possible next states.

Unlike a DFA, an NFA can have multiple possible computation paths for the same input string.

### 10.2 Formal Definition of NFA

An NFA is represented by a five-tuple:

\[
M=(Q,\Sigma,\delta,q_0,F)
\]

Where:

| Symbol | Meaning |
|---|---|
| Q | Finite set of states |
| Σ | Input alphabet |
| δ | Transition function |
| \(q_0\) | Initial state |
| F | Set of final states |

For an NFA without ε-transitions, the transition function is:

\[
\delta:Q\times\Sigma\rightarrow 2^Q
\]

Where \(2^Q\) represents the power set of Q.

The transition function returns a set of possible next states.

### 10.3 Characteristics of NFA

1. It has a finite set of states.
2. It has exactly one initial state in the standard model.
3. It may have multiple final states.
4. It may have zero, one, or multiple transitions for a state-input pair.
5. It may have no transition for a particular state-input pair.
6. It may have multiple computation paths.
7. A string is accepted if at least one possible path ends in a final state after consuming the complete input.
8. It recognizes Regular Languages.

### 10.4 Example of NFA

Construct an NFA over:

\[
\Sigma=\{0,1\}
\]

The NFA accepts strings containing `01` as a substring.

States:

\[
Q=\{q_0,q_1,q_2\}
\]

Initial state:

\[
q_0
\]

Final state:

\[
F=\{q_2\}
\]

Transition Table:

| State | 0 | 1 |
|---|---|---|
| → q0 | {q0, q1} | {q0} |
| q1 | ∅ | {q2} |
| * q2 | {q2} | {q2} |

Explanation:

- q0 searches for the beginning of the pattern `01`.
- On reading 0, it can remain in q0 or move to q1.
- q1 expects 1.
- On reading 1 from q1, it moves to q2.
- q2 is the final state and remains final for further input.

Examples:

| Input | Result |
|---|---|
| `01` | Accepted |
| `101` | Accepted |
| `0010` | Accepted |
| `1101` | Accepted |
| `000` | Rejected |
| `111` | Rejected |

**Important:** In an NFA, acceptance requires at least one successful path, not all possible paths.

## 11. Difference Between DFA and NFA

| DFA | NFA |
|---|---|
| Deterministic Finite Automaton | Non-Deterministic Finite Automaton |
| Exactly one next state for each state-input pair | Zero, one, or multiple next states |
| Transition function returns one state | Transition function returns a set of states |
| No ε-transitions | Basic NFA without ε-transitions has no ε-transitions |
| One computation path for a given input | Multiple possible computation paths |
| Acceptance depends on the unique computation path | Accepted if at least one path reaches a final state |
| Generally easier to implement directly | Often convenient for construction and design |
| Recognizes Regular Languages | Recognizes Regular Languages |

**Very Important Exam Fact:**

\[
\boxed{\text{DFA and NFA have equal computational power}}
\]

Both recognize exactly the class of Regular Languages.

## 12. Equivalence of DFA and NFA

### 12.1 Introduction

DFA and NFA are equivalent in terms of language recognition.

This means that for every NFA, an equivalent DFA can be constructed that accepts exactly the same language.

Similarly, every DFA can be considered an NFA.

### 12.2 Important Theorem

**Every NFA has an equivalent DFA.**

This conversion is performed using the Subset Construction Method, also known as Powerset Construction.

### 12.3 Subset Construction Method

The main steps are:

1. Start with the set containing the initial NFA state.
2. Treat each DFA state as a subset of NFA states.
3. For each input symbol, calculate all possible next NFA states.
4. Create a DFA state for each resulting subset.
5. Repeat until no new subsets are generated.
6. Mark a DFA state as final if its subset contains at least one final NFA state.

### 12.4 Example of NFA to DFA Conversion

Consider the following NFA:

\[
Q=\{q_0,q_1\}
\]

\[
\Sigma=\{0,1\}
\]

Initial state:

\[
q_0
\]

Final state:

\[
F=\{q_1\}
\]

Transition Table:

| State | 0 | 1 |
|---|---|---|
| → q0 | {q0, q1} | {q0} |
| * q1 | ∅ | ∅ |

We construct the equivalent DFA.

**Step 1: Initial DFA State**

\[
A=\{q_0\}
\]

**Step 2: Calculate Transitions**

For input 0:

\[
\delta(A,0)=\{q_0,q_1\}
\]

Let:

\[
B=\{q_0,q_1\}
\]

For input 1:

\[
\delta(A,1)=\{q_0\}=A
\]

**Step 3: Calculate Transitions from B**

For input 0:

\[
\delta(B,0)=\{q_0,q_1\}=B
\]

For input 1:

\[
\delta(B,1)=\{q_0\}=A
\]

**Step 4: Identify Final States**

A DFA state is final if it contains at least one final NFA state.

Since q1 is final, B is a final state.

Equivalent DFA:

| DFA State | 0 | 1 |
|---|---|---|
| → A = {q0} | B | A |
| * B = {q0,q1} | B | A |

### 12.5 Important Properties of Subset Construction

If an NFA has n states, the equivalent DFA can have at most:

\[
2^n
\]

states.

For example:

| Number of NFA States | Maximum DFA States |
|---:|---:|
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 5 | 32 |
| n | \(2^n\) |

**Important Exam Fact:** An NFA with n states can be converted into an equivalent DFA with at most \(2^n\) states. Some subsets may be unreachable, so the actual DFA may contain fewer states.

## 13. NFA with ε-Transition

### 13.1 Introduction

An ε-NFA is a Non-Deterministic Finite Automaton that allows transitions without consuming any input symbol.

These transitions are called ε-transitions or empty transitions.

### 13.2 Definition

An ε-NFA is a finite automaton in which the machine can move from one state to another without reading an input symbol.

It is also known as an ε-NFA or NFA-ε.

### 13.3 Characteristics

1. It allows ε-transitions.
2. It can change states without consuming input.
3. It may have multiple possible transitions.
4. It may have multiple computation paths.
5. It recognizes Regular Languages.
6. It is equivalent in power to DFA and ordinary NFA.

### 13.4 ε-Transition

An ε-transition is a transition that does not consume any input symbol.

Example:

```text
       ε
  q0 -------> q1
```

The machine can move from q0 to q1 without reading 0 or 1.

### 13.5 ε-Closure

The ε-Closure of a state is the set of all states reachable from that state using zero or more ε-transitions.

It is represented by:

\[
\epsilon\text{-closure}(q)
\]

**Important:** The ε-closure of a state always includes the state itself because zero ε-transitions are allowed.

### 13.6 Example of ε-Closure

Consider:

```text
       ε          ε
  q0 ------> q1 ------> q2
```

Then:

\[
\epsilon\text{-closure}(q_0)=\{q_0,q_1,q_2\}
\]

\[
\epsilon\text{-closure}(q_1)=\{q_1,q_2\}
\]

\[
\epsilon\text{-closure}(q_2)=\{q_2\}
\]

### 13.7 Another Example

Consider:

```text
       ε
  q0 ------> q1
              |
              | ε
              v
             q2

  q2 ------ε------> q0
```

Since all three states are reachable from one another using ε-transitions:

\[
\epsilon\text{-closure}(q_0)=\{q_0,q_1,q_2\}
\]

\[
\epsilon\text{-closure}(q_1)=\{q_0,q_1,q_2\}
\]

\[
\epsilon\text{-closure}(q_2)=\{q_0,q_1,q_2\}
\]

## 14. Equivalence of NFA with and without ε-Transitions

### 14.1 Introduction

An NFA with ε-transitions and an NFA without ε-transitions are equivalent in terms of language recognition.

Every ε-NFA can be converted into an equivalent NFA without ε-transitions.

### 14.2 Conversion Method

The major steps are:

1. Calculate the ε-closure of every state.
2. For each state and input symbol, identify all possible transitions.
3. Include ε-closures of the destination states.
4. Construct a new transition table without ε-transitions.
5. Identify the new final states.

### 14.3 Transition Formula

Let:

\[
E(q)=\epsilon\text{-closure}(q)
\]

Then the transition for an input symbol a can be calculated as:

\[
\delta'(q,a)=
\bigcup_{p\in E(q)}
E(\delta(p,a))
\]

Here, the expression \(E(\delta(p,a))\) means taking the ε-closure of every destination state reached from p on input a.

The new final states are:

\[
F'=\{q\in Q\mid E(q)\cap F\neq\emptyset\}
\]

This means that a state becomes final if its ε-closure contains at least one original final state.

### 14.4 Important Exam Facts

- ε-transitions do not consume input.
- ε-closure includes the original state.
- An ε-NFA can be converted into an NFA without ε-transitions.
- An ε-NFA, NFA, and DFA recognize the same class of languages.
- All these models recognize Regular Languages.

## 15. Finite Automata with Output

A Finite Automaton with Output is a finite-state machine that produces an output based on its current state or the current state and input symbol.

Two important finite automata with output are:

1. Moore Machine
2. Mealy Machine

### 15.1 Moore Machine

A Moore Machine is a finite-state machine in which the output depends only on the current state.

**Definition:** A Moore Machine is a finite-state machine whose output is associated with each state.

### 15.2 Formal Definition of Moore Machine

A Moore Machine is represented by a six-tuple:

\[
M=(Q,\Sigma,\Delta,\delta,\lambda,q_0)
\]

Where:

| Symbol | Meaning |
|---|---|
| Q | Set of states |
| Σ | Input alphabet |
| Δ | Output alphabet |
| δ | Transition function |
| λ | Output function |
| \(q_0\) | Initial state |

Transition function:

\[
\delta:Q\times\Sigma\rightarrow Q
\]

Output function:

\[
\lambda:Q\rightarrow\Delta
\]

**Important:** In a Moore Machine, the output function depends only on the state.

### 15.3 Example of Moore Machine

Consider a Moore Machine that outputs 1 whenever it is in state q1 and 0 whenever it is in state q0.

| State | Input 0 | Input 1 | Output |
|---|---|---|---|
| → q0 | q0 | q1 | 0 |
| q1 | q0 | q1 | 1 |

The output is associated with each state.

If the input is:

\[
101
\]

The state sequence is:

\[
q_0\rightarrow q_1\rightarrow q_0\rightarrow q_1
\]

The corresponding state outputs are:

\[
0,1,0,1
\]

Depending on the output convention, the initial state's output is also included.

## 16. Mealy Machine

### 16.1 Definition

A Mealy Machine is a finite-state machine in which the output depends on both the current state and the current input symbol.

The output is associated with transitions.

### 16.2 Formal Definition

A Mealy Machine is represented by a six-tuple:

\[
M=(Q,\Sigma,\Delta,\delta,\lambda,q_0)
\]

Where:

| Symbol | Meaning |
|---|---|
| Q | Set of states |
| Σ | Input alphabet |
| Δ | Output alphabet |
| δ | Transition function |
| λ | Output function |
| \(q_0\) | Initial state |

Transition function:

\[
\delta:Q\times\Sigma\rightarrow Q
\]

Output function:

\[
\lambda:Q\times\Sigma\rightarrow\Delta
\]

**Important:** In a Mealy Machine, output depends on both the current state and input symbol.

### 16.3 Example of Mealy Machine

Consider a Mealy Machine that outputs the same symbol as the input.

| Current State | Input | Next State | Output |
|---|---|---|---|
| q0 | 0 | q0 | 0 |
| q0 | 1 | q0 | 1 |

For input:

\[
101
\]

Output:

\[
101
\]

The output is associated with transitions.

## 17. Moore Machine vs Mealy Machine

| Moore Machine | Mealy Machine |
|---|---|
| Output depends only on current state | Output depends on current state and input |
| Output is associated with states | Output is associated with transitions |
| Output function: \(\lambda:Q\rightarrow\Delta\) | Output function: \(\lambda:Q\times\Sigma\rightarrow\Delta\) |
| Output generally changes when the state changes | Output can change immediately with input |
| Often requires more states for equivalent behavior | Often requires fewer states |
| Output is generally shown inside states | Output is generally shown on transitions |

**Important Exam Facts:**

- Moore Machine: Output depends on state.
- Mealy Machine: Output depends on state and input.
- Moore output is associated with states.
- Mealy output is associated with transitions.
- A Mealy Machine often requires fewer states than an equivalent Moore Machine, though this is not guaranteed in every particular construction.

## 18. Equivalence of Moore and Mealy Machines

### 18.1 Introduction

Moore and Mealy Machines are equivalent in their ability to represent finite-state input-output behavior, subject to the chosen output timing convention.

A Mealy Machine can be converted into an equivalent Moore Machine, and a Moore Machine can be converted into an equivalent Mealy Machine.

### 18.2 Mealy to Moore Conversion

In a Mealy Machine, output is associated with transitions.

In a Moore Machine, output is associated with states.

Therefore, during conversion:

1. Examine the incoming transitions of each state.
2. If a state receives transitions carrying different output symbols, create separate Moore states.
3. Associate the corresponding output with each new state.
4. Update transitions.
5. Verify the output sequence.

**Important:** A new initial state may be required to account for output timing. The output sequence may differ by an initial or final symbol depending on the convention used.

### 18.3 Moore to Mealy Conversion

In a Moore Machine, output is associated with states.

During conversion:

1. Examine each transition.
2. Identify the output of the destination state.
3. Associate that output with the corresponding transition.
4. Construct the Mealy transition table.
5. Verify the resulting output sequence.

### 18.4 Important Difference During Conversion

| Conversion | Main Operation |
|---|---|
| Mealy to Moore | May require splitting states based on different incoming outputs |
| Moore to Mealy | Associate destination-state output with transitions |

**Exam Point:** Moore and Mealy Machines have equivalent finite-state output capabilities, although their output timing and sequence length may differ depending on the convention.

## 19. Minimization of Finite Automata

### 19.1 Introduction

Finite Automata Minimization is the process of reducing the number of states in a DFA without changing the language accepted by it.

The resulting DFA is called a Minimal DFA.

### 19.2 Objectives

1. Reduce the number of states.
2. Remove unnecessary states.
3. Simplify the automaton.
4. Improve implementation efficiency.
5. Preserve the accepted language.

### 19.3 Important Terms

**Reachable State:** A state that can be reached from the initial state using some input string.

**Unreachable State:** A state that cannot be reached from the initial state using any input string.

**Equivalent States:** Two states are equivalent if no possible future input string can distinguish their acceptance behavior.

**Distinguishable States:** Two states are distinguishable if at least one input string causes one state to lead to a final state and the other to a non-final state.

### 19.4 Conditions for State Equivalence

Two states p and q are equivalent if, for every string w:

\[
\delta^*(p,w)\in F
\iff
\delta^*(q,w)\in F
\]

In simple words, both states must behave identically with respect to acceptance for every possible future input string.

### 19.5 Steps for DFA Minimization

**Step 1: Remove Unreachable States**

Find and remove all states that cannot be reached from the initial state.

**Step 2: Divide States into Two Groups**

Initially divide states into:

- Final states.
- Non-final states.

**Step 3: Check State Equivalence**

Compare transitions of states in the same group for every input symbol.

**Step 4: Refine the Groups**

If two states transition into different groups for some input symbol, they are distinguishable and must be separated.

**Step 5: Repeat**

Continue partitioning until no further group division is possible.

**Step 6: Construct the Minimal DFA**

Treat each final group as one state and construct the reduced transition table.

### 19.6 Example of DFA Minimization

Consider the following DFA:

\[
Q=\{A,B,C,D\}
\]

\[
\Sigma=\{0,1\}
\]

Initial state:

\[
A
\]

Final state:

\[
F=\{C,D\}
\]

Transition Table:

| State | 0 | 1 |
|---|---|---|
| → A | B | C |
| B | A | D |
| * C | D | A |
| * D | C | B |

**Step 1: Initial Partition**

Separate final and non-final states.

\[
P_0=\{\{A,B\},\{C,D\}\}
\]

**Step 2: Compare A and B**

For A:
- On input 0 → B, which belongs to the non-final group.
- On input 1 → C, which belongs to the final group.

For B:
- On input 0 → A, which belongs to the non-final group.
- On input 1 → D, which belongs to the final group.

Both states have the same transition-group pattern.

Therefore, A and B are equivalent.

**Step 3: Compare C and D**

For C:
- On input 0 → D, which belongs to the final group.
- On input 1 → A, which belongs to the non-final group.

For D:
- On input 0 → C, which belongs to the final group.
- On input 1 → B, which belongs to the non-final group.

Both states have the same transition-group pattern.

Therefore, C and D are equivalent.

**Step 4: Construct the Minimal DFA**

Combine:

\[
[A,B]=X
\]

\[
[C,D]=Y
\]

Minimal Transition Table:

| State | 0 | 1 |
|---|---|---|
| → X | X | Y |
| * Y | Y | X |

**Result:** The original DFA had 4 states. The minimized DFA has 2 states and accepts the same language.

### 19.7 Important Facts About DFA Minimization

- Unreachable states should be removed.
- Final and non-final states cannot be equivalent.
- Equivalent states can be merged.
- Distinguishable states cannot be merged.
- A minimal DFA has the minimum possible number of states for its language.
- The minimal DFA is unique up to renaming of states, assuming a fixed alphabet and standard complete-DFA convention.

## 20. Important Comparison Tables

### 20.1 DFA vs NFA vs ε-NFA

| Feature | DFA | NFA | ε-NFA |
|---|---|---|---|
| Multiple transitions for same input | No | Yes | Yes |
| ε-transition | No | No | Yes |
| Unique next state | Yes | Not necessarily | Not necessarily |
| Multiple computation paths | No | Yes | Yes |
| Recognizes Regular Language | Yes | Yes | Yes |
| Equivalent to DFA | Yes | Yes | Yes |

### 20.2 Moore vs Mealy Machine

| Moore Machine | Mealy Machine |
|---|---|
| Output depends on state | Output depends on state and input |
| Output on states | Output on transitions |
| Output function uses Q | Output function uses Q × Σ |
| May need more states | Often uses fewer states |

### 20.3 Regular Language Recognition

| Model | Language Recognized |
|---|---|
| DFA | Regular Language |
| NFA | Regular Language |
| ε-NFA | Regular Language |
| Moore Machine (finite-state behavior) | Regular input behavior |
| Mealy Machine (finite-state behavior) | Regular input behavior |

## 21. Important Mathematical Formulas

| Concept | Formula |
|---|---|
| Length of empty string | \(|\epsilon|=0\) |
| Length of concatenation | \(|xy|=|x|+|y|\) |
| Number of strings of length k | \(n^k\), where alphabet size is n |
| Zero power | \(\Sigma^0=\{\epsilon\}\) |
| Kleene Star | \(\Sigma^*=\Sigma^+\cup\{\epsilon\}\) |
| Positive Closure | \(\Sigma^+=\Sigma^*-\{\epsilon\}\) |
| DFA Transition Function | \(\delta:Q\times\Sigma\rightarrow Q\) |
| NFA Transition Function | \(\delta:Q\times\Sigma\rightarrow 2^Q\) |
| DFA Acceptance | \(\delta^*(q_0,w)\in F\) |
| Maximum DFA States from n-state NFA | \(2^n\) |
| Moore Output Function | \(\lambda:Q\rightarrow\Delta\) |
| Mealy Output Function | \(\lambda:Q\times\Sigma\rightarrow\Delta\) |

## 22. Important Exam-Oriented Facts

1. TOC stands for Theory of Computation.
2. Automata is the mathematical study of abstract computational machines.
3. An alphabet is a finite, non-empty set of symbols.
4. A string is a finite sequence of symbols.
5. The empty string is represented by ε.
6. The empty language is represented by ∅.
7. ε and ∅ are not the same.
8. \(\Sigma^0=\{\epsilon\}\).
9. Kleene Star includes the empty string.
10. Positive Closure does not include the empty string.
11. A formal language is a set of strings over an alphabet.
12. DFA is represented by a five-tuple.
13. DFA transition function is \(\delta:Q\times\Sigma\rightarrow Q\).
14. NFA transition function returns a set of states.
15. DFA does not allow ε-transitions.
16. ε-NFA allows transitions without consuming input.
17. ε-Closure includes the original state.
18. DFA and NFA have equivalent computational power.
19. Every NFA can be converted into an equivalent DFA.
20. Subset Construction is also called Powerset Construction.
21. An n-state NFA can have at most \(2^n\) states in its equivalent DFA.
22. Moore Machine output depends only on the current state.
23. Mealy Machine output depends on the current state and input.
24. Moore output is associated with states.
25. Mealy output is associated with transitions.
26. DFA minimization reduces the number of states without changing the accepted language.
27. Unreachable states are removed during minimization.
28. Equivalent states can be merged.
29. Final and non-final states are distinguishable.
30. DFA, NFA, and ε-NFA recognize Regular Languages.

## 23. Quick Revision Table

| Topic | Key Concept |
|---|---|
| Theory of Computation | Mathematical foundation of computation |
| Automata | Abstract computational machines |
| Symbol | Single element |
| Alphabet | Finite, non-empty set of symbols |
| String | Finite sequence of symbols |
| Empty String | ε |
| Empty Language | ∅ |
| Kleene Star | Zero or more repetitions |
| Positive Closure | One or more repetitions |
| Formal Language | Set of strings |
| DFA | Exactly one transition for each state-input pair |
| NFA | Zero, one, or multiple possible next states |
| ε-NFA | NFA with empty transitions |
| ε-Closure | States reachable using zero or more ε-transitions |
| Subset Construction | NFA to DFA conversion |
| Moore Machine | Output depends on state |
| Mealy Machine | Output depends on state and input |
| Minimization | Reducing DFA states without changing language |

## 24. Final Revision: Most Important Topics for BPSC TRE 4.0

Give special attention to the following topics:

1. Basic Terminologies: Alphabet, Symbol, String and Language.
2. Empty String vs Empty Language.
3. String Concatenation, Prefix, Suffix and Reverse.
4. Power of Alphabet and Number of Possible Strings.
5. Kleene Star vs Positive Closure.
6. Operations on Formal Languages.
7. Formal Definition of DFA.
8. DFA Transition Table and State Diagram.
9. Acceptability of a String by DFA.
10. Formal Definition of NFA.
11. DFA vs NFA.
12. Equivalence of DFA and NFA.
13. Subset Construction Method.
14. Maximum Number of DFA States.
15. ε-NFA and ε-Closure.
16. Conversion of ε-NFA into NFA.
17. Moore Machine and Mealy Machine.
18. Moore vs Mealy Machine.
19. Equivalence of Moore and Mealy Machines.
20. DFA Minimization and Equivalent States.

---

**The Dheeraj Academy | BPSC TRE 4.0 | PGT Computer Science**
