**The Dheeraj Academy | Software Engineering | BPSC TRE 4.0**

# Chapter-4: Software Estimation and Metrics

## 1. Software Project Management

### 1.1 Introduction

Software Project Management is the process of planning, organizing, monitoring and controlling software development activities to complete a project within the specified time, budget and quality requirements.

It involves managing:
- People and resources.
- Project cost.
- Project schedule.
- Software quality.
- Risks.
- Project scope.
- Communication.

### 1.2 Objectives of Software Project Management

1. Complete the project within the estimated time.
2. Control project cost and budget.
3. Ensure software quality.
4. Manage project resources effectively.
5. Identify and control risks.
6. Monitor project progress.
7. Satisfy customer requirements.

### 1.3 Main Activities of Software Project Management

| Activity | Description |
|---|---|
| Project Planning | Defines project objectives and scope |
| Estimation | Estimates cost, effort and duration |
| Scheduling | Assigns tasks and timelines |
| Resource Management | Manages people, tools and infrastructure |
| Risk Management | Identifies and handles project risks |
| Monitoring and Control | Tracks progress and corrects deviations |
| Quality Management | Ensures quality standards are followed |

### 1.4 The 4 Ps of Software Project Management

The four Ps are:

1. **People:** Individuals involved in software development.
2. **Product:** Software to be developed and its requirements.
3. **Process:** Activities and methods used for development.
4. **Project:** Planning and management of development work.

**Exam Point:** The 4 Ps of software project management are People, Product, Process and Project.

---

## 2. Software Project Planning

### 2.1 Definition

Software Project Planning is the process of defining project scope, objectives, activities, resources, cost, schedule and risks before starting development.

It provides a roadmap for successful project execution.

### 2.2 Objectives

- Define project scope.
- Identify project activities.
- Estimate cost and effort.
- Allocate resources.
- Prepare project schedules.
- Identify risks.
- Establish monitoring mechanisms.

### 2.3 Steps in Software Project Planning

1. Define project scope.
2. Identify project objectives.
3. Identify tasks and activities.
4. Estimate software size.
5. Estimate effort and cost.
6. Identify required resources.
7. Prepare project schedule.
8. Identify and analyze risks.
9. Prepare the project plan.
10. Monitor and update the plan.

### 2.4 Software Project Planning Components

| Component | Description |
|---|---|
| Scope | Defines project boundaries |
| Size Estimation | Estimates software size |
| Effort Estimation | Estimates human effort |
| Cost Estimation | Estimates financial requirements |
| Scheduling | Defines task sequence and duration |
| Resource Planning | Allocates required resources |
| Risk Planning | Identifies possible project risks |
| Quality Planning | Defines quality standards and activities |

---

## 3. Estimation in Project Planning

### 3.1 Definition

Software Estimation is the process of predicting the resources, effort, cost and time required to develop a software system.

It helps project managers prepare realistic project plans.

### 3.2 Types of Software Estimation

1. Software Size Estimation.
2. Software Effort Estimation.
3. Software Cost Estimation.
4. Software Schedule Estimation.

### 3.3 Software Estimation Parameters

| Parameter | Meaning |
|---|---|
| Size | Amount of software to be developed |
| Effort | Human work required to complete the project |
| Cost | Financial resources required |
| Time | Duration required to complete the project |
| Resources | People, hardware and software tools required |

### 3.4 Estimation Techniques

#### 1. Expert Judgment

Estimation is performed by experienced software professionals based on their knowledge and previous project experience.

#### 2. Estimation by Analogy

The new project is compared with previously completed similar projects.

#### 3. Top-Down Estimation

The total project effort or cost is estimated first and then divided among different components.

#### 4. Bottom-Up Estimation

Individual components or tasks are estimated separately, and their estimates are combined to calculate the total project effort.

#### 5. Algorithmic Estimation

Uses mathematical models and formulas to estimate software effort and cost.

**Example:** COCOMO Model.

### 3.5 Top-Down vs Bottom-Up Estimation

| Top-Down Estimation | Bottom-Up Estimation |
|---|---|
| Estimates the entire project first | Estimates individual tasks first |
| Divides total estimate among components | Adds component estimates |
| Useful during early planning | Useful when detailed task information is available |
| May overlook small component-level activities | Requires detailed information about components |

---

## 4. Software Size Estimation

### 4.1 Definition

Software Size Estimation is the process of predicting the size of software before or during development.

It is used as a basis for effort, cost and schedule estimation.

### 4.2 Important Software Size Estimation Techniques

1. Lines of Code (LOC).
2. Function Point (FP).
3. Use Case Points (UCP).
4. Object Points.

For BPSC TRE preparation, LOC and Function Point estimation are particularly important.

---

## 5. Lines of Code (LOC)

