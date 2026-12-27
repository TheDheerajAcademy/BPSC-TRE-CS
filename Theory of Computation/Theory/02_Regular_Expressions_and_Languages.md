**The Dheeraj Academy | Theory of Computation (TOC) | BPSC TRE 4.0**

# Chapter 2: Regular Expressions and Languages

## 1. Regular Expressions (RE)

### 1.1 Introduction

A **Regular Expression (RE)** is a mathematical notation used to describe a regular language. It represents a set of strings over a given alphabet.

Regular expressions are used in:
- Pattern matching.
- Text searching and replacement.
- Lexical analysis in compilers.
- Input validation.
- Designing finite automata.

**Example:**

Let Σ = {0, 1}.

- `0` represents the language `{0}`.
- `1` represents the language `{1}`.
- `0+1` represents `{0, 1}`.
- `01` represents `{01}`.
- `0*` represents `{ε, 0, 00, 000, ...}`.

### 1.2 Basic Operations of Regular Expressions

There are three fundamental operations:

| Operation | Symbol | Meaning | Example |
|---|---|---|---|
| Union | `+` or `\|` | Either of the expressions | `0+1` |
| Concatenation | No special symbol | One expression followed by another | `01` |
| Kleene Star | `*` | Zero or more repetitions | `0*` |

#### A. Union

Union combines two languages.

If R = `0` and S = `1`, then:

`R + S = 0 + 1`

L(R + S) = {0, 1}

#### B. Concatenation

Concatenation joins strings from two languages.

If R = `0` and S = `1`, then:

`RS = 01`

L(RS) = {01}

**Example:**

If R = `{a, b}` and S = `{0, 1}`, then:

RS = `{a0, a1, b0, b1}`

#### C. Kleene Star

Kleene Star represents zero or more repetitions of a language.

It is represented by `*`.

If R = `a`, then:

`R* = a*`

L(a*) = {ε, a, aa, aaa, ...}

**Important:** Kleene Star always includes the empty string ε.

### 1.3 Positive Closure

Positive closure represents one or more repetitions of a language.

It is represented by `+` as a superscript or by the notation `R+` in formal language theory.

R+ = RR*

If R = `a`, then:

L(a+) = {a, aa, aaa, ...}

| Kleene Star (R*) | Positive Closure (R+) |
|---|---|
| Zero or more repetitions | One or more repetitions |
| Includes ε | Does not include ε if R does not contain ε |
| `a* = {ε, a, aa, ...}` | `a+ = {a, aa, ...}` |

**Note:** The `+` used for positive closure is different from the union operator. Its meaning depends on the notation and context.

### 1.4 Basic Symbols Used in Regular Expressions

| Symbol | Meaning |
|---|---|
| `∅` | Empty language |
| `ε` | Empty string |
| `a` | A single symbol |
| `+` or `\|` | Union |
| `.` or no symbol | Concatenation |
| `*` | Zero or more repetitions |
| `()` | Grouping |

**Important Difference:**

- `∅` represents a language containing no strings.
- `ε` represents a language containing exactly one string: the empty string.

Therefore:

- L(∅) = {}
- L(ε) = {ε}

### 1.5 Examples of Regular Expressions

Consider Σ = {0, 1}.

| Regular Expression | Language / Meaning |
|---|---|
| `0` | Only string 0 |
| `1` | Only string 1 |
| `0+1` | Either 0 or 1 |
| `01` | String 01 |
| `0*` | Zero or more zeros |
| `1*` | Zero or more ones |
| `(0+1)*` | All possible binary strings |
| `0(0+1)*` | All binary strings starting with 0 |
| `(0+1)*1` | All binary strings ending with 1 |
| `1(0+1)*` | All binary strings starting with 1 |
| `0*1*` | Any number of zeros followed by any number of ones |
| `(01)*` | Zero or more repetitions of 01 |
| `0(0+1)*0` | Binary strings starting and ending with 0 |
| `(0+1)*01` | Binary strings ending with 01 |

### 1.6 Precedence of Regular Expression Operators

When parentheses are not used, operators follow this precedence:

| Priority | Operator | Precedence |
|---|---|---|
| 1 | Kleene Star `*` | Highest |
| 2 | Concatenation | Middle |
| 3 | Union `+` | Lowest |

**Example:**

`0 + 1*0`

It means:

`0 + (1*0)`

It does not mean:

`(0+1)*0`

