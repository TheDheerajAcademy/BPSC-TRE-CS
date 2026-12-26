
# Object-Oriented Programming (OOPs)
## BPSC TRE 4.0 – PGT Computer Science
### Practice Set 04 | Easy to Moderate | 20 Questions

**Instructions:**
- Each question has six options (A–F).
- Select the most appropriate answer.
- Click **Show Answer & Explanation** to check your answer.
- Option E: More than one of the above.
- Option F: None of the above.

---

### Q1. Which of the following best describes early binding?

A. Function calls are resolved at runtime  
B. Function calls are resolved at compile time  
C. Objects are created dynamically  
D. Memory is allocated during execution  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Function calls are resolved at compile time**

**Explanation:** Early binding, also called static binding, resolves function calls during compilation.

</details>

---

### Q2. Which of the following best describes late binding?

A. Function calls are resolved at runtime  
B. Function calls are resolved only during compilation  
C. Variables are declared before execution  
D. Constructors are overloaded  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Function calls are resolved at runtime**

**Explanation:** Late binding, also known as dynamic binding, determines the function to execute at runtime.

</details>

---

### Q3. Which feature of OOP allows an object to take different forms?

A. Encapsulation  
B. Abstraction  
C. Polymorphism  
D. Data hiding  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Polymorphism**

**Explanation:** Polymorphism means many forms. It allows the same interface or method call to exhibit different behaviours.

</details>

---

### Q4. Which of the following is NOT a valid characteristic of a constructor in C++?

A. It has the same name as the class  
B. It has no return type  
C. It can be overloaded  
D. It can be declared as virtual  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: D. It can be declared as virtual**

**Explanation:** Constructors in C++ cannot be virtual. However, constructors can be overloaded and have the same name as their class.

</details>

---

### Q5. Which of the following is true about a private member of a C++ class?

A. It can be accessed directly from any function  
B. It can be accessed directly by derived classes  
C. It can be accessed directly by member functions of the same class  
D. It is accessible through every object  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. It can be accessed directly by member functions of the same class**

**Explanation:** Private members can be accessed directly by member functions and friend functions of the class. Derived classes cannot access them directly.

</details>

---

### Q6. Which of the following supports runtime polymorphism in Java?

A. Method overloading  
B. Method overriding  
C. Constructor overloading  
D. Variable declaration  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Method overriding**

**Explanation:** Method overriding supports runtime polymorphism in Java through dynamic method dispatch.

</details>

---

### Q7. Which of the following is true about an interface in Java?

A. A class can implement multiple interfaces  
B. An interface cannot define any methods  
C. An interface must always be instantiated directly  
D. An interface cannot be implemented by a class  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. A class can implement multiple interfaces**

**Explanation:** Java allows a class to implement multiple interfaces. Interfaces can define abstract methods and, depending on the Java version, default, static, and private methods.

</details>

---

### Q8. Which keyword is used to refer to the immediate parent class in Java?

A. this  
B. super  
C. base  
D. parent  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. super**

**Explanation:** The `super` keyword in Java refers to the immediate parent class. It can be used to access parent-class members and constructors.

</details>

---

### Q9. What is the main purpose of the `protected` access specifier in C++?

A. To make members accessible from anywhere  
B. To restrict access only to the main function  
C. To allow access within the class, its friends, and derived classes  
D. To make members constant  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. To allow access within the class, its friends, and derived classes**

**Explanation:** Protected members are accessible within their class, its friends, and derived classes, subject to the language's access rules.

</details>

---

### Q10. Which of the following is an example of compile-time polymorphism in C++?

A. Virtual function overriding  
B. Dynamic method dispatch  
C. Function overloading  
D. Runtime binding  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: C. Function overloading**

**Explanation:** Function overloading allows multiple functions to share a name but have different parameter lists. The compiler selects the appropriate function.

</details>

---

### Q11. What is the main purpose of an inline function in C++?

A. To request expansion of the function body at the point of call  
B. To prevent inheritance  
C. To create abstract classes  
D. To destroy objects automatically  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. To request expansion of the function body at the point of call**

**Explanation:** An inline function provides a request to the compiler to substitute the function body at the call site. The compiler is not required to perform this substitution.

</details>

---

### Q12. Which of the following is true about a static data member in C++?

A. Every object has a separate copy  
B. It is shared among all objects of the class  
C. It can be accessed only through a constructor  
D. It must always be private  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. It is shared among all objects of the class**

