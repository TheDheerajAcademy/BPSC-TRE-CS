**The Dheeraj Academy | C++ & OOPs | BPSC TRE 4.0**

# Chapter 12: Advanced OOP Concepts and Memory Management

## 1. Introduction to Memory Management

Memory management is the process of allocating, using and releasing memory during program execution.

C++ provides different ways to manage memory, including:

1. Static memory allocation.
2. Dynamic memory allocation.
3. Automatic memory management through object lifetime and scope.
4. Dynamic memory management using `new` and `delete`.
5. Smart pointers for automatic resource management.

### Importance of Memory Management

1. Prevents unnecessary memory usage.
2. Helps avoid memory leaks.
3. Improves program efficiency.
4. Manages memory allocation and deallocation.
5. Supports dynamic data structures such as linked lists and trees.

---

## 2. Static Memory Allocation

Static memory allocation refers to memory whose size and allocation are determined before or at the beginning of program execution, rather than through explicit runtime allocation using `new`.

Example:

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10;
    int arr[5] = {1, 2, 3, 4, 5};

    cout << a;

    return 0;
}
```

Here, memory for `a` and the array is automatically managed according to their storage duration and scope.

### Characteristics

1. Memory requirements are determined in advance.
2. Ordinary local variables have automatic storage duration.
3. Global and static variables have static storage duration.
4. Memory is managed automatically according to object lifetime.
5. Fixed-size arrays cannot grow dynamically.

**Important:** Static memory allocation does not mean that every variable is stored in the stack. Global and static variables have static storage duration and are typically stored in static or data segments.

---

## 3. Dynamic Memory Allocation

Dynamic memory allocation means allocating memory during program execution according to the requirements of a program.

C++ provides the following operators:

- `new`
- `delete`
- `new[]`
- `delete[]`

Dynamic memory is generally allocated from the free store (commonly called the heap).

### Advantages

1. Memory can be allocated when required.
2. Supports variable-sized data structures.
3. Helps create linked lists, trees and graphs.
4. Memory can be released when it is no longer needed.
5. Allows flexible memory management.

### Example

```cpp
#include <iostream>
using namespace std;

int main() {
    int* ptr = new int;

    *ptr = 100;

    cout << *ptr;

    delete ptr;

    return 0;
}
```

Output:

```text
100
```

Explanation:

- `new int` allocates memory for one integer.
- The returned pointer stores the address of allocated memory.
- `*ptr` accesses the allocated integer.
- `delete ptr` releases the allocated memory.

---

## 4. new Operator

The `new` operator is used to allocate memory dynamically.

Syntax:

```cpp
pointer = new data_type;
```

Example:

```cpp
int* ptr = new int;
```

It can also initialize the allocated value:

```cpp
int* ptr = new int(50);
```

### Dynamic Array Allocation

The `new[]` operator is used to allocate memory for an array dynamically.

Example:

```cpp
#include <iostream>
using namespace std;

int main() {
    int* arr = new int[5];

    for (int i = 0; i < 5; i++) {
        arr[i] = i + 1;
    }

    for (int i = 0; i < 5; i++) {
        cout << arr[i] << " ";
    }

    delete[] arr;

    return 0;
}
```

Output:

```text
1 2 3 4 5
```

---

## 5. delete Operator

The `delete` operator is used to release dynamically allocated memory.

Syntax:

```cpp
delete pointer;
```

Example:

```cpp
int* ptr = new int(10);

delete ptr;
```

For dynamically allocated arrays, use `delete[]`.

Example:

```cpp
int* arr = new int[10];

