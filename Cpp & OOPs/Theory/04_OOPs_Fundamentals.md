**The Dheeraj Academy | C++ & OOPs | BPSC TRE 4.0**

# Chapter-4: Object-Oriented Programming Fundamentals

## 1. Introduction to Object-Oriented Programming (OOP)

Object-Oriented Programming (OOP) is a programming approach based on the concepts of **classes and objects**.

It organizes a program around objects rather than only functions and procedures.

An object contains:
- Data (attributes or properties).
- Functions (methods or behaviours).

C++ supports both procedural programming and object-oriented programming.

### Example

Consider a Student object.

**Data Members:**
- Roll Number
- Name
- Marks

**Member Functions:**
- Display Details
- Calculate Result
- Update Marks

```text
             STUDENT OBJECT
        +-----------------------+
        |      Data             |
        |-----------------------|
        | Roll Number           |
        | Name                  |
        | Marks                 |
        |-----------------------|
        |     Functions         |
        |-----------------------|
        | Display Details()     |
        | Calculate Result()    |
        | Update Marks()        |
        +-----------------------+
```

### Important Characteristics of OOP

1. Programs are organized around objects.
2. Data and functions are grouped together.
3. Supports data hiding and encapsulation.
4. Supports inheritance.
5. Supports polymorphism.
6. Supports abstraction.
7. Helps in code reusability and modularity.

---

## 2. Procedural Programming vs Object-Oriented Programming

### Procedural Programming

Procedural programming is a programming approach in which a program is organized around procedures or functions.

It focuses mainly on the sequence of operations performed on data.

Examples: C, Pascal and early procedural programming styles.

### Object-Oriented Programming

Object-oriented programming organizes a program around classes and objects.

It combines data and the functions that operate on that data.

Examples: C++, Java and C#.

### Difference Between Procedural and Object-Oriented Programming

| Procedural Programming | Object-Oriented Programming |
|---|---|
| Focuses on functions and procedures. | Focuses on objects and classes. |
| Follows a function-oriented approach. | Follows an object-oriented approach. |
| Data and functions are generally separate. | Data and functions are grouped into classes. |
| Provides less direct support for data hiding. | Supports data hiding through access control. |
| Code reusability is commonly achieved through functions. | Supports reusability through inheritance and composition. |
| Top-down design is commonly associated with it. | Bottom-up design is commonly associated with it. |
| Suitable for many computation-oriented programs. | Useful for modeling complex systems. |
| Example: C. | Example: C++, Java. |

**Important:** These are general conceptual differences. Modern programming languages can support multiple programming styles.

---

## 3. Basic Concepts of OOP

The major concepts of object-oriented programming are:

1. Class
2. Object
3. Encapsulation
4. Data Hiding
5. Abstraction
6. Inheritance
7. Polymorphism
8. Dynamic Binding
9. Message Passing

---

## 4. Class

A class is a user-defined data type that acts as a blueprint for creating objects.

It defines the data members and member functions that its objects can have.

### Syntax

```cpp
class ClassName
{
    // Data members

    // Member functions
};
```

### Example

```cpp
#include <iostream>
using namespace std;

class Student
{
public:
    int rollNo;
    string name;

    void display()
    {
        cout << rollNo << " " << name;
    }
};

int main()
{
    Student s1;

    s1.rollNo = 101;
    s1.name = "Dheeraj";

    s1.display();

    return 0;
}
```

**Output:**

```text
101 Dheeraj
```

### Important Points

1. A class is a blueprint for objects.
2. A class is declared using the `class` keyword.
3. A class can contain data members and member functions.
4. A class definition ends with a semicolon.
5. Class members can have different access specifiers.
6. Memory for non-static data members is generally allocated as part of each object when an object is created.

---

## 5. Object

An object is an instance of a class.

It represents a real-world entity and has state and behaviour.

### Example

```cpp
class Student
{
public:
    int rollNo;
};

int main()
{
    Student s1;
    Student s2;
}
```

Here:
- `Student` is a class.
- `s1` is an object.
- `s2` is another object.

### Characteristics of an Object

