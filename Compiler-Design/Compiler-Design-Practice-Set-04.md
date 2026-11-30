# BPSC TRE PGT Computer Science
## Compiler Design – Practice Set 04

**Difficulty:** Easy to Moderate  
**Total Questions:** 30  
**Total Marks:** 30  
**Suggested Time:** 30 Minutes

### Instructions
1. Each question carries 1 mark.
2. Select the most appropriate answer.
3. Option D: More than one of the above.
4. Option E: None of the above.
5. Click on **Show Answer & Explanation** to reveal the correct answer.

---

### Q1. Which of the following compiler phases is responsible for removing comments and whitespace?

A. Syntax Analysis  
B. Lexical Analysis  
C. Semantic Analysis  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Lexical Analysis**

**Explanation:** The lexical analyzer removes unnecessary whitespace and comments (except where they are significant) and converts the source program into tokens.

</details>

### Q2. Which of the following is used to specify tokens in lexical analysis?

A. Regular Expressions  
B. Context-Free Grammar  
C. Pushdown Automata  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Regular Expressions**

**Explanation:** Regular expressions are used to describe token patterns such as identifiers, keywords, operators and numeric constants. Finite automata are commonly used to recognize these patterns.

</details>

### Q3. Which automaton is generally used to recognize tokens efficiently?

A. DFA  
B. Turing Machine  
C. Pushdown Automaton  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. DFA**

**Explanation:** A Deterministic Finite Automaton (DFA) is commonly used in lexical analysis to recognize tokens. Regular expressions can be converted into NFA and then DFA.

</details>

### Q4. Which of the following is NOT a regular language?

A. Set of strings ending with 0 over {0,1}  
B. Set of strings containing an even number of 1s  
C. L = {aⁿbⁿ | n ≥ 0}  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. L = {aⁿbⁿ | n ≥ 0}**

**Explanation:** The language requires equal numbers of a's followed by b's. A finite automaton cannot count an arbitrary number of a's and verify the same number of b's. Therefore, it is not regular, although it is context-free.

</details>

### Q5. Which of the following parsing methods uses a stack?

A. Predictive Parsing  
B. Shift-Reduce Parsing  
C. LR Parsing  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Predictive parsing, shift-reduce parsing and LR parsing use stack-based mechanisms. Their stack operations and parsing strategies differ.

</details>

### Q6. FIRST(A) represents:

A. Terminals that can appear first in strings derived from A  
B. Terminals that appear at the end of every string  
C. All non-terminals of a grammar  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Terminals that can appear first in strings derived from A**

**Explanation:** FIRST(A) contains terminals that can begin strings derived from grammar symbol A. If A can derive ε, then ε is also included in FIRST(A).

</details>

### Q7. FOLLOW(S), where S is the start symbol, always contains:

A. ε  
B. $  
C. All terminals  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. $**

**Explanation:** The end-marker $ is included in FOLLOW of the start symbol because it represents the end of the input string.

</details>

### Q8. Which of the following grammars can be parsed using an LL(1) parser?

A. Grammar with multiple entries in its predictive parsing table  
B. Grammar with unresolved FIRST/FOLLOW conflicts  
C. Grammar with a conflict-free predictive parsing table  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Grammar with a conflict-free predictive parsing table**

**Explanation:** An LL(1) grammar must have a predictive parsing table with no multiple entries in any cell. It uses one lookahead symbol and does not require backtracking.

</details>

### Q9. Which of the following is a bottom-up parser?

A. LL(1)  
B. Recursive Descent  
C. LR(1)  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. LR(1)**

**Explanation:** LR(1) is a bottom-up parsing technique. It scans input from left to right and constructs a rightmost derivation in reverse.

</details>

### Q10. Which parser is more powerful among the following?

A. LL(1)  
B. SLR(1)  
C. Canonical LR(1)  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Canonical LR(1)**