delete[] arr;
```

### new vs delete

| new | delete |
|---|---|
| Allocates dynamic memory. | Releases dynamically allocated memory. |
| Used for a single object or array. | Used to destroy a single object or array. |
| Returns a pointer to allocated memory. | Does not return a value. |
| Calls the object's constructor when allocating a class object. | Calls the object's destructor when deleting a class object. |

### Important Rule

| Allocation | Correct Deallocation |
|---|---|
| `new int` | `delete ptr` |
| `new int[10]` | `delete[] ptr` |
| `new Student` | `delete ptr` |
| `new Student[10]` | `delete[] ptr` |

**Exam Point:** Using `delete` instead of `delete[]` for an array allocated with `new[]` results in undefined behaviour.

---

## 6. Static Memory vs Dynamic Memory

| Static / Automatic Allocation | Dynamic Allocation |
|---|---|
| Memory management is handled according to declared storage duration and scope. | Memory is requested during program execution. |
| Ordinary local variables have automatic storage duration. | Uses `new` or other allocation mechanisms. |
| Fixed-size objects are commonly declared directly. | Supports runtime-sized allocation. |
| No explicit `delete` is needed for ordinary local variables. | Memory allocated with `new` must be appropriately released. |
| Object lifetime is controlled by scope or storage duration. | Object lifetime is controlled by allocation and deallocation. |

---

## 7. Memory Leak

A memory leak occurs when dynamically allocated memory is no longer accessible or needed but has not been released.

Example:

```cpp
int* ptr = new int(100);

ptr = nullptr;
```

Here, the address of the allocated memory is lost when `ptr` is assigned `nullptr`.

The allocated memory cannot be released through this pointer, resulting in a memory leak.

### Causes of Memory Leaks

1. Forgetting to use `delete`.
2. Losing the address of dynamically allocated memory.
3. Improper handling of dynamically allocated objects.
4. Incorrect resource management.

### Prevention

1. Release dynamically allocated memory properly.
2. Use smart pointers.
3. Follow RAII principles.
4. Avoid unnecessary raw pointers for ownership.
5. Use suitable memory analysis tools.

---

## 8. Dangling Pointer

A dangling pointer is a pointer that refers to memory that is no longer valid.

Example:

```cpp
int* ptr = new int(10);

delete ptr;

// ptr is now dangling
ptr = nullptr;
```

After `delete ptr`, the pointer may still contain the old address, but the allocated object no longer exists.

Assigning `nullptr` helps prevent accidental use through that pointer.

### Memory Leak vs Dangling Pointer

| Memory Leak | Dangling Pointer |
|---|---|
| Allocated memory is not released. | Pointer refers to an object or memory that is no longer valid. |
| Memory remains allocated unnecessarily. | Accessing the invalid pointer can cause undefined behaviour. |
| May occur when an address is lost. | May occur after deallocation. |
| Wastes memory. | Creates unsafe memory access. |

---

# Copying Objects

## 9. Copy Constructor

A copy constructor creates a new object using an existing object of the same class.

General syntax:

```cpp
ClassName(const ClassName& obj);
```

Example:

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    int marks;

    Student(int m) {
        marks = m;
    }

    Student(const Student& s) {
        marks = s.marks;
    }
};

int main() {
    Student s1(90);

    Student s2 = s1;

    cout << s2.marks;

    return 0;
}
```

Output:

```text
90
```

### Important Points

1. A copy constructor creates a new object from an existing object.
2. It usually takes a reference to an object of the same class.
3. A `const` reference is commonly used.
4. The compiler can generate a copy constructor automatically.
5. A user-defined copy constructor can control how members are copied.

---

## 10. Shallow Copy

Shallow copy means copying the member values of an object as they are.

For pointer members, the pointer address is copied rather than the dynamically allocated data.

As a result, two objects may point to the same dynamically allocated memory.

### Example

```cpp
#include <iostream>
using namespace std;

class Demo {
public:
    int* ptr;

    Demo(int x) {
        ptr = new int(x);
    }

    Demo(const Demo& obj) {
        ptr = obj.ptr;
    }

    ~Demo() {
        delete ptr;
    }
};

int main() {
    Demo d1(10);
    Demo d2 = d1;

    return 0;
}
```

**Important:** This example illustrates a shallow copy problem. Both objects point to the same allocated integer. When both destructors execute, the same memory may be deleted twice, causing undefined behaviour.

### Characteristics of Shallow Copy

1. Copies member values directly.
2. Pointer addresses are copied.
3. Both objects may share the same dynamically allocated resource.
4. Changes through one pointer can affect the data seen by the other object.
5. Can cause double deletion and dangling pointers if ownership is not managed properly.

---

## 11. Deep Copy

Deep copy means creating an independent copy of dynamically allocated resources rather than copying only their addresses.

Each object receives its own memory allocation.

### Example

