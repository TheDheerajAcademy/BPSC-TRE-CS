
# BPSC TRE 4.0 – PGT Computer Science
## Theory of Computation – Practice Set 03

**The Dheeraj Academy**

| Details | Information |
|---|---|
| Subject | Theory of Computation |
| Practice Set | 03 |
| Total Questions | 20 |
| Total Marks | 20 |
| Difficulty | Easy to Moderate |
| Exam | BPSC TRE 4.0 PGT Computer Science |

---

## Instructions

1. Attempt all 20 multiple-choice questions.
2. Each question carries 1 mark.
3. Select the most appropriate option.
4. Click on **Show Answer & Explanation** to reveal the correct answer.
5. Both "More than one of the above" and "None of the above" are included.
6. Attempt the questions before checking the answers.

---

## Question 01

According to the Pumping Lemma for regular languages, which condition must be satisfied?

A. |xy| ≤ p  
B. |y| > 0  
C. xyⁱz ∈ L for all i ≥ 0  
D. All of the above  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**

According to the Pumping Lemma, if L is a regular language, then there exists a pumping length p such that any string w ∈ L with |w| ≥ p can be divided into three parts:

w = xyz

The following conditions must hold:

1. |xy| ≤ p
2. |y| > 0
3. xyⁱz ∈ L for every i ≥ 0.

These conditions are important for proving that a language is not regular.

</details>

---

## Question 02

Which of the following languages is NOT regular?

A. {aⁿ | n ≥ 0}  
B. {aⁿbⁿ | n ≥ 0}  
C. {a,b}*  
D. (ab)*  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. {aⁿbⁿ | n ≥ 0}**

**Explanation:**

The language requires equal numbers of a's followed by b's.

A finite automaton cannot remember an unlimited number of a's to match them with b's.

Therefore, this language is not regular.

It is a context-free language and can be recognized by a PDA.

</details>

---

## Question 03

Which of the following operations can be used to simplify a Context-Free Grammar?

A. Elimination of useless symbols  
B. Elimination of ε-productions  
C. Elimination of unit productions  
D. All of the above  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**

CFG simplification involves several operations:

1. Removing useless symbols.
2. Removing ε-productions, while preserving the empty string if required.
3. Removing unit productions.

These operations help convert a CFG into a simpler equivalent grammar.

</details>

---

## Question 04

What is a unit production in a Context-Free Grammar?

A. A → a  
B. A → BC  
C. A → B  
D. A → ε  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. A → B**

**Explanation:**

A unit production is a production in which one non-terminal produces exactly one non-terminal.

General form:

A → B

Here, A and B are non-terminals.

Example:

S → A  
A → a

The production S → A is a unit production.

</details>

---

## Question 05

Which of the following is a nullable non-terminal?

A. A non-terminal that derives ε  
B. A non-terminal that derives only terminals  
C. A terminal symbol  
D. A non-terminal that never derives any string  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A non-terminal that derives ε**

**Explanation:**

A nullable non-terminal is a non-terminal that can derive the empty string.

Example:

A → ε

Therefore, A is nullable.

Also, if:

S → AB  
A → ε  
B → b

Then S can derive b by eliminating A.

</details>

---

## Question 06

Which of the following grammars is in Chomsky Normal Form?

A. A → BC  
B. A → a  
C. Both A and B  
D. A → aB  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Both A and B**

**Explanation:**

In Chomsky Normal Form (CNF), productions must have one of these forms:

1. A → BC
2. A → a
3. S → ε, under the standard start-symbol restriction.

Here:
- A, B and C are non-terminals.
- a is a terminal.

Therefore, both A and B are valid CNF production forms.

</details>

---

## Question 07

In Greibach Normal Form, every production must have:

A. A terminal as the first symbol on the right-hand side  
B. A non-terminal as the first symbol on the right-hand side  
C. Exactly two terminals  
D. Only ε on the right-hand side  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A terminal as the first symbol on the right-hand side**

**Explanation:**

Greibach Normal Form (GNF) has the production form:

A → aα

Where:
- A is a non-terminal.
- a is a terminal.
- α is a possibly empty sequence of non-terminals.

Every production begins with a terminal.

</details>

---

## Question 08

Which of the following languages can be recognized by a Pushdown Automaton?

A. {aⁿbⁿ | n ≥ 0}  
B. {aⁿbⁿcⁿ | n ≥ 0}  
C. {ww | w ∈ {a,b}*}  
D. None of the above  
E. More than one of the above  
F. All of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. {aⁿbⁿ | n ≥ 0}**

**Explanation:**

A PDA uses a stack to recognize context-free languages.

For {aⁿbⁿ | n ≥ 0}:

1. Push one stack symbol for every a.
2. Pop one stack symbol for every b.
3. Accept when all a's are matched and the input is consumed.

The other two languages are not context-free.

</details>

---

## Question 09

Which of the following is true about a deterministic Pushdown Automaton (DPDA)?

A. It is equivalent in expressive power to an NFA.  
B. It recognizes deterministic context-free languages.  
C. It recognizes every context-free language.  
D. It has no stack.  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. It recognizes deterministic context-free languages.**

**Explanation:**

A DPDA is a deterministic version of a Pushdown Automaton.

It recognizes deterministic context-free languages (DCFLs).

Not every context-free language is deterministic context-free.

Therefore, a DPDA is less powerful than a general nondeterministic PDA.

</details>

---

## Question 10

Which of the following is the correct operation performed by a PDA stack?

A. Push  
B. Pop  
C. Stack operations during computation  
D. All of the above  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**

A Pushdown Automaton uses a stack as additional memory.

Its basic operations include:

- Push: Insert a symbol onto the stack.
- Pop: Remove the top symbol from the stack.
- Inspect the top stack symbol as part of a transition.

