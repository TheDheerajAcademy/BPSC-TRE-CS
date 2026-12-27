**The Dheeraj Academy | Software Engineering | BPSC TRE 4.0**

# Chapter 5: Software Maintenance and Configuration Management

## 1. Software Maintenance

### 1.1 Introduction

Software Maintenance is the process of modifying, updating, correcting, and improving software after its delivery to the customer.

It is performed to:
- Correct errors and bugs.
- Adapt software to a changed environment.
- Improve performance and functionality.
- Improve reliability and maintainability.
- Prevent future problems.

**Definition:** Software Maintenance refers to the modification of a software product after delivery to correct faults, improve performance, adapt it to a changed environment, or enhance other software attributes.

**Example:** Updating a banking application to support a new payment method or fixing an error in its transaction module.

### 1.2 Need for Software Maintenance

Software maintenance is required because software operates in a continuously changing environment.

Major reasons:

1. **Correction of Errors:** To fix bugs discovered after software delivery.
2. **Changing Requirements:** Customer requirements may change over time.
3. **Environmental Changes:** Changes in operating systems, hardware, databases, APIs, and regulations may require modifications.
4. **Performance Improvement:** To improve speed, efficiency, and resource utilization.
5. **Security Enhancement:** To fix security vulnerabilities and improve protection.
6. **Technology Upgradation:** To support new technologies and platforms.
7. **Improved Maintainability:** To make software easier to understand and modify in the future.
8. **Compatibility:** To maintain compatibility with other software and hardware.

### 1.3 Types of Software Maintenance

There are four major types of software maintenance:

1. Corrective Maintenance
2. Adaptive Maintenance
3. Perfective Maintenance
4. Preventive Maintenance

#### A. Corrective Maintenance

Corrective Maintenance involves modifying software to correct errors or faults discovered after delivery.

**Example:**
- Fixing a login error.
- Correcting incorrect calculations.
- Fixing a program crash.
- Resolving a payment processing bug.

**Key Point:** It focuses on fixing existing defects.

#### B. Adaptive Maintenance

Adaptive Maintenance involves modifying software to make it compatible with changes in its operating environment.

**Example:**
- Updating software to work with a new operating system.
- Modifying an application to support a new database version.
- Updating software because of changes in government regulations.
- Changing an application to work with a new API.

**Key Point:** It focuses on adapting software to environmental changes.

#### C. Perfective Maintenance

Perfective Maintenance involves modifying software to improve its performance, functionality, usability, or efficiency according to changing user requirements.

**Example:**
- Adding a new feature to an application.
- Improving the user interface.
- Increasing application speed.
- Adding a new report-generation facility.

**Key Point:** It focuses on improving existing software and adding enhancements.

#### D. Preventive Maintenance

Preventive Maintenance involves modifying software to reduce the possibility of future problems and improve its maintainability and reliability.

**Example:**
- Refactoring poorly written code.
- Removing unnecessary code.
- Updating outdated documentation.
- Improving code structure to make future modifications easier.

**Key Point:** It focuses on preventing future problems.

### 1.4 Comparison of Maintenance Types

| Type | Main Purpose | Example |
|---|---|---|
| Corrective | Fix existing errors | Fixing a login bug |
| Adaptive | Adjust to environmental changes | Supporting a new OS |
| Perfective | Improve functionality or performance | Adding a new feature |
| Preventive | Prevent future problems | Refactoring code |

**Important Exam Facts:**

- Corrective = Error correction.
- Adaptive = Environment change.
- Perfective = Enhancement.
- Preventive = Future risk reduction.
- These four categories are commonly associated with software maintenance classification.
- Perfective maintenance often accounts for a large share of maintenance work, but actual proportions vary across software systems.

## 2. Software Maintenance Process

### 2.1 Introduction

The Software Maintenance Process is a systematic procedure used to identify, evaluate, implement, test, and release modifications to existing software.

It ensures that changes are made without unnecessarily affecting existing functionality.

### 2.2 Steps in Software Maintenance Process

**Step 1: Problem Identification**

- Identify errors, defects, or required modifications.
- Receive feedback from users or customers.
- Identify enhancement requests.

**Step 2: Analysis**

