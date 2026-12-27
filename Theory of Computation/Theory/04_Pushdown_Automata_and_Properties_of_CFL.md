**The Dheeraj Academy | Theory of Computation (TOC) | BPSC TRE 4.0**

# Chapter 4: Pushdown Automata and Properties of Context-Free Languages

## 1. Introduction to Pushdown Automata (PDA)

### 1.1 What is Pushdown Automata?

A **Pushdown Automaton (PDA)** is a computational model used to recognize Context-Free Languages (CFLs).

It is similar to a Finite Automaton (FA), but it has an additional memory structure called a **Stack**.

A stack allows a PDA to store information and retrieve it when required.

**Important:** PDA is more powerful than a finite automaton because it has an additional memory mechanism.

### 1.2 Why is PDA Required?

A finite automaton has only a finite number of states. It cannot remember an unlimited number of symbols.

For example, consider:

`L = {aⁿbⁿ | n ≥ 0}`

This language requires matching the number of a's with the number of b's.

A PDA can:
1. Read an `a` and push a symbol onto the stack.
2. Read a `b` and pop a symbol from the stack.
3. Accept when all required symbols have been matched.

A finite automaton cannot recognize this language because it has no unbounded memory.

### 1.3 Components of PDA

A PDA consists of:

1. Input Tape – Contains the input string.
2. Finite Control – Controls the transitions.
3. Stack – Stores symbols temporarily.
4. Stack Pointer – Points to the top of the stack.

<pre>
             Input String
                  |
                  v
          +---------------+
          | Finite Control|
          +---------------+
                  |
                  v
             +--------+
             | Stack  |
             |--------|
             |   A    |
             |   B    |
             |   Z0   |
             +--------+
</pre>

### 1.4 Formal Definition of PDA

A PDA is represented by a seven-tuple:

`M = (Q, Σ, Γ, δ, q0, Z0, F)`

Where:

| Symbol | Meaning |
|---|---|
| Q | Finite set of states |
| Σ | Input alphabet |
| Γ | Stack alphabet |
| δ | Transition function |
| q0 | Initial state |
| Z0 | Initial stack symbol |
| F | Set of final states |

### 1.5 Transition Function of PDA

For a standard PDA, the transition function is:

`δ: Q × (Σ ∪ {ε}) × Γ → P(Q × Γ*)`

Where:
- Q = Set of states.
- Σ = Input alphabet.
- Γ = Stack alphabet.
- ε = Empty input.
- P = Power set.
- Γ* = All possible strings over the stack alphabet.

The transition depends on:
1. Current state.
2. Current input symbol or ε.
3. Top symbol of the stack.

The PDA can then:
- Change its state.
- Remove the top stack symbol.
- Replace the top stack symbol with zero or more stack symbols.

### 1.6 Important Terms

| Term | Meaning |
|---|---|
| Push | Insert a symbol onto the stack |
| Pop | Remove the top symbol from the stack |
| Peek | Read the top symbol without removing it |
| ε-transition | Transition without consuming an input symbol |
| Stack Top | The uppermost stack symbol |

---

## 2. Working of Pushdown Automata

### 2.1 Stack Operations

A PDA performs three basic types of stack operations.

**1. Push Operation**

Adds a new symbol to the top of the stack.

Example:

`Stack: Z0`

After pushing A:

`Stack: AZ0`

**2. Pop Operation**

Removes the top symbol from the stack.

Example:

`Stack: AZ0`

After popping A:

`Stack: Z0`

**3. No Change**

The stack remains unchanged.

### 2.2 Transition Notation

A PDA transition is commonly written as:

`δ(q, a, X) = (p, γ)`

Meaning:
- Current state is q.
- Current input symbol is a.
- Top stack symbol is X.
- Move to state p.
- Replace X with γ.

**Example:**

`δ(q0, a, Z0) = (q0, AZ0)`

Meaning:
- Read input `a`.
- Current stack top is Z0.
- Remain in q0.
- Replace Z0 with AZ0.

This operation effectively pushes A onto the stack.

### 2.3 Instantaneous Description (ID)

An Instantaneous Description represents the current configuration of a PDA.

It is generally written as:

`(q, w, α)`

Where:
- q = Current state.
- w = Remaining input.
- α = Current stack contents.

Example:

`(q0, ab, AZ0)`

