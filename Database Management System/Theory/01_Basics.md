**The Dheeraj Academy | DBMS | BPSC TRE 4.0**

# Chapter-1: Basics of Database Management System (DBMS)

## 1. Introduction to Data and Information

### What is Data?

Data refers to raw facts and figures that have not yet been processed or organized to convey meaningful information.

Examples:
- 101
- Dheeraj
- 85
- 26-12-2026
- Patna

### What is Information?

Information is processed, organized and meaningful data that helps users understand something or make decisions.

**Example:**

Raw Data:

```text
Dheeraj, 85, Computer Science
Rahul, 90, Mathematics
Aman, 78, English
```

Information:

```text
Dheeraj scored 85 marks in Computer Science.
Rahul scored 90 marks in Mathematics.
Aman scored 78 marks in English.
```

### Difference Between Data and Information

| Data | Information |
|---|---|
| Raw facts and figures | Processed data |
| May not have a meaningful context | Has meaningful context |
| Input for processing | Output of processing |
| Unorganized or unprocessed | Organized and meaningful |
| Example: 85 | Example: Dheeraj scored 85 marks |

**Exam Point:** Data is processed to produce information.

---

## 2. Database

A database is an organized collection of related data stored electronically so that it can be easily accessed, managed, updated and retrieved.

### Examples of Databases

1. Banking database
2. Railway reservation database
3. Student information database
4. Hospital management database
5. Library management database
6. E-commerce database

### Example: Student Database

| Student_ID | Name | Course | Marks |
|---|---|---|---:|
| 101 | Dheeraj | B.Tech | 85 |
| 102 | Rahul | BCA | 90 |
| 103 | Aman | MCA | 78 |

Here:
- Each row represents a student record.
- Each column represents an attribute.
- The complete table stores student information.

### Characteristics of a Database

1. Organized data storage.
2. Reduced data redundancy.
3. Improved data consistency.
4. Data sharing among multiple users.
5. Data security.
6. Data integrity.
7. Backup and recovery.
8. Efficient data retrieval.
9. Controlled concurrent access.

---

## 3. DBMS (Database Management System)

DBMS stands for Database Management System.

A DBMS is software used to create, store, retrieve, update and manage data in a database.

It acts as an interface between users or applications and the database.

### Examples of DBMS

- MySQL
- Oracle Database
- PostgreSQL
- Microsoft SQL Server
- SQLite
- MariaDB
- IBM Db2

### Basic Architecture of DBMS

```text
          Users / Applications
                  |
                  v
             DBMS Software
                  |
          -------------------
          |                 |
          v                 v
      Query Processor   Storage Manager
          |                 |
          -------------------
                  |
                  v
               Database
```

### Functions of DBMS

1. Data Definition: Defines database structure.
2. Data Manipulation: Inserts, updates and deletes data.
3. Data Retrieval: Retrieves required information.
4. Security Management: Controls unauthorized access.
5. Integrity Management: Maintains data accuracy.
6. Concurrency Control: Manages simultaneous transactions.
7. Backup and Recovery: Restores data after failures.
8. Data Independence: Separates applications from physical storage details.
9. Transaction Management: Maintains reliable transaction execution.
10. Metadata Management: Stores information about database structure.

### Advantages of DBMS

- Reduces data redundancy.
- Improves data consistency.
- Provides data security.
- Supports data sharing.
- Provides backup and recovery.
- Supports concurrent access.
- Maintains data integrity.
- Provides data independence.

### Disadvantages of DBMS

- High installation and maintenance cost.
- Requires skilled database administrators.
- Complex system management.
- Requires additional hardware and resources.
- Database failure may affect multiple applications.
- Security breaches can expose large amounts of data.

---

## 4. File System vs DBMS

Before DBMS became widely used, data was commonly stored in traditional file systems.

A file system stores data in separate files, while a DBMS manages related data through a structured database system.

### File System

A file system is a method used by an operating system to store, organize and manage files on storage devices.

### Limitations of File System

1. Data redundancy.
2. Data inconsistency.
3. Difficult data access.
4. Data isolation.
5. Integrity problems.
6. Security problems.
7. Concurrent access problems.
8. Atomicity problems.
9. Difficult backup and recovery.

