# Abstract Classes and Interfaces
## Abstract Classes 
> An abstract class is a cornerstone of polymorphism. It allows you to define a common interface for a group of related classes while leaving the implementation details to the derived classes.

* A class that contains at least one pure virtual function and can't be instantiated directly.
* Must be overridden in any derived class; otherwise, the derived class will also be abstract.
* Example:
``` cpp
virtual void draw() const = 0;
```

* Pure Virtual Function: Abstract classes are intended to be inherited. Derived classes implement the pure virtual functions and provide concrete functionality.
* You cannot create an object of an abstract class directly. However, pointers or references to an abstract class can be used.


#### Key Points:
1. A function declared with the syntax = 0. 
2. Can have member variables, constructors, destructors, and non-pure virtual functions to provide default behavior.
3. Includes inheritance and cannot be instantiated.

### Code Example:
```cpp
#include <iostream>
using namespace std;

// Abstract class
class Shape {
public:
    // Pure virtual function
    virtual void draw() const = 0;

    // A normal (non-pure) virtual function
    virtual void displayArea() const {
        cout << "Area calculation not implemented." << endl;
    }
```
## Interfaces
> An interface in programming defines a contract or a set of rules that classes must follow without providing any implementation details. In C++, interfaces are implemented using a class that has only pure virtual functions (functions declared with = 0) and no member variables or concrete methods.

* Pure Virtual Functions Only: All member functions in an interface are pure virtual, meaning they must be overridden in derived classes.
* Example:
```cpp
virtual void print() const = 0;
```

* Interfaces do not provide any method implementations, leaving it entirely to the derived classes.
* Typically, interfaces do not have member variables. They serve solely as a contract for behavior.
* In C++, interfaces can be combined with other classes via multiple inheritance to provide flexibility.
* Just like abstract classes, interfaces cannot be instantiated directly.

#### Key Points
1. Interfaces are used to define common behaviors that multiple unrelated classes can implement, promoting loose coupling and polymorphism.
2. Has multiple inheritance and can't be insatiated
3. No implementation and no member variables. 

### Code Example:
```cpp
#include <iostream>
using namespace std;

// Interface
class Printable {
public:
    virtual void print() const = 0;
    virtual ~Printable() {}
};

class Document : public Printable {
public:
    void print() const override {
        cout << "Printing document..." << endl;
    }
};

class Image : public Printable {
public:
    void print() const override {
        cout << "Printing image..." << endl;
    }
};
```
![image](https://github.com/user-attachments/assets/4388c263-b343-4100-bb10-88f6672dad03)

Source: https://www.geeksforgeeks.org/difference-between-abstract-class-and-interface-in-java/

### Key Differences:
1. Abstract Class: Can have member variables, constructors, and both pure virtual and regular methods.
2. Interface: Typically, a class with all methods as pure virtual and no data members (to mimic interfaces in other languages).

Source: https://www.geeksforgeeks.org/pure-virtual-functions-and-abstract-classes/?ref=gcse_outind

Code Snippets: ChatGPT

