**The Dheeraj Academy | DBMS | BPSC TRE 4.0**

# Chapter-2: Entity Relationship (ER) Diagram

## 1. Introduction to ER Model

The Entity Relationship (ER) Model is a high-level conceptual data model used to design a database.

It represents:
- Entities
- Attributes
- Relationships
- Constraints

The ER model was proposed by **Peter Chen in 1976**.

It is mainly used during the database design phase.

### Example

Consider a college database:

- Student is an entity.
- Teacher is an entity.
- Student_Name is an attribute.
- Enrolls is a relationship between Student and Course.

---

## 2. Entity

An entity is a real-world object or thing that can be uniquely identified.

### Examples

- Student
- Teacher
- Employee
- Department
- Book
- Customer

### Entity Set

A collection of similar types of entities is called an Entity Set.

Example:

All students in a college form the Student Entity Set.

### Types of Entities

| Strong Entity | Weak Entity |
|---|---|
| Has its own primary key. | Does not have a complete primary key of its own. |
| Exists independently. | Depends on a strong entity. |
| Represented by a single rectangle. | Represented by a double rectangle. |
| Example: Employee | Example: Dependent |

---

## 3. Attributes

An attribute is a property or characteristic of an entity.

Example:

A Student entity may have the following attributes:

- Student_ID
- Name
- Age
- Address
- Phone_Number

### Types of Attributes

#### 3.1 Simple Attribute

An attribute that cannot be divided into smaller meaningful parts.

Examples:
- Age
- Gender
- Salary

#### 3.2 Composite Attribute

An attribute that can be divided into smaller sub-attributes.

Example:

Address can be divided into:

- House_Number
- Street
- City
- State
- PIN_Code

```text
             Address
          /     |      \
       Street  City    State
```

#### 3.3 Single-Valued Attribute

An attribute that contains only one value for each entity.

Examples:
- Date_of_Birth
- Employee_ID

#### 3.4 Multi-Valued Attribute

An attribute that can contain multiple values for one entity.

Examples:
- Phone_Number
- Email_ID
- Skills

**ER notation:** Double oval.

#### 3.5 Derived Attribute

An attribute whose value can be calculated from another attribute.

Example:

Age can be calculated using Date_of_Birth.

**ER notation:** Dashed oval.

#### 3.6 Stored Attribute

An attribute whose value is physically stored in the database.

Example: Date_of_Birth.

A derived attribute may be calculated from a stored attribute.

#### 3.7 Key Attribute

An attribute that uniquely identifies an entity.

Example: Student_ID.

**ER notation:** Underlined attribute name.

#### 3.8 Null Attribute

An attribute that may have no value for some entities.

Example: Middle_Name.

### Attribute Notations

| Attribute Type | ER Notation |
|---|---|
| Simple Attribute | Single oval |
| Composite Attribute | Oval connected to sub-attribute ovals |
| Single-Valued Attribute | Single oval |
| Multi-Valued Attribute | Double oval |
| Derived Attribute | Dashed oval |
| Key Attribute | Underlined name |

---

## 4. Relationship

A relationship represents an association between two or more entities.

Example:

A Student enrolls in a Course.

Here:
- Student = Entity
- Course = Entity
- Enrolls = Relationship

### Relationship Set

A collection of similar relationships is called a Relationship Set.

### Relationship Notation

A relationship is represented by a diamond in an ER diagram.

```text
+-----------+       ◇ Enrolls ◇       +----------+
|  Student  |-------------------------|  Course  |
+-----------+                         +----------+
```

### Relationship Attributes

A relationship may also have its own attributes.

Example:

Student enrolls in Course.

The Enrolls relationship may have:
- Enrollment_Date
- Grade
- Semester

---

## 5. Degree of Relationship

The degree of a relationship represents the number of entity types participating in a relationship.

### 5.1 Unary Relationship

A relationship involving only one entity type.

Also called a Recursive Relationship.

Example: An Employee supervises another Employee.

