**The Dheeraj Academy | DBMS | BPSC TRE 4.0**

# Chapter 5: Indexing

## 1. Introduction to Indexing

**Indexing** is a technique used in DBMS to improve the speed of data retrieval from a database table.

An index is a separate data structure that stores:
- Search key values.
- Pointers or references to corresponding records or blocks.

It works similarly to the index of a book. Instead of searching every page, we use the index to locate the required topic quickly.

### Example

Consider the following Student table:

| Roll No. | Name | City |
|---|---|---|
| 101 | Amit | Patna |
| 102 | Rahul | Delhi |
| 103 | Neha | Ranchi |
| 104 | Ravi | Patna |

Suppose we want to find the student whose Roll No. is 103.

**Without Indexing:**
- DBMS may need to scan records one by one.
- This is called a table scan or linear search.

**With Indexing:**

| Index Key | Record Pointer |
|---|---|
| 101 | Address of record 1 |
| 102 | Address of record 2 |
| 103 | Address of record 3 |
| 104 | Address of record 4 |

The DBMS can locate Roll No. 103 more efficiently using the index.

### Advantages of Indexing

1. Faster data retrieval.
2. Reduces disk I/O operations.
3. Improves search performance.
4. Helps in sorting and ordering data.
5. Supports efficient searching on indexed columns.

### Disadvantages of Indexing

1. Requires additional storage space.
2. Insert operations may become slower.
3. Delete operations may require index updates.
4. Update operations may require index maintenance.
5. Too many indexes can reduce write performance.

### Important Point

Indexing improves searching performance but requires additional storage and maintenance.

---

## 2. Indexing Terminology

| Term | Meaning |
|---|---|
| Search Key | Attribute used to search records |
| Index Entry | Search key and associated pointer |
| Index File | File containing index entries |
| Data Block | Block containing actual records |
| Pointer | Address or reference to a record/block |
| Indexing Field | Attribute on which an index is created |

**Note:** A search key does not necessarily have to be a primary key. It can be any attribute used for searching.

---

## 3. Types of Indexing

Indexing can be classified in different ways.

### Based on the Arrangement of Data

1. Primary Index
2. Clustered Index
3. Secondary Index

### Based on the Number of Index Entries

1. Dense Index
2. Sparse Index

### Other Indexing Techniques

1. Multilevel Indexing
2. Tree-Based Indexing
   - B-Tree
   - B+ Tree
3. Hash-Based Indexing

---

## 4. Primary Indexing

A **Primary Index** is an index created on the primary key of a file that is physically ordered according to that key.

### Characteristics

1. The data file is physically sorted on the primary key.
2. The primary key is unique.
3. It is generally a sparse index.
4. An index entry commonly contains the first key value of a data block and a pointer to that block.

### Example

Suppose a Student file is sorted by Roll No.

| Block | Roll No. |
|---|---|
| B1 | 101, 102, 103 |
| B2 | 104, 105, 106 |
| B3 | 107, 108, 109 |

Primary Index:

| Index Key | Block Pointer |
|---|---|
| 101 | B1 |
| 104 | B2 |
| 107 | B3 |

To find Roll No. 105:
1. Search the index.
2. Identify block B2.
3. Search inside B2.
4. Locate Roll No. 105.

### Important Points

- Primary index is created on the ordering primary key.
- It is generally sparse.
- It contains fewer entries than the number of records.
- Only one physical ordering of records is possible for a file at a time.

---

## 5. Clustered Indexing

A **Clustered Index** is an index created on an attribute according to which records are physically grouped or ordered in the data file.

The ordering field may contain duplicate values.

### Example

Consider an Employee table ordered by Department:

| Employee ID | Name | Department |
|---|---|---|
| 101 | Amit | HR |
| 102 | Rahul | HR |
| 103 | Neha | IT |
| 104 | Ravi | IT |
| 105 | Pooja | Sales |
| 106 | Mohan | Sales |

Clustered Index:

| Department | Block Pointer |
|---|---|
| HR | B1 |
| IT | B2 |
| Sales | B3 |

Each index entry points to the block containing the first record of that department group.

