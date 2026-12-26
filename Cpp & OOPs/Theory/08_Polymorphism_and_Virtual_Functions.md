**The Dheeraj Academy | C++ & OOPs | BPSC TRE 4.0**

# Chapter 8: Polymorphism and Virtual Functions

## 1. Introduction to Polymorphism

Polymorphism is one of the fundamental features of Object-Oriented Programming (OOP).

The word polymorphism is derived from two Greek words:

- **Poly:** Many
- **Morph:** Forms

Polymorphism means **one name with many forms**.

It allows the same function, operator, or interface to behave differently in different situations.

**Example from real life:**

A person can perform different roles:
- As a teacher, the person teaches students.
- As a parent, the person takes care of children.
- As an employee, the person performs professional duties.

Similarly, in C++, the same function name can perform different operations depending on the arguments or the object involved.

### Types of Polymorphism

C++ supports two major types of polymorphism:

1. Compile-Time Polymorphism (Static Polymorphism)
2. Run-Time Polymorphism (Dynamic Polymorphism)

```text
                 Polymorphism
                      |
          -------------------------
          |                       |
   Compile-Time               Run-Time
   Polymorphism              Polymorphism
          |                       |
   ----------------        ----------------
   |              |        |              |
Function       Operator  Function       Virtual
Overloading   Overloading Overriding    Functions
```

---

## 2. Compile-Time Polymorphism

Compile-time polymorphism is a type of polymorphism in which the compiler determines which function or operator should be used during compilation.

It is also called:
- Static Polymorphism
- Early Binding
- Static Binding

### Techniques of Compile-Time Polymorphism

1. Function Overloading
2. Operator Overloading

### Example

```cpp
#include <iostream>
using namespace std;

class Calculator {
public:
    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
};

int main() {
    Calculator obj;

    cout << obj.add(10, 20) << endl;
    cout << obj.add(10, 20, 30);

    return 0;
}
```

**Output:**

```text
30
60
```

The compiler selects the appropriate `add()` function based on the number of arguments.

---

## 3. Run-Time Polymorphism

Run-time polymorphism is a type of polymorphism in which the function to be executed is determined at runtime.

It is also called:
- Dynamic Polymorphism
- Late Binding
- Dynamic Binding

It is generally achieved through:
1. Function Overriding
2. Virtual Functions

### Example

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void sound() {
        cout << "Animal makes a sound" << endl;
    }
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Dog barks" << endl;
    }
};

int main() {
    Animal *ptr;

    Dog d;
    ptr = &d;

    ptr->sound();

    return 0;
}
```

**Output:**

```text
Dog barks
```

Explanation:

- `Animal` is the base class.
- `Dog` is the derived class.
- `sound()` is declared virtual in the base class.
- The base-class pointer points to a derived-class object.
- The derived-class version is called at runtime.

---

## 4. Difference Between Compile-Time and Run-Time Polymorphism

| Compile-Time Polymorphism | Run-Time Polymorphism |
|---|---|
| Resolved during compilation. | Resolved during program execution. |
| Also called static polymorphism. | Also called dynamic polymorphism. |
| Uses early binding. | Uses late binding. |
| Commonly achieved through function overloading. | Commonly achieved through virtual functions and overriding. |
| Operator overloading is another technique. | Requires a suitable inheritance and virtual-function relationship. |
| Generally does not require dynamic dispatch. | Uses dynamic dispatch for virtual calls. |

---

## 5. Function Overloading

Function overloading means defining multiple functions with the same name but different parameter lists in the same scope.

The compiler selects the appropriate function based on the arguments supplied.

### Example

```cpp
#include <iostream>
using namespace std;

class Calculator {
public:
    int add(int a, int b) {
        return a + b;
    }

