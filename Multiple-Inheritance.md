# Multiple Inheritance
It allows a class to inherit attributes and behaviors (methods) from more than one base class. This means the derived class can access and use properties and methods of all its parent classes.

In C++, multiple inheritance is supported, making it possible to create complex hierarchies by combining functionality from multiple classes.

## Syntax of Multiple Inheritance:
```cpp
class Base1 {
    // Members of Base1
};

class Base2 {
    // Members of Base2
};

class Derived : public Base1, public Base2 {
    // Members of Derived
};
```
### Example code (Multiple Inheritance):
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    void eat() {
        cout << "This animal can eat." << endl;
    }
};

class Bird {
public:
    void fly() {
        cout << "This bird can fly." << endl;
    }
};

class Bat : public Animal, public Bird {
public:
    void sound() {
        cout << "This bat makes a sound." << endl;
    }
};

int main() {
    Bat bat;
    bat.eat();   // From Animal
    bat.fly();   // From Bird
    bat.sound(); // From Bat

    return 0;
}
```

## Advantages:
1. Allows combining functionalities from multiple classes without rewriting them.
2. Modeling Real-World Scenarios: Suitable for scenarios where an entity needs to exhibit properties of multiple classes (e.g., a Bat is both an Animal and a Bird).
3. Flexible

## Challenges:
1. Ambiguity: 
>* When two base classes have a method with the same name, the compiler can face ambiguity about which method to call.

### Example:
```cpp
class A {
public:
    void show() {
        cout << "From class A" << endl;
    }
};

class B {
public:
    void show() {
        cout << "From class B" << endl;
    }
};

class C : public A, public B {
    // Ambiguity for show()
};

int main() {
    C obj;
    // obj.show(); // Compiler error: Ambiguous
    obj.A::show(); // Resolving ambiguity
    obj.B::show(); // Resolving ambiguity
    return 0;
}
```
2. Diamond Problem:
>* Occurs when a derived class inherits from two classes that have a common base class, leading to redundancy or ambiguity.
>* Solution: Use virtual inheritance
### Example code:
```cpp
class A {
public:
    void show() {
        cout << "From class A" << endl;
    }
};

class B : virtual public A {};
class C : virtual public A {};

class D : public B, public C {};

int main() {
    D obj;
    obj.show(); // Resolves ambiguity using virtual inheritance
    return 0;
}
```
3. Increased Complexity:
>* Managing relationships between multiple parent classes and resolving ambiguities can make the code harder to maintain.

![image](https://github.com/user-attachments/assets/e2d9d189-e635-4d08-91c3-e7d8300aa01a)

Source: https://www.geeksforgeeks.org/multiple-inheritance-in-c/?ref=gcse_outind

***

### Best Practices:
1. Avoid multiple inheritance if possible, as it can lead to ambiguity and complexity.
2. Use interfaces (pure abstract classes) to simulate multiple inheritance when behavior needs to be shared without data members.
3. Prefer composition over inheritance if functionality can be modeled without hierarchical relationships.

Source: Code Snippets: ChatGPT