### Characteristics

1. Records having the same indexed value are stored together.
2. The ordering field may contain duplicate values.
3. It is generally sparse.
4. It is useful for retrieving groups of records.
5. It can improve range-based and group-based queries.

### Important Point

A clustered index is based on the physical organization of records, not necessarily on a unique key.

---

## 6. Secondary Indexing

A **Secondary Index** is an additional index created on an attribute that does not determine the physical ordering of the data file.

It is also known as a non-clustering index in traditional file organization terminology.

### Example

Consider an Employee table physically ordered by Employee ID.

| Employee ID | Name | City |
|---|---|---|
| 101 | Amit | Patna |
| 102 | Rahul | Delhi |
| 103 | Neha | Ranchi |
| 104 | Ravi | Patna |

Suppose we create an index on City.

| City | Record Pointer |
|---|---|
| Delhi | Record 2 |
| Patna | Record 1 |
| Patna | Record 4 |
| Ranchi | Record 3 |

The index helps to search employees by city without physically sorting the original file by City.

### Characteristics

1. It is created on a non-ordering attribute.
2. It may be created on a candidate key or a non-key attribute.
3. It is generally dense.
4. It requires additional storage.
5. Multiple secondary indexes may be created on a file.

### Important Point

A secondary index does not change the physical ordering of the data file.

---

## 7. Primary Index vs Clustered Index vs Secondary Index

| Basis | Primary Index | Clustered Index | Secondary Index |
|---|---|---|---|
| Indexed field | Primary key | Ordering non-key field | Non-ordering field |
| Physical ordering | Based on primary key | Based on clustering field | Not based on indexed field |
| Duplicate values | No | Possible | Possible |
| Traditional index type | Usually sparse | Usually sparse | Usually dense |
| Number | One ordering primary index | One ordering arrangement | Multiple possible |
| Purpose | Search by primary key | Search groups of records | Search using other attributes |

**Exam Note:** These terms are commonly used in traditional DBMS file organization. Modern DBMS products may use different terminology and index implementations.

---

## 8. Dense Indexing

A **Dense Index** contains an index entry for every search-key value or every record, depending on the index design.

In a traditional dense index, each record has a corresponding index entry.

### Example

Data File:

| Roll No. | Name |
|---|---|
| 101 | Amit |
| 102 | Rahul |
| 103 | Neha |
| 104 | Ravi |

Dense Index:

| Index Key | Record Pointer |
|---|---|
| 101 | R1 |
| 102 | R2 |
| 103 | R3 |
| 104 | R4 |

### Characteristics

1. Contains an entry for every record.
2. Faster record lookup in many cases.
3. Requires more storage space.
4. Index maintenance is more expensive.
5. Commonly used for secondary indexes.

---

## 9. Sparse Indexing

A **Sparse Index** contains index entries for only some search-key values, rather than every record.

In a common design, one entry is maintained for each data block.

### Example

Data File:

| Block | Roll No. |
|---|---|
| B1 | 101, 102, 103 |
| B2 | 104, 105, 106 |
| B3 | 107, 108, 109 |

Sparse Index:

| Index Key | Block Pointer |
|---|---|
| 101 | B1 |
| 104 | B2 |
| 107 | B3 |

To find Roll No. 105:
1. Find the largest index key not greater than 105.
2. The key is 104.
3. Go to block B2.
4. Search within B2.

### Characteristics

1. Contains fewer index entries.
2. Requires less storage space.
3. May require additional searching inside the data block.
4. Usually requires the data file to be ordered on the search key.
5. Commonly used for primary indexing.

---

## 10. Dense Index vs Sparse Index

| Basis | Dense Index | Sparse Index |
|---|---|---|
| Entries | Every record/key value | Selected key values |
| Storage | More | Less |
| Search | Usually faster to locate a record | Requires searching within a block |
| Maintenance | More | Less |
| Data ordering | Not always required | Generally required |
| Common usage | Secondary index | Primary index |

**Remember:**
- Dense = More entries.
- Sparse = Fewer entries.
- Primary index = Usually sparse.
- Secondary index = Usually dense.

---

## 11. Multilevel Indexing