1. Identity: Each object has its own identity.
2. State: Represented by its data members.
3. Behaviour: Represented by its member functions.

### Class vs Object

| Class | Object |
|---|---|
| Blueprint or template. | Instance of a class. |
| Defines properties and behaviours. | Contains actual data and uses defined behaviours. |
| Logical definition. | Runtime entity. |
| One class can create multiple objects. | Each object belongs to a class. |
| Defines the structure of objects. | Occupies memory for its non-static data members and associated object state. |

---

## 6. Data Members and Member Functions

### Data Members

Variables declared inside a class are called data members.

They represent the properties or state of an object.

Example:

```cpp
class Student
{
public:
    int rollNo;
    float marks;
};
```

Here, `rollNo` and `marks` are data members.

### Member Functions

Functions declared inside a class are called member functions.

They define the behaviour of objects.

Example:

```cpp
class Student
{
public:
    void display()
    {
        cout << "Student Details";
    }
};
```

Here, `display()` is a member function.

### Difference Between Data Members and Member Functions

| Data Members | Member Functions |
|---|---|
| Store object data. | Perform operations on object data. |
| Represent properties. | Represent behaviour. |
| Declared as variables. | Declared as functions. |
| Example: `int age;` | Example: `void display();` |

---

## 7. Access Specifiers

Access specifiers define the accessibility of class members.

C++ provides three main access specifiers:

1. Public
2. Private
3. Protected

### 7.1 Public

Members declared as `public` can be accessed from outside the class through an accessible object or reference.

Example:

```cpp
class Student
{
public:
    int age;
};

int main()
{
    Student s1;

    s1.age = 20;

    return 0;
}
```

### 7.2 Private

Members declared as `private` can be accessed directly only by member functions and friends of the class.

Example:

```cpp
class Student
{
private:
    int age;

public:
    void setAge(int a)
    {
        age = a;
    }
};
```

The private variable `age` cannot be accessed directly from outside the class.

### 7.3 Protected

Protected members can be accessed by member functions and friends of the class and by suitable derived-class members, subject to inheritance access rules.

Example:

```cpp
class Base
{
protected:
    int x;
};

class Derived : public Base
{
public:
    void display()
    {
        x = 10;
        cout << x;
    }
};
```

### Difference Between Public, Private and Protected

| Access Specifier | Inside Same Class | Derived Class | Outside Class |
|---|---|---|---|
| Public | Yes | Yes | Yes |
| Private | Yes | No direct access | No |
| Protected | Yes | Yes, subject to inheritance rules | No direct access |

**Important:** A friend function or friend class can access private and protected members of the class that declares it as a friend.

### Default Access Specifiers

| Structure | Default Access |
|---|---|
| `class` | Private |
| `struct` | Public |
| `union` | Public |

**Exam Point:** In C++, members of a class are private by default, whereas members of a structure are public by default.

---

## 8. Encapsulation

Encapsulation is the process of combining data members and member functions into a single unit called a class.

It also supports controlled access to data through the class interface.

### Example

```cpp
#include <iostream>
using namespace std;

class BankAccount
{
private:
    int balance;

public:
    void setBalance(int amount)
    {
        if (amount >= 0)
        {
            balance = amount;
        }
    }

    int getBalance()
    {
        return balance;
    }
};

int main()
{
    BankAccount account;

    account.setBalance(5000);

    cout << account.getBalance();

    return 0;
}
```

**Output:**

```text
5000
```

### Advantages of Encapsulation

1. Combines data and functions.
2. Improves code organization.
3. Supports controlled access.
4. Improves maintainability.
5. Reduces unintended modification of data.

---

## 9. Data Hiding

Data hiding means restricting direct access to the internal data of a class.

It is commonly implemented using the `private` and `protected` access specifiers.

### Example

```cpp
#include <iostream>
using namespace std;

class Employee
{
private:
    int salary;

public:
    void setSalary(int s)
    {
        if (s > 0)
        {
            salary = s;
        }
    }

    int getSalary()
    {
        return salary;
    }
};

int main()
{
    Employee e;

    e.setSalary(30000);

    cout << e.getSalary();

    return 0;
}
```

**Output:**

```text
30000
```

