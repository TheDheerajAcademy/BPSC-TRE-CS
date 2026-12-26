**The Dheeraj Academy | C++ & OOPs | BPSC TRE 4.0**

# Chapter 5: Classes and Objects

## 1. Introduction to Classes and Objects

C++ is an object-oriented programming language. The two fundamental concepts of OOP are **Class** and **Object**.

### Class

A class is a user-defined data type that combines data members and member functions into a single unit.

- It acts as a blueprint or template for creating objects.
- It defines the properties and behaviour of objects.
- Memory for non-static data members is allocated when objects are created.

### Object

An object is an instance of a class.

- It represents a real-world entity.
- It occupies memory for its non-static data members.
- It can access the public members of its class.

**Example:**

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    int rollNo;
    string name;

    void display() {
        cout << rollNo << " " << name;
    }
};

int main() {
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

### Difference Between Class and Object

| Class | Object |
|---|---|
| A class is a blueprint. | An object is an instance of a class. |
| It is a user-defined data type. | It is a variable of class type. |
| It defines data members and member functions. | It uses the members defined by the class. |
| A class definition itself does not allocate memory for ordinary non-static data members. | An object occupies memory for its non-static data members. |
| One class can create multiple objects. | Each object has its own non-static data members. |

---

## 2. Class Declaration

A class is declared using the `class` keyword.

**Syntax:**

```cpp
class ClassName {
    access_specifier:
        data_members;
        member_functions;
};
```

**Example:**

```cpp
class Employee {
private:
    int id;

public:
    void setId(int x) {
        id = x;
    }

    void display() {
        cout << id;
    }
};
```

Important points:

1. A class definition starts with the `class` keyword.
2. The class body is enclosed in curly braces.
3. A semicolon is required after the closing brace.
4. Access specifiers control the accessibility of class members.
5. Members are private by default in a class.

---

## 3. Object Creation

An object is created by declaring a variable of the class type.

**Syntax:**

```cpp
ClassName objectName;
```

**Example:**

```cpp
class Student {
public:
    int rollNo;
};

int main() {
    Student s1;
    Student s2;

    s1.rollNo = 10;
    s2.rollNo = 20;
}
```

Here, `s1` and `s2` are two separate objects of the `Student` class.

Each object has its own copy of non-static data members.

### Multiple Objects

```cpp
Student s1, s2, s3;
```

Three objects are created using a single declaration.

---

## 4. Accessing Class Members

Class members can be accessed using the dot (`.`) operator through an object.

**Syntax:**

```cpp
objectName.memberName;
```

**Example:**

```cpp
class Student {
public:
    int rollNo;

    void display() {
        cout << rollNo;
    }
};

int main() {
    Student s1;

    s1.rollNo = 101;
    s1.display();

    return 0;
}
```

### Operators Used to Access Members

| Operator | Purpose |
|---|---|
| Dot (`.`) | Access members using an object. |
| Arrow (`->`) | Access members using a pointer to an object. |
| Scope resolution (`::`) | Define or access class members in the appropriate scope. |

**Example using arrow operator:**

```cpp
Student s1;
Student *ptr = &s1;

ptr->rollNo = 101;
ptr->display();
```

The arrow operator is equivalent to:

```cpp
(*ptr).rollNo = 101;
```

---

## 5. Access Specifiers

Access specifiers determine how class members can be accessed.

C++ provides three main access specifiers:

1. Public
2. Private
3. Protected

### 5.1 Public

- Public members can be accessed from anywhere through an accessible object.
- They can be accessed inside and outside the class.

```cpp
class Student {
public:
    int rollNo;
};

int main() {
    Student s1;
    s1.rollNo = 101;
}
```

### 5.2 Private

- Private members can be accessed only by member functions and friends of the class.
- They cannot be accessed directly from outside the class.
- It is the default access specifier in a C++ class.

```cpp
class Student {
private:
    int rollNo;

public:
    void setRollNo(int x) {
        rollNo = x;
    }
};
```

The following statement is invalid:

```cpp
Student s1;
s1.rollNo = 101;  // Error: rollNo is private
```

### 5.3 Protected

- Protected members can be accessed inside the class and its derived classes.
- They cannot be accessed directly from outside the class through an ordinary object.
- They are useful in inheritance.

```cpp
class Base {
protected:
    int value;
};

class Derived : public Base {
public:
    void setValue() {
        value = 100;
    }
};
```

### Comparison of Access Specifiers

| Feature | Public | Private | Protected |
|---|---|---|---|
| Inside the same class | Yes | Yes | Yes |
| Outside the class | Yes | No | No |
| Inside derived class | Yes, if accessible through inheritance | No, directly | Yes, subject to inheritance mode |
| Default in class | No | Yes | No |

### Default Access Specifiers

| Declaration | Default Access |
|---|---|
| `class` | Private |
| `struct` | Public |
| `union` | Public |

**Important:** In C++, the default inheritance mode is also different:

- Class: Private inheritance by default.
- Struct: Public inheritance by default.

---

## 6. Member Functions

Member functions are functions declared inside a class. They define the behaviour of objects.

There are two common ways to define member functions.

### 6.1 Defining Member Function Inside the Class

A member function can be defined directly inside the class body.

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    void display() {
        cout << "Hello Student";
    }
};