- Understand the reported problem.
- Identify the affected software components.
- Determine the reason for the required change.

**Step 3: Impact Analysis**

- Identify the effect of the proposed change on the existing system.
- Estimate cost, time, resources, and risks.
- Check dependencies with other modules.

**Step 4: Change Approval**

- Submit a formal change request.
- Review and approve or reject the proposed modification.
- A Change Control Board (CCB) may participate in approval.

**Step 5: Design**

- Prepare the design for the proposed modification.
- Identify the modules and components that need changes.

**Step 6: Implementation**

- Modify the existing source code.
- Add new functionality or correct defects.

**Step 7: Testing**

- Perform unit testing and integration testing.
- Perform regression testing to ensure existing functionality still works.
- Verify that the modification meets the requirement.

**Step 8: Release and Deployment**

- Prepare the updated software version.
- Deploy the modified software.

**Step 9: Documentation**

- Update technical documents, user manuals, and change records.
- Maintain the history of modifications.

### 2.3 Maintenance Process Flow

```text
      Problem Identification
                |
                v
             Analysis
                |
                v
          Impact Analysis
                |
                v
        Change Approval
                |
                v
              Design
                |
                v
          Implementation
                |
                v
              Testing
                |
                v
        Release/Deployment
                |
                v
          Documentation
```

**Important:** Regression testing is especially important during maintenance because a new modification may affect previously working features.

## 3. Software Re-engineering

### 3.1 Introduction

Software Re-engineering is the process of examining and modifying an existing software system to improve its structure, quality, maintainability, or performance.

It is generally performed when an existing system is difficult to maintain or uses outdated technology.

**Definition:** Software Re-engineering is the process of analyzing and transforming an existing software system into a new and improved form without necessarily changing its basic functionality.

### 3.2 Objectives of Software Re-engineering

1. Improve software maintainability.
2. Reduce software complexity.
3. Improve software quality.
4. Reduce future maintenance costs.
5. Improve documentation.
6. Modernize outdated software.
7. Improve code structure and reliability.
8. Extend the useful life of existing software.

### 3.3 Software Re-engineering Activities

Major activities include:

#### 1. Inventory Analysis

- Identify the existing software applications.
- Evaluate their importance and maintenance requirements.
- Select applications suitable for re-engineering.

#### 2. Document Restructuring

- Improve or reorganize existing documentation.
- Update incomplete or outdated documents.

#### 3. Reverse Engineering

- Analyze existing software to understand its internal structure.
- Recover design information and specifications from source code.

#### 4. Code Restructuring

- Modify poorly structured source code.
- Improve readability and maintainability.
- Remove unnecessary or redundant code.

#### 5. Data Restructuring

- Improve database structure.
- Modify data formats and relationships.
- Improve data organization.

#### 6. Forward Engineering

- Develop an improved system using recovered requirements and design information.
- Rebuild or modernize the software.

### 3.4 Re-engineering Process Flow

```text
       Existing Software
               |
               v
       Inventory Analysis
               |
               v
      Document Restructuring
               |
               v
        Reverse Engineering
               |
               v
         Code Restructuring
               |
               v
         Data Restructuring
               |
               v
        Forward Engineering
               |
               v
       Improved Software
```

**Exam Point:** Re-engineering may involve both reverse engineering and forward engineering.

## 4. Reverse Engineering

### 4.1 Introduction

Reverse Engineering is the process of analyzing an existing software system to identify its components, relationships, architecture, and design.

It moves from lower-level implementation details toward higher-level design or specification.

**Definition:** Reverse Engineering is the process of extracting design information, architecture, and specifications from an existing software system.

### 4.2 Objectives of Reverse Engineering

- Understand an existing software system.
- Recover missing or outdated documentation.
- Identify software components and their relationships.
- Understand the architecture of legacy software.
- Support software maintenance and re-engineering.
- Recover higher-level design information from source code.

### 4.3 Example

Suppose an organization has an old banking application with source code but no proper design documentation.

Using reverse engineering, developers can:

1. Analyze the source code.
2. Identify different modules.
3. Understand relationships between modules.
4. Recover database structures.
5. Prepare design documents.

### 4.4 Forward Engineering

