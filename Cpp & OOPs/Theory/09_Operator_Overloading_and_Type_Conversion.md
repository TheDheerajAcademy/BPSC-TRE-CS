**The Dheeraj Academy | C++ & OOPs | BPSC TRE 4.0**

# Chapter 9: Operator Overloading and Type Conversion

## 1. Introduction to Operator Overloading

Operator overloading is a feature of C++ that allows existing operators to work with user-defined data types such as classes and objects.

It gives a special meaning to an existing operator when it is used with objects.

**Example:**

In normal arithmetic:

```cpp
int a = 10, b = 20;
int c = a + b;
```

Here, `+` adds two integers.

Using operator overloading, we can also use `+` to add two objects.

```cpp
class Number {
public:
    int value;

    Number(int v) {
        value = v;
    }

    Number operator+(Number obj) {
        Number temp(0);
        temp.value = value + obj.value;
        return temp;
    }
};
```

Usage:

```cpp
Number n1(10), n2(20);
Number n3 = n1 + n2;
```

Output value of `n3.value`:

```text
30
```

The expression:

```cpp
n1 + n2
```

is internally interpreted as:

```cpp
n1.operator+(n2);
```

### Advantages of Operator Overloading

1. Makes programs easier to read and understand.
2. Allows operators to work with user-defined objects.
3. Provides a natural way to perform operations on objects.
4. Improves code reusability.
5. Supports compile-time polymorphism.

---

## 2. Syntax of Operator Overloading

General syntax:

```cpp
return_type operator operator_symbol (arguments) {
    // Function body
}
```

Example:

```cpp
class Demo {
public:
    int x;

    Demo operator+(Demo obj) {
        Demo temp;
        temp.x = x + obj.x;
        return temp;
    }
};
```

Important points:

- The keyword `operator` is used to overload an operator.
- The operator symbol is written after the keyword.
- Operator overloading is implemented using special functions.
- At least one operand must be a user-defined type.
- We cannot create a completely new operator.

---

## 3. Rules of Operator Overloading

Important rules:

1. Only existing operators can be overloaded.
2. New operators cannot be created.
3. At least one operand must be a user-defined type.
4. Operator precedence cannot be changed.
5. Operator associativity cannot be changed.
6. The number of operands (arity) cannot be changed.
7. The original meaning of operators for built-in data types cannot be changed.
8. Operators can be overloaded using member functions or non-member functions.
9. Some operators must be overloaded using member functions only.
10. Operator overloading does not automatically make every operation meaningful; the programmer defines the behaviour.

### Operators That Can Be Overloaded

| Operator | Meaning |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulus |
| `==` | Equal to |
| `!=` | Not equal to |
| `<` | Less than |
| `>` | Greater than |
| `<=` | Less than or equal to |
| `>=` | Greater than or equal to |
| `++` | Increment |
| `--` | Decrement |
| `=` | Assignment |
| `+=` | Add and assign |
| `-=` | Subtract and assign |
| `[]` | Array subscript |
| `()` | Function call |
| `->` | Member access through pointer |
| `->*` | Pointer-to-member access |
| `<<` | Stream insertion |
| `>>` | Stream extraction |
| `new` | Dynamic memory allocation |
| `delete` | Dynamic memory deallocation |

### Operators That Cannot Be Overloaded

| Operator | Meaning |
|---|---|
| `::` | Scope resolution |
| `.` | Member access |
| `.*` | Pointer-to-member access |
| `?:` | Conditional operator |
| `sizeof` | Size of an object or type |
| `typeid` | Type information operator |
| `alignof` | Alignment requirement |
| `noexcept` | Exception specification operator |

**Important:** The operators `.*` and `->*` are different. The `.*` operator cannot be overloaded, whereas `->*` can be overloaded.

---

## 4. Types of Operator Overloading

Operator overloading can be implemented mainly in two ways:

1. Using member functions.
2. Using non-member functions, commonly friend functions.

| Member Function | Friend / Non-Member Function |
|---|---|
| Defined as a member of a class. | Defined outside the class. |
| Can directly access class members. | A friend function can access private and protected members. |
| Uses the calling object as an implicit operand. | Receives operands as explicit arguments. |
| Suitable for many unary and binary operators. | Useful for symmetric operations and stream operators. |

### Important Difference in Arguments

For a binary operator:

- Member function: generally takes one explicit argument.
- Non-member function: generally takes two explicit arguments.

For a unary operator:

- Member function: takes no explicit argument.
- Non-member function: takes one explicit argument.

---

## 5. Unary Operator Overloading

