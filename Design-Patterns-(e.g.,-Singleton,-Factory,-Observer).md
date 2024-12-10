# Design Patterns
Design patterns in software engineering are **reusable solutions** to common problems encountered in software design. They are not code but templates or guidelines that help developers design flexible, maintainable, and scalable systems.

Design patterns can be categorized into three main types:
1. **Creational Patterns:** Deals with object creation.
2. **Structural Patterns:** Deals with the composition of classes or objects.
3. **Behavioral Patterns:** Deals with object collaboration and communication.

***
## 1. Singleton Pattern (Creational):
Ensures that a class has only **one instance** and provides a global point of access to it.
* Use case: Managing shared resources like configuration settings, logging, or database connections.

### Example code:
```cpp
#include <iostream>
using namespace std;

class Singleton {
private:
    static Singleton* instance; // Static instance pointer
    Singleton() {}  // Private constructor to prevent instantiation

public:
    static Singleton* getInstance() {
        if (instance == nullptr) {
            instance = new Singleton();
        }
        return instance;
    }

    void showMessage() {
        cout << "Singleton instance accessed!" << endl;
    }
};

// Initialize static member
Singleton* Singleton::instance = nullptr;

int main() {
    Singleton* s1 = Singleton::getInstance();
    Singleton* s2 = Singleton::getInstance();

    s1->showMessage();

    cout << "Are both instances the same? " << (s1 == s2) << endl;
    return 0;
}
```
### Output:
```cpp
Singleton instance accessed!
Are both instances the same? 1
```

***
## 2. Factory Pattern (Creational):
Provides a way to create objects without specifying the exact class of object that will be created.
* Use Case: Simplifies object creation, especially when the type of object depends on runtime conditions.

### Example code:
```cpp
#include <iostream>
#include <memory>
using namespace std;

class Shape {
public:
    virtual void draw() = 0;
    virtual ~Shape() {}
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing a Circle" << endl;
    }
};

class Rectangle : public Shape {
public:
    void draw() override {
        cout << "Drawing a Rectangle" << endl;
    }
};

class ShapeFactory {
public:
    static unique_ptr<Shape> createShape(const string& type) {
        if (type == "Circle") return make_unique<Circle>();
        if (type == "Rectangle") return make_unique<Rectangle>();
        return nullptr;
    }
};

int main() {
    unique_ptr<Shape> shape = ShapeFactory::createShape("Circle");
    shape->draw();

    shape = ShapeFactory::createShape("Rectangle");
    shape->draw();

    return 0;
}
```
### Output:
```cpp
Drawing a Circle
Drawing a Rectangle
```

***
## 3. Observer Pattern (Behavioral):
Defines a **one-to-many** dependency between objects so that when one object changes its state, all its dependents (observers) are notified.
* Use Case: Implementing event-driven systems like GUI frameworks or publish/subscribe mechanisms.

### Example code:
```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

class Observer {
public:
    virtual void update(const string& message) = 0;
    virtual ~Observer() {}
};

class Subject {
private:
    vector<Observer*> observers;

public:
    void attach(Observer* observer) {
        observers.push_back(observer);
    }

    void notify(const string& message) {
        for (Observer* observer : observers) {
            observer->update(message);
        }
    }
};

class ConcreteObserver : public Observer {
private:
    string name;

public:
    ConcreteObserver(const string& name) : name(name) {}
    void update(const string& message) override {
        cout << "Observer " << name << " received: " << message << endl;
    }
};

int main() {
    Subject subject;

    ConcreteObserver observer1("Observer1");
    ConcreteObserver observer2("Observer2");

    subject.attach(&observer1);
    subject.attach(&observer2);

    subject.notify("Hello, Observers!");

    return 0;
}
```
### Output:
```cpp
Observer Observer1 received: Hello, Observers!
Observer Observer2 received: Hello, Observers!
```

***
### Key Points:
* Code reusability
* Improves communication
* Flexable

|Pattern|Category|Purpose|Example Use Case|
|:---:|----------|-------|----------------|
|Singleton|Creational|Ensures only one instance of a class exists|Logger, configuration manager|
|Factory|Creational|Creates objects without specifying exact class|GUI framework creating widgets|
|Observer|Behavioral|Notifies multiple objects of state changes in one object|Event listeners in GUI applications|

Sources: Code Snippets: ChatGPT