    float add(float a, float b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
};

int main() {
    Calculator obj;

    cout << obj.add(10, 20) << endl;
    cout << obj.add(2.5f, 3.5f) << endl;
    cout << obj.add(10, 20, 30);

    return 0;
}
```

**Output:**

```text
30
6
60
```

### Ways to Achieve Function Overloading

Functions can be overloaded by changing:

1. Number of parameters.
2. Types of parameters.
3. Order of parameter types.

### Example: Different Number of Parameters

```cpp
void display(int a);
void display(int a, int b);
```

### Example: Different Parameter Types

```cpp
void display(int a);
void display(float a);
```

### Example: Different Order of Parameters

```cpp
void show(int a, float b);
void show(float a, int b);
```

### Important Rules

- Function names must be the same.
- Parameter lists must differ.
- Return type alone cannot distinguish overloaded functions.
- Parameter names do not affect overloading.
- Default arguments may create ambiguity if overloads become equally viable.

**Invalid Overloading:**

```cpp
int add(int a, int b);
float add(int a, int b);
```

This is invalid because only the return type differs.

---

## 6. Function Overriding

Function overriding occurs when a derived class provides its own implementation of a virtual function declared in the base class.

It is an important technique for achieving run-time polymorphism.

### Example

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void sound() {
        cout << "Animal Sound" << endl;
    }
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Dog Barks" << endl;
    }
};

int main() {
    Dog d;

    d.sound();

    return 0;
}
```

**Output:**

```text
Dog Barks
```

### Important Points

1. Function overriding involves inheritance.
2. The derived class provides a new implementation of a base-class virtual function.
3. The function signature must match for ordinary overriding.
4. The `override` keyword helps the compiler verify that overriding is intended.
5. Run-time polymorphism occurs when a virtual function is called through a suitable base-class pointer or reference.

**Important:** The `override` keyword is optional, but using it is recommended.

### Function Overloading vs Function Overriding

| Function Overloading | Function Overriding |
|---|---|
| Same function name with different parameter lists. | Derived class provides a new implementation of a base-class virtual function. |
| Can occur in the same class. | Requires inheritance. |
| Parameter lists must differ. | Overridden function must have a matching signature, subject to language rules. |
| Commonly associated with compile-time polymorphism. | Supports run-time polymorphism when called virtually. |
| Does not require virtual functions. | Requires a virtual function in the base class for dynamic dispatch. |

---

## 7. Early Binding

Early binding means the function call is resolved at compile time.

It is also known as:
- Static Binding
- Static Dispatch
- Compile-Time Binding

### Example

```cpp
#include <iostream>
using namespace std;

class Test {
public:
    void display() {
        cout << "Early Binding";
    }
};

int main() {
    Test obj;
    obj.display();

    return 0;
}
```

**Output:**

```text
Early Binding
```

The compiler determines the function to be called during compilation.

### Characteristics

1. Binding takes place at compile time.
2. It is commonly associated with non-virtual function calls.
3. It is generally faster than dynamic dispatch.
4. It is also associated with function overloading.

---

## 8. Late Binding

Late binding means the function call is resolved at runtime.

It is also known as:
- Dynamic Binding
- Dynamic Dispatch
- Run-Time Binding

It is achieved through virtual functions in C++.

### Example

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    virtual void display() {
        cout << "Base Class";
    }
};

class Derived : public Base {
public:
    void display() override {
        cout << "Derived Class";
    }
};

int main() {
    Base *ptr;

    Derived d;
    ptr = &d;

    ptr->display();

    return 0;
}
```

**Output:**

```text
Derived Class
```

The function call is resolved according to the actual object type at runtime.

### Early Binding vs Late Binding

| Early Binding | Late Binding |
|---|---|
| Resolved at compile time. | Resolved at runtime. |
| Also called static binding. | Also called dynamic binding. |
| Generally associated with non-virtual calls. | Associated with virtual function calls. |
| Does not require dynamic dispatch. | Uses dynamic dispatch. |
| Usually has less dispatch overhead. | May involve runtime dispatch overhead. |

---

## 9. Virtual Functions

A virtual function is a member function declared in a base class using the `virtual` keyword.

It allows a derived class to override the function and supports run-time polymorphism.

### Syntax

```cpp
class Base {
public:
    virtual void display() {
        // Function body
    }
};
```

### Example

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    virtual void display() {
        cout << "Base Class" << endl;
    }
};

class Derived : public Base {
public:
    void display() override {
        cout << "Derived Class" << endl;
    }
};

int main() {
    Base *ptr;

    Derived d;
    ptr = &d;

    ptr->display();

    return 0;
}
```

**Output:**

```text
Derived Class
```

### Characteristics of Virtual Functions