```text
       +----------+
       | Employee |
       +----------+
            |
        Supervises
            |
       +----------+
       | Employee |
       +----------+
```

### 5.2 Binary Relationship

A relationship involving two entity types.

Example: Student enrolls in Course.

```text
+---------+       Enrolls       +--------+
| Student |---------------------| Course |
+---------+                     +--------+
```

### 5.3 Ternary Relationship

A relationship involving three entity types.

Example: Supplier supplies a Part to a Project.

```text
          +----------+
          | Supplier |
          +----------+
                \
                 \
              Supplies
               /    \
              /      \
      +------+        +---------+
      | Part |        | Project |
      +------+        +---------+
```

### 5.4 N-ary Relationship

A relationship involving N entity types.

### Important Comparison

| Relationship | Degree | Example |
|---|---:|---|
| Unary | 1 | Employee supervises Employee |
| Binary | 2 | Student enrolls in Course |
| Ternary | 3 | Supplier supplies Part to Project |
| N-ary | N | Relationship among N entities |

**Important:** Binary relationships are the most commonly used relationships in ER diagrams.

---

## 6. Cardinality Constraints

Cardinality specifies the maximum number of entities that can participate in a relationship.

There are four major types.

### 6.1 One-to-One (1:1)

One entity of A is associated with at most one entity of B, and vice versa.

Example:

One Person has one Passport.

```text
+--------+       1 : 1       +----------+
| Person |------------------| Passport |
+--------+                  +----------+
```

### 6.2 One-to-Many (1:N)

One entity of A can be associated with many entities of B.

Example:

One Department has many Employees.

```text
+------------+       1 : N       +----------+
| Department |------------------| Employee |
+------------+                  +----------+
```

### 6.3 Many-to-One (N:1)

Many entities of A can be associated with one entity of B.

Example:

Many Employees work in one Department.

```text
+----------+       N : 1       +------------+
| Employee |------------------| Department |
+----------+                  +------------+
```

### 6.4 Many-to-Many (M:N)

Many entities of A can be associated with many entities of B.

Example:

Many Students can enroll in many Courses.

```text
+---------+       M : N       +--------+
| Student |------------------| Course |
+---------+                  +--------+
```

### Cardinality Summary

| Type | Meaning | Example |
|---|---|---|
| 1:1 | One-to-One | Person–Passport |
| 1:N | One-to-Many | Department–Employee |
| N:1 | Many-to-One | Employee–Department |
| M:N | Many-to-Many | Student–Course |

**Exam Point:** A many-to-many relationship is generally converted into a separate relation when mapping an ER model to a relational model.

---

## 7. Participation Constraints

Participation constraints specify whether all or only some entities must participate in a relationship.

There are two types.

### 7.1 Total Participation

Every entity in an entity set must participate in the relationship.

- Represented by a double line.
- Also called Mandatory Participation.

Example:

Every Dependent must be associated with an Employee.

```text
+----------+  ═════════  ◇ Has ◇
| Employee |
+----------+
```

### 7.2 Partial Participation

Only some entities participate in a relationship.

- Represented by a single line.
- Also called Optional Participation.

Example:

An Employee may or may not manage a Department.

### Total vs Partial Participation

| Total Participation | Partial Participation |
|---|---|
| Every entity participates. | Some entities may not participate. |
| Mandatory. | Optional. |
| Double line. | Single line. |
| Example: Every dependent belongs to an employee. | Example: Some employees manage departments. |

**Important:** Cardinality represents the maximum participation, whereas participation constraints represent the minimum participation requirement.

---

## 8. Mapping Constraints

Mapping constraints specify how entities are associated with one another through a relationship.

They are commonly represented using cardinality ratios:

- 1:1
- 1:N
- N:1
- M:N

Example:

In a Department–Employee relationship:
- One Department can have many Employees.
- Each Employee belongs to one Department.

This is a 1:N relationship.

**Note:** Cardinality constraints and mapping constraints are closely related terms in ER modeling.

---

## 9. Weak Entity Set

A weak entity is an entity that cannot be uniquely identified by its own attributes alone.

