# Composition
In object-oriented programming (OOP), composition is a design principle where one class contains objects of another class as part of its attributes. It represents a "has-a" relationship, meaning that one class is made up of one or more instances of other classes.

Composition allows complex objects to be constructed by combining simpler objects, promoting code reusability and modular design.

1. "Has-a" Relationship:
>* In programming, the Car class would include objects of the Engine, Wheel, and Door classes.

2. Ownership:
>* The containing class (the whole) owns the contained objects (the parts).
>* When the containing class is destroyed, the contained objects are usually destroyed too.

3. Reusability:
>* Classes used in composition can be reused across multiple systems.

4. Encapsulation:
>* The internal structure of the contained objects is hidden, and they are accessed through methods of the containing class.

### Example code:
```cpp
#include <iostream>
using namespace std;

// Part class
class Engine {
public:
    void start() {
        cout << "Engine started." << endl;
    }
};

// Whole class
class Car {
private:
    Engine engine;  // Car has an Engine

public:
    void drive() {
        engine.start();  // Using Engine through Car
        cout << "Car is driving." << endl;
    }
};

int main() {
    Car myCar;
    myCar.drive();
    return 0;
}
```
#### Key point benefits:
1. Modularity:
>* Promotes building smaller, independent classes that are combined to create complex systems.
2. Reusability:
>* Classes used in composition can be reused in other programs or systems.
3. Flexibility:
>* Easier to change or extend the behavior of a system by swapping or modifying individual components.

| Aspect | Composition | Inheritance |
| :---: | ---------- | ------------ |
| Relationship | "has-a" relationship | "Is-a" relationship |
| Coupling | Loosely coupled (independent components) | Tightly coupled (subclass depends on superclass). |
| Reusability | More flexible and reusable | Less flexible, as changes in superclass affect subclasses |
| Example | A car **has-a** engine. | A dog **is-a** mammal. |

#### Side Note:
Composition is a preferred design pattern in many cases as it provides greater flexibility and reduces dependency between components, making systems more maintainable and scalable.