int main() {
    Student s1;
    s1.display();

    return 0;
}
```

### 6.2 Defining Member Function Outside the Class

A member function can be declared inside the class and defined outside using the scope resolution operator (`::`).

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    void display();
};

void Student::display() {
    cout << "Hello Student";
}

int main() {
    Student s1;
    s1.display();

    return 0;
}
```

### Scope Resolution Operator (`::`)

The scope resolution operator specifies the class to which a member function belongs.

**Syntax:**

```cpp
return_type ClassName::functionName() {
    // Function body
}
```

### Difference Between Inside and Outside Definition

| Inside Class | Outside Class |
|---|---|
| Function is defined inside the class body. | Function is defined outside the class body. |
| No scope resolution operator is required. | Scope resolution operator is required. |
| Shorter for small functions. | Useful for larger functions and better separation of declaration and definition. |
| A function defined inside a class is implicitly inline. | A function defined outside is not automatically inline. |

**Exam Point:** A function defined inside a class is implicitly inline, but the compiler is not required to actually substitute its body at every call.

---

## 7. Static Data Members

A static data member is a class member shared by all objects of that class.

Important characteristics:

1. Only one copy of a static data member exists for the class.
2. It is shared by all objects.
3. It is associated with the class rather than a particular object.
4. It can be accessed using the class name and scope resolution operator.
5. It generally requires a definition outside the class in traditional C++.

**Example:**

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    static int count;

    Student() {
        count++;
    }
};

int Student::count = 0;

int main() {
    Student s1, s2, s3;

    cout << Student::count;

    return 0;
}
```

**Output:**
```text
3
```

Explanation:

- Three objects are created.
- Each constructor increases the shared static variable.
- Therefore, the final value is 3.

### Static Data Member vs Non-Static Data Member

| Static Data Member | Non-Static Data Member |
|---|---|
| Shared by all objects. | Each object has its own copy. |
| Associated with the class. | Associated with an individual object. |
| Can be accessed using the class name. | Normally accessed through an object. |
| Has static storage duration. | Its lifetime is tied to the object. |
| Only one shared copy exists. | Separate copies exist in different objects. |

**Important:** A static data member is not stored separately inside every object.

---

## 8. Static Member Functions

A static member function belongs to the class rather than an individual object.

Characteristics:

1. It can be called using the class name.
2. It can directly access only static members of the class.
3. It does not have a `this` pointer.
4. It can be called without creating an object.
5. It can also be called through an object, although class-name access is preferred.

**Example:**

```cpp
#include <iostream>
using namespace std;