### DBMS vs File System

| File System | DBMS |
|---|---|
| Stores data in separate files | Stores and manages data in a database |
| More data redundancy in many applications | Reduces unnecessary redundancy |
| Data inconsistency is more difficult to control | Provides consistency mechanisms |
| Difficult data sharing | Supports controlled data sharing |
| Limited centralized security | Provides database security mechanisms |
| Difficult to enforce complex constraints | Supports integrity constraints |
| Limited transaction management | Supports transaction management |
| Difficult concurrent access control | Provides concurrency control |
| Backup and recovery are often application-dependent | Provides DBMS recovery mechanisms |
| Limited data independence | Supports data independence |

### Example

**File System:**

A college stores student information in separate files:

```text
Student.txt
Fees.txt
Marks.txt
Attendance.txt
```

The same student's details may be repeated in multiple files.

**DBMS:**

A DBMS can manage related information through tables and relationships.

```text
Student Database
       |
       |--- Student Table
       |
       |--- Fees Table
       |
       |--- Marks Table
       |
       |--- Attendance Table
```

**Exam Point:** Data redundancy and data inconsistency are major limitations of traditional file processing systems.

---

## 5. Views of Database

A database can be viewed at different levels of abstraction.

The three important views are:

1. Physical View
2. Logical View
3. External View

### 5.1 Physical View

The physical view describes how data is actually stored in storage devices.

It deals with:
- File organization
- Storage blocks
- Indexes
- Record placement
- Access paths

**Example:** How student records are stored on a disk.

### 5.2 Logical View

The logical view describes what data is stored in the database and the relationships among the data.

It deals with:
- Tables
- Attributes
- Relationships
- Constraints
- Data types

**Example:**

```text
STUDENT
---------------------
Student_ID
Name
Course
Marks
```

### 5.3 External View

The external view describes how individual users or groups see the database.

Different users may have different views of the same database.

**Example:**

- Students can see their marks.
- Teachers can see student marks and attendance.
- Accounts staff can see fee details.

### Three Views of Database

```text
             External View
            /      |      \
           /       |       \
      Student   Teacher   Admin
           \       |       /
            \      |      /
             Logical View
                   |
                   |
              Physical View
                   |
                   v
              Disk Storage
```

### Comparison

| Physical View | Logical View | External View |
|---|---|---|
| Lowest level | Middle level | Highest level |
| Describes physical storage | Describes database structure | Describes user-specific views |
| Focuses on how data is stored | Focuses on what data is stored | Focuses on what users see |
| Used by system designers and DBAs | Used by database designers | Used by end users and applications |

**Exam Point:** The external view is the highest level of database abstraction, while the physical view is the lowest.

---

## 6. Data Abstraction

Data abstraction means hiding unnecessary implementation details and showing only the required information to users.

DBMS uses abstraction to simplify database interaction.

### Three Levels of Data Abstraction

1. Physical Level
2. Logical Level
3. View Level

```text
       View Level
       (External)
            |
            v
       Logical Level
       (Conceptual)
            |
            v
       Physical Level
       (Internal)
```

### 1. Physical Level

Describes how data is stored physically.

### 2. Logical Level

Describes what data is stored and the relationships among data.

### 3. View Level

Describes only the portion of the database required by a particular user.

**Example:** A student can view marks but cannot view confidential salary details of teachers.

---

## 7. Data Independence

Data independence is the ability to change the database schema at one level without requiring changes at the next higher level.

It is an important feature of the DBMS three-schema architecture.

### Types of Data Independence

1. Physical Data Independence
2. Logical Data Independence

### 7.1 Physical Data Independence

Physical data independence is the ability to modify the internal schema without changing the conceptual schema.

**Examples:**

- Changing file organization.
- Changing storage devices.
- Creating or removing indexes.
- Changing access methods.
- Changing physical storage allocation.

### Diagram

```text
      External Schema
             |
             |
      Conceptual Schema
             |
             |
      Internal Schema
             |
             v
        Physical Storage
```

If the internal storage method changes, the logical structure and application views should remain unaffected.

### 7.2 Logical Data Independence

