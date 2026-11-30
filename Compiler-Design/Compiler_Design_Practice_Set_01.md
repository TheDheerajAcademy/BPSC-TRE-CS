# BPSC TRE PGT Computer Science
## Compiler Design — Practice Set 01

**Total Questions:** 30  
**Topic:** Compiler Design  
**Level:** BPSC TRE PGT Computer Science  
**Instructions:** Choose the most appropriate option for each question. After attempting a question, click **Reveal Answer & Explanation** to check the correct answer and read the explanation.

---

### Q1. Which phase of a compiler converts a stream of characters into tokens?

A. Syntax Analysis  
B. Lexical Analysis  
C. Semantic Analysis  
D. Code Optimization  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. Lexical Analysis**

**Explanation:** The lexical analyzer (scanner) reads the source program as a sequence of characters and groups them into tokens such as identifiers, keywords, operators, and constants. It commonly removes whitespace and comments.
</details>

---

### Q2. Which of the following is generally produced by the syntax analysis phase?

A. Symbol table  
B. Parse tree  
C. Machine code  
D. Optimized code  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. Parse tree**

**Explanation:** The parser checks whether the token sequence follows the grammar of the language and constructs a parse tree or an equivalent syntax representation.
</details>

---

### Q3. Which tool is commonly used to generate lexical analyzers?

A. YACC  
B. LEX  
C. LINKER  
D. LOADER  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. LEX**

**Explanation:** LEX is a lexical-analyzer generator. It takes token patterns, usually expressed using regular expressions, and produces scanner code. YACC is primarily used to generate parsers.
</details>

---

### Q4. Which tool is primarily used to generate a parser?

A. LEX  
B. YACC  
C. EDITOR  
D. ASSEMBLER  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. YACC**

**Explanation:** YACC (Yet Another Compiler Compiler) generates a parser from a context-free grammar and associated semantic actions. It is commonly paired with LEX.
</details>

---

### Q5. Which phase checks whether an operation is applied to compatible data types?

A. Lexical Analysis  
B. Syntax Analysis  
C. Semantic Analysis  
D. Code Generation  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C. Semantic Analysis**

**Explanation:** Semantic analysis checks meaning-related constraints, including type compatibility, declaration-before-use rules, scope rules, and function argument compatibility.
</details>

---

### Q6. Which data structure is most closely associated with storing information about identifiers?

A. Stack  
B. Queue  
C. Symbol table  
D. Parse stack only  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C. Symbol table**

**Explanation:** A symbol table stores information about identifiers, such as their names, types, scopes, memory locations, and other attributes. It is accessed by several compiler phases.
</details>

---

### Q7. Which of the following is a machine-independent code optimization?

A. Register allocation  
B. Instruction scheduling for a specific processor  
C. Common subexpression elimination  
D. Choosing a target-machine instruction  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C. Common subexpression elimination**

**Explanation:** Common subexpression elimination removes repeated computations when the operands have not changed. It is generally machine-independent because it does not rely on a particular processor's instruction set.
</details>

---

### Q8. What is the main purpose of an intermediate representation (IR)?

A. To store source-code comments  
B. To provide a representation between source and target code  
C. To execute the source program directly  
D. To replace the operating system  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. To provide a representation between source and target code**

**Explanation:** An intermediate representation makes compiler design more modular. The front end translates source code into IR, and the back end translates IR into target code. Optimization can also be performed on the IR.
</details>

---

### Q9. Which of the following is an example of a three-address instruction?

A. `x = a + b * c`  
B. `t1 = a + b`  
C. `a + b + c + d`  
D. `if (a)`  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. `t1 = a + b`**

**Explanation:** A three-address instruction contains at most three addresses: typically two operands and one result. For example, `t1 = a + b` has two source operands and one destination.
</details>

---

### Q10. In a syntax-directed definition, attributes associated with grammar symbols are used to:

A. Describe semantic information  
B. Specify only machine instructions  
C. Remove all grammar productions  
D. Replace lexical analysis  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A. Describe semantic information**

**Explanation:** Syntax-directed definitions attach attributes and semantic rules to grammar productions. They are used to express tasks such as type checking, translation, and evaluation.
</details>

---

### Q11. Which attribute is typically computed from the attributes of child nodes?

A. Inherited attribute  
B. Synthesized attribute  
C. Global attribute  
D. External attribute  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. Synthesized attribute**

**Explanation:** A synthesized attribute is computed at a node using information from its children. An inherited attribute is obtained from the parent or siblings, according to the semantic rules.
</details>

