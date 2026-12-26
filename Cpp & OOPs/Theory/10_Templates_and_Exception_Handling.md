**The Dheeraj Academy | C++ & OOPs | BPSC TRE 4.0**

# Chapter 10: Templates and Exception Handling

## 1. Introduction to Templates

A template is a feature of C++ that allows programmers to write generic programs.

Templates enable the same function or class to work with different data types without writing separate code for each data type.

**Example:**

Without templates, we may need separate functions for different data types:

```cpp
int add(int a, int b) {
    return a + b;
}

float add(float a, float b) {
    return a + b;
}
```

Using templates, we can write a single generic function:

```cpp
template <class T>
T add(T a, T b) {
    return a + b;
}
```

Here, `T` represents a generic data type.

### Advantages of Templates

1. Supports generic programming.
2. Reduces code duplication.
3. Improves code reusability.
4. Provides type safety through compile-time type checking.
5. Makes programs easier to maintain.
6. Supports generic algorithms and data structures.

### Types of Templates

C++ mainly supports two commonly used types of templates:

1. Function Templates.
2. Class Templates.

---

## 2. Function Templates

A function template is a generic function that can work with different data types.

It allows a single function definition to operate on multiple data types.

### Syntax

```cpp
template <class T>
return_type function_name(T argument1, T argument2) {
    // Function body
}
```

`class` and `typename` can both be used to declare a type template parameter.

### Example: Function Template

```cpp
#include <iostream>
using namespace std;

template <class T>
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << add(10, 20) << endl;
    cout << add(10.5, 20.5);

    return 0;
}
```

Output:

```text
30
31
```

Explanation:

- First call uses `T = int`.
- Second call uses `T = double`.
- The compiler generates suitable function specializations when required.

### Function Template with Different Data Types

```cpp
#include <iostream>
using namespace std;

template <typename T>
void display(T value) {
    cout << value << endl;
}

int main() {
    display(10);
    display(10.5);
    display('A');

    return 0;
}
```

Output:

```text
10
10.5
A
```

### Important Points

- A function template is a blueprint for creating functions.
- The compiler can deduce template arguments from function arguments.
- The programmer can also explicitly specify template arguments.
- A template does not mean that one function automatically accepts every possible data type; the required operations must be valid for that type.

---

## 3. Function Template with Multiple Parameters

A function template can contain more than one template parameter.

Example:

```cpp
#include <iostream>
using namespace std;

template <class T1, class T2>
void display(T1 a, T2 b) {
    cout << a << " " << b;
}

int main() {
    display(10, 20.5);

    return 0;
}
```

Output:

```text
10 20.5
```

Here:

- `T1` represents the first data type.
- `T2` represents the second data type.

### Important Point

Template parameters are separated using commas.

```cpp
template <class T1, class T2>
```

---

## 4. Class Templates

A class template is a generic class that can work with different data types.

It allows the same class definition to be used for integers, floating-point values, characters and other compatible types.

### Syntax

```cpp
template <class T>
class ClassName {
    T data;

public:
    void function() {
        // Statements
    }
};
```

### Example: Class Template

```cpp
#include <iostream>
using namespace std;

template <class T>
class Number {
private:
    T value;

public:
    Number(T x) {
        value = x;
    }

    void display() {
        cout << value << endl;
    }
};

int main() {
    Number<int> n1(10);
    Number<float> n2(10.5);

    n1.display();
    n2.display();

    return 0;
}
```

Output:

```text
10
10.5
```

Explanation:

- `Number<int>` creates a class specialization for integer values.
- `Number<float>` creates a class specialization for floating-point values.
- The same class template is used for both objects.

### Important Point

While creating objects of a class template, the required template argument is generally specified:

```cpp
Number<int> n1(10);
```

In modern C++, class template argument deduction may also allow the compiler to infer template arguments in suitable cases.

---

## 5. Class Template with Multiple Parameters

A class template can have multiple template parameters.

Example:

```cpp
#include <iostream>
using namespace std;

template <class T1, class T2>
class Test {
public:
    T1 a;
    T2 b;

    Test(T1 x, T2 y) {
        a = x;
        b = y;
    }

    void display() {
        cout << a << " " << b;
    }
};

int main() {
    Test<int, float> obj(10, 20.5);

    obj.display();

    return 0;
}
```

Output:

```text
10 20.5
```

Here:

- `T1` represents the first data type.
- `T2` represents the second data type.

---

## 6. Template Arguments

Template arguments are the values or types supplied to a template when it is used.

Common types of template parameters include:

1. Type template parameters.
2. Non-type template parameters.
3. Template template parameters.

### 6.1 Type Template Parameter

A type template parameter represents a data type.

Example:

```cpp
template <class T>
class Demo {
    T value;
};
```

Here, `T` is a type template parameter.

### 6.2 Non-Type Template Parameter

A non-type template parameter represents a compile-time value rather than a data type.

Example:

```cpp
#include <iostream>
using namespace std;

template <class T, int size>
class Array {
public:
    T data[size];

    void display() {
        cout << size;
    }
};

int main() {
    Array<int, 5> obj;

    obj.display();

    return 0;
}
```

Output:

```text
5
```

Here:

- `T` is a type parameter.
- `size` is a non-type template parameter.
- `5` is supplied as a compile-time constant.

### 6.3 Template Template Parameter

A template template parameter accepts another class template as a parameter.

It is an advanced feature of C++.

Example:

```cpp
template <template <typename> class Container, typename T>
class Demo {
    Container<T> data;
};
```

Here, `Container` itself is a template parameter.

### Important Difference

| Type Template Parameter | Non-Type Template Parameter |
|---|---|
| Represents a data type. | Represents a compile-time value. |
| Example: `class T` | Example: `int size` |
| Can be used to declare variables of that type. | Can be used for compile-time values such as array sizes. |

---

## 7. Function Template Overloading

Function template overloading means defining multiple function templates with the same name but different parameter lists.

A normal function can also be overloaded alongside a function template.

### Example

```cpp
#include <iostream>
using namespace std;

template <class T>
void display(T a) {
    cout << "Template Function: " << a << endl;
}

void display(int a) {
    cout << "Normal Function: " << a << endl;
}

int main() {
    display(10);
    display(10.5);

    return 0;
}
```

Output:

```text
Normal Function: 10
Template Function: 10.5
```

Explanation:

- For `display(10)`, the non-template function is preferred when the overloads otherwise match equally well.
- For `display(10.5)`, the function template provides the better match.

### Important Points

1. Function templates can be overloaded.
2. Different parameter lists can be used.
3. A normal function and a function template can have the same name.
4. Overload resolution selects the best matching function.
5. Function template overloading supports compile-time polymorphism.

---

## 8. Function Template vs Class Template

| Function Template | Class Template |
|---|---|
| Used to create generic functions. | Used to create generic classes. |
| Operates on function arguments. | Defines data members and member functions using generic types. |
| Example: `template<class T> T add(T a, T b)` | Example: `template<class T> class Demo` |
| Template arguments can often be deduced from function arguments. | Class template arguments are generally specified or deduced through class template argument deduction. |
| Used for generic operations. | Used for generic data structures and objects. |

---

# Exception Handling

## 9. Introduction to Exception Handling

An exception is an abnormal condition or unexpected event that occurs during program execution and disrupts the normal flow of a program.

Exception handling is a mechanism used to detect and handle such exceptional situations.

Examples:

- Division by zero.
- Invalid input.
- Accessing a file that cannot be opened.
- Memory allocation failure.
- Accessing an element outside a valid range.

### Why Is Exception Handling Required?

1. Prevents abnormal program termination in handled situations.
2. Separates error-handling code from normal program logic.
3. Improves program reliability.
4. Helps handle runtime errors.
5. Makes programs easier to maintain.

### Exception Handling Keywords

C++ provides three main keywords for exception handling:

| Keyword | Purpose |
|---|---|
| `try` | Defines a block containing code that may throw an exception. |
| `throw` | Throws an exception. |
| `catch` | Handles an exception thrown from a matching try block. |

---

## 10. try Block