It means:
- Current state is q0.
- Remaining input is ab.
- Stack contains AZ0, with A at the top.

### 2.4 Move Relation

If:

`δ(q, a, X) = (p, γ)`

Then:

`(q, aw, Xβ) ⊢ (p, w, γβ)`

Here:
- a is consumed from the input.
- X is replaced by γ.
- β represents the remaining stack contents.

For an ε-transition:

`(q, w, Xβ) ⊢ (p, w, γβ)`

No input symbol is consumed.

### 2.5 Important Exam Facts

- PDA has a stack.
- Stack follows LIFO (Last In, First Out).
- PDA recognizes Context-Free Languages.
- PDA is more powerful than FA.
- PDA can perform ε-transitions.
- PDA transitions depend on the current state, input symbol and stack top.

---

## 3. Languages Accepted by PDA

A PDA can accept a language using two common acceptance methods:

1. Acceptance by Final State.
2. Acceptance by Empty Stack.

### 3.1 Acceptance by Final State

A string is accepted if:
- The entire input is consumed.
- The PDA reaches a final state.

The stack does not necessarily need to be empty.

Formally:

`L(M) = {w | (q0, w, Z0) ⊢* (q, ε, α), q ∈ F}`

Where α can be any stack string.

### 3.2 Acceptance by Empty Stack

A string is accepted if:
- The entire input is consumed.
- The stack becomes empty.

The PDA does not necessarily need to reach a final state.

Formally:

`N(M) = {w | (q0, w, Z0) ⊢* (q, ε, ε)}`

### 3.3 Difference Between Final State and Empty Stack

| Acceptance by Final State | Acceptance by Empty Stack |
|---|---|
| Input must be completely consumed. | Input must be completely consumed. |
| PDA must reach a final state. | Stack must become empty. |
| Stack may contain symbols. | Stack must be empty. |
| Final states are used. | Empty stack is used as the acceptance condition. |

### 3.4 Equivalence of Both Acceptance Methods

For a general nondeterministic PDA, acceptance by final state and acceptance by empty stack are equivalent in expressive power.

Both methods recognize exactly the class of Context-Free Languages.

**Important:** A PDA can be transformed from one acceptance method to the other without changing the language it recognizes.

---

## 4. PDA for Context-Free Languages

### 4.1 Introduction

Every Context-Free Language can be accepted by a Non-Deterministic Pushdown Automaton (NPDA).

Similarly, every language accepted by an NPDA is a Context-Free Language.

Therefore:

`CFL ⇔ NPDA`

### 4.2 Example: PDA for L = {aⁿbⁿ | n ≥ 0}

Consider:

`L = {aⁿbⁿ | n ≥ 0}`

Examples:
- ε
- ab
- aabb
- aaabbb
- aaaabbbb

**Working of PDA:**

1. Read each `a` and push A onto the stack.
2. When the first `b` is encountered, start popping A.
3. For every `b`, pop one A.
4. Accept when the input is completely consumed and all pushed A symbols are removed.

### 4.3 Transition Logic

Let:
- q0 = Reading a's.
- q1 = Reading b's.
- Z0 = Initial stack symbol.
- A = Stack symbol used for counting.

Transitions:

| Current State | Input | Stack Top | Next State | Stack Replacement |
|---|---|---|---|---|
| q0 | a | Z0 | q0 | AZ0 |
| q0 | a | A | q0 | AA |
| q0 | b | A | q1 | ε |
| q1 | b | A | q1 | ε |

For acceptance by final state, an additional transition can be used:

`δ(q1, ε, Z0) = (qf, Z0)`

where qf is the final state.

For ε, the initial state can be made accepting.

### 4.4 Example Working

Input:

`aabb`

| Step | Input Remaining | Stack | Operation |
|---|---|---|---|
| 0 | aabb | Z0 | Initial configuration |
| 1 | abb | AZ0 | Read a, push A |
| 2 | bb | AAZ0 | Read a, push A |
| 3 | b | AZ0 | Read b, pop A |
| 4 | ε | Z0 | Read b, pop A |

The input is completely consumed and the stack returns to Z0.

Therefore, the string is accepted using the final-state transition described above.

### 4.5 Important Observation

The PDA must ensure:
- All a's occur before b's.
- Each b matches one previously pushed A.
- No extra b is allowed.
- No a is allowed after the PDA enters the b-reading state.

---

