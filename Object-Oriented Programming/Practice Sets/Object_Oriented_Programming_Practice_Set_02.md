
# Object-Oriented Programming (OOPs)
## BPSC TRE 4.0 – PGT Computer Science
### Practice Set 02 | Easy to Moderate | 20 Questions

**Instructions:**
- Each question has six options (A–F).
- Select the most appropriate answer.
- Click **Show Answer & Explanation** to check the correct answer.
- Option E: More than one of the above.
- Option F: None of the above.

---

### Q1. Which keyword is commonly used in C++ to declare a static data member inside a class?

A. auto  
B. static  
C. const  
D. extern  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. static**

**Explanation:** The `static` keyword declares a static data member. It is shared by all objects of the class rather than having a separate copy for each object.

</details>

---

### Q2. Which function is automatically called when an object is created in C++?

A. Destructor  
B. Main function  
C. Constructor  
D. Friend function  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Constructor**

**Explanation:** A constructor is automatically invoked when an object is created. It is generally used to initialize the object's data members.

</details>

---

### Q3. What is a friend function in C++?

A. A function that can access private and protected members of a class  
B. A function that must be a member of the class  
C. A function that cannot access class members  
D. A function used only to destroy objects  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A function that can access private and protected members of a class**

**Explanation:** A friend function is not a member of the class, but it is granted permission to access its private and protected members.

</details>

---

### Q4. Which of the following is an example of runtime polymorphism in C++?

A. Function overloading  
B. Operator overloading  
C. Function overriding using virtual functions  
D. Constructor overloading  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Function overriding using virtual functions**

**Explanation:** Runtime polymorphism is achieved through virtual functions in C++. The function call is resolved at runtime based on the actual object type.

</details>

---

### Q5. What is a pure virtual function in C++?

A. A function having a body in every derived class  
B. A virtual function assigned `= 0` in the base class  
C. A static member function  
D. A private constructor  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. A virtual function assigned `= 0` in the base class**

**Explanation:** A pure virtual function is declared using `= 0`. It makes the class abstract, so objects of that abstract class cannot be created directly.

</details>

---

### Q6. Which of the following statements about an abstract class is correct?

A. It can always be instantiated directly  
B. It cannot contain member functions  
C. It cannot be used as a base class  
D. It cannot be instantiated directly  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. It cannot be instantiated directly**

**Explanation:** An abstract class cannot be instantiated directly. It is designed to provide a common interface for derived classes.

</details>

---

### Q7. What is operator overloading?

A. Defining additional meaning for an operator for user-defined types  
B. Creating multiple objects of a class  
C. Hiding data members  
D. Calling a constructor repeatedly  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Defining additional meaning for an operator for user-defined types**

**Explanation:** Operator overloading allows operators such as `+`, `-`, and `==` to work with user-defined types in a meaningful way.

</details>

---

### Q8. Which relationship represents a strong whole-part relationship in OOP?

A. Inheritance  
B. Composition  
C. Function overloading  
D. Polymorphism  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Composition**

**Explanation:** Composition represents a strong whole-part relationship. The contained object's lifecycle is generally managed by the containing object.

</details>

---

### Q9. Which relationship represents a weaker whole-part association where the parts can exist independently?

A. Composition  
B. Aggregation  
C. Inheritance  
D. Encapsulation  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Aggregation**

**Explanation:** Aggregation is a weak whole-part relationship. The contained objects can exist independently of the object that refers to them.

</details>

---

### Q10. What is dynamic binding?

A. Binding a function call at compile time only  
B. Allocating memory during compilation  
C. Resolving a function call at runtime  
D. Declaring a variable as static  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Resolving a function call at runtime**

**Explanation:** Dynamic binding determines which function implementation will be executed at runtime. It is commonly associated with runtime polymorphism.

</details>

---

### Q11. What is the main purpose of a copy constructor in C++?

A. To destroy an existing object  
B. To create an object by copying another object  
C. To overload an arithmetic operator  
D. To allocate memory for a class  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To create an object by copying another object**

**Explanation:** A copy constructor initializes a new object using an existing object of the same class.

</details>

---

### Q12. What is a virtual destructor used for in C++?