class Test {
public:
    static int count;

    static void display() {
        cout << count;
    }
};

int Test::count = 100;

int main() {
    Test::display();

    return 0;
}
```

**Output:**
```text
100
```

### Why Cannot a Static Member Function Access Non-Static Members Directly?

A static member function is not associated with any particular object. Therefore, it has no implicit `this` pointer to identify which object's non-static data member should be accessed.

### Static Data Member vs Static Member Function

| Static Data Member | Static Member Function |
|---|---|
| Stores shared class data. | Performs an operation related to the class. |
| Shared by all objects. | Can be called without an object. |
| Has static storage duration. | Does not have a `this` pointer. |
| Accessed using class name. | Called using class name. |

---

## 9. Constant Data Members

A constant data member is declared using the `const` keyword.

Its value cannot be changed after initialization.

**Example:**

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    const int rollNo;

    Student(int r) : rollNo(r) {
    }

    void display() {
        cout << rollNo;
    }
};

int main() {
    Student s1(101);
    s1.display();

    return 0;
}
```

**Output:**
```text
101
```

### Important Points

1. A constant data member cannot be modified after initialization.
2. It should be initialized through a constructor initializer list.
3. It cannot be assigned a value later inside the constructor body.
4. Each object has its own constant data member unless it is also static.

**Incorrect example:**

```cpp
class Student {
    const int rollNo;

public:
    Student() {
        rollNo = 101;  // Error
    }
};
```

**Correct approach:**

```cpp
Student() : rollNo(101) {
}
```

### Static Constant Data Members

A static constant integral data member can traditionally be initialized inside the class using a constant expression. Modern C++ also provides `inline static` variables and `constexpr` members for suitable cases.

---

## 10. Constant Member Functions

A constant member function is declared by placing the `const` keyword after the function parameter list.

**Syntax:**

```cpp
return_type functionName() const {
    // Function body
}
```

Characteristics:

1. It cannot modify ordinary non-mutable data members.
2. It can access data members for reading.
3. It can be called by both const and non-const objects.
4. A const object can call only const member functions, apart from special language cases such as constructors and static functions.

**Example:**

```cpp
#include <iostream>
using namespace std;

class Student {
private:
    int rollNo;

public:
    Student(int r) {
        rollNo = r;
    }

    void display() const {
        cout << rollNo;
    }
};

int main() {
    const Student s1(101);
    s1.display();

    return 0;
}
```

**Output:**
```text
101
```

### Constant Object vs Constant Member Function

| Constant Object | Constant Member Function |
|---|---|
| Declared using `const` before the object type. | Declared using `const` after the parameter list. |
| Its state cannot be modified through that object. | Cannot modify ordinary non-mutable data members. |
| Can call only const member functions in normal member-function calls. | Can be called by const and non-const objects. |

**Important:** A const member function cannot modify ordinary data members, but a `mutable` data member can be modified even inside a const member function.

---

## 11. Array of Objects

An array of objects stores multiple objects of the same class.

**Syntax:**

```cpp
ClassName arrayName[size];
```

**Example:**

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    int rollNo;

    void display() {
        cout << rollNo << endl;
    }
};

int main() {
    Student s[3];

    s[0].rollNo = 101;
    s[1].rollNo = 102;
    s[2].rollNo = 103;

    for (int i = 0; i < 3; i++) {
        s[i].display();
    }

    return 0;
}
```

**Output:**
```text
101
102
103
```

Important points:

- Each array element is a separate object.
- Each object has its own non-static data members.
- Array elements are accessed using the index operator.
- Constructors are called for each object during array creation.

---

## 12. Objects as Function Arguments

An object can be passed to a function just like other variables.

There are three common approaches.

### 12.1 Passing Object by Value

A copy of the object is passed to the function.

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    int marks;
};

void display(Student s) {
    cout << s.marks;
}

int main() {
    Student s1;
    s1.marks = 90;

    display(s1);

    return 0;
}
```