It depends on a strong entity for identification.

### Characteristics

1. It does not have a complete primary key of its own.
2. It depends on a strong entity.
3. It has a partial key (discriminator).
4. It has total participation in its identifying relationship.
5. It is represented by a double rectangle.
6. Its identifying relationship is represented by a double diamond.

### Example

Consider Employee and Dependent.

An Employee can have multiple Dependents.

Dependent may have:
- Dependent_Name
- Age
- Relationship

Dependent_Name alone may not be unique across all employees.

The combination of Employee_ID and Dependent_Name can identify a dependent.

```text
+------------+       ╔══════════════╗       ╔═══════════╗
|  Employee  |=======║  Has         ║=======║ Dependent ║
+------------+       ╚══════════════╝       ╚═══════════╝
```

### Strong Entity vs Weak Entity

| Strong Entity | Weak Entity |
|---|---|
| Independent existence. | Existence depends on strong entity. |
| Has its own primary key. | Has a partial key. |
| Single rectangle. | Double rectangle. |
| Normal diamond relationship. | Identifying relationship uses double diamond. |
| Example: Employee | Example: Dependent |

**Important Terms:**

- Owner Entity: Strong entity on which the weak entity depends.
- Identifying Relationship: Relationship connecting weak and strong entities.
- Partial Key: Attribute that distinguishes weak entities belonging to the same owner entity.

---

## 10. ER Diagram Symbols

| Symbol | Meaning |
|---|---|
| Rectangle | Strong Entity |
| Double Rectangle | Weak Entity |
| Oval | Attribute |
| Underlined Attribute | Key Attribute |
| Double Oval | Multi-Valued Attribute |
| Dashed Oval | Derived Attribute |
| Diamond | Relationship |
| Double Diamond | Identifying Relationship |
| Single Line | Partial Participation |
| Double Line | Total Participation |

---

## 11. Conversion of ER Diagram into Relational Model

ER-to-relational mapping is the process of converting an ER diagram into relational tables.

### Rule 1: Strong Entity

Create a separate relation for each strong entity.

Example:

Entity: Student

Attributes:
- Student_ID
- Name
- Age

Relation:

```sql
STUDENT(Student_ID, Name, Age)
```

Student_ID becomes the Primary Key.

### Rule 2: Weak Entity

Create a separate relation for the weak entity.

Include:
- Attributes of the weak entity.
- Primary key of the owner entity as a foreign key.
- Partial key of the weak entity.

Example:

```sql
EMPLOYEE(Employee_ID, Name)

DEPENDENT(Employee_ID, Dependent_Name, Age)
```

Primary Key of DEPENDENT:

```text
(Employee_ID, Dependent_Name)
```

Employee_ID is also a Foreign Key referencing EMPLOYEE.

### Rule 3: One-to-One Relationship (1:1)

Add the primary key of one entity as a foreign key in the other entity.

Prefer placing the foreign key in the relation having total participation.

Example:

```sql
PERSON(Person_ID, Name)

PASSPORT(Passport_ID, Person_ID)
```

Person_ID in PASSPORT can be declared UNIQUE to enforce the 1:1 relationship.

### Rule 4: One-to-Many Relationship (1:N)

Add the primary key of the one-side entity as a foreign key in the many-side entity.

Example:

One Department has many Employees.

```sql
DEPARTMENT(Dept_ID, Dept_Name)

EMPLOYEE(Emp_ID, Name, Dept_ID)
```

Dept_ID in EMPLOYEE is a Foreign Key.

### Rule 5: Many-to-Many Relationship (M:N)

Create a new relation for the relationship.

Include the primary keys of both participating entities as foreign keys.

Example:

Student enrolls in Course.

```sql
STUDENT(Student_ID, Name)

COURSE(Course_ID, Course_Name)

ENROLLMENT(Student_ID, Course_ID, Grade)
```

Primary Key of ENROLLMENT:

```text
(Student_ID, Course_ID)
```

Both Student_ID and Course_ID are Foreign Keys.

