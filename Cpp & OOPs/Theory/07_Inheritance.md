**The Dheeraj Academy | C++ & OOPs | BPSC TRE 4.0**

# Chapter 7: Inheritance

## 1. Introduction to Inheritance

Inheritance is one of the most important features of Object-Oriented Programming (OOP).

Inheritance is a mechanism in which one class acquires the properties and behaviours of another class.

It allows a new class to reuse the data members and member functions of an existing class.

- **Base Class:** The class whose properties are inherited.
- **Derived Class:** The class that inherits properties from another class.

**Example:**

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    void eat() {
        cout << "Animal is eating" << endl;
    }
};

class Dog : public Animal {
public:
    void bark() {
        cout << "Dog is barking" << endl;
    }
};

int main() {
    Dog d;

    d.eat();
    d.bark();

    return 0;
}
```

**Output:**

```text
Animal is eating
Dog is barking
```

Here:
- `Animal` is the base class.
- `Dog` is the derived class.
- `Dog` inherits the `eat()` function from `Animal`.

---

## 2. Base Class and Derived Class

### Base Class

A base class is an existing class whose members can be inherited by another class.

It is also called:
- Parent class
- Superclass

### Derived Class

A derived class is a new class that inherits members from a base class.

It is also called:
- Child class
- Subclass

**Syntax:**

```cpp
class DerivedClass : access_mode BaseClass {
    // Members of derived class
};
```

**Example:**

```cpp
class A {
public:
    int x;
};

class B : public A {
public:
    int y;
};
```

Here, `A` is the base class and `B` is the derived class.

---

## 3. Advantages of Inheritance

1. **Code Reusability:** Existing code can be reused.
2. **Reduced Code Duplication:** Common features can be written once in a base class.
3. **Extensibility:** New features can be added through derived classes.
4. **Maintainability:** Common functionality can be maintained in one place.
5. **Hierarchical Classification:** Classes can be organized into relationships.
6. **Polymorphism:** Inheritance supports runtime polymorphism through virtual functions.

---

## 4. Types of Inheritance

C++ supports the following commonly studied types of inheritance:

1. Single Inheritance
2. Multiple Inheritance
3. Multilevel Inheritance
4. Hierarchical Inheritance
5. Hybrid Inheritance

Multipath inheritance is also an important concept, especially in relation to the diamond problem.

---

## 5. Single Inheritance

Single inheritance occurs when one derived class inherits from only one base class.

**Diagram:**

```text
    A
    |
    v
    B
```

**Example:**

```cpp
#include <iostream>
using namespace std;

class A {
public:
    void displayA() {
        cout << "Base Class A" << endl;
    }
};

class B : public A {
public:
    void displayB() {
        cout << "Derived Class B" << endl;
    }
};

int main() {
    B obj;

    obj.displayA();
    obj.displayB();

    return 0;
}
```

**Output:**

```text
Base Class A
Derived Class B
```

Here, class `B` inherits from class `A`.

---

## 6. Multiple Inheritance

Multiple inheritance occurs when one derived class inherits from two or more base classes.

**Diagram:**

```text
    A       B
     \     /
      \   /
        C
```

**Example:**

```cpp
#include <iostream>
using namespace std;

class A {
public:
    void displayA() {
        cout << "Class A" << endl;
    }
};

class B {
public:
    void displayB() {
        cout << "Class B" << endl;
    }
};

class C : public A, public B {
public:
    void displayC() {
        cout << "Class C" << endl;
    }
};

int main() {
    C obj;

    obj.displayA();
    obj.displayB();
    obj.displayC();

    return 0;
}
```

**Output:**

```text
Class A
Class B
Class C
```

### Important Points

- A derived class can inherit from multiple base classes.
- It supports code reuse from multiple classes.
- It may create ambiguity if base classes contain members with the same name.
- Ambiguity can be resolved using the scope resolution operator.

### Ambiguity in Multiple Inheritance

**Example:**

```cpp
#include <iostream>
using namespace std;

