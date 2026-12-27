**The Dheeraj Academy | Software Engineering | BPSC TRE 4.0**

# Chapter 6: Software Testing

## 1. Fundamentals of Software Testing

### 1.1 Introduction

Software Testing is the process of executing and evaluating software to identify defects and verify whether it satisfies specified requirements.

It helps ensure that software works correctly, reliably, securely, and efficiently.

**Definition:** Software Testing is a systematic process of evaluating a software application to identify errors, verify its functionality, and ensure that it meets specified requirements.

### 1.2 Objectives of Software Testing

1. To identify errors and defects.
2. To verify that software meets specified requirements.
3. To validate that software satisfies user expectations.
4. To improve software quality and reliability.
5. To reduce the risk of software failure.
6. To verify performance and security.
7. To ensure that modifications do not affect existing functionality.
8. To increase customer confidence.

### 1.3 Why is Software Testing Important?

- Detects defects before software release.
- Reduces software maintenance costs.
- Improves reliability and performance.
- Prevents unexpected failures.
- Improves user satisfaction.
- Helps ensure security and data protection.
- Ensures compliance with requirements.

### 1.4 Principles of Software Testing

The commonly taught seven principles of software testing are:

**1. Testing Shows the Presence of Defects**

Testing can identify defects, but it cannot prove that software is completely defect-free.

**2. Exhaustive Testing is Impossible**

Testing every possible input and execution path is generally impractical. Testing should be prioritized based on risk and importance.

**3. Early Testing**

Testing should begin as early as possible in the software development life cycle.

**4. Defect Clustering**

A small number of modules often contain a large proportion of defects.

**5. Pesticide Paradox**

Repeatedly executing the same test cases may eventually stop finding new defects. Test cases should be reviewed and updated.

**6. Testing is Context Dependent**

Testing methods depend on the type of software. For example, banking software requires different testing priorities from gaming software.

**7. Absence-of-Errors Fallacy**

Even defect-free software may fail if it does not meet user requirements or solve the intended problem.

**Important Exam Point:** Software testing cannot prove the complete absence of defects.

## 2. Verification and Validation

### 2.1 Verification

Verification is the process of checking whether the software is being developed according to specified requirements, design, and standards.

It answers:

**"Are we building the product right?"**

Characteristics:
- Focuses on work products such as requirements, design, and code.
- Often uses static techniques.
- Does not necessarily require program execution.
- Includes reviews, inspections, and walkthroughs.

**Example:** Checking whether a software design document follows the requirements specified in the SRS.

### 2.2 Validation

Validation is the process of checking whether the developed software satisfies user needs and intended requirements.

It answers:

**"Are we building the right product?"**

Characteristics:
- Focuses on the actual software product.
- Usually involves executing the software.
- Checks whether the product meets user expectations.
- Includes different levels of software testing.

**Example:** Executing a banking application to verify that users can successfully transfer money.

### 2.3 Verification vs Validation

| Verification | Validation |
|---|---|
| Are we building the product right? | Are we building the right product? |
| Checks against specifications | Checks against user needs |
| Often uses static techniques | Commonly uses dynamic testing |
| Does not necessarily execute code | Usually involves executing software |
| Reviews, inspections, walkthroughs | System, acceptance, and other testing |

**Important Exam Facts:**
- Verification is associated with correctness against specifications.
- Validation is associated with satisfaction of user needs.
- Verification can be performed without executing the program.
- Validation commonly involves executing the software.

## 3. Error, Fault and Failure

These three terms are closely related but have different meanings.

### 3.1 Error

An Error is a human mistake made during software development or maintenance.

**Example:** A programmer misunderstands a requirement or writes an incorrect formula.

### 3.2 Fault (Defect or Bug)

A Fault is an incorrect statement, instruction, design, or condition in a software product caused by an error.

**Example:** A programmer writes `total = price - tax` instead of `total = price + tax`.

### 3.3 Failure

A Failure occurs when software behaves incorrectly during execution and does not perform its required function.

**Example:** The application displays an incorrect total because of an incorrect calculation in the code.

### 3.4 Relationship Between Error, Fault and Failure

```text
       Human Error
            |
            v
       Software Fault
            |
            v
     Software Failure
```

**Important:** An error may introduce a fault, and a fault may cause a failure when executed under particular conditions. Not every fault necessarily produces a failure in every execution.

### 3.5 Error vs Fault vs Failure