A. To prevent object creation  
B. To enable proper destruction through a base-class pointer  
C. To overload the destructor  
D. To make all class members static  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. To enable proper destruction through a base-class pointer**

**Explanation:** A virtual destructor ensures that when a derived object is deleted through a base-class pointer, the derived-class destructor is also called.

</details>

---

### Q13. Which of the following best describes message passing in OOP?

A. Objects communicate by sending messages or invoking methods  
B. Objects communicate only through global variables  
C. Classes exchange constructors  
D. Objects communicate only through inheritance  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Objects communicate by sending messages or invoking methods**

**Explanation:** Message passing is a mechanism through which objects communicate by calling methods and exchanging information.

</details>

---

### Q14. Which of the following is true about static member functions in C++?

A. They can directly access non-static data members without an object  
B. They belong to individual objects only  
C. They can be called using the class name  
D. They always require a virtual keyword  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. They can be called using the class name**

**Explanation:** Static member functions belong to the class and can be called using the class name. They cannot directly access non-static members without an object.

</details>

---

### Q15. What is shallow copying?

A. Copying only the class name  
B. Copying member values, including pointer addresses rather than separately duplicating pointed-to resources  
C. Copying only static members  
D. Copying an object without its data members  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Copying member values, including pointer addresses rather than separately duplicating pointed-to resources**

**Explanation:** In a shallow copy, pointer values are copied, so two objects may refer to the same dynamically allocated memory. This can cause problems if memory ownership is not handled carefully.

</details>

---

### Q16. What is deep copying?

A. Copying only the address of an object  
B. Copying only static members  
C. Creating an independent copy of dynamically allocated resources  
D. Deleting the original object  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Creating an independent copy of dynamically allocated resources**

**Explanation:** Deep copying duplicates dynamically allocated resources so that the copied object has its own independent data.

</details>

---

### Q17. Which of the following is NOT a fundamental concept of object-oriented programming?

A. Encapsulation  
B. Inheritance  
C. Polymorphism  
D. Compilation  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. Compilation**

**Explanation:** Encapsulation, inheritance, polymorphism, and abstraction are commonly considered the four fundamental concepts of OOP. Compilation is a process of translating source code.

</details>

---

### Q18. Which of the following statements about an interface is generally correct?

A. It specifies a contract that implementing classes must follow  
B. It is always used to allocate memory  
C. It is the same as an object  
D. It prevents polymorphism  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. It specifies a contract that implementing classes must follow**

**Explanation:** An interface defines a set of methods or behaviours that implementing classes are expected to provide. Its exact features depend on the programming language.

</details>

---

### Q19. Which concept allows the same method name or interface to exhibit different behaviours depending on the object?

A. Encapsulation  
B. Polymorphism  
C. Data hiding  
D. Compilation  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Polymorphism**

**Explanation:** Polymorphism means many forms. It allows the same interface or method call to produce different behaviours depending on the object or context.

</details>

---

### Q20. Consider the following statements:

1. A class can contain static data members.
2. A pure virtual function is declared using `= 0` in C++.
3. A friend function must be a member of the class.

Which statement(s) is/are correct?

A. Only 1  
B. Only 2  
C. 1 and 2 only  
D. 1, 2 and 3  
E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 1 and 2 only**

**Explanation:**
- Statement 1 is correct: A class can have static data members.
- Statement 2 is correct: A pure virtual function is declared using `= 0`.
- Statement 3 is incorrect: A friend function is not a member of the class.

</details>

---

## Quick Revision – Important OOP Concepts

| Concept | Key Point |
|---|---|
| Static Member | Shared by all objects of a class |
| Friend Function | Can access private and protected members |
| Pure Virtual Function | Declared using `= 0` in C++ |
| Abstract Class | Cannot be instantiated directly |
| Operator Overloading | Gives operators additional meaning |
| Composition | Strong whole-part relationship |
| Aggregation | Weak whole-part relationship |
| Dynamic Binding | Function resolution at runtime |
| Copy Constructor | Initializes an object from another object |
| Virtual Destructor | Supports proper derived-object destruction |
| Shallow Copy | Copies pointer addresses |
| Deep Copy | Duplicates dynamically allocated resources |
| Message Passing | Communication between objects |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
