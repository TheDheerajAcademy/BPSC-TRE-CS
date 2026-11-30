# BPSC TRE PGT Computer Science
## Compiler Design – Practice Set 03

**Difficulty:** Easy to Moderate  
**Total Questions:** 30  
**Total Marks:** 30  
**Suggested Time:** 30 Minutes

### Instructions
1. Each question carries 1 mark.
2. Select the correct option.
3. Option D: More than one of the above.
4. Option E: None of the above.
5. Click on Show Answer & Explanation to reveal the solution.

---

### Q1. What is Syntax-Directed Translation (SDT)?

A. Translation based only on machine instructions  
B. Translation associated with grammar productions  
C. Translation without grammar  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

> **Correct Answer: B. Translation associated with grammar productions**

> **Explanation:** Syntax-Directed Translation associates semantic actions with grammar productions. These actions help perform tasks such as constructing syntax trees, generating intermediate code and evaluating expressions.

</details>

### Q2. What is a Syntax-Directed Definition (SDD)?

A. A context-free grammar with attributes and semantic rules  
B. A machine-level program  
C. A lexical analyzer  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. A context-free grammar with attributes and semantic rules**

**Explanation:** SDD is a context-free grammar augmented with attributes associated with grammar symbols and semantic rules that define how attribute values are computed.

</details>

### Q3. Which of the following are types of attributes in Syntax-Directed Definitions?

A. Synthesized attributes  
B. Inherited attributes  
C. Both synthesized and inherited attributes  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Both synthesized and inherited attributes**

**Explanation:** Synthesized attributes are calculated using information from child nodes, while inherited attributes receive information from parent or sibling nodes.

</details>

### Q4. A synthesized attribute is generally computed using:

A. Attributes of child nodes  
B. Attributes of parent nodes only  
C. Attributes of the next input character  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Attributes of child nodes**

**Explanation:** A synthesized attribute is computed from attributes associated with the children of a node in the parse tree. Information flows upward in the tree.

</details>

### Q5. Which of the following is true about inherited attributes?

A. They can obtain values from parent nodes  
B. They can obtain values from sibling nodes  
C. They support information flow down or across the parse tree  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Inherited attributes can receive values from a parent or appropriate sibling nodes. They allow contextual information to flow through the syntax tree.

</details>

### Q6. What is an S-attributed definition?

A. A definition containing only inherited attributes  
B. A definition containing only synthesized attributes  
C. A definition without attributes  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. A definition containing only synthesized attributes**

**Explanation:** An S-attributed definition uses only synthesized attributes. It is suitable for evaluation using bottom-up parsing techniques.

</details>

### Q7. Which type of Syntax-Directed Definition is suitable for evaluation during a single left-to-right traversal of a parse tree?

A. L-attributed definition  
B. Unrestricted attribute definition  
C. Circular definition  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. L-attributed definition**

**Explanation:** L-attributed definitions allow inherited attributes to be evaluated from the parent and left siblings. They can be evaluated in a depth-first, left-to-right traversal.

</details>

### Q8. Which of the following is an example of intermediate code?

A. Three Address Code  
B. Quadruples  
C. Triples  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Three Address Code, quadruples and triples are commonly used intermediate representations in compiler design.

</details>

### Q9. What is the postfix expression of the infix expression A + B * C?

A. AB+C*  
B. ABC*+  
C. +A*BC  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. ABC*+**

**Explanation:** Multiplication has higher precedence than addition.

First evaluate B * C, then add A.

Infix: A + B * C

Postfix: A B C * +

</details>

### Q10. Which data structure is commonly used for evaluating postfix expressions?

A. Queue  
B. Stack  
C. Linked list only  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Stack**

**Explanation:** A stack is used to evaluate postfix expressions. Operands are pushed onto the stack, and when an operator appears, the required operands are popped and the result is pushed back.

</details>

### Q11. What is the main purpose of a syntax tree?

A. To represent the hierarchical structure of an expression  
B. To store machine instructions  
C. To allocate physical memory  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. To represent the hierarchical structure of an expression**

**Explanation:** A syntax tree represents the structural organization of an expression or program. Operators are generally represented by internal nodes and operands by leaf nodes.

</details>

### Q12. Which of the following is a valid three-address code statement?

A. t1 = a + b  
B. a + b = c  
C. a + b + c + d  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. t1 = a + b**

**Explanation:** Three Address Code generally uses a maximum of three addresses in an instruction. Here, t1 is the result and a and b are operands.

</details>

### Q13. In quadruple representation, which of the following fields are generally present?

A. Operator  
B. Argument 1 and Argument 2  
C. Result  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** A quadruple consists of four fields:

1. Operator
2. Argument 1
3. Argument 2
4. Result

Example: (+, a, b, t1)

</details>

### Q14. How many fields are generally present in a quadruple representation?

A. 2  
B. 3  
C. 4  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. 4**

**Explanation:** Quadruples contain four fields: operator, first argument, second argument and result.

</details>

### Q15. Which of the following is a major difference between triples and quadruples?

A. Triples do not use an explicit result field  
B. Quadruples contain an explicit result field  
C. Triples commonly refer to results by instruction position  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Quadruples store the result explicitly, whereas triples identify intermediate results using the position of the instruction. This difference affects how instructions are referenced during code optimization.

</details>

### Q16. Consider the expression:

x = a + b * c

Which operation should be performed first according to operator precedence?

A. Addition  
B. Multiplication  
C. Assignment  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Multiplication**

**Explanation:** Multiplication has higher precedence than addition. Therefore, b * c is evaluated first, followed by addition with a and assignment to x.