```cpp
#include <iostream>
using namespace std;

class Demo {
public:
    int* ptr;

    Demo(int x) {
        ptr = new int(x);
    }

    Demo(const Demo& obj) {
        ptr = new int(*obj.ptr);
    }

    ~Demo() {
        delete ptr;
    }
};

int main() {
    Demo d1(10);

    Demo d2 = d1;

    *d2.ptr = 50;

    cout << *d1.ptr << endl;
    cout << *d2.ptr;

    return 0;
}
```

Output:

```text
10
50
```

Explanation:

- `d1` and `d2` have separate memory allocations.
- Changing the value through `d2` does not affect `d1`.

### Shallow Copy vs Deep Copy

| Shallow Copy | Deep Copy |
|---|---|
| Copies member values directly. | Creates independent copies of dynamically allocated resources. |
| Pointer addresses are copied. | New memory is allocated and pointed to. |
| Objects may share resources. | Objects own separate copies of resources. |
| Can cause double deletion. | Avoids shared ownership problems when implemented correctly. |
| Usually simpler. | Requires additional implementation. |

**Exam Point:** Shallow copy copies pointer addresses, whereas deep copy duplicates the data being pointed to.

---

## 12. Rule of Three, Rule of Five and Rule of Zero

These are important C++ resource-management guidelines.

### Rule of Three

If a class requires a user-defined version of any one of these three special member functions, it may need all three:

1. Destructor.
2. Copy Constructor.
3. Copy Assignment Operator.

This is especially important when a class manages a resource such as dynamically allocated memory.

### Rule of Five

Modern C++ extends the Rule of Three by adding two move operations:

1. Destructor.
2. Copy Constructor.
3. Copy Assignment Operator.
4. Move Constructor.
5. Move Assignment Operator.

### Rule of Zero

The Rule of Zero recommends designing classes so that they do not need custom destructors, copy constructors or assignment operators.

This can often be achieved by using resource-managing standard library classes such as `std::vector` and `std::unique_ptr`.

### Comparison

| Rule | Functions |
|---|---|
| Rule of Three | Destructor, Copy Constructor, Copy Assignment |
| Rule of Five | Rule of Three + Move Constructor + Move Assignment |
| Rule of Zero | Prefer standard resource-managing classes and avoid custom resource management |

---

# Pointers to Objects

## 13. Object Pointer

An object pointer is a pointer that stores the address of an object.

Example:

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    int marks;

    void display() {
        cout << marks;
    }
};

int main() {
    Student s;

    s.marks = 90;

    Student* ptr = &s;

    ptr->display();

    return 0;
}
```

Output:

```text
90
```

### Accessing Members Using Object Pointers

Two methods are available:

1. Using the dereference operator `*` with the dot operator.
2. Using the arrow operator `->`.

Example:

```cpp
(*ptr).marks;
```

Equivalent to:

```cpp
ptr->marks;
```

**Exam Point:** The arrow operator `->` is used to access members through an object pointer.

---

## 14. Pointer to Objects

A pointer to an object stores the memory address of an object.

Syntax:

```cpp
ClassName* pointer_name;
```

Example:

```cpp
Student* ptr;
```

An object pointer can point to:

- A local object.
- A dynamically allocated object.
- An object in an array.

### Dynamically Allocated Object

```cpp
Student* ptr = new Student;

ptr->marks = 95;

delete ptr;
```

Here, the object is dynamically allocated using `new` and released using `delete`.

---

## 15. Array of Pointers to Objects

An array of pointers to objects stores multiple object addresses.

Example:

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    int marks;

    Student(int m) {
        marks = m;
    }
};

int main() {
    Student s1(80), s2(90), s3(95);

    Student* arr[3] = {&s1, &s2, &s3};

    for (int i = 0; i < 3; i++) {
        cout << arr[i]->marks << endl;
    }

    return 0;
}
```

Output:

```text
80
90
95
```

### Important Difference

| Array of Objects | Array of Pointers to Objects |
|---|---|
| Stores actual objects. | Stores addresses of objects. |
| Example: `Student arr[3];` | Example: `Student* arr[3];` |
| Each array element is an object. | Each array element is a pointer. |
| Objects are stored directly in the array. | Objects may exist separately in memory. |

