# Constructors and Destructors
## Constructors
A constructor is a special type of function in object-oriented programming that is automatically invoked when an object of a class is created. Its primary purpose is to initialize the object’s attributes or perform setup operations.

1. Same Name as the Class:
>* The name of the constructor function must match the class name.

2. No Return Type:
>* Constructors do not have a return type, not even `void`.

3. Automatic Invocation:
>* Called automatically when an object is instantiated.

4. Types of Constructors in C++:
>* Default Constructor: Takes no arguments.
>* Parameterized Constructor: Takes arguments to initialize attributes.
>* Copy Constructor: Initializes an object by copying data from another object.

### 
```cpp
Construction Example Code:
#include <iostream>
using namespace std;

class Car {
public:
    string brand;
    int speed;

    // Default constructor
    Car() {
        brand = "Unknown";
        speed = 0;
        cout << "Default constructor called!" << endl;
    }

    // Parameterized constructor
    Car(string b, int s) {
        brand = b;
        speed = s;
        cout << "Parameterized constructor called!" << endl;
    }

    void display() {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }
};

int main() {
    Car car1;  // Default constructor
    car1.display();

    Car car2("Toyota", 120);  // Parameterized constructor
    car2.display();

    return 0;
}
```
### Output:
```cpp
Default constructor called!
Brand: Unknown, Speed: 0 km/h
Parameterized constructor called!
Brand: Toyota, Speed: 120 km/h
```

## Destructors
A destructor is a special type of function in object-oriented programming that is automatically invoked when an object goes out of scope or is explicitly deleted. Its primary purpose is to release resources or perform cleanup operations (e.g., deallocate memory).

1. Same Name as the Class:
>* Prefixed with a tilde (`~`), e.g., `~ClassName()`.
2. No Return Type or Arguments:
>* Destructors cannot take parameters and do not return values.
3. Automatic Invocation:
>* Called automatically when the object is destroyed (e.g., when it goes out of scope or is deleted).
4. Single Destructor:
<* Each class can have only one destructor.

### Destructors Example code:
```cpp
#include <iostream>
using namespace std;

class Car {
public:
    Car() {
        cout << "Constructor called!" << endl;
    }

    ~Car() {
        cout << "Destructor called!" << endl;
    }
};

int main() {
    Car car1;  // Constructor is called here
    cout << "Inside main function." << endl;

    return 0;  // Destructor is called automatically here
}
```
### Output:
```cpp
Constructor called!
Inside main function.
Destructor called!
```

***

![image](https://github.com/user-attachments/assets/aa317279-065f-47da-9de9-5ca42fc01177)


Source: https://www.differencebetween.net/wp-content/uploads/2018/03/Constructor-VERSUS-Destructor.jpg

#### Conclusion:
* Constructors and destructors play essential roles in managing the lifecycle of objects in programming, ensuring proper initialization and cleanup.
* **Constructor:** A special member function executed when an object is created, used to initialize the object.
* **Destructor:** A special member function executed when an object is destroyed, used to clean up resources.

Source: https://www.geeksforgeeks.org/difference-between-constructor-and-destructor-in-c/?ref=gcse_outind

Code Snippets: ChatGPT