**Multilevel Indexing** is a technique in which an index is created on another index to reduce the time required to search a large index file.

When a single-level index becomes too large to fit into one disk block, multiple levels of indexing can be used.

### Structure

```text
             Level 2 Index
           +----------------+
           |       100      |
           +----------------+
             /          \
            /            \
           v              v

      Level 1 Index    Level 1 Index
      +-----------+    +-----------+
      | 10 | 20   |    | 30 | 40   |
      +-----------+    +-----------+
        /     \          /     \
       v       v        v       v

      Data    Data     Data    Data
      Block   Block    Block   Block
```

### Working

1. Search starts from the top-level index.
2. The pointer leads to the appropriate lower-level index.
3. Continue until the required data block is located.
4. Search the actual record inside that block.

### Advantages

1. Reduces disk I/O.
2. Improves searching efficiency.
3. Supports large database files.
4. Reduces the number of index blocks that must be examined.

### Important Point

Multilevel indexing is the basic idea behind tree-based indexing structures.

---

## 12. B-Tree

A **B-Tree** is a self-balancing multiway search tree used for efficient searching, insertion and deletion.

Unlike a binary search tree, a B-Tree node can contain multiple keys and multiple child pointers.

### Properties of a B-Tree of Order m

1. A node can have at most m children.
2. A node can contain at most m − 1 keys.
3. A node, except the root, generally has at least ceil(m/2) children.
4. Keys inside a node are stored in sorted order.
5. All leaf nodes are at the same level.
6. The root has at least two children if it is not a leaf.
7. Searching, insertion and deletion maintain the balanced structure.

**Order of B-Tree:** Maximum number of children a node can have.

### Example: B-Tree of Order 4

```text
                 [30 | 60]
                /    |    \
               /     |     \
          [10|20] [40|50] [70|80]
```

- Maximum children = 4
- Maximum keys = 3
- All leaf nodes are at the same level.

### Searching in B-Tree

Suppose we want to search for key 50.

1. Start from the root.
2. Compare 50 with 30 and 60.
3. Since 50 lies between 30 and 60, move to the middle child.
4. Search the middle node.
5. Find 50.

### Insertion in B-Tree

1. Search the appropriate leaf node.
2. Insert the key in sorted order.
3. If the node exceeds its maximum capacity, split it.
4. Promote the median key to the parent.
5. Splitting may continue up to the root.

### Important Points

- B-Tree is height-balanced.
- Keys and record pointers may be stored in internal and leaf nodes.
- All leaves are at the same level.
- It supports search, insertion and deletion efficiently.

---

## 13. B+ Tree

A **B+ Tree** is an advanced form of B-Tree widely used in database indexing.

In a B+ Tree:
- Internal nodes store search keys and child pointers.
- Leaf nodes store all search-key values and associated record pointers.
- Leaf nodes are linked to support sequential access.

### Structure of B+ Tree

```text
                 [30 | 60]
                /    |    \
               /     |     \
              v      v      v

        [10|20] -> [30|40|50] -> [60|70|80]
           Leaf         Leaf          Leaf
```

The arrows between leaf nodes represent linked leaf nodes.

### Properties of B+ Tree

1. All actual data entries are stored at leaf level in the traditional design.
2. Internal nodes contain keys and child pointers.
3. All leaf nodes are at the same level.
4. Leaf nodes are linked.
5. It supports efficient range queries.
6. It has a balanced structure.
7. It can have a high branching factor, reducing tree height.

### Searching in B+ Tree

To search for key 50:

1. Start at the root.
2. Compare 50 with 30 and 60.
3. Move to the middle child.
4. Reach the leaf node.
5. Find 50 and follow its record pointer.

### Range Searching

Suppose we want all records with keys between 30 and 70.

1. Search for 30.
2. Locate the corresponding leaf node.
3. Move through linked leaf nodes.
4. Stop after reaching 70.

Linked leaves make range searching efficient.

---

## 14. B-Tree vs B+ Tree