---

### Q12. Which parsing technique is a top-down parsing technique?

A. LR parsing  
B. SLR parsing  
C. Predictive parsing  
D. LALR parsing  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C. Predictive parsing**

**Explanation:** Predictive parsing is a top-down technique. It attempts to derive the input string from the start symbol, usually using one lookahead symbol in LL(1) parsing.
</details>

---

### Q13. Which parsing method is associated with a bottom-up approach?

A. Recursive descent  
B. LL(1)  
C. LR(0)  
D. Predictive parsing  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C. LR(0)**

**Explanation:** LR(0) is a bottom-up, shift-reduce parsing method. It constructs a rightmost derivation in reverse.
</details>

---

### Q14. In an LR parser, what does the action `shift` mean?

A. Reduce a handle to a non-terminal  
B. Move the next input symbol onto the parser stack  
C. Accept the input immediately  
D. Report a syntax error  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. Move the next input symbol onto the parser stack**

**Explanation:** A shift action consumes the next input symbol and pushes the corresponding state/symbol information onto the parser stack. A reduce action applies a grammar production to a handle.
</details>

---

### Q15. Which parser family uses a parsing table with ACTION and GOTO entries?

A. Recursive-descent parser  
B. LL(1) parser  
C. LR parser  
D. Operator-precedence parser only  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C. LR parser**

**Explanation:** Standard LR parsing tables contain ACTION entries for terminal symbols and GOTO entries for non-terminals. The ACTION table specifies shift, reduce, accept, or error actions.
</details>

---

### Q16. Which of the following grammars is suitable for an LL(1) parser?

A. A grammar with left recursion  
B. A grammar with unresolved FIRST/FIRST conflicts  
C. A grammar with no left recursion and no FIRST/FIRST or FIRST/FOLLOW conflicts  
D. Every context-free grammar  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C. A grammar with no left recursion and no FIRST/FIRST or FIRST/FOLLOW conflicts**

**Explanation:** An LL(1) grammar must permit a unique parsing-table entry for each non-terminal and lookahead terminal. Eliminating left recursion and applying left factoring may help, but the required condition is that the LL(1) parsing table has no conflicts.
</details>

---

### Q17. Left recursion in a grammar is a problem for which common parsing approach?

A. Predictive top-down parsing  
B. LR bottom-up parsing  
C. Operator-precedence parsing in every case  
D. Lexical analysis  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A. Predictive top-down parsing**

**Explanation:** A production such as `A → Aα | β` can cause a recursive-descent or predictive parser to recurse indefinitely. Left recursion is usually eliminated before applying LL parsing.
</details>

---

### Q18. What is the purpose of left factoring?

A. To remove ambiguity in every grammar  
B. To make common prefixes explicit and support predictive parsing  
C. To convert a CFG into a regular expression  
D. To generate machine code  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. To make common prefixes explicit and support predictive parsing**

**Explanation:** Left factoring rewrites productions that share a common prefix so that a parser can defer its choice until enough input has been seen. It does not necessarily remove ambiguity.
</details>

---

### Q19. Which statement about an ambiguous grammar is correct?

A. Every string has exactly one parse tree  
B. At least one string has more than one distinct parse tree  
C. It cannot generate any string  
D. It is always a regular grammar  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. At least one string has more than one distinct parse tree**

**Explanation:** A context-free grammar is ambiguous if there exists at least one string in its language that has more than one distinct parse tree (equivalently, more than one leftmost or rightmost derivation).
</details>

---

### Q20. Which form is commonly used as an intermediate representation for Boolean expressions and control flow?

A. Three-address code  
B. Source comments  
C. Object-file header only  
D. Linker map  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A. Three-address code**

**Explanation:** Three-address code represents computations as simple instructions and can represent conditional and unconditional jumps. It is useful for optimization and code generation.
</details>

---

### Q21. Which optimization replaces a variable with a known constant value?

A. Loop unrolling  
B. Constant propagation  
C. Register spilling  
D. Instruction selection  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. Constant propagation**

**Explanation:** Constant propagation substitutes variables with known constant values. For example, after `x = 5`, a later use of `x` may be replaced by `5` if no intervening assignment changes it.
</details>

---

### Q22. Dead-code elimination removes:

A. Code whose result is never used and that has no observable side effect  
B. All loop statements  
C. All variable declarations  
D. Every function call  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A. Code whose result is never used and that has no observable side effect**