class A {
public:
    void show() {
        cout << "Class A" << endl;
    }
};

class B {
public:
    void show() {
        cout << "Class B" << endl;
    }
};

class C : public A, public B {
};

int main() {
    C obj;

    // obj.show();  // Ambiguous

    obj.A::show();
    obj.B::show();

    return 0;
}
```

**Output:**

```text
Class A
Class B
```

The statement `obj.show()` is ambiguous because both base classes contain a function named `show()`.

**Exam Point:** The scope resolution operator (`::`) can be used to resolve member-name ambiguity.

---

## 7. Multilevel Inheritance

Multilevel inheritance occurs when a class is derived from another derived class.

**Diagram:**

```text
    A
    |
    v
    B
    |
    v
    C
```

**Example:**

```cpp
#include <iostream>
using namespace std;

class A {
public:
    void showA() {
        cout << "Class A" << endl;
    }
};

class B : public A {
public:
    void showB() {
        cout << "Class B" << endl;
    }
};

class C : public B {
public:
    void showC() {
        cout << "Class C" << endl;
    }
};

int main() {
    C obj;

    obj.showA();
    obj.showB();
    obj.showC();

    return 0;
}
```

**Output:**

```text
Class A
Class B
Class C
```

Here:
- `B` inherits from `A`.
- `C` inherits from `B`.
- `C` indirectly inherits accessible members of `A`.

---

## 8. Hierarchical Inheritance

Hierarchical inheritance occurs when multiple derived classes inherit from a single base class.

**Diagram:**

```text
       A
     / | \
    /  |  \
   B   C   D
```

**Example:**

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    void eat() {
        cout << "Animal eats food" << endl;
    }
};

class Dog : public Animal {
};

class Cat : public Animal {
};

class Cow : public Animal {
};

int main() {
    Dog d;
    Cat c;
    Cow w;

    d.eat();
    c.eat();
    w.eat();

    return 0;
}
```

**Output:**

```text
Animal eats food
Animal eats food
Animal eats food
```

Here, `Dog`, `Cat` and `Cow` inherit from the same base class `Animal`.

---

## 9. Hybrid Inheritance

Hybrid inheritance is a combination of two or more types of inheritance.

It may combine:
- Single inheritance
- Multiple inheritance
- Multilevel inheritance
- Hierarchical inheritance

**Example Diagram:**

```text
        A
       / \
      B   C
       \ /
        D
```

This structure combines hierarchical inheritance and multiple inheritance.

**Example:**

```cpp
#include <iostream>
using namespace std;

class A {
public:
    void showA() {
        cout << "Class A" << endl;
    }
};

class B : public A {
};

class C : public A {
};

class D : public B, public C {
};

int main() {
    D obj;

    // obj.showA(); // Ambiguous: two A subobjects

    return 0;
}
```

Here, `D` inherits through both `B` and `C`. This creates two separate `A` subobjects unless virtual inheritance is used.

---

## 10. Multipath Inheritance

Multipath inheritance occurs when a derived class can access a common base class through more than one inheritance path.

It is commonly illustrated by the diamond structure.

**Diagram:**

```text
        A
       / \
      B   C
       \ /
        D
```

Here:
- `B` inherits from `A`.
- `C` inherits from `A`.
- `D` inherits from both `B` and `C`.

Without virtual inheritance, class `D` contains two separate `A` subobjects.

### Example

```cpp
class A {
public:
    int value;
};

class B : public A {
};

class C : public A {
};

class D : public B, public C {
};
```

If an object of `D` accesses `value` directly, the compiler reports ambiguity because there are two inherited copies.

**Exam Point:** Multipath inheritance can create ambiguity and duplication of a common base-class subobject.

---

## 11. Access Modes in Inheritance

Access modes determine how inherited members are accessible in the derived class.

C++ supports three inheritance modes:

1. Public Inheritance
2. Protected Inheritance
3. Private Inheritance