| Error | Fault | Failure |
|---|---|---|
| Human mistake | Defect in software | Incorrect software behavior |
| Occurs during development | Exists in software artifact | Occurs during execution |
| Example: Wrong calculation logic | Incorrect formula in code | Incorrect output |

## 4. Software Testing Strategies

### 4.1 Introduction

Software Testing Strategy defines the systematic approach used to test software at different levels and identify defects before delivery.

Testing is generally performed at different levels, starting from individual components and progressing toward the complete system.

### 4.2 Major Levels of Software Testing

1. Unit Testing
2. Integration Testing
3. Validation Testing
4. System Testing
5. Acceptance Testing

A simplified sequence is:

```text
        Unit Testing
              |
              v
      Integration Testing
              |
              v
      Validation Testing
              |
              v
        System Testing
              |
              v
      Acceptance Testing
```

**Note:** This is a common testing sequence. Actual testing activities may overlap or be repeated during development.

## 5. Unit Testing

### 5.1 Definition

Unit Testing is the process of testing individual units or components of software independently.

A unit may be a function, method, class, or module.

### 5.2 Objectives

- Verify individual components.
- Identify defects at an early stage.
- Check internal logic.
- Verify input and output behavior.
- Simplify debugging.

### 5.3 Example

Suppose a banking application contains the following functions:

- `deposit()`
- `withdraw()`
- `checkBalance()`

Each function can be tested independently.

For example, the `deposit()` function is tested to verify that the account balance increases correctly.

### 5.4 Important Terms in Unit Testing

**Driver:** A temporary program that calls the module being tested and supplies input.

**Stub:** A temporary program that simulates a lower-level module called by the module under test.

| Driver | Stub |
|---|---|
| Calls the module under test | Called by the module under test |
| Supplies input to the tested module | Provides simulated output |
| Commonly used in bottom-up testing | Commonly used in top-down testing |

**Exam Point:** Drivers and stubs are commonly used when dependent modules are not yet available.

## 6. Integration Testing

### 6.1 Definition

Integration Testing is the process of combining individual software modules and testing them together to identify defects in their interfaces and interactions.

### 6.2 Objectives

1. Verify communication between modules.
2. Identify interface defects.
3. Check data transfer between modules.
4. Verify interactions among components.
5. Detect integration-related errors.

### 6.3 Example

Consider an online shopping application containing:

- Login Module
- Product Module
- Shopping Cart Module
- Payment Module

Integration Testing verifies whether these modules communicate and work together correctly.

### 6.4 Types of Integration Testing

Major approaches include:

1. Top-Down Integration Testing
2. Bottom-Up Integration Testing
3. Sandwich or Hybrid Integration Testing
4. Big-Bang Integration Testing

## 7. Top-Down Integration Testing

### 7.1 Definition

Top-Down Integration Testing is an approach in which testing starts with the top-level modules and gradually integrates lower-level modules.

If lower-level modules are not available, stubs are used.

### 7.2 Characteristics

- Begins with the main or top-level module.
- Moves from higher-level modules to lower-level modules.
- Uses stubs to simulate unavailable lower-level modules.
- Drivers are generally not required.
- Helps test high-level control and integration early.

### 7.3 Example

Consider the following module structure:

```text
             Main Module
              /       \
             v         v
        Module A    Module B
          /  \          |
         v    v         v
        A1    A2        B1
```

Testing begins with `Main Module`.

If `A1`, `A2`, or `B1` are not available, stubs are used to simulate them.

### 7.4 Advantages

- High-level logic is tested early.
- Early demonstration of system structure is possible.
- No need for drivers in the usual top-down approach.

### 7.5 Disadvantages

- Requires stubs.
- Lower-level modules are tested late.
- Detailed functionality may remain untested for some time.

## 8. Bottom-Up Integration Testing

### 8.1 Definition

Bottom-Up Integration Testing is an approach in which testing starts with the lowest-level modules and gradually integrates higher-level modules.

If higher-level modules are not available, drivers are used.

### 8.2 Characteristics

- Begins with lower-level modules.
- Moves toward higher-level modules.
- Uses drivers to simulate unavailable higher-level modules.
- Stubs are generally not required.
- Low-level utility modules are tested early.

### 8.3 Example

Using the same module structure:

```text
             Main Module
              /       \
             v         v
        Module A    Module B
          /  \          |
         v    v         v
        A1    A2        B1
```

Testing starts with `A1`, `A2`, and `B1`, then integrates their parent modules.

### 8.4 Advantages