---

## 16. Self-Referential Class

A self-referential class is a class that contains a pointer to an object of its own class type.

It is commonly used to create dynamic data structures.

Example:

```cpp
class Node {
public:
    int data;
    Node* next;
};
```

Here, `next` is a pointer to another object of class `Node`.

### Applications

1. Linked lists.
2. Trees.
3. Graphs.
4. Other dynamic data structures.

### Diagram

```text
+---------+---------+      +---------+---------+
|  Data   |  Next   | ---> |  Data   |  Next   |
+---------+---------+      +---------+---------+
   Node 1                     Node 2
```

**Important:** A class can contain a pointer to its own type. A direct non-static object member of the same incomplete class type is not allowed because it would require infinite size.

---

# Multiple Inheritance Problems

## 17. Ambiguity in Multiple Inheritance

Multiple inheritance allows a derived class to inherit from more than one base class.

However, ambiguity may occur when two base classes contain members with the same name.

Example:

```cpp
#include <iostream>
using namespace std;

class A {
public:
    void display() {
        cout << "Class A";
    }
};

class B {
public:
    void display() {
        cout << "Class B";
    }
};

class C : public A, public B {
};

int main() {
    C obj;

    // obj.display();  // Ambiguous

    obj.A::display();
    obj.B::display();

    return 0;
}
```

Output:

```text
Class AClass B
```

### Explanation

The statement:

```cpp
obj.display();
```

is ambiguous because both base classes provide a function named `display()`.

The scope resolution operator can be used to specify the required base class.

```cpp
obj.A::display();
```

---

## 18. Diamond Problem

The diamond problem is a problem in multiple inheritance where a derived class inherits the same base class through two different intermediate classes.

### Structure

```text
          A
         / \
        /   \
       B     C
        \   /
         \ /
          D
```

Here:

- `A` is the base class.
- `B` and `C` inherit from `A`.
- `D` inherits from both `B` and `C`.

As a result, class `D` may contain two copies of the members inherited from class `A`.

### Example Without Virtual Inheritance

```cpp
#include <iostream>
using namespace std;

class A {
public:
    int x = 10;
};

class B : public A {
};

class C : public A {
};

class D : public B, public C {
};

int main() {
    D obj;

    // cout << obj.x;  // Ambiguous

    cout << obj.B::x << endl;
    cout << obj.C::x;

    return 0;
}
```

Output:

```text
10
10
```

The member `x` is ambiguous because `D` contains two separate inherited copies of `A`.

### Problems of Diamond Inheritance

1. Duplicate base class members.
2. Ambiguous member access.
3. Unnecessary memory usage.
4. Complicated inheritance structure.

---

## 19. Virtual Base Class

A virtual base class is used to avoid duplicate copies of a common base class in diamond inheritance.

It is declared using the `virtual` keyword in the inheritance list.

### Syntax

```cpp
class B : virtual public A {
};
```

### Example Using Virtual Inheritance

```cpp
#include <iostream>
using namespace std;

class A {
public:
    int x = 10;
};

class B : virtual public A {
};

class C : virtual public A {
};

class D : public B, public C {
};

int main() {
    D obj;

    cout << obj.x;

    return 0;
}
```

Output:

```text
10
```

### Explanation

- Classes `B` and `C` inherit virtually from class `A`.
- Class `D` inherits from both `B` and `C`.
- Only one shared virtual base class subobject of `A` is present in `D`.
- Ambiguity caused by duplicate copies of `A` is avoided.

### Normal Inheritance vs Virtual Inheritance

| Normal Inheritance | Virtual Inheritance |
|---|---|
| Can create duplicate base class subobjects in diamond inheritance. | Shares a single virtual base class subobject in the most-derived object. |
| May cause ambiguity. | Avoids ambiguity caused by duplicate common base subobjects. |
| Does not use `virtual` in the inheritance declaration. | Uses `virtual` in the inheritance declaration. |
| Example: `class B : public A` | Example: `class B : virtual public A` |

**Exam Point:** Virtual inheritance is used to solve the diamond problem in multiple inheritance.

---

# Object Slicing

## 20. Object Slicing

Object slicing occurs when an object of a derived class is assigned or copied into a base class object by value.