### 5.1 Definition

Lines of Code (LOC) is a software size measurement technique that estimates the size of a software program based on the number of source code lines.

It is also called Source Lines of Code (SLOC) when referring specifically to source code lines.

### 5.2 Types of LOC

**1. Physical LOC**

Counts the physical lines present in the source code.

**2. Logical LOC**

Counts logical statements or instructions rather than physical lines.

### 5.3 Example

Consider the following program:

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10;
    int b = 20;
    cout << a + b;
    return 0;
}
```

The physical LOC count depends on the counting convention, such as whether blank lines and comments are included.

### 5.4 Advantages of LOC

- Simple to understand.
- Easy to count after coding.
- Useful for measuring code size.
- Can be used to calculate productivity and defect density.

### 5.5 Disadvantages of LOC

- Programming language dependent.
- Difficult to estimate accurately before coding.
- Does not directly measure functionality.
- Encourages longer code in some measurement practices.
- Difficult to compare projects written in different languages.

### 5.6 Important LOC-Based Metrics

**1. Productivity**

\[
Productivity=\frac{\text{Software Size (LOC)}}{\text{Effort (Person-Months)}}
\]

**2. Defect Density**

\[
Defect\ Density=\frac{\text{Number of Defects}}{\text{Software Size (KLOC)}}
\]

**3. Cost per LOC**

\[
Cost\ per\ LOC=\frac{\text{Total Project Cost}}{\text{Total LOC}}
\]

**Important:**
- LOC measures code size.
- KLOC means Thousand Lines of Code.
- 1 KLOC = 1000 LOC.

---

## 6. Function Point (FP) Estimation

### 6.1 Definition

Function Point Analysis is a software size estimation technique that measures software functionality from the user's perspective.

It is largely independent of the programming language used.

It measures the functionality delivered by software rather than simply counting lines of code.

### 6.2 Objectives of Function Point Analysis

1. Estimate software size.
2. Estimate development effort.
3. Estimate project cost.
4. Compare software productivity.
5. Support project planning.

### 6.3 Five Components of Function Point Analysis

Function Point Analysis considers five major components.

#### 1. External Inputs (EI)

External Inputs represent data or control information entering the system and updating internal data.

Example:
- User registration.
- Adding a new student.
- Updating customer information.

#### 2. External Outputs (EO)

External Outputs represent processed information leaving the system.

Example:
- Salary report.
- Monthly sales report.
- Invoice generation.

#### 3. External Inquiries (EQ)

External Inquiries represent input-output combinations that retrieve information without significant processing or updating internal data.

Example:
- Searching for a student's details.
- Checking an account balance.

#### 4. Internal Logical Files (ILF)

Internal Logical Files are logically related groups of data maintained within the application boundary.

Example:
- Student database maintained by a student management system.

#### 5. External Interface Files (EIF)

External Interface Files are logically related groups of data used by the application but maintained by another application.

Example:
- A payment system accessing a customer database maintained by an external banking application.

### 6.4 Function Point Components and Weights

The traditional IFPUG complexity weights are:

| Component | Simple | Average | Complex |
|---|---:|---:|---:|
| External Input (EI) | 3 | 4 | 6 |
| External Output (EO) | 4 | 5 | 7 |
| External Inquiry (EQ) | 3 | 4 | 6 |
| Internal Logical File (ILF) | 7 | 10 | 15 |
| External Interface File (EIF) | 5 | 7 | 10 |

### 6.5 Unadjusted Function Points (UFP)

Unadjusted Function Points are calculated by multiplying the number of components in each complexity category by their corresponding weights and adding the results.

\[
UFP=\sum(\text{Count}\times\text{Weight})
\]

### 6.6 General Function Point Formula

Traditional Function Point Analysis uses:

\[
FP=UFP\times VAF
\]

Where:

- FP = Adjusted Function Points.
- UFP = Unadjusted Function Points.
- VAF = Value Adjustment Factor.

The traditional Value Adjustment Factor is:

\[
VAF=0.65+0.01\times TDI
\]

Where TDI is the Total Degree of Influence.

TDI is calculated using 14 General System Characteristics, each traditionally rated from 0 to 5.

Therefore:

\[
0\leq TDI\leq70
\]

### 6.7 Example of Function Point Calculation

Suppose a software project contains:

| Component | Count | Complexity | Weight |
|---|---:|---|---:|
| External Input | 5 | Simple | 3 |
| External Output | 3 | Average | 5 |
| External Inquiry | 4 | Simple | 3 |
| Internal Logical File | 2 | Average | 10 |
| External Interface File | 1 | Complex | 10 |

Calculate UFP:

\[
UFP=(5\times3)+(3\times5)+(4\times3)+(2\times10)+(1\times10)
\]

\[
UFP=15+15+12+20+10
\]

\[
\boxed{UFP=72}
\]

If TDI = 40:

\[
VAF=0.65+(0.01\times40)
\]

\[
VAF=1.05
\]

Therefore:

\[
FP=72\times1.05
\]

\[
\boxed{FP=75.6}
\]

### 6.8 Advantages of Function Point Analysis

- Independent of programming language.
- Measures functionality from the user's perspective.
- Can be estimated before coding.
- Useful for project cost and effort estimation.
- Supports comparison across different technologies.

### 6.9 Disadvantages of Function Point Analysis

- Requires experienced estimators.
- Counting can involve subjective judgment.
- More complex than basic LOC counting.
- Different counting rules may produce different results.

### LOC vs Function Point

| LOC | Function Point |
|---|---|
| Measures lines of source code | Measures delivered functionality |
| Language dependent | Largely language independent |
| Difficult to estimate before coding | Can be estimated from requirements |
| Easy to count after implementation | Requires analysis of functional components |
| Focuses on code size | Focuses on user-visible functionality |

---

## 7. Software Cost Estimation

### 7.1 Definition

Software Cost Estimation is the process of predicting the financial resources required to develop, test, deploy and maintain software.

### 7.2 Factors Affecting Software Cost

1. Software size.
2. Project complexity.
3. Team experience.
4. Required software quality.
5. Technology used.
6. Development time.
7. Hardware and infrastructure.
8. Risk and uncertainty.
9. Maintenance requirements.

### 7.3 Cost Estimation Methods

- Expert Judgment.
- Estimation by Analogy.
- LOC-Based Estimation.
- Function Point-Based Estimation.
- COCOMO Model.
- Bottom-Up Estimation.

### 7.4 Software Cost Components

| Component | Description |
|---|---|
| Development Cost | Cost of designing and coding |
| Testing Cost | Cost of software testing |
| Personnel Cost | Salaries and benefits |
| Infrastructure Cost | Hardware, servers and networking |
| Tool Cost | Software tools and licenses |
| Maintenance Cost | Cost of future modifications and support |
| Training Cost | Training of developers and users |

### 7.5 Cost Estimation vs Effort Estimation

| Cost Estimation | Effort Estimation |
|---|---|
| Predicts financial resources | Predicts human work required |
| Expressed in currency | Expressed in person-hours or person-months |
| Includes salaries and other project expenses | Measures work performed by people |
| Example: ₹10 lakh | Example: 20 person-months |

---

## 8. COCOMO Model

### 8.1 Introduction

COCOMO stands for Constructive Cost Model.

It was developed by Barry W. Boehm in 1981.

COCOMO is an algorithmic software cost estimation model used to estimate software development effort, development time and staffing requirements.

It primarily uses software size measured in KLOC.

### 8.2 Objectives of COCOMO

1. Estimate software development effort.
2. Estimate project development time.
3. Estimate average staffing requirements.
4. Support software project planning.
5. Predict development cost.

### 8.3 Types of COCOMO Model

The traditional COCOMO model has three levels:

1. Basic COCOMO.
2. Intermediate COCOMO.
3. Detailed COCOMO.

---

### 8.4 Basic COCOMO Model

Basic COCOMO estimates software effort and development time using project size and development mode.

#### Development Modes

COCOMO defines three development modes.

**1. Organic Mode**

- Small and relatively simple software projects.
- Experienced development teams.
- Familiar development environment.
- Relatively flexible requirements.

Example: A small payroll management system.

**2. Semi-Detached Mode**

- Medium-sized projects.
- Moderate complexity.
- Teams with mixed experience.
- Some unfamiliar requirements or technology.

Example: A medium-sized business application.

**3. Embedded Mode**

- Highly complex projects.
- Strict hardware, software or operational constraints.
- Real-time or safety-critical requirements may be present.

Example: An aircraft control or embedded automotive system.

### Basic COCOMO Effort Formula

\[
E=a(KLOC)^b
\]

Where:

- E = Effort in Person-Months.
- KLOC = Thousands of Lines of Code.
- a and b = Mode-specific constants.

### Development Time Formula

\[
TDEV=c(E)^d
\]

Where:

- TDEV = Development Time in Months.
- E = Estimated Effort.
- c and d = Mode-specific constants.

### Basic COCOMO Constants

| Mode | a | b | c | d |
|---|---:|---:|---:|---:|
| Organic | 2.4 | 1.05 | 2.5 | 0.38 |
| Semi-Detached | 3.0 | 1.12 | 2.5 | 0.35 |
| Embedded | 3.6 | 1.20 | 2.5 | 0.32 |

### Average Staffing Formula

\[
Average\ Staff=\frac{E}{TDEV}
\]

### Example of Basic COCOMO

Suppose a software project has 10 KLOC and follows Organic Mode.

Calculate effort:

\[
E=2.4(10)^{1.05}
\]

\[
E\approx26.93\ Person\text{-}Months
\]

Calculate development time:

\[
TDEV=2.5(26.93)^{0.38}
\]

\[
TDEV\approx8.7\ Months
\]

Calculate average staffing:

\[
Average\ Staff=\frac{26.93}{8.7}
\]

\[
Average\ Staff\approx3.1
\]

Therefore:
- Effort ≈ 26.93 Person-Months.
- Development Time ≈ 8.7 Months.
- Average Staff ≈ 3.1 persons.

---

### 8.5 Intermediate COCOMO Model

Intermediate COCOMO estimates effort using software size and an Effort Adjustment Factor (EAF).

It considers additional project characteristics called cost drivers.

### Formula

\[
E=a(KLOC)^b\times EAF
\]

Where:

- E = Effort in Person-Months.
- KLOC = Software size.
- EAF = Effort Adjustment Factor.
- a and b = Mode-specific constants.

### Intermediate COCOMO Constants

| Mode | a | b |
|---|---:|---:|
| Organic | 3.2 | 1.05 |
| Semi-Detached | 3.0 | 1.12 |
| Embedded | 2.8 | 1.20 |

Development time is calculated using:

\[
TDEV=c(E)^d
\]

Traditional Intermediate COCOMO uses the same mode-specific time constants as Basic COCOMO:

| Mode | c | d |
|---|---:|---:|
| Organic | 2.5 | 0.38 |
| Semi-Detached | 2.5 | 0.35 |
| Embedded | 2.5 | 0.32 |

### Cost Drivers

Cost drivers are factors that influence the effort required to develop software.

They are traditionally grouped into four categories.

**1. Product Attributes**
- Required software reliability.
- Database size.
- Product complexity.

**2. Hardware/Computer Attributes**
- Execution time constraints.
- Storage constraints.
- Computer turnaround time.
- Platform volatility.

**3. Personnel Attributes**
- Analyst capability.
- Programmer capability.
- Application experience.
- Platform experience.
- Programming language experience.

**4. Project Attributes**
- Use of software tools.
- Required development schedule.
- Modern programming practices.

### Effort Adjustment Factor (EAF)

EAF is calculated by multiplying the applicable effort multipliers associated with the cost drivers.

\[
EAF=\prod(\text{Effort Multipliers})
\]

**Important:** Intermediate COCOMO considers cost drivers, unlike Basic COCOMO.

---

### 8.6 Detailed COCOMO Model

Detailed COCOMO extends Intermediate COCOMO by considering cost drivers at different phases of the software development life cycle.

It distributes estimated effort across different development phases.

Major phases may include:
- Requirements Planning and Product Design.
- Detailed Design.
- Coding and Unit Testing.
- Integration and Testing.

### Features of Detailed COCOMO

1. Uses software size and cost drivers.
2. Considers phase-wise effort distribution.
3. Provides more detailed estimation.
4. Supports detailed project planning.
5. Considers the influence of cost drivers across development phases.

### Comparison of COCOMO Models

| Basic COCOMO | Intermediate COCOMO | Detailed COCOMO |
|---|---|---|
| Uses software size | Uses size and EAF | Uses size, EAF and phase-wise analysis |
| Simplest model | More detailed than Basic | Most detailed traditional model |
| Does not explicitly consider cost drivers | Considers cost drivers | Considers cost drivers across development phases |
| Provides overall effort estimation | Provides adjusted effort estimation | Provides phase-wise effort estimation |

### 8.7 COCOMO Quick Revision

```text
             COCOMO
                |
       +--------+--------+
       |        |        |
       v        v        v
     Basic Intermediate Detailed
       |        |        |
       v        v        v
     Size    Size + EAF  Phase-wise
     Based              estimation
