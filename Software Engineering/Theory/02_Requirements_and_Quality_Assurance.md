**The Dheeraj Academy | Software Engineering | BPSC TRE 4.0**

# Chapter-2: Software Requirements and Quality Assurance

## 1. Software Requirement Analysis

### 1.1 Introduction

Software Requirement Analysis is the process of understanding, collecting, analyzing, documenting and validating the requirements of a software system.

It helps developers understand **what the customer wants from the software** before designing and developing it.

**Example:** For an online shopping application, requirements may include:
- User registration and login.
- Searching for products.
- Adding products to a cart.
- Online payment.
- Order tracking.
- Admin management.

### 1.2 Objectives of Requirement Analysis

1. Understand customer needs.
2. Identify functional and non-functional requirements.
3. Define the scope of the software.
4. Identify constraints and limitations.
5. Remove ambiguity and conflicts in requirements.
6. Reduce development cost and time.
7. Provide a foundation for software design and testing.

### 1.3 Importance of Requirement Analysis

- Reduces misunderstandings between developers and customers.
- Helps estimate project cost and time.
- Prevents unnecessary changes during development.
- Improves software quality.
- Provides a clear development roadmap.

**Important:** Errors in requirements can become expensive if discovered during later stages of software development.

---

## 2. Requirement Engineering Process

### 2.1 Definition

Requirement Engineering is a systematic process of discovering, analyzing, documenting, validating and managing software requirements.

It ensures that the final software satisfies customer expectations.

### 2.2 Steps of Requirement Engineering

The major activities are:

1. **Inception:** Understand the basic problem, project objectives and stakeholders.
2. **Requirement Elicitation:** Collect requirements from customers and users.
3. **Requirement Analysis:** Analyze requirements, identify conflicts and check feasibility.
4. **Requirement Negotiation:** Resolve conflicts and prioritize requirements.
5. **Requirement Specification:** Document requirements in the SRS.
6. **Requirement Validation:** Check whether requirements are correct, complete and consistent.
7. **Requirement Management:** Manage requirement changes throughout the project.

### Requirement Engineering Process Flow

```text
        Inception
            |
            v
   Requirement Elicitation
            |
            v
    Requirement Analysis
            |
            v
   Requirement Negotiation
            |
            v
  Requirement Specification
            |
            v
   Requirement Validation
            |
            v
   Requirement Management
```

**Exam Point:** Requirement Engineering is not limited to requirement collection. It also includes specification, validation and management.

---

## 3. Requirement Elicitation

### 3.1 Definition

Requirement Elicitation is the process of collecting requirements from stakeholders, customers, users and other relevant sources.

It identifies the actual needs and expectations of the users.

### 3.2 Stakeholders

Stakeholders are individuals or organizations that are affected by or have an interest in the software system.

Examples:
- Customers.
- End users.
- Project managers.
- Developers.
- Testers.
- System administrators.
- Government or regulatory authorities.

### 3.3 Requirement Elicitation Techniques

#### 1. Interview

An interview is a direct conversation between the requirement analyst and stakeholders to collect information.

Types:
- Structured Interview: Questions are predefined.
- Unstructured Interview: Questions are flexible and open-ended.
- Semi-structured Interview: Combination of structured and unstructured interviews.

**Advantages:**
- Direct interaction.
- Detailed information.
- Immediate clarification of doubts.

#### 2. Questionnaire

A questionnaire is a set of written questions distributed among users to collect requirements.

**Advantages:**
- Useful for collecting information from many users.
- Saves time.
- Easy to analyze responses.

#### 3. Observation

The analyst observes users while they perform their daily activities.

It helps understand actual working procedures.

**Example:** Observing a bank employee while processing customer transactions.

#### 4. Brainstorming

Brainstorming is a group activity in which participants generate ideas to identify possible requirements and solutions.

**Important:** During initial brainstorming, ideas are generally encouraged before evaluation and selection.

#### 5. Joint Application Development (JAD)

JAD is a structured workshop in which users, managers, developers and analysts work together to identify and finalize requirements.

**Advantages:**
- Faster requirement collection.
- Better communication.
- Reduces misunderstandings.

#### 6. Prototyping

A prototype is an early working model of the software developed to understand and clarify user requirements.

Users provide feedback after interacting with the prototype.

**Example:** Creating a sample login page before developing the complete application.

