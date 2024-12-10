# Concrete class
It's a class that can be instantiated (i.e., objects can be created from it). Unlike abstract classes, which cannot be instantiated directly, a concrete class provides complete implementations for all its methods, and all of its methods can be invoked on instances of the class.

## Key Points
1. Complete Implementation:
    * A concrete class must provide the implementation for all of its methods. It cannot contain any pure virtual methods (which would make it abstract).
2. Instantiable:
    * You can create objects (instances) of a concrete class.
3. No Pure Virtual Functions:
    * Unlike abstract classes, a concrete class does not have any pure virtual functions. If it has virtual functions, they have complete definitions.

### **Example code:**
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void speak() {  // Concrete method
        cout << "Some animal sound" << endl;
    }
};

class Dog : public Animal {
public:
    void speak() override {  // Concrete method that overrides base class method
        cout << "Woof! Woof!" << endl;
    }
};

int main() {
    Dog dog;
    dog.speak();  // Output: Woof! Woof!
    return 0;
}
```
#### **Note:**
In this example, `Dog` is a concrete class because it provides a full implementation of the `speak()` method, and an object of type `Dog` can be instantiated.

![image](https://github.com/user-attachments/assets/c81f8c3b-96a2-4403-908a-07778086ccdc)

### An example to show concrete base and derived classes
```cpp
#include <iostream>
using namespace std;
 
// Concrete Base Class
class Base {
public:
    int a;
};
 
// Concrete Derived Class
class Derived : public Base {
public:
    int b;
};
 
// Driver Code
int main()
{
    
    Derived obj;// Initialise an object of derived class     
    obj.b = 3;// Assign value to Derived class variable
    obj.a = 4; // Assign value to Base class variable via derived class
    cout << "Value from derived class: "<< obj.b << endl; 
    cout << "Value from base class: "<< obj.a << endl; 
    return 0;
}
```
### Output:
```cpp
Value from derived class: 3
Value from derived class: 4
```

|Concrete Base Class | Concrete Derived class|
|--- | ---|
|Helps to derive or create new classes | Derived out of base class|
|Also called parent class | Also called child class|
|Cannot inherit properties and methods of child class | Can inherit properties and methods of parent class|
|Can be used as stand-alone class | Cannot be used as a stand-alone class|

## Benefits of Concrete Classes
1. **Instantiation:**
    * Concrete classes are fully functional and can be used to create objects directly.
2. **Complete Behavior:**
    * They implement all the methods needed for specific behavior, making them suitable for use in applications.
3. **Reusability:**
    * Once defined, concrete classes can be reused by creating instances and interacting with them.

### Concrete vs Abstract Class
|Feature | Concrete Class | Abstract Class |
|:---:|---|---|
|Instantiation | Can be instantiated (objects created) | Cannot be instantiated directly |
|Methods | Must have fully implemented methods | Can have abstract (pure virtual) methods|
|Usage | Provides full functionality | Used as the base for other classes to inherit from|

**More Examples:**
A concrete class is like a **fully-built car** that you can drive. You can instantiate it, take it for a ride, and use all its features.
On the other hand, an abstract class is like a **blueprint** for building a car—though useful for defining general features, it can't be used directly to create a car.

In summary, a concrete class is a complete, functional class that can be instantiated and used in programs.

Sources: https://iq.opengenus.org/types-of-classes-in-cpp/

Code Snippets: ChatGPT