### Rule 6: Multi-Valued Attribute

Create a separate relation for each multi-valued attribute.

Example:

Student has multiple phone numbers.

```sql
STUDENT(Student_ID, Name)

STUDENT_PHONE(Student_ID, Phone_Number)
```

Primary Key of STUDENT_PHONE:

```text
(Student_ID, Phone_Number)
```

### Rule 7: Composite Attribute

Store only the component attributes in the relational table.

Example:

Address = Street + City + State.

```sql
STUDENT(Student_ID, Name, Street, City, State)
```

### Rule 8: Derived Attribute

Generally, a derived attribute is not stored in the relation if it can be calculated from other stored attributes.

Example:

Age can be calculated using Date_of_Birth.

```sql
STUDENT(Student_ID, Name, Date_of_Birth)
```

Age can be calculated when required.

### ER-to-Relational Mapping Summary

| ER Component | Relational Mapping |
|---|---|
| Strong Entity | Create a table |
| Weak Entity | Create a table with owner key |
| 1:1 Relationship | Add foreign key to one table |
| 1:N Relationship | Add foreign key on N-side |
| M:N Relationship | Create a separate table |
| Multi-Valued Attribute | Create a separate table |
| Composite Attribute | Store component attributes |
| Derived Attribute | Usually calculated when needed |

---

## 12. Generalization

Generalization is a bottom-up approach in which two or more lower-level entity sets are combined into a higher-level entity set based on their common properties.

Example:

Car and Bike can be generalized into Vehicle.

```text
       +----------+
       | Vehicle  |
       +----------+
             |
       -------------
       |           |
    +------+    +------+
    | Car  |    | Bike |
    +------+    +------+
```

Common attributes of Car and Bike are placed in Vehicle.

### Important Points

- Bottom-up approach.
- Combines multiple entity types.
- Identifies common features.
- Reduces redundancy.

---

## 13. Specialization

Specialization is a top-down approach in which a higher-level entity set is divided into lower-level entity sets based on distinguishing characteristics.

Example:

Employee can be specialized into Manager and Engineer.

```text
        +----------+
        | Employee |
        +----------+
              |
        -------------
        |           |
   +---------+  +----------+
   | Manager |  | Engineer |
   +---------+  +----------+
```

### Important Points

- Top-down approach.
- Divides a higher-level entity.
- Subclasses inherit attributes of the superclass.
- Represents an IS-A relationship.

### Generalization vs Specialization

| Generalization | Specialization |
|---|---|
| Bottom-up approach. | Top-down approach. |
| Combines lower-level entities. | Divides a higher-level entity. |
| Identifies common features. | Identifies distinguishing features. |
| Car + Bike → Vehicle. | Employee → Manager + Engineer. |

**Exam Trick:** Generalization = Combining; Specialization = Dividing.

---

## 14. Inheritance in ER Model

Inheritance means that a lower-level entity set inherits the attributes and relationships of its higher-level entity set.

Example:

Employee has:
- Employee_ID
- Name
- Salary

Manager inherits these attributes and may have an additional attribute:

- Bonus

Thus, Manager has Employee's attributes along with its own attributes.

### Important Terms

- Superclass: Higher-level entity set.
- Subclass: Lower-level entity set.
- Inheritance: Subclass inherits superclass properties.

---

## 15. Constraints on Specialization and Generalization

Two important constraints are:

### 15.1 Disjoint Constraint

An entity can belong to only one subclass.

Example:

An employee can be either a Permanent Employee or a Contract Employee, but not both.

### 15.2 Overlapping Constraint

An entity can belong to more than one subclass.

Example:

An employee may be both a Manager and a Project Leader.

### 15.3 Total Specialization

Every entity in the superclass must belong to at least one subclass.

Represented by a double line between superclass and specialization circle in common EER notation.

### 15.4 Partial Specialization

Some entities in the superclass may not belong to any subclass.

Represented by a single line.

### Summary