</details>

### Q17. Which of the following is used to generate intermediate code for Boolean expressions?

A. Conditional jumps  
B. Unconditional jumps  
C. Backpatching  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Boolean expressions can be translated using conditional jumps and unconditional jumps. Backpatching is used to fill in jump targets that are not known when the instruction is initially generated.

</details>

### Q18. What is backpatching in compiler design?

A. Filling incomplete jump addresses later  
B. Removing all variables from code  
C. Converting source code into tokens  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Filling incomplete jump addresses later**

**Explanation:** Backpatching is a technique used during intermediate code generation. It maintains lists of incomplete jump instructions and fills their target addresses when those targets become known.

</details>

### Q19. Which of the following lists is commonly used in backpatching?

A. truelist  
B. falselist  
C. nextlist  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** The three commonly used lists are:

- truelist: Stores jumps when a Boolean expression evaluates to true.
- falselist: Stores jumps when it evaluates to false.
- nextlist: Stores jumps to the next statement.

</details>

### Q20. Which intermediate code structure is commonly used to represent conditional statements?

A. Conditional jump  
B. Unconditional jump  
C. Label instructions  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Conditional statements are represented using conditional jumps, unconditional jumps and labels in intermediate code.

</details>

### Q21. Which of the following is used to represent an array element in intermediate code?

A. Array base address and index calculation  
B. Only the variable name  
C. Only a keyword  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Array base address and index calculation**

**Explanation:** Array references are translated by calculating the memory location of the required element using the base address, index and element size.

For a one-dimensional array:

Address(A[i]) = Base(A) + i × element_size

</details>

### Q22. Which of the following is associated with procedure calls in intermediate code?

A. Parameter passing  
B. Call instruction  
C. Return instruction  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Procedure calls involve passing parameters, executing a call instruction and returning control to the calling procedure. Intermediate code represents these operations explicitly.

</details>

### Q23. Which of the following is a runtime storage organization technique?

A. Static allocation  
B. Stack allocation  
C. Heap allocation  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Runtime memory can be organized using static allocation, stack allocation and heap allocation.

- Static allocation: Memory assigned at compile time.
- Stack allocation: Memory managed using activation records.
- Heap allocation: Memory allocated dynamically during execution.

</details>

### Q24. What is an activation record?

A. A memory structure associated with a procedure or function call  
B. A lexical token  
C. A grammar production  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. A memory structure associated with a procedure or function call**

**Explanation:** An activation record, also called a stack frame, stores information related to a function call, such as parameters, local variables, return addresses and saved registers.

</details>

### Q25. Which of the following is generally stored in an activation record?

A. Return address  
B. Local variables  
C. Parameters  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** An activation record may contain parameters, local variables, return addresses, temporary values and saved machine registers.

</details>

### Q26. Which of the following is a machine-dependent optimization?

A. Peephole optimization  
B. Constant folding  
C. Common subexpression elimination  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Peephole optimization**

**Explanation:** Peephole optimization examines a small sequence of target instructions and replaces inefficient instruction sequences with better ones. It is commonly machine-dependent.

</details>

### Q27. What is the main purpose of code generation?

A. Convert intermediate representation into target code  
B. Convert characters into tokens  
C. Construct a grammar  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Convert intermediate representation into target code**

**Explanation:** Code generation is the compiler phase that converts intermediate representation into target assembly or machine code.

</details>

### Q28. Which of the following is an important issue in code generation?

A. Instruction selection  
B. Register allocation  
C. Instruction ordering  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Code generation involves several important decisions, including selecting suitable machine instructions, allocating registers and arranging instructions efficiently.

</details>

### Q29. Which of the following statements about DAG (Directed Acyclic Graph) representation is correct?

A. It can represent expressions in a basic block  
B. It can help identify common subexpressions  
C. It can support code optimization  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** A DAG represents expressions and dependencies within a basic block. It helps identify common subexpressions and supports local code optimization.

</details>

### Q30. Which of the following statements about intermediate code generation is correct?

A. It helps separate the front end from the back end  
B. It supports machine-independent optimization  
C. It provides an intermediate representation before target code generation  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Intermediate code provides an abstraction between source language and target machine. It supports machine-independent optimization and makes compiler design more modular.

</details>

---

## Answer Key – Practice Set 03

| Question | Answer | Question | Answer |
|:---:|:---:|:---:|:---:|
| 1 | B | 16 | B |
| 2 | A | 17 | D |
| 3 | C | 18 | A |
| 4 | A | 19 | D |
| 5 | D | 20 | D |
| 6 | B | 21 | A |
| 7 | A | 22 | D |
| 8 | D | 23 | D |
| 9 | B | 24 | A |
| 10 | B | 25 | D |
| 11 | A | 26 | A |
| 12 | A | 27 | A |
| 13 | D | 28 | D |
| 14 | C | 29 | D |
| 15 | D | 30 | D |

---

## Topics Covered

1. Syntax-Directed Translation (SDT)
2. Syntax-Directed Definitions (SDD)
3. Synthesized and Inherited Attributes
4. S-attributed and L-attributed Definitions
5. Intermediate Code Generation
6. Postfix Notation
7. Parse Trees and Syntax Trees
8. Three Address Code
9. Quadruples and Triples
10. Boolean Expression Translation
11. Backpatching
12. Array References
13. Procedure Calls
14. Runtime Storage Organization
15. Activation Records
16. Code Generation and Optimization
17. DAG Representation

---

**THE DHEERAJ ACADEMY**

*Computer Science | Teaching Exams | Career Preparation*

**Target Examination:** BPSC TRE PGT Computer Science