| Basis | B-Tree | B+ Tree |
|---|---|---|
| Data pointers | May appear in internal and leaf nodes | Stored at leaf level in traditional design |
| Internal nodes | Keys and possibly data pointers | Keys and child pointers |
| Leaf nodes | Not necessarily linked | Usually linked |
| Searching | May finish at an internal node | Reaches leaf level |
| Sequential access | Less convenient | More efficient |
| Range queries | Comparatively less efficient | Highly efficient |
| Fan-out | Generally lower for comparable page sizes | Generally higher |
| Tree height | May be greater | Often smaller |
| Database usage | Used in some systems | Widely used in database indexes |

### Important Exam Facts

- B+ Tree is widely used in DBMS indexing.
- All leaf nodes of a B+ Tree are at the same level.
- Leaf nodes are linked.
- B+ Tree supports efficient range queries.
- Internal nodes of a B+ Tree generally do not store actual record pointers in the traditional design.
- B-Tree and B+ Tree are balanced multiway search trees.

---

## 15. B-Tree and B+ Tree Height

Suppose:
- N = Number of data entries.
- f = Average fan-out.
- h = Height of the tree.

The approximate relationship is:

```text
Number of entries reachable ≈ f^h
```

Therefore:

```text
h ≈ log_f(N)
```

A higher fan-out generally reduces tree height.

**Example:**

If a tree has a fan-out of 100 and approximately 10,000 leaf pages:

```text
100 × 100 = 10,000
```

It may need approximately two index levels above the leaf level, depending on the root and tree structure.

**Note:** Exact height depends on the number of entries, node occupancy, root structure and definition of height.

---

## 16. Hashing

**Hashing** is an indexing technique that uses a hash function to calculate the storage location of a record from its search-key value.

A hash function maps a search key to a bucket.

### Hash Function

A hash function is represented as:

```text
h(key) = Bucket Address
```

### Example

Suppose:

```text
h(key) = key MOD 10
```

For key 123:

```text
h(123) = 123 MOD 10
       = 3
```

Therefore, the record is stored in bucket 3.

For key 145:

```text
h(145) = 145 MOD 10
       = 5
```

Therefore, the record is stored in bucket 5.

### Hashing Structure

```text
       Search Key
           |
           v
      Hash Function
           |
           v
      Bucket Address
           |
           v
       Data Bucket
           |
           v
        Record
```

### Advantages of Hashing

1. Very fast equality searching on average.
2. Efficient for exact-match queries.
3. Does not require the data to be sorted.
4. Useful for searching records using a key.

### Disadvantages of Hashing

1. Collisions may occur.
2. Not suitable for range queries.
3. Performance may degrade when buckets become overloaded.
4. Hash functions must distribute keys efficiently.

---

## 17. Collision in Hashing

A **Collision** occurs when two or more different search keys produce the same hash address.

### Example

Suppose:

```text
h(key) = key MOD 10
```

For key 123:

```text
h(123) = 3
```

For key 143:

```text
h(143) = 3
```

Both keys map to bucket 3.

This is called a collision.

### Collision Resolution Techniques

#### 1. Separate Chaining

In separate chaining, multiple records mapped to the same bucket are stored using a linked list or another overflow structure.

```text
Bucket 3 ---> 123 ---> 143 ---> 153
```

#### 2. Open Addressing

In open addressing, another available location is searched when a collision occurs.

Common methods:

**A. Linear Probing**

```text
h(key, i) = (h(key) + i) MOD m
```

The next available bucket is checked sequentially.

**B. Quadratic Probing**

```text
h(key, i) = (h(key) + i²) MOD m
```

The search follows quadratic intervals.

**C. Double Hashing**

```text
h(key, i) = (h1(key) + i × h2(key)) MOD m
```

A second hash function determines the probing interval.

### Comparison

| Technique | Working |
|---|---|
| Separate Chaining | Stores collided entries in a chain |
| Linear Probing | Checks the next bucket sequentially |
| Quadratic Probing | Checks buckets using quadratic intervals |
| Double Hashing | Uses a second hash function |

### Important Point

Linear probing can suffer from primary clustering.

Quadratic probing reduces primary clustering but can still suffer from secondary clustering.

Double hashing helps reduce clustering when suitable hash functions are used.