#### 7. Document Analysis

Existing documents, reports, forms and manuals are studied to understand the current system and its requirements.

### Comparison of Elicitation Techniques

| Technique | Main Purpose |
|---|---|
| Interview | Direct discussion with stakeholders |
| Questionnaire | Collect information from many users |
| Observation | Understand actual user activities |
| Brainstorming | Generate new ideas |
| JAD | Collaborative requirement gathering |
| Prototyping | Understand requirements through an early model |
| Document Analysis | Study existing documents and systems |

---

## 4. Requirement Analysis and Modeling Techniques

### 4.1 Requirement Analysis

Requirement Analysis is the process of examining collected requirements to identify errors, inconsistencies, conflicts, missing information and feasibility issues.

Major activities:
- Requirement classification.
- Requirement prioritization.
- Conflict resolution.
- Feasibility analysis.
- Requirement modeling.
- Requirement validation preparation.

### 4.2 Requirement Modeling

Requirement Modeling represents software requirements using diagrams, symbols and structured descriptions.

It helps developers understand the system before implementation.

### Important Requirement Modeling Techniques

#### 1. Use Case Diagram

A Use Case Diagram represents the interaction between external users (actors) and the functions of a system.

**Main elements:**
- Actor: External user or system interacting with the software.
- Use Case: Function or service provided by the system.
- System Boundary: Defines the scope of the system.
- Association: Relationship between an actor and a use case.

**Example:** In an online shopping system:
- Actor: Customer.
- Use Cases: Login, Search Product, Add to Cart, Make Payment.

#### 2. Data Flow Diagram (DFD)

A Data Flow Diagram represents the flow of data through a system.

It shows:
- Where data comes from.
- How data is processed.
- Where data is stored.
- Where data goes.

Detailed DFD concepts are covered in Section 7.

#### 3. Entity Relationship Diagram (ERD)

An ER Diagram represents entities, their attributes and relationships in a database system.

**Example:**

```text
STUDENT -------- ENROLLS -------- COURSE
   |                                |
 Student_ID                      Course_ID
 Name                            Course_Name
 Age                             Credits
```

#### 4. State Transition Diagram

A State Transition Diagram represents different states of a system and the events that cause transitions between states.

**Example:** An order processing system:

```text
Pending
   |
   v
Confirmed
   |
   v
Shipped
   |
   v
Delivered
```

An order may also transition to Cancelled depending on the applicable conditions.

#### 5. Decision Table

A Decision Table represents complex business rules using conditions and corresponding actions.

It is useful when multiple conditions determine the system's output.

#### 6. Decision Tree

A Decision Tree represents decisions and their possible outcomes in a tree-like structure.

**Example:** A loan approval system may use income, credit score and existing debt to decide whether to approve a loan.

---

## 5. Functional and Non-Functional Requirements

### 5.1 Functional Requirements

Functional Requirements describe **what a software system must do**.

They specify the functions, services and operations of the software.

Examples:
- The system shall allow users to register.
- The system shall authenticate users using a password.
- The system shall generate monthly reports.
- The system shall allow customers to make payments.
- The system shall calculate employee salaries.

### 5.2 Non-Functional Requirements

Non-Functional Requirements describe **how well a software system should perform** or the constraints under which it operates.

They define quality attributes and system constraints.

Examples:
- The system should respond within 2 seconds.
- The system should be available 99.9% of the time.
- User passwords must be stored securely.
- The application should support multiple browsers.

### 5.3 Types of Non-Functional Requirements

| Type | Meaning | Example |
|---|---|---|
| Performance | Speed and response time | Response within 2 seconds |
| Reliability | Ability to operate without failure | 99.9% availability |
| Security | Protection against unauthorized access | Password encryption |
| Usability | Ease of use | Simple user interface |
| Maintainability | Ease of modification | Modular code |
| Portability | Ability to run on different platforms | Windows and Linux support |
| Scalability | Ability to handle increased workload | Support more users |
| Availability | System accessibility when needed | 24×7 availability |
| Compatibility | Ability to work with other systems | Integration with payment gateway |
| Legal/Regulatory | Compliance with applicable laws | Data protection compliance |

### Difference Between Functional and Non-Functional Requirements