An operator that works on only one operand is called a unary operator.

Examples:

- `++`
- `--`
- `-`
- `!`

### 5.1 Unary Operator Overloading Using Member Function

Example: Overloading unary minus (`-`).

```cpp
#include <iostream>
using namespace std;

class Number {
public:
    int x;

    Number(int a) {
        x = a;
    }

    void operator-() {
        x = -x;
    }
};

int main() {
    Number n(10);

    -n;

    cout << n.x;

    return 0;
}
```

Output:

```text
-10
```

Here:

```cpp
-n;
```

is equivalent to:

```cpp
n.operator-();
```

### 5.2 Unary Operator Overloading Using Friend Function

```cpp
#include <iostream>
using namespace std;

class Number {
private:
    int x;

public:
    Number(int a) {
        x = a;
    }

    friend void operator-(Number &n);
};

void operator-(Number &n) {
    n.x = -n.x;
}

int main() {
    Number n(10);

    -n;

    return 0;
}
```

The friend function can access private data members of the class.

---

## 6. Prefix and Postfix Increment Operator

The increment operator `++` increases the value of a variable by one.

There are two types:

1. Prefix increment: `++a`
2. Postfix increment: `a++`

### Prefix Increment

The value is incremented first and then used.

### Postfix Increment

The original value is used first and then incremented.

**Example:**

```cpp
int a = 5;

cout << ++a;  // 6
cout << a++;  // 6
cout << a;    // 7
```

### Overloading Prefix Increment

```cpp
#include <iostream>
using namespace std;

class Number {
public:
    int x;

    Number(int a) {
        x = a;
    }

    void operator++() {
        ++x;
    }
};

int main() {
    Number n(5);

    ++n;

    cout << n.x;

    return 0;
}
```

Output:

```text
6
```

### Overloading Postfix Increment

A dummy `int` parameter is used to distinguish postfix increment from prefix increment.

```cpp
#include <iostream>
using namespace std;

class Number {
public:
    int x;

    Number(int a) {
        x = a;
    }

    void operator++(int) {
        x++;
    }
};

int main() {
    Number n(5);

    n++;

    cout << n.x;

    return 0;
}
```

Output:

```text
6
```

### Prefix vs Postfix Increment

| Prefix (`++a`) | Postfix (`a++`) |
|---|---|
| Increments before use. | Uses the old value before incrementing. |
| No dummy parameter is required. | Uses a dummy `int` parameter in the overloaded operator function. |
| Usually more efficient for iterators. | May require a temporary copy for iterators. |

**Exam Point:** The dummy `int` parameter in postfix increment is used only to distinguish it from prefix increment. It is not used as the increment value.

The same distinction applies to prefix and postfix decrement (`--`).

---

## 7. Binary Operator Overloading

An operator that works on two operands is called a binary operator.

Examples:

- `+`
- `-`
- `*`
- `/`
- `%`
- `==`
- `<`

### 7.1 Binary Operator Overloading Using Member Function

Example: Addition of two objects.

```cpp
#include <iostream>
using namespace std;

class Number {
public:
    int x;

    Number(int a) {
        x = a;
    }

    Number operator+(Number obj) {
        Number temp(0);
        temp.x = x + obj.x;
        return temp;
    }
};

int main() {
    Number n1(10), n2(20);

    Number n3 = n1 + n2;

    cout << n3.x;

    return 0;
}
```

Output:

```text
30
```

Explanation:

```cpp
n1 + n2;
```

is equivalent to:

```cpp
n1.operator+(n2);
```

The calling object `n1` is passed implicitly, while `n2` is passed explicitly.

### 7.2 Binary Operator Overloading Using Friend Function

```cpp
#include <iostream>
using namespace std;

class Number {
private:
    int x;

public:
    Number(int a) {
        x = a;
    }

    friend Number operator+(Number n1, Number n2);
};

Number operator+(Number n1, Number n2) {
    Number temp(0);
    temp.x = n1.x + n2.x;
    return temp;
}

int main() {
    Number n1(10), n2(20);

    Number n3 = n1 + n2;

    return 0;
}
```

Here, the expression:

```cpp
n1 + n2;
```

is equivalent to:

```cpp
operator+(n1, n2);
```

### Member vs Friend Function for Binary Operator

| Member Function | Friend Function |
|---|---|
| Takes one explicit argument. | Takes two explicit arguments. |
| Calling object is the left operand. | Both operands are passed explicitly. |
| Called using `object.operator+(object2)`. | Called using `operator+(object1, object2)`. |
| Cannot be used for certain operators that must be members. | Useful for stream operators such as `<<` and `>>`. |