1. Declared using the `virtual` keyword.
2. Usually declared in the base class.
3. Can be overridden in derived classes.
4. Support run-time polymorphism.
5. Called dynamically through a base-class pointer or reference.
6. Constructors cannot be virtual.
7. Destructors can be virtual.
8. Static member functions cannot be virtual.
9. A friend function cannot be virtual because it is not a member function.
10. Virtual functions can be private, protected or public.
11. A virtual function can be inherited by derived classes.
12. A derived class may override the virtual function or inherit its implementation.

**Exam Point:** Declaring a function virtual in the base class enables dynamic dispatch when the function is called through a base-class pointer or reference.

---

## 10. Pure Virtual Functions

A pure virtual function is a virtual function that is declared in a base class without providing a required implementation for ordinary use through that declaration.

It is declared using `= 0`.

### Syntax

```cpp
virtual void display() = 0;
```

### Example

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    virtual void area() = 0;
};

class Circle : public Shape {
public:
    void area() override {
        cout << "Area of Circle";
    }
};

int main() {
    Circle c;

    c.area();

    return 0;
}
```

**Output:**

```text
Area of Circle
```

### Important Points

1. A pure virtual function is declared using `= 0`.
2. It makes the class abstract.
3. A derived class must implement inherited pure virtual functions to become concrete.
4. A class can contain more than one pure virtual function.
5. An abstract class cannot be instantiated directly.
6. A pure virtual function can have a definition outside the class in C++, but the class remains abstract.

---

## 11. Abstract Classes

An abstract class is a class that contains at least one pure virtual function.

It is designed to act as a base class.

### Example

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void sound() = 0;
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Dog Barks";
    }
};

int main() {
    Dog d;

    d.sound();

    return 0;
}
```

**Output:**

```text
Dog Barks
```

### Important Characteristics

1. An abstract class contains at least one pure virtual function.
2. An object of an abstract class cannot be created directly.
3. A pointer or reference to an abstract class can be created.
4. Abstract classes are commonly used as base classes.
5. A derived class must implement all inherited pure virtual functions to become a concrete class.
6. An abstract class can contain constructors and destructors.
7. An abstract class can contain ordinary member functions and data members.

### Invalid Example

```cpp
class Shape {
public:
    virtual void area() = 0;
};

int main() {
    Shape s;  // Error: abstract class
}
```

### Valid Example

```cpp
Shape *ptr;
```

A pointer to an abstract class is valid, even though an object of that abstract class cannot be instantiated.

---

## 12. Virtual Destructor

A virtual destructor is a destructor declared using the `virtual` keyword.

It is especially important when deleting a derived-class object through a base-class pointer.

### Example Without Virtual Destructor

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    ~Base() {
        cout << "Base Destructor" << endl;
    }
};

class Derived : public Base {
public:
    ~Derived() {
        cout << "Derived Destructor" << endl;
    }
};

int main() {
    Base *ptr = new Derived();

    delete ptr;

    return 0;
}
```

Deleting a derived object through a base pointer when the base destructor is non-virtual results in undefined behaviour.

### Example With Virtual Destructor

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    virtual ~Base() {
        cout << "Base Destructor" << endl;
    }
};

class Derived : public Base {
public:
    ~Derived() {
        cout << "Derived Destructor" << endl;
    }
};

int main() {
    Base *ptr = new Derived();

    delete ptr;

    return 0;
}
```

**Output:**

```text
Derived Destructor
Base Destructor
```

### Why Is a Virtual Destructor Needed?

When a derived object is deleted through a base-class pointer, a virtual destructor ensures that the derived destructor is called first, followed by the base destructor.

### Important Points

1. A destructor can be virtual.
2. A constructor cannot be virtual.
3. A virtual destructor supports safe polymorphic deletion.
4. The destructor of the derived class executes before the base-class destructor.
5. If a class is intended to be used as a polymorphic base class and objects may be deleted through base pointers, its destructor should generally be virtual.

---

## 13. Static Binding vs Dynamic Binding

| Static Binding | Dynamic Binding |
|---|---|
| Also called early binding. | Also called late binding. |
| Resolved at compile time. | Resolved at runtime. |
| Commonly used with non-virtual functions. | Used with virtual functions. |
| Does not require runtime dispatch. | Uses runtime dispatch. |
| Generally has lower dispatch overhead. | May have runtime dispatch overhead. |
| Associated with compile-time polymorphism. | Associated with run-time polymorphism. |