- Low-level modules are tested early.
- No need for stubs in the usual bottom-up approach.
- Useful for testing utility and service modules.

### 8.5 Disadvantages

- Requires drivers.
- High-level logic is tested late.
- Complete system behavior is visible only after higher-level integration.

### 8.6 Top-Down vs Bottom-Up Integration Testing

| Top-Down | Bottom-Up |
|---|---|
| Starts with top-level modules | Starts with bottom-level modules |
| Moves downward | Moves upward |
| Uses stubs | Uses drivers |
| High-level logic tested early | Low-level logic tested early |
| Drivers generally not required | Stubs generally not required |

**Memory Trick:**
- Top-Down = Stubs.
- Bottom-Up = Drivers.

## 9. Big-Bang and Sandwich Integration Testing

### 9.1 Big-Bang Integration Testing

In Big-Bang Integration Testing, all or most modules are integrated at once and then tested as a complete system.

**Advantages:**
- Simple to organize when all modules are ready.
- No need to integrate modules incrementally.

**Disadvantages:**
- Defect identification becomes difficult.
- Interface problems may be hard to isolate.
- Testing begins late.

### 9.2 Sandwich or Hybrid Integration Testing

Sandwich Integration Testing combines Top-Down and Bottom-Up approaches.

- Top-level modules are integrated using a top-down approach.
- Lower-level modules are integrated using a bottom-up approach.
- Both approaches meet around the middle layer.

**Exam Point:** Sandwich Testing is also known as Hybrid Integration Testing.

## 10. Validation Testing

### 10.1 Definition

Validation Testing is performed to ensure that the developed software satisfies specified requirements and user expectations.

It checks whether the software performs the intended functions.

### 10.2 Objectives

- Verify functional requirements.
- Check user requirements.
- Ensure the product is ready for acceptance.
- Identify missing or incorrect functionality.

### 10.3 Characteristics

- Focuses on the complete software behavior against requirements.
- Often follows integration testing.
- Includes testing of functional and non-functional requirements.
- Helps determine whether the product is acceptable for its intended purpose.

**Example:** Testing whether an online shopping application allows users to search products, place orders, and make payments according to the SRS.

## 11. System Testing

### 11.1 Definition

System Testing is the process of testing the complete and integrated software system to verify that it meets specified system requirements.

It evaluates the behavior of the entire system.

### 11.2 Types of System Testing

Common types include:

1. Functional Testing
2. Performance Testing
3. Load Testing
4. Stress Testing
5. Security Testing
6. Recovery Testing
7. Compatibility Testing
8. Usability Testing
9. Installation Testing

### 11.3 Functional Testing

Checks whether the software performs the functions specified in the requirements.

**Example:** Verifying that a user can successfully log in.

### 11.4 Performance Testing

Checks the speed, responsiveness, stability, and resource usage of software under specified conditions.

### 11.5 Load Testing

Evaluates software behavior under an expected or specified workload.

**Example:** Testing an application with 5,000 simultaneous users.

### 11.6 Stress Testing

Evaluates software behavior under extreme or beyond-normal workload conditions to identify its breaking point and failure behavior.

**Example:** Testing an application with a much larger number of simultaneous users than its expected capacity.

### 11.7 Security Testing

Identifies security vulnerabilities and checks whether software protects data and resources against unauthorized access.

### 11.8 Recovery Testing

Checks whether software can recover from failures such as crashes, hardware problems, or network interruptions.

### 11.9 Compatibility Testing

Checks whether software works correctly across different operating systems, browsers, devices, and environments.

### 11.10 Usability Testing

Evaluates how easy and convenient the software is for users.

### 11.11 Load Testing vs Stress Testing

| Load Testing | Stress Testing |
|---|---|
| Tests expected or specified workload | Tests extreme or beyond-normal workload |
| Measures performance under expected conditions | Examines behavior under excessive conditions |
| Checks whether system meets performance expectations | Identifies breaking point and failure behavior |

## 12. Acceptance Testing

### 12.1 Definition

Acceptance Testing is the final level of testing performed to determine whether the software is acceptable for delivery or deployment.

It checks whether the software meets business and user requirements.

### 12.2 Objectives

- Verify user requirements.
- Confirm business requirements.
- Ensure the software is ready for delivery.
- Obtain customer or stakeholder approval.

### 12.3 Types of Acceptance Testing

1. Alpha Testing
2. Beta Testing
3. User Acceptance Testing (UAT)

### 12.4 Alpha Testing