Forward Engineering is the process of developing software from requirements and design specifications toward implementation.

It moves from higher-level abstractions toward the actual software system.

**Example:** Converting a software design into source code and an executable application.

### 4.5 Reverse Engineering vs Forward Engineering

| Reverse Engineering | Forward Engineering |
|---|---|
| Moves from implementation to design | Moves from design to implementation |
| Analyzes existing software | Develops or builds software |
| Recovers design information | Converts design into working software |
| Used to understand legacy systems | Used in software development |
| Bottom-up direction | Top-down direction |

### 4.6 Re-engineering vs Reverse Engineering

| Software Re-engineering | Reverse Engineering |
|---|---|
| Broad process of improving existing software | Process of analyzing existing software |
| May include reverse and forward engineering | Focuses on recovering design information |
| Can involve code and data restructuring | Does not necessarily modify the software |
| Aims to improve the existing system | Aims to understand the existing system |

**Important Exam Facts:**

- Reverse engineering moves from code toward design.
- Forward engineering moves from design toward code.
- Re-engineering aims to improve an existing software system.
- Reverse engineering does not necessarily change the original software.
- Re-engineering can include reverse engineering, restructuring, and forward engineering.

## 5. Software Configuration Management (SCM)

### 5.1 Introduction

Software Configuration Management (SCM) is the process of identifying, organizing, controlling, tracking, and managing changes to software components throughout the software life cycle.

It ensures that the correct versions of software components are maintained and that changes are properly controlled.

**Definition:** Software Configuration Management is a systematic process of managing and controlling changes in software configuration items throughout the software development and maintenance life cycle.

### 5.2 Objectives of SCM

1. Control changes in software.
2. Maintain different software versions.
3. Prevent unauthorized modifications.
4. Maintain software consistency and integrity.
5. Track the history of changes.
6. Support team collaboration.
7. Maintain software baselines.
8. Ensure that the correct software version is released.

### 5.3 Need for SCM

SCM is required because:

- Multiple developers may work on the same project.
- Different versions of software may exist.
- Requirements may change frequently.
- Unauthorized changes can introduce errors.
- Software components must remain consistent.
- Previous versions may need to be restored.
- Changes must be traceable and auditable.

### 5.4 Major Activities of SCM

The major SCM activities are:

1. Configuration Identification
2. Version Control
3. Change Control
4. Configuration Status Accounting
5. Configuration Auditing

These activities help manage software configuration items throughout their life cycle.

## 6. Software Configuration Items (SCIs)

### 6.1 Introduction

A Software Configuration Item (SCI) is any software-related component or document that is placed under configuration management.

It can be individually identified, controlled, tracked, and modified.

### 6.2 Examples of Software Configuration Items

| Configuration Item | Example |
|---|---|
| Requirement Documents | SRS document |
| Design Documents | Architecture diagrams |
| Source Code | C, C++, Java files |
| Test Documents | Test cases and test reports |
| Database Files | SQL scripts and database schemas |
| Build Files | Makefiles and build scripts |
| Configuration Files | YAML, XML, JSON files |
| User Documents | User manuals |
| Libraries | External software libraries |
| Project Documents | Project plans and schedules |

**Important:** Source code is not the only configuration item. Requirements, design documents, test cases, and other project artifacts can also be SCIs.

## 7. Configuration Identification

### 7.1 Definition

Configuration Identification is the process of identifying and defining software configuration items and establishing their names, versions, relationships, and structures.

It determines exactly which components will be managed under SCM.

### 7.2 Activities

1. Identify configuration items.
2. Assign unique names or identifiers.
3. Define the structure of configuration items.
4. Establish relationships among items.
5. Identify versions and revisions.
6. Define baselines.

### 7.3 Example

In a banking application, the following items may be identified:

- Login module
- Payment module
- Database schema
- SRS document
- Test cases
- Deployment configuration

Each item is assigned a unique identifier and managed through configuration management.

**Exam Point:** Configuration Identification answers the question: "What items are to be controlled?"

## 8. Version Control

### 8.1 Introduction

Version Control is the process of tracking and managing changes made to files and software components over time.

It allows developers to maintain multiple versions of software and return to previous versions when required.

### 8.2 Objectives of Version Control

