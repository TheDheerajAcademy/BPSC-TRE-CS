# BPSC TRE 4.0 – PGT Computer Science
## Theory of Computation – Practice Set 05

**The Dheeraj Academy**

**Difficulty:** Easy to Moderate  
**Total Questions:** 20  
**Subject:** Theory of Computation

---

## Practice Questions

### Q1. Which of the following languages is accepted by a finite automaton?

A. All regular languages  
B. All context-free languages  
C. All recursively enumerable languages  
D. All context-sensitive languages  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: A. All regular languages**

**Explanation:**  
Finite automata recognize exactly the class of regular languages. Both DFA and NFA have equivalent computational power.

</details>

---

### Q2. The output of a Moore machine depends upon:

A. Current state only  
B. Current input only  
C. Current state and current input  
D. Previous input only  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: A. Current state only**

**Explanation:**  
In a Moore machine, output is associated with states. Therefore, the output depends only on the current state.

In a Mealy machine, output depends on both the current state and current input.

</details>

---

### Q3. Which statement about a Mealy machine is correct?

A. Output is associated with states.  
B. Output is associated with transitions.  
C. It cannot produce output.  
D. It accepts only context-free languages.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: B. Output is associated with transitions.**

**Explanation:**  
In a Mealy machine, output is associated with transitions. Its output depends on the current state and the current input symbol.

</details>

---

### Q4. If a DFA has n states, what is the maximum number of states in its equivalent minimal DFA?

A. n + 1  
B. 2n  
C. n  
D. 2^n  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: C. n**

**Explanation:**  
A DFA with n states can be minimized to a DFA containing at most n states. Minimization never increases the number of states.

</details>

---

### Q5. Which of the following is a regular expression for all binary strings ending with 01?

A. (0+1)* 01  
B. 01 (0+1) *  
C. (01) *  
D. 0* 1*  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: A. (0+1)*01**

**Explanation:**  
(0+1)* represents any combination of 0s and 1s, including the empty string.

Appending 01 ensures that every accepted string ends with 01.

Examples: 01, 001, 101, 1101.

</details>

---

### Q6. Which of the following is a closure property of regular languages?

A. Union  
B. Intersection  
C. Complement  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**  
Regular languages are closed under union, intersection and complement.

They are also closed under concatenation, Kleene star, difference and reversal.

</details>

---

### Q7. The pumping lemma for regular languages is mainly used to:

A. Prove that a language is regular  
B. Prove that certain languages are not regular  
C. Construct a minimal DFA  
D. Convert a CFG into CNF  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: B. Prove that certain languages are not regular**

**Explanation:**  
The pumping lemma gives a necessary property of every regular language.

It is commonly used to prove that a language is not regular by contradiction. Satisfying the pumping lemma alone does not prove that a language is regular.

</details>

---

### Q8. Which of the following languages is context-free but not regular?

A. {aⁿbⁿ | n ≥ 0}  
B. {aⁿ | n ≥ 0}  
C. {0, 1}*  
D. (ab)*  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: A. {aⁿbⁿ | n ≥ 0}**

**Explanation:**  
The language requires an equal number of a's followed by b's.

A pushdown automaton can recognize this language using its stack. However, a finite automaton cannot count an arbitrary number of a's and match them with b's.

Therefore, it is context-free but not regular.

</details>

---

### Q9. Which grammar production represents a unit production?

A. A → a  
B. A → BC  
C. A → B  
D. A → ε  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: C. A → B**

**Explanation:**  
A unit production is a production in which a single non-terminal produces another single non-terminal.

General form: A → B

Here, A and B are non-terminals.

</details>

---

### Q10. Which normal form allows productions of the form A → BC or A → a, with a possible exception for the start symbol?

A. Greibach Normal Form  
B. Chomsky Normal Form  
C. Backus-Naur Form  
D. Extended Normal Form  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: B. Chomsky Normal Form**

**Explanation:**  
In Chomsky Normal Form (CNF), productions generally have one of these forms:

- A → BC
- A → a

Here, A, B and C are non-terminals, and a is a terminal.

The start symbol may also produce ε if the language contains the empty string, subject to the usual CNF restrictions.

</details>

---

### Q11. In Greibach Normal Form (GNF), every production must begin with:

A. A non-terminal  
B. A terminal  
C. An empty string  
D. Two non-terminals  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: B. A terminal**

**Explanation:**  
In GNF, every production has the form:

A → aα

Here:
- A is a non-terminal.
- a is a terminal.
- α is a possibly empty sequence of non-terminals.

</details>

---

### Q12. Which of the following statements about a Pushdown Automaton (PDA) is correct?