---

## 14. Virtual Function vs Pure Virtual Function

| Virtual Function | Pure Virtual Function |
|---|---|
| Declared using `virtual`. | Declared using `virtual` and `= 0`. |
| Usually has an implementation in the base class. | Does not require a base-class implementation for ordinary overriding. |
| Does not make a class abstract by itself. | Makes the class abstract. |
| A derived class may inherit its implementation. | A concrete derived class must implement it if it remains inherited as pure. |
| Objects of the class may be created if no other abstract restriction exists. | Objects of the abstract class cannot be created directly. |

---

## 15. Virtual Function vs Function Overloading

| Virtual Function | Function Overloading |
|---|---|
| Supports run-time polymorphism. | Supports compile-time polymorphism. |
| Uses dynamic binding when called virtually. | Uses static overload resolution. |
| Commonly involves inheritance. | Can occur within the same class. |
| Uses virtual functions and overriding. | Uses functions with different parameter lists. |
| Function selection can depend on the actual object type. | Function selection depends on the arguments and overload resolution rules. |

---

## 16. Important Rules and Limitations of Virtual Functions

1. Constructors cannot be virtual.
2. Destructors can be virtual.
3. Static member functions cannot be virtual.
4. Friend functions cannot be virtual.
5. A virtual function can be private, protected or public.
6. A virtual function can be overridden in a derived class.
7. A virtual function remains virtual in derived classes.
8. A virtual function can be called using a base-class pointer.
9. A virtual function can be called using a base-class reference.
10. A virtual function called through an ordinary object uses the object's dynamic type, which is that object's own type.
11. A pure virtual function is declared using `= 0`.
12. A class with at least one pure virtual function is abstract.
13. An abstract class cannot be instantiated directly.
14. A pointer to an abstract class can be declared.
15. A derived class that does not implement inherited pure virtual functions remains abstract.
16. The `override` keyword helps detect incorrect overriding.
17. The `final` keyword can prevent further overriding of a virtual function.
18. Virtual function calls made from constructors and destructors do not dispatch to more-derived classes that are still under construction or have already been destroyed.
19. Default arguments of virtual functions are selected using the static type of the expression, while the function body is selected dynamically.
20. A virtual destructor is important for deleting derived objects through base-class pointers.

---

## 17. The `override` and `final` Keywords

### override Keyword

The `override` keyword indicates that a derived-class function is intended to override a virtual function from a base class.

**Example:**

```cpp
class Base {
public:
    virtual void display() {
    }
};

class Derived : public Base {
public:
    void display() override {
    }
};
```

If the function does not correctly override a base-class virtual function, the compiler reports an error.

### final Keyword

The `final` keyword prevents further overriding of a virtual function.

**Example:**

```cpp
class Base {
public:
    virtual void display() final {
    }
};
```

A derived class cannot override this function.

The `final` keyword can also prevent a class from being further derived.

```cpp
class A final {
};
```

No class can inherit from `A`.

---

## 18. Example: Complete Runtime Polymorphism

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    virtual void area() {
        cout << "Area of Shape" << endl;
    }

    virtual ~Shape() {
    }
};

class Rectangle : public Shape {
public:
    void area() override {
        cout << "Area of Rectangle = Length * Breadth" << endl;
    }
};

class Circle : public Shape {
public:
    void area() override {
        cout << "Area of Circle = 3.14 * r * r" << endl;
    }
};