## 5. Non-Deterministic Pushdown Automata (NPDA)

### 5.1 Definition

A **Non-Deterministic Pushdown Automaton (NPDA)** is a PDA in which multiple transitions may be possible for the same combination of:
- Current state.
- Current input symbol.
- Stack top.

The PDA can choose among multiple possible transitions.

A string is accepted if at least one computation path accepts it.

### 5.2 Characteristics of NPDA

1. It can have multiple possible transitions.
2. It can use ε-transitions.
3. It has a stack for memory.
4. It recognizes all Context-Free Languages.
5. It is more powerful than a finite automaton.
6. Its transition function returns a set of possible transitions.

### 5.3 Example

Consider a PDA that accepts palindromes over `{a, b}`.

A palindrome reads the same forward and backward.

Examples:
- ε
- a
- b
- aa
- aba
- abba
- baab

An NPDA can:
1. Push symbols while reading the first half.
2. Nondeterministically guess the middle of the string.
3. Skip the middle symbol if the length is odd.
4. Compare the remaining input with the stack by popping matching symbols.

The NPDA does not need a special separator to identify the middle.

### 5.4 Why is NPDA More Powerful Than DFA?

A DFA has only finite memory.

An NPDA has an additional stack that can store an unbounded number of symbols.

Therefore, NPDA can recognize languages such as:

`{aⁿbⁿ | n ≥ 0}`

which cannot be recognized by any DFA.

---

## 6. Deterministic Pushdown Automata (DPDA)

### 6.1 Definition

A **Deterministic Pushdown Automaton (DPDA)** is a PDA in which the next move is uniquely determined by the current state, input symbol and stack top.

There is no choice between multiple possible transitions.

### 6.2 Conditions for DPDA

A DPDA must satisfy:

1. For a given state, input symbol and stack top, there can be at most one applicable transition.
2. If an ε-transition is available for a state and stack top, an input-consuming transition must not also be available for the same state and stack top.

This ensures deterministic behavior.

### 6.3 Characteristics of DPDA

- Only one computation path is possible for an input.
- It cannot freely guess which transition to take.
- It recognizes Deterministic Context-Free Languages (DCFLs).
- Every DCFL is a CFL.
- Not every CFL is deterministic context-free.

### 6.4 Example of a Deterministic CFL

Consider:

`L = {aⁿbⁿ | n ≥ 0}`

A DPDA can recognize this language by:
1. Pushing one symbol for each a.
2. Switching to the b-reading phase when the first b appears.
3. Popping one symbol for each b.
4. Accepting when the input ends and the stack returns to its initial marker.

### 6.5 Difference Between DPDA and NPDA

| DPDA | NPDA |
|---|---|
| Deterministic PDA | Non-deterministic PDA |
| At most one applicable transition | Multiple transitions may be possible |
| No guessing | Can guess among possible transitions |
| Recognizes DCFLs | Recognizes all CFLs |
| Less powerful than NPDA | More powerful than DPDA |
| Every DPDA language is a CFL | Some CFLs cannot be accepted by a DPDA |

**Important:** NPDA and DPDA are not equivalent in expressive power.

---

## 7. Deterministic Context-Free Languages (DCFL)

### 7.1 Definition

A language is called a **Deterministic Context-Free Language (DCFL)** if it can be accepted by a DPDA.

### 7.2 Relationship Between DCFL and CFL

`DCFL ⊂ CFL`

This means:
- Every DCFL is a CFL.
- Every CFL is not necessarily a DCFL.

### 7.3 Examples

| Language | Classification |
|---|---|
| `{aⁿbⁿ | n ≥ 0}` | DCFL |
| `{wcwᴿ | w ∈ {a,b}*}` | DCFL |
| Palindromes over `{a,b}` without a middle marker | CFL, but not DCFL |
| `{aⁿbⁿcⁿ | n ≥ 0}` | Not Context-Free |

### 7.4 Important Properties of DCFL

1. Every DCFL is context-free.
2. Every DCFL is unambiguous.
3. Every CFL is not necessarily deterministic.
4. DCFLs are closed under complement.
5. DCFLs are not closed under union.
6. DCFLs are not closed under intersection in general.
7. DCFLs are closed under intersection with regular languages.

**Exam Fact:** DCFL is a proper subset of CFL.

---

## 8. Pushdown Automata for Context-Free Languages