**Explanation:** Canonical LR(1) can recognize a larger class of grammars than SLR(1) and LL(1). It uses one-symbol lookahead in its LR items.

</details>

### Q11. Which of the following is true about LR(0) items?

A. They contain a dot  
B. They represent parser states  
C. They indicate how much of a production has been recognized  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** LR(0) items are productions containing a dot. The dot indicates the parser's progress in recognizing the production. Collections of LR(0) items form states of the LR automaton.

</details>

### Q12. What is the main difference between SLR(1) and CLR(1)?

A. SLR uses FOLLOW sets for reductions  
B. CLR uses one-symbol lookahead in individual LR items  
C. CLR generally has more states than SLR  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** SLR uses LR(0) items and FOLLOW sets to determine reduction entries. CLR uses LR(1) items with individual lookahead symbols and generally produces more states.

</details>

### Q13. LALR parsing is obtained by:

A. Merging LR(1) states with identical LR(0) cores  
B. Removing all lookahead symbols without merging states  
C. Converting every CFG into a regular grammar  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Merging LR(1) states with identical LR(0) cores**

**Explanation:** LALR parsers are constructed by merging canonical LR(1) states that have identical LR(0) cores. This reduces the number of states while retaining lookahead information.

</details>

### Q14. Which of the following conflicts can occur in LR parsing?

A. Shift-Reduce Conflict  
B. Reduce-Reduce Conflict  
C. Both A and B  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Both A and B**

**Explanation:** Two major parsing conflicts are shift-reduce and reduce-reduce conflicts. They occur when the parser cannot make a unique action decision.

</details>

### Q15. Which tool is traditionally used to generate an LALR parser?

A. LEX  
B. YACC  
C. GCC  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. YACC**

**Explanation:** Traditional YACC generates an LALR(1) parser from a grammar specification. LEX is used to generate lexical analyzers.

</details>

### Q16. Which of the following is true about Syntax-Directed Translation?

A. Semantic actions are associated with grammar productions  
B. It can generate intermediate code  
C. It can construct syntax trees  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Syntax-directed translation associates semantic actions with grammar productions. It can be used for syntax-tree construction, type checking and intermediate-code generation.

</details>

### Q17. Which attribute is calculated from the attributes of child nodes?

A. Inherited Attribute  
B. Synthesized Attribute  
C. Global Attribute  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Synthesized Attribute**

**Explanation:** Synthesized attributes are computed using information from child nodes and pass information upward in the syntax tree.

</details>

### Q18. Which of the following is true about an S-attributed definition?

A. It uses only synthesized attributes  
B. It uses only inherited attributes  
C. It cannot be evaluated bottom-up  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. It uses only synthesized attributes**

**Explanation:** S-attributed definitions use only synthesized attributes. They can be evaluated naturally during bottom-up parsing.

</details>

### Q19. Which of the following is a valid postfix expression for A * B + C?

A. AB+C*  
B. ABC+*  
C. AB*C+  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. AB*C+**

**Explanation:** Multiplication has higher precedence than addition.

First: A * B

Then: (A * B) + C

Postfix: AB*C+

</details>

### Q20. Which of the following is NOT a field of a quadruple representation?

A. Operator  
B. Argument 1  
C. Argument 2  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: E. None of the above**

**Explanation:** A quadruple contains four fields:

1. Operator
2. Argument 1
3. Argument 2
4. Result

All options A, B and C are valid fields.

</details>

### Q21. What is the main purpose of backpatching?

A. Filling incomplete jump targets  
B. Removing comments  
C. Allocating CPU registers  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Filling incomplete jump targets**

**Explanation:** Backpatching is used during intermediate code generation to fill in target addresses of jump instructions that are not known when the instructions are first generated.

</details>

### Q22. Which of the following is used to identify common subexpressions in a basic block?

A. DAG  
B. Symbol Table  
C. Lexical Analyzer  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. DAG**

**Explanation:** A Directed Acyclic Graph (DAG) represents expressions and dependencies in a basic block. It helps identify common subexpressions and supports local optimization.