The derived-class-specific part is not copied into the base-class object.

### Example

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    int x = 10;
};

class Derived : public Base {
public:
    int y = 20;
};

int main() {
    Derived d;

    Base b = d;

    cout << b.x;

    return 0;
}
```

Output:

```text
10
```

### Explanation

- `Derived` contains both `x` and `y`.
- `Base` contains only `x`.
- When `d` is copied into `b`, only the base-class portion is copied.
- The derived-class member `y` is sliced off.

### How to Avoid Object Slicing

Use references or pointers to the base class when polymorphic behaviour is required.

Example:

```cpp
Base& ref = d;
```

This avoids copying the derived object into a separate base object.

### Important Points

1. Object slicing occurs during copying or assignment by value.
2. It happens when a derived object is copied into a base object.
3. Derived-class-specific data is lost in the base object.
4. Base class references and pointers can avoid slicing.
5. Virtual functions work with base references and pointers to support runtime polymorphism.

---

# Smart Pointers

## 21. Introduction to Smart Pointers

A smart pointer is an object that manages a dynamically allocated resource.

Smart pointers are provided by the C++ Standard Library through the `<memory>` header.

They help manage memory automatically and reduce problems such as memory leaks.

### Types of Smart Pointers

C++ provides three important smart pointer types:

1. `unique_ptr`
2. `shared_ptr`
3. `weak_ptr`

### 21.1 unique_ptr

A `unique_ptr` provides exclusive ownership of a dynamically allocated object.

Only one `unique_ptr` owns the object at a time.

Example:

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main() {
    unique_ptr<int> ptr = make_unique<int>(100);

    cout << *ptr;

    return 0;
}
```

Output:

```text
100
```

### Characteristics

1. Provides exclusive ownership.
2. Cannot be copied.
3. Can be moved.
4. Automatically releases the resource when its owner is destroyed.
5. Suitable when only one owner is required.

### 21.2 shared_ptr

A `shared_ptr` allows multiple smart pointers to share ownership of the same object.

The object is destroyed when the last owning `shared_ptr` is destroyed or releases ownership.

Example:

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main() {
    shared_ptr<int> p1 = make_shared<int>(100);

    shared_ptr<int> p2 = p1;

    cout << *p1 << endl;
    cout << p1.use_count();

    return 0;
}
```

Output:

```text
100
2
```

### Characteristics

1. Supports shared ownership.
2. Multiple `shared_ptr` objects can own the same resource.
3. Uses a reference count.
4. Resource is released when the ownership count reaches zero.
5. Copying a `shared_ptr` increases the ownership count.

### 21.3 weak_ptr

A `weak_ptr` provides a non-owning reference to an object managed by `shared_ptr`.

It does not increase the shared ownership count.

Example:

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main() {
    shared_ptr<int> p1 = make_shared<int>(100);

    weak_ptr<int> wp = p1;

    cout << p1.use_count();

    return 0;
}
```

Output:

```text
1
```

### Characteristics

1. Does not own the object.
2. Does not increase the reference count.
3. Can observe an object managed by `shared_ptr`.
4. Helps prevent ownership cycles.
5. Can be converted temporarily into a `shared_ptr` using `lock()`.

### Comparison of Smart Pointers

| unique_ptr | shared_ptr | weak_ptr |
|---|---|---|
| Exclusive ownership. | Shared ownership. | Non-owning reference. |
| Cannot be copied. | Can be copied. | Can be copied. |
| Supports move operations. | Supports copy and move operations. | Supports copy and move operations. |
| No shared ownership count. | Uses reference counting. | Does not increase strong reference count. |
| Automatically releases its resource. | Releases resource when last owner disappears. | Does not control resource lifetime. |

**Exam Point:** `unique_ptr`, `shared_ptr` and `weak_ptr` are available in the `<memory>` header.

---

## 22. Circular Reference Problem

A circular reference can occur when two or more objects managed by `shared_ptr` own each other.

In such a situation, their reference counts may never become zero.

As a result, memory may not be released.

### Example Concept

```text
Object A ----shared_ptr----> Object B
   ^                           |
   |                           |
   +--------shared_ptr---------+
```

### Solution

Use `weak_ptr` for a non-owning relationship.

