# Instantiate
To instantiate means to **create an instance** of a class, i.e., to create an actual object from a class blueprint. An **instance** is a specific occurrence of a class, where the class defines the properties and behaviors (methods), but the instance holds actual values for those properties and can execute the class's behaviors.
In simpler terms, instantiating a class means creating an object that is based on that class definition.

There are three different ways of instantiating an object through constructors:
1. Through Default constructors.
2. Through Parameterized constructors.
3. Through Copy constructors.

### **Key Points of Instantiation**

1. **Class as a Blueprint**:  
   - A class acts as a blueprint for objects, defining attributes and methods. The class itself is not an object; it is a definition of how objects will behave.

2. **Object Creation**:  
   - Instantiating a class involves allocating memory and initializing the class's attributes (usually through a constructor).

3. **Constructor**:  
   - The process of instantiation typically involves calling the class's **constructor** method, which sets up the object's initial state.

---

### **Example code:**
```cpp
#include <iostream>
using namespace std;

class Car {
public:
    // Attributes
    string brand;
    int year;

    // Constructor
    Car(string b, int y) : brand(b), year(y) {}

    // Method
    void display() {
        cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};

int main() {
    // Instantiating the class 'Car' by creating an object 'myCar'
    Car myCar("Toyota", 2022);  // Instantiation

    // Calling method on the object
    myCar.display();  // Output: Brand: Toyota, Year: 2022

    return 0;
}
```
- In this example, `Car` is a class with two attributes (`brand` and `year`) and a constructor to initialize these attributes.
- The statement `Car myCar("Toyota", 2022);` **instantiates** the class `Car` by creating an object named `myCar`.
- The object `myCar` now holds specific values for `brand` and `year`, and we can call its methods.

---

### Why is it important?

1. Object Creation:  
   - Without instantiation, a class is just a template, and no actual objects can be created to use the class's methods and attributes.

2. Memory Allocation:  
   - Instantiating a class allocates memory for the new object, allowing it to store data and interact with other objects.

3. Encapsulation:  
   - When a class is instantiated, the data and methods are bundled together as a single entity (object), which supports encapsulation in OOP.


In summary, it refers to the process of creating an **object** from a **class**, giving that object specific attributes and behaviors defined by the class, and making it usable within a program.

Sources: https://www.geeksforgeeks.org/different-ways-to-instantiate-an-object-in-c-with-examples/?ref=gcse_outind

Code Snippets: ChatGPT