---

## 18. Static Hashing

In **Static Hashing**, the number of buckets is fixed.

The hash function maps keys to a fixed set of buckets.

### Characteristics

1. Number of buckets remains fixed.
2. Hash function remains fixed.
3. Overflow may occur when many records map to the same bucket.
4. Suitable when database size is relatively stable.

### Limitation

When the database grows significantly, overflow chains may become long and performance may decrease.

---

## 19. Dynamic Hashing

In **Dynamic Hashing**, the number of buckets can grow or shrink according to the number of records.

It is useful when the database size changes frequently.

Common techniques include:

1. Extendible Hashing.
2. Linear Hashing.

### A. Extendible Hashing

Extendible hashing uses a directory containing pointers to buckets.

Important terms:

- Global Depth: Number of hash bits used by the directory.
- Local Depth: Number of hash bits used to identify a particular bucket.
- Bucket Split: Dividing a bucket when it becomes full.
- Directory Doubling: Increasing the directory size when required.

### B. Linear Hashing

Linear hashing expands the hash file gradually without requiring a directory to double all at once.

### Static Hashing vs Dynamic Hashing

| Basis | Static Hashing | Dynamic Hashing |
|---|---|---|
| Buckets | Fixed | Can grow or shrink |
| File size | Relatively stable | Frequently changing |
| Overflow | More likely as data grows | Managed through expansion |
| Complexity | Simpler | More complex |
| Examples | Fixed bucket hashing | Extendible and Linear Hashing |

---

## 20. Indexing vs Hashing

| Basis | Indexing using B+ Tree | Hashing |
|---|---|---|
| Structure | Balanced tree | Hash table |
| Equality search | Efficient | Very efficient on average |
| Range queries | Efficient | Not efficient |
| Sorted traversal | Supported | Not naturally supported |
| Ordering | Maintains sorted keys | Does not maintain sorted keys |
| Collision | Not applicable as in hash tables | Possible |
| Common use | Equality and range searches | Exact-match searches |

### Important Exam Point

- For range queries, B+ Tree is generally preferred.
- For exact-match queries, hashing is often very efficient.
- Hashing does not naturally support ordered traversal.

---

## 21. Indexing in SQL

Indexes can be created in SQL using the `CREATE INDEX` command.

### Syntax

```sql
CREATE INDEX index_name
ON table_name (column_name);
```

### Example

```sql
CREATE INDEX idx_student_name
ON Student (Name);
```

This creates an index on the Name column of the Student table.

### Unique Index

A unique index prevents duplicate indexed values.

```sql
CREATE UNIQUE INDEX idx_student_roll
ON Student (Roll_No);
```

### Composite Index

An index created on multiple columns is called a composite index.

```sql
CREATE INDEX idx_student_city_name
ON Student (City, Name);
```

### Dropping an Index

```sql
DROP INDEX index_name;
```

**Note:** The exact `DROP INDEX` syntax varies across database management systems.

### Important Points

1. Indexes improve retrieval performance.
2. Indexes consume additional storage.
3. Indexes may slow down insert, update and delete operations.
4. A composite index contains multiple columns.
5. A unique index enforces uniqueness of the indexed key.

---

## 22. Important Formulas

### 1. Maximum Keys in a B-Tree Node

For a B-Tree of order m:

```text
Maximum Children = m

Maximum Keys = m - 1
```

### 2. Minimum Children in a Non-Root Internal Node

```text
Minimum Children = ceil(m / 2)
```

### 3. Hash Function

```text
h(key) = key MOD m
```

Where:
- key = Search key.
- m = Number of buckets.

### 4. Load Factor in Hashing

```text
Load Factor (α) = n / m
```

Where:
- n = Number of stored keys.
- m = Number of buckets or slots, according to the hash-table design.

### 5. Approximate Search Complexity

| Structure | Average Search Complexity |
|---|---|
| Linear Search | O(n) |
| Balanced B-Tree | O(log n) |
| Balanced B+ Tree | O(log n) |
| Hash Table | O(1) average |
| Hash Table | O(n) worst case |