This prevents the circular ownership problem.

---

# RAII

## 23. Introduction to RAII

RAII stands for Resource Acquisition Is Initialization.

It is a C++ programming technique in which resource management is tied to the lifetime of an object.

When an object is created, it acquires or takes ownership of a resource.

When the object is destroyed, its destructor releases the resource.

### Examples of Resources

1. Dynamically allocated memory.
2. File handles.
3. Network connections.
4. Locks and mutexes.
5. Other system resources.

### Example

```cpp
#include <iostream>
#include <memory>
using namespace std;

class Demo {
private:
    unique_ptr<int> ptr;

public:
    Demo(int x) {
        ptr = make_unique<int>(x);
    }

    void display() {
        cout << *ptr;
    }
};

int main() {
    Demo obj(100);

    obj.display();

    return 0;
}
```

Output:

```text
100
```

Here:

- `unique_ptr` acquires ownership of dynamically allocated memory.
- The resource is automatically released when the owning object is destroyed.
- Manual `delete` is not required.

### Advantages of RAII

1. Prevents many memory leaks.
2. Automatically manages resources.
3. Improves program safety.
4. Reduces manual memory management.
5. Helps ensure resource release even when exceptions occur.

**Exam Point:** RAII connects resource lifetime with object lifetime.

---

## 24. Smart Pointers vs Raw Pointers

| Raw Pointer | Smart Pointer |
|---|---|
| Stores a memory address. | Stores and manages a resource. |
| Does not automatically manage ownership. | Provides automatic ownership management. |
| May cause memory leaks. | Helps prevent memory leaks. |
| Requires careful manual management when owning resources. | Uses ownership rules and object lifetime. |
| Example: `int* ptr` | Example: `unique_ptr<int> ptr` |

---

## 25. Important Differences for BPSC TRE

### Static vs Dynamic Memory Allocation

| Static / Automatic | Dynamic |
|---|---|
| Managed according to storage duration and scope. | Allocated during program execution. |
| Commonly uses normal variable declarations. | Uses `new` or other allocation mechanisms. |
| Fixed-size objects are common. | Supports runtime-sized allocations. |
| No explicit `delete` for ordinary local variables. | Requires appropriate resource management. |

### Shallow Copy vs Deep Copy

| Shallow Copy | Deep Copy |
|---|---|
| Copies pointer addresses. | Copies the dynamically allocated data into separate memory. |
| Objects may share resources. | Objects have independent copies of resources. |
| May cause double deletion. | Avoids this problem when implemented correctly. |

### Virtual Inheritance vs Normal Inheritance

| Virtual Inheritance | Normal Inheritance |
|---|---|
| Avoids duplicate common base subobjects in diamond inheritance. | May create multiple copies of a common base subobject. |
| Uses `virtual` keyword in inheritance declaration. | Does not use `virtual` in inheritance declaration. |
| Helps solve diamond problem. | Can cause ambiguity in diamond inheritance. |

### Object Pointer vs Pointer to Object Array

| Object Pointer | Array of Object Pointers |
|---|---|
| Stores the address of an object. | Stores multiple object addresses. |
| Example: `Student* ptr;` | Example: `Student* arr[5];` |
| Points to one object at a time. | Contains multiple pointers. |

---

## 26. Important BPSC TRE Exam Facts