### 1.7 Important Laws and Identities of Regular Expressions

| Law | Identity |
|---|---|
| Union Commutative | R + S = S + R |
| Union Associative | (R + S) + T = R + (S + T) |
| Union Idempotent | R + R = R |
| Union Identity | R + ∅ = R |
| Concatenation Associative | (RS)T = R(ST) |
| Concatenation Identity | Rε = εR = R |
| Concatenation with Empty Language | R∅ = ∅R = ∅ |
| Distributive Law | R(S + T) = RS + RT |
| Distributive Law | (R + S)T = RT + ST |
| Kleene Star | R* = ε + RR* |
| Kleene Star | R* = ε + R*R |
| Idempotent Star | (R*)* = R* |
| Star of Empty Language | ∅* = ε |
| Star of Empty String | ε* = ε |
| Positive Closure | R+ = RR* |

**Important:** Concatenation is generally not commutative.

RS ≠ SR in general.

For example:

`01 ≠ 10`

---

## 2. Transition Graph

### 2.1 Definition

A **Transition Graph (TG)** is a directed graph used to represent the transitions between states of an automaton.

It is similar to a finite automaton, but its edges may be labelled with regular expressions.

A transition graph contains:

1. A finite set of states.
2. An initial state.
3. One or more final states.
4. Directed edges labelled by symbols, ε, or regular expressions.

### 2.2 Components of a Transition Graph

| Component | Description |
|---|---|
| States | Represented by circles |
| Initial State | Indicated by an incoming arrow |
| Final State | Represented by a double circle |
| Transition | Directed edge between states |
| Edge Label | Input symbol, ε, or regular expression |

### 2.3 Difference Between FA and Transition Graph

| Finite Automaton | Transition Graph |
|---|---|
| Transitions are generally labelled with input symbols. | Transitions may be labelled with regular expressions. |
| Represents regular languages. | Can represent regular languages using generalized transitions. |
| Used for language recognition. | Useful for converting regular expressions into automata and vice versa. |

### 2.4 Example

Consider the regular expression:

`a*b`

It represents:

L = {b, ab, aab, aaab, ...}

A transition graph can represent this language using:
- A loop labelled `a` on the initial state.
- A transition labelled `b` to a final state.

**Important:** A transition graph with regular-expression labels is also called a Generalized Transition Graph (GTG).

---

## 3. Kleene's Theorem

### 3.1 Definition

**Kleene's Theorem** establishes the equivalence between regular expressions and finite automata.

It states:

> A language is regular if and only if it can be represented by a regular expression and accepted by a finite automaton.

It has two important parts:

1. Every regular expression can be converted into an equivalent finite automaton.
2. Every finite automaton can be converted into an equivalent regular expression.

### 3.2 Two Directions of Kleene's Theorem

| Direction | Conversion |
|---|---|
| First Direction | Regular Expression → Finite Automaton |
| Second Direction | Finite Automaton → Regular Expression |

### 3.3 Regular Expression to Finite Automaton

A regular expression can be converted into an equivalent NFA, commonly using Thompson's Construction.

Basic constructions:

| Regular Expression | Construction |
|---|---|
| `a` | One transition labelled a |
| `R + S` | Branching paths for R and S |
| `RS` | Connect the final state of R to the initial state of S using ε |
| `R*` | Add ε-transitions to allow zero or more repetitions |

An NFA can subsequently be converted into a DFA using subset construction.

### 3.4 Finite Automaton to Regular Expression

A finite automaton can be converted into a regular expression using:

- State elimination method.
- Algebraic method.
- Arden's Theorem.

### 3.5 Importance of Kleene's Theorem

- Establishes that regular expressions and finite automata have equal expressive power.
- Provides two different representations of regular languages.
- Helps in lexical analysis and compiler design.
- Forms the theoretical foundation of regular languages.

**Exam Fact:** Regular Expression and Finite Automaton are equivalent in expressive power.

---

## 4. Finite Automata and Regular Expression

A finite automaton and a regular expression are two different ways of representing the same class of languages.

### 4.1 Regular Expression to Finite Automaton

The conversion can be performed using Thompson's Construction.

**Basic steps:**

1. Identify the basic symbols.
2. Construct automata for individual symbols.
3. Combine them according to union, concatenation and Kleene Star.
4. Add ε-transitions wherever required.
5. Obtain an equivalent NFA.

### 4.2 Finite Automaton to Regular Expression