Here, `salary` cannot be directly accessed from outside the class.

### Advantages of Data Hiding

1. Protects internal data from direct external access.
2. Allows controlled modification.
3. Improves security and reliability.
4. Reduces dependency on internal implementation.

---

## 10. Abstraction

Abstraction means showing essential features while hiding unnecessary implementation details.

It focuses on what an object does rather than how it does it.

### Real-Life Example

Consider an ATM machine.

A user can:
- Withdraw money.
- Check balance.
- Change PIN.

The user does not need to know the internal banking operations or communication mechanisms.

### C++ Example

```cpp
#include <iostream>
using namespace std;

class ATM
{
private:
    int balance = 10000;

public:
    void withdraw(int amount)
    {
        if (amount > 0 && amount <= balance)
        {
            balance -= amount;

            cout << "Withdrawal Successful";
        }
        else
        {
            cout << "Invalid Amount";
        }
    }
};

int main()
{
    ATM a;

    a.withdraw(2000);

    return 0;
}
```

**Output:**

```text
Withdrawal Successful
```

The user interacts with the public `withdraw()` function without directly accessing the internal balance.

### Advantages of Abstraction

1. Hides implementation details.
2. Reduces complexity.
3. Improves program organization.
4. Makes systems easier to maintain.
5. Provides a simple interface to users.

---

## 11. Encapsulation vs Data Hiding vs Abstraction

These concepts are related but have different meanings.

| Encapsulation | Data Hiding | Abstraction |
|---|---|---|
| Combines data and functions into a class. | Restricts direct access to internal data. | Shows essential features and hides implementation details. |
| Focuses on grouping. | Focuses on access restriction. | Focuses on essential functionality. |
| Achieved using classes. | Commonly achieved using access specifiers. | Achieved through interfaces and suitable class designs. |
| Helps organize code. | Protects internal data. | Reduces complexity. |

**Important Exam Point:**

- Encapsulation = Binding data and functions together.
- Data Hiding = Restricting direct access to data.
- Abstraction = Hiding implementation details and showing essential features.

---

## 12. Inheritance

Inheritance is an OOP feature in which one class acquires properties and behaviours from another class.

It supports code reusability and hierarchical classification.

### Important Terminology

**Base Class:** The class whose members are inherited.

**Derived Class:** The class that inherits from another class.

### Syntax

```cpp
class Base
{
    // Base class members
};

class Derived : public Base
{
    // Derived class members
};
```

### Example

```cpp
#include <iostream>
using namespace std;

class Animal
{
public:
    void eat()
    {
        cout << "Eating";
    }
};

class Dog : public Animal
{
public:
    void bark()
    {
        cout << " Barking";
    }
};

int main()
{
    Dog d;

    d.eat();
    d.bark();

    return 0;
}
```

**Output:**

```text
Eating Barking
```

Here:
- `Animal` is the base class.
- `Dog` is the derived class.
- `Dog` inherits the public member function `eat()`.

### Advantages of Inheritance

1. Code reusability.
2. Reduces code duplication.
3. Supports hierarchical classification.
4. Makes software easier to extend.
5. Supports run-time polymorphism when combined with virtual functions.

### Important Points

- A derived class inherits accessible base-class members.
- Private base-class members are not directly accessible in the derived class.
- Constructors are not inherited as ordinary member functions, although C++ provides inherited-constructor declarations.
- Destructors are not inherited as ordinary member functions.
- C++ supports multiple inheritance.

---

## 13. Types of Inheritance

C++ supports several forms of inheritance.

### 13.1 Single Inheritance

When one derived class inherits from one base class, it is called single inheritance.

```text
       Base
         |
         v
      Derived
```

Example:

```cpp
class A
{
};

class B : public A
{
};
```

### 13.2 Multiple Inheritance

When one derived class inherits from more than one base class, it is called multiple inheritance.

```text
    A       B
     \     /
      \   /
       \ /
        C
```

Example:

```cpp
class A
{
};

class B
{
};

class C : public A, public B
{
};
```

### 13.3 Multilevel Inheritance

When a class is derived from another derived class, it is called multilevel inheritance.

