# Abstract Classes and Interfaces
## Abstract Classes 
> An abstract class is a cornerstone of polymorphism in C++. It allows you to define a common interface for a group of related classes while leaving the implementation details to the derived classes.
* A function declared with the syntax = 0. Must be overridden in any derived class; otherwise, the derived class will also be abstract.
* Example:
``` cpp
virtual void draw() const = 0;
```

* Abstract classes are intended to be inherited. Derived classes implement the pure virtual functions and provide concrete functionality.
* You cannot create an object of an abstract class directly. However, pointers or references to an abstract class can be used.
* An abstract class can have member variables, constructors, destructors, and non-pure virtual functions to provide default behavior.

#### Key Points:
1. Used for
2. Can
3. Includes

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
* It defines
* In C++

#### Key Points
1. Provides
2. Doesn't
3. A class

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