### 11.1 Public Inheritance

Syntax:

```cpp
class Derived : public Base {
};
```

In public inheritance:
- Base class public members remain public in the derived class.
- Base class protected members remain protected.
- Base class private members are not directly accessible in the derived class.

### 11.2 Protected Inheritance

Syntax:

```cpp
class Derived : protected Base {
};
```

In protected inheritance:
- Base class public members become protected.
- Base class protected members remain protected.
- Base class private members are not directly accessible.

### 11.3 Private Inheritance

Syntax:

```cpp
class Derived : private Base {
};
```

In private inheritance:
- Base class public members become private.
- Base class protected members become private.
- Base class private members are not directly accessible.

### Comparison of Inheritance Modes

| Base Class Member | Public Inheritance | Protected Inheritance | Private Inheritance |
|---|---|---|---|
| Public | Public | Protected | Private |
| Protected | Protected | Protected | Private |
| Private | Not directly accessible | Not directly accessible | Not directly accessible |

**Important:** Private members of the base class are part of the base-class subobject, but they cannot be accessed directly by derived-class member functions.

### Default Inheritance Mode

| Declaration | Default Inheritance |
|---|---|
| `class Derived : Base` | Private |
| `struct Derived : Base` | Public |

---

## 12. Virtual Base Class

A virtual base class is used to avoid multiple copies of a common base class in a diamond-shaped inheritance structure.

It is declared using the `virtual` keyword in the inheritance declaration.

**Syntax:**

```cpp
class B : virtual public A {
};
```

### Diagram Without Virtual Base Class

```text
        A
       / \
      B   C
       \ /
        D

    D contains two A subobjects
```

### Diagram With Virtual Base Class

```text
        A
       / \
      B   C
       \ /
        D

    D shares one virtual A subobject
```

### Example Without Virtual Inheritance

```cpp
#include <iostream>
using namespace std;

class A {
public:
    int value = 100;
};

class B : public A {
};

class C : public A {
};

class D : public B, public C {
};

int main() {
    D obj;

    // cout << obj.value; // Ambiguous

    cout << obj.B::value << endl;
    cout << obj.C::value << endl;

    return 0;
}
```

**Output:**

```text
100
100
```

There are two separate copies of `A` in `D`.

### Example With Virtual Inheritance

```cpp
#include <iostream>
using namespace std;

class A {
public:
    int value = 100;
};

class B : virtual public A {
};

class C : virtual public A {
};

class D : public B, public C {
};

int main() {
    D obj;

    cout << obj.value;

    return 0;
}
```

**Output:**

```text
100
```

Now, `D` contains one shared virtual base-class subobject of `A`.

### Advantages of Virtual Base Class

1. Avoids duplicate copies of a common base class.
2. Resolves ambiguity in diamond inheritance.
3. Helps manage shared base-class data.
4. Reduces duplication of the common base-class subobject.

**Exam Point:** Virtual inheritance solves the diamond problem by ensuring a shared virtual base-class subobject.

---

## 13. Diamond Problem

The diamond problem occurs in multiple inheritance when a class inherits from two classes that both inherit from the same base class.

**Diagram:**

```text
        A
       / \
      B   C
       \ /
        D
```

Without virtual inheritance, `D` contains two copies of `A`.

This may cause:
- Duplicate base-class data.
- Ambiguous member access.
- Confusion about which base-class member should be used.

### Solution

Use virtual inheritance.

```cpp
class B : virtual public A {
};

class C : virtual public A {
};
```

This ensures that the most-derived object shares one virtual base-class subobject of `A`.

---

## 14. Order of Constructor Execution in Inheritance

When a derived-class object is created, its base-class constructors execute before its derived-class constructor.

### Construction Order

1. Virtual base classes.
2. Direct base classes.
3. Non-static data members.
4. Derived-class constructor body.

### Destruction Order

Destruction occurs in reverse order.

**Example:**