**Output:**
```text
90
```

Changes made to the copied object do not directly modify the original object.

### 12.2 Passing Object by Reference

The function receives a reference to the original object.

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    int marks;
};

void update(Student &s) {
    s.marks = 100;
}

int main() {
    Student s1;
    s1.marks = 90;

    update(s1);

    cout << s1.marks;

    return 0;
}
```

**Output:**
```text
100
```

Changes made through the reference affect the original object.

### 12.3 Passing Object by Constant Reference

A const reference avoids copying while preventing modification through that reference.

```cpp
void display(const Student &s) {
    cout << s.marks;
}
```

This is commonly used when a function needs to read an object without modifying it.

### Comparison

| Method | Copy Created? | Can Modify Original Object? |
|---|---|---|
| Pass by value | Yes | No, not through the copied parameter |
| Pass by reference | No | Yes |
| Pass by const reference | No | No, through that reference |

---

## 13. Returning Objects from Functions

A function can return an object as its return value.

**Example:**

```cpp
#include <iostream>
using namespace std;

class Number {
public:
    int value;
};

Number createNumber() {
    Number n;
    n.value = 100;

    return n;
}

int main() {
    Number obj = createNumber();

    cout << obj.value;

    return 0;
}
```

**Output:**
```text
100
```

Important points:

1. A function can return an object by value.
2. The return type must be the class type or another compatible type.
3. Modern C++ compilers commonly use copy elision to avoid unnecessary copying.
4. Returning an object by value is generally safe because the returned object has its own lifetime.

---

## 14. Friend Functions

A friend function is a non-member function that is granted permission to access the private and protected members of a class.

It is declared inside the class using the `friend` keyword.

**Example:**

```cpp
#include <iostream>
using namespace std;

class Student {
private:
    int marks;

public:
    Student() {
        marks = 90;
    }

    friend void display(Student s);
};

void display(Student s) {
    cout << s.marks;
}

int main() {
    Student s1;

    display(s1);

    return 0;
}
```

**Output:**
```text
90
```

### Characteristics of Friend Functions

1. A friend function is not a member function of the class.
2. It is declared inside the class using the `friend` keyword.
3. It can access private and protected members of the class.
4. It is generally called like an ordinary function.
5. It does not have a `this` pointer.
6. It can be a friend of more than one class.

### Important Rules of Friendship

| Rule | Explanation |
|---|---|
| Not inherited | Friendship is not automatically inherited by derived classes. |
| Not transitive | If A is friend of B and B is friend of C, A is not automatically friend of C. |
| Not reciprocal | If A is friend of B, B is not automatically friend of A. |
| Non-member | A friend function is not a member of the class. |

**Exam Point:** A friend function can access private and protected members, but it does not become a member function.

---

## 15. Friend Classes

A friend class is a class that is allowed to access the private and protected members of another class.

**Example:**

```cpp
#include <iostream>
using namespace std;

class A {
private:
    int value = 100;

    friend class B;
};

class B {
public:
    void display(A obj) {
        cout << obj.value;
    }
};

int main() {
    A a;
    B b;

    b.display(a);

    return 0;
}
```

**Output:**
```text
100
```

Here, class `B` is a friend of class `A`, so its member functions can access the private members of `A`.

### Friend Function vs Friend Class

| Friend Function | Friend Class |
|---|---|
| A particular function receives friendship. | All member functions of the friend class receive access. |
| Declared using `friend` followed by a function declaration. | Declared using `friend class ClassName;`. |
| Does not become a member function. | The friend class remains a separate class. |
| Access is granted to the specified function. | Access is granted to the member functions of the specified class. |

---

## 16. this Pointer

The `this` pointer is an implicit pointer available inside non-static member functions.

It points to the current object that invokes the member function.

### Example

```cpp
#include <iostream>
using namespace std;