| Functional Requirements | Non-Functional Requirements |
|---|---|
| Describe what the system does | Describe how well the system works |
| Define system functionality | Define quality attributes and constraints |
| Usually expressed as features or services | Usually expressed as measurable quality targets |
| Example: User login | Example: Login response within 2 seconds |
| Verified through functional testing | Verified through performance, security and other quality testing |

**Exam Trick:**
- "What should the system do?" → Functional Requirement.
- "How well should the system perform?" → Non-Functional Requirement.

---

## 6. Software Requirements Specification (SRS)

### 6.1 Definition

Software Requirements Specification (SRS) is a formal document that describes the functional and non-functional requirements of a software system.

It defines what the software is expected to do, without necessarily explaining how it will be implemented.

SRS acts as an agreement between the customer and the development team.

### 6.2 Objectives of SRS

1. Clearly document software requirements.
2. Establish agreement between customers and developers.
3. Define project scope.
4. Help in software design and development.
5. Provide a basis for software testing.
6. Support project estimation.
7. Reduce misunderstandings.

### 6.3 Characteristics of a Good SRS

A good SRS should have the following characteristics:

#### 1. Correct
Every requirement should represent an actual customer need.

#### 2. Complete
All necessary requirements should be included.

#### 3. Unambiguous
Every requirement should have only one clear interpretation.

#### 4. Consistent
Requirements should not contradict each other.

#### 5. Verifiable
Each requirement should be testable.

#### 6. Modifiable
The document should be easy to update without creating inconsistencies.

#### 7. Traceable
Every requirement should be traceable to its origin and related design, code and test cases.

#### 8. Ranked/Prioritized
Requirements should be classified according to importance or stability.

#### 9. Feasible
Requirements should be achievable within available technology, budget and time.

### 6.4 Components of SRS

A typical SRS document contains the following sections:

| Section | Description |
|---|---|
| Introduction | Purpose, scope and definitions |
| Overall Description | Product perspective, users and constraints |
| Functional Requirements | Functions and services of the system |
| External Interface Requirements | User, hardware, software and communication interfaces |
| Non-Functional Requirements | Performance, security, reliability and other quality requirements |
| Design Constraints | Restrictions on technology, standards or implementation |
| Appendices | Supporting information |
| Index | Helps locate information |

### Typical SRS Structure

```text
Software Requirements Specification
            |
            |---- 1. Introduction
            |        |---- Purpose
            |        |---- Scope
            |        |---- Definitions
            |
            |---- 2. Overall Description
            |        |---- Product Perspective
            |        |---- User Characteristics
            |        |---- Constraints
            |
            |---- 3. Specific Requirements
            |        |---- Functional Requirements
            |        |---- Interface Requirements
            |        |---- Performance Requirements
            |        |---- Quality Requirements
            |
            |---- 4. Appendices
            |
            |---- 5. Index
```

### 6.5 Importance of SRS

- Acts as a reference document.
- Helps developers understand requirements.
- Helps testers prepare test cases.
- Supports cost and effort estimation.
- Reduces ambiguity.
- Helps control requirement changes.

**Important Exam Facts:**
- SRS stands for Software Requirements Specification.
- SRS describes WHAT the system should do.
- SRS is prepared during the requirement specification phase.
- SRS is used as a foundation for design, development and testing.

---

## 7. Flow-Oriented Modeling

### 7.1 Definition

Flow-Oriented Modeling is a requirement modeling technique that represents how data moves through a software system.

The most commonly used flow-oriented modeling tool is the **Data Flow Diagram (DFD)**.

### 7.2 Data Flow Diagram (DFD)

A Data Flow Diagram is a graphical representation of the movement and transformation of data within a system.

It describes:
- Input data.
- Processing activities.
- Data storage.
- Output data.
- External entities interacting with the system.

### 7.3 Symbols of DFD

| Symbol | Name | Description |
|---|---|---|
| Circle / Rounded Rectangle | Process | Transforms input data into output |
| Arrow | Data Flow | Shows movement of data |
| Rectangle | External Entity | Source or destination of data |
| Open Rectangle / Parallel Lines | Data Store | Stores data |

**Note:** DFD notation can vary between Yourdon-DeMarco and Gane-Sarson. The meaning of the symbols remains broadly the same.

### 7.4 Example of DFD

Consider an online shopping system.