---

## 8. Overloading Arithmetic Operators

Arithmetic operators can be overloaded to perform mathematical operations on objects.

Common arithmetic operators:

| Operator | Operation |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulus |

Example:

```cpp
#include <iostream>
using namespace std;

class Number {
public:
    int x;

    Number(int a) {
        x = a;
    }

    Number operator+(Number n) {
        return Number(x + n.x);
    }

    Number operator-(Number n) {
        return Number(x - n.x);
    }
};

int main() {
    Number a(20), b(10);

    Number c = a + b;
    Number d = a - b;

    cout << c.x << endl;
    cout << d.x;

    return 0;
}
```

Output:

```text
30
10
```

---

## 9. Overloading Relational Operators

Relational operators are used to compare two values or objects.

Examples:

- `==`
- `!=`
- `<`
- `>`
- `<=`
- `>=`

Example: Overloading the equality operator.

```cpp
#include <iostream>
using namespace std;

class Number {
public:
    int x;

    Number(int a) {
        x = a;
    }

    bool operator==(Number n) {
        return x == n.x;
    }
};

int main() {
    Number a(10), b(10);

    if (a == b)
        cout << "Equal";
    else
        cout << "Not Equal";

    return 0;
}
```

Output:

```text
Equal
```

**Important:** The overloaded relational operator can return a Boolean value (`true` or `false`).

---

## 10. Overloading Assignment Operator (=)

The assignment operator `=` is used to assign one object's value to another object.

Example:

```cpp
#include <iostream>
using namespace std;

class Number {
public:
    int x;

    Number(int a = 0) {
        x = a;
    }

    Number& operator=(const Number& n) {
        x = n.x;
        return *this;
    }
};

int main() {
    Number a(10), b;

    b = a;

    cout << b.x;

    return 0;
}
```

Output:

```text
10
```

### Important Points

1. The assignment operator can be overloaded as a member function.
2. The overloaded assignment operator must be a non-static member function.
3. If not defined by the programmer, the compiler generally provides a copy assignment operator.
4. Returning a reference to the current object allows chained assignment.
5. `this` pointer refers to the current object.

### Copy Constructor vs Copy Assignment Operator

| Copy Constructor | Copy Assignment Operator |
|---|---|
| Creates a new object from an existing object. | Assigns an existing object to another existing object. |
| Called during object initialization from another object. | Called during assignment using `=`. |
| Example: `A b = a;` | Example: `b = a;` |
| Syntax commonly uses `A(const A& obj)`. | Syntax commonly uses `A& operator=(const A& obj)`. |

**Important:** `A b = a;` invokes the copy constructor when `b` is being created. It is not an assignment operation.

---

## 11. Overloading Stream Insertion (<<) and Extraction (>>) Operators

The stream insertion operator `<<` is used with output streams such as `cout`.

The stream extraction operator `>>` is used with input streams such as `cin`.

These operators are commonly overloaded using friend or non-member functions.

### 11.1 Overloading Stream Insertion Operator (<<)

```cpp
#include <iostream>
using namespace std;

class Student {
private:
    int marks;

public:
    Student(int m) {
        marks = m;
    }

    friend ostream& operator<<(ostream& out, Student s);
};

ostream& operator<<(ostream& out, Student s) {
    out << s.marks;
    return out;
}

int main() {
    Student s(90);

    cout << s;

    return 0;
}
```

Output:

```text
90
```

### 11.2 Overloading Stream Extraction Operator (>>)

```cpp
#include <iostream>
using namespace std;

class Student {
private:
    int marks;

public:
    friend istream& operator>>(istream& in, Student& s);
    friend ostream& operator<<(ostream& out, const Student& s);
};

istream& operator>>(istream& in, Student& s) {
    in >> s.marks;
    return in;
}

ostream& operator<<(ostream& out, const Student& s) {
    out << s.marks;
    return out;
}

int main() {
    Student s;

    cin >> s;
    cout << s;

    return 0;
}
```

Example input:

```text
85
```

Output:

```text
85
```

### Why Are Stream Operators Usually Non-Member Functions?

Consider:

```cpp
cout << s;
```

The left operand is `cout`, which is an output stream object.

If `<<` were implemented as a member of the `Student` class, the left operand would need to be a `Student` object.

Therefore, stream insertion and extraction operators are commonly implemented as non-member functions, often declared as friends.

### Important Points