- Maintain different versions of software.
- Track changes made by developers.
- Identify who made a change and when.
- Restore previous versions.
- Support team collaboration.
- Manage parallel development.

### 8.3 Important Version Control Terms

| Term | Meaning |
|---|---|
| Repository | Storage location for project files and their history |
| Version | A particular state of a file or software |
| Commit | A recorded set of changes |
| Branch | A separate line of development |
| Merge | Combining changes from different branches |
| Checkout | Obtaining or switching to a particular version |
| Check-in | Submitting changes to a controlled repository |
| Conflict | A situation where changes cannot be combined automatically |
| Clone | Creating a local copy of a repository |

### 8.4 Types of Version Control Systems

#### A. Centralized Version Control System (CVCS)

In a Centralized Version Control System, a central server stores the repository and developers access it to obtain or submit changes.

**Example:** Apache Subversion (SVN).

Characteristics:
- A central repository is maintained.
- Developers connect to the central server.
- The server manages the main version history.
- Network access is generally required for repository operations.

#### B. Distributed Version Control System (DVCS)

In a Distributed Version Control System, each developer maintains a local copy of the repository, including its history.

**Example:** Git.

Characteristics:
- Every developer has a local repository.
- Many operations can be performed offline.
- Changes can be shared between repositories.
- Supports branching and merging.

### 8.5 CVCS vs DVCS

| CVCS | DVCS |
|---|---|
| Central repository | Each developer has a local repository |
| Depends more on central server availability | Many operations work offline |
| Example: SVN | Example: Git |
| Repository history is primarily maintained centrally | Repository history is distributed |
| Central server is a major dependency | No single central server is essential for local operations |

### 8.6 Git as a Version Control System

Git is a distributed version control system used to track changes in source code.

Common Git commands:

| Command | Purpose |
|---|---|
| `git init` | Initialize a repository |
| `git clone` | Copy an existing repository |
| `git add` | Stage changes |
| `git commit` | Record changes |
| `git status` | Check working-tree status |
| `git log` | Display commit history |
| `git branch` | List or manage branches |
| `git checkout` | Switch branches or restore files |
| `git switch` | Switch branches |
| `git merge` | Combine branches |
| `git pull` | Fetch and integrate remote changes |
| `git push` | Upload local commits to a remote repository |

**Exam Facts:**
- Git is a DVCS.
- SVN is a commonly cited CVCS.
- A repository stores project files and version history.
- Branching supports parallel development.
- Merging combines changes from different branches.

## 9. Change Control

### 9.1 Introduction

Change Control is a formal process used to evaluate, approve, reject, implement, and verify changes to software configuration items.

It ensures that modifications are properly authorized and documented.

**Definition:** Change Control is the systematic procedure of managing proposed changes to software configuration items.

### 9.2 Objectives of Change Control

1. Prevent unauthorized changes.
2. Evaluate the impact of proposed changes.
3. Maintain software consistency.
4. Control project cost and schedule.
5. Reduce the risk of introducing defects.
6. Maintain a record of approved and rejected changes.

### 9.3 Steps in Change Control

**Step 1: Change Request**

A user or developer submits a formal request for modification.

**Step 2: Change Evaluation**

The proposed change is examined to understand its purpose and necessity.

**Step 3: Impact Analysis**

The effect on cost, time, resources, quality, and other software components is evaluated.

**Step 4: Approval or Rejection**

The authorized person or Change Control Board decides whether to approve or reject the request.

**Step 5: Implementation**

Approved changes are designed and implemented.

**Step 6: Testing and Verification**

The modified software is tested to ensure that the change works correctly.

**Step 7: Documentation and Release**

The configuration records are updated and the approved version is released.

### 9.4 Change Control Process Flow

```text
         Change Request
                |
                v
         Change Evaluation
                |
                v
          Impact Analysis
                |
                v
       Approval / Rejection
                |
          +-----+-----+
          |           |
       Reject       Approve
          |           |
          v           v
         End     Implementation
                      |
                      v
                    Testing
                      |
                      v
                 Documentation
                      |
                      v
                    Release
```

## 10. Change Control Board (CCB)

### 10.1 Definition