int main() {
    Shape *ptr;

    Rectangle r;
    Circle c;

    ptr = &r;
    ptr->area();

    ptr = &c;
    ptr->area();

    return 0;
}
```

**Output:**

```text
Area of Rectangle = Length * Breadth
Area of Circle = 3.14 * r * r
```

Explanation:

- `Shape` is the base class.
- `Rectangle` and `Circle` are derived classes.
- Both derived classes override the virtual function `area()`.
- The base-class pointer points to different derived-class objects.
- The appropriate function is selected at runtime.

This is an example of run-time polymorphism.

---

## 19. Important One-Liners for BPSC TRE 4.0

1. Polymorphism means one name with many forms.
2. Polymorphism is a fundamental feature of OOP.
3. C++ supports compile-time and run-time polymorphism.
4. Compile-time polymorphism is also called static polymorphism.
5. Run-time polymorphism is also called dynamic polymorphism.
6. Function overloading supports compile-time polymorphism.
7. Operator overloading supports compile-time polymorphism.
8. Function overriding supports run-time polymorphism when used with virtual functions.
9. Early binding is resolved at compile time.
10. Late binding is resolved at runtime.
11. Early binding is also called static binding.
12. Late binding is also called dynamic binding.
13. A virtual function is declared using the `virtual` keyword.
14. Virtual functions support dynamic dispatch.
15. Virtual functions are commonly used with inheritance.
16. A virtual function can be overridden in a derived class.
17. The `override` keyword verifies intended overriding.
18. The `final` keyword can prevent further overriding.
19. A pure virtual function is declared using `= 0`.
20. A class with at least one pure virtual function is an abstract class.
21. An abstract class cannot be instantiated directly.
22. A pointer to an abstract class can be created.
23. An abstract class can contain constructors.
24. An abstract class can contain destructors.
25. An abstract class can contain ordinary member functions.
26. A derived class must implement inherited pure virtual functions to become concrete.
27. Constructors cannot be virtual.
28. Destructors can be virtual.
29. Static member functions cannot be virtual.
30. Friend functions cannot be virtual.
31. A virtual function can be private.
32. A virtual function can be protected.
33. A virtual function can be public.
34. A virtual destructor is useful for safe polymorphic deletion.
35. Derived-class destructors execute before base-class destructors.
36. A base-class pointer can point to a derived-class object.
37. A base-class reference can refer to a derived-class object.
38. A virtual function call through a base pointer can invoke the derived-class implementation.
39. A non-virtual function call through a base pointer uses the base-class version when the function is hidden in the derived class.
40. Function overloading requires different parameter lists.
41. Return type alone cannot distinguish overloaded functions.
42. Function overriding requires inheritance.
43. The `virtual` keyword is generally declared in the base class.
44. Virtual functions remain virtual in derived classes.
45. Pure virtual functions make a class abstract.
46. A derived class that does not implement an inherited pure virtual function remains abstract.
47. Dynamic binding is associated with run-time polymorphism.
48. Static binding is associated with compile-time resolution.
49. A virtual function called from a constructor does not dispatch to a more-derived override.
50. The default arguments of a virtual function call are determined by the static type.

---

## 20. Quick Revision Table

| Concept | Key Point |
|---|---|
| Polymorphism | One name, many forms |
| Compile-Time Polymorphism | Resolved during compilation |
| Run-Time Polymorphism | Resolved during execution |
| Function Overloading | Same name, different parameter lists |
| Operator Overloading | Giving operators additional meanings |
| Function Overriding | Derived class provides a new implementation |
| Early Binding | Static binding |
| Late Binding | Dynamic binding |
| Virtual Function | Supports dynamic dispatch |
| Pure Virtual Function | Declared using `= 0` |
| Abstract Class | Contains at least one pure virtual function |
| Virtual Destructor | Supports safe polymorphic deletion |
| Constructor | Cannot be virtual |
| Destructor | Can be virtual |
| Static Function | Cannot be virtual |
| Friend Function | Cannot be virtual |
| override | Checks intended overriding |
| final | Prevents further overriding or derivation |

---

## 21. Most Important Topics for BPSC TRE 4.0

Focus especially on these topics:

1. Definition and types of polymorphism.
2. Compile-time vs run-time polymorphism.
3. Function overloading and its rules.
4. Function overriding.
5. Early binding vs late binding.
6. Virtual functions and their characteristics.
7. Pure virtual functions.
8. Abstract classes and their properties.
9. Virtual destructors and their importance.
10. Constructor vs virtual destructor.
11. Static member functions and virtual functions.
12. Friend functions and virtual functions.
13. `override` and `final` keywords.
14. Runtime polymorphism using base-class pointers and references.
15. Output-based questions on virtual and non-virtual functions.

---

**The Dheeraj Academy | Learn Concepts, Practice Questions, Achieve Success!**
