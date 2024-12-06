# Inheritance
Inheritance is a fundamental concept in OOP that allows one class (the child class or subclass) to inherit the properties and behaviors of another class (the parent class or superclass). This enables reuse of existing code and facilitates the creation of hierarchical relationships between classes.

1.Parent Class (Superclass):
* The class whose members (attributes and methods) are inherited by another class.

2.Child Class (Subclass):
* The class that inherits from the parent class. It can:
>* Use the parent's attributes and methods.
>* Override or extend the functionality of the parent.

3.Types of Inheritance:
* Single Inheritance: One subclass inherits from one parent class.
* Multiple Inheritance: One subclass inherits from multiple parent classes.
* Multilevel Inheritance: A class inherits from a class, which itself inherits from another class.
* Hierarchical Inheritance: Multiple subclasses inherit from the same parent class.
* Hybrid Inheritance: A combination of multiple inheritance types.

4.Access Modifiers and Inheritance:
* The visibility of the parent class members in the child class depends on their access level (**public, protected, private**).

### Example code (Basic Inheritance):
```cpp
#include <iostream>
using namespace std;

// Parent class
class Animal {
public:
    void eat() {
        cout << "This animal eats food." << endl;
    }
};

// Child class
class Dog : public Animal {
public:
    void bark() {
        cout << "The dog barks." << endl;
    }
};

int main() {
    Dog myDog;

    myDog.eat();  // Inherited method from Animal
    myDog.bark(); // Method from Dog

    return 0;
}
```
### Output:
```cpp
This animal eats food.
The dog barks.
```

### Example code (Overriding Methods):
```cpp
#include <iostream>
using namespace std;

// Parent class
class Animal {
public:
    virtual void sound() {
        cout << "Animals make sounds." << endl;
    }
};

// Child class
class Dog : public Animal {
public:
    void sound() override {
        cout << "Dogs bark." << endl;
    }
};

int main() {
    Animal* myAnimal;
    Dog myDog;

    myAnimal = &myDog;
    myAnimal->sound(); // Calls Dog's overridden method

    return 0;
}
```
### Output:
```cpp
Dogs bark.
```
## Advantages:
* Code Reusability:
>* Avoids duplicating code by reusing existing functionality in the parent class.
* Improved Maintainability:
>* Changes in the parent class automatically propagate to the child classes.
* Extensibility:
>* New features can be added to child classes without modifying the parent class.
* Polymorphism Support:
>* Enables dynamic behavior through method overriding.

## Disadvantages:
* Increased Coupling:
>* Child classes depend on the implementation of parent classes, making changes to the parent class potentially impact all subclasses.
* Complex Hierarchies:
>* Deep inheritance chains can make code harder to understand and maintain.
*Overhead:
>* May introduce additional overhead in terms of memory and performance, especially with polymorphism.

### Conclusion:
Inheritance promotes modular, maintainable, and extensible code, making it a cornerstone of object-oriented programming.