Logical data independence is the ability to modify the conceptual schema without changing external schemas or application programs.

**Examples:**

- Adding a new attribute to a table.
- Adding a new relation.
- Modifying relationships.
- Adding new entities.

### Physical vs Logical Data Independence

| Physical Data Independence | Logical Data Independence |
|---|---|
| Changes internal schema | Changes conceptual schema |
| Does not affect conceptual schema | Does not affect external schemas |
| Easier to achieve | More difficult to achieve |
| Example: Adding an index | Example: Adding an attribute |

### Important Exam Points

1. Physical data independence is generally easier to achieve.
2. Logical data independence is generally more difficult to achieve.
3. Data independence reduces application dependency on database structure.
4. Data independence is supported by schema mappings.

---

## 8. Schema and Instance

Schema and instance are two important concepts in DBMS.

### 8.1 Database Schema

A schema is the overall logical structure or design of a database.

It defines:
- Tables
- Attributes
- Data types
- Relationships
- Constraints

A schema changes relatively infrequently.

**Example:**

```sql
CREATE TABLE Student
(
    Student_ID INT,
    Name VARCHAR(50),
    Marks INT
);
```

The definition of the Student table represents part of the database schema.

### 8.2 Database Instance

A database instance is the actual data stored in the database at a particular moment.

It changes whenever records are inserted, updated or deleted.

**Example:**

| Student_ID | Name | Marks |
|---|---|---:|
| 101 | Dheeraj | 85 |
| 102 | Rahul | 90 |
| 103 | Aman | 78 |

These actual records represent a database instance.

### Schema vs Instance

| Schema | Instance |
|---|---|
| Database structure | Actual database content |
| Also called intension | Also called extension |
| Changes less frequently | Changes frequently |
| Defined during database design | Changes during database operations |
| Example: Table definition | Example: Rows in a table |

**Exam Point:** Schema is the design of a database, whereas instance is the data present at a particular time.

---

## 9. OLTP (Online Transaction Processing)

OLTP stands for Online Transaction Processing.

It is a type of database processing system designed to manage a large number of short, routine transactions.

Examples:
- ATM transactions.
- Online banking.
- Railway reservations.
- Online shopping orders.
- Payment processing.
- Ticket booking.

### Characteristics of OLTP

1. Handles frequent transactions.
2. Supports insert, update and delete operations.
3. Requires fast response time.
4. Supports multiple concurrent users.
5. Maintains ACID properties.
6. Usually works with current and detailed data.
7. Uses highly normalized databases in many applications.

### Example

When a customer transfers money from one bank account to another:

1. Amount is deducted from the sender's account.
2. Amount is added to the receiver's account.
3. Transaction is recorded.

Both account updates should be handled reliably.

---

## 10. OLAP (Online Analytical Processing)

OLAP stands for Online Analytical Processing.

It is designed for complex queries and analysis of large amounts of historical or summarized data.

Examples:
- Business intelligence.
- Sales analysis.
- Financial reporting.
- Market trend analysis.
- Data warehousing.
- Performance analysis.

### Characteristics of OLAP

1. Handles complex analytical queries.
2. Uses historical data.
3. Supports decision-making.
4. Often uses multidimensional analysis.
5. Performs aggregation and summarization.
6. Frequently uses denormalized or dimensional data structures.
7. Usually involves fewer but more complex queries than OLTP.

### Common OLAP Operations

**1. Roll-Up**

Summarizes data by moving to a higher level of aggregation.

Example: Daily sales to monthly sales.

**2. Drill-Down**

Moves from summarized data to more detailed data.

Example: Yearly sales to monthly sales.

**3. Slice**

Selects a single value for one dimension.

Example: Sales for the year 2026.

**4. Dice**

Selects a sub-cube using multiple dimension values or ranges.

Example: Sales for Bihar and Jharkhand during 2025–2026.

**5. Pivot (Rotate)**

Changes the orientation of a multidimensional data view.

### OLTP vs OLAP

