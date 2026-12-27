**The Dheeraj Academy | Software Engineering | BPSC TRE 4.0**

# Chapter-3: Software Design

## 1. Fundamentals of Software Design

### 1.1 Introduction

Software Design is the process of converting software requirements into a structured plan or blueprint for developing a software system.

It defines the architecture, components, interfaces, data structures and algorithms required to implement the software.

**Example:** For an online shopping application, software design defines:
- User registration and login modules.
- Product management module.
- Shopping cart module.
- Payment module.
- Database structure.
- Communication between different modules.

### 1.2 Definition

Software Design is the process of defining the architecture, components, interfaces and other characteristics of a software system to satisfy specified requirements.

### 1.3 Objectives of Software Design

1. Convert requirements into an implementation plan.
2. Develop a modular and structured system.
3. Reduce software complexity.
4. Improve maintainability and reusability.
5. Improve software performance and reliability.
6. Reduce development cost.
7. Ensure that the software satisfies user requirements.

### 1.4 Importance of Software Design

- Provides a blueprint for coding.
- Makes software development systematic.
- Helps identify design problems early.
- Improves communication among developers.
- Reduces future maintenance efforts.
- Supports software testing.
- Improves overall software quality.

### 1.5 Software Design Process

```text
       Software Requirements
                |
                v
       Architectural Design
                |
                v
           Data Design
                |
                v
       Interface Design
                |
                v
      Component-Level Design
                |
                v
       Software Implementation
```

**Important:** Software design acts as a bridge between software requirements and software implementation.

---

## 2. Software Design Concepts

Software design concepts are fundamental principles used to develop an effective software structure.

Important design concepts include:

1. Abstraction.
2. Modularity.
3. Software Architecture.
4. Information Hiding.
5. Functional Independence.
6. Refinement.
7. Separation of Concerns.
8. Design Patterns.

### 2.1 Abstraction

Abstraction is the process of hiding unnecessary implementation details and showing only the essential features of an object or system.

It focuses on **what an object does rather than how it does it**.

**Example:** A user drives a car using the steering wheel, accelerator and brake without knowing the internal working of the engine.

In software:
- A user calls a function without knowing its internal implementation.
- A database user accesses records without understanding their physical storage.

#### Types of Abstraction

**1. Data Abstraction**

Data Abstraction hides the internal representation of data and exposes only the necessary operations.

Example: A stack provides `push()` and `pop()` operations without exposing its internal implementation.

**2. Procedural Abstraction**

Procedural Abstraction represents a sequence of operations through a procedure or function.

Example:

```cpp
calculateSalary();
```

The user can call the function without knowing its internal calculations.

**3. Control Abstraction**

Control Abstraction hides the internal details of control mechanisms such as loops and conditional operations behind higher-level constructs.

### Advantages of Abstraction

- Reduces complexity.
- Improves maintainability.
- Hides implementation details.
- Improves reusability.
- Makes software easier to understand.

---

### 2.2 Modularity

Modularity is the process of dividing a software system into smaller, independent and manageable components called modules.

Each module performs a specific task.

**Example:** An online banking application may contain:
- Login Module.
- Account Management Module.
- Fund Transfer Module.
- Transaction History Module.
- Notification Module.

### Advantages of Modularity

1. Reduces complexity.
2. Makes debugging easier.
3. Supports parallel development.
4. Improves reusability.
5. Simplifies maintenance.
6. Makes testing easier.

### Disadvantages of Excessive Modularity

- Increases communication overhead between modules.
- May increase integration complexity.
- Too many small modules can make the system difficult to manage.

**Exam Point:** A good software design should have high cohesion and low coupling.

---

### 2.3 Information Hiding

Information Hiding is a design principle in which the internal implementation details of a module are hidden from other modules.

Only necessary interfaces are exposed.

**Example:** A user can use an ATM to withdraw money without knowing the internal processing of the banking system.

### Advantages

- Reduces dependency between modules.
- Protects internal data.
- Improves maintainability.
- Allows internal implementation changes without affecting other modules.

**Important:** Information Hiding is closely related to encapsulation in Object-Oriented Programming.