```text
       A
       |
       v
       B
       |
       v
       C
```

Example:

```cpp
class A
{
};

class B : public A
{
};

class C : public B
{
};
```

### 13.4 Hierarchical Inheritance

When multiple derived classes inherit from the same base class, it is called hierarchical inheritance.

```text
          A
        /   \
       /     \
      B       C
```

Example:

```cpp
class A
{
};

class B : public A
{
};

class C : public A
{
};
```

### 13.5 Hybrid Inheritance

A combination of two or more types of inheritance is called hybrid inheritance.

Example:

```text
          A
         / \
        B   C
         \ /
          D
```

### 13.6 Multipath Inheritance

When a derived class inherits the same base class through multiple paths, it is called multipath inheritance.

Example:

```text
          A
         / \
        B   C
         \ /
          D
```

Here, `D` can receive two paths to members originating from `A`.

This may create ambiguity, which can be resolved using virtual inheritance where appropriate.

### Summary of Inheritance Types

| Type | Description |
|---|---|
| Single | One base class and one derived class. |
| Multiple | One derived class inherits from multiple base classes. |
| Multilevel | A class derives from another derived class. |
| Hierarchical | Multiple derived classes inherit from one base class. |
| Hybrid | Combination of inheritance types. |
| Multipath | Same base class is inherited through multiple paths. |

---

## 14. Polymorphism

Polymorphism means "many forms".

It allows the same interface or operation to behave differently in different situations.

In C++, polymorphism is mainly classified into:

1. Compile-Time Polymorphism
2. Run-Time Polymorphism

### 14.1 Compile-Time Polymorphism

Compile-time polymorphism is resolved during compilation.

It is also called static polymorphism or early binding in common OOP terminology.

Examples:

- Function Overloading
- Operator Overloading
- Templates

**Example: Function Overloading**

```cpp
#include <iostream>
using namespace std;

class Calculator
{
public:
    int add(int a, int b)
    {
        return a + b;
    }

    float add(float a, float b)
    {
        return a + b;
    }
};

int main()
{
    Calculator c;

    cout << c.add(10, 20) << endl;
    cout << c.add(2.5f, 3.5f);

    return 0;
}
```

**Output:**

```text
30
6
```

### 14.2 Run-Time Polymorphism

Run-time polymorphism is achieved using inheritance and virtual functions.

The function call is resolved at run time when a virtual function is invoked through a base-class pointer or reference.

**Example:**

```cpp
#include <iostream>
using namespace std;

class Animal
{
public:
    virtual void sound()
    {
        cout << "Animal Sound";
    }
};

class Dog : public Animal
{
public:
    void sound() override
    {
        cout << "Dog Barks";
    }
};

int main()
{
    Animal *ptr;

    Dog d;

    ptr = &d;

    ptr->sound();

    return 0;
}
```

**Output:**

```text
Dog Barks
```

### Compile-Time vs Run-Time Polymorphism

| Compile-Time Polymorphism | Run-Time Polymorphism |
|---|---|
| Resolved during compilation. | Resolved at run time. |
| Also called static polymorphism. | Also called dynamic polymorphism. |
| Commonly associated with early binding. | Commonly associated with late binding. |
| Examples: function and operator overloading. | Commonly achieved using virtual functions and overriding. |
| Does not require inheritance. | Requires inheritance for ordinary virtual-function overriding. |

---

## 15. Dynamic Binding

Dynamic binding means determining which overridden virtual function implementation to execute at run time.

It is associated with run-time polymorphism.

### Example

```cpp
#include <iostream>
using namespace std;

class Base
{
public:
    virtual void display()
    {
        cout << "Base Class";
    }
};

class Derived : public Base
{
public:
    void display() override
    {
        cout << "Derived Class";
    }
};

int main()
{
    Derived d;

    Base &ref = d;

    ref.display();

    return 0;
}
```

**Output:**

```text
Derived Class
```

**Explanation:**

- `ref` is a base-class reference.
- It refers to a derived-class object.
- Since `display()` is virtual, the derived-class implementation is called.

### Important Points