| OLTP | OLAP |
|---|---|
| Online Transaction Processing | Online Analytical Processing |
| Manages routine transactions | Performs data analysis |
| Operational database | Analytical database |
| Current and detailed data | Historical and summarized data |
| Simple and short queries | Complex analytical queries |
| Frequent insert, update and delete | Mostly read-intensive |
| Fast transaction processing | Fast analytical query processing |
| Many concurrent users | Usually fewer analytical users |
| Commonly uses normalized schemas | Often uses dimensional schemas |
| Example: Banking transaction | Example: Banking trend analysis |

**Exam Point:** OLTP is used for day-to-day transactions, whereas OLAP is used for analysis and decision-making.

---

## 11. Types of Database

Databases can be classified in different ways based on their data model, architecture and distribution.

### 11.1 Hierarchical Database

A hierarchical database organizes data in a tree-like structure.

It follows a parent-child relationship.

Each child record generally has one parent in the basic hierarchical model.

### Structure

```text
              College
                 |
        -------------------
        |                 |
     Science           Commerce
        |                 |
    ---------          ---------
    |       |          |       |
  Student Student    Student Student
```

### Characteristics

1. Uses a tree structure.
2. Supports one-to-many relationships naturally.
3. A child generally has one parent.
4. Data is accessed through predefined paths.
5. Less flexible for complex relationships.

**Example:** IBM Information Management System (IMS).

### 11.2 Network Database

A network database organizes data as a graph-like structure.

A record can have multiple parent records.

It supports many-to-many relationships.

### Structure

```text
       Student A       Student B
           \             /
            \           /
              Course X
            /           \
           /             \
       Student C       Course Y
```

### Characteristics

1. Uses graph-like relationships.
2. Supports multiple parent-child relationships.
3. Supports many-to-many relationships.
4. More flexible than the basic hierarchical model.
5. Navigation is often based on predefined links or paths.

**Example:** Integrated Data Store (IDS).

### 11.3 Relational Database

A relational database stores data in the form of tables, also called relations.

It was proposed by **E. F. Codd in 1970**.

### Example

**STUDENT Table**

| Student_ID | Name | Course |
|---|---|---|
| 101 | Dheeraj | B.Tech |
| 102 | Rahul | BCA |
| 103 | Aman | MCA |

### Characteristics

1. Stores data in tables.
2. Uses rows and columns.
3. Uses keys to identify and relate records.
4. Supports SQL.
5. Supports integrity constraints.
6. Supports relational operations.
7. Reduces redundancy through normalization.

### Important Terms

| Term | Meaning |
|---|---|
| Relation | Table |
| Tuple | Row |
| Attribute | Column |
| Domain | Set of permitted values |
| Degree | Number of attributes |
| Cardinality | Number of tuples |
| Primary Key | Uniquely identifies a tuple |
| Foreign Key | Refers to a candidate key, usually a primary key, in another or the same relation |

### 11.4 Object-Oriented Database

An object-oriented database stores data in the form of objects.

It combines database capabilities with object-oriented programming concepts.

### Characteristics

1. Stores objects.
2. Supports classes and objects.
3. Supports inheritance.
4. Supports encapsulation.
5. Can store complex data types.
6. Supports object identity.

### Example

An object representing a student:

```text
Student Object
-----------------------
Student_ID = 101
Name = Dheeraj
Course = B.Tech

Methods:
display()
calculateMarks()
```

### Comparison of Database Models

| Hierarchical | Network | Relational | Object-Oriented |
|---|---|---|---|
| Tree structure | Graph structure | Tables | Objects |
| Parent-child relationship | Multiple relationships | Rows and columns | Classes and objects |
| Child generally has one parent | Child can have multiple parents | Uses keys | Uses object identity |
| One-to-many naturally | Many-to-many supported | Relationships through keys | Object references |
| Example: IMS | Example: IDS | Example: MySQL | Example: ObjectDB |

---

## 12. Other Types of Databases

### 12.1 Centralized Database

A centralized database is stored and managed at a single central location.

**Features:**
- Centralized control.
- Easier centralized administration.
- Users access the central database through a network.
- Central site failure can affect availability.

### 12.2 Distributed Database

A distributed database is a logically related collection of data distributed across multiple physical locations.