Alpha Testing is performed at the developer's site or in a controlled environment by internal testers or selected users before the software is released for external beta testing.

Characteristics:
- Performed before Beta Testing.
- Usually conducted in a controlled environment.
- Helps identify defects before wider release.
- May involve developers, testers, and selected users.

### 12.5 Beta Testing

Beta Testing is performed by selected real users in their own environment before the final release.

Characteristics:
- Takes place outside the developer's controlled testing environment.
- Involves actual users.
- Helps collect real-world feedback.
- Helps identify issues that may not appear in internal testing.

### 12.6 Alpha vs Beta Testing

| Alpha Testing | Beta Testing |
|---|---|
| Usually performed at developer's site | Performed in users' environments |
| Controlled environment | Real-world environment |
| Conducted before Beta Testing | Conducted after Alpha Testing |
| Internal testers and selected users may participate | Selected external users generally participate |
| Identifies defects before external release | Collects real-world feedback |

### 12.7 User Acceptance Testing (UAT)

User Acceptance Testing is performed by customers or end users to verify whether the software satisfies their business requirements.

**Example:** Bank employees test a banking application before it is officially introduced into their organization.

**Important Exam Facts:**
- Alpha Testing generally precedes Beta Testing.
- Beta Testing involves real users in real-world environments.
- UAT verifies whether the product meets user and business requirements.

## 13. Black-Box Testing

### 13.1 Definition

Black-Box Testing is a software testing technique in which the internal structure, source code, and implementation details of the software are not considered.

The tester focuses on inputs and expected outputs.

It is also known as:
- Behavioral Testing
- Functional Testing (in a broad, commonly used sense)
- Specification-Based Testing

### 13.2 Characteristics

- No knowledge of internal code is required.
- Tests functionality from the user's perspective.
- Focuses on input and output.
- Based on requirements and specifications.
- Can be performed at different testing levels.

### 13.3 Example

Consider a login system.

| Input | Expected Output |
|---|---|
| Correct username and password | Login successful |
| Incorrect password | Error message |
| Empty username | Validation message |
| Empty password | Validation message |

The tester checks the output without examining the internal source code.

### 13.4 Important Black-Box Testing Techniques

1. Equivalence Class Partitioning
2. Boundary Value Analysis
3. Decision Table Testing
4. State Transition Testing
5. Use Case Testing

The syllabus specifically emphasizes Equivalence Class Partitioning and Boundary Value Analysis.

## 14. Equivalence Class Partitioning (ECP)

### 14.1 Definition

Equivalence Class Partitioning is a Black-Box Testing technique in which the input domain is divided into groups or classes expected to behave similarly.

One or more representative values are selected from each class for testing.

### 14.2 Types of Equivalence Classes

1. Valid Equivalence Class
2. Invalid Equivalence Class

**Valid Class:** Contains input values accepted by the system.

**Invalid Class:** Contains input values rejected by the system.

### 14.3 Example

Suppose an application accepts an age between 18 and 60, inclusive.

Valid range: 18 to 60.

Invalid ranges:
- Less than 18.
- Greater than 60.

Equivalence classes:

| Class | Input Range | Type | Representative Value |
|---|---|---|---|
| EC1 | Age < 18 | Invalid | 15 |
| EC2 | 18 ≤ Age ≤ 60 | Valid | 30 |
| EC3 | Age > 60 | Invalid | 65 |

Instead of testing every possible age, representative values are selected from each class.

### 14.4 Advantages

- Reduces the number of test cases.
- Avoids unnecessary testing.
- Provides systematic input coverage.
- Useful for large input domains.

**Important Exam Point:** Equivalence Class Partitioning divides the input domain into valid and invalid groups and tests representative values.

## 15. Boundary Value Analysis (BVA)

### 15.1 Definition

Boundary Value Analysis is a Black-Box Testing technique in which test cases are designed using values at, just below, and just above the boundaries of an input range.

It is based on the observation that defects often occur near boundary values.

### 15.2 Example

Suppose the valid age range is 18 to 60, inclusive.

Important boundary values:

- 17: Just below the lower boundary.
- 18: Lower boundary.
- 19: Just above the lower boundary.
- 59: Just below the upper boundary.
- 60: Upper boundary.
- 61: Just above the upper boundary.

| Test Value | Expected Result |
|---|---|
| 17 | Invalid |
| 18 | Valid |
| 19 | Valid |
| 59 | Valid |
| 60 | Valid |
| 61 | Invalid |

### 15.3 Two-Point and Three-Point Boundary Testing