1. Memory management involves allocating and releasing memory.
2. C++ provides `new` and `delete` for dynamic memory management.
3. Dynamic memory is commonly allocated from the free store.
4. `new` allocates memory for an object.
5. `delete` releases memory allocated for a single object.
6. `new[]` allocates memory for an array.
7. `delete[]` releases memory allocated using `new[]`.
8. `new` calls the constructor of a dynamically allocated class object.
9. `delete` calls the destructor of a dynamically allocated class object.
10. A memory leak occurs when allocated memory is not released.
11. A dangling pointer refers to an object or memory that is no longer valid.
12. A null pointer does not point to a valid object.
13. A copy constructor creates a new object from an existing object.
14. Shallow copy copies pointer addresses.
15. Deep copy creates independent copies of dynamically allocated resources.
16. Shallow copying pointer members can cause double deletion.
17. The Rule of Three includes destructor, copy constructor and copy assignment operator.
18. The Rule of Five adds move constructor and move assignment operator.
19. The Rule of Zero recommends using resource-managing types instead of custom resource management.
20. An object pointer stores the address of an object.
21. The arrow operator `->` accesses members through an object pointer.
22. `(*ptr).member` and `ptr->member` are equivalent.
23. An array of pointers stores multiple addresses.
24. A self-referential class contains a pointer to its own class type.
25. Linked lists use self-referential structures.
26. Multiple inheritance allows a class to inherit from more than one base class.
27. Ambiguity can occur when multiple base classes contain members with the same name.
28. The scope resolution operator can resolve member-name ambiguity.
29. The diamond problem occurs in multiple inheritance.
30. Virtual inheritance helps avoid duplicate common base subobjects.
31. The `virtual` keyword is used in virtual inheritance declarations.
32. Object slicing occurs when a derived object is copied into a base object by value.
33. Object slicing removes the derived-specific part from the copied base object.
34. Base class references and pointers can avoid object slicing.
35. A smart pointer is an object that manages a resource.
36. Smart pointers are provided through the `<memory>` header.
37. `unique_ptr` provides exclusive ownership.
38. `unique_ptr` cannot be copied.
39. `unique_ptr` can be moved.
40. `shared_ptr` provides shared ownership.
41. `shared_ptr` uses reference counting.
42. `shared_ptr` destroys its managed object when the last owning pointer releases ownership.
43. `weak_ptr` provides non-owning access to an object managed by `shared_ptr`.
44. `weak_ptr` does not increase the strong reference count.
45. `weak_ptr` helps prevent circular ownership problems.
46. `make_unique()` creates a `unique_ptr`.
47. `make_shared()` creates a `shared_ptr`.
48. `use_count()` returns the number of owning `shared_ptr` instances.
49. RAII stands for Resource Acquisition Is Initialization.
50. RAII connects resource management with object lifetime.
51. A destructor releases resources when an object is destroyed.
52. Smart pointers help prevent memory leaks.
53. A raw pointer does not automatically manage ownership.
54. Virtual inheritance and virtual functions are different concepts.
55. Virtual inheritance solves a common-base duplication problem, while virtual functions support runtime polymorphism.

---

## 27. Quick Revision Table

| Concept | Important Point |
|---|---|
| Dynamic Memory | Allocated during program execution |
| Allocation Operator | `new` |
| Deallocation Operator | `delete` |
| Dynamic Array | `new[]` |
| Array Deallocation | `delete[]` |
| Memory Leak | Allocated memory not released |
| Dangling Pointer | Pointer to invalid or expired memory |
| Copy Constructor | Creates an object from another object |
| Shallow Copy | Copies pointer addresses |
| Deep Copy | Creates independent resource copies |
| Rule of Three | Destructor + Copy Constructor + Copy Assignment |
| Rule of Five | Rule of Three + Move Constructor + Move Assignment |
| Object Pointer | Stores the address of an object |
| Arrow Operator | `->` |
| Self-Referential Class | Contains pointer to its own class type |
| Diamond Problem | Duplicate common base subobjects in multiple inheritance |
| Virtual Base Class | Helps avoid duplicate common base subobjects |
| Object Slicing | Derived object copied into base object by value |
| unique_ptr | Exclusive ownership |
| shared_ptr | Shared ownership |
| weak_ptr | Non-owning reference |
| Smart Pointer Header | `<memory>` |
| RAII | Resource Acquisition Is Initialization |

---

## 28. Important Practice Points

- Understand the difference between static and dynamic memory allocation.
- Remember the correct use of `new`, `delete`, `new[]` and `delete[]`.
- Learn the difference between memory leaks and dangling pointers.
- Understand shallow copy and deep copy with pointer examples.
- Memorise the Rule of Three, Rule of Five and Rule of Zero.
- Practise accessing objects through pointers.
- Understand self-referential classes and their use in linked lists.
- Learn the diamond problem and virtual inheritance.
- Understand object slicing and how references can avoid it.
- Remember the differences among `unique_ptr`, `shared_ptr` and `weak_ptr`.
- Understand how RAII helps manage resources safely.

---

**The Dheeraj Academy | Learn • Practice • Succeed**