**Features:**
- Data stored at multiple locations.
- Sites communicate through a network.
- Supports distributed processing.
- Can improve availability and local access.
- Requires distributed transaction and consistency management.

### 12.3 Cloud Database

A cloud database is hosted on cloud infrastructure and accessed through network services.

Examples:
- Amazon RDS
- Azure SQL Database
- Google Cloud SQL

### 12.4 NoSQL Database

NoSQL databases are designed for data models and workloads beyond the traditional relational model.

Common categories:

| Type | Description | Example |
|---|---|---|
| Key-Value | Stores key-value pairs | Redis |
| Document | Stores document-like records | MongoDB |
| Column-Family | Stores data in column families | Cassandra |
| Graph | Stores nodes and relationships | Neo4j |

### SQL vs NoSQL

| SQL Database | NoSQL Database |
|---|---|
| Commonly relational | Non-relational or multi-model |
| Uses tables | Uses different data models |
| Uses SQL | Query methods vary by system |
| Often uses predefined schemas | Often supports flexible schemas |
| Commonly supports joins | Join support varies |
| Example: MySQL | Example: MongoDB |

---

## 13. Database Administrator (DBA)

DBA stands for Database Administrator.

A DBA is responsible for managing, maintaining, securing and monitoring database systems.

### Responsibilities of DBA

1. Database Installation: Installs and configures DBMS software.
2. Database Design: Helps design database structures.
3. User Management: Creates and manages database users.
4. Security Management: Controls database access.
5. Backup: Takes regular database backups.
6. Recovery: Restores databases after failures.
7. Performance Tuning: Improves database performance.
8. Storage Management: Manages database storage.
9. Integrity Management: Ensures data integrity.
10. Concurrency Management: Helps manage concurrent database operations.
11. Monitoring: Monitors database health and availability.
12. Maintenance: Applies patches and performs upgrades.

### Types of DBA

**1. System DBA**

Responsible for DBMS installation, configuration and maintenance.

**2. Database Architect**

Designs database structures and data models.

**3. Application DBA**

Supports databases used by specific applications.

**4. Performance DBA**

Focuses on query optimization and database performance.

**5. Security DBA**

Focuses on database security and access control.

### DBA vs Database Designer

| DBA | Database Designer |
|---|---|
| Manages database operations | Designs database structure |
| Handles security and backup | Defines entities and relationships |
| Monitors performance | Defines schema and constraints |
| Maintains database availability | Focuses on data organization |

---

## 14. DBMS Architecture

DBMS architecture describes how users, applications and database components interact.

Based on the number of application and database tiers, common architectures are:

1. One-Tier Architecture
2. Two-Tier Architecture
3. Three-Tier Architecture

### 14.1 One-Tier Architecture

In one-tier architecture, the user directly interacts with the DBMS and database in the same environment.

### Diagram

```text
       User
         |
         v
    Application
         |
         v
        DBMS
         |
         v
      Database
```

### Features

1. All components are commonly present on one system.
2. Direct database access.
3. Simple architecture.
4. Common in local development and standalone applications.

### 14.2 Two-Tier Architecture

In two-tier architecture, the client application communicates directly with the database server.

### Diagram

```text
       Client
    Application
         |
         | Request
         v
     Database
       Server
         |
         v
      Database
```

### Features

1. Client communicates directly with database server.
2. Uses client-server architecture.
3. Business logic may be present in the client.
4. Commonly uses database connectivity interfaces such as JDBC or ODBC.

### 14.3 Three-Tier Architecture

Three-tier architecture divides the system into three separate layers:

1. Presentation Layer
2. Application Layer
3. Database Layer

### Diagram

```text
       Client
    Presentation
         |
         v
   Application Server
    Business Logic
         |
         v
    Database Server
         |
         v
       Database
```

### 1. Presentation Layer

Provides the user interface.

Example: Web browser or mobile application.

### 2. Application Layer

Processes business logic and user requests.

Example: Application server.

### 3. Database Layer

Stores and manages data.

Example: MySQL or Oracle Database.

### Advantages of Three-Tier Architecture

- Better security.
- Easier maintenance.
- Improved scalability.
- Separation of responsibilities.
- Centralized business logic.
- Easier application updates.