### 8.1 Equivalence Between CFG and NPDA

A Context-Free Grammar and a Non-Deterministic Pushdown Automaton have equivalent expressive power.

This means:

- Every CFG can be converted into an equivalent NPDA.
- Every NPDA can be converted into an equivalent CFG.

`CFG ⇔ NPDA`

### 8.2 Conversion of CFG into PDA

A PDA can simulate the derivation process of a CFG using its stack.

**General Steps:**

1. Push the start symbol of the grammar onto the stack.
2. If the stack top is a non-terminal, nondeterministically replace it using one of its production rules.
3. If the stack top is a terminal matching the current input symbol, pop it and consume the input symbol.
4. Continue until the input is completely consumed and the stack becomes empty.
5. Accept the string.

### 8.3 Example

Consider the grammar:

`S → aSb`

`S → ε`

It generates:

`L = {aⁿbⁿ | n ≥ 0}`

The PDA:
- Starts with S on the stack.
- Replaces S with aSb or ε.
- Matches terminal a and b with the input.
- Accepts when the input and stack are completely processed.

### 8.4 Conversion of PDA into CFG

Every NPDA can be converted into an equivalent CFG.

The conversion is based on representing stack behavior using grammar variables.

A common construction uses variables of the form:

`[pAq]`

This represents strings that take the PDA from state p with A on top of the stack to state q after removing A, without disturbing the stack below A.

The resulting CFG generates the same language accepted by the NPDA.

**Important:** The conversion is more involved than CFG-to-PDA conversion and may require several production rules for different PDA transitions.

---

## 9. Two-Stack Pushdown Automata

### 9.1 Definition

A **Two-Stack Pushdown Automaton** is a computational model that has two independent stacks instead of one.

Each stack can perform push and pop operations.

### 9.2 Characteristics

1. It has two separate stacks.
2. Both stacks can store an unbounded number of symbols.
3. It is more powerful than an ordinary one-stack PDA.
4. It can simulate a Turing Machine.
5. It has the computational power of a Turing Machine in language recognition.

### 9.3 Why Are Two Stacks Powerful?

A Turing Machine has a tape that can be divided into:
- The portion to the left of the tape head.
- The current position and the portion to the right.

Two stacks can represent these two portions.

One stack stores the symbols to the left of the simulated tape head, while the other stores the current and right-side symbols.

By transferring symbols between the two stacks, the model can simulate tape movement.

### 9.4 Comparison

| Finite Automaton | One-Stack PDA | Two-Stack PDA |
|---|---|---|
| No additional memory | One stack | Two stacks |
| Finite memory | Unbounded stack memory | Two unbounded stacks |
| Recognizes Regular Languages | Recognizes CFLs when nondeterministic | Can simulate a Turing Machine |
| Limited computational power | More powerful than FA | Equivalent in computational power to TM |

**Important:** A two-stack PDA is computationally equivalent to a Turing Machine.

---

## 10. Pumping Lemma for Context-Free Languages

### 10.1 Introduction

The Pumping Lemma for Context-Free Languages is used mainly to prove that a language is not context-free.

It is different from the Pumping Lemma for Regular Languages.

### 10.2 Statement of Pumping Lemma for CFL

If L is an infinite Context-Free Language, then there exists a positive integer p such that every string s ∈ L with:

`|s| ≥ p`

can be divided into five parts:

`s = uvwxy`

such that:

| Condition | Meaning |
|---|---|
| `|vwx| ≤ p` | The length of vwx is at most p. |
| `|vx| ≥ 1` | At least one of v or x must be non-empty. |
| `uvⁱwxⁱy ∈ L` for all i ≥ 0 | Both v and x are repeated the same number of times. |

### 10.3 Important Difference: Regular vs CFL Pumping Lemma

| Regular Language | Context-Free Language |
|---|---|
| String divided into 3 parts | String divided into 5 parts |
| `s = xyz` | `s = uvwxy` |
| `|xy| ≤ p` | `|vwx| ≤ p` |
| `|y| ≥ 1` | `|vx| ≥ 1` |
| `xyⁱz ∈ L` | `uvⁱwxⁱy ∈ L` |

### 10.4 Explanation

The Pumping Lemma for CFL states that a sufficiently long string in a CFL can be divided into five parts.

The two sections v and x can be pumped together.

Both must be repeated the same number of times.

