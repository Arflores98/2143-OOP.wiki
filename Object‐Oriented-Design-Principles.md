# Object-Oriented Design Principles
Object-Oriented Design Principles are guidelines or best practices that help developers design software systems in a structured, reusable, and maintainable way using object-oriented programming (OOP). These principles aim to enhance code readability, minimize complexity, and promote extensibility and reusability of software components.

## Core Object-Oriented Design Principles
**1. Single Responsibility Principle (SRP):**

* Definition: A class should have only one reason to change, meaning it should have only one responsibility.
* Purpose: Reduces complexity by assigning a specific responsibility to each class.
* Example code:
```cpp
class Report {
public:
    void generateReport(); // Handles report generation
};

class ReportPrinter {
public:
    void printReport(); // Handles printing the report
};
```
**2. Open/Closed Principle (OCP):**
* Definition: Classes should be open for extension but closed for modification.
* Purpose: Enables new functionality to be added without changing the existing code.
* Example code:
```cpp
class Shape {
public:
    virtual void draw() = 0; // Abstract method
};

class Circle : public Shape {
public:
    void draw() override {
        // Implementation for drawing a circle
    }
};

class Rectangle : public Shape {
public:
    void draw() override {
        // Implementation for drawing a rectangle
    }
};
```
** 3. Liskov Substitution Principle (LSP):**
* Definition: Objects of a parent class should be replaceable with objects of a subclass without affecting the program's correctness.
* Purpose: Ensures that subclasses can be used interchangeably with their parent classes.
* Example code:
```cpp
class Bird {
public:
    virtual void fly() = 0;
};

class Sparrow : public Bird {
public:
    void fly() override {
        // Sparrow's flying behavior
    }
};
```
**4. Interface Segregation Principle (ISP):**
* Definition: A class should not be forced to implement interfaces it does not use.
* Purpose: Encourages creating smaller, more specific interfaces rather than large, general-purpose ones.
* Example code:
```cpp
class Printer {
public:
    virtual void print() = 0;
};

class Scanner {
public:
    virtual void scan() = 0;
};

class AllInOnePrinter : public Printer, public Scanner {
public:
    void print() override {
        // Printing implementation
    }

    void scan() override {
        // Scanning implementation
    }
};
```
**5. Dependency Inversion Principle (DIP):**
* Definition: High-level modules should not depend on low-level modules; both should depend on abstractions.
* Purpose: Reduces coupling between components by relying on abstractions rather than concrete implementations.
* Example code:
```cpp
class MessageService {
public:
    virtual void sendMessage(const string& message) = 0;
};

class EmailService : public MessageService {
public:
    void sendMessage(const string& message) override {
        // Send email
    }
};

class Notification {
private:
    MessageService* service;

public:
    Notification(MessageService* svc) : service(svc) {}
    void notify(const string& message) {
        service->sendMessage(message);
    }
};
```
## Extra Design Principles:
1.Encapsulation:
>* Bundle data and methods together while restricting direct access to internal implementation details.

2. Abstraction:
>* Focus on essential features and hide unnecessary details from the user.

3. Polymorphism:
>* Use a single interface or method to represent different underlying forms or behaviors.

4. Composition Over Inheritance:
>* Prefer composing objects with specific functionalities rather than creating large inheritance hierarchies.

### Real-World Analogy
* SRP: A chef cooks food, and a waiter serves food. Each role has a single responsibility.
* OCP: A smartphone can have additional apps installed without modifying its operating system.
* LSP: A USB device (mouse, keyboard, or flash drive) should work with any USB port without changing its behavior.
* ISP: A credit card interface should not force a debit card class to implement methods like "credit limit check."
* DIP: A light switch should work with any bulb type as long as they conform to the same interface.

### Benefits of Applying Object-Oriented Design Principles
1. Improved Code Readability: Simplifies understanding and maintenance of code.
2. Increased Reusability: Promotes the reuse of components across different projects.
3. Reduced Complexity: Breaks down a system into manageable and modular components.
4. Enhanced Maintainability: Simplifies bug fixes and feature updates.
5. Better Scalability: Allows for easy extension of the system as requirements grow

Code Snippets: ChatGPT

