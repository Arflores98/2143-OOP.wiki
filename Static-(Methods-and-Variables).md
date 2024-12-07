# Static (Methods and Variables)
Static methods and variables are special class members associated with the class itself rather than any specific instance of the class. They are shared among all instances of the class and can be accessed without creating an object of the class.

## **Static Variables**
Definition:
A static variable in a class is a class-level variable that is shared across all objects of the class.

* Only one copy of the static variable exists, no matter how many objects of the class are created.
* It is initialized only once, at program startup (or when first accessed).
* It can be accessed using the class name or through any object of the class.

### Example (Syntax):
```cpp
class ClassName {
public:
    static int staticVariable;
};
```
### Example code:
```cpp
#include <iostream>
using namespace std;

class Counter {
public:
    static int count;  // Declaration of static variable

    Counter() {
        count++;  // Increment count for each object created
    }
};

// Definition and initialization of static variable
int Counter::count = 0;

int main() {
    Counter obj1;
    Counter obj2;

    cout << "Number of objects created: " << Counter::count << endl;  // Access using class name
    return 0;
}
```

***

## **Static Methods**
Definition:
A static method in a class is a method that does not operate on an instance of the class.

* It can only access other static members (variables or methods) of the class.
* It is invoked using the class name, rather than an object of the class.
### Example (Syntax):
```cpp
class ClassName {
public:
    static void staticMethod();
};
```
### Example code:
```cpp
#include <iostream>
using namespace std;

class Utility {
public:
    static void displayMessage() {  // Static method
        cout << "This is a static method." << endl;
    }
};

int main() {
    Utility::displayMessage();  // Access using class name
    return 0;
}
```

***

#### Key points:
|Feature |Static Variables |Static Methods |
|:---:|----|----|
|Storage | Shared memory for all objects | Not tied to any instance; belongs to the class|
|Access | Accessible using class name or object |Invoked using class name only |
|Scope |Shared accross all instances of the class |Can access only static members of the class |
|Lifetime |Exists for the entire duration of the program |Exists independently of the instances |

### **Use Cases**:
1. **Static Variables**:
    - Keeping track of data that is shared across all instances of a class (e.g., counting objects).
    - Implementing constants for a class.
2. **Static Methods**:
    - Utility functions that do not depend on instance-specific data (e.g., mathematical operations, configuration settings).
    - Factory methods to create objects.

Sources: Code Snippets: ChatGPT