1. Dynamic binding is associated with virtual functions.
2. It supports run-time polymorphism.
3. The actual object type determines the overridden function called.
4. It is commonly used through base-class pointers and references.

---

## 16. Message Passing

Message passing is a mechanism through which objects communicate with each other by invoking functions or methods.

In C++, one object can communicate with another by calling its public member functions.

### Example

```cpp
#include <iostream>
using namespace std;

class Message
{
public:
    void display()
    {
        cout << "Hello from Object";
    }
};

int main()
{
    Message m;

    m.display();

    return 0;
}
```

**Output:**

```text
Hello from Object
```

Here, the function call `m.display()` represents a message sent to the object `m`.

### Components of Message Passing

1. Sender: Object that sends the message.
2. Receiver: Object that receives the message.
3. Method: Function executed in response to the message.
4. Arguments: Values passed with the message, if any.

### Advantages

- Supports communication between objects.
- Encourages modular design.
- Helps separate responsibilities.
- Supports object-oriented system design.

---

## 17. Advantages of OOP

1. **Reusability:** Inheritance and composition allow code reuse.
2. **Modularity:** Programs can be divided into classes and objects.
3. **Data Security:** Access control helps protect internal data.
4. **Maintainability:** Changes can often be isolated within classes.
5. **Extensibility:** New functionality can be added through suitable class designs.
6. **Abstraction:** Hides unnecessary implementation details.
7. **Polymorphism:** Supports different behaviours through a common interface.
8. **Real-World Modeling:** Objects can represent real-world entities.

## 18. Applications of OOP

OOP is commonly used in:

1. Banking Systems
2. Banking and Financial Applications
3. Database Management Systems
4. Real-Time Systems
5. Simulation and Modeling
6. Game Development
7. GUI Applications
8. Enterprise Software
9. Web Applications
10. Mobile Applications
11. CAD/CAM Software
12. Scientific and Engineering Applications

---

## 19. Important OOP Concepts at a Glance

| Concept | Meaning |
|---|---|
| Class | Blueprint for creating objects. |
| Object | Instance of a class. |
| Data Member | Variable declared in a class. |
| Member Function | Function declared in a class. |
| Encapsulation | Combining data and functions into a single unit. |
| Data Hiding | Restricting direct access to internal data. |
| Abstraction | Showing essential features and hiding implementation details. |
| Inheritance | Acquiring features from another class. |
| Polymorphism | One interface or operation having multiple forms. |
| Dynamic Binding | Resolving virtual function calls at run time. |
| Message Passing | Communication between objects through method calls. |

---

## 20. Important Differences for BPSC TRE 4.0

### Class vs Object

| Class | Object |
|---|---|
| Blueprint. | Instance. |
| Defines structure and behaviour. | Has actual state and identity. |
| One class can create many objects. | Created from a class. |

### Encapsulation vs Abstraction

| Encapsulation | Abstraction |
|---|---|
| Combines data and functions. | Hides implementation details. |
| Focuses on grouping and controlled access. | Focuses on essential features. |
| Implemented using classes and access control. | Implemented through suitable interfaces and class design. |

### Inheritance vs Polymorphism

| Inheritance | Polymorphism |
|---|---|
| Allows a class to acquire features from another class. | Allows different behaviours through a common interface or operation. |
| Supports code reuse. | Supports flexibility and extensibility. |
| Uses base and derived classes. | Can be compile-time or run-time. |

### Static Binding vs Dynamic Binding

| Static Binding | Dynamic Binding |
|---|---|
| Resolved at compile time. | Resolved at run time. |
| Commonly associated with non-virtual calls and overloading. | Associated with virtual function dispatch. |
| Also called early binding. | Also called late binding. |

---

## 21. Important One-Liners for BPSC TRE 4.0