| Constraint | Meaning |
|---|---|
| Disjoint | Entity belongs to only one subclass |
| Overlapping | Entity may belong to multiple subclasses |
| Total | Every superclass entity must belong to a subclass |
| Partial | Some superclass entities may belong to no subclass |

---

## 16. Aggregation

Aggregation is an abstraction mechanism in which a relationship set is treated as a higher-level entity so that it can participate in another relationship.

It is useful when a relationship itself needs to be related to another entity.

### Example

Consider:

- Employee works on Project.
- Manager monitors this work assignment.

Here, Manager monitors the relationship between Employee and Project, not just Employee or Project independently.

Aggregation treats the Works_On relationship as a higher-level object.

```text
+----------+       Works_On       +---------+
| Employee |---------------------| Project |
+----------+                     +---------+
       \                           /
        \_________________________/
                   |
             Aggregation
                   |
              Monitored_By
                   |
              +---------+
              | Manager |
              +---------+
```

### Important Points

- Aggregation is an abstraction concept.
- It treats a relationship as a higher-level entity.
- It helps represent relationships among relationships.
- It is used in Extended ER (EER) modeling.

---

## 17. Extended ER Model (EER)

The Extended Entity Relationship Model extends the basic ER model with additional concepts.

Important concepts include:

- Specialization
- Generalization
- Inheritance
- Aggregation
- Disjoint and overlapping constraints
- Total and partial specialization

The EER model is useful for representing complex database requirements.

---

## 18. Complete Example of ER Model

Consider a college database.

Entities:

1. Student
2. Course
3. Department

Attributes:

Student:
- Student_ID
- Name
- Age

Course:
- Course_ID
- Course_Name

Department:
- Dept_ID
- Dept_Name

Relationships:

- Student enrolls in Course.
- Department offers Course.

```text
+-----------+       M : N       +----------+
|  Student  |------------------|  Course  |
+-----------+     Enrolls       +----------+
| Student_ID|                   | Course_ID|
| Name      |                   | Name     |
| Age       |                   +----------+
                                  |
                                  | N : 1
                                  |
                            +------------+
                            | Department |
                            +------------+
                            | Dept_ID    |
                            | Dept_Name  |
                            +------------+
```

Possible relational schema:

```sql
STUDENT(Student_ID, Name, Age)

COURSE(Course_ID, Course_Name, Dept_ID)

DEPARTMENT(Dept_ID, Dept_Name)

ENROLLMENT(Student_ID, Course_ID)
```

Primary Keys:

- STUDENT: Student_ID
- COURSE: Course_ID
- DEPARTMENT: Dept_ID
- ENROLLMENT: (Student_ID, Course_ID)

Foreign Keys:

- COURSE.Dept_ID references DEPARTMENT.Dept_ID.
- ENROLLMENT.Student_ID references STUDENT.Student_ID.
- ENROLLMENT.Course_ID references COURSE.Course_ID.

---

# 19. Important Differences for BPSC TRE 4.0

### Entity vs Entity Set

| Entity | Entity Set |
|---|---|
| A single real-world object. | Collection of similar entities. |
| Example: Student with ID 101. | All students in a college. |

### Attribute vs Relationship

| Attribute | Relationship |
|---|---|
| Describes an entity. | Connects entities. |
| Example: Student_Name. | Example: Student enrolls in Course. |

### Cardinality vs Participation

| Cardinality | Participation |
|---|---|
| Specifies maximum number of associated entities. | Specifies whether participation is mandatory or optional. |
| 1:1, 1:N, M:N. | Total or Partial. |

### Generalization vs Aggregation

| Generalization | Aggregation |
|---|---|
| Combines lower-level entities. | Treats a relationship as a higher-level entity. |
| Bottom-up approach. | Abstraction mechanism. |
| Example: Car + Bike → Vehicle. | Manager monitors Employee-Project assignment. |

### Strong Entity vs Weak Entity

| Strong Entity | Weak Entity |
|---|---|
| Has its own primary key. | Has a partial key. |
| Independent. | Dependent on owner entity. |
| Single rectangle. | Double rectangle. |