```cpp
#include <iostream>
using namespace std;

class A {
public:
    A() {
        cout << "A Constructor" << endl;
    }

    ~A() {
        cout << "A Destructor" << endl;
    }
};

class B : public A {
public:
    B() {
        cout << "B Constructor" << endl;
    }

    ~B() {
        cout << "B Destructor" << endl;
    }
};

class C : public B {
public:
    C() {
        cout << "C Constructor" << endl;
    }

    ~C() {
        cout << "C Destructor" << endl;
    }
};

int main() {
    C obj;

    return 0;
}
```

**Output:**

```text
A Constructor
B Constructor
C Constructor
C Destructor
B Destructor
A Destructor
```

### Important Points

- Base constructors execute before derived constructors.
- Derived destructors execute before base destructors.
- Virtual base classes are initialized before non-virtual direct base classes.
- Among direct base classes, declaration order determines initialization order.
- Destruction reverses the construction order.

---

## 15. Constructor Execution in Multiple Inheritance

In multiple inheritance, direct base-class constructors execute in the order in which the base classes are declared in the derived-class declaration.

**Example:**

```cpp
#include <iostream>
using namespace std;

class A {
public:
    A() {
        cout << "A Constructor" << endl;
    }
};

class B {
public:
    B() {
        cout << "B Constructor" << endl;
    }
};

class C : public B, public A {
public:
    C() {
        cout << "C Constructor" << endl;
    }
};

int main() {
    C obj;

    return 0;
}
```

**Output:**

```text
B Constructor
A Constructor
C Constructor
```

Although the classes are written as `B` and then `A`, the important rule is that their order in the inheritance declaration determines their construction order.

---

## 16. Important Differences for BPSC TRE 4.0

### Single vs Multiple Inheritance

| Single Inheritance | Multiple Inheritance |
|---|---|
| One derived class inherits from one base class. | One derived class inherits from two or more base classes. |
| One direct base class. | Multiple direct base classes. |
| Simpler inheritance structure. | Can create ambiguity. |
| Example: `class B : public A` | Example: `class C : public A, public B` |

### Multilevel vs Hierarchical Inheritance

| Multilevel Inheritance | Hierarchical Inheritance |
|---|---|
| A class is derived from another derived class. | Multiple classes inherit from one base class. |
| Forms a chain. | Forms a tree-like structure. |
| Example: A → B → C | Example: A → B, A → C |

### Multiple vs Multipath Inheritance

| Multiple Inheritance | Multipath Inheritance |
|---|---|
| One derived class inherits from multiple base classes. | A common base class is inherited through multiple paths. |
| Does not always involve a common ancestor. | Involves multiple paths to a common ancestor. |
| May create ambiguity. | May create duplicate common base-class subobjects and ambiguity. |

### Hybrid vs Multipath Inheritance

| Hybrid Inheritance | Multipath Inheritance |
|---|---|
| Combination of two or more inheritance types. | Inheritance through multiple paths from a common base class. |
| A broad combination of structures. | Commonly represented by a diamond structure. |
| May or may not create a diamond problem. | Can create the diamond problem. |

### Public vs Private vs Protected Inheritance

| Feature | Public | Protected | Private |
|---|---|---|---|
| Base public members become | Public | Protected | Private |
| Base protected members become | Protected | Protected | Private |
| Base private members | Not directly accessible | Not directly accessible | Not directly accessible |
| Default for class | No | No | Yes |
| Default for struct | Yes | No | No |

---

## 17. Important One-Liners for BPSC TRE 4.0