---

### 2.4 Functional Independence

Functional Independence means designing modules so that each module performs a specific task with minimum dependency on other modules.

It is achieved through:

1. High Cohesion.
2. Low Coupling.

**Ideal Software Design:**

```text
       High Cohesion
             +
        Low Coupling
             |
             v
      Better Software Design
```

---

### 2.5 Refinement

Refinement is the process of gradually transforming a high-level design into a more detailed design.

It follows a step-by-step approach.

**Example:**

```text
Online Shopping System
          |
          v
    Order Management
          |
          v
    Process Order
          |
          v
 Validate Payment
          |
          v
 Update Order Status
```

It is also known as stepwise refinement.

### Advantages

- Converts complex problems into smaller problems.
- Improves clarity.
- Helps developers understand implementation details.
- Supports systematic development.

---

### 2.6 Separation of Concerns

Separation of Concerns means dividing a software system into different sections, where each section handles a particular responsibility.

**Example:** In a web application:
- Presentation Layer: User interface.
- Business Logic Layer: Application rules.
- Data Access Layer: Database operations.

It improves maintainability and reduces complexity.

---

## 3. Software Architecture

### 3.1 Definition

Software Architecture is the high-level structure of a software system that defines its major components, their relationships and the principles governing their design and evolution.

It describes the overall organization of the system.

### 3.2 Elements of Software Architecture

1. Components: Major building blocks of a system.
2. Connectors: Mechanisms through which components communicate.
3. Interfaces: Define how components interact.
4. Configuration: Arrangement of components and their relationships.
5. Architectural Constraints: Rules and restrictions governing the architecture.

### 3.3 Importance of Software Architecture

- Defines the overall system structure.
- Supports scalability.
- Improves maintainability.
- Helps developers understand system organization.
- Supports performance and security decisions.
- Reduces architectural risks.

### 3.4 Common Software Architectural Styles

#### 1. Data-Centered Architecture

In this architecture, a central data repository is accessed by multiple components.

**Example:** A database-centered application where different modules access a common database.

```text
       Module A
           |
           v
Module B -> Database <- Module C
           ^
           |
       Module D
```

**Advantages:**
- Centralized data management.
- Easier data sharing.
- Consistent data storage.

**Disadvantages:**
- Central repository can become a bottleneck.
- Failure of the central repository can affect the whole system.

#### 2. Data Flow Architecture

In Data Flow Architecture, data passes through a sequence of processing components.

Each component transforms input data into output data.

**Example:** Compiler architecture.

```text
Source Code
     |
     v
Lexical Analysis
     |
     v
Syntax Analysis
     |
     v
Semantic Analysis
     |
     v
Intermediate Code
     |
     v
Code Generation
```

#### 3. Call and Return Architecture

In this architecture, the system is divided into modules that call other modules to perform specific tasks.

Examples:
- Main program and subprograms.
- Function calls in procedural programming.

#### 4. Object-Oriented Architecture

The system is organized around objects that contain data and related operations.

**Example:** A banking system with Customer, Account and Transaction objects.

#### 5. Layered Architecture

The system is divided into multiple layers, where each layer provides services to the layer above it.

**Example:**

```text
       Presentation Layer
                |
                v
       Business Logic Layer
                |
                v
         Data Access Layer
                |
                v
          Database Layer
```

**Advantages:**
- Separation of responsibilities.
- Easier maintenance.
- Better modularity.
- Layers can sometimes be modified independently.

**Disadvantages:**
- Communication between layers may add overhead.
- Designing the correct layer boundaries can be difficult.

---

## 4. Architectural Design Elements

Architectural Design is the process of defining the major components of a software system and their relationships.

Important architectural design elements include:

| Element | Description |
|---|---|
| Components | Major functional parts of the system |
| Connectors | Communication mechanisms between components |
| Interfaces | Define interaction points |
| Data Elements | Data used and exchanged by components |
| Constraints | Restrictions on architectural decisions |
| Deployment Elements | Hardware or execution environments where components run |

### 4.1 Architectural Design Decisions

Architectural design decisions may include:

- Selecting an architectural style.
- Defining system components.
- Selecting communication mechanisms.
- Defining data storage.
- Determining security mechanisms.
- Planning scalability and performance.
- Defining deployment architecture.

### 4.2 Architectural Design vs Detailed Design

| Architectural Design | Detailed Design |
|---|---|
| Defines high-level system structure | Defines internal details of components |
| Focuses on major components | Focuses on algorithms and internal logic |
| Defines component relationships | Defines data structures and operations |
| Provides overall system blueprint | Provides implementation-level blueprint |

---

## 5. Architectural Design

### 5.1 Definition

Architectural Design describes the organization of a software system into major components and defines how those components interact.

It is also known as high-level design.

### 5.2 Activities of Architectural Design

1. Identify major system components.
2. Select an appropriate architectural style.
3. Define component relationships.
4. Define communication mechanisms.
5. Identify system constraints.
6. Evaluate performance, security and scalability.
7. Document the architecture.

### 5.3 Common Architectural Patterns

#### 1. Client-Server Architecture

In Client-Server Architecture, clients request services and servers provide those services.

**Example:** A web browser requests a webpage from a web server.

```text
Client 1 ----\
              \
Client 2 ------> Server
              /
Client 3 ----/
```

Advantages:
- Centralized management.
- Easier resource sharing.
- Centralized security and data management.

Disadvantages:
- Server may become a bottleneck.
- Server failure may affect multiple clients.

#### 2. Model-View-Controller (MVC)

MVC is an architectural pattern that separates an application into three components:

**Model**
- Manages data and business logic.
- Handles application data.

**View**
- Displays information to the user.
- Represents the user interface.

**Controller**
- Handles user input.
- Coordinates interactions between Model and View.

```text
          User
            |
            v
       Controller
        /      \
       v        v
    Model     View
       \        /
        \      /
         Update
```

**Advantages:**
- Separation of concerns.
- Easier maintenance.
- Supports parallel development.
- Improves code organization.

**Example:** In a web application, the Controller receives a login request, the Model verifies user credentials and the View displays the result.

#### 3. Microservices Architecture

Microservices Architecture divides an application into small, independent services.

Each service handles a specific business capability and communicates through APIs or messaging.

**Example:** An e-commerce application may have:
- User Service.
- Product Service.
- Order Service.
- Payment Service.
- Notification Service.

Advantages:
- Independent deployment.
- Independent scaling.
- Better service-level modularity.

Disadvantages:
- Distributed system complexity.
- Network communication overhead.
- More complex monitoring and security.

---

## 6. Data Design

### 6.1 Definition

Data Design is the process of defining how data will be organized, stored, accessed and managed in a software system.

It converts data requirements into suitable data structures and database designs.

### 6.2 Objectives of Data Design

1. Organize data efficiently.
2. Reduce data redundancy.
3. Maintain data consistency.
4. Improve data retrieval performance.
5. Ensure data integrity.
6. Support security and data protection.

### 6.3 Activities of Data Design

- Identifying data entities.
- Defining attributes.
- Defining relationships.
- Selecting data structures.
- Designing database schemas.
- Defining keys and constraints.
- Applying normalization where appropriate.

### 6.4 Example

For a student management system:

**STUDENT Table**

| Student_ID | Name | Course_ID |
|---|---|---|
| 101 | Amit | C01 |
| 102 | Ravi | C02 |
| 103 | Neha | C01 |

**COURSE Table**

| Course_ID | Course_Name |
|---|---|
| C01 | Computer Science |
| C02 | Mathematics |

Here, `Course_ID` in the STUDENT table can act as a foreign key referencing the COURSE table.

### 6.5 Importance of Data Design

- Reduces duplication.
- Improves data integrity.
- Makes database management easier.
- Supports efficient data access.
- Helps maintain consistency.

---

## 7. Component-Level Design

### 7.1 Definition

Component-Level Design is the process of defining the internal structure and detailed functionality of individual software components or modules.

It describes how each component performs its assigned task.

It is also known as detailed design in many software engineering contexts.

### 7.2 Objectives

