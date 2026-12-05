
# Object-Oriented Programming (OOPs)
## BPSC TRE 4.0 – PGT Computer Science
### Practice Set 03 | Easy to Moderate | 20 Questions

**Instructions:**
- Each question has six options (A–F).
- Select the most appropriate answer.
- Click **Show Answer & Explanation** to check your answer.
- Option E: More than one of the above.
- Option F: None of the above.

---

### Q1. Which access specifier provides the highest level of restriction in C++?

A. Public  
B. Protected  
C. Private  
D. Global  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Private**

**Explanation:** Private members can be accessed directly only by member functions and friends of the class. They cannot be accessed directly from outside the class.

</details>

---

### Q2. What is the default access specifier of a class in C++?

A. Public  
B. Private  
C. Protected  
D. Static  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Private**

**Explanation:** In C++, class members are private by default. In a structure (`struct`), members are public by default.

</details>

---

### Q3. Which type of inheritance allows a class to inherit properties from more than one base class?

A. Single inheritance  
B. Multilevel inheritance  
C. Multiple inheritance  
D. Hierarchical inheritance  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Multiple inheritance**

**Explanation:** Multiple inheritance occurs when a derived class inherits from two or more base classes.

</details>

---

### Q4. In which type of inheritance does a class inherit from a derived class?

A. Single inheritance  
B. Multilevel inheritance  
C. Multiple inheritance  
D. Hierarchical inheritance  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Multilevel inheritance**

**Explanation:** In multilevel inheritance, one class inherits from another derived class, forming a chain of inheritance.

</details>

---

### Q5. Which inheritance structure occurs when multiple derived classes inherit from one base class?

A. Multiple inheritance  
B. Hybrid inheritance  
C. Hierarchical inheritance  
D. Multilevel inheritance  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Hierarchical inheritance**

**Explanation:** In hierarchical inheritance, two or more derived classes inherit from the same base class.

</details>

---

### Q6. What is the diamond problem in multiple inheritance?

A. Difficulty in creating constructors  
B. Ambiguity caused when a class inherits the same base class through multiple paths  
C. Inability to overload operators  
D. Failure of data encapsulation  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Ambiguity caused when a class inherits the same base class through multiple paths**

**Explanation:** The diamond problem occurs when a derived class receives duplicate copies of a common base class through different inheritance paths. C++ virtual inheritance can help solve this problem.

</details>

---

### Q7. Which keyword is used to prevent a class from being inherited in Java?

A. static  
B. final  
C. private  
D. abstract  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. final**

**Explanation:** In Java, declaring a class as `final` prevents other classes from extending it.

</details>

---

### Q8. Which of the following best describes method overriding?

A. Defining methods with the same name but different parameters in the same class  
B. Redefining an inherited method in a derived class  
C. Defining multiple constructors  
D. Creating multiple objects of the same class  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Redefining an inherited method in a derived class**

**Explanation:** Method overriding occurs when a derived class provides its own implementation of an inherited method, following the language's overriding rules.

</details>

---

### Q9. Which concept is commonly associated with compile-time polymorphism?

A. Virtual function  
B. Function overloading  
C. Dynamic method dispatch  
D. Runtime method overriding  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Function overloading**

**Explanation:** Function overloading allows multiple functions to have the same name with different parameter lists. The compiler determines which function to call.

</details>

---

### Q10. Which of the following is true about a constructor in C++?

A. It must have a return type  
B. It has the same name as the class  
C. It is called only when an object is destroyed  
D. It must always be private  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. It has the same name as the class**

**Explanation:** A C++ constructor has the same name as its class and does not have a return type, not even `void`.

</details>

---

### Q11. Which constructor is called when an object is created without passing arguments, provided a matching constructor is available?

A. Copy constructor  
B. Default constructor  
C. Parameterized constructor  
D. Destructor  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Default constructor**

**Explanation:** A default constructor is a constructor that can be called without arguments. It may be compiler-generated or explicitly defined by the programmer.

</details>

---

### Q12. What is the primary purpose of a destructor in C++?