class Student {
private:
    int rollNo;

public:
    void setRollNo(int rollNo) {
        this->rollNo = rollNo;
    }

    void display() {
        cout << this->rollNo;
    }
};

int main() {
    Student s1;

    s1.setRollNo(101);
    s1.display();

    return 0;
}
```

**Output:**
```text
101
```

Explanation:

- `rollNo` on the right side refers to the function parameter.
- `this->rollNo` refers to the data member of the current object.

### Characteristics of this Pointer

1. It points to the current object.
2. It is available in non-static member functions.
3. It is not available in static member functions.
4. It can be used to resolve naming conflicts.
5. It can be used to return the current object using `*this`.
6. In a const member function, the type of the implicit object pointer is const-qualified.

### Returning the Current Object Using this

```cpp
class Test {
private:
    int value;

public:
    Test& setValue(int value) {
        this->value = value;
        return *this;
    }
};
```

Returning `*this` by reference allows method chaining.

**Example:**

```cpp
Test t;
t.setValue(10).setValue(20);
```

### Important Exam Facts

- `this` is a pointer, not an ordinary reference variable.
- `*this` represents the current object.
- Static member functions cannot use `this`.
- `this` is not available in a non-member function.

---

## 17. Nested Classes

A nested class is a class declared inside another class.

The class containing it is called the enclosing class.

**Example:**

```cpp
#include <iostream>
using namespace std;

class Outer {
public:
    int x = 100;

    class Inner {
    public:
        void display() {
            cout << "Inside Inner Class";
        }
    };
};

int main() {
    Outer::Inner obj;
    obj.display();

    return 0;
}
```

**Output:**
```text
Inside Inner Class
```

### Important Points

1. A class can be declared inside another class.
2. The nested class name is scoped within the enclosing class.
3. It can be referred to using the scope resolution operator.
4. An object of a nested class can be created using `Outer::Inner`.
5. A nested class does not automatically contain an object of the enclosing class.
6. A nested class has access to the private and protected members of its enclosing class, subject to the normal rules of object access.

### Example: Nested Class Accessing an Enclosing Class Object

```cpp
#include <iostream>
using namespace std;

class Outer {
private:
    int value = 50;

public:
    class Inner {
    public:
        void display(Outer obj) {
            cout << obj.value;
        }
    };
};

