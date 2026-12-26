
# BPSC TRE 4.0 – PGT Computer Science
## Theory of Computation – Practice Set 02

**The Dheeraj Academy**

| Details | Information |
|---|---|
| Subject | Theory of Computation |
| Practice Set | 02 |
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
6. Try solving the questions before checking the answers.

---

## Question 01

What is the maximum number of states in a DFA obtained by converting an NFA having n states using subset construction?

A. n  
B. n²  
C. 2ⁿ  
D. 2n  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 2ⁿ**

**Explanation:**

In subset construction, each DFA state represents a subset of NFA states.

If an NFA contains n states, the total number of possible subsets is:

2ⁿ

Therefore, the maximum number of DFA states is 2ⁿ.

</details>

---

## Question 02

Which of the following is true about an ε-NFA?

A. It can change states without consuming any input symbol.  
B. It cannot contain final states.  
C. It is more powerful than a Turing Machine.  
D. It cannot be converted into a DFA.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. It can change states without consuming any input symbol.**

**Explanation:**

An ε-NFA allows transitions without consuming an input symbol.

These transitions are called epsilon transitions.

An ε-NFA can be converted into an equivalent NFA or DFA and recognizes regular languages.

</details>

---

## Question 03

What is the purpose of ε-closure in an ε-NFA?

A. To find all final states  
B. To find all states reachable through zero or more ε-transitions  
C. To remove all input symbols  
D. To minimize the number of states  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To find all states reachable through zero or more ε-transitions**

**Explanation:**

The ε-closure of a state q is the set of all states reachable from q using zero or more epsilon transitions.

It always includes the state q itself.

It is an important concept in converting ε-NFA into DFA.

</details>

---

## Question 04

Which regular expression represents all binary strings containing exactly one occurrence of 1?

A. 0*10*  
B. 1*0*  
C. (0+1)*  
D. 0*11*  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. 0*10***

**Explanation:**

The expression 0*10* represents:
- Zero or more zeros before 1.
- Exactly one occurrence of 1.
- Zero or more zeros after 1.

Examples: 1, 01, 10, 00100.

Therefore, it accepts all binary strings containing exactly one 1.

</details>

---

## Question 05

Which of the following regular expressions represents all strings over {a,b} that end with ab?

A. (a+b)*ab  
B. ab(a+b)*  
C. (ab)*  
D. a*b*  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. (a+b)*ab**

**Explanation:**

(a+b)* represents any sequence of a and b.

Appending ab ensures that every accepted string ends with ab.

Examples: ab, aab, bab, aaab, bbab.

</details>

---

## Question 06

Which of the following languages is finite?

A. L = {aⁿ | n ≥ 0}  
B. L = {a, aa, aaa, aaaa}  
C. L = {0,1}*  
D. L = (ab)*  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. L = {a, aa, aaa, aaaa}**

**Explanation:**

A finite language contains a limited number of strings.

Option B contains exactly four strings.

The other options describe infinite languages.

</details>

---

## Question 07

Which of the following is a correct statement regarding DFA minimization?

A. Every state must be removed.  
B. Equivalent states can be merged.  
C. The number of states always increases.  
D. A DFA cannot be minimized.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Equivalent states can be merged.**

**Explanation:**

DFA minimization reduces the number of states without changing the language accepted by the automaton.

Equivalent states are merged into a single state.

The resulting DFA is minimal and equivalent to the original DFA.

</details>

---

## Question 08

Which of the following is the correct definition of a complete DFA?

A. Every state has exactly one transition for every input symbol.  
B. Every state must be a final state.  
C. It must have exactly one initial state and no final state.  
D. It must contain epsilon transitions.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Every state has exactly one transition for every input symbol.**

**Explanation:**

A complete DFA has a defined transition for every combination of state and input symbol.

If a transition is missing, a dead state can be introduced to make the DFA complete.

</details>

---

## Question 09

Which of the following is the correct relationship between regular languages and context-free languages?

A. Every regular language is context-free.  
B. Every context-free language is regular.  
C. Both classes are unrelated.  
D. No regular language is context-free.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Every regular language is context-free.**

**Explanation:**

Every regular language is also a context-free language.

However, every context-free language is not regular.

Relationship:

Regular Languages ⊂ Context-Free Languages.

Example: {aⁿbⁿ | n ≥ 0} is context-free but not regular.

</details>

---

## Question 10

Which normal form requires every production in a CFG to be of the form A → BC or A → a, with a possible exception for the start symbol?

A. Greibach Normal Form  
B. Chomsky Normal Form  
C. Regular Normal Form  
D. Backus-Naur Form  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Chomsky Normal Form**

**Explanation:**

In Chomsky Normal Form (CNF), productions have the following forms:

1. A → BC
2. A → a
3. S → ε (if ε belongs to the language, with the usual restriction that S does not occur on a right-hand side).

Here A, B and C are non-terminals, and a is a terminal.

</details>

---

## Question 11

Which of the following is the correct production form in Greibach Normal Form?

A. A → BC  
B. A → aα  
C. AB → CD  
D. A → ε only  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. A → aα**