</details>

### Q23. Which of the following is a machine-independent optimization?

A. Constant Folding  
B. Common Subexpression Elimination  
C. Dead Code Elimination  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Constant folding, common subexpression elimination and dead code elimination are machine-independent optimization techniques.

</details>

### Q24. Which of the following is associated with peephole optimization?

A. Replacing inefficient instruction sequences  
B. Examining a small sequence of target instructions  
C. Removing redundant machine instructions  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Peephole optimization examines a small window of target instructions and replaces inefficient or redundant instruction sequences with more efficient ones.

</details>

### Q25. Which of the following is used to represent control flow between basic blocks?

A. Control Flow Graph  
B. Parse Tree  
C. Symbol Table  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Control Flow Graph**

**Explanation:** A Control Flow Graph (CFG) represents the possible flow of control between basic blocks. Nodes represent basic blocks and directed edges represent control transfers.

</details>

### Q26. Which of the following is generally stored in an activation record?

A. Return Address  
B. Local Variables  
C. Function Parameters  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** An activation record may contain return addresses, parameters, local variables, temporary values and saved registers.

</details>

### Q27. Which memory allocation technique supports recursive procedure calls naturally?

A. Static Allocation  
B. Stack Allocation  
C. Fixed Allocation Only  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Stack Allocation**

**Explanation:** Stack allocation creates a separate activation record for each active function call. Therefore, recursive calls can maintain separate local variables and return addresses.

</details>

### Q28. Which of the following is the purpose of register allocation?

A. Assigning variables to CPU registers  
B. Reducing unnecessary memory accesses  
C. Improving execution efficiency  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Register allocation assigns frequently used values to available CPU registers, reducing memory access and improving program execution efficiency.

</details>

### Q29. Which of the following is true about a compiler?

A. It translates source code into target code  
B. It may perform code optimization  
C. It performs lexical and syntax analysis  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** A compiler performs multiple phases, including lexical analysis, syntax analysis, semantic analysis, optimization and code generation.

</details>

### Q30. Which of the following statements about compiler design is correct?

A. Lexical analysis identifies tokens  
B. Syntax analysis checks grammatical structure  
C. Semantic analysis checks program meaning  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** All three statements are correct. These are important compiler phases:

- Lexical Analysis: Token generation.
- Syntax Analysis: Grammatical checking.
- Semantic Analysis: Meaning and type checking.

</details>

---

## Answer Key – Practice Set 04

| Question | Answer | Question | Answer |
|:---:|:---:|:---:|:---:|
| 1 | B | 16 | D |
| 2 | A | 17 | B |
| 3 | A | 18 | A |
| 4 | C | 19 | C |
| 5 | D | 20 | E |
| 6 | A | 21 | A |
| 7 | B | 22 | A |
| 8 | C | 23 | D |
| 9 | C | 24 | D |
| 10 | C | 25 | A |
| 11 | D | 26 | D |
| 12 | D | 27 | B |
| 13 | A | 28 | D |
| 14 | C | 29 | D |
| 15 | B | 30 | D |

---

## Topics Covered

1. Lexical Analysis and Regular Expressions
2. DFA and Token Recognition
3. Top-Down and Bottom-Up Parsing
4. FIRST and FOLLOW
5. LL(1) Parsing
6. LR(0), SLR(1), CLR(1) and LALR(1)
7. Shift-Reduce and Reduce-Reduce Conflicts
8. Syntax-Directed Translation
9. Synthesized and Inherited Attributes
10. Postfix Notation
11. Three Address Code and Quadruples
12. Backpatching
13. DAG and Code Optimization
14. Control Flow Graph
15. Runtime Environment and Activation Records
16. Register Allocation

---

**THE DHEERAJ ACADEMY**

*Learn Computer Science | Prepare for Teaching Exams | Build Your Future*

**Target Examination:** BPSC TRE PGT Computer Science