- Define internal component logic.
- Identify functions and methods.
- Define inputs and outputs.
- Select data structures.
- Define algorithms.
- Make components easier to implement and test.

### 7.3 Example

Consider a payment component.

```text
       Payment Module
             |
             v
      Validate Payment
             |
             v
      Check Account Balance
             |
             v
      Process Transaction
             |
             v
      Generate Receipt
```

### 7.4 Component-Level Design Elements

- Data structures.
- Algorithms.
- Interfaces.
- Functions and methods.
- Error handling.
- Internal control logic.

### Architectural Design vs Component-Level Design

| Architectural Design | Component-Level Design |
|---|---|
| High-level design | Detailed design |
| Defines major components | Defines internal component functionality |
| Focuses on system organization | Focuses on algorithms and logic |
| Defines relationships between components | Defines internal operations of components |

---

## 8. Function-Oriented Design

### 8.1 Definition

Function-Oriented Design is a software design approach in which the system is divided into a set of functions or procedures.

Each function performs a specific task.

It focuses on **what operations the system performs**.

### 8.2 Characteristics

1. Function-based decomposition.
2. Top-down design approach.
3. Uses functional decomposition.
4. Often uses Data Flow Diagrams.
5. Uses structure charts to represent module hierarchy.
6. Data and functions are generally treated separately.

### 8.3 Functional Decomposition

Functional Decomposition is the process of breaking a large function into smaller sub-functions.

**Example:**

```text
       Banking System
              |
       +------+------+
       |      |      |
       v      v      v
     Deposit Withdraw Balance
```

### 8.4 Structure Chart

A Structure Chart is a graphical representation of the hierarchical organization of modules and their calling relationships.

Example:

```text
          Main Program
                |
        +-------+-------+
        |       |       |
        v       v       v
      Input  Process  Output
                |
          +-----+-----+
          |           |
          v           v
       Calculate   Validate
```

### 8.5 Advantages

- Simple and systematic.
- Suitable for procedural programming.
- Supports top-down decomposition.
- Easy to understand for function-based systems.

### 8.6 Disadvantages

- Data and functions are handled separately.
- Changes in data structures may affect multiple functions.
- Reusability may be limited.
- Can become difficult to maintain in large systems.

---

## 9. Object-Oriented Design (OOD)

### 9.1 Definition

Object-Oriented Design is a software design approach in which a system is organized around objects containing data and related operations.

It uses object-oriented concepts such as:
- Class.
- Object.
- Encapsulation.
- Abstraction.
- Inheritance.
- Polymorphism.

### 9.2 Main Concepts

#### 1. Class

A Class is a blueprint or template used to create objects.

#### 2. Object

An Object is an instance of a class.

#### 3. Encapsulation

Encapsulation combines data and methods into a single unit and controls access to internal data.

#### 4. Abstraction

Abstraction hides unnecessary implementation details and exposes essential features.

#### 5. Inheritance

Inheritance allows one class to acquire properties and methods of another class.

#### 6. Polymorphism

Polymorphism allows the same interface or operation to exhibit different behaviors.

### 9.3 Example

```cpp
class Student {
private:
    int rollNo;

public:
    void setRollNo(int r) {
        rollNo = r;
    }

    int getRollNo() {
        return rollNo;
    }
};

int main() {
    Student s1;
    s1.setRollNo(101);
    return 0;
}
```

Here:
- `Student` is a class.
- `s1` is an object.
- `rollNo` is a data member.
- `setRollNo()` and `getRollNo()` are member functions.
- Private access provides data hiding.

### 9.4 Advantages of Object-Oriented Design

1. Supports code reusability.
2. Improves modularity.
3. Supports encapsulation and data hiding.
4. Makes maintenance easier.
5. Models real-world entities effectively.
6. Supports inheritance and polymorphism.

### 9.5 Function-Oriented Design vs Object-Oriented Design

| Function-Oriented Design | Object-Oriented Design |
|---|---|
| Focuses on functions | Focuses on objects |
| Divides system into functions | Divides system into classes and objects |
| Data and functions are generally separate | Data and methods are combined |
| Uses functional decomposition | Uses object-oriented decomposition |
| Often follows a top-down approach | Can use iterative and incremental approaches |
| Data sharing may be more widespread | Encapsulation controls data access |
| Common in procedural languages | Common in Java, C++ and C# |