For example:
- i = 0: Remove v and x.
- i = 1: Original string.
- i = 2: Repeat both v and x once.
- i = 3: Repeat both v and x twice.

### 10.5 Steps to Prove a Language is Not Context-Free

1. Assume that L is context-free.
2. According to the Pumping Lemma, a pumping length p exists.
3. Choose a suitable string s ∈ L with |s| ≥ p.
4. Divide it into uvwxy.
5. Apply `|vwx| ≤ p` and `|vx| ≥ 1`.
6. Consider the possible positions of v and x.
7. Choose a suitable pumping value, usually i = 0 or i = 2.
8. Show that the resulting string is not in L.
9. Obtain a contradiction.
10. Conclude that L is not context-free.

### 10.6 Example: Prove L = {aⁿbⁿcⁿ | n ≥ 0} is Not Context-Free

**Given:**

`L = {aⁿbⁿcⁿ | n ≥ 0}`

Assume that L is context-free.

Let p be the pumping length.

Choose:

`s = aᵖbᵖcᵖ`

According to the Pumping Lemma:

`s = uvwxy`

Where:

- `|vwx| ≤ p`
- `|vx| ≥ 1`

Since vwx has length at most p, it cannot cover both the a-block and the c-block.

It can lie:
- Completely within one block.
- Across the a/b boundary.
- Across the b/c boundary.

Therefore, pumping v and x changes the number of symbols in at most two adjacent blocks, while at least one block remains unchanged.

Choose i = 0.

The resulting string has unequal numbers of a, b and c.

Therefore:

`uv⁰wx⁰y ∉ L`

This contradicts the Pumping Lemma.

**Conclusion:**

`L = {aⁿbⁿcⁿ | n ≥ 0}` is not a Context-Free Language.

### 10.7 Important Facts

1. The CFL Pumping Lemma divides a string into five parts.
2. It uses two pumpable sections, v and x.
3. Both sections are repeated the same number of times.
4. It is mainly used to prove non-context-freeness.
5. It cannot prove that a language is context-free.
6. Not every language satisfying the CFL Pumping Lemma is necessarily context-free.

---

## 11. Closure Properties of Context-Free Languages

### 11.1 Meaning of Closure Property

A language class is closed under an operation if applying that operation to languages in the class always produces a language in the same class.

Context-Free Languages have several closure properties.

### 11.2 Closure Properties of CFL

| Operation | CFL Closed? |
|---|---|
| Union | Yes |
| Concatenation | Yes |
| Kleene Star | Yes |
| Reversal | Yes |
| Homomorphism | Yes |
| Inverse Homomorphism | Yes |
| Intersection | No, in general |
| Complement | No, in general |
| Difference | No, in general |
| Intersection with Regular Language | Yes |

### 11.3 Union

If L1 and L2 are context-free, then:

`L1 ∪ L2`

is also context-free.

### 11.4 Concatenation

If L1 and L2 are context-free, then:

`L1L2`

is also context-free.

### 11.5 Kleene Star

If L is context-free, then:

`L*`

is also context-free.

### 11.6 Reversal

If L is context-free, then its reverse language is also context-free.

### 11.7 Intersection

Context-Free Languages are **not closed under intersection in general**.

Consider:

`L1 = {aⁱbⁱcʲ | i,j ≥ 0}`

`L2 = {aⁱbʲcʲ | i,j ≥ 0}`

Both are context-free.

Their intersection is:

`L1 ∩ L2 = {aⁿbⁿcⁿ | n ≥ 0}`

This language is not context-free.

Therefore, CFLs are not closed under intersection.

### 11.8 Complement

Context-Free Languages are not closed under complement.

**Reason:**

If CFLs were closed under complement, they would also be closed under intersection using De Morgan's Law:

`L1 ∩ L2 = complement(complement(L1) ∪ complement(L2))`

But CFLs are not closed under intersection.

Therefore, CFLs are not closed under complement.

### 11.9 Intersection with Regular Language

A Context-Free Language intersected with a Regular Language always produces a Context-Free Language.

If:
- L1 is context-free.
- L2 is regular.

Then:

`L1 ∩ L2`

is context-free.

### 11.10 Important Comparison: Regular vs CFL Closure Properties

