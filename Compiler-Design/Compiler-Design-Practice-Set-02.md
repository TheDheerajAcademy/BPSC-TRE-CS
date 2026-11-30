# BPSC TRE PGT Computer Science
## Compiler Design – Practice Set 02

**Level:** Easy to Moderate  
**Total Questions:** 30  
**Total Marks:** 30  
**Suggested Time:** 30 Minutes  
**Subject:** Compiler Design

**Instructions:**
1. Each question carries 1 mark.
2. Each question has five options (A, B, C, D, E).
3. Option D represents **More than one of the above**.
4. Option E represents **None of the above**.
5. Click on **Show Answer & Explanation** after attempting each question.

---

### Q1. Which of the following is the primary function of a lexical analyzer?

A. Syntax analysis  
B. Code optimization  
C. Converting character sequences into tokens  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Converting character sequences into tokens**

**Explanation:** The lexical analyzer is the first phase of a compiler. It reads the source program character by character and groups them into meaningful units called tokens, such as keywords, identifiers, operators and constants.

</details>

---

### Q2. Which of the following tools is commonly used to generate lexical analyzers?

A. YACC  
B. LEX  
C. GCC  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. LEX**

**Explanation:** LEX is a tool used to generate lexical analyzers. It takes regular expression-based token specifications as input and generates a scanner, traditionally in C.

</details>

---

### Q3. Which of the following is NOT a phase of a compiler?

A. Lexical Analysis  
B. Syntax Analysis  
C. Semantic Analysis  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: E. None of the above**

**Explanation:** Lexical analysis, syntax analysis and semantic analysis are all standard phases of a compiler. Therefore, none of the listed options A, B or C is incorrect as a compiler phase.

</details>

---

### Q4. Which data structure is primarily used by a parser during syntax analysis?

A. Stack  
B. Queue  
C. Graph only  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Stack**

**Explanation:** Stack is a fundamental data structure used in parsing, especially in bottom-up parsing techniques such as LR parsing. It stores grammar symbols and parser states.

</details>

---

### Q5. Which of the following is an example of an intermediate representation?

A. Three Address Code  
B. Machine code  
C. Binary executable file  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Three Address Code**

**Explanation:** Three Address Code (TAC) is a commonly used intermediate representation. It represents operations using a maximum of three addresses: two operands and one result.

</details>

---

### Q6. Which phase of a compiler checks the grammatical structure of a source program?

A. Lexical Analysis  
B. Syntax Analysis  
C. Code Generation  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Syntax Analysis**

**Explanation:** Syntax analysis, also known as parsing, checks whether the sequence of tokens follows the grammatical rules of the programming language.

</details>

---

### Q7. Which of the following parsing techniques is a bottom-up parsing technique?

A. Recursive Descent Parsing  
B. Predictive Parsing  
C. LR Parsing  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. LR Parsing**

**Explanation:** LR parsing is a bottom-up parsing technique. It constructs the parse tree from leaves to root by repeatedly performing shift and reduce operations.

</details>

---

### Q8. What does the first L in LR parsing represent?

A. Leftmost  
B. Left-to-right scanning of input  
C. Lowest precedence  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Left-to-right scanning of input**

**Explanation:** In LR parsing:
- L means scanning the input from Left to right.
- R means constructing a Rightmost derivation in reverse.

</details>

---

### Q9. Which of the following is used to remove left recursion from a grammar?

A. Left factoring  
B. Grammar transformation  
C. Elimination of left recursion  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Elimination of left recursion**

**Explanation:** Left recursion is eliminated through grammar transformation. For example:

A → Aα | β

Can be transformed into:

A → βA'  
A' → αA' | ε

This transformation is useful for making grammars suitable for predictive parsing.

</details>

---

### Q10. Which of the following is used to resolve ambiguity in operator expressions?

A. Operator precedence  
B. Associativity  
C. Grammar rules  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Operator precedence, associativity and suitable grammar rules help determine the correct interpretation of expressions.

For example, multiplication has higher precedence than addition, while associativity determines grouping when operators have equal precedence.

</details>

---

### Q11. Which of the following is a top-down parsing technique?