---

# 20. Important One-Liners for BPSC TRE 4.0

1. ER Model was proposed by Peter Chen in 1976.
2. ER stands for Entity Relationship.
3. ER model is a conceptual data model.
4. Entity represents a real-world object.
5. Entity set is a collection of similar entities.
6. An attribute describes an entity.
7. A relationship represents an association among entities.
8. Rectangle represents a strong entity.
9. Double rectangle represents a weak entity.
10. Diamond represents a relationship.
11. Double diamond represents an identifying relationship.
12. Oval represents an attribute.
13. Double oval represents a multi-valued attribute.
14. Dashed oval represents a derived attribute.
15. Underlined attribute represents a key attribute.
16. Composite attributes can be divided into sub-attributes.
17. Simple attributes cannot be meaningfully divided.
18. A single-valued attribute has one value for an entity.
19. A multi-valued attribute may have multiple values.
20. Age is commonly used as an example of a derived attribute.
21. Date of Birth is commonly used as an example of a stored attribute.
22. Unary relationship involves one entity type.
23. Binary relationship involves two entity types.
24. Ternary relationship involves three entity types.
25. N-ary relationship involves N entity types.
26. Binary relationships are commonly used in ER diagrams.
27. 1:1 means One-to-One.
28. 1:N means One-to-Many.
29. N:1 means Many-to-One.
30. M:N means Many-to-Many.
31. Cardinality specifies the maximum number of relationship occurrences.
32. Participation specifies whether participation is mandatory or optional.
33. Total participation is represented by a double line.
34. Partial participation is represented by a single line.
35. Weak entities depend on strong entities.
36. A weak entity has a partial key.
37. The owner entity is a strong entity.
38. A weak entity has total participation in its identifying relationship.
39. A weak entity is identified using its partial key and owner entity key.
40. ER-to-relational mapping converts ER components into relations.
41. Each strong entity normally becomes a separate table.
42. A weak entity becomes a separate table containing the owner's primary key.
43. In a 1:N relationship, the foreign key is generally placed on the N-side.
44. An M:N relationship is converted into a separate relation.
45. A multi-valued attribute is converted into a separate relation.
46. Composite attributes are represented through their component attributes.
47. Derived attributes are generally calculated when needed.
48. Generalization is a bottom-up approach.
49. Specialization is a top-down approach.
50. Generalization combines entity types based on common properties.
51. Specialization divides an entity type into subclasses.
52. Subclasses inherit properties from their superclass.
53. Disjoint specialization allows membership in only one subclass.
54. Overlapping specialization allows membership in multiple subclasses.
55. Total specialization requires every superclass entity to belong to a subclass.
56. Partial specialization allows superclass entities to remain outside subclasses.
57. Aggregation treats a relationship as a higher-level entity.
58. Aggregation is used in Extended ER modeling.
59. EER stands for Enhanced Entity Relationship.
60. EER extends the basic ER model.

---

# 21. Quick Revision Table

| Topic | Important Point |
|---|---|
| ER Model | Conceptual database model |
| Proposed By | Peter Chen |
| Year | 1976 |
| Entity | Real-world object |
| Attribute | Property of entity |
| Relationship | Association between entities |
| Strong Entity | Has its own primary key |
| Weak Entity | Depends on strong entity |
| Composite Attribute | Divisible into sub-attributes |
| Multi-Valued Attribute | Multiple values |
| Derived Attribute | Calculated attribute |
| Unary Relationship | Degree 1 |
| Binary Relationship | Degree 2 |
| Ternary Relationship | Degree 3 |
| 1:1 | One-to-One |
| 1:N | One-to-Many |
| M:N | Many-to-Many |
| Total Participation | Double line |
| Partial Participation | Single line |
| Generalization | Bottom-up |
| Specialization | Top-down |
| Aggregation | Relationship treated as higher-level entity |
| Disjoint | Only one subclass |
| Overlapping | Multiple subclasses possible |

---

**The Dheeraj Academy | Learn • Practice • Succeed**