A. It uses a stack as auxiliary memory.  
B. It recognizes context-free languages.  
C. It has more computational power than a finite automaton.  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**  
A PDA uses a stack for memory and recognizes context-free languages.

It is more powerful than a finite automaton because the stack allows it to handle certain unbounded counting requirements.

</details>

---

### Q13. Which statement correctly describes a Deterministic Pushdown Automaton (DPDA)?

A. It can have multiple possible moves for the same configuration.  
B. It has deterministic transition behavior.  
C. It is equivalent in power to every NPDA.  
D. It cannot use a stack.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: B. It has deterministic transition behavior.**

**Explanation:**  
A DPDA has at most one possible move for a given state, input condition and stack-top symbol.

A DPDA is less powerful than a general NPDA in language-recognition capability. Not every context-free language can be accepted by a DPDA.

</details>

---

### Q14. Which automaton recognizes context-sensitive languages?

A. Finite Automaton  
B. Pushdown Automaton  
C. Linear Bounded Automaton  
D. Moore Machine  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: C. Linear Bounded Automaton**

**Explanation:**  
A Linear Bounded Automaton (LBA) is a restricted Turing machine whose tape space is bounded linearly by the input length.

It recognizes context-sensitive languages.

</details>

---

### Q15. Which of the following is true about a Turing Machine?

A. It has an infinite tape in the standard model.  
B. It can read and write symbols on its tape.  
C. It can move its tape head according to its transition function.  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:**  
A standard Turing machine has an unbounded tape, a read/write head and a finite control.

Its transition function determines the symbol to write, the next state and the direction of head movement.

</details>

---

### Q16. A language is called recursive if:

A. A Turing machine accepts its strings but may loop forever on other strings.  
B. A Turing machine halts on every input and correctly decides membership.  
C. It is accepted only by a finite automaton.  
D. It is not decidable.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: B. A Turing machine halts on every input and correctly decides membership.**

**Explanation:**  
A recursive language is also called a decidable language.

There exists a Turing machine that:
- Accepts every string belonging to the language.
- Rejects every string not belonging to the language.
- Halts on every input.

</details>

---

### Q17. Which statement about recursively enumerable languages is correct?

A. Every recursively enumerable language is recursive.  
B. Every recursive language is recursively enumerable.  
C. No recursively enumerable language is accepted by a Turing machine.  
D. Recursive and recursively enumerable languages are identical.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: B. Every recursive language is recursively enumerable.**

**Explanation:**  
Every recursive language is recursively enumerable because a decider can also recognize the language.

However, not every recursively enumerable language is recursive. A recognizer may loop forever on inputs that do not belong to the language.

</details>

---

### Q18. Which of the following problems is undecidable?

A. Membership problem for DFA  
B. Emptiness problem for DFA  
C. Equivalence problem for DFA  
D. Halting problem for Turing machines  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: D. Halting problem for Turing machines**

**Explanation:**  
The halting problem asks whether a given Turing machine will eventually halt on a given input.

It is undecidable because no algorithm can correctly determine the answer for every possible Turing machine and input.

The membership, emptiness and equivalence problems for DFAs are decidable.

</details>

---

### Q19. Rice's theorem states that:

A. Every property of a finite automaton is undecidable.  
B. Every non-trivial semantic property of recursively enumerable languages is undecidable.  
C. Every context-free language is regular.  
D. Every Turing machine halts.  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: B. Every non-trivial semantic property of recursively enumerable languages is undecidable.**

**Explanation:**  
Rice's theorem states that every non-trivial property of the language recognized by a Turing machine is undecidable.

A property is non-trivial if it is true for some recursively enumerable languages and false for others.

</details>

---

### Q20. The Post Correspondence Problem (PCP) is:

A. Decidable  
B. Undecidable  
C. A problem related only to finite automata  
D. A problem used to minimize DFA states  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Correct Answer & Explanation</strong></summary>

**Correct Answer: B. Undecidable**

**Explanation:**  
The Post Correspondence Problem is an undecidable problem in Theory of Computation.

It asks whether a sequence of given pairs of strings can be selected, with repetition allowed, such that the concatenated top and bottom strings are equal.

</details>

---

## Topics Covered

1. Finite Automata
2. Moore and Mealy Machines
3. DFA Minimization
4. Regular Expressions
5. Pumping Lemma
6. Context-Free Languages
7. CFG and Normal Forms
8. PDA and DPDA
9. Linear Bounded Automata
10. Turing Machines
11. Recursive and Recursively Enumerable Languages
12. Decidability and Undecidability
13. Rice's Theorem
14. Post Correspondence Problem

---

**The Dheeraj Academy**

*Learn Concepts. Practice Questions. Achieve Success.*

**BPSC TRE 4.0 – PGT Computer Science Preparation**