**Explanation:** A static data member belongs to the class rather than to individual objects. All objects share the same static member.

</details>

---

### Q13. Which of the following best describes object serialization?

A. Converting an object into a format suitable for storage or transmission  
B. Destroying an object permanently  
C. Hiding all class members  
D. Converting a class into an abstract class  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. Converting an object into a format suitable for storage or transmission**

**Explanation:** Serialization converts an object's state into a representation that can be stored or transmitted. Deserialization reconstructs the object from that representation.

</details>

---

### Q14. Which principle of OOP helps reduce dependency between software components?

A. Tight coupling  
B. Loose coupling  
C. Multiple inheritance  
D. Operator overloading  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Loose coupling**

**Explanation:** Loose coupling reduces dependencies between components, making software easier to maintain, test, and modify.

</details>

---

### Q15. What is cohesion in object-oriented design?

A. The degree to which elements within a module are related  
B. The number of objects created  
C. The amount of memory used by an object  
D. The process of converting source code into machine code  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. The degree to which elements within a module are related**

**Explanation:** Cohesion measures how closely related the responsibilities of a module or class are. High cohesion is generally desirable.

</details>

---

### Q16. Which of the following is a benefit of encapsulation?

A. It exposes all internal data  
B. It improves data protection and controlled access  
C. It eliminates the need for classes  
D. It prevents object creation  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. It improves data protection and controlled access**

**Explanation:** Encapsulation protects an object's internal state by controlling how data is accessed and modified.

</details>

---

### Q17. Which design principle suggests that a class should have only one reason to change?

A. Open-Closed Principle  
B. Single Responsibility Principle  
C. Liskov Substitution Principle  
D. Dependency Inversion Principle  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Single Responsibility Principle**

**Explanation:** The Single Responsibility Principle states that a class should have one primary responsibility and one reason to change.

</details>

---

### Q18. Which SOLID principle states that software entities should be open for extension but closed for modification?

A. Single Responsibility Principle  
B. Open-Closed Principle  
C. Interface Segregation Principle  
D. Dependency Inversion Principle  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. Open-Closed Principle**

**Explanation:** The Open-Closed Principle encourages extending software behaviour without unnecessarily modifying existing, tested code.

</details>

---

### Q19. Which of the following is true about a copy constructor in C++?

A. It initializes an object using another object of the same class  
B. It must always be private  
C. It is used only to destroy objects  
D. It cannot accept a reference parameter  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: A. It initializes an object using another object of the same class**

**Explanation:** A copy constructor initializes a new object from an existing object of the same class. A commonly used form accepts a constant reference to the source object.

</details>

---

### Q20. Consider the following statements:

1. Function overloading is an example of compile-time polymorphism.
2. A constructor in C++ can be virtual.
3. A static data member is shared by all objects of a class.
4. A destructor in C++ can be overloaded.

Which statement(s) is/are correct?

A. 1 and 2 only  
B. 1 and 3 only  
C. 2 and 4 only  
D. 1, 3 and 4 only  

E. More than one of the above  
F. None of the above  

<details>
<summary><strong>Show Answer & Explanation</strong></summary>

**Correct Answer: B. 1 and 3 only**

**Explanation:**
- Statement 1 is correct: Function overloading is compile-time polymorphism.
- Statement 2 is incorrect: Constructors cannot be virtual in C++.
- Statement 3 is correct: Static data members are shared by all objects.
- Statement 4 is incorrect: A class can have only one destructor; destructors cannot be overloaded.

</details>

---

## Quick Revision – Important OOP Concepts

| Concept | Key Point |
|---|---|
| Early Binding | Function call resolved at compile time |
| Late Binding | Function call resolved at runtime |
| Runtime Polymorphism | Commonly achieved through method overriding |
| Constructor | Cannot be virtual in C++ |
| Interface | Defines a contract for implementing classes |
| `super` | Refers to the immediate parent class in Java |
| Protected | Accessible within class and derived classes |
| Inline Function | Requests expansion at the call site |
| Serialization | Converts object state into a storable/transmittable format |
| Loose Coupling | Reduces dependencies |
| Cohesion | Measures relatedness within a module |
| Encapsulation | Controls access to internal data |
| SRP | One primary responsibility |
| OCP | Open for extension, closed for modification |
| Copy Constructor | Initializes an object from another object |

---


**The Dheeraj Academy | BPSC TRE 4.0 – PGT Computer Science**