**Explanation:** Dead-code elimination removes computations that cannot affect program output or observable behavior. A statement with side effects must not be removed merely because its computed value is unused.
</details>

---

### Q23. Which optimization reduces the cost of repeatedly evaluating an expression inside a loop by moving it outside the loop when safe?

A. Loop-invariant code motion  
B. Strength reduction  
C. Peephole optimization  
D. Register allocation  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A. Loop-invariant code motion**

**Explanation:** Loop-invariant code motion moves a computation outside a loop when its value does not change between iterations and moving it preserves program behavior.
</details>

---

### Q24. Which of the following is a machine-dependent optimization?

A. Constant folding  
B. Common subexpression elimination  
C. Register allocation  
D. Algebraic simplification  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C. Register allocation**

**Explanation:** Register allocation maps program values to the limited registers of a target processor. It depends on the target machine's register set and calling conventions.
</details>

---

### Q25. What is the main function of a code generator?

A. Convert tokens into a parse tree  
B. Convert intermediate code into target code  
C. Check spelling in source code  
D. Manage user authentication  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. Convert intermediate code into target code**

**Explanation:** The code generator produces target assembly or machine code from the intermediate representation. It considers instruction selection, register use, and target-machine constraints.
</details>

---

### Q26. Which compiler component is responsible for detecting invalid characters or malformed tokens?

A. Lexical analyzer  
B. Parser  
C. Linker  
D. Loader  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A. Lexical analyzer**

**Explanation:** The lexical analyzer identifies token boundaries and token patterns. Characters or character sequences that do not match valid token patterns can be reported as lexical errors.
</details>

---

### Q27. Which of the following errors is normally detected during syntax analysis?

A. Missing semicolon where required by the grammar  
B. Use of an undeclared variable  
C. Addition of incompatible data types  
D. Division by zero at run time  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A. Missing semicolon where required by the grammar**

**Explanation:** Syntax analysis detects violations of grammatical structure, such as a missing required delimiter. Undeclared identifiers and type incompatibility are generally semantic errors; division by zero may be detected at run time or through suitable static analysis.
</details>

---

### Q28. Which of the following is true about a basic block?

A. It has multiple entry points  
B. Control enters only at the beginning and leaves only at the end  
C. It must contain exactly one instruction  
D. It cannot contain arithmetic operations  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: B. Control enters only at the beginning and leaves only at the end**

**Explanation:** A basic block is a maximal sequence of consecutive instructions with one entry point (the first instruction) and one exit point (the last instruction), with no branching into or out of the middle.
</details>

---

### Q29. Which statement about a DAG used in basic-block optimization is correct?

A. It can represent dependencies and identify common subexpressions  
B. It is used only for lexical analysis  
C. It always represents a complete control-flow graph  
D. It replaces the source-language grammar  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: A. It can represent dependencies and identify common subexpressions**

**Explanation:** A directed acyclic graph (DAG) for a basic block represents computations and their dependencies. Shared nodes can reveal common subexpressions that may be computed once and reused.
</details>

---

### Q30. Which statement correctly describes the relationship between a compiler and an interpreter?

A. A compiler always executes source code one statement at a time  
B. An interpreter always produces a standalone executable file  
C. A compiler translates a program into another form, while an interpreter directly executes or evaluates program instructions  
D. Both terms mean exactly the same thing  
E. More than one of the above  
F. None of the above

<details>
<summary><strong>Reveal Answer & Explanation</strong></summary>

**Correct Answer: C. A compiler translates a program into another form, while an interpreter directly executes or evaluates program instructions**

**Explanation:** A compiler translates source code into a target representation, such as machine code or bytecode. An interpreter executes or evaluates instructions, often without first producing a standalone native executable. Real systems may combine compilation and interpretation.
</details>

---

## Quick Answer Key

<details>
<summary><strong>Click to view all answers</strong></summary>

| Question | Answer | Question | Answer | Question | Answer |
|---:|:---:|---:|:---:|---:|:---:|
| 1 | B | 11 | B | 21 | B |
| 2 | B | 12 | C | 22 | A |
| 3 | B | 13 | C | 23 | A |
| 4 | B | 14 | B | 24 | C |
| 5 | C | 15 | C | 25 | B |
| 6 | C | 16 | C | 26 | A |
| 7 | C | 17 | A | 27 | A |
| 8 | B | 18 | B | 28 | B |
| 9 | B | 19 | B | 29 | A |
| 10 | A | 20 | A | 30 | C |

</details>

---

**The Dheeraj Academy**  
*Learn. Practise. Succeed.*