```text
+----------+       Order Details
| Customer | ------------------------+
+----------+                         |
                                     v
                              +-------------+
                              | Process     |
                              | Order       |
                              +-------------+
                                     |
                                     v
                              +-------------+
                              | Order       |
                              | Database    |
                              +-------------+
                                     |
                                     v
                              +-------------+
                              | Order       |
                              | Confirmation|
                              +-------------+
                                     |
                                     v
                               +----------+
                               | Customer |
                               +----------+
```

### 7.5 Levels of DFD

DFD is divided into different levels according to the amount of detail.

#### 1. Context Diagram

- Represents the entire system as a single process.
- Shows external entities and data flows.
- Provides the highest-level view of the system.
- Often called a Context-Level DFD.

#### 2. Level 0 DFD

- Breaks the system into major processes.
- Shows major data flows and data stores.
- Provides more details than a context diagram.

**Terminology Note:** Some textbooks call the context diagram Level 0 and the first decomposition Level 1. Follow the convention used in the question.

#### 3. Level 1 DFD

- Decomposes a major process into smaller subprocesses.
- Shows more detailed data movement.

#### 4. Level 2 DFD

- Further decomposes Level 1 processes.
- Provides more detailed system functionality.

### DFD Level Hierarchy

```text
       Context Diagram
              |
              v
          Level 0
              |
              v
          Level 1
              |
              v
          Level 2
              |
              v
       Further Decomposition
```

### 7.6 DFD Rules

1. Every process should have at least one input and one output.
2. Data should not flow directly from one external entity to another without a process.
3. Data should not flow directly from an external entity to a data store.
4. Data should not flow directly from one data store to another without a process.
5. Every process should have a meaningful name.
6. Data flows should be clearly labeled.
7. Child DFDs should maintain consistency with their parent DFDs.

### 7.7 DFD Balancing

DFD Balancing means maintaining consistency of input and output data flows between a parent process and its decomposed child diagram.

**Example:** If a parent process receives Customer Details and produces Order Confirmation, its child DFD should preserve these external input and output flows.

**Important:** DFD shows the flow of data, not the flow of control or the sequence of program execution.

---

## 8. Software Quality Concepts

### 8.1 Definition of Software Quality

Software Quality refers to the degree to which software satisfies specified requirements, meets user expectations and follows established standards.

A quality software product should be:
- Reliable.
- Efficient.
- Secure.
- Maintainable.
- Usable.
- Correct.

### 8.2 Importance of Software Quality

1. Improves customer satisfaction.
2. Reduces software failures.
3. Increases reliability.
4. Reduces maintenance costs.
5. Improves security.
6. Increases software life.
7. Improves organizational reputation.

### 8.3 Software Product Quality and Process Quality

| Product Quality | Process Quality |
|---|---|
| Focuses on the quality of the final software | Focuses on the quality of development processes |
| Evaluates the software product | Evaluates how software is developed |
| Examples: Reliability, usability, performance | Examples: Process compliance, defect prevention |
| Measured through product metrics | Measured through process metrics |

### 8.4 Software Quality Factors

Important quality factors include:

- Correctness: Software performs according to specifications.
- Reliability: Software operates without failure for a specified period.
- Efficiency: Software uses resources effectively.
- Integrity: Software protects data against unauthorized access.
- Usability: Software is easy to learn and operate.
- Maintainability: Software is easy to modify.
- Flexibility: Software can be adapted to changing requirements.
- Testability: Software can be tested easily.
- Portability: Software can be transferred to another environment.
- Reusability: Software components can be reused.
- Interoperability: Software can interact with other systems.

### 8.5 McCall's Software Quality Model

McCall's model classifies software quality factors into three major categories.

#### A. Product Operation

Factors that describe how well software operates.

1. Correctness
2. Reliability
3. Efficiency
4. Integrity
5. Usability

#### B. Product Revision

Factors related to changing and improving software.

1. Maintainability
2. Flexibility
3. Testability

#### C. Product Transition

Factors related to adapting software to new environments or systems.

1. Portability
2. Reusability
3. Interoperability

### McCall's Quality Factors Table

| Category | Quality Factors |
|---|---|
| Product Operation | Correctness, Reliability, Efficiency, Integrity, Usability |
| Product Revision | Maintainability, Flexibility, Testability |
| Product Transition | Portability, Reusability, Interoperability |

**Exam Point:** McCall's model contains 11 quality factors divided into 3 categories.

---