A Change Control Board (CCB) is a group of authorized people responsible for reviewing, evaluating, approving, rejecting, and prioritizing proposed changes to software configuration items.

### 10.2 Responsibilities of CCB

- Review change requests.
- Evaluate the impact of proposed changes.
- Approve or reject changes.
- Set priorities for changes.
- Ensure that approved changes are properly implemented.
- Maintain control over software modifications.

### 10.3 Members of CCB

Depending on the organization, members may include:

- Project Manager
- Software Development Manager
- Software Engineers
- Quality Assurance Representatives
- Configuration Manager
- Customer or Client Representatives

**Important Exam Point:** CCB is responsible for authorizing and controlling changes. It does not necessarily perform the actual coding.

## 11. Configuration Status Accounting

### 11.1 Definition

Configuration Status Accounting is the process of recording, tracking, and reporting the status and history of software configuration items and change requests.

It provides information about the current state of configuration items.

### 11.2 Objectives

- Maintain records of configuration items.
- Track changes made to software.
- Record approved and rejected change requests.
- Identify the current version of each item.
- Maintain configuration history.
- Provide reports about configuration status.

### 11.3 Information Recorded

Configuration Status Accounting may record:

1. Configuration item identification.
2. Current version and revision.
3. Change request details.
4. Approval or rejection status.
5. Implementation status.
6. Release information.
7. Modification history.

### 11.4 Example

Suppose a software application has three versions:

| Version | Modification | Status |
|---|---|---|
| 1.0 | Initial release | Released |
| 1.1 | Login bug fixed | Released |
| 1.2 | Payment feature added | Under testing |

Configuration Status Accounting maintains records of these versions and their modification status.

**Exam Point:** Configuration Status Accounting answers the question: "What is the current status of configuration items and changes?"

## 12. Configuration Auditing

### 12.1 Definition

Configuration Auditing is the process of examining software configuration items and verifying that they meet specified requirements and that configuration records are accurate.

It ensures that the software product is complete, consistent, and properly documented.

### 12.2 Objectives

- Verify that approved changes are implemented.
- Ensure that software meets its requirements.
- Check consistency between software and documentation.
- Verify that configuration items are correctly identified.
- Detect unauthorized changes.
- Ensure that the correct version is released.

### 12.3 Types of Configuration Auditing

There are two important types:

#### A. Functional Configuration Audit (FCA)

Functional Configuration Audit verifies whether the software product satisfies the functional and performance requirements specified in its approved documentation.

It checks whether the product performs the required functions.

**Example:**
- Does the banking application perform the required transactions?
- Does the software satisfy the specified functional requirements?

#### B. Physical Configuration Audit (PCA)

Physical Configuration Audit verifies whether the actual software product and its associated documents match the approved configuration documentation.

It checks whether all required configuration items are present and correctly identified.

**Example:**
- Does the released software contain the correct source code version?
- Are the correct user manuals and installation files included?
- Does the delivered product match its approved configuration records?

### 12.4 FCA vs PCA

| Functional Configuration Audit (FCA) | Physical Configuration Audit (PCA) |
|---|---|
| Checks functional requirements | Checks physical configuration and documentation |
| Verifies what the product does | Verifies what the product consists of |
| Focuses on functional correctness | Focuses on completeness and consistency |
| Checks performance against requirements | Checks product against approved configuration documents |

**Important Exam Facts:**
- FCA = Functional correctness.
- PCA = Physical completeness and consistency.
- Configuration auditing helps verify the integrity of a software release.

## 13. Baselines

### 13.1 Introduction

A Baseline is a formally reviewed and approved version of a software configuration item or a set of configuration items that serves as a reference point for future development.

Once established, a baseline can only be changed through a formal change control process.

**Definition:** A software baseline is an approved and controlled version of a configuration item that can be modified only through an authorized change procedure.

### 13.2 Characteristics of a Baseline

1. It is formally reviewed.
2. It is officially approved.
3. It provides a reference point.
4. It is maintained under configuration control.
5. Changes require authorization.
6. It helps maintain project consistency.

### 13.3 Types of Software Baselines

Commonly discussed baselines include:

#### 1. Functional Baseline

- Establishes approved functional requirements.
- Defines what the software system is expected to do.