| Operation | Regular Languages | Context-Free Languages |
|---|---|---|
| Union | Yes | Yes |
| Intersection | Yes | No |
| Complement | Yes | No |
| Difference | Yes | No |
| Concatenation | Yes | Yes |
| Kleene Star | Yes | Yes |
| Reversal | Yes | Yes |
| Intersection with Regular Language | Yes | Yes |

**Important Exam Fact:** CFLs are closed under union, concatenation and Kleene Star, but not under intersection and complement in general.

---

## 12. Decision Problems of Context-Free Languages

### 12.1 Introduction

A decision problem asks whether a particular property is true or false.

Some important decision problems for CFGs and CFLs are:

1. Membership Problem.
2. Emptiness Problem.
3. Finiteness Problem.
4. Equivalence Problem.
5. Inclusion Problem.
6. Ambiguity Problem.
7. Universality Problem.

### 12.2 Membership Problem

**Question:** Does a given string belong to the language generated by a CFG?

For a CFG G and string w:

`w ∈ L(G)?`

This problem is decidable.

Common methods:
- CYK Algorithm (for a grammar in CNF).
- Earley's Algorithm.

**Important:** The CYK algorithm is a dynamic programming algorithm used to determine whether a string belongs to a context-free language.

### 12.3 Emptiness Problem

**Question:** Is the language generated by a CFG empty?

`L(G) = ∅?`

This problem is decidable.

A grammar is non-empty if its start symbol can derive at least one string containing only terminals.

### 12.4 Finiteness Problem

**Question:** Does a CFG generate a finite language?

This problem is decidable for context-free grammars.

A suitable grammar analysis can determine whether unboundedly many different strings can be generated.

### 12.5 Equivalence Problem

**Question:** Do two CFGs generate exactly the same language?

`L(G1) = L(G2)?`

This problem is undecidable in general.

### 12.6 Inclusion Problem

**Question:** Is the language generated by G1 a subset of the language generated by G2?

`L(G1) ⊆ L(G2)?`

This problem is undecidable in general.

### 12.7 Universality Problem

**Question:** Does a CFG generate all strings over its terminal alphabet?

`L(G) = Σ*?`

This problem is undecidable in general.

### 12.8 Ambiguity Problem

**Question:** Is a given CFG ambiguous?

This problem is undecidable in general.

There is no algorithm that can correctly decide ambiguity for every arbitrary CFG.

### 12.9 Summary of Decision Problems

| Decision Problem | Decidable for CFG/CFL? |
|---|---|
| Membership | Yes |
| Emptiness | Yes |
| Finiteness | Yes |
| Equivalence | No |
| Inclusion | No |
| Universality | No |
| Ambiguity | No |

**Important:** Do not confuse decision problems for regular languages with those for context-free languages. For example, equivalence is decidable for regular languages but undecidable for CFGs in general.

---

## 13. Programming Problems Based on Properties of CFLs

### 13.1 Identify Whether a Language is Context-Free

Examples:

| Language | Classification |
|---|---|
| `{aⁿbⁿ | n ≥ 0}` | CFL |
| `{aⁿbⁿcⁿ | n ≥ 0}` | Not CFL |
| `{wwᴿ | w ∈ {a,b}*}` | CFL |
| `{ww | w ∈ {a,b}*}` | Not CFL |
| `{aⁿbᵐ | n,m ≥ 0}` | Regular and CFL |
| `{aⁿbⁿcᵐ | n,m ≥ 0}` | CFL |

### 13.2 Identify Whether a PDA is Deterministic

Check:
- Is there more than one possible transition for the same configuration?
- Is an ε-transition available together with an input-consuming transition for the same state and stack top?

If conflicting choices exist, the PDA is not deterministic.

### 13.3 Identify the Acceptance Method

Check whether:
- The PDA accepts by reaching a final state.
- The PDA accepts by emptying its stack.

### 13.4 Identify Closure Properties

Remember:

- Union of two CFLs is CFL.
- Intersection of two CFLs is not necessarily CFL.
- Intersection of a CFL and a regular language is CFL.
- Complement of a CFL is not necessarily CFL.

---

## 14. Important Differences for BPSC TRE 4.0

### 14.1 FA vs PDA

| Finite Automaton | Pushdown Automaton |
|---|---|
| No stack | Has stack |
| Finite memory | Unbounded stack memory |
| Recognizes regular languages | NPDA recognizes CFLs |
| Equivalent to regular grammar | NPDA equivalent to CFG |
| Less powerful | More powerful |