**Important:** Function-oriented design is not restricted to one programming language, and object-oriented design is not automatically better for every type of system. The choice depends on requirements and project characteristics.

---

## 10. Cohesion and Coupling

Cohesion and Coupling are two important measures of software modularity and design quality.

A good software design should have:

- High Cohesion.
- Low Coupling.

### 10.1 Cohesion

Cohesion is the degree to which the elements within a module are related to one another.

It measures how strongly the responsibilities of a module are connected.

**High Cohesion is desirable.**

Example: A module that only handles student registration has high cohesion if all its functions support that single responsibility.

### Types of Cohesion

The commonly taught types of cohesion, from weakest to strongest, are:

#### 1. Coincidental Cohesion

Unrelated tasks are grouped together in the same module.

Example: A module containing printing, calculating salary and displaying student details without any meaningful relationship.

It is the weakest form of cohesion.

#### 2. Logical Cohesion

Tasks that are logically similar are grouped together.

Example: A module that performs different types of input operations.

#### 3. Temporal Cohesion

Tasks that are executed at the same time are grouped together.

Example: A module that performs initialization operations when the system starts.

#### 4. Procedural Cohesion

Elements are grouped because they follow a specific sequence of execution.

Example: A module that validates user details and then displays a message.

#### 5. Communicational Cohesion

Elements are grouped because they operate on the same data.

Example: A module that reads and updates the same customer record.

#### 6. Sequential Cohesion

The output of one operation becomes the input of the next operation.

Example: A module that reads data, processes it and passes the result to another operation.

#### 7. Functional Cohesion

All elements of a module contribute to one well-defined task.

Example: A module that calculates the tax amount.

It is the strongest form of cohesion in the traditional classification.

### Cohesion Order

```text
Weakest
   |
   v
Coincidental
   |
   v
Logical
   |
   v
Temporal
   |
   v
Procedural
   |
   v
Communicational
   |
   v
Sequential
   |
   v
Functional
   |
   v
Strongest
```

**Memory Trick:**

C L T P C S F

Coincidental → Logical → Temporal → Procedural → Communicational → Sequential → Functional

---

### 10.2 Coupling

Coupling is the degree of dependency or interconnection between different modules of a software system.

It measures how strongly one module depends on another.

**Low Coupling is desirable.**

### Types of Coupling

The commonly taught types of coupling, from strongest to weakest, are:

#### 1. Content Coupling

One module directly accesses or modifies the internal data or code of another module.

It is the strongest and least desirable form of coupling.

#### 2. Common Coupling

Multiple modules share the same global data.

Example: Different modules access a common global variable.

#### 3. External Coupling

Modules depend on externally imposed formats, communication protocols or devices.

Example: Two modules depend on the same external file format.

#### 4. Control Coupling

One module passes control information to another module that affects its execution.

Example: A function receives a flag that determines which operation it should perform.

#### 5. Stamp Coupling

Modules share a composite data structure, but each module uses only some of its fields.

Example: Passing an entire student record to a function that only needs the student's name.

#### 6. Data Coupling

Modules communicate by passing only the necessary data through parameters.

Example: Passing two numbers to a function that calculates their sum.

#### 7. Message Coupling

Modules communicate only through messages or public interfaces without sharing internal implementation details.

It is commonly associated with object-oriented and distributed systems.

**Note:** Message coupling is included in some classifications, while traditional textbooks commonly list six coupling types. For traditional exam questions, learn the six types from Content to Data Coupling.

### Coupling Order

```text
Strongest / Worst
       |
       v
    Content
       |
       v
     Common
       |
       v
    External
       |
       v
     Control
       |
       v
      Stamp
       |
       v
      Data
       |
       v
Message (in extended classifications)
       |
       v
Weakest / Best
```

### 10.3 Cohesion vs Coupling