**Two-Point Boundary Testing:** Tests values at the boundary and immediately outside it.

For the range 18–60:
- 17, 18, 60, 61.

**Three-Point Boundary Testing:** Tests values immediately below, at, and immediately above each boundary.

For the range 18–60:
- 17, 18, 19, 59, 60, 61.

### 15.4 Equivalence Class Partitioning vs Boundary Value Analysis

| Equivalence Class Partitioning | Boundary Value Analysis |
|---|---|
| Divides input into equivalence classes | Focuses on boundary values |
| Tests representative values from each class | Tests values at and around boundaries |
| Reduces test cases by grouping similar inputs | Detects boundary-related defects |
| Example: 30 for valid age range | Example: 17, 18, 19, 59, 60, 61 |

**Important:** Both are Black-Box Testing techniques.

## 16. White-Box Testing

### 16.1 Definition

White-Box Testing is a testing technique in which the internal structure, logic, source code, and execution paths of the software are examined.

The tester needs knowledge of the program's internal implementation.

It is also known as:
- Structural Testing
- Glass-Box Testing
- Clear-Box Testing
- Code-Based Testing

### 16.2 Characteristics

- Examines internal program structure.
- Requires knowledge of source code.
- Focuses on statements, branches, conditions, and paths.
- Helps identify logical errors.
- Commonly performed during unit testing.

### 16.3 Example

Consider the following code:

```c
int check(int age)
{
    if (age >= 18)
    {
        return 1;
    }
    else
    {
        return 0;
    }
}
```

A White-Box Tester examines:
- Whether both branches execute.
- Whether the condition is evaluated correctly.
- Whether statements are executed.
- Whether logical paths work correctly.

### 16.4 Types of White-Box Testing

1. Statement Coverage
2. Branch Coverage
3. Condition Coverage
4. Path Coverage
5. Basis Path Testing
6. Loop Testing

The syllabus specifically emphasizes statement, branch, condition, and basis path testing.

## 17. Statement Coverage

### 17.1 Definition

Statement Coverage measures the percentage of executable statements executed by a set of test cases.

### 17.2 Formula

\[
\text{Statement Coverage} =
\frac{\text{Number of Executed Statements}}
{\text{Total Executable Statements}}
\times 100
\]

### 17.3 Example

Suppose a program contains 10 executable statements.

If test cases execute 8 statements:

\[
\text{Statement Coverage} =
\frac{8}{10}\times100 = 80\%
\]

**Important:** 100% Statement Coverage does not guarantee that every decision outcome has been tested.

## 18. Branch Coverage

### 18.1 Definition

Branch Coverage measures the percentage of decision outcomes or branches executed by test cases.

For a simple `if-else` statement, the two outcomes are:
- True branch.
- False branch.

### 18.2 Formula

\[
\text{Branch Coverage} =
\frac{\text{Executed Branches}}
{\text{Total Branches}}
\times100
\]

### 18.3 Example

Consider:

```c
if (x > 10)
{
    printf("Greater");
}
else
{
    printf("Smaller or Equal");
}
```

There are two branches:

1. True branch.
2. False branch.

If test cases execute both branches:

\[
\text{Branch Coverage} =
\frac{2}{2}\times100 = 100\%
\]

**Important:** Branch Coverage is generally stronger than Statement Coverage, but it does not guarantee that every possible path is executed.

## 19. Condition Coverage

### 19.1 Definition

Condition Coverage measures whether each individual Boolean condition in a decision has been evaluated to both TRUE and FALSE.

### 19.2 Example

Consider:

```c
if (A && B)
{
    printf("True");
}
```

There are two conditions:
- A
- B

For 100% Condition Coverage:
- A must evaluate to TRUE and FALSE.
- B must evaluate to TRUE and FALSE.

One possible test set is:

| Test Case | A | B | Overall Result |
|---|---|---|---|
| TC1 | True | True | True |
| TC2 | False | True | False |
| TC3 | True | False | False |

Both conditions have been evaluated to TRUE and FALSE.

**Important:** Condition Coverage is not the same as Branch Coverage. It is possible to achieve 100% condition coverage without executing both outcomes of a decision in some expressions.

## 20. Statement vs Branch vs Condition Coverage

| Statement Coverage | Branch Coverage | Condition Coverage |
|---|---|---|
| Checks executable statements | Checks decision outcomes | Checks individual Boolean conditions |
| Focuses on statement execution | Focuses on True/False branches | Focuses on True/False values of conditions |
| May miss unexecuted branches | May miss some condition combinations | May not cover all paths |
| Formula uses statements | Formula uses branches | Formula uses conditions |