### One-Tier vs Two-Tier vs Three-Tier

| One-Tier | Two-Tier | Three-Tier |
|---|---|---|
| All components in one environment | Client and database server | Client, application server and database server |
| Direct local interaction | Client directly accesses database | Client accesses database through application layer |
| Simple architecture | Client-server architecture | Multi-layer architecture |
| Suitable for standalone systems | Suitable for smaller client-server systems | Suitable for scalable web applications |

**Exam Point:** In three-tier architecture, the application server acts as an intermediary between the client and database server.

---

## 15. Three-Schema Architecture

The three-schema architecture is also called the ANSI/SPARC three-level architecture.

It separates the database into three levels to provide data abstraction and data independence.

### Three Levels

1. External Level
2. Conceptual Level
3. Internal Level

### Architecture Diagram

```text
             Users
               |
      -------------------
      |        |        |
   View 1    View 2   View 3
      |        |        |
      -------------------
               |
        External Level
               |
        External-Conceptual
             Mapping
               |
        Conceptual Level
               |
        Conceptual-Internal
             Mapping
               |
          Internal Level
               |
               v
        Physical Database
```

### 15.1 External Schema

The external schema defines the database view for individual users or user groups.

Features:
- Multiple external schemas can exist.
- Each user sees only the required data.
- Supports customized views.
- Helps provide security.

### 15.2 Conceptual Schema

The conceptual schema describes the complete logical structure of the database.

Features:
- Describes entities and relationships.
- Defines attributes and constraints.
- Hides physical storage details.
- Usually one conceptual schema exists for a database.

### 15.3 Internal Schema

The internal schema describes the physical storage structure.

Features:
- Describes file organization.
- Defines storage structures.
- Specifies indexes and access paths.
- Deals with physical data storage.

### Comparison

| External Schema | Conceptual Schema | Internal Schema |
|---|---|---|
| User view | Logical database structure | Physical database structure |
| Highest level | Middle level | Lowest level |
| Multiple external schemas | Usually one conceptual schema | Usually one internal schema |
| Focuses on individual users | Focuses on complete database | Focuses on storage |
| Hides unrelated data | Hides physical details | Describes physical details |

### Schema Mapping

Schema mapping connects the different levels of database architecture.

**1. External-Conceptual Mapping**

Connects an external schema to the conceptual schema.

**2. Conceptual-Internal Mapping**

Connects the conceptual schema to the internal schema.

These mappings help provide data independence.

---

## 16. Data Models

A data model describes how data is structured, organized, related and constrained in a database.

It provides a conceptual way to represent database information.

### Types of Data Models

1. Hierarchical Data Model
2. Network Data Model
3. Relational Data Model
4. Entity-Relationship Data Model
5. Object-Oriented Data Model
6. Object-Relational Data Model

### 16.1 Hierarchical Data Model

- Organizes data in a tree structure.
- Uses parent-child relationships.
- A child generally has one parent in the basic model.
- Naturally supports one-to-many relationships.

### 16.2 Network Data Model

- Organizes data using graph-like links.
- A record can have multiple parents.
- Supports many-to-many relationships.
- Uses navigational access.

### 16.3 Relational Data Model

The relational data model was proposed by E. F. Codd in 1970.

It represents data using relations (tables).

### Example

**EMPLOYEE Table**

| Emp_ID | Emp_Name | Department |
|---|---|---|
| 1 | Dheeraj | IT |
| 2 | Rahul | HR |
| 3 | Aman | Finance |

Important concepts:
- Relation: Table
- Tuple: Row
- Attribute: Column
- Domain: Allowed values of an attribute
- Primary Key: Unique identifier of a row
- Foreign Key: Attribute or set of attributes referencing a candidate key

### 16.4 Entity-Relationship Data Model

The ER model represents real-world objects using entities, attributes and relationships.

Example:

```text
+-----------+          +-----------+
|  STUDENT  |----------|  COURSE   |
+-----------+          +-----------+
| Student_ID|          | Course_ID |
| Name      |          | Course_Name|
+-----------+          +-----------+
```

This model is commonly used during conceptual database design.

### 16.5 Object-Oriented Data Model