1. Inheritance is a mechanism of acquiring properties of an existing class.
2. The existing class is called the base class.
3. The new class is called the derived class.
4. Base class is also known as parent class or superclass.
5. Derived class is also known as child class or subclass.
6. Inheritance supports code reusability.
7. C++ supports single inheritance.
8. C++ supports multiple inheritance.
9. C++ supports multilevel inheritance.
10. C++ supports hierarchical inheritance.
11. C++ supports hybrid inheritance.
12. Single inheritance has one direct base class.
13. Multiple inheritance has more than one direct base class.
14. Multilevel inheritance forms an inheritance chain.
15. Hierarchical inheritance has multiple derived classes sharing one base class.
16. Hybrid inheritance combines multiple inheritance structures.
17. Multipath inheritance provides more than one path to a common base class.
18. Multiple inheritance can cause ambiguity.
19. The scope resolution operator can resolve member-name ambiguity.
20. Public inheritance preserves public and protected access levels.
21. Protected inheritance converts inherited public members into protected members.
22. Private inheritance converts inherited public and protected members into private members.
23. Private base-class members cannot be directly accessed by derived-class member functions.
24. The default inheritance mode of a class is private.
25. The default inheritance mode of a struct is public.
26. The default member access of a class is private.
27. The default member access of a struct is public.
28. A virtual base class helps avoid duplicate common base-class subobjects.
29. Virtual inheritance is used to solve the diamond problem.
30. The diamond problem occurs in a particular form of multiple inheritance.
31. Without virtual inheritance, a derived class may contain two copies of a common base class.
32. With virtual inheritance, the most-derived object shares one virtual base-class subobject.
33. Base-class constructors execute before derived-class constructors.
34. Derived-class destructors execute before base-class destructors.
35. Constructors of direct base classes execute in declaration order.
36. Destructors execute in reverse construction order.
37. Virtual base classes are initialized before non-virtual direct base classes.
38. Inheritance is declared using a colon (`:`).
39. The `public` keyword is used for public inheritance.
40. The `protected` keyword is used for protected inheritance.
41. The `private` keyword is used for private inheritance.
42. A derived class can add new data members and member functions.
43. A derived class can define functions with the same name as base-class functions.
44. A base class can have more than one derived class.
45. A derived class can inherit from more than one base class.
46. Virtual inheritance is different from a virtual function.
47. Virtual inheritance controls base-class subobject sharing.
48. Virtual functions support runtime polymorphism.
49. A base-class constructor cannot be inherited as an ordinary member function in the same way as normal member functions.
50. C++ provides the `using` declaration to make selected base-class constructors available in a derived class.

---

## 18. Quick Revision Table

| Concept | Key Point |
|---|---|
| Inheritance | Acquiring properties of another class |
| Base Class | Parent or superclass |
| Derived Class | Child or subclass |
| Single Inheritance | One base class |
| Multiple Inheritance | Multiple base classes |
| Multilevel Inheritance | Chain of inheritance |
| Hierarchical Inheritance | One base, multiple derived classes |
| Hybrid Inheritance | Combination of inheritance types |
| Multipath Inheritance | Multiple paths to a common base |
| Public Inheritance | Public remains public |
| Protected Inheritance | Public becomes protected |
| Private Inheritance | Public becomes private |
| Default class inheritance | Private |
| Default struct inheritance | Public |
| Virtual Base Class | Avoids duplicate common base subobjects |
| Diamond Problem | Ambiguity due to multiple inheritance paths |
| Constructor Order | Base before derived |
| Destructor Order | Derived before base |
| Scope Resolution (`::`) | Resolves member-name ambiguity |

---

## 19. Most Important Topics for BPSC TRE 4.0

Focus especially on these topics:

1. Definition and advantages of inheritance.
2. Base class and derived class.
3. Types of inheritance with diagrams.
4. Single, multiple, multilevel and hierarchical inheritance.
5. Hybrid and multipath inheritance.
6. Public, private and protected inheritance.
7. Default access and inheritance modes.
8. Ambiguity in multiple inheritance.
9. Scope resolution operator.
10. Virtual base class.
11. Diamond problem and its solution.
12. Constructor execution order in inheritance.
13. Destructor execution order in inheritance.
14. Difference between multiple and multipath inheritance.
15. Difference between virtual inheritance and virtual functions.

---

**The Dheeraj Academy | Learn Concepts, Practice Questions, Achieve Success!**