### 20.1 Important Coverage Relationship

- 100% Branch Coverage generally implies 100% Statement Coverage for ordinary executable statements within the tested control flow.
- 100% Statement Coverage does not necessarily imply 100% Branch Coverage.
- 100% Branch Coverage does not necessarily imply 100% Condition Coverage.
- 100% Condition Coverage does not necessarily imply 100% Branch Coverage.
- None of these guarantees complete Path Coverage.

## 21. Basis Path Testing

### 21.1 Definition

Basis Path Testing is a White-Box Testing technique that identifies a set of linearly independent execution paths through a program's control flow graph.

It was introduced by Thomas J. McCabe as part of the cyclomatic complexity approach.

### 21.2 Objectives

1. Identify independent paths.
2. Measure program complexity.
3. Design test cases for independent paths.
4. Improve logical coverage.
5. Identify unreachable or problematic paths.

### 21.3 Important Concepts

**Control Flow Graph (CFG):** A graphical representation of the flow of control in a program.

**Node:** Represents a statement or a group of statements.

**Edge:** Represents the flow of control between nodes.

**Predicate Node:** A decision node that has multiple outgoing branches.

**Independent Path:** A path that introduces at least one new edge not included in the previously selected paths.

## 22. Control Flow Graph (CFG)

### 22.1 Definition

A Control Flow Graph is a directed graph representing the possible execution flow of a program.

It is used in White-Box Testing and Basis Path Testing.

### 22.2 Components of CFG

| Component | Meaning |
|---|---|
| Node | Represents a statement or block of statements |
| Edge | Represents control flow |
| Entry Node | Starting point of the program |
| Exit Node | Ending point of the program |
| Predicate Node | Represents a decision |
| Path | Sequence of nodes and edges |

### 22.3 Example of Control Flow Graph

Consider the following pseudocode:

```text
START
  |
  v
Read x
  |
  v
Is x > 0?
 /      \
Yes      No
 |        |
 v        v
Print    Print
Positive Negative
  \       /
   \     /
     v
    END
```

The decision creates two possible branches.

A CFG helps identify these paths and design suitable test cases.

## 23. Cyclomatic Complexity

### 23.1 Definition

Cyclomatic Complexity is a software metric used to measure the logical complexity of a program by calculating the number of linearly independent paths in its control flow graph.

It was introduced by **Thomas J. McCabe in 1976**.

It is widely used in Basis Path Testing.

### 23.2 Formula

The most commonly used formula is:

\[
V(G)=E-N+2P
\]

Where:

- \(V(G)\) = Cyclomatic Complexity.
- \(E\) = Number of edges.
- \(N\) = Number of nodes.
- \(P\) = Number of connected components.

For a single connected control flow graph:

\[
V(G)=E-N+2
\]

Another commonly used formula for a structured program is:

\[
V(G)=D+1
\]

Where:

- \(D\) = Number of predicate or decision nodes.

### 23.3 Example 1: Using Predicate Nodes

Suppose a program has 3 decision nodes.

\[
V(G)=D+1
\]

\[
V(G)=3+1=4
\]

Therefore, the Cyclomatic Complexity is 4.

It indicates that four linearly independent paths exist in the graph.

### 23.4 Example 2: Using Edges and Nodes

Suppose:

- Number of edges (E) = 10
- Number of nodes (N) = 8
- Number of connected components (P) = 1

\[
V(G)=E-N+2P
\]

\[
V(G)=10-8+2(1)
\]

\[
V(G)=4
\]

Therefore, Cyclomatic Complexity = 4.

### 23.5 Interpretation of Cyclomatic Complexity

| Cyclomatic Complexity | General Interpretation |
|---|---|
| 1 | Simple control flow |
| 2–10 | Generally low to moderate complexity |
| 11–20 | More complex |
| Above 20 | High complexity and potentially difficult to maintain |

These ranges are general guidelines, not universal standards.

### 23.6 Applications of Cyclomatic Complexity

- Measures program complexity.
- Helps identify independent paths.
- Supports Basis Path Testing.
- Helps estimate testing effort.
- Identifies complex modules.
- Supports maintainability assessment.

**Important Exam Facts:**
- Introduced by Thomas J. McCabe.
- Year: 1976.
- Used in White-Box Testing.
- Used in Basis Path Testing.
- Measures independent paths.
- For a single connected graph, \(V(G)=E-N+2\).
- For a structured program, \(V(G)=D+1\).