| Cohesion | Coupling |
|---|---|
| Measures relationships within a module | Measures dependency between modules |
| Internal relationship | Inter-module relationship |
| High cohesion is desirable | Low coupling is desirable |
| Focuses on module responsibility | Focuses on module dependency |
| Functional cohesion is strongest in traditional classification | Data coupling is weakest in traditional six-type classification |

### 10.4 Ideal Software Design

```text
       High Cohesion
             +
        Low Coupling
             |
             v
       Modular Design
             |
             v
    Maintainable Software
```

**Most Important Exam Point:** High cohesion and low coupling improve software maintainability, testability and reusability.

---

## 11. Software Design Principles

Software Design Principles are guidelines used to develop understandable, reliable and maintainable software.

### 11.1 Important Design Principles

#### 1. Modularity

Divide the system into small and manageable modules.

#### 2. Abstraction

Hide unnecessary details and expose essential functionality.

#### 3. Information Hiding

Hide the internal implementation of modules.

#### 4. Separation of Concerns

Separate different responsibilities into independent sections.

#### 5. High Cohesion

Keep related responsibilities together in a module.

#### 6. Low Coupling

Minimize dependencies between modules.

#### 7. Reusability

Design components so that they can be reused in other systems.

#### 8. Simplicity

Avoid unnecessary complexity.

#### 9. Maintainability

Design software so that future changes can be made easily.

#### 10. Design for Change

Consider possible future changes while designing the system.

### 11.2 SOLID Principles

SOLID is a collection of five important object-oriented design principles.

#### S – Single Responsibility Principle (SRP)

A class should have one primary responsibility and one main reason to change.

Example: A class responsible for employee salary calculation should not also handle database backup.

#### O – Open/Closed Principle (OCP)

Software entities should be open for extension but closed for modification.

Meaning: New functionality should preferably be added without changing existing, tested code.

#### L – Liskov Substitution Principle (LSP)

Objects of a superclass should be replaceable with objects of its subclasses without breaking the correctness of the program.

#### I – Interface Segregation Principle (ISP)

Clients should not be forced to depend on interfaces they do not use.

Meaning: Prefer smaller, specific interfaces instead of one large interface.

#### D – Dependency Inversion Principle (DIP)

High-level modules should not depend directly on low-level modules. Both should depend on abstractions.

### SOLID Quick Revision

| Principle | Meaning |
|---|---|
| S | Single Responsibility |
| O | Open/Closed |
| L | Liskov Substitution |
| I | Interface Segregation |
| D | Dependency Inversion |

**Exam Point:** SOLID principles are associated with object-oriented software design.

---

## 12. Software Design Models

### 12.1 Definition

A Software Design Model is a representation of the software system that describes its structure, behavior, data and interactions.

It provides a blueprint for implementation.

### 12.2 Types of Software Design Models

#### 1. Data Design Model

Describes data structures, database schemas, entities and relationships.

#### 2. Architectural Design Model

Describes the overall system architecture and relationships between major components.

#### 3. Interface Design Model

Describes how users and software components interact with the system.

It includes:
- User interfaces.
- External interfaces.
- Internal component interfaces.

#### 4. Component-Level Design Model

Describes the internal logic, algorithms and data structures of individual components.

#### 5. Deployment Design Model

Describes how software components are distributed across hardware nodes or execution environments.

### 12.3 Design Model Elements

| Design Model | Main Focus |
|---|---|
| Data Design | Data organization and storage |
| Architectural Design | Overall system structure |
| Interface Design | Interaction between users and components |
| Component-Level Design | Internal logic and algorithms |
| Deployment Design | Physical deployment of components |

### 12.4 UML in Software Design

UML stands for Unified Modeling Language.

It is a standard visual modeling language used to specify, visualize and document software systems.

Important UML diagrams:

**Structural Diagrams:**
- Class Diagram.
- Object Diagram.
- Component Diagram.
- Deployment Diagram.
- Package Diagram.

**Behavioral Diagrams:**
- Use Case Diagram.
- Activity Diagram.
- State Machine Diagram.
- Sequence Diagram.
- Communication Diagram.

**Exam Point:** UML is a modeling language, not a programming language or a software development process.