#### 2. Allocated Baseline

- Defines approved system and subsystem requirements.
- Allocates requirements to different components.

#### 3. Development or Design Baseline

- Contains approved design information.
- Provides a reference for implementation.

#### 4. Product Baseline

- Represents the approved product configuration.
- Defines the configuration of the completed product or release.

**Note:** Baseline classifications can vary across standards and organizations. The main exam concept is that a baseline is an approved configuration reference controlled through formal change management.

### 13.4 Baseline vs Version

| Baseline | Version |
|---|---|
| Formally reviewed and approved reference point | A particular state of a software item |
| Changes require formal authorization | New versions may be created during development |
| Used for configuration control | Used to track development changes |
| Provides an official reference | May or may not be formally approved |

**Example:** Version 1.0 may become the approved product baseline. Any modification to that baseline must follow the formal change control process.

## 14. Software Change Management

### 14.1 Introduction

Software Change Management is the systematic process of managing modifications to software requirements, design, code, documentation, and other configuration items throughout the software life cycle.

It ensures that changes are properly requested, evaluated, approved, implemented, tested, and recorded.

### 14.2 Objectives

- Manage changing customer requirements.
- Control modifications to software.
- Minimize the risk of introducing errors.
- Maintain software quality.
- Track the history of changes.
- Ensure consistency among software components.
- Maintain project cost and schedule.

### 14.3 Change Request

A Change Request (CR) is a formal proposal requesting a modification to an existing software system or configuration item.

A change request generally contains:

- Change request ID.
- Description of the proposed change.
- Reason for the change.
- Priority.
- Impact analysis.
- Estimated cost and time.
- Approval status.
- Implementation status.

### 14.4 Impact Analysis

Impact Analysis is the process of identifying the possible effects of a proposed software change on the existing system.

It considers:

1. Affected modules.
2. Related configuration items.
3. Cost and time.
4. Project schedule.
5. Software quality.
6. Security and performance.
7. Testing requirements.
8. Possible risks.

**Example:** If a developer changes the login authentication module, the impact analysis may identify effects on user registration, password recovery, security testing, and other connected modules.

### 14.5 Software Change Management vs Change Control

| Software Change Management | Change Control |
|---|---|
| Broad process of managing software changes | Specific activity of evaluating and authorizing changes |
| Covers the overall change life cycle | Focuses on approval and control |
| Includes change requests, impact analysis, implementation, and tracking | Includes reviewing, approving, rejecting, and controlling changes |
| Wider concept | Part of change management and SCM |

## 15. Complete SCM Process

The following diagram summarizes the major activities of Software Configuration Management:

```text
       Software Configuration Management
                       |
       +---------------+---------------+
       |               |               |
       v               v               v
 Configuration     Version          Change
 Identification    Control          Control
       |               |               |
       +---------------+---------------+
                       |
              +--------+--------+
              |                 |
              v                 v
       Configuration       Configuration
          Status              Auditing
        Accounting
              |
              v
       Controlled Software
          Configuration
```

### 15.1 Summary of SCM Activities

| SCM Activity | Main Purpose |
|---|---|
| Configuration Identification | Identify and define SCIs |
| Version Control | Manage different versions |
| Change Control | Approve and control changes |
| Configuration Status Accounting | Record and report configuration status |
| Configuration Auditing | Verify correctness and completeness |

## 16. Important Differences for BPSC TRE

### 16.1 Maintenance vs Re-engineering

| Software Maintenance | Software Re-engineering |
|---|---|
| Modifies existing software after delivery | Examines and transforms existing software |
| Often involves smaller changes | May involve broader restructuring |
| Fixes errors and improves functionality | Improves structure, quality, and maintainability |
| Can be performed regularly | Usually undertaken when significant improvement is needed |

### 16.2 Reverse Engineering vs Re-engineering vs Forward Engineering

| Concept | Direction / Purpose |
|---|---|
| Reverse Engineering | Implementation to design/specification |
| Forward Engineering | Requirements/design to implementation |
| Re-engineering | Improving or transforming existing software |

### 16.3 Configuration Identification vs Status Accounting vs Auditing