A `try` block contains statements that may generate an exception.

Syntax:

```cpp
try {
    // Statements that may throw an exception
}
```

A `try` block must be followed by at least one matching `catch` handler.

Example:

```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        int age = -5;

        if (age < 0) {
            throw age;
        }
    }
    catch (int x) {
        cout << "Invalid age";
    }

    return 0;
}
```

Output:

```text
Invalid age
```

---

## 11. throw Statement

The `throw` statement is used to explicitly generate an exception.

Syntax:

```cpp
throw expression;
```

Example:

```cpp
throw 10;
```

An exception can be thrown using different data types, including:

- Integer.
- Floating-point value.
- Character.
- String.
- Class object.
- Standard exception object.

Example:

```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        throw 100;
    }
    catch (int x) {
        cout << "Exception value: " << x;
    }

    return 0;
}
```

Output:

```text
Exception value: 100
```

### Important Point

When a `throw` statement is executed:

1. Normal execution of the try block stops.
2. The program searches for a matching catch handler.
3. The matching handler is executed.
4. If no matching handler is found, the exception propagates to an enclosing handler.
5. If no suitable handler is found, the program terminates.

---

## 12. catch Block

A `catch` block handles an exception thrown from a corresponding try block.

Syntax:

```cpp
catch (data_type variable) {
    // Exception handling statements
}
```

Example:

```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        int a = 10;
        int b = 0;

        if (b == 0) {
            throw b;
        }

        cout << a / b;
    }
    catch (int x) {
        cout << "Division by zero is not allowed.";
    }

    return 0;
}
```

Output:

```text
Division by zero is not allowed.
```

**Important:** Integer division by zero is not automatically converted into a C++ exception. The example explicitly checks the divisor and throws an exception.

---

## 13. Flow of Exception Handling

The general flow of exception handling is:

```text
        Start
          |
          v
      try Block
          |
          v
  Exception Occurs?
       /       \
     No         Yes
     |           |
     v           v
 Continue     throw
 Normally        |
     |           v
     |      Search for
     |      Matching
     |      catch Block
     |           |
     |           v
     |      Handler Found?
     |        /    \
     |      Yes     No
     |       |       |
     |       v       v
     |   Execute   Propagate
     |    catch    Exception
     |       |
     v       v
       Continue
       Program
```

---

## 14. Multiple Catch Blocks

A single try block can have multiple catch blocks to handle different types of exceptions.

Example:

```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        int choice = 2;

        if (choice == 1)
            throw 10;
        else if (choice == 2)
            throw 10.5;
        else
            throw 'A';
    }
    catch (int x) {
        cout << "Integer Exception";
    }
    catch (double x) {
        cout << "Double Exception";
    }
    catch (char x) {
        cout << "Character Exception";
    }

    return 0;
}
```

Output:

```text
Double Exception
```

### Important Points

- Multiple catch blocks can be associated with one try block.
- Only the first matching catch handler is executed.
- Catch handlers are checked in the order in which they are written.
- More specific handlers should generally appear before broader handlers.

---

## 15. Catch-All Handler

A catch-all handler is used to handle exceptions of any type that have not been handled by previous catch blocks.

Syntax:

```cpp
catch (...) {
    // Handle any exception
}
```

Example:

```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        throw 'A';
    }
    catch (int x) {
        cout << "Integer Exception";
    }
    catch (...) {
        cout << "Unknown Exception";
    }

    return 0;
}
```

Output:

```text
Unknown Exception
```

### Important Points

1. `catch (...)` can handle any exception type.
2. It is called the catch-all handler.
3. It should be placed after more specific catch blocks.
4. It cannot directly access the thrown value through a named parameter.

---

## 16. Nested try Blocks

A try block placed inside another try block is called a nested try block.

Example:

```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        try {
            throw 10;
        }
        catch (int x) {
            cout << "Inner Catch" << endl;
            throw;
        }
    }
    catch (int x) {
        cout << "Outer Catch";
    }

    return 0;
}
```

Output:

```text
Inner Catch
Outer Catch
```

Explanation:

- The inner try block throws an integer exception.
- The inner catch block handles it first.
- The `throw;` statement rethrows the current exception.
- The outer catch block then handles the rethrown exception.

### Important Point

A nested try block allows exceptions to be handled at different levels of a program.

---

## 17. Rethrowing Exceptions

Rethrowing means throwing an already caught exception again so that another handler can process it.

Syntax:

```cpp
throw;
```

This form is used inside a catch block to rethrow the currently handled exception.

Example:

```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        try {
            throw 100;
        }
        catch (int x) {
            cout << "Exception caught in inner block" << endl;
            throw;
        }
    }
    catch (int x) {
        cout << "Exception caught in outer block";
    }

    return 0;
}
```

Output:

```text
Exception caught in inner block
Exception caught in outer block
```

### Important Difference

| `throw value;` | `throw;` |
|---|---|
| Throws a specified expression or object. | Rethrows the currently handled exception. |
| Can be used in normal code. | Used inside a catch handler to rethrow the current exception. |
| Example: `throw 10;` | Example: `throw;` |

**Exam Point:** A bare `throw;` outside an active exception handler causes termination.

---

## 18. Standard Exceptions in C++

C++ provides a standard exception hierarchy through the standard library.

The base class for standard exception classes is:

`std::exception`

It is declared in the `<exception>` header.

Common standard exception classes include:

| Exception Class | Description |
|---|---|
| `exception` | Base class for standard exceptions. |
| `bad_alloc` | Memory allocation failure. |
| `bad_cast` | Failed `dynamic_cast` in a reference-type cast. |
| `bad_typeid` | Invalid use of `typeid` involving a null polymorphic pointer. |
| `logic_error` | Errors related to program logic. |
| `domain_error` | Violation of a mathematical domain. |
| `invalid_argument` | Invalid argument passed to a function. |
| `length_error` | Attempt to create an object larger than its maximum allowed size. |
| `out_of_range` | Access outside a valid range. |
| `runtime_error` | Errors detected during program execution. |
| `overflow_error` | Arithmetic overflow condition represented by the library. |
| `underflow_error` | Arithmetic underflow condition represented by the library. |

### Exception Hierarchy

```text
                 exception
                     |
          -----------------------
          |                     |
     logic_error          runtime_error
          |                     |
    --------------         -------------
    |      |     |         |     |     |
domain invalid length  overflow underflow
error  argument error  error    error

Other standard exception classes include:
bad_alloc, bad_cast, bad_typeid, out_of_range
```

### Example: Handling a Standard Exception

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