**Explanation:**

In Greibach Normal Form (GNF), every production is of the form:

A → aα

Where:
- a is a terminal.
- α is a possibly empty sequence of non-terminals.

The right-hand side must begin with a terminal.

</details>

---

## Question 12

Which of the following is a property of a Context-Free Grammar?

A. Its left-hand side contains exactly one non-terminal.  
B. Its left-hand side always contains two non-terminals.  
C. It cannot generate ε.  
D. It generates only regular languages.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Its left-hand side contains exactly one non-terminal.**

**Explanation:**

A CFG production is written as:

A → α

The left-hand side contains exactly one non-terminal.

The right-hand side may contain terminals and non-terminals, including ε.

</details>

---

## Question 13

Which language is accepted by a deterministic finite automaton?

A. {aⁿbⁿ | n ≥ 0}  
B. {ww | w ∈ {0,1}*}  
C. {0,1}*  
D. {aⁿbⁿcⁿ | n ≥ 0}  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. {0,1}***

**Explanation:**

The language {0,1}* contains every possible binary string, including the empty string.

It is a regular language and can be accepted by a DFA.

The other listed languages are non-regular.

</details>

---

## Question 14

Which of the following is true about a Pushdown Automaton?

A. It has a finite stack.  
B. It has an unbounded stack in the standard theoretical model.  
C. It cannot read input symbols.  
D. It is equivalent to a DFA in computational power.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. It has an unbounded stack in the standard theoretical model.**

**Explanation:**

A PDA has an additional stack memory.

The stack can grow as needed and is used to store information while processing the input.

This additional memory enables a PDA to recognize context-free languages.

</details>

---

## Question 15

Which of the following languages is NOT context-free?

A. {aⁿbⁿ | n ≥ 0}  
B. {aⁿbⁿcⁿ | n ≥ 0}  
C. {aⁿbᵐ | n,m ≥ 0}  
D. (a+b)*  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. {aⁿbⁿcⁿ | n ≥ 0}**

**Explanation:**

The language requires equal numbers of a, b and c in the specified order.

A standard PDA has only one stack and cannot generally maintain the two independent comparisons required.

Therefore, this language is not context-free.

</details>

---

## Question 16

What is the main purpose of a Turing Machine?

A. To recognize only regular languages  
B. To model general computation  
C. To recognize only finite languages  
D. To perform only arithmetic operations  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To model general computation**

**Explanation:**

A Turing Machine is a mathematical model of general computation.

It has an unbounded tape, a read/write head and finite control.

It is used to study computability, decidability and computational complexity.

</details>

---

## Question 17

Which of the following describes a recursively enumerable language?

A. A language accepted by a Turing Machine.  
B. A language that must always be regular.  
C. A language that cannot be recognized by any machine.  
D. A language accepted only by a DFA.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A language accepted by a Turing Machine.**

**Explanation:**

A recursively enumerable language is also called a Turing-recognizable language.

A Turing Machine:
- Accepts strings belonging to the language.
- May reject or loop forever for strings not belonging to the language.

It is not necessary for the machine to halt on every input.

</details>

---

## Question 18

Which of the following is an example of a decidable language?

A. The language accepted by a DFA  
B. The Halting Problem language  
C. An undecidable language  
D. None of the above  
E. More than one of the above  
F. All of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. The language accepted by a DFA**

**Explanation:**

A language is decidable if a Turing Machine halts on every input and correctly determines membership.

Every regular language is decidable because a DFA always finishes processing a finite input string.

The general Halting Problem is undecidable.

</details>

---

## Question 19

Which of the following problems is undecidable?

A. Membership problem for DFA  
B. Equivalence problem for DFA  
C. Halting Problem for Turing Machines  
D. Membership problem for regular expressions  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Halting Problem for Turing Machines**

**Explanation:**

The Halting Problem asks whether a given Turing Machine will halt on a particular input.

Alan Turing proved that there is no general algorithm that can solve this problem for every possible machine and input.

Therefore, it is undecidable.

The other listed problems are decidable.

</details>

---

## Question 20

Which of the following statements regarding the Chomsky hierarchy is correct?

A. Every regular language is context-free.  
B. Every context-free language is context-sensitive.  
C. Every context-sensitive language is recursively enumerable.  
D. All of the above.  
E. More than one of the above.  
F. None of the above.  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**

The Chomsky hierarchy follows this inclusion relationship:

Regular ⊂ Context-Free ⊂ Context-Sensitive ⊂ Recursively Enumerable.

Therefore, all three statements are correct.

</details>

---

## Topics Covered

1. NFA to DFA Conversion
2. Epsilon-NFA and Epsilon Closure
3. Regular Expressions
4. DFA Minimization
5. Complete DFA
6. Context-Free Grammar
7. Chomsky Normal Form
8. Greibach Normal Form
9. Pushdown Automata
10. Turing Machines
11. Decidability and Undecidability
12. Chomsky Hierarchy

---

**The Dheeraj Academy**

*Learn. Practice. Improve. Succeed.*

**BPSC TRE 4.0 – PGT Computer Science**