A. LL(1) Parsing  
B. Recursive Descent Parsing  
C. Predictive Parsing  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** LL(1), recursive descent and predictive parsing are top-down parsing techniques. They begin parsing from the start symbol and attempt to derive the input string.

</details>

---

### Q12. What is the primary purpose of a symbol table?

A. Store information about identifiers  
B. Store machine instructions  
C. Execute source code  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Store information about identifiers**

**Explanation:** A symbol table stores information about identifiers, including their names, data types, scope, memory locations and other relevant attributes.

</details>

---

### Q13. Which of the following is an example of a lexical error?

A. Missing semicolon  
B. Invalid character in an identifier  
C. Missing closing parenthesis  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Invalid character in an identifier**

**Explanation:** Lexical errors occur when the input cannot be grouped into valid tokens. An invalid character in an identifier can cause a lexical error.

Missing semicolons and unmatched parentheses are generally syntax errors.

</details>

---

### Q14. Which compiler phase is responsible for type checking?

A. Lexical Analysis  
B. Syntax Analysis  
C. Semantic Analysis  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Semantic Analysis**

**Explanation:** Semantic analysis checks the meaning of a program. It performs type checking, scope checking, declaration checking and other semantic validations.

</details>

---

### Q15. Which of the following is a common code optimization technique?

A. Constant folding  
B. Dead code elimination  
C. Common subexpression elimination  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** All three are code optimization techniques.

- Constant folding evaluates constant expressions at compile time.
- Dead code elimination removes code that does not affect program output.
- Common subexpression elimination avoids repeated evaluation of the same expression.

</details>

---

### Q16. What is the output of constant folding for the expression 5 × 4 + 2?

A. 22  
B. 20  
C. 18  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. 22**

**Explanation:** Constant folding evaluates expressions containing constant values during compilation.

5 × 4 + 2 = 20 + 2 = 22.

Therefore, the expression can be replaced with the constant value 22.

</details>

---

### Q17. Which of the following is associated with YACC?

A. Lexical analyzer generation  
B. Parser generation  
C. Memory allocation  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: B. Parser generation**

**Explanation:** YACC stands for Yet Another Compiler Compiler. It generates parsers from context-free grammar specifications. It is commonly used with LEX.

</details>

---

### Q18. Which of the following grammars is suitable for an LL(1) parser?

A. A grammar with left recursion  
B. A grammar requiring backtracking  
C. A grammar satisfying LL(1) conditions  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. A grammar satisfying LL(1) conditions**

**Explanation:** An LL(1) grammar can be parsed using one lookahead symbol without backtracking. Its parsing table must have no multiple entries for any cell.

</details>

---

### Q19. What does a syntax tree represent?

A. The hierarchical structure of a program  
B. The physical memory layout  
C. The machine architecture  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. The hierarchical structure of a program**

**Explanation:** An Abstract Syntax Tree (AST) represents the hierarchical syntactic structure of a program. It removes unnecessary grammatical details while preserving essential program constructs.

</details>

---

### Q20. Which of the following is a characteristic of a three-address code instruction?

A. It contains at most three addresses  
B. It always contains exactly three operators  
C. It can contain unlimited operands  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. It contains at most three addresses**

**Explanation:** Three Address Code generally contains at most three addresses: two operands and one result.

Example:

t1 = a + b

Here, t1, a and b are the three addresses.

</details>

---

### Q21. Which of the following is NOT a bottom-up parsing technique?

A. LR Parsing  
B. SLR Parsing  
C. Recursive Descent Parsing  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: C. Recursive Descent Parsing**

**Explanation:** Recursive descent parsing is a top-down parsing technique. LR and SLR are bottom-up parsing techniques.

</details>

---

### Q22. What is the purpose of register allocation in code generation?

A. Assign variables to CPU registers  
B. Remove syntax errors  
C. Generate tokens  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Assign variables to CPU registers**

**Explanation:** Register allocation assigns program variables and temporary values to available CPU registers to improve execution efficiency and reduce memory access.

</details>

---

### Q23. Which of the following is true about a basic block?