int main() {
    try {
        throw out_of_range("Invalid index");
    }
    catch (const exception& e) {
        cout << e.what();
    }

    return 0;
}
```

Output:

```text
Invalid index
```

### Important Points

- `std::exception` is the base class for standard exception classes.
- The `what()` member function returns a descriptive message.
- `bad_alloc` is related to memory allocation failure.
- `out_of_range` is used for invalid range access.
- `invalid_argument` represents an invalid argument.
- `runtime_error` represents runtime-related errors.

---

## 19. Exception Handling vs Error Handling

| Exception Handling | Traditional Error Handling |
|---|---|
| Uses `try`, `throw` and `catch`. | Often uses return codes or status values. |
| Separates exceptional situations from normal program logic. | Error checks may be mixed with normal program logic. |
| Supports propagation of exceptions. | Errors must often be checked and passed manually. |
| Can handle different exception types. | Usually depends on manually defined error codes. |

---

## 20. Important Difference: Templates vs Exception Handling

| Templates | Exception Handling |
|---|---|
| Supports generic programming. | Handles exceptional runtime situations. |
| Uses `template` keyword. | Uses `try`, `throw` and `catch`. |
| Reduces code duplication. | Improves error handling and reliability. |
| Commonly involves compile-time specialization. | Exception handling occurs during program execution. |
| Example: Function template. | Example: Division error handling. |

---

## 21. Important BPSC TRE Exam Facts

1. Templates are used for generic programming in C++.
2. Templates improve code reusability.
3. Templates reduce code duplication.
4. The `template` keyword is used to declare templates.
5. `class` and `typename` can both declare type template parameters.
6. C++ supports function templates and class templates.
7. A function template creates generic functions.
8. A class template creates generic classes.
9. A template parameter represents a type or another permitted compile-time entity.
10. A template can have multiple parameters.
11. Function template arguments can often be deduced from function arguments.
12. Class template arguments are generally specified or deduced through class template argument deduction.
13. Function templates can be overloaded.
14. Normal functions can be overloaded alongside function templates.
15. Function template overloading is related to compile-time polymorphism.
16. A non-type template parameter represents a compile-time value.
17. A template template parameter accepts another template as a parameter.
18. An exception is an abnormal condition during program execution.
19. Exception handling uses `try`, `throw` and `catch`.
20. The `try` block contains code that may throw an exception.
21. The `throw` statement generates an exception.
22. The `catch` block handles an exception.
23. A try block must be followed by at least one catch handler.
24. Multiple catch blocks can be associated with one try block.
25. Only the first matching catch handler is executed.
26. Catch handlers are checked in their written order.
27. `catch (...)` is the catch-all handler.
28. A catch-all handler can handle exceptions of any type.
29. A nested try block is a try block inside another try block.
30. Rethrowing is performed using `throw;`.
31. A bare `throw;` rethrows the currently handled exception.
32. A bare `throw;` outside an active exception handler causes termination.
33. An exception can propagate through function calls.
34. If no matching handler is found, the exception continues to propagate.
35. An uncaught exception ultimately causes program termination.
36. `std::exception` is the base class for standard exception classes.
37. The `what()` function returns a descriptive exception message.
38. `bad_alloc` represents memory allocation failure.
39. `bad_cast` represents a failed `dynamic_cast` involving a reference.
40. `out_of_range` represents an invalid range access.
41. `invalid_argument` represents an invalid argument.
42. `domain_error` represents a mathematical domain error.
43. `length_error` represents an excessive object length.
44. `runtime_error` is used for runtime-related errors.
45. `logic_error` represents errors related to program logic.
46. `overflow_error` and `underflow_error` are standard exception classes.
47. Standard exceptions are available through the C++ standard library.
48. The `<exception>` header declares `std::exception`.
49. The `<stdexcept>` header provides several standard exception classes.
50. Integer division by zero is not automatically thrown as a C++ exception.

---

## 22. Quick Revision Table

| Concept | Important Point |
|---|---|
| Template | Generic programming feature |
| Template Keyword | `template` |
| Type Parameter | `class T` or `typename T` |
| Function Template | Generic function |
| Class Template | Generic class |
| Multiple Parameters | `template<class T1, class T2>` |
| Non-Type Parameter | Compile-time value |
| Template Template Parameter | Accepts another template |
| Function Template Overloading | Same name with different parameter lists |
| Exception | Abnormal condition during execution |
| Exception Keywords | `try`, `throw`, `catch` |
| try Block | Contains potentially throwing code |
| throw | Generates an exception |
| catch | Handles an exception |
| Multiple Catch | Handles different exception types |
| Catch-All | `catch (...)` |
| Nested try | try block inside another try block |
| Rethrow | `throw;` |
| Standard Base Exception | `std::exception` |
| Exception Message | `what()` |
| Memory Allocation Exception | `bad_alloc` |
| Invalid Range Exception | `out_of_range` |
| Invalid Argument Exception | `invalid_argument` |
| Standard Exception Header | `<exception>` |
| Standard Error Classes Header | `<stdexcept>` |

---

## 23. Important Practice Points

- Understand the difference between function templates and class templates.
- Practise writing templates with one and multiple parameters.
- Understand type and non-type template parameters.
- Learn how function template overloading works.
- Remember the three main exception handling keywords.
- Practise multiple catch blocks and catch-all handlers.
- Understand nested try blocks and exception propagation.
- Remember the difference between `throw value;` and `throw;`.
- Learn the standard exception hierarchy.
- Remember the purpose of `what()`, `bad_alloc` and `out_of_range`.

---

**The Dheeraj Academy | Learn • Practice • Succeed**