- `ostream` is used for output streams.
- `istream` is used for input streams.
- `cout` is an object of `ostream`.
- `cin` is an object of `istream`.
- `<<` is the stream insertion operator.
- `>>` is the stream extraction operator.
- Returning `ostream&` or `istream&` supports chaining.

---

## 12. Type Conversion in C++

Type conversion means converting a value from one data type into another data type.

Example:

```cpp
int a = 10;
float b = a;
```

Here, an integer value is converted into a floating-point value.

In C++, type conversion involving classes is mainly divided into three types:

1. Basic type to Class type.
2. Class type to Basic type.
3. Class type to Class type.

---

## 13. Basic Type to Class Type

Conversion of a built-in data type into a class object is called basic-to-class type conversion.

It is commonly achieved using a single-argument constructor, also called a conversion constructor.

Example:

```cpp
#include <iostream>
using namespace std;

class Number {
public:
    int x;

    Number(int a) {
        x = a;
    }
};

int main() {
    Number n;

    n = 10;

    cout << n.x;

    return 0;
}
```

Output:

```text
10
```

Explanation:

The statement:

```cpp
n = 10;
```

can be interpreted as:

```cpp
n = Number(10);
```

The constructor converts the integer value into a `Number` object.

### Explicit Keyword

The `explicit` keyword prevents unwanted implicit conversion through a constructor.

Example:

```cpp
class Number {
public:
    int x;

    explicit Number(int a) {
        x = a;
    }
};
```

Now this is not allowed:

```cpp
Number n = 10;
```

But this is allowed:

```cpp
Number n(10);
```

**Exam Point:** The `explicit` keyword prevents implicit conversion through a converting constructor.

---

## 14. Class Type to Basic Type

Conversion of a class object into a built-in data type is called class-to-basic type conversion.

It is achieved using a conversion function.

General syntax:

```cpp
operator data_type() {
    return value;
}
```

Example:

```cpp
#include <iostream>
using namespace std;

class Number {
private:
    int x;

public:
    Number(int a) {
        x = a;
    }

    operator int() {
        return x;
    }
};

int main() {
    Number n(50);

    int a = n;

    cout << a;

    return 0;
}
```

Output:

```text
50
```

### Important Characteristics of Conversion Function

1. It is defined inside the class.
2. It does not have a return type.
3. Its name begins with the keyword `operator`.
4. It does not take any explicit arguments.
5. It converts an object into another data type.

**Important:** A conversion function does not specify its return type separately. The target type is written after `operator`.

---

## 15. Class Type to Class Type

Conversion of one class object into another class object is called class-to-class type conversion.

It can be performed mainly in two ways:

1. Using a conversion constructor in the destination class.
2. Using a conversion function in the source class.

### 15.1 Using Conversion Constructor

Example:

```cpp
#include <iostream>
using namespace std;

class A {
public:
    int x;

    A(int a) {
        x = a;
    }
};

class B {
public:
    int y;

    B(A obj) {
        y = obj.x;
    }
};

int main() {
    A obj1(100);

    B obj2 = obj1;

    cout << obj2.y;

    return 0;
}
```

Output:

```text
100
```

Here, the constructor of class `B` accepts an object of class `A`.

Therefore, the conversion is performed from class `A` to class `B`.

### 15.2 Using Conversion Function

Example:

```cpp
#include <iostream>
using namespace std;

class A {
public:
    int x;

    A(int a) {
        x = a;
    }
};

class B {
public:
    int y;

    B() {
        y = 0;
    }

    void display() {
        cout << y;
    }
};

class C {
public:
    int x;

    C(int a) {
        x = a;
    }

    operator B() {
        B temp;
        temp.y = x;
        return temp;
    }
};

int main() {
    C obj1(100);

    B obj2 = obj1;

    obj2.display();

    return 0;
}
```

Output:

```text
100
```

The conversion function in the source class converts its object into an object of class `B`.

---

## 16. Summary of Type Conversion

| Conversion Type | Meaning | Common Method |
|---|---|---|
| Basic to Class | Built-in type to class object | Conversion constructor |
| Class to Basic | Class object to built-in type | Conversion function |
| Class to Class | One class object to another class object | Conversion constructor or conversion function |

### Conversion Constructor vs Conversion Function

| Conversion Constructor | Conversion Function |
|---|---|
| Converts another type into the class type. | Converts a class object into another type. |
| Defined in the destination class. | Defined in the source class. |
| Has the same name as the class. | Uses the `operator` keyword. |
| Can accept arguments. | Takes no explicit arguments. |
| Example: `Number(int x)` | Example: `operator int()` |

---