It represents data as objects containing attributes and methods.

It supports:
- Object identity
- Classes
- Encapsulation
- Inheritance
- Complex objects

### 16.6 Object-Relational Data Model

It combines relational database concepts with selected object-oriented features.

It may support:
- User-defined types
- Complex data types
- Inheritance-like features
- Methods associated with types

### Comparison of Data Models

| Model | Structure | Main Feature |
|---|---|---|
| Hierarchical | Tree | Parent-child relationship |
| Network | Graph | Multiple parent relationships |
| Relational | Tables | Rows and columns |
| ER | Entities and relationships | Conceptual database design |
| Object-Oriented | Objects | Classes and object identity |
| Object-Relational | Tables with object features | Combines relational and object features |

---

## 17. Important DBMS Terminology

| Term | Meaning |
|---|---|
| Database | Organized collection of related data |
| DBMS | Software to manage databases |
| RDBMS | Relational Database Management System |
| Relation | Table |
| Tuple | Row |
| Attribute | Column |
| Domain | Set of permitted values |
| Schema | Database structure |
| Instance | Actual data at a particular time |
| Metadata | Data about data |
| Data Dictionary | Repository of metadata |
| DBA | Database Administrator |
| Data Redundancy | Unnecessary duplication of data |
| Data Inconsistency | Conflicting values for the same fact |
| Data Independence | Ability to change a schema level without affecting the next higher level |
| Data Abstraction | Hiding unnecessary details |
| OLTP | Online Transaction Processing |
| OLAP | Online Analytical Processing |

---

## 18. Metadata and Data Dictionary

### Metadata

Metadata means data about data.

It describes the structure and properties of database objects.

Examples:
- Table names
- Column names
- Data types
- Constraints
- Index definitions
- User privileges

### Data Dictionary

A data dictionary is a repository containing metadata about the database.

It may store:
- Table definitions.
- Column information.
- Constraints.
- Relationships.
- Index information.
- User permissions.

### Metadata vs Data

| Data | Metadata |
|---|---|
| Actual stored values | Information describing stored values |
| Example: Student name is Dheeraj | Example: Name column is VARCHAR(50) |
| Represents business information | Represents database structure and properties |

**Exam Point:** A data dictionary stores metadata.

---

## 19. Important Comparisons for BPSC TRE

### DBMS vs RDBMS

| DBMS | RDBMS |
|---|---|
| General database management system | Relational database management system |
| May use different data models | Uses relational data model |
| Does not necessarily use tables | Organizes data in relations |
| Relationships depend on the data model | Relationships commonly use keys |
| Examples vary by model | MySQL, PostgreSQL, Oracle |

### Data Independence vs Data Abstraction

| Data Independence | Data Abstraction |
|---|---|
| Ability to change schema at one level without affecting higher levels | Hides unnecessary implementation details |
| Focuses on reducing dependency | Focuses on simplifying database interaction |
| Physical and logical types | Physical, logical and view levels |

### Centralized vs Distributed Database

| Centralized Database | Distributed Database |
|---|---|
| Data managed at a central location | Data distributed across multiple locations |
| Central administration | Distributed administration |
| Central site can become a single point of failure | Can provide better availability if properly designed |
| Easier centralized control | More complex coordination |

---

## 20. Important One-Liners for BPSC TRE 4.0