## 9. Software Quality Assurance (SQA)

### 9.1 Definition

Software Quality Assurance (SQA) is a set of planned and systematic activities used to ensure that software development processes and products follow specified quality standards and procedures.

SQA focuses on preventing defects by improving the development process.

### 9.2 Objectives of SQA

1. Ensure compliance with quality standards.
2. Prevent software defects.
3. Improve development processes.
4. Ensure customer satisfaction.
5. Improve software reliability.
6. Reduce development and maintenance costs.
7. Ensure proper documentation.

### 9.3 SQA Activities

1. Preparing an SQA plan.
2. Defining quality standards and procedures.
3. Conducting software reviews and audits.
4. Monitoring software development processes.
5. Ensuring compliance with standards.
6. Identifying process-related problems.
7. Collecting and analyzing quality metrics.
8. Supporting continuous process improvement.

### 9.4 Software Quality Assurance Plan

An SQA Plan describes the quality activities, responsibilities, standards and procedures that will be followed during software development.

It generally includes:
- Quality objectives.
- Applicable standards.
- Roles and responsibilities.
- Review and audit procedures.
- Testing activities.
- Documentation requirements.
- Defect reporting procedures.
- Quality metrics.

### 9.5 SQA Standards

Some important standards and frameworks associated with software quality include:

- ISO 9001: Quality Management System requirements.
- ISO/IEC 25010: Software and system product quality model.
- IEEE standards: Guidance for software engineering documentation and processes.
- CMMI: Framework for process improvement and maturity assessment.

**Important:** SQA is a broader quality-oriented activity that focuses on processes as well as products.

---

## 10. Software Quality Control (SQC)

### 10.1 Definition

Software Quality Control (SQC) is the process of examining software products and identifying defects to ensure that the products meet specified quality requirements.

SQC focuses on detecting defects in the software product.

### 10.2 Activities of SQC

1. Software testing.
2. Code inspection.
3. Product reviews.
4. Defect identification.
5. Verification of requirements.
6. Checking software against quality standards.
7. Reporting and tracking defects.

### 10.3 Difference Between SQA and SQC

| Software Quality Assurance (SQA) | Software Quality Control (SQC) |
|---|---|
| Process-oriented | Product-oriented |
| Focuses on defect prevention | Focuses on defect detection |
| Ensures processes follow standards | Checks whether products meet requirements |
| Includes audits and process reviews | Includes testing and product inspections |
| Proactive approach | Primarily detection-oriented |
| Concerned with the development process and quality system | Concerned with the quality of deliverables |

**Easy Trick:**
- QA = Quality Assurance = Prevent defects.
- QC = Quality Control = Detect defects.

---

## 11. Software Reviews and Technical Reviews

### 11.1 Software Review

A Software Review is a systematic examination of software-related work products to identify defects, errors and areas for improvement.

Work products may include:
- Requirement documents.
- Design documents.
- Source code.
- Test plans.
- User manuals.

### 11.2 Objectives of Software Reviews

1. Identify defects early.
2. Improve software quality.
3. Ensure compliance with standards.
4. Reduce testing and maintenance costs.
5. Improve communication among team members.
6. Verify correctness and completeness.

### 11.3 Types of Software Reviews

#### 1. Informal Review

An informal examination of a software work product without a strict formal procedure.

Example: A developer asking a colleague to check a piece of code.

#### 2. Walkthrough

A walkthrough is a review in which the author explains the work product step by step to other participants.

Characteristics:
- Usually led by the author.
- Participants ask questions and provide feedback.
- Helps identify errors and improve understanding.
- May be informal or moderately structured.

#### 3. Technical Review

A Technical Review is a systematic evaluation of a software work product by technically qualified participants.

Objectives:
- Identify technical defects.
- Evaluate compliance with specifications.
- Check technical correctness.
- Suggest improvements.

#### 4. Inspection

Inspection is a formal and structured review process used to identify defects in software work products.

Characteristics:
- Follows defined procedures.
- Uses checklists and review criteria.
- Roles are assigned.
- Defects are recorded systematically.
- Usually led by a trained moderator.

#### 5. Management Review

A Management Review evaluates project progress, plans, resources, risks and management-related issues.

### 11.4 Roles in a Formal Review