The state elimination method is commonly used.

**Basic idea:**

1. Convert the automaton into a generalized transition graph.
2. Select an intermediate state for elimination.
3. Update the transition labels between remaining states.
4. Continue until only the initial and final states remain.
5. The resulting edge label gives an equivalent regular expression.

### 4.3 State Elimination Formula

Suppose a state k is removed.

Let:
- Rᵢⱼ = Existing regular expression from state i to state j.
- Rᵢₖ = Expression from i to k.
- Rₖₖ = Loop on state k.
- Rₖⱼ = Expression from k to j.

After eliminating state k:

**New Expression:**

`Rᵢⱼ + Rᵢₖ(Rₖₖ)*Rₖⱼ`

This formula represents:
- The direct path from i to j.
- OR the path from i to k, followed by zero or more loops at k, followed by the path from k to j.

**Important:** If multiple states are eliminated in different orders, the final regular expression may look different but represent the same language.

---

## 5. Arden's Theorem

### 5.1 Introduction

Arden's Theorem is used to solve regular expression equations.

It is particularly useful for converting a finite automaton into a regular expression.

### 5.2 Statement of Arden's Theorem

Let P and Q be regular expressions.

For the equation:

`R = Q + RP`

The solution is:

`R = QP*`

provided:

`ε ∉ L(P)`

Similarly, for the equation:

`R = PR + Q`

The solution is:

`R = P*Q`

provided:

`ε ∉ L(P)`

**Important:** The order of concatenation matters.

### 5.3 Conditions of Arden's Theorem

1. P and Q must be regular expressions.
2. ε must not belong to the language represented by P.
3. Under this condition, the solution is unique.

### 5.4 Example 1: Solve Using Arden's Theorem

Given:

`R = a + Rb`

Compare with:

`R = Q + RP`

Therefore:

- Q = a
- P = b

Using Arden's Theorem:

`R = QP*`

Substitute the values:

`R = ab*`

**Answer:**

`R = ab*`

Language:

`{a, ab, abb, abbb, ...}`

### 5.5 Example 2: Solve Using Arden's Theorem

Given:

`R = aR + b`

Compare with:

`R = PR + Q`

Therefore:

- P = a
- Q = b

Using Arden's Theorem:

`R = P*Q`

Substitute:

`R = a*b`

**Answer:**

`R = a*b`

Language:

`{b, ab, aab, aaab, ...}`

### 5.6 Algebraic Method Using Arden's Theorem

This method is used to obtain a regular expression from a finite automaton.

**Steps:**

1. Assign a variable to each state.
2. Write an equation for each state.
3. Express the equation in terms of incoming transitions or outgoing transitions consistently.
4. Apply Arden's Theorem.
5. Substitute the obtained expressions into other equations.
6. Continue until the required initial-state expression is obtained.

### 5.7 Example of Algebraic Method

Consider a finite automaton with:

- Initial state: q0
- Final state: q1
- Transition q0 → q0 labelled `a`
- Transition q0 → q1 labelled `b`
- Transition q1 → q1 labelled `b`

Let:

- R0 = language accepted when starting from q0.
- R1 = language accepted when starting from q1.

Using equations based on outgoing transitions and final-state acceptance:

`R0 = aR0 + bR1`

`R1 = ε + bR1`

First solve R1:

`R1 = ε + bR1`

Using Arden's Theorem:

`R1 = b*`

Now substitute into R0:

`R0 = aR0 + bb*`

Applying Arden's Theorem:

`R0 = a*bb*`

**Final Regular Expression:**

`a*bb*`

This represents all strings containing zero or more a's followed by one or more b's.

---

## 6. Regular and Non-Regular Languages

### 6.1 Regular Language

A language is called a **Regular Language** if it can be accepted by a finite automaton or represented by a regular expression.

Examples:

1. L = {0, 1}
2. L = {0ⁿ | n ≥ 0}
3. L = {0ⁿ1ᵐ | n, m ≥ 0}
4. L = {w | w ends with 01, w ∈ {0,1}*}

### 6.2 Non-Regular Language

A language is called a **Non-Regular Language** if no finite automaton or regular expression can represent it.

Examples:

1. L = {0ⁿ1ⁿ | n ≥ 0}
2. L = {aⁿbⁿ | n ≥ 0}
3. L = {ww | w ∈ {0,1}*}
4. L = {0ᵖ | p is prime}