**Note:** These are standard theoretical comparisons. Actual database performance also depends on disk I/O, page size, index height, caching and data distribution.

---

## 23. Important Differences for BPSC TRE

### Primary Index vs Secondary Index

- Primary index is created on the ordering primary key.
- Secondary index is created on a non-ordering attribute.
- Primary index is generally sparse.
- Secondary index is generally dense.

### Dense Index vs Sparse Index

- Dense index has an entry for every record or search-key value.
- Sparse index has entries for selected search-key values.
- Dense index requires more storage.
- Sparse index generally requires an ordered data file.

### B-Tree vs B+ Tree

- B-Tree may store data pointers in internal and leaf nodes.
- B+ Tree stores data entries at the leaf level in the traditional design.
- B+ Tree has linked leaf nodes.
- B+ Tree is more suitable for range queries.

### Static Hashing vs Dynamic Hashing

- Static hashing has a fixed number of buckets.
- Dynamic hashing allows bucket expansion or contraction.
- Extendible hashing and linear hashing are dynamic hashing techniques.

---

## 24. Important One-Liners for BPSC TRE 4.0

1. Indexing improves the speed of data retrieval.
2. An index contains search keys and pointers.
3. Indexing requires additional storage space.
4. Primary index is created on the ordering primary key.
5. Primary index is generally sparse.
6. Secondary index is created on a non-ordering attribute.
7. Secondary index is generally dense.
8. Clustered indexing groups records according to an ordering field.
9. A clustering field may contain duplicate values.
10. Dense index contains an entry for every record or search-key value.
11. Sparse index contains entries for selected search-key values.
12. Sparse indexing generally requires ordered data.
13. Multilevel indexing creates an index on another index.
14. B-Tree is a self-balancing multiway search tree.
15. B-Tree nodes can contain multiple keys.
16. A B-Tree of order m has at most m children.
17. A B-Tree of order m has at most m − 1 keys.
18. All leaf nodes of a B-Tree are at the same level.
19. B+ Tree is an advanced form of B-Tree.
20. In a traditional B+ Tree, data entries are stored at leaf level.
21. Internal nodes of a B+ Tree contain search keys and child pointers.
22. Leaf nodes of a B+ Tree are linked.
23. B+ Tree supports efficient range queries.
24. B+ Tree is widely used for database indexing.
25. Hashing maps search keys to bucket addresses.
26. A hash function calculates the bucket address.
27. Collision occurs when different keys produce the same hash address.
28. Separate chaining is a collision resolution technique.
29. Linear probing is an open addressing technique.
30. Quadratic probing uses quadratic intervals.
31. Double hashing uses two hash functions.
32. Linear probing can cause primary clustering.
33. Static hashing uses a fixed number of buckets.
34. Dynamic hashing allows the number of buckets to change.
35. Extendible hashing uses a directory.
36. Global depth is associated with the directory.
37. Local depth is associated with a bucket.
38. Linear hashing expands gradually.
39. Hashing is efficient for equality searches.
40. B+ Tree is suitable for range queries.
41. A composite index uses multiple columns.
42. A unique index prevents duplicate indexed values.
43. An index may slow down data modification operations.
44. An index is a separate data structure from the logical table.
45. A table can have multiple secondary indexes.

---

## 25. Quick Revision Table

| Topic | Most Important Point |
|---|---|
| Indexing | Speeds up data retrieval |
| Primary Index | Ordering primary key |
| Clustered Index | Physical grouping of records |
| Secondary Index | Non-ordering attribute |
| Dense Index | Entry for every record/key |
| Sparse Index | Entries for selected keys |
| Multilevel Index | Index on another index |
| B-Tree | Balanced multiway search tree |
| B+ Tree | Linked leaf nodes |
| Hashing | Hash function maps key to bucket |
| Collision | Two keys map to the same bucket |
| Linear Probing | Sequential probing |
| Quadratic Probing | Quadratic probing intervals |
| Double Hashing | Uses second hash function |
| Extendible Hashing | Directory-based dynamic hashing |
| Linear Hashing | Gradual expansion |

---

**The Dheeraj Academy | Making Complex Concepts Simple**