## 17. Important Difference: Function Overloading vs Operator Overloading

| Function Overloading | Operator Overloading |
|---|---|
| Same function name with different parameter lists. | Existing operator is given a new meaning for user-defined types. |
| Used to create multiple functions with the same name. | Used to perform operations on objects using operators. |
| Example: `add(int, int)` and `add(float, float)`. | Example: `obj1 + obj2`. |
| It is compile-time polymorphism. | It is also compile-time polymorphism. |

---

## 18. Important BPSC TRE Exam Facts

1. Operator overloading is a form of compile-time polymorphism.
2. Operator overloading is also called static polymorphism.
3. The keyword `operator` is used for operator overloading.
4. New operators cannot be created in C++.
5. Operator precedence cannot be changed.
6. Operator associativity cannot be changed.
7. Operator arity cannot be changed.
8. At least one operand must be a user-defined type.
9. The scope resolution operator `::` cannot be overloaded.
10. The member access operator `.` cannot be overloaded.
11. The conditional operator `?:` cannot be overloaded.
12. The `sizeof` operator cannot be overloaded.
13. The `.*` operator cannot be overloaded.
14. The `->*` operator can be overloaded.
15. The assignment operator `=` must be overloaded as a member function.
16. The subscript operator `[]` must be overloaded as a member function.
17. The function call operator `()` must be overloaded as a member function.
18. The member access through pointer operator `->` must be overloaded as a member function.
19. The stream insertion operator `<<` is commonly overloaded using a friend or non-member function.
20. The stream extraction operator `>>` is commonly overloaded using a friend or non-member function.
21. A unary member operator function takes no explicit argument.
22. A binary member operator function takes one explicit argument.
23. A unary non-member operator function takes one explicit argument.
24. A binary non-member operator function takes two explicit arguments.
25. The postfix increment operator uses a dummy `int` parameter.
26. The prefix increment operator does not use a dummy parameter.
27. The same prefix/postfix distinction applies to decrement operators.
28. A friend function is not a member of the class.
29. A friend function can access private and protected members of a class.
30. A friend function is declared using the `friend` keyword.
31. The `this` pointer refers to the current object.
32. A conversion constructor is commonly used for basic-to-class conversion.
33. A conversion function is commonly used for class-to-basic conversion.
34. The `explicit` keyword prevents implicit conversion through a converting constructor.
35. A conversion function does not specify a return type separately.
36. A conversion function does not take explicit arguments.
37. `ostream` is used for output operations.
38. `istream` is used for input operations.
39. `cout` is an object of `ostream`.
40. `cin` is an object of `istream`.
41. Copy constructor creates a new object from an existing object.
42. Copy assignment operator assigns one existing object to another.
43. The assignment operator can return a reference to the current object.
44. Operator overloading improves the readability of programs when used appropriately.
45. Operator overloading does not change the original meaning of operators for built-in types.

---

## 19. Quick Revision Table

| Concept | Important Point |
|---|---|
| Operator Overloading | Giving additional meaning to existing operators |
| Polymorphism Type | Compile-time polymorphism |
| Keyword | `operator` |
| Unary Operator | Works on one operand |
| Binary Operator | Works on two operands |
| Prefix Increment | `++obj` |
| Postfix Increment | `obj++` |
| Postfix Dummy Argument | `int` |
| Member Unary Function | No explicit argument |
| Member Binary Function | One explicit argument |
| Friend Unary Function | One explicit argument |
| Friend Binary Function | Two explicit arguments |
| Stream Insertion | `<<` |
| Stream Extraction | `>>` |
| Output Stream Class | `ostream` |
| Input Stream Class | `istream` |
| Basic to Class | Conversion constructor |
| Class to Basic | Conversion function |
| Class to Class | Conversion constructor or conversion function |
| Implicit Conversion Control | `explicit` |
| Current Object Pointer | `this` |
| Assignment Operator | `operator=` |
| Non-overloadable Operator | `::`, `.`, `.*`, `?:`, `sizeof` |

---

## 20. Important Practice Points

- Understand the difference between prefix and postfix increment.
- Remember the dummy `int` parameter used for postfix operators.
- Practise binary operator overloading using both member and friend functions.
- Understand why stream operators are generally overloaded as non-member functions.
- Remember which operators cannot be overloaded.
- Learn the difference between copy constructor and copy assignment operator.
- Understand all three types of class-related type conversion.
- Remember the purpose of the `explicit` keyword.
- Practise identifying the number of explicit arguments in overloaded operator functions.

---

**The Dheeraj Academy | Learn • Practice • Succeed**
