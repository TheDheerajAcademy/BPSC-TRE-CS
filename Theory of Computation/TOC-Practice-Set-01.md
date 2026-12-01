
# BPSC TRE 4.0 – PGT Computer Science
## Theory of Computation – Practice Set 01

**The Dheeraj Academy**

| Details | Information |
|---|---|
| Subject | Theory of Computation |
| Practice Set | 01 |
| Total Questions | 20 |
| Total Marks | 20 |
| Difficulty | Easy to Moderate |
| Exam | BPSC TRE 4.0 PGT Computer Science |

---

## Instructions

1. This practice set contains 20 multiple-choice questions.
2. Each question carries 1 mark.
3. Select the most appropriate option.
4. Click on **Show Answer & Explanation** to reveal the correct answer and its explanation.
5. Options include:
   - More than one of the above
   - None of the above
6. Try to solve all questions before checking the answers.

---

## Question 01

Which of the following computational models recognizes regular languages?

A. Pushdown Automaton  
B. Finite Automaton  
C. Turing Machine only  
D. Linear Bounded Automaton  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Finite Automaton**

**Explanation:**

A Finite Automaton (FA) is a computational model used to recognize regular languages.

There are two major types:
- Deterministic Finite Automaton (DFA)
- Nondeterministic Finite Automaton (NFA)

Both DFA and NFA have equivalent computational power.

</details>

---

## Question 02

Which of the following languages is NOT regular?

A. L = {0, 1}*  
B. L = 0*1*  
C. L = {0ⁿ1ⁿ | n ≥ 0}  
D. L = (01)*  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. L = {0ⁿ1ⁿ | n ≥ 0}**

**Explanation:**

The language requires an equal number of 0s followed by 1s.

A finite automaton cannot remember an unlimited number of 0s to match them with 1s.

Therefore, this language is not regular.

It can be recognized by a Pushdown Automaton.

</details>

---

## Question 03

Which theorem is commonly used to prove that a language is not regular?

A. Myhill-Nerode Theorem  
B. Pumping Lemma  
C. Bayes' Theorem  
D. De Morgan's Theorem  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Pumping Lemma**

**Explanation:**

The Pumping Lemma is commonly used to prove that a language is not regular.

According to the lemma, sufficiently long strings in every regular language can be divided into three parts:

w = xyz

Subject to:
1. |xy| ≤ p
2. |y| > 0
3. xyⁱz ∈ L for every i ≥ 0

A contradiction with these conditions proves that a language is not regular.

</details>

---

## Question 04

What is the minimum number of states required in a DFA that accepts all binary strings ending with 1?

A. 1  
B. 2  
C. 3  
D. 4  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. 2**

**Explanation:**

Two states are sufficient:

- q0: The string does not end with 1. Initial and non-final state.
- q1: The string ends with 1. Final state.

The DFA changes states depending on the last input symbol.

Therefore, the minimum number of states is 2.

</details>

---

## Question 05

Which of the following is equivalent in computational power to a DFA?

A. NFA  
B. PDA  
C. LBA  
D. None of the above  
E. More than one of the above  
F. All of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. NFA**

**Explanation:**

DFA and NFA are equivalent in computational power.

Both recognize exactly the class of regular languages.

Every NFA can be converted into an equivalent DFA using the subset construction method.

</details>

---

## Question 06

What does the regular expression (a + b)* represent?

A. Strings containing only a  
B. Strings containing only b  
C. All possible strings over {a, b}, including ε  
D. Strings starting with a only  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. All possible strings over {a, b}, including ε**

**Explanation:**

The symbol + represents union, while * represents Kleene closure.

(a + b)* generates all possible combinations of a and b, including:

ε, a, b, aa, ab, ba, bb, aaa, etc.

The empty string is also included because of Kleene star.

</details>

---

## Question 07

Which of the following statements about regular languages is correct?

A. Regular languages are closed under union.  
B. Regular languages are closed under intersection.  
C. Regular languages are closed under complement.  
D. All of the above.  
E. More than one of the above.  
F. None of the above.  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**

Regular languages satisfy several closure properties.

They are closed under:
- Union
- Intersection
- Complement
- Difference
- Concatenation
- Kleene Star
- Reversal

Therefore, all three statements are correct.

</details>

---

## Question 08

Which automaton is used to recognize context-free languages?

A. DFA  
B. NFA  
C. Pushdown Automaton  
D. Finite State Machine  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Pushdown Automaton**

**Explanation:**

A Pushdown Automaton (PDA) is an extension of a finite automaton with an additional stack memory.

It is used to recognize context-free languages.

A nondeterministic PDA recognizes exactly the class of context-free languages.

</details>

---

## Question 09

Which of the following is a valid production rule in a Context-Free Grammar?

A. A → aB  
B. AB → a  
C. aA → B  
D. AB → CD  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A → aB**

**Explanation:**

A Context-Free Grammar (CFG) has productions of the form:

A → α

Where:
- A is a single non-terminal.
- α is any string of terminals and/or non-terminals, including ε.

The left-hand side must contain exactly one non-terminal.

</details>

---

## Question 10

Which of the following languages is context-free but not regular?

A. {aⁿbⁿ | n ≥ 0}  
B. (a + b)*  
C. a*b*  
D. (ab)*  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. {aⁿbⁿ | n ≥ 0}**

**Explanation:**

The language requires equal numbers of a's followed by b's.