These operations help the PDA process context-free languages.

</details>

---

## Question 11

Which of the following statements about a Turing Machine is correct?

A. It has an unbounded tape in the standard model.  
B. It has a read/write head.  
C. It can move its head in both directions in the standard model.  
D. All of the above.  
E. More than one of the above.  
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

A standard Turing Machine contains:

1. An unbounded tape.
2. A read/write head.
3. Finite control.

The head can move left or right according to the transition function.

It can read and write symbols on the tape.

</details>

---

## Question 12

Which of the following is true about a recursively enumerable language?

A. Every recursively enumerable language is regular.  
B. Every recursively enumerable language is decidable.  
C. It is accepted by a Turing Machine.  
D. It is accepted only by a DFA.  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. It is accepted by a Turing Machine.**

**Explanation:**

A recursively enumerable language is recognized by a Turing Machine.

For strings belonging to the language, the machine eventually accepts.

For strings not belonging to the language, it may reject or run forever.

Therefore, every recursively enumerable language need not be decidable.

</details>

---

## Question 13

Which of the following problems is decidable?

A. Halting Problem for Turing Machines  
B. Membership Problem for DFA  
C. General equivalence problem for Turing Machines  
D. None of the above  
E. More than one of the above  
F. All of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Membership Problem for DFA**

**Explanation:**

The membership problem for a DFA asks whether a given string is accepted by the DFA.

It is decidable because we can simulate the DFA on the finite input string and obtain an answer.

The Halting Problem and general equivalence problem for Turing Machines are undecidable.

</details>

---

## Question 14

The Halting Problem was proved undecidable by:

A. Alan Turing  
B. John von Neumann  
C. Noam Chomsky  
D. Alonzo Church only  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Alan Turing**

**Explanation:**

Alan Turing established the undecidability of the Halting Problem in 1936–1937.

The problem asks whether a given program or Turing Machine will eventually halt on a given input.

No general algorithm can correctly solve this problem for every possible machine and input.

</details>

---

## Question 15

Which of the following statements about decidable languages is correct?

A. A Turing Machine must halt on every input.  
B. A Turing Machine may loop forever on every input.  
C. It can only be accepted by an NFA.  
D. It must be a finite language.  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A Turing Machine must halt on every input.**

**Explanation:**

A decidable language is also called a recursive language.

A decider must:
- Accept every string belonging to the language.
- Reject every string not belonging to the language.
- Halt on every input.

This is the main distinction between decidable and merely recursively enumerable languages.

</details>

---

## Question 16

Which of the following statements about the complement of a decidable language is correct?

A. It is always regular.  
B. It is always decidable.  
C. It is always context-free.  
D. It is always finite.  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. It is always decidable.**

**Explanation:**

Decidable languages are closed under complement.

If a Turing Machine decides language L, we can construct another machine that:

- Accepts when the original machine rejects.
- Rejects when the original machine accepts.

Since the original machine always halts, the new machine also always halts.

Therefore, the complement of a decidable language is decidable.

</details>

---

## Question 17

Which of the following statements about the intersection of two regular languages is correct?

A. It is always regular.  
B. It is always context-sensitive but not regular.  
C. It is always undecidable.  
D. It is never regular.  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. It is always regular.**

**Explanation:**

Regular languages are closed under intersection.

If L1 and L2 are regular, then:

L1 ∩ L2 is also regular.

A product construction using the states of two DFAs can be used to construct a DFA for their intersection.

</details>

---

## Question 18

Which of the following statements about the number of states in a minimal DFA is correct?

A. A minimal DFA has the fewest possible states for its language.  
B. Every DFA is already minimal.  
C. A minimal DFA cannot contain a final state.  
D. A minimal DFA must contain exactly two states.  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A minimal DFA has the fewest possible states for its language.**

**Explanation:**

A minimal DFA is an equivalent DFA with the minimum possible number of states.

It can be obtained by:
1. Removing unreachable states.
2. Identifying equivalent states.
3. Merging equivalent states.

The minimal DFA is unique up to renaming of states.

</details>

---

## Question 19

Which of the following is true regarding the Chomsky hierarchy?

A. Type 3 grammars generate regular languages.  
B. Type 2 grammars generate context-free languages.  
C. Type 1 grammars generate context-sensitive languages.  
D. All of the above.  
E. More than one of the above.  
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

The Chomsky hierarchy contains four grammar types:

- Type 0: Unrestricted Grammar
- Type 1: Context-Sensitive Grammar
- Type 2: Context-Free Grammar
- Type 3: Regular Grammar

Therefore, all three statements are correct.

</details>

---

## Question 20

Which of the following statements is correct?

A. Every regular language is decidable.  
B. Every context-free language is decidable.  
C. Every decidable language is recursively enumerable.  
D. All of the above.  
E. More than one of the above.  
F. None of the above.

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above.**

**Explanation:**

All three statements are correct.

1. Every regular language is decidable because a DFA always halts on finite input.
2. Every context-free language is decidable because membership can be determined using algorithms such as CYK (for grammars in CNF).
3. Every decidable language is recursively enumerable because a decider is also a recognizer.

</details>

---

## Topics Covered

1. Pumping Lemma
2. Regular and Non-Regular Languages
3. CFG Simplification
4. Unit Productions
5. Nullable Variables
6. Chomsky Normal Form
7. Greibach Normal Form
8. PDA and DPDA
9. Turing Machine
10. Recursively Enumerable Languages
11. Decidability and Undecidability
12. Closure Properties
13. DFA Minimization
14. Chomsky Hierarchy

---

**The Dheeraj Academy**

*Learn. Practice. Improve. Succeed.*

**BPSC TRE 4.0 – PGT Computer Science**