```

**Important Exam Facts:**
- COCOMO was developed by Barry W. Boehm.
- COCOMO stands for Constructive Cost Model.
- Basic COCOMO uses KLOC.
- Intermediate COCOMO uses EAF.
- Detailed COCOMO performs phase-wise effort estimation.
- COCOMO has Organic, Semi-Detached and Embedded modes.

---

## 9. Software Effort Estimation

### 9.1 Definition

Software Effort Estimation is the process of predicting the amount of human work required to develop a software system.

It is generally measured in:
- Person-Hours.
- Person-Days.
- Person-Months.

### 9.2 Person-Month

A Person-Month represents the amount of work performed by one person in one month.

For example:

\[
10\ Person\text{-}Months
\]

may represent:
- 1 person working for 10 months.
- 2 people working for 5 months.

However, adding more people does not always reduce project duration proportionally because communication and coordination overhead increase.

### 9.3 Effort Estimation Techniques

1. Expert Judgment.
2. Estimation by Analogy.
3. LOC-Based Estimation.
4. Function Point-Based Estimation.
5. COCOMO.
6. Three-Point Estimation.

### 9.4 Three-Point Estimation

Three-Point Estimation uses three estimates:

- Optimistic (O): Best-case estimate.
- Most Likely (M): Most realistic estimate.
- Pessimistic (P): Worst-case estimate.

A common PERT-based expected-time formula is:

\[
TE=\frac{O+4M+P}{6}
\]

**Example:**

Suppose:
- O = 4 days.
- M = 6 days.
- P = 10 days.

\[
TE=\frac{4+4(6)+10}{6}
\]

\[
TE=\frac{38}{6}=6.33\ Days
\]

**Note:** Another simple three-point average is \((O+M+P)/3\). Use the formula specified in the question.

---

## 10. Software Project Scheduling

### 10.1 Definition

Software Project Scheduling is the process of assigning tasks, resources, start dates and completion dates to project activities.

It helps complete a project within the planned time.

### 10.2 Objectives

1. Identify project activities.
2. Define task dependencies.
3. Allocate resources.
4. Determine task duration.
5. Identify the critical path.
6. Monitor project progress.

### 10.3 Steps in Project Scheduling

1. Identify project activities.
2. Determine activity sequence.
3. Identify dependencies.
4. Estimate activity duration.
5. Prepare a project schedule.
6. Assign resources.
7. Monitor and update progress.

### 10.4 Scheduling Tools

Important scheduling techniques include:

1. Gantt Chart.
2. PERT Chart.
3. Critical Path Method (CPM).

---

## 11. Gantt Chart

### 11.1 Definition

A Gantt Chart is a horizontal bar chart used for project scheduling and tracking.

It represents project activities against time.

Each activity is shown as a horizontal bar indicating its start time, duration and completion time.

### 11.2 Example of Gantt Chart

```text
Project Activities       Week 1  Week 2  Week 3  Week 4
-----------------------------------------------------
Requirement Analysis     █████
Software Design                  █████
Coding                              ██████████
Testing                                      █████
Deployment                                          ███
```

### 11.3 Features

- Shows project activities.
- Represents task duration.
- Displays start and finish dates.
- Helps track project progress.
- Makes task scheduling easier.

### 11.4 Advantages

1. Easy to understand.
2. Simple graphical representation.
3. Helps monitor project progress.
4. Shows overlapping activities.
5. Useful for project communication.

### 11.5 Disadvantages

- Complex projects can produce large charts.
- Dependencies may not be clearly represented in simple Gantt charts.
- Changes in schedules may require frequent updates.
- Does not automatically identify the critical path.

**Exam Point:** Gantt Chart was developed by Henry L. Gantt.

---

## 12. PERT Chart

### 12.1 Definition

PERT stands for Program Evaluation and Review Technique.

It is a project scheduling and network analysis technique used to plan and control projects where activity durations are uncertain.

PERT uses three time estimates:
- Optimistic Time (O).
- Most Likely Time (M).
- Pessimistic Time (P).

### 12.2 PERT Expected Time Formula

\[
TE=\frac{O+4M+P}{6}
\]

Where:
- O = Optimistic time.
- M = Most likely time.
- P = Pessimistic time.
- TE = Expected time.

### 12.3 PERT Variance Formula

\[
Variance=\left(\frac{P-O}{6}\right)^2
\]

### 12.4 PERT Standard Deviation

\[
SD=\frac{P-O}{6}
\]

### 12.5 Example

Suppose an activity has:
- Optimistic Time = 2 days.
- Most Likely Time = 5 days.
- Pessimistic Time = 8 days.

Expected Time:

\[
TE=\frac{2+4(5)+8}{6}
\]

\[
TE=\frac{30}{6}=5\ Days
\]

Variance:

\[
Variance=\left(\frac{8-2}{6}\right)^2
\]

\[
Variance=1
\]

Standard Deviation:

\[
SD=\frac{8-2}{6}=1
\]

### 12.6 Features of PERT

- Uses probabilistic time estimates.
- Suitable for uncertain activity durations.
- Represents activities through a network.
- Helps identify the critical path.
- Supports project planning and control.

---

## 13. Critical Path Method (CPM)

### 13.1 Definition

Critical Path Method is a network-based project scheduling technique used to determine the longest path of dependent activities through a project network.

The longest path determines the minimum possible project completion time, assuming the activity durations and dependencies are fixed.

### 13.2 Critical Path

The Critical Path is the longest-duration path through a project network.

Activities on the critical path have zero total float under the standard CPM assumptions.

Any delay in a critical activity delays the project completion date unless corrective action is taken.

### 13.3 Important CPM Terms

**1. Activity**

A task or operation that consumes time and possibly resources.

**2. Event**

A point in time indicating the start or completion of activities in traditional activity-on-arrow networks.

**3. Earliest Start Time (ES)**

The earliest time an activity can begin.

**4. Earliest Finish Time (EF)**

The earliest time an activity can finish.

\[
EF=ES+Duration
\]

**5. Latest Start Time (LS)**

The latest time an activity can start without delaying the project.

\[
LS=LF-Duration
\]

**6. Latest Finish Time (LF)**

The latest time an activity can finish without delaying the project.

**7. Float/Slack**

The amount of time an activity can be delayed without violating a specified scheduling constraint.

### 13.4 Total Float Formula

\[
TF=LS-ES
\]

Or:

\[
TF=LF-EF
\]

For critical activities:

\[
TF=0
\]

### 13.5 Example of Critical Path

Consider the following project activities:

| Activity | Duration | Predecessor |
|---|---:|---|
| A | 3 days | None |
| B | 4 days | A |
| C | 2 days | A |
| D | 5 days | B |
| E | 3 days | C |
| F | 2 days | D, E |

Possible paths:

**Path 1:**

A → B → D → F

\[
=3+4+5+2=14\ Days
\]

**Path 2:**

A → C → E → F

\[
=3+2+3+2=10\ Days
\]

Therefore:

\[
\boxed{Critical\ Path=A\rightarrow B\rightarrow D\rightarrow F}
\]

\[
\boxed{Project\ Duration=14\ Days}
\]

### 13.6 Advantages of CPM

- Identifies critical activities.
- Helps control project schedules.
- Identifies activities with scheduling flexibility.
- Helps allocate resources.
- Supports project monitoring.

### 13.7 PERT vs CPM

| PERT | CPM |
|---|---|
| Program Evaluation and Review Technique | Critical Path Method |
| Uses probabilistic time estimates | Traditionally uses deterministic time estimates |
| Uses three time estimates | Generally uses one time estimate per activity |
| Suitable for uncertain project durations | Suitable when activity durations are reasonably known |
| Emphasizes uncertainty in scheduling | Emphasizes critical path and time-cost optimization |
| Commonly associated with research and development projects | Commonly associated with construction and repetitive projects |

**Important:** Both PERT and CPM are network-based project scheduling techniques and can be used to identify the critical path.

---

## 14. Software Process Metrics

### 14.1 Definition

Software Process Metrics are quantitative measures used to evaluate the efficiency and effectiveness of software development processes.

They help organizations improve development activities.

### 14.2 Examples

- Defect removal efficiency.
- Review effectiveness.
- Average time to resolve defects.
- Process cycle time.
- Rework percentage.
- Defects introduced per development phase.

### 14.3 Importance

1. Improve development processes.
2. Identify process bottlenecks.
3. Reduce defects.
4. Improve productivity.
5. Support continuous improvement.

---

## 15. Software Project Metrics

### 15.1 Definition

Software Project Metrics measure the performance and progress of a software project.

They help project managers monitor time, cost, effort, productivity and resources.

### 15.2 Examples

| Metric | Meaning |
|---|---|
| Project Size | Estimated or actual software size |
| Effort | Human work required or consumed |
| Cost | Financial expenditure |
| Schedule Variance | Difference between planned and actual schedule performance |
| Productivity | Software output per unit of effort |
| Resource Utilization | Degree to which available resources are used |
| Defect Count | Number of identified defects |

### 15.3 Productivity Formula

\[
Productivity=\frac{\text{Software Size}}{\text{Effort}}
\]

For example, if a team develops 10,000 LOC using 20 person-months:

\[
Productivity=\frac{10000}{20}=500\ LOC/Person\text{-}Month
\]

---

## 16. Software Product Metrics

### 16.1 Definition

Software Product Metrics measure the characteristics and quality of a software product.

They help evaluate the software itself rather than the development process.

### 16.2 Examples

- Software size.
- Cyclomatic complexity.
- Defect density.
- Reliability.
- Maintainability.
- Code coverage.
- Response time.
- Memory utilization.

### 16.3 Importance

- Measures product quality.
- Helps identify complex components.
- Supports maintenance planning.
- Helps improve software reliability.
- Supports product comparison.

### Process Metrics vs Project Metrics vs Product Metrics

| Process Metrics | Project Metrics | Product Metrics |
|---|---|---|
| Measure development process | Measure project performance | Measure software characteristics |
| Focus on process effectiveness | Focus on time, cost and effort | Focus on software quality |
| Example: Defect removal efficiency | Example: Schedule variance | Example: Cyclomatic complexity |

---

## 17. Software Quality Metrics

### 17.1 Definition

Software Quality Metrics are quantitative measures used to evaluate the quality of software.

They help measure reliability, maintainability, correctness, performance and other quality attributes.

### 17.2 Important Software Quality Metrics

#### 1. Defect Density

\[
Defect\ Density=\frac{\text{Total Defects}}{\text{Software Size}}
\]

It measures defects relative to software size.

#### 2. Defect Removal Efficiency (DRE)

\[
DRE=\frac{E}{E+D}\times100
\]

Where:
- E = Defects found before delivery.
- D = Defects found after delivery.

#### 3. Mean Time Between Failures (MTBF)

\[
MTBF=\frac{\text{Total Operating Time}}{\text{Number of Failures}}
\]

It measures average operating time between failures.

#### 4. Mean Time To Repair (MTTR)

\[
MTTR=\frac{\text{Total Repair Time}}{\text{Number of Repairs}}
\]

It measures average repair time.

#### 5. Availability

\[
Availability=\frac{MTBF}{MTBF+MTTR}\times100
\]

It measures the percentage of time a system is operational.

#### 6. Test Coverage

\[
Test\ Coverage=\frac{\text{Items Tested}}{\text{Total Testable Items}}\times100
\]

It measures the proportion of testable items exercised by testing.

---

## 18. Cyclomatic Complexity

### 18.1 Definition

Cyclomatic Complexity is a software metric used to measure the logical complexity of a program.

It was developed by Thomas J. McCabe in 1976.

It measures the number of linearly independent paths in a program's control flow graph.

It is also used in Basis Path Testing to identify independent execution paths.

### 18.2 Control Flow Graph (CFG)

A Control Flow Graph is a graphical representation of the flow of control through a program.

It consists of:
- Nodes: Represent statements or basic blocks.
- Edges: Represent control flow between nodes.
- Predicate Nodes: Represent decision points.
- Entry Node: Starting point.
- Exit Node: Ending point.

### 18.3 Cyclomatic Complexity Formula

The most commonly used formula is:

\[
V(G)=E-N+2P
\]

Where:

- V(G) = Cyclomatic Complexity.
- E = Number of edges.
- N = Number of nodes.
- P = Number of connected components.

For a single connected control flow graph:

\[
\boxed{V(G)=E-N+2}
\]

Another commonly used formula for a structured program with a single connected graph is:

\[
V(G)=D+1
\]

Where D = Number of decision or predicate nodes.

### 18.4 Example Using Decision Nodes

Consider the following pseudocode:

```text
START