### 6.3 Difference Between Regular and Non-Regular Languages

| Regular Language | Non-Regular Language |
|---|---|
| Can be represented by a regular expression. | Cannot be represented by a regular expression. |
| Can be accepted by a finite automaton. | Cannot be accepted by any finite automaton. |
| Requires only finite-state memory. | May require unbounded memory or counting. |
| Closed under union, concatenation and Kleene Star. | Not necessarily closed under these operations as a class. |
| Example: `{aⁿbᵐ | n,m ≥ 0}` | Example: `{aⁿbⁿ | n ≥ 0}` |

**Important:** A regular language can be finite or infinite.

### 6.4 How to Identify a Non-Regular Language?

Common techniques include:

1. Pumping Lemma.
2. Myhill-Nerode Theorem.
3. Closure properties of regular languages.
4. Contradiction using known non-regular languages.

For BPSC TRE, the Pumping Lemma and closure properties are especially important.

---

## 7. Closure Properties of Regular Languages

### 7.1 Meaning of Closure Property

A class of languages is said to be closed under an operation if applying that operation to languages in the class always produces a language belonging to the same class.

Regular languages are closed under several operations.

### 7.2 Important Closure Properties

| Operation | Closure Property |
|---|---|
| Union | Yes |
| Intersection | Yes |
| Complement | Yes |
| Difference | Yes |
| Concatenation | Yes |
| Kleene Star | Yes |
| Positive Closure | Yes |
| Reversal | Yes |
| Homomorphism | Yes |
| Inverse Homomorphism | Yes |

### 7.3 Union

If L1 and L2 are regular, then:

`L1 ∪ L2`

is also regular.

**Example:**

L1 = {a}

L2 = {b}

L1 ∪ L2 = {a, b}

### 7.4 Intersection

If L1 and L2 are regular, then:

`L1 ∩ L2`

is also regular.

**Example:**

L1 = strings ending in 0.

L2 = strings starting with 1.

Their intersection is regular.

### 7.5 Complement

If L is regular over alphabet Σ, then:

`Σ* - L`

is also regular.

For a complete DFA, complement is obtained by interchanging final and non-final states.

**Important:** A DFA must be complete before simply interchanging its final and non-final states.

### 7.6 Difference

If L1 and L2 are regular, then:

`L1 - L2`

is also regular.

Because:

`L1 - L2 = L1 ∩ complement(L2)`

### 7.7 Concatenation

If L1 and L2 are regular, then:

`L1L2`

is also regular.

### 7.8 Kleene Star

If L is regular, then:

`L*`

is also regular.

### 7.9 Reversal

If L is regular, then its reverse language Lᴿ is also regular.

For example:

If L = {ab, ba}

Then:

Lᴿ = {ba, ab}

### 7.10 Important Exam Points

- Regular languages are closed under union.
- Regular languages are closed under intersection.
- Regular languages are closed under complement.
- Regular languages are closed under concatenation.
- Regular languages are closed under Kleene Star.
- The intersection of two regular languages is always regular.
- The union of two regular languages is always regular.

**Remember:** Closure properties can be used to prove that certain languages are regular or to derive contradictions when testing non-regularity.

---

## 8. Pigeonhole Principle

### 8.1 Definition

The **Pigeonhole Principle** states:

If n+1 objects are placed into n boxes, at least one box must contain more than one object.

In simple words:

If the number of objects is greater than the number of boxes, at least one box contains multiple objects.

### 8.2 Mathematical Form

If:

- Number of objects = n+1
- Number of boxes = n

Then at least one box contains two or more objects.

### 8.3 Example

Suppose there are 10 students and 9 classrooms.

At least one classroom must contain at least two students if every student is assigned to a classroom.

### 8.4 Application in Automata Theory

The Pigeonhole Principle is used in the proof of the Pumping Lemma.

Suppose a DFA has p states and reads a string containing at least p symbols.

While processing the first p symbols, the automaton visits p+1 states, including the initial state.

Since there are only p states, at least one state must be visited more than once.

This repeated state creates a loop.

That loop is the basic idea behind the Pumping Lemma.

**Important:** The Pigeonhole Principle helps establish that a sufficiently long string processed by a finite automaton must contain a repeated state.

---

## 9. Pumping Lemma for Regular Languages

### 9.1 Introduction

The Pumping Lemma is a mathematical property of all regular languages.