| Role | Responsibility |
|---|---|
| Moderator | Leads and controls the review |
| Author | Creates and explains the work product |
| Reviewer | Examines the work product and identifies defects |
| Recorder/Scribe | Records defects and review findings |
| Review Leader | Ensures review objectives are achieved; may be the moderator |

### 11.5 Review Process

Typical review activities include:

1. Planning: Select the work product and participants.
2. Preparation: Reviewers examine the document individually.
3. Review Meeting: Participants discuss identified defects.
4. Rework: Author corrects identified defects.
5. Follow-up: Moderator checks whether corrections are completed.

### 11.6 Walkthrough vs Inspection vs Technical Review

| Walkthrough | Inspection | Technical Review |
|---|---|---|
| Usually led by the author | Led by a moderator | Led by a review leader or moderator |
| Less formal | Highly formal | Structured and technical |
| Author explains the work product | Reviewers systematically search for defects | Technical experts evaluate correctness |
| Focuses on understanding and feedback | Focuses on systematic defect detection | Focuses on technical quality |
| Preparation may be informal | Preparation is generally required | Preparation is generally required |

**Exam Point:** Inspection is generally considered more formal and structured than a walkthrough.

---

## 12. Software Quality Metrics

### 12.1 Definition

Software Quality Metrics are quantitative measures used to evaluate the quality of software products and development processes.

They help identify defects, measure reliability and monitor quality improvement.

### 12.2 Types of Software Metrics

#### 1. Product Metrics

Product metrics measure characteristics of the software product.

Examples:
- Code size.
- Defect density.
- Complexity.
- Reliability.
- Maintainability.
- Test coverage.

#### 2. Process Metrics

Process metrics measure the effectiveness and efficiency of software development processes.

Examples:
- Defect removal efficiency.
- Review effectiveness.
- Time taken to resolve defects.
- Defects introduced during development.
- Process cycle time.

#### 3. Project Metrics

Project metrics measure project-related factors.

Examples:
- Project cost.
- Development effort.
- Schedule variance.
- Productivity.
- Resource utilization.

### 12.3 Important Software Quality Metrics and Formulas

#### 1. Defect Density

Defect Density measures the number of defects present in a software product relative to its size.

\[
\text{Defect Density} =
\frac{\text{Total Defects}}{\text{Software Size}}
\]

Software size may be measured in KLOC or function points.

**Example:**

If a software system contains 50 defects and has 10 KLOC:

\[
\text{Defect Density}=\frac{50}{10}=5
\]

Therefore, defect density = 5 defects/KLOC.

#### 2. Defect Removal Efficiency (DRE)

DRE measures the effectiveness of defect removal activities before software delivery.

\[
DRE=\frac{E}{E+D}\times100
\]

Where:
- E = Errors found before delivery.
- D = Errors found after delivery.

**Example:**

If 90 defects are identified before delivery and 10 defects are identified after delivery:

\[
DRE=\frac{90}{90+10}\times100
\]

\[
DRE=90\%
\]

Higher DRE generally indicates more effective defect removal before delivery.

#### 3. Mean Time Between Failures (MTBF)

MTBF measures the average operating time between consecutive failures of a repairable system.

\[
MTBF=\frac{\text{Total Operating Time}}{\text{Number of Failures}}
\]

Higher MTBF generally indicates better reliability.

#### 4. Mean Time To Repair (MTTR)

MTTR measures the average time required to repair a system after a failure.

\[
MTTR=\frac{\text{Total Repair Time}}{\text{Number of Repairs}}
\]

Lower MTTR generally indicates better maintainability or recovery performance.

#### 5. Availability

Availability measures the proportion of time a system remains operational and available.

\[
Availability=\frac{MTBF}{MTBF+MTTR}\times100
\]

**Example:**

If MTBF = 90 hours and MTTR = 10 hours:

\[
Availability=\frac{90}{90+10}\times100
\]

\[
Availability=90\%
\]

#### 6. Test Coverage

Test Coverage measures how much of the software has been exercised by testing.

\[
Test\ Coverage=\frac{\text{Items Tested}}{\text{Total Testable Items}}\times100
\]

The items may represent statements, branches, requirements or functions, depending on the coverage measure.

#### 7. Customer-Reported Defect Rate

Measures defects reported by customers after software delivery.

A common form is:

\[
Customer\ Defect\ Rate=
\frac{\text{Customer-Reported Defects}}{\text{Software Size}}
\]