## 24. Basis Path Testing Procedure

The major steps are:

**Step 1: Draw the Control Flow Graph**

Represent the program using nodes and directed edges.

**Step 2: Calculate Cyclomatic Complexity**

Calculate the number of independent paths using:

\[
V(G)=E-N+2P
\]

**Step 3: Identify Independent Paths**

Identify a basis set of linearly independent paths.

**Step 4: Design Test Cases**

Prepare test cases that execute each independent path.

**Step 5: Execute Test Cases**

Run the test cases and verify the results.

**Step 6: Analyze Results**

Identify defects and verify the required behavior.

## 25. Debugging

### 25.1 Definition

Debugging is the process of identifying, analyzing, locating, and correcting defects in software.

Testing identifies failures or defects, while debugging investigates their causes and attempts to fix them.

### 25.2 Objectives of Debugging

- Locate the source of errors.
- Identify the cause of software failures.
- Correct defects.
- Verify the correction.
- Prevent similar errors in the future.

### 25.3 Debugging Process

1. Reproduce the problem.
2. Collect information about the failure.
3. Identify the possible cause.
4. Locate the defect.
5. Correct the defect.
6. Retest the software.
7. Perform regression testing.

### 25.4 Common Debugging Techniques

**1. Brute Force Method**

Uses print statements, logs, and execution traces to locate errors.

**2. Backtracking**

Starts from the point where the failure occurs and traces backward to identify its cause.

**3. Cause Elimination**

Identifies possible causes and eliminates them systematically using evidence and testing.

**4. Program Slicing**

Examines only the statements that may affect a particular variable or program location.

### 25.5 Testing vs Debugging

| Testing | Debugging |
|---|---|
| Identifies defects or failures | Locates and fixes defects |
| Checks software behavior | Investigates the cause of incorrect behavior |
| Can be performed by testers | Often performed by developers |
| May reveal a failure | Attempts to remove its underlying cause |

**Important:** Testing and debugging are related but different activities.

## 26. Black-Box vs White-Box Testing

| Black-Box Testing | White-Box Testing |
|---|---|
| Internal code is not examined | Internal code is examined |
| Focuses on inputs and outputs | Focuses on program logic and structure |
| Does not require source-code knowledge | Requires knowledge of source code |
| Based on specifications | Based on code and control flow |
| Equivalence Partitioning | Statement Coverage |
| Boundary Value Analysis | Branch Coverage |
| Decision Table Testing | Condition Coverage |
| State Transition Testing | Basis Path Testing |

## 27. Testing Levels vs Testing Techniques

It is important not to confuse testing levels with testing techniques.

| Testing Levels | Testing Techniques |
|---|---|
| Unit Testing | Black-Box Testing |
| Integration Testing | White-Box Testing |
| Validation Testing | Equivalence Class Partitioning |
| System Testing | Boundary Value Analysis |
| Acceptance Testing | Statement, Branch and Condition Coverage |

**Exam Point:** Unit, Integration, System, and Acceptance Testing are testing levels or stages. Black-Box and White-Box Testing are testing approaches or techniques.

## 28. Important Comparison Tables

### 28.1 Unit Testing vs Integration Testing

| Unit Testing | Integration Testing |
|---|---|
| Tests individual modules | Tests combined modules |
| Focuses on individual component logic | Focuses on interfaces and interactions |
| Usually performed by developers | Performed by developers or testers |
| Uses drivers and stubs when required | Uses integration approaches such as Top-Down and Bottom-Up |

### 28.2 System Testing vs Acceptance Testing

| System Testing | Acceptance Testing |
|---|---|
| Tests the complete integrated system | Determines whether the system is acceptable |
| Checks system requirements | Checks business and user requirements |
| Generally performed by testing teams | Generally involves customers or end users |
| Focuses on overall system behavior | Focuses on readiness for acceptance or delivery |

### 28.3 Alpha Testing vs Beta Testing

| Alpha Testing | Beta Testing |
|---|---|
| Controlled environment | Real-world user environment |
| Usually at developer's site | Usually at user's site |
| Performed before Beta Testing | Performed after Alpha Testing |
| Internal testers and selected users | Selected external users |

### 28.4 Verification vs Testing

| Verification | Testing |
|---|---|
| Checks whether work products meet specifications | Evaluates software behavior and identifies defects |
| Can be static | Commonly dynamic |
| Includes reviews and inspections | Includes execution-based testing |
| Does not necessarily execute code | Usually executes software |

