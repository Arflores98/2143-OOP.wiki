# SOLID Principles
They are a set of design guidelines that promote maintainable, scalable, and robust software systems and they represent five core principles to guide developers in creating clean and efficient code.

## The SOLID Principles

### 1. **S: Single Responsibility Principle (SRP)**
**Definition**:  
A class should have only one responsibility or reason to change.  
- Each class should focus on a single task or functionality.
- Makes the code easier to understand, test, and maintain.

**Example code**:  
A class that handles user data should not also handle file operations.  

```cpp
class User {
public:
    string name;
    int age;
    void printDetails() {
        cout << "Name: " << name << ", Age: " << age << endl;
    }
};

class FileManager {
public:
    void saveToFile(string filename, string data) {
        // Save data to a file
    }
};
```

---

### 2. **O: Open/Closed Principle (OCP)**

**Definition**:  
A class should be **open for extension** but **closed for modification**.  
- New functionality should be added by extending a class, not by modifying its existing code.

**Example code**:  
Adding new shapes to a drawing system without modifying the existing code:

```cpp
class Shape {
public:
    virtual void draw() = 0;  // Abstract method
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing Circle" << endl;
    }
};

class Rectangle : public Shape {
public:
    void draw() override {
        cout << "Drawing Rectangle" << endl;
    }
};
```

---

### 3. **L: Liskov Substitution Principle (LSP)**

**Definition**:  
Derived classes must be substitutable for their base classes without affecting the correctness of the program.  
- A subclass should not override the behavior of its parent class in unexpected ways.

**Example code**:  
Using a derived class without altering the functionality of the base class:

```cpp
class Bird {
public:
    virtual void fly() {
        cout << "Bird is flying" << endl;
    }
};

class Sparrow : public Bird {
public:
    void fly() override {
        cout << "Sparrow is flying" << endl;
    }
};
```

---

### 4. **I: Interface Segregation Principle (ISP)**

**Definition**:  
A class should not be forced to implement interfaces it does not use.  
- Split large interfaces into smaller, more specific ones to ensure that classes implement only what they need.

**Example code**:  
Breaking down a large interface into smaller ones:

```cpp
class IPrinter {
public:
    virtual void print() = 0;
};

class IScanner {
public:
    virtual void scan() = 0;
};

class MultiFunctionDevice : public IPrinter, public IScanner {
public:
    void print() override {
        cout << "Printing document" << endl;
    }

    void scan() override {
        cout << "Scanning document" << endl;
    }
};
```

---

### 5. **D: Dependency Inversion Principle (DIP)**

**Definition**:  
High-level modules should not depend on low-level modules; both should depend on abstractions.  
- Abstractions should not depend on details; details should depend on abstractions.

**Example code**:  
Using dependency injection to decouple modules:

```cpp
class INotification {
public:
    virtual void sendNotification(string message) = 0;
};

class EmailNotification : public INotification {
public:
    void sendNotification(string message) override {
        cout << "Sending email: " << message << endl;
    }
};

class NotificationService {
private:
    INotification* notifier;

public:
    NotificationService(INotification* notifier) : notifier(notifier) {}

    void notify(string message) {
        notifier->sendNotification(message);
    }
};

int main() {
    EmailNotification emailNotifier;
    NotificationService service(&emailNotifier);
    service.notify("Hello, World!");
    return 0;
}
```

---

#### **Benefits of Applying SOLID Principles**

1. **Maintainability**:  
   - Easier to modify and extend the codebase without introducing bugs.

2. **Reusability**:  
   - Promotes modular design, making components reusable across projects.

3. **Scalability**:  
   - Ensures that new features can be added with minimal effort.

4. **Testability**:  
   - Classes and components are more independent, making them easier to test.

5. **Decoupling**:  
   - Reduces dependencies between components, enhancing flexibility.

### Conclusion:
By adhering to the SOLID principles, developers can create software that is robust, flexible, and easier to maintain over time.

Code Snippets: ChatGPT