It is mainly used to prove that a language is **not regular**.

### 9.2 Statement of Pumping Lemma

If L is an infinite regular language, then there exists a positive integer p (called the pumping length) such that every string s ∈ L with:

`|s| ≥ p`

can be divided into three parts:

`s = xyz`

such that the following conditions are satisfied:

| Condition | Meaning |
|---|---|
| `|xy| ≤ p` | The length of xy is at most p. |
| `|y| ≥ 1` | y must contain at least one symbol. |
| `xyⁱz ∈ L` for all i ≥ 0 | Repeating or removing y must keep the string in L. |

### 9.3 Explanation of Pumping Lemma

A sufficiently long string accepted by a finite automaton must contain a repeated state.

The repeated section creates a loop.

The automaton can travel around this loop:
- Zero times.
- One time.
- Two times.
- Three times.
- Any number of times.

Therefore, the corresponding part of the string can be removed or repeated without changing acceptance.

### 9.4 Three Important Conditions

For a string:

`s = xyz`

Remember:

1. `|xy| ≤ p`
2. `|y| ≥ 1`
3. `xyⁱz ∈ L` for every integer i ≥ 0.

**Important:** The value of i can be 0, 1, 2, 3, and so on.

- i = 0: y is removed.
- i = 1: Original string.
- i = 2: y is repeated once.
- i = 3: y is repeated twice.

### 9.5 Important Facts About Pumping Lemma

1. Pumping Lemma is a necessary condition for regular languages.
2. It is mainly used to prove non-regularity.
3. It cannot be used to prove that a language is regular.
4. Not every language satisfying the Pumping Lemma is necessarily regular.
5. The pumping length p depends on the language.
6. The decomposition of a string must satisfy all three conditions.

### 9.6 Steps to Prove a Language is Non-Regular

1. Assume that the language L is regular.
2. According to the Pumping Lemma, a pumping length p exists.
3. Choose a suitable string s ∈ L with |s| ≥ p.
4. Divide the string into xyz, satisfying the pumping conditions.
5. Use the condition `|xy| ≤ p` to identify the possible form of y.
6. Choose a suitable value of i, usually i = 0 or i = 2.
7. Show that the pumped string does not belong to L.
8. This contradicts the Pumping Lemma.
9. Therefore, L is non-regular.

### 9.7 Example 1: Prove L = {0ⁿ1ⁿ | n ≥ 0} is Non-Regular

**Given:**

`L = {0ⁿ1ⁿ | n ≥ 0}`

It contains strings such as:

- ε
- 01
- 0011
- 000111
- 00001111

**Step 1: Assume that L is regular.**

According to the Pumping Lemma, a pumping length p exists.

**Step 2: Choose a string.**

Choose:

`s = 0ᵖ1ᵖ`

Clearly:

- s belongs to L.
- |s| = 2p.
- |s| ≥ p.

**Step 3: Divide the string.**

According to the Pumping Lemma:

`s = xyz`

Where:

- |xy| ≤ p
- |y| ≥ 1

Since the first p symbols are all zeros, y must contain only zeros.

Therefore:

`y = 0ᵏ`, where k ≥ 1.

**Step 4: Pump down.**

Choose:

`i = 0`

Then:

`xy⁰z = xz`

The number of zeros decreases, but the number of ones remains unchanged.

The resulting string has fewer zeros than ones.

Therefore:

`xz ∉ L`

**Step 5: Contradiction.**

This contradicts the Pumping Lemma.

Hence:

**L = {0ⁿ1ⁿ | n ≥ 0} is Non-Regular.**

### 9.8 Example 2: Prove L = {aⁿbⁿcⁿ | n ≥ 0} is Non-Regular

**Given:**

`L = {aⁿbⁿcⁿ | n ≥ 0}`

Assume L is regular.

Let p be its pumping length.

Choose:

`s = aᵖbᵖcᵖ`

Since |xy| ≤ p, both x and y lie within the first p symbols, which are all a's.

Since |y| ≥ 1:

`y = aᵏ`, where k ≥ 1.

Pump down by choosing i = 0.

The resulting string contains:

- Fewer a's.
- p b's.
- p c's.

The three counts are no longer equal.

Therefore, the pumped string is not in L.

This contradicts the Pumping Lemma.

**Conclusion:** L is Non-Regular.

### 9.9 Common Mistakes in Pumping Lemma Questions