A. It has a single entry point  
B. Control enters only at the beginning  
C. Control leaves only at the end  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** A basic block is a maximal sequence of consecutive statements with one entry point and one exit point. Control enters at the beginning and leaves at the end without branching inside the block.

</details>

---

### Q24. Which of the following is used to represent control flow between basic blocks?

A. Control Flow Graph  
B. Symbol Table  
C. Parse Table  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. Control Flow Graph**

**Explanation:** A Control Flow Graph (CFG) represents the flow of control between basic blocks. Each node represents a basic block, and directed edges represent possible control transfers.

</details>

---

### Q25. Which of the following is a machine-independent code optimization?

A. Constant folding  
B. Dead code elimination  
C. Common subexpression elimination  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Constant folding, dead code elimination and common subexpression elimination are generally machine-independent optimizations because they do not depend on a particular processor architecture.

</details>

---

### Q26. Which of the following is a handle in bottom-up parsing?

A. A substring matching the right-hand side of a production that represents the next reduction  
B. The start symbol only  
C. Any terminal symbol  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. A substring matching the right-hand side of a production that represents the next reduction**

**Explanation:** A handle is a substring of a right-sentential form that matches the right-hand side of a production and whose reduction represents one step in the reverse of a rightmost derivation.

</details>

---

### Q27. Which of the following errors can be detected during semantic analysis?

A. Type mismatch  
B. Undeclared variable  
C. Incompatible function arguments  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** Semantic analysis checks the meaning and consistency of program constructs. Type mismatches, undeclared identifiers and incompatible function arguments are common semantic errors.

</details>

---

### Q28. Which of the following is true about a compiler?

A. It translates source code into target code  
B. It generally processes the source program before execution  
C. It can perform code optimization  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** All three statements are correct. A compiler translates source code into target code, generally before execution, and may optimize the generated code.

</details>

---

### Q29. Which of the following statements about an interpreter is correct?

A. It executes program instructions by interpreting them  
B. It always generates a separate machine-code executable before execution  
C. It never reports runtime errors  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: A. It executes program instructions by interpreting them**

**Explanation:** An interpreter executes a program by interpreting its instructions or intermediate representation. It does not necessarily generate a separate machine-code executable before execution.

</details>

---

### Q30. Which of the following statements about compiler phases is correct?

A. Lexical analysis precedes syntax analysis  
B. Semantic analysis checks program meaning  
C. Code generation produces target code  
D. More than one of the above  
E. None of the above  

<details>
<summary>🔍 Show Answer & Explanation</summary>

**Correct Answer: D. More than one of the above**

**Explanation:** All three statements are correct.

- Lexical analysis converts characters into tokens.
- Syntax analysis checks grammatical structure.
- Semantic analysis checks meaning.
- Code generation produces target code.

These are important stages in the compilation process.

</details>

---

## Answer Key – Practice Set 02

| Q. No. | Answer | Q. No. | Answer |
|:---:|:---:|:---:|:---:|
| 1 | C | 16 | A |
| 2 | B | 17 | B |
| 3 | E | 18 | C |
| 4 | A | 19 | A |
| 5 | A | 20 | A |
| 6 | B | 21 | C |
| 7 | C | 22 | A |
| 8 | B | 23 | D |
| 9 | C | 24 | A |
| 10 | D | 25 | D |
| 11 | D | 26 | A |
| 12 | A | 27 | D |
| 13 | B | 28 | D |
| 14 | C | 29 | A |
| 15 | D | 30 | D |

---

## Important Topics Covered

- Compiler Phases
- Lexical Analysis and LEX
- Syntax and Semantic Analysis
- Top-Down and Bottom-Up Parsing
- LL(1), LR and SLR Parsing
- Left Recursion and Grammar Transformation
- YACC
- Symbol Table
- Intermediate Code and Three Address Code
- Code Optimization
- Basic Blocks and Control Flow Graphs
- Code Generation
- Compiler vs Interpreter

---

**The Dheeraj Academy**

*Learn Computer Science | Prepare for Teaching Exams | Build Your Future*

**Exam Focus:** BPSC TRE PGT Computer Science
