### **Question 1**

**Which of the design principles below are utilized by the Strategy pattern?**
I. Encapsulate what varies.
II. Strive for loosely coupled designs between objects that interact.
III. Favor composition over inheritance.
IV. Classes should be open for extension but closed for modification.
V. Program to interfaces, not implementation.

* I, III, and V
* I, II, and IV
* II, III, and V
* I, IV, and V
* II, III, and IV

**Answer:** I, III, and V (Correct)

---

### **Question 2**

**Patterns are not ______, they are ______. Which of the below pairs best completes the statement above?**

* invented - discovered
* developed - designed
* conceived - devised
* discovered - developed
* designed - invented

**Selected Answer:** developed - designed (Incorrect)
**Correct Answer:** invented - discovered

---

### **Question 3**

**Which design pattern should you use when many related classes differ only in their behavior, or you need different variants of an algorithm? For example, you might define algorithms reflecting different space/time trade-offs.**

* Strategy
* Observer
* Command
* Decorator
* Singleton

**Selected Answer:** Decorator (Incorrect)
**Correct Answer:** Strategy

---

### **Question 4**

**Which pattern does the object model in the figure represent?**

![Object model with a Client, a SortAlgorithm interface with a sort() method, and concrete implementations BubbleSort, HeapSort, and ShellSort.](https://storage.googleapis.com/discover-prod-storage/images/2024-05-24/3edc51f84d65074d44007b5a8e0f1ddc.png)

* Strategy
* Factory method
* Decorator
* Singleton
* Command

**Selected Answer:** Factory method (Incorrect)
**Correct Answer:** Strategy

---

### **Question 5**

**Which of the following describes the utility of the setChanged() method in the Observer pattern?**

* Marks the Observable object as having been altered
* Sends a notification to observers
* Cancels sending a notification to observers
* Allows adding an observer
* Deletes all observers

**Selected Answer:** Sends a notification to observers (Incorrect)
**Correct Answer:** Marks the Observable object as having been altered

---

### **Question 6**

**Which of the design principles below are violated by built-in java.util.Observable?**
I. Strive for loosely coupled designs between objects that interact.
II. Favor composition over inheritance.
III. Program to interfaces, not implementation.

* II and III
* I, II, and III
* I and III
* Only II
* Only III

**Selected Answer:** I, II, and III (Incorrect)
**Correct Answer:** II and III

---

### **Question 7**

**Which of the below statements are NOT correct about the Observer pattern?**
I. Subjects, or Observables, update Observers using a common interface.
II. Observers cannot pull data from the Subject.
III. Subject or Observable notifies Observers with a strict order.

* II and III
* Only II
* Only III
* I and II
* I, II, and III

**Selected Answer:** I and II (Incorrect)
**Correct Answer:** II and III

---

### **Question 8**

**Which pattern does the object model in the figure represent?**

![Object model with a Client, a Subject with registerView(), modify(), and getState() methods, and a View with an update() method. There are concrete implementations GraphicalView and TabularView.](https://storage.googleapis.com/discover-prod-storage/images/2024-05-24/e90c749020bd9b2dd0a5d2b7d2f9d658.png)

* Observer
* Strategy
* Decorator
* Command
* Abstract Factory

**Answer:** Observer (Correct)

---

### **Question 9**

**Which of the design principles below are utilized by the Decorator pattern?**
I. Encapsulate what varies.
II. Strive for loosely coupled designs between objects that interact.
III. Favor composition over inheritance.
IV. Classes should be open for extension but closed for modification.
V. Program to interfaces, not implementation.

* III and IV
* I, II, and IV
* II, III, and IV
* IV and V
* I, III, and IV

**Selected Answer:** I, II, and IV (Incorrect)
**Correct Answer:** III and IV

---

### **Question 10**

**Which of the following statements is NOT correct about the Decorator pattern?**

* Component should be an abstract class, not an interface.
* Decorators add new behavior to the component at runtime.
* A component can be wrapped with any number of decorators.
* Decorators mirror the type of component they decorate.
* Decorator pattern utilizes composition and delegation to add new behavior.

**Selected Answer:** Decorator pattern utilizes composition and delegation to add new behavior. (Incorrect)
**Correct Answer:** Component should be an abstract class, not an interface.

---

### **Question 11**

**Which design pattern should you use when you want to add extra functionality to individual objects dynamically and transparently, that is, without affecting other objects?**

* Decorator
* Strategy
* Command
* Observer
* Factory method

**Selected Answer:** Factory method (Incorrect)
**Correct Answer:** Decorator

---

### **Question 12**

**Which design pattern should you use when a class wants its subclasses to specify the objects it creates?**

* Factory method
* Abstract factory
* Singleton
* Decorator
* Command

**Answer:** Factory method (Correct)

---

### **Question 13**

**Which of the following statements about the Factory Method pattern is NOT correct?**

* Factory method has to be defined abstract.
* Product and creator classes form a parallel class hierarchy.
* Subclasses decide which concrete class to instantiate.
* Defines an interface for creating an object.
* Concrete creator classes can make parameterized instantiation.

**Selected Answer:** Subclasses decide which concrete class to instantiate. (Incorrect)
**Correct Answer:** Factory method has to be defined abstract.

---

### **Question 14**

**Which of the below statements are NOT correct?**
I. All factories encapsulate object creation.
II. Simple factory is a design pattern.
III. Factory Method relies on object composition.
IV. Abstract Factory promotes loose coupling.
V. Methods of Abstract Factory are often implemented as factory methods.

* II and III
* I and IV
* II, III, and IV
* I, II, and V
* II and V

**Selected Answer:** II and V (Incorrect)
**Correct Answer:** II and III

---

### **Question 15**

**Which design pattern should you use when a system should be configured with one of the multiple families of products?**

* Abstract factory
* Factory method
* Decorator
* Simple factory
* Strategy

**Answer:** Abstract factory (Correct)

---

### **Question 16**

**Which of the following statements does not help to avoid violation of the Dependency Inversion Principle?**

* No method should overload a method of its base class.
* No class should extend from a concrete class.
* No attribute should hold a reference to a concrete class.
* No method should override a concrete method of its base class.
* None of the options.

**Selected Answer:** No method should override a concrete method of its base class. (Incorrect)
**Correct Answer:** No method should overload a method of its base class.

---

### **Question 17**

**Which design pattern should you use when there must be exactly one instance of a class, and it must be accessible to clients from a well-known access point?**

* Singleton
* Strategy
* Factory method
* Decorator
* Observer

**Answer:** Singleton (Correct)

---

### **Question 18**

**Which of the below statements are correct?**
I. Constructor of Singleton is defined as protected.
II. Singleton classes violate the Single Responsibility Principle.
III. getInstance() method should be defined static.

* II and III
* Only II
* Only III
* I and III
* I, II, and III

**Answer:** II and III (Correct)

---

### **Question 19**

**Which design pattern should you use when you want to parameterize objects by an action to perform?**

* Command
* Factory method
* Observer
* Singleton
* Abstract factory

**Selected Answer:** Abstract factory (Incorrect)
**Correct Answer:** Command

---

### **Question 20**

**Which pattern does the object model in the figure represent?**

![Object model with a Client, a CallbackInterface with an execute() method, concrete implementations CallbackOne and CallbackTwo, and a Receiver with doThis() and doThat() methods.](https://storage.googleapis.com/discover-prod-storage/images/2024-05-24/4984f884511d331168f081c7f9996f13.png)

* Command
* Factory method
* Decorator
* Observer
* Strategy

**Answer:** Command (Correct)