| Mistake | Correct Concept |
|---|---|
| Choosing y as an empty string | y must contain at least one symbol. |
| Ignoring `|xy| ≤ p` | This condition restricts the position of y. |
| Checking only one arbitrary decomposition | The proof must handle every valid decomposition. |
| Using Pumping Lemma to prove regularity | It cannot establish regularity. |
| Forgetting i = 0 | Pumping down is often useful. |

**Exam Tip:** In most standard non-regularity proofs, choose a string whose first p symbols have a simple structure, such as `0ᵖ1ᵖ`.

---

## 10. Applications of Pumping Lemma

The Pumping Lemma is mainly applied to prove that a language is not regular.

### 10.1 Common Languages Tested Using Pumping Lemma

| Language | Result |
|---|---|
| `{0ⁿ1ⁿ | n ≥ 0}` | Non-Regular |
| `{aⁿbⁿ | n ≥ 0}` | Non-Regular |
| `{aⁿbⁿcⁿ | n ≥ 0}` | Non-Regular |
| `{ww | w ∈ {0,1}*}` | Non-Regular |
| `{0ⁿ | n is prime}` | Non-Regular |
| `{0ⁿ | n ≥ 0}` | Regular |
| `{aⁿbᵐ | n,m ≥ 0}` | Regular |

### 10.2 Example: Language of Equal Number of Zeros and Ones

Consider:

`L = {w ∈ {0,1}* | number of 0s = number of 1s}`

This language is non-regular.

**Reason:**

A finite automaton has only a finite number of states and cannot remember an unlimited difference between the number of zeros and ones.

A formal proof can be obtained using the Pumping Lemma or Myhill-Nerode Theorem.

### 10.3 Important Limitation

The Pumping Lemma is not a complete test for regularity.

If a language satisfies the pumping condition, it does not necessarily mean that the language is regular.

It is primarily a tool for proving non-regularity.

---

## 11. Decidability and Decision Properties of Regular Languages

### 11.1 Introduction to Decidability

A decision problem is called decidable if an algorithm exists that always terminates and gives a correct Yes/No answer.

Regular languages have several decidable properties.

### 11.2 Important Decision Properties

| Decision Problem | Question |
|---|---|
| Membership | Does a given string belong to the language? |
| Emptiness | Is the language empty? |
| Finiteness | Does the language contain a finite number of strings? |
| Equivalence | Do two automata accept the same language? |
| Inclusion | Is one language a subset of another? |
| Universality | Does the language contain all strings over the alphabet? |
| Disjointness | Do two languages have no common strings? |

### 11.3 Membership Problem

**Question:** Does a string w belong to language L?

For a DFA, process the input string from the initial state.

If the final state reached after reading the entire string is an accepting state, the answer is YES.

Otherwise, the answer is NO.

**Example:**

If a DFA accepts all binary strings ending in 1:

- `101` → Accepted.
- `100` → Rejected.

Membership is decidable for regular languages.

### 11.4 Emptiness Problem

**Question:** Is L = ∅?

A DFA accepts an empty language if no final state is reachable from the initial state.

**Method:**

1. Start from the initial state.
2. Find all reachable states.
3. Check whether any final state is reachable.
4. If no final state is reachable, the language is empty.

**Result:** Decidable.

### 11.5 Finiteness Problem

**Question:** Does the language contain a finite number of strings?

For a DFA, the language is infinite if there is a cycle:
- Reachable from the initial state.
- From which a final state can be reached.

If such a cycle exists, it can be repeated any number of times, producing infinitely many accepted strings.

If no such cycle exists, the language is finite.

**Result:** Decidable.

### 11.6 Equivalence Problem

**Question:** Do two finite automata accept exactly the same language?

For two automata A1 and A2:

`L(A1) = L(A2)`

Equivalence can be checked using the symmetric difference:

`(L1 - L2) ∪ (L2 - L1)`

If this language is empty, both automata are equivalent.

**Result:** Decidable.

### 11.7 Inclusion Problem

**Question:** Is L1 a subset of L2?

Mathematically:

`L1 ⊆ L2`

This can be checked by testing whether:

`L1 ∩ complement(L2) = ∅`

If the resulting language is empty, L1 is a subset of L2.

**Result:** Decidable.

### 11.8 Universality Problem

**Question:** Does an automaton accept every possible string over alphabet Σ?

Mathematically:

`L = Σ*`

It can be checked by testing whether the complement language is empty.

