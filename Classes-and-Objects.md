# Classes and Objects
## Class
A class is a blueprint or template for creating objects. It defines the properties (attributes) and behaviors (methods) that the objects created from the class will have.

A class serves as a way to group related data and functions into a single unit.

![image](https://github.com/user-attachments/assets/3afa3b3b-56e7-4dd6-a8f0-0de56d69634b)


#### Key points:
1. **Encapsulation:** Bundles data (attributes) and methods (functions) together.
2. **Reusable:** A single class can be used to create multiple objects.
3. **Defines Structure:** Specifies the attributes and behaviors that its objects will have but doesn’t occupy memory until an object is created.

### Example code:
```cpp
#include <iostream>
using namespace std;

class Car {
public:
    string brand;   // Attribute
    int speed;      // Attribute

    void drive() {  // Method
        cout << "The " << brand << " is driving at " << speed << " km/h." << endl;
    }
};
```

## Object
An object is an instance of a class. It is a concrete entity created using a class, containing specific values for the attributes defined by the class.

Objects represent real-world entities and are used to perform actions defined by the methods of their class.

#### Key points:
1. **Instance of a Class:** Each object is created based on a class and holds its own state (data).
2. **Occupies Memory:** Unlike a class, an object is stored in memory when it is created.
3. **Interacts with Other Objects:** Objects communicate by calling each other’s methods.

Syntax:
```cpp
className ObjectName;
```
The data members and member functions of the class can be accessed using the dot(‘.’) operator with the object.

### 1st Example code:
```cpp
// C++ program to illustrate how create a simple class and
// object
#include <iostream>
#include <string>

using namespace std;

// Define a class named 'Person'
class Person {
public:
    // Data members
    string name;
    int age;

    // Member function to introduce the person
    void introduce()
    {
        cout << "Hi, my name is " << name << " and I am "
             << age << " years old." << endl;
    }
};

int main()
{
    // Create an object of the Person class
    Person person1;

    // accessing data members
    person1.name = "Alice";
    person1.age = 30;

    // Call the introduce member method
    person1.introduce();

    return 0;
}
```

### 2nd Example code: 
```cpp
int main() {
    Car car1;  // Creating an object of the Car class
    car1.brand = "Toyota";  // Setting attributes
    car1.speed = 120;
    car1.drive();  // Calling the method on the object

    Car car2;  // Another object
    car2.brand = "Ford";
    car2.speed = 150;
    car2.drive();  // Outputs: The Ford is driving at 150 km/h.

    return 0;
}
```
### Example output:
```txt
The Toyota is driving at 120 km/h.
The Ford is driving at 150 km/h.
```

|   Aspect   | Class            | Object                                       |
| :---: | --------------- | -------------------------------------------------- |
|   Definition   |Blueprint for creating objects| Main driver of my project that launches game and overall flow. |
|   Existence   |Logical entity (does not occupy memory by itself) | Physical entity (occupies memory when created) |
|   Purpose   |Defines attributes and methods for its objects.	|Uses attributes and methods defined in the class |
| Example |Car is a class | car1 and car2 are objects of the Car class. |

### Conclusion:
Classes and objects are fundamental to OOP, enabling modular, reusable, and intuitive program design.

Sources: https://www.geeksforgeeks.org/c-classes-and-objects/?ref=gcse_outind

Code Snippets: ChatGPT and geeksforgeeks.org