A. To initialize an object  
B. To overload a function  
C. To perform cleanup when an object is destroyed  
D. To create a new class  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. To perform cleanup when an object is destroyed**

**Explanation:** A destructor is used to release resources and perform cleanup when an object is destroyed. Its name is the class name preceded by a tilde (`~`).

</details>

---

### Q13. Which of the following statements about encapsulation is correct?

A. It combines data and methods into a single unit  
B. It always makes all data public  
C. It prevents the creation of objects  
D. It is the same as inheritance  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. It combines data and methods into a single unit**

**Explanation:** Encapsulation bundles data and the methods that operate on that data within a class. Access control helps protect the internal state of an object.

</details>

---

### Q14. Which OOP concept hides implementation details and exposes only essential features?

A. Inheritance  
B. Abstraction  
C. Compilation  
D. Aggregation  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Abstraction**

**Explanation:** Abstraction focuses on essential features while hiding unnecessary implementation details.

</details>

---

### Q15. Which of the following is an example of an is-a relationship?

A. A car has an engine  
B. A student has a notebook  
C. A dog is an animal  
D. A computer has a keyboard  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. A dog is an animal**

**Explanation:** An is-a relationship represents inheritance. A dog is a type of animal, so this is an example of an is-a relationship.

</details>

---

### Q16. Which of the following represents a has-a relationship?

A. A teacher is a person  
B. A car has an engine  
C. A square is a shape  
D. A dog is an animal  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. A car has an engine**

**Explanation:** A has-a relationship represents object association or composition. A car contains or uses an engine.

</details>

---

### Q17. In C++, which operator is used to access a member of an object through an object pointer?

A. Dot (`.`)  
B. Scope resolution (`::`)  
C. Arrow (`->`)  
D. Address-of (`&`)  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Arrow (`->`)**

**Explanation:** The arrow operator (`->`) is used to access members through a pointer to an object. For example, `ptr->display()`.

</details>

---

### Q18. What does the `this` pointer refer to in C++?

A. The base class object  
B. The current object  
C. The next object in memory  
D. A static object  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. The current object**

**Explanation:** The `this` pointer refers to the current object whose non-static member function is being executed.

</details>

---

### Q19. Which of the following statements about inheritance is correct?

A. It supports code reusability  
B. It allows derived classes to reuse accessible members of base classes  
C. It represents an is-a relationship  
D. All of the above  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. All of the above**

**Explanation:** Inheritance promotes code reuse, allows derived classes to use accessible base-class members, and commonly represents an is-a relationship.

</details>

---

### Q20. Consider the following statements:

1. A constructor has no return type in C++.
2. A destructor can be overloaded in C++.
3. A class can have multiple constructors.

Which statement(s) is/are correct?

A. Only 1  
B. Only 2  
C. 1 and 3 only  
D. 1, 2 and 3  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. 1 and 3 only**

**Explanation:**
- Statement 1 is correct: A constructor has no return type.
- Statement 2 is incorrect: A class can have only one destructor; destructors cannot be overloaded.
- Statement 3 is correct: A class can have multiple constructors with different parameter lists.

</details>

---

## Quick Revision – Important OOP Concepts

| Concept | Key Point |
|---|---|
| Private | Accessible directly within the class and its friends |
| Default Class Access | Private in C++ |
| Multiple Inheritance | Inherits from multiple base classes |
| Multilevel Inheritance | Inheritance in a chain |
| Hierarchical Inheritance | Multiple derived classes share one base class |
| Diamond Problem | Ambiguity through multiple inheritance paths |
| Method Overriding | Redefining an inherited method |
| Function Overloading | Same function name, different parameters |
| Default Constructor | Can be called without arguments |
| Destructor | Performs cleanup when an object is destroyed |
| Encapsulation | Bundles data and methods |
| Abstraction | Hides implementation details |
| Is-a Relationship | Commonly represented by inheritance |
| Has-a Relationship | Commonly represented by composition or association |
| `this` Pointer | Refers to the current object |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