int main() {
    Outer o;
    Outer::Inner i;

    i.display(o);

    return 0;
}
```

**Output:**
```text
50
```

The nested class can access private members of the enclosing class, but it needs an enclosing-class object to access non-static data members.

---

## 18. Important Differences for BPSC TRE

### Class vs Struct

| Class | Struct |
|---|---|
| Default member access is private. | Default member access is public. |
| Default inheritance is private. | Default inheritance is public. |
| Supports data members and member functions. | Supports data members and member functions. |
| Used commonly for encapsulated objects. | Often used for simple data structures. |

### Static vs Non-Static Members

| Static Members | Non-Static Members |
|---|---|
| Belong to the class. | Belong to individual objects. |
| Shared among objects (for static data). | Separate for each object. |
| Static functions have no `this` pointer. | Non-static functions have an implicit `this` pointer. |
| Can be accessed using the class name. | Usually accessed through an object. |

### Friend Function vs Member Function

| Friend Function | Member Function |
|---|---|
| Not a member of the class. | Belongs to the class. |
| Declared with the `friend` keyword inside the class. | Declared as a class member. |
| Called like an ordinary function. | Usually called using an object or pointer. |
| Has no `this` pointer. | Non-static member functions have a `this` pointer. |
| Can access private and protected members through friendship. | Can access private and protected members of its class. |

### Constant Data Member vs Constant Member Function

| Constant Data Member | Constant Member Function |
|---|---|
| Declared using `const` with a data member. | Declared using `const` after the function parameter list. |
| Value cannot be changed after initialization. | Cannot modify ordinary non-mutable data members. |
| Initialized through constructor initializer list. | Can be called by const objects. |

---

## 19. Important One-Liners for BPSC TRE 4.0

1. A class is a user-defined data type.
2. An object is an instance of a class.
3. A class is a blueprint for creating objects.
4. The `class` keyword is used to declare a class in C++.
5. The default access specifier of a class is private.
6. The default access specifier of a struct is public.
7. The default inheritance mode of a class is private.
8. The default inheritance mode of a struct is public.
9. The dot (`.`) operator accesses members through an object.
10. The arrow (`->`) operator accesses members through an object pointer.
11. The scope resolution operator is represented by `::`.
12. Member functions can be defined inside or outside a class.
13. A function defined inside a class is implicitly inline.
14. A static data member is shared by all objects of its class.
15. A static data member has only one shared copy per class.
16. A static member function can be called without creating an object.
17. A static member function does not have a `this` pointer.
18. A static member function can directly access static members.
19. A non-static member function has an implicit `this` pointer.
20. The `this` pointer refers to the current object.
21. `*this` represents the current object.
22. A const data member cannot be modified after initialization.
23. A const data member is initialized through a constructor initializer list.
24. A const member function is declared using `const` after its parameter list.
25. A const object can normally call only const member functions.
26. A const member function cannot modify ordinary non-mutable data members.
27. A `mutable` member can be modified inside a const member function.
28. An array of objects stores multiple objects of the same class.
29. Each object has its own copy of non-static data members.
30. Static data members are shared among all objects.
31. An object can be passed to a function by value.
32. Passing an object by value creates a copy of the object.
33. Passing an object by reference avoids copying the object.
34. Passing an object by const reference avoids copying and prevents modification through that reference.
35. A function can return an object.
36. A friend function is not a member function of the class.
37. The `friend` keyword grants access to private and protected members.
38. A friend function has no `this` pointer.
39. A friend function is generally called like an ordinary function.
40. A friend class can access private and protected members of the class that declares it as a friend.
41. Friendship is not inherited automatically.
42. Friendship is not transitive.
43. Friendship is not reciprocal automatically.
44. A nested class is declared inside another class.
45. The scope resolution operator is used to refer to a nested class from outside its enclosing class.
46. A nested class does not automatically contain an enclosing-class object.
47. A nested class can access private members of its enclosing class.
48. The `this` pointer is not available in static member functions.
49. A class can contain both static and non-static members.
50. Objects are created using the class name as their type.

---

## 20. Quick Revision Table

| Concept | Important Point |
|---|---|
| Class | Blueprint for objects |
| Object | Instance of a class |
| Default class access | Private |
| Default struct access | Public |
| Dot operator | Access through object |
| Arrow operator | Access through object pointer |
| Scope resolution | `::` |
| Static data member | Shared by all objects |
| Static member function | No `this` pointer |
| Const data member | Initialized through initializer list |
| Const member function | Cannot modify ordinary non-mutable data |
| Array of objects | Collection of same-class objects |
| Pass by value | Creates a copy |
| Pass by reference | Uses original object |
| Friend function | Non-member function with special access |
| Friend class | Grants access to its member functions |
| this pointer | Points to current object |
| Nested class | Class declared inside another class |

---

## 21. Most Important Topics for BPSC TRE 4.0

Focus especially on these topics:

1. Class and Object: Definition and differences.
2. Public, Private and Protected access specifiers.
3. Default access in class and struct.
4. Scope resolution operator.
5. Static data members and static member functions.
6. Constant data members and constant member functions.
7. Array of objects.
8. Passing objects by value, reference and const reference.
9. Returning objects from functions.
10. Friend functions and friend classes.
11. Rules of friendship: not inherited, not transitive and not reciprocal.
12. `this` pointer and its applications.
13. Nested classes.
14. Class vs Struct.
15. Static vs Non-static members.

---

**The Dheeraj Academy | Learn Concepts, Practice Questions, Achieve Success!**