| Activity | Main Question |
|---|---|
| Configuration Identification | What items are controlled? |
| Configuration Status Accounting | What is the current status of items and changes? |
| Configuration Auditing | Are the items correct and consistent with approved requirements? |

### 16.4 Version Control vs Change Control

| Version Control | Change Control |
|---|---|
| Tracks different versions | Controls proposed modifications |
| Maintains version history | Manages approval and authorization |
| Supports branching and merging | Supports impact analysis and formal approval |
| Example: Git | Example: CCB approval process |

## 17. Important Exam-Oriented Facts

1. Software Maintenance is performed after software delivery.
2. Corrective Maintenance fixes existing defects.
3. Adaptive Maintenance handles environmental changes.
4. Perfective Maintenance improves functionality and performance.
5. Preventive Maintenance reduces future maintenance problems.
6. Reverse Engineering moves from implementation toward design.
7. Forward Engineering moves from design toward implementation.
8. Software Re-engineering improves an existing software system.
9. SCM stands for Software Configuration Management.
10. SCI stands for Software Configuration Item.
11. Source code, SRS, design documents, and test cases can all be SCIs.
12. Git is a Distributed Version Control System.
13. SVN is a commonly cited Centralized Version Control System.
14. A repository stores project files and version history.
15. Branching supports parallel development.
16. Merging combines changes from different branches.
17. CCB stands for Change Control Board.
18. CCB reviews and authorizes proposed changes.
19. Configuration Status Accounting records and reports configuration status.
20. Configuration Auditing verifies configuration correctness and consistency.
21. FCA stands for Functional Configuration Audit.
22. PCA stands for Physical Configuration Audit.
23. FCA checks whether the product satisfies functional requirements.
24. PCA checks whether the delivered product matches approved configuration documents.
25. A baseline is a formally approved configuration reference.
26. Changes to a baseline require formal authorization.
27. Impact Analysis identifies the effects of proposed changes.
28. Regression Testing checks whether modifications have affected existing functionality.

## 18. Quick Revision Table

| Topic | Key Concept |
|---|---|
| Software Maintenance | Modification after delivery |
| Corrective | Fixing defects |
| Adaptive | Environmental changes |
| Perfective | Improving functionality |
| Preventive | Preventing future problems |
| Re-engineering | Improving existing software |
| Reverse Engineering | Code to design |
| Forward Engineering | Design to code |
| SCM | Managing software configuration and changes |
| SCI | Software Configuration Item |
| Configuration Identification | Identifying controlled items |
| Version Control | Tracking versions |
| Change Control | Controlling modifications |
| CCB | Change Control Board |
| Status Accounting | Recording configuration status |
| Configuration Auditing | Verifying configuration |
| FCA | Functional correctness |
| PCA | Physical completeness and consistency |
| Baseline | Approved configuration reference |
| Impact Analysis | Evaluating effects of changes |

## 19. Important Full Forms

| Abbreviation | Full Form |
|---|---|
| SCM | Software Configuration Management |
| SCI | Software Configuration Item |
| CCB | Change Control Board |
| CR | Change Request |
| FCA | Functional Configuration Audit |
| PCA | Physical Configuration Audit |
| CVCS | Centralized Version Control System |
| DVCS | Distributed Version Control System |
| SRS | Software Requirements Specification |
| Git | A distributed version control system (not an acronym) |
| SVN | Subversion |

## 20. Final Revision: Most Important Topics

For BPSC TRE 4.0 PGT Computer Science, give special attention to:

- Four types of Software Maintenance with examples.
- Software Maintenance Process and its steps.
- Software Re-engineering and its activities.
- Reverse Engineering vs Forward Engineering.
- Re-engineering vs Reverse Engineering.
- Definition and objectives of SCM.
- Software Configuration Items (SCIs).
- Configuration Identification.
- Centralized vs Distributed Version Control Systems.
- Git basics: repository, commit, branch, merge.
- Change Control and Change Control Board (CCB).
- Configuration Status Accounting.
- Functional Configuration Audit (FCA) vs Physical Configuration Audit (PCA).
- Baselines and their characteristics.
- Software Change Management and Impact Analysis.

---

**The Dheeraj Academy | BPSC TRE 4.0 | PGT Computer Science**