A PDA can recognize it using its stack.

However, a finite automaton cannot remember an unlimited number of a's.

Therefore, it is context-free but not regular.

</details>

---

## Question 11

Which of the following is the correct Chomsky hierarchy?

A. Type 0 ⊂ Type 1 ⊂ Type 2 ⊂ Type 3  
B. Type 3 ⊂ Type 2 ⊂ Type 1 ⊂ Type 0  
C. Type 2 ⊂ Type 3 ⊂ Type 1 ⊂ Type 0  
D. Type 1 ⊂ Type 0 ⊂ Type 2 ⊂ Type 3  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Type 3 ⊂ Type 2 ⊂ Type 1 ⊂ Type 0**

**Explanation:**

The Chomsky hierarchy consists of four types:

- Type 3: Regular Grammar
- Type 2: Context-Free Grammar
- Type 1: Context-Sensitive Grammar
- Type 0: Unrestricted Grammar

The inclusion relationship is:

Regular ⊂ Context-Free ⊂ Context-Sensitive ⊂ Recursively Enumerable.

</details>

---

## Question 12

Which of the following is a feature of a Turing Machine?

A. It has a finite control unit.  
B. It has an unbounded tape in the standard model.  
C. It has a read/write head.  
D. All of the above.  
E. More than one of the above.  
F. None of the above.  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**

A standard Turing Machine consists of:

1. Finite control.
2. An unbounded tape.
3. A read/write head.
4. A transition function.

It is a powerful mathematical model of computation.

</details>

---

## Question 13

Which of the following symbols represents the empty string?

A. ∅  
B. ε  
C. Σ  
D. {∅}  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. ε**

**Explanation:**

ε represents the empty string, which has length zero.

Important differences:

- ε = Empty string
- ∅ = Empty language (no strings)
- {ε} = A language containing exactly one string, the empty string.

These concepts are frequently tested in Theory of Computation.

</details>

---

## Question 14

Which of the following statements about a DFA is correct?

A. It can have multiple transitions for the same input symbol from one state.  
B. It has exactly one transition for each state and input symbol in a complete DFA.  
C. It uses an auxiliary stack.  
D. It has unlimited memory.  
E. More than one of the above.  
F. None of the above.  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. It has exactly one transition for each state and input symbol in a complete DFA.**

**Explanation:**

A Deterministic Finite Automaton follows deterministic transitions.

For every state and input symbol, there is exactly one next state in a complete DFA.

Unlike an NFA, a DFA cannot have multiple possible transitions for the same state and input symbol.

</details>

---

## Question 15

Which of the following operations preserves regularity?

A. Union  
B. Concatenation  
C. Kleene Star  
D. All of the above  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**

Regular languages are closed under:

- Union
- Concatenation
- Kleene Star

If L1 and L2 are regular languages, then:

- L1 ∪ L2 is regular.
- L1L2 is regular.
- L1* is regular.

</details>

---

## Question 16

Which of the following is NOT a component of a standard Turing Machine?

A. Tape  
B. Read/Write Head  
C. Finite Control  
D. Stack  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Stack**

**Explanation:**

A standard Turing Machine contains:
- Tape
- Read/write head
- Finite control

A stack is a fundamental component of a Pushdown Automaton, not a standard Turing Machine.

</details>

---

## Question 17

What is the primary purpose of the subset construction method?

A. Convert DFA into PDA  
B. Convert NFA into DFA  
C. Convert CFG into regular expression  
D. Convert PDA into Turing Machine  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Convert NFA into DFA**

**Explanation:**

Subset construction is also called the powerset construction.

It converts an NFA into an equivalent DFA.

Each DFA state represents a subset of states of the original NFA.

The resulting DFA accepts exactly the same language.

</details>

---

## Question 18

Which of the following statements about a Pushdown Automaton is correct?

A. It has a stack as additional memory.  
B. It can recognize context-free languages.  
C. It is more powerful than a finite automaton.  
D. All of the above.  
E. More than one of the above.  
F. None of the above.  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**

A PDA uses a stack to store information.

It can recognize context-free languages.

Since it has additional stack memory, it can recognize some languages that finite automata cannot recognize, such as {aⁿbⁿ | n ≥ 0}.

</details>

---

## Question 19

Which of the following languages is regular?

A. {aⁿbⁿ | n ≥ 0}  
B. {ww | w ∈ {0,1}*}  
C. (ab)*   
D. {0ⁿ1ⁿ | n ≥ 1}  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. (ab)***

**Explanation:**

(ab)* represents zero or more repetitions of the string ab.

Examples:

ε, ab, abab, ababab, etc.

It can be represented by a regular expression, so it is a regular language.

The other listed languages are non-regular.

</details>

---

## Question 20

Which of the following statements is correct regarding DFA and NFA?

A. Every DFA is an NFA.  
B. Every NFA has an equivalent DFA.  
C. Both recognize regular languages.  
D. All of the above.  
E. More than one of the above.  
F. None of the above.  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**

All three statements are correct.

1. A DFA is a special case of an NFA.
2. Every NFA can be converted into an equivalent DFA using subset construction.
3. Both DFA and NFA recognize exactly the regular languages.

Therefore, option D is correct.

</details>

---

**The Dheeraj Academy**

*Learn. Practice. Improve. Succeed.*

**BPSC TRE 4.0 – PGT Computer Science**

