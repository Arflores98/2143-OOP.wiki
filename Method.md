# Method
A method is a function that is defined within a class and is associated with an object. Methods describe the behavior or operations that an object of the class can perform.

## Characteristics:
1.Belongs to a Class:
* A method is always defined as part of a class.

2.Operates on Data:
* A method can access and manipulate the data (attributes) of the class it belongs to.

3.Invocation:
* Methods are called using an object of the class or, in the case of static methods, using the class name.

4.Return Value:
* A method can return a value or be void if no value needs to be returned.

## Syntax of a Method:
```cpp
class ClassName {
public:
    // Method definition
    return_type method_name(parameters) {
        // Method body
    }
};
```
### Example code (Method):
```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string model;
    int year;

public:
    // Constructor
    Car(string m, int y) : model(m), year(y) {}

    // Method to display car details
    void displayDetails() {
        cout << "Model: " << model << ", Year: " << year << endl;
    }

    // Method to check if the car is a classic
    bool isClassic() {
        return year < 1990;
    }
};

int main() {
    Car car1("Toyota", 1985);
    Car car2("Honda", 2020);

    car1.displayDetails();
    car2.displayDetails();

    cout << "Is car1 a classic? " << (car1.isClassic() ? "Yes" : "No") << endl;
    cout << "Is car2 a classic? " << (car2.isClassic() ? "Yes" : "No") << endl;

    return 0;
}
```

### Types of Methods in C++
1.Instance Methods:
* Operate on instance variables of a class.
* Require an object to be called.
> Example: `displayDetails()` in the code above.

2.Static Methods:
* Belong to the class, not any specific object.
* Do not operate on instance variables unless explicitly passed.
#### Example:
```cpp
class Math {
public:
    static int add(int a, int b) {
        return a + b;
    }
};

int main() {
    cout << "Sum: " << Math::add(5, 10) << endl;
    return 0;
}
```

### Advantages:
1.Encapsulation:
* Methods encapsulate behavior within a class.

2.Code Reusability:
* Methods can be reused, reducing redundancy.

3.Modularity:
* Breaking down functionality into methods improves maintainability.

4.Abstraction:
* Methods hide implementation details and provide a clean interface to users.

Source:  https://www.geeksforgeeks.org/cpp-class-methods/?ref=gcse_outind

Code Snippets: ChatGPT