The software size and measurement period should be specified for meaningful comparison.

### 12.4 Importance of Software Quality Metrics

- Measures software quality objectively.
- Helps identify weak areas.
- Supports quality improvement.
- Helps compare software versions.
- Improves project monitoring.
- Supports better decision-making.

---

## 13. Important Differences for BPSC TRE 4.0

### Requirement Elicitation vs Requirement Analysis

| Requirement Elicitation | Requirement Analysis |
|---|---|
| Collects requirements | Examines collected requirements |
| Focuses on understanding user needs | Focuses on feasibility, conflicts and consistency |
| Uses interviews, questionnaires and observation | Uses modeling, classification and prioritization |

### SRS vs Design Document

| SRS | Design Document |
|---|---|
| Describes what the software should do | Describes how the software will be designed |
| Focuses on requirements | Focuses on architecture and implementation structure |
| Prepared during requirement specification | Prepared during software design |

### Verification vs Validation

| Verification | Validation |
|---|---|
| Checks whether the product is being built correctly | Checks whether the right product is being built |
| Focuses on conformance to specifications | Focuses on user needs and intended use |
| Often involves reviews, inspections and static analysis | Often involves execution and testing |
| "Are we building the product right?" | "Are we building the right product?" |

### Error vs Fault vs Failure

| Term | Meaning |
|---|---|
| Error | Human mistake made during development |
| Fault | Defect in software code, design or requirements |
| Failure | Observable incorrect behavior during execution |

**Example:**
- A programmer misunderstands a requirement: Error.
- Incorrect code is written: Fault.
- The application crashes when executed: Failure.

---

## 14. Important Exam Facts – Quick Revision

| Topic | Important Fact |
|---|---|
| Requirement Engineering | Includes elicitation, analysis, specification, validation and management |
| Requirement Elicitation | Collecting requirements from stakeholders |
| Interview | Direct interaction with stakeholders |
| JAD | Joint Application Development |
| Functional Requirement | Describes what the system does |
| Non-Functional Requirement | Describes quality attributes and constraints |
| SRS | Software Requirements Specification |
| Good SRS | Correct, complete, unambiguous, consistent and verifiable |
| SRS Purpose | Defines software requirements |
| DFD | Represents data flow through a system |
| Context Diagram | Highest-level representation of the system |
| DFD Balancing | Maintains consistency between parent and child DFDs |
| Software Quality | Degree to which software satisfies requirements and expectations |
| McCall's Model | 11 quality factors in 3 categories |
| Product Operation | Correctness, Reliability, Efficiency, Integrity, Usability |
| Product Revision | Maintainability, Flexibility, Testability |
| Product Transition | Portability, Reusability, Interoperability |
| SQA | Process-oriented and focuses on defect prevention |
| SQC | Product-oriented and focuses on defect detection |
| Walkthrough | Usually led by the author |
| Inspection | Formal and structured review |
| Moderator | Leads a formal review |
| Defect Density | Defects divided by software size |
| DRE | E/(E+D) × 100 |
| MTBF | Average operating time between failures |
| MTTR | Average repair time |
| Availability | MTBF/(MTBF+MTTR) × 100 |

---

## 15. Important Formulas – Quick Revision

| Metric | Formula |
|---|---|
| Defect Density | Total Defects / Software Size |
| Defect Removal Efficiency | E / (E + D) × 100 |
| MTBF | Total Operating Time / Number of Failures |
| MTTR | Total Repair Time / Number of Repairs |
| Availability | MTBF / (MTBF + MTTR) × 100 |
| Test Coverage | Items Tested / Total Testable Items × 100 |

---

## 16. Chapter Summary

In this chapter, we covered:

1. Software Requirement Analysis.
2. Requirement Engineering Process.
3. Requirement Elicitation Techniques.
4. Requirement Analysis and Modeling.
5. Functional and Non-Functional Requirements.
6. Software Requirements Specification (SRS).
7. Characteristics and Components of SRS.
8. Flow-Oriented Modeling and DFD.
9. Software Quality Concepts.
10. McCall's Software Quality Model.
11. Software Quality Assurance (SQA).
12. Software Quality Control (SQC).
13. Software Reviews and Technical Reviews.
14. Software Quality Metrics and Formulas.
---

**The Dheeraj Academy | BPSC TRE 4.0 | Computer Science**