`complement(L) = ∅`

**Result:** Decidable.

### 11.9 Disjointness Problem

**Question:** Do two languages have any common string?

Two languages L1 and L2 are disjoint if:

`L1 ∩ L2 = ∅`

For regular languages, this can be checked using a product automaton and reachability analysis.

**Result:** Decidable.

### 11.10 Summary of Decision Properties

| Property | Decidable for Regular Languages? |
|---|---|
| Membership | Yes |
| Emptiness | Yes |
| Finiteness | Yes |
| Equivalence | Yes |
| Inclusion | Yes |
| Universality | Yes |
| Disjointness | Yes |

**Important:** All the above decision problems are decidable for regular languages.

---

## 12. Finite Automata and Regular Languages: Important Concepts

### 12.1 Relationship

The following concepts are equivalent in terms of expressive power:

- Regular Expression.
- Deterministic Finite Automaton (DFA).
- Non-Deterministic Finite Automaton (NFA).
- ε-NFA.
- Generalized Transition Graph.

All these models describe or recognize regular languages.

### 12.2 Important Theorems

| Theorem | Main Concept |
|---|---|
| Kleene's Theorem | Equivalence of Regular Expressions and Finite Automata |
| Arden's Theorem | Solving regular expression equations |
| Pumping Lemma | Necessary property of regular languages |
| Pigeonhole Principle | Foundation for repeated-state argument in Pumping Lemma |

---

## 13. Important Formulas and Facts for BPSC TRE 4.0

| Topic | Important Fact |
|---|---|
| Kleene Star | R* = ε + RR* |
| Positive Closure | R+ = RR* |
| Empty Language | L(∅) = ∅ |
| Empty String | L(ε) = {ε} |
| Star of Empty Language | ∅* = ε |
| Star of Empty String | ε* = ε |
| Arden's Theorem | R = Q + RP ⇒ R = QP* |
| Arden's Theorem | R = PR + Q ⇒ R = P*Q |
| Pumping Lemma | s = xyz |
| Pumping Condition 1 | |xy| ≤ p |
| Pumping Condition 2 | |y| ≥ 1 |
| Pumping Condition 3 | xyⁱz ∈ L, i ≥ 0 |
| Kleene's Theorem | RE ↔ FA |
| Regular Language | Accepted by a finite automaton |
| Non-Regular Language | Cannot be accepted by any finite automaton |

---

## 14. Quick Revision

1. A regular expression represents a regular language.
2. The three basic operations are union, concatenation and Kleene Star.
3. Kleene Star means zero or more repetitions.
4. Positive closure means one or more repetitions.
5. Kleene Star always includes ε.
6. `∅` means empty language, whereas ε means empty string.
7. Operator precedence: Star → Concatenation → Union.
8. Transition Graph represents transitions between states.
9. Kleene's Theorem establishes equivalence between regular expressions and finite automata.
10. Arden's Theorem is used to solve regular expression equations.
11. Arden's Theorem requires ε not to belong to the language represented by P.
12. Regular languages are closed under union, intersection, complement and concatenation.
13. Pigeonhole Principle is used in the reasoning behind the Pumping Lemma.
14. Pumping Lemma is mainly used to prove non-regularity.
15. Pumping Lemma cannot prove that a language is regular.
16. Every regular language has a finite automaton.
17. Membership, emptiness, finiteness and equivalence are decidable for regular languages.
18. A DFA language is infinite if there is a reachable cycle from which a final state can be reached.

---

## 15. Most Important Topics for BPSC TRE 4.0

Focus particularly on the following topics:

| Priority | Topic | Important Areas |
|---|---|---|
| Very High | Regular Expressions | Operations, precedence, language identification |
| Very High | Kleene's Theorem | Equivalence of RE and FA |
| Very High | Arden's Theorem | Statement, conditions and numerical problems |
| Very High | Pumping Lemma | Conditions and non-regularity proofs |
| High | Closure Properties | Union, intersection, complement, concatenation |
| High | Decision Properties | Membership, emptiness, finiteness and equivalence |
| High | Transition Graph | Representation and state elimination |
| High | Pigeonhole Principle | Application in Pumping Lemma |
| Medium | Regular vs Non-Regular Languages | Examples and differences |
| Medium | State Elimination | Conversion of FA into RE |
---

**The Dheeraj Academy | Learn Concepts. Practice Questions. Achieve Success.**