1. DBMS stands for Database Management System.
2. A database is an organized collection of related data.
3. DBMS is used to create, store, retrieve and manage data.
4. Data refers to raw facts and figures.
5. Information is processed and meaningful data.
6. Data redundancy means unnecessary duplication of data.
7. Data inconsistency means conflicting values for the same fact.
8. Traditional file systems may suffer from data redundancy.
9. DBMS supports data security.
10. DBMS supports backup and recovery.
11. DBMS supports concurrency control.
12. DBMS provides data independence.
13. Physical view describes how data is stored.
14. Logical view describes what data is stored.
15. External view describes user-specific data views.
16. Data abstraction hides unnecessary details.
17. The external level is the highest abstraction level.
18. The internal level is the lowest abstraction level.
19. Physical data independence concerns the internal schema.
20. Logical data independence concerns the conceptual schema.
21. Physical data independence is generally easier to achieve.
22. Logical data independence is generally more difficult to achieve.
23. Schema represents database structure.
24. Instance represents actual database content at a particular time.
25. Schema is also called intension.
26. Instance is also called extension.
27. OLTP stands for Online Transaction Processing.
28. OLAP stands for Online Analytical Processing.
29. OLTP manages routine transactions.
30. OLAP performs complex data analysis.
31. OLTP is commonly used in banking transactions.
32. OLAP is commonly used in business intelligence.
33. OLAP supports roll-up and drill-down.
34. Slice and dice are OLAP operations.
35. Pivot changes the orientation of a multidimensional data view.
36. Hierarchical database uses a tree structure.
37. Network database uses a graph-like structure.
38. Relational database stores data in tables.
39. Object-oriented database stores data as objects.
40. The relational model was proposed by E. F. Codd.
41. E. F. Codd proposed the relational model in 1970.
42. A relation is a table.
43. A tuple is a row.
44. An attribute is a column.
45. A domain is a set of permitted values.
46. DBA stands for Database Administrator.
47. DBA manages database security and backup.
48. One-tier architecture keeps components in one environment.
49. Two-tier architecture uses client and database server.
50. Three-tier architecture uses presentation, application and database layers.
51. The application layer handles business logic in three-tier architecture.
52. ANSI/SPARC architecture has three schema levels.
53. The three schema levels are external, conceptual and internal.
54. Multiple external schemas can exist.
55. The conceptual schema describes the complete logical database structure.
56. The internal schema describes physical storage.
57. External-conceptual mapping connects external and conceptual schemas.
58. Conceptual-internal mapping connects conceptual and internal schemas.
59. Metadata means data about data.
60. A data dictionary stores metadata.
61. A centralized database is managed at a central location.
62. A distributed database stores data across multiple locations.
63. NoSQL databases support multiple non-relational data models.
64. Redis is a key-value database.
65. MongoDB is a document-oriented database.
66. Cassandra is a wide-column database.
67. Neo4j is a graph database.
68. A relational database commonly uses SQL.
69. Data independence reduces application dependency on database structure.
70. Data abstraction simplifies database interaction.

---

## 21. Quick Revision Table

| Topic | Important Fact |
|---|---|
| Data | Raw facts and figures |
| Information | Processed meaningful data |
| Database | Organized collection of related data |
| DBMS | Software to manage databases |
| File System Problem | Redundancy and inconsistency |
| Physical View | How data is stored |
| Logical View | What data is stored |
| External View | User-specific view |
| Physical Data Independence | Change internal schema |
| Logical Data Independence | Change conceptual schema |
| Schema | Database structure |
| Instance | Actual database content |
| OLTP | Routine transactions |
| OLAP | Analytical processing |
| Hierarchical Model | Tree structure |
| Network Model | Graph structure |
| Relational Model | Tables |
| Object-Oriented Model | Objects |
| DBA | Database administration |
| One-Tier | Single environment |
| Two-Tier | Client and database server |
| Three-Tier | Presentation, application and database |
| ANSI/SPARC | Three-schema architecture |
| Metadata | Data about data |
| Data Dictionary | Stores metadata |

---

## 22. Most Important Topics for BPSC TRE 4.0

Give special attention to the following topics:

1. Data vs Information.
2. DBMS vs File System.
3. Advantages and disadvantages of DBMS.
4. Three views of database.
5. Data abstraction.
6. Physical and logical data independence.
7. Schema vs Instance.
8. OLTP vs OLAP.
9. OLAP operations: Roll-Up, Drill-Down, Slice, Dice and Pivot.
10. Types of databases.
11. DBA and its responsibilities.
12. One-tier, two-tier and three-tier architecture.
13. ANSI/SPARC three-schema architecture.
14. External, conceptual and internal schemas.
15. Hierarchical, network, relational and object-oriented data models.
16. Relation, tuple, attribute, degree and cardinality.
17. Metadata and data dictionary.
18. Centralized, distributed and NoSQL databases.

---

**The Dheeraj Academy | Learn Concepts. Build Confidence. Achieve Excellence.**
