## Abstraction
> Abstraction is a fundamental concept in object-oriented programming (OOP) that focuses on hiding the implementation details of a system and exposing only the relevant or essential features to the user. It allows developers to focus on what an object does rather than how it does it.

![image](https://github.com/user-attachments/assets/c97d0c0f-61c6-4f90-bef0-e41ddbca35f3)


1. Hiding Complexity:
    *  Implementation details are hidden, and only the necessary interface is exposed.
2. Simplify Usage:
    * By providing a simplified interface, abstraction makes systems easier to use and maintain.
3. Achieved Using:
    * **Abstract Classes:** Provide a template with pure virtual functions.
    * **Interfaces:** Define a set of rules or contracts without implementation.
    * **Encapsulation:** Helps in bundling data and methods together and restricting access.
4. Levels of Abstraction:
    * High-level abstraction focuses on overall functionality (e.g., "send email").
    * Low-level abstraction focuses on detailed implementation (e.g., SMTP communication).

## Example code:
```cpp
#include <iostream>
using namespace std;

// Abstract class
class Vehicle {
public:
    virtual void start() const = 0; // Pure virtual function (abstract method)

    void fuelUp() const {          // Concrete method (non-abstract)
        cout << "Filling fuel..." << endl;
    }

    virtual ~Vehicle() {}
};

// Derived class providing implementation
class Car : public Vehicle {
public:
    void start() const override {
        cout << "Car starts with a key." << endl;
    }
};

class Bike : public Vehicle {
public:
    void start() const override {
        cout << "Bike starts with a button." << endl;
    }
};
```
### Key Points:
* Improves code maintainability
* Enhances reusability
* Encourages modularity

## Conclusion:
Abstraction is a design principle that isolates complexity and provides a clear and simple interface, helping developers and users interact with systems effectively. It is a cornerstone of clean and maintainable code in OOP.

Source: https://www.geeksforgeeks.org/abstraction-in-cpp/?ref=gcse_outind

Code Snippets: ChatGPT