---

## 13. Important Comparisons for BPSC TRE 4.0

### 13.1 Abstraction vs Encapsulation

| Abstraction | Encapsulation |
|---|---|
| Hides unnecessary implementation details | Combines data and methods into a single unit and controls access |
| Focuses on essential features | Focuses on data protection and controlled access |
| Describes what an object does | Organizes how data and operations are bundled |
| Achieved through abstract classes and interfaces, among other techniques | Achieved using classes and access modifiers |

### 13.2 Architectural Design vs Data Design

| Architectural Design | Data Design |
|---|---|
| Defines overall system structure | Defines data organization |
| Focuses on components and their relationships | Focuses on data structures and database schemas |
| Determines architectural style | Determines data models and storage structure |

### 13.3 Function-Oriented vs Object-Oriented Design

| Function-Oriented | Object-Oriented |
|---|---|
| Function-based | Object-based |
| Functional decomposition | Object-oriented decomposition |
| Data and functions are generally separate | Data and methods are combined |
| Emphasizes operations | Emphasizes objects and their interactions |
| Suitable for procedural systems | Suitable for systems modeled around objects |

### 13.4 Cohesion vs Coupling

| Cohesion | Coupling |
|---|---|
| Relationship within a module | Dependency between modules |
| High is good | Low is good |
| Functional is strongest in traditional classification | Data is weakest in traditional classification |

---

## 14. Important Exam Facts – Quick Revision

| Topic | Important Fact |
|---|---|
| Software Design | Converts requirements into a software blueprint |
| Abstraction | Hides unnecessary implementation details |
| Data Abstraction | Hides internal data representation |
| Procedural Abstraction | Hides internal steps of a procedure |
| Modularity | Divides software into smaller modules |
| Information Hiding | Hides internal module details |
| Functional Independence | Achieved through high cohesion and low coupling |
| Refinement | Step-by-step detailing of a design |
| Software Architecture | High-level structure of a software system |
| Data-Centered Architecture | Uses a central data repository |
| Data Flow Architecture | Data passes through processing components |
| Layered Architecture | Organizes software into layers |
| Client-Server | Clients request services from servers |
| MVC | Model, View and Controller |
| Data Design | Defines data organization and storage |
| Component-Level Design | Defines internal component logic |
| Function-Oriented Design | Focuses on functions |
| Object-Oriented Design | Focuses on objects |
| Cohesion | Relationship within a module |
| Coupling | Dependency between modules |
| Functional Cohesion | Strongest traditional type of cohesion |
| Coincidental Cohesion | Weakest type of cohesion |
| Content Coupling | Strongest type of coupling |
| Data Coupling | Weakest type in traditional six-type classification |
| SOLID | Five object-oriented design principles |
| UML | Unified Modeling Language |
| UML Class Diagram | Represents classes and their relationships |
| UML Use Case Diagram | Represents actors and system functions |

---

## 15. Important Orders for Revision

### Cohesion: Weakest to Strongest

1. Coincidental
2. Logical
3. Temporal
4. Procedural
5. Communicational
6. Sequential
7. Functional

### Coupling: Strongest to Weakest

1. Content
2. Common
3. External
4. Control
5. Stamp
6. Data

### Software Design Hierarchy

```text
       Software Requirements
                |
                v
       Architectural Design
                |
                v
            Data Design
                |
                v
          Interface Design
                |
                v
       Component-Level Design
                |
                v
         Implementation
```

---

## 16. Chapter Summary

In this chapter, we covered:

1. Fundamentals of Software Design.
2. Software Design Concepts.
3. Abstraction and Modularity.
4. Information Hiding and Functional Independence.
5. Software Architecture.
6. Architectural Design Elements.
7. Architectural Design Patterns.
8. Data Design.
9. Component-Level Design.
10. Function-Oriented Design.
11. Object-Oriented Design.
12. Cohesion and Coupling.
13. Software Design Principles.
14. SOLID Principles.
15. Software Design Models.
16. UML and its important diagrams.
---

**The Dheeraj Academy | BPSC TRE 4.0 | Computer Science**