Input a, b

IF a > b
    Print "A is greater"
ELSE
    Print "B is greater or equal"
END IF

IF a == b
    Print "Both are equal"
END IF

STOP
```

There are two decision points:
1. `a > b`
2. `a == b`

Therefore:

\[
V(G)=D+1
\]

\[
V(G)=2+1
\]

\[
\boxed{V(G)=3}
\]

The program has three linearly independent paths.

### 18.5 Example Using Edges and Nodes

Suppose a Control Flow Graph has:
- E = 8 edges.
- N = 7 nodes.
- P = 1 connected component.

\[
V(G)=E-N+2P
\]

\[
V(G)=8-7+2(1)
\]

\[
\boxed{V(G)=3}
\]

### 18.6 Importance of Cyclomatic Complexity

1. Measures program complexity.
2. Helps identify complex modules.
3. Supports basis path testing.
4. Helps estimate testing effort.
5. Improves code maintainability.
6. Helps identify modules that may require refactoring.

### 18.7 Interpretation

| Cyclomatic Complexity | General Interpretation |
|---|---|
| 1 | No decision-based branching |
| 2–10 | Relatively simple control flow |
| 11–20 | More complex control flow |
| Above 20 | High complexity; review may be needed |

These are commonly used indicative ranges, not universal mandatory limits.

### 18.8 Advantages

- Easy to calculate from a control flow graph.
- Helps determine independent paths.
- Supports systematic testing.
- Helps identify complex code.

### 18.9 Limitations

- Does not measure all aspects of software complexity.
- Does not directly measure code readability.
- A low value does not guarantee error-free software.
- Does not measure the quality of requirements or architecture.

**Important Exam Facts:**
- Cyclomatic Complexity was developed by Thomas J. McCabe.
- It measures independent paths.
- It is based on the Control Flow Graph.
- It is used in Basis Path Testing.
- For a single connected graph, V(G) = E − N + 2.
- For a structured program, V(G) = Number of decision nodes + 1.

---

## 19. Important Comparisons for BPSC TRE 4.0

### 19.1 LOC vs Function Point

| LOC | Function Point |
|---|---|
| Measures source code size | Measures software functionality |
| Language dependent | Largely language independent |
| Easier to count after coding | Can be estimated before coding |
| Counts source lines | Counts functional components |

### 19.2 Basic vs Intermediate vs Detailed COCOMO

| Basic | Intermediate | Detailed |
|---|---|---|
| Size-based estimation | Size + cost drivers | Size + cost drivers + phase-wise estimation |
| Simplest | More detailed | Most detailed traditional COCOMO |
| No explicit EAF | Uses EAF | Uses EAF and phase-wise distribution |

### 19.3 Gantt Chart vs PERT Chart vs CPM

| Gantt Chart | PERT | CPM |
|---|---|---|
| Horizontal bar chart | Network-based technique | Network-based technique |
| Shows activities against time | Shows project activity relationships | Identifies longest path |
| Easy visual tracking | Uses three time estimates | Traditionally uses one time estimate |
| Useful for schedule monitoring | Useful when time estimates are uncertain | Useful for critical path and time-cost analysis |

### 19.4 Process vs Project vs Product Metrics

| Process Metrics | Project Metrics | Product Metrics |
|---|---|---|
| Development process | Project performance | Software characteristics |
| Defect removal efficiency | Cost and schedule | Complexity and reliability |
| Process improvement | Project monitoring | Product quality improvement |

---

## 20. Important Formulas – Quick Revision

| Topic | Formula |
|---|---|
| LOC Productivity | LOC / Person-Months |
| Defect Density | Total Defects / Software Size |
| Function Points | FP = UFP × VAF |
| Value Adjustment Factor | VAF = 0.65 + 0.01 × TDI |
| Basic COCOMO Effort | E = a(KLOC)^b |
| COCOMO Development Time | TDEV = c(E)^d |
| Average Staffing | Effort / Development Time |
| Intermediate COCOMO Effort | E = a(KLOC)^b × EAF |
| PERT Expected Time | (O + 4M + P) / 6 |
| PERT Variance | ((P − O) / 6)² |
| PERT Standard Deviation | (P − O) / 6 |
| Earliest Finish | EF = ES + Duration |
| Latest Start | LS = LF − Duration |
| Total Float | TF = LS − ES |
| Cyclomatic Complexity | V(G) = E − N + 2P |
| Cyclomatic Complexity (single connected graph) | V(G) = E − N + 2 |
| Cyclomatic Complexity (structured program) | V(G) = D + 1 |
| DRE | E / (E + D) × 100 |
| MTBF | Total Operating Time / Number of Failures |
| MTTR | Total Repair Time / Number of Repairs |
| Availability | MTBF / (MTBF + MTTR) × 100 |

---

## 21. Important Exam Facts – Quick Revision

| Topic | Important Fact |
|---|---|
| Software Project Management | Planning, organizing and controlling software projects |
| 4 Ps | People, Product, Process, Project |
| LOC | Lines of Code |
| KLOC | Thousand Lines of Code |
| Function Point | Measures software functionality |
| EI | External Input |
| EO | External Output |
| EQ | External Inquiry |
| ILF | Internal Logical File |
| EIF | External Interface File |
| Function Point Model | Uses five functional components |
| COCOMO | Constructive Cost Model |
| COCOMO Developer | Barry W. Boehm |
| COCOMO Year | 1981 |
| Basic COCOMO | Uses KLOC and development mode |
| Intermediate COCOMO | Uses Effort Adjustment Factor |
| Detailed COCOMO | Performs phase-wise estimation |
| Organic Mode | Relatively small and simple projects |
| Semi-Detached Mode | Medium-complexity projects |
| Embedded Mode | Projects with strict constraints |
| Gantt Chart | Developed by Henry L. Gantt |
| PERT | Program Evaluation and Review Technique |
| CPM | Critical Path Method |
| PERT | Uses three time estimates |
| Critical Path | Longest-duration path |
| Critical Activity | Has zero total float under standard CPM |
| Cyclomatic Complexity | Developed by Thomas J. McCabe |
| Cyclomatic Complexity | Measures independent paths |
| CFG | Control Flow Graph |
| Basis Path Testing | Uses independent paths |
| Product Metrics | Measure software characteristics |
| Process Metrics | Measure development process |
| Project Metrics | Measure project performance |

---

## 22. Chapter Summary

In this chapter, we covered:

1. Software Project Management.
2. Software Project Planning.
3. Estimation in Project Planning.
4. Software Size Estimation.
5. Lines of Code (LOC).
6. Function Point (FP) Estimation.
7. Software Cost Estimation.
8. COCOMO Model – Basic, Intermediate and Detailed.
9. Software Effort Estimation.
10. Software Project Scheduling.
11. Gantt Chart.
12. PERT Chart.
13. Critical Path Method (CPM).
14. Software Process Metrics.
15. Software Project Metrics.
16. Software Product Metrics.
17. Software Quality Metrics.
18. Cyclomatic Complexity.
---

**The Dheeraj Academy | BPSC TRE 4.0 | Computer Science**
