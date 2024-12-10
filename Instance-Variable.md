# Instance Variable
An instance variable is a variable defined in a class that is associated with each instance (or object) of that class. It represents the **state or attributes** of the object and is unique to each object. Instance variables are created when an object is instantiated and destroyed when the object is destroyed.

1.Scope:
* Defined within a class but outside of any methods, constructors, or blocks.
* Accessible in all instance methods of the class.

2.Storage:
* Each object of the class has its own copy of the instance variables.
* Changes to an instance variable in one object do not affect other objects.

3.Initialization:
* By default, instance variables are initialized to default values (e.g., 0 for integers, null for object references in Java).
* They can be explicitly initialized through constructors or instance methods.

4.Access Modifiers:
* Can be controlled using `public`, `private`, or `protected` to restrict access.

![image](https://github.com/user-attachments/assets/79ba2e9a-3295-43b6-a26b-bf5d93ca1693)


### Example code:
```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string model;  // Instance variable
    int year;      // Instance variable

public:
    // Constructor to initialize instance variables
    Car(string m, int y) : model(m), year(y) {}

    void displayDetails() {
        cout << "Model: " << model << ", Year: " << year << endl;
    }
};

int main() {
    Car car1("Toyota", 2020);  // Object 1 with unique instance variables
    Car car2("Honda", 2021);   // Object 2 with unique instance variables

    car1.displayDetails();  // Displays car1's instance variables
    car2.displayDetails();  // Displays car2's instance variables

    return 0;
}
```

|Type|Scope|Storage|Access|
|:---:|----|----|----|
|Instance Variable|Belongs to an object|Each object has its own copy|Accessed using object reference|
|Class Variable|Belongs to the class|Shared among all objects|Accessed using class name|Accessed using class name|
|Local Variable|Defined in a method/block|Created and destroyed with method/block|No access outside the block|

### Advantages:
1.Object-Specific Data:
* They enable each object to maintain its own unique state.

2.Encapsulation:
* When combined with access modifiers and methods, they help protect and encapsulate the object's data.

3.Reusability:
* Instance variables, along with methods, make objects reusable and modular.

Source: https://www.geeksforgeeks.org/cpp-variables/?ref=gcse_outind

Code Snippets: ChatGPT