## 29. Important Formula Sheet

| Metric | Formula |
|---|---|
| Statement Coverage | (Executed Statements / Total Executable Statements) × 100 |
| Branch Coverage | (Executed Branches / Total Branches) × 100 |
| Condition Coverage | (Conditions evaluated both TRUE and FALSE / Total Conditions) × 100 |
| Cyclomatic Complexity | V(G) = E − N + 2P |
| Single Connected CFG | V(G) = E − N + 2 |
| Structured Program | V(G) = D + 1 |

Where:

- E = Number of edges.
- N = Number of nodes.
- P = Number of connected components.
- D = Number of decision or predicate nodes.

## 30. Important Exam-Oriented Facts

1. Software Testing identifies defects and evaluates software quality.
2. Exhaustive Testing is generally impossible.
3. Testing shows the presence of defects, not their complete absence.
4. Verification asks: "Are we building the product right?"
5. Validation asks: "Are we building the right product?"
6. Error is a human mistake.
7. Fault is a defect in a software artifact.
8. Failure is incorrect behavior during execution.
9. Unit Testing tests individual components.
10. Integration Testing tests interactions between modules.
11. Top-Down Integration Testing uses stubs.
12. Bottom-Up Integration Testing uses drivers.
13. Sandwich Testing combines Top-Down and Bottom-Up approaches.
14. Big-Bang Testing integrates most or all modules at once.
15. System Testing evaluates the complete integrated system.
16. Acceptance Testing checks whether the software is acceptable to users or customers.
17. Alpha Testing generally occurs before Beta Testing.
18. Beta Testing involves selected real users.
19. Black-Box Testing does not require knowledge of internal code.
20. White-Box Testing examines internal program structure.
21. Equivalence Class Partitioning divides the input domain into valid and invalid classes.
22. Boundary Value Analysis focuses on values at and around boundaries.
23. Statement Coverage checks executable statements.
24. Branch Coverage checks decision outcomes.
25. Condition Coverage checks individual Boolean conditions.
26. Basis Path Testing uses independent execution paths.
27. Control Flow Graph represents program execution flow.
28. Cyclomatic Complexity was introduced by Thomas J. McCabe in 1976.
29. Cyclomatic Complexity measures linearly independent paths.
30. Debugging identifies and corrects the cause of defects.

## 31. Quick Revision Table

| Topic | Key Concept |
|---|---|
| Software Testing | Evaluating software to identify defects |
| Verification | Building the product right |
| Validation | Building the right product |
| Error | Human mistake |
| Fault | Software defect |
| Failure | Incorrect execution behavior |
| Unit Testing | Individual module testing |
| Integration Testing | Combined module testing |
| Top-Down | Uses stubs |
| Bottom-Up | Uses drivers |
| Validation Testing | Checks against requirements |
| System Testing | Complete system testing |
| Acceptance Testing | User/customer acceptance |
| Alpha Testing | Controlled testing before Beta |
| Beta Testing | Real-user testing |
| Black-Box Testing | Input-output based |
| White-Box Testing | Internal code-based |
| ECP | Divides input into equivalence classes |
| BVA | Tests boundary values |
| Statement Coverage | Executed statements |
| Branch Coverage | Executed decision outcomes |
| Condition Coverage | TRUE/FALSE evaluation of conditions |
| CFG | Control Flow Graph |
| Basis Path Testing | Independent paths |
| Cyclomatic Complexity | Measures independent paths |
| Debugging | Locating and correcting defects |

## 32. Final Revision: Most Important Topics for BPSC TRE 4.0

Give special attention to the following topics:

1. Principles and objectives of Software Testing.
2. Verification vs Validation.
3. Error vs Fault vs Failure.
4. Different levels of Software Testing.
5. Unit Testing and Integration Testing.
6. Top-Down vs Bottom-Up Integration Testing.
7. Drivers and Stubs.
8. System Testing and its types.
9. Acceptance Testing.
10. Alpha Testing vs Beta Testing.
11. Black-Box vs White-Box Testing.
12. Equivalence Class Partitioning.
13. Boundary Value Analysis with numerical examples.
14. Statement, Branch and Condition Coverage.
15. Control Flow Graph.
16. Basis Path Testing.
17. Cyclomatic Complexity numerical problems.
18. Debugging techniques.

---

**The Dheeraj Academy | BPSC TRE 4.0 | PGT Computer Science**