1. OOP stands for Object-Oriented Programming.
2. C++ supports procedural and object-oriented programming.
3. OOP is based mainly on classes and objects.
4. A class is a blueprint for creating objects.
5. An object is an instance of a class.
6. A class is declared using the `class` keyword.
7. A class definition ends with a semicolon.
8. Data members represent the state of an object.
9. Member functions represent the behaviour of an object.
10. A class can contain data members and member functions.
11. The default access specifier of a class is private.
12. The default access specifier of a structure is public.
13. C++ provides public, private and protected access specifiers.
14. Public members can be accessed through accessible objects from outside the class.
15. Private members cannot be directly accessed from outside the class.
16. Protected members can be accessed by suitable derived-class members.
17. Encapsulation combines data and functions into a single unit.
18. Data hiding restricts direct access to internal data.
19. Abstraction hides implementation details and exposes essential features.
20. Encapsulation and abstraction are related but different concepts.
21. Inheritance allows a derived class to acquire accessible members of a base class.
22. The class being inherited from is called the base class.
23. The inheriting class is called the derived class.
24. Inheritance supports code reusability.
25. C++ supports single inheritance.
26. C++ supports multiple inheritance.
27. C++ supports multilevel inheritance.
28. C++ supports hierarchical inheritance.
29. Hybrid inheritance combines multiple inheritance forms.
30. Multipath inheritance can create ambiguity.
31. Virtual inheritance can help solve the diamond inheritance problem.
32. Polymorphism means many forms.
33. Polymorphism is mainly classified into compile-time and run-time polymorphism.
34. Function overloading is an example of compile-time polymorphism.
35. Operator overloading is an example of compile-time polymorphism.
36. Templates support compile-time generic programming.
37. Virtual functions support run-time polymorphism.
38. Dynamic binding is associated with virtual functions.
39. Static binding is also called early binding.
40. Dynamic binding is also called late binding.
41. Function overriding is commonly used with run-time polymorphism.
42. Message passing allows objects to communicate through method calls.
43. An object has identity, state and behaviour.
44. A class defines the structure and behaviour of its objects.
45. Private members are not directly accessible in a derived class.
46. A friend function can access private and protected members of the class that declares it as a friend.
47. C++ uses the `public` keyword to declare publicly accessible members.
48. C++ uses the `private` keyword to restrict direct access.
49. C++ uses the `protected` keyword for protected access.
50. OOP improves modularity, maintainability and reusability.

---

## 22. Quick Revision Table

| Topic | Important Point |
|---|---|
| OOP | Programming based on objects and classes |
| Class | Blueprint |
| Object | Instance of class |
| Data Members | Store state |
| Member Functions | Define behaviour |
| Public | Accessible through public interface |
| Private | Restricted direct access |
| Protected | Accessible in suitable derived-class contexts |
| Encapsulation | Binding data and functions |
| Data Hiding | Restricting access to internal data |
| Abstraction | Hiding implementation details |
| Inheritance | Reusing features of another class |
| Single Inheritance | One base class |
| Multiple Inheritance | Multiple base classes |
| Multilevel Inheritance | Chain of inheritance |
| Hierarchical Inheritance | One base, multiple derived classes |
| Hybrid Inheritance | Combination of inheritance types |
| Multipath Inheritance | Multiple paths to same base |
| Polymorphism | Many forms |
| Compile-Time Polymorphism | Overloading |
| Run-Time Polymorphism | Virtual functions |
| Dynamic Binding | Run-time function resolution |
| Message Passing | Communication through method calls |

---

## 23. Important Topics for BPSC TRE 4.0

Focus especially on the following topics:

1. Procedural Programming vs OOP.
2. Features and characteristics of OOP.
3. Class vs Object.
4. Data Members vs Member Functions.
5. Public, Private and Protected.
6. Default access specifiers in class and struct.
7. Encapsulation vs Data Hiding vs Abstraction.
8. Advantages and applications of OOP.
9. Base Class vs Derived Class.
10. Types of Inheritance.
11. Multiple and Multipath Inheritance.
12. Diamond Problem and Virtual Inheritance.
13. Compile-Time vs Run-Time Polymorphism.
14. Function Overloading vs Function Overriding.
15. Static Binding vs Dynamic Binding.
16. Message Passing.

**Exam Tip:** Pay special attention to the differences between encapsulation, abstraction and data hiding, the types of inheritance, access specifiers, and compile-time versus run-time polymorphism. These are important conceptual areas for BPSC TRE PGT Computer Science.

---

**The Dheeraj Academy | Making Complex Concepts Simple**