### 14.2 DPDA vs NPDA

| DPDA | NPDA |
|---|---|
| Deterministic | Non-deterministic |
| At most one applicable move | Multiple possible moves |
| Recognizes DCFL | Recognizes all CFL |
| Less powerful | More powerful |

### 14.3 Regular Pumping Lemma vs CFL Pumping Lemma

| Regular Pumping Lemma | CFL Pumping Lemma |
|---|---|
| Three parts: xyz | Five parts: uvwxy |
| One pumpable part: y | Two pumpable parts: v and x |
| `|xy| ≤ p` | `|vwx| ≤ p` |
| `|y| ≥ 1` | `|vx| ≥ 1` |
| `xyⁱz ∈ L` | `uvⁱwxⁱy ∈ L` |

### 14.4 CFG vs PDA

| CFG | PDA |
|---|---|
| Grammar model | Automaton model |
| Uses production rules | Uses transitions |
| Generates CFL | Recognizes CFL (using NPDA) |
| Uses derivation | Uses stack operations |
| Equivalent expressive power | Equivalent expressive power |

---

## 15. Important Formulas and Facts

| Topic | Important Fact |
|---|---|
| PDA | `M = (Q, Σ, Γ, δ, q0, Z0, F)` |
| PDA Transition Function | `δ: Q × (Σ ∪ {ε}) × Γ → P(Q × Γ*)` |
| PDA Memory | Stack |
| Stack Principle | LIFO |
| PDA Language Class | Context-Free Languages |
| NPDA | Recognizes all CFLs |
| DPDA | Recognizes DCFLs |
| DCFL Relationship | DCFL ⊂ CFL |
| CFG-PDA Equivalence | CFG ⇔ NPDA |
| Two-Stack PDA | Equivalent in computational power to TM |
| CFL Pumping Lemma | `s = uvwxy` |
| CFL Pumping Condition 1 | `|vwx| ≤ p` |
| CFL Pumping Condition 2 | `|vx| ≥ 1` |
| CFL Pumping Condition 3 | `uvⁱwxⁱy ∈ L` for all i ≥ 0 |
| CFL Closure | Union, concatenation and Kleene Star |
| CFL Non-Closure | Intersection and complement in general |

---

## 16. Quick Revision

1. PDA stands for Pushdown Automaton.
2. PDA is a finite automaton with an additional stack.
3. PDA is used to recognize Context-Free Languages.
4. PDA follows the LIFO principle.
5. PDA is represented by a seven-tuple.
6. NPDA can have multiple possible transitions.
7. DPDA has at most one applicable transition.
8. NPDA recognizes all Context-Free Languages.
9. DPDA recognizes Deterministic Context-Free Languages.
10. DCFL is a proper subset of CFL.
11. PDA can accept by final state or empty stack.
12. Both acceptance methods have equivalent expressive power for NPDA.
13. CFG and NPDA are equivalent in expressive power.
14. Two-stack PDA is equivalent in computational power to a Turing Machine.
15. CFL Pumping Lemma divides a string into five parts.
16. CFLs are closed under union, concatenation and Kleene Star.
17. CFLs are not closed under intersection or complement in general.
18. CFLs are closed under intersection with regular languages.
19. Membership, emptiness and finiteness are decidable for CFGs.
20. Equivalence, inclusion, universality and ambiguity are undecidable for CFGs in general.

---

## 17. Most Important Topics for BPSC TRE 4.0

| Priority | Topic | Important Areas |
|---|---|---|
| Very High | Pushdown Automata | Definition, tuple, transition function |
| Very High | NPDA and DPDA | Differences and expressive power |
| Very High | Acceptance Methods | Final state vs empty stack |
| Very High | CFG and PDA Equivalence | Conversion concepts |
| Very High | Pumping Lemma for CFL | Statement, conditions and proofs |
| Very High | Closure Properties of CFL | Union, intersection, complement and concatenation |
| High | Deterministic CFL | Definition and properties |
| High | Two-Stack PDA | Equivalence with Turing Machine |
| High | Decision Problems | Membership, emptiness, equivalence and ambiguity |
| Medium | PDA for `{aⁿbⁿ}` | Stack operations and transitions |
---

**The Dheeraj Academy | Learn Concepts. Practice Questions. Achieve Success.**
