# Public / Private / Protected
Public, private, and protected are access specifiers that determine the visibility and accessibility of members (variables and methods) in a class. These specifiers define how the members of a class can be accessed in relation to other parts of the program, including derived classes.

# 1. Public
* Members declared as public are accessible from anywhere in the program.
* They can be accessed by:
>- Objects of the class.
>- Functions outside the class.
>- Derived classes.

### Example (Syntax):
```cpp
class ClassName {
public:
    // Public members
};
```
### Example code:
```cpp
#include <iostream>
using namespace std;

class Example {
public:
    int value;  // Public member

    void display() {
        cout << "Value: " << value << endl;
    }
};

int main() {
    Example obj;
    obj.value = 10;  // Direct access
    obj.display();   // Accessible
    return 0;
}
```
# 2. Private
* Members declared as private are accessible only within the class where they are declared.
* They cannot be accessed directly by objects of the class or by derived classes.
* Access to private members is usually provided through public methods (getter and setter functions).

### Example (Syntax):
```cpp
class ClassName {
private:
    // Private members
};
```
### Example code:
```cpp
#include <iostream>
using namespace std;

class Example {
private:
    int value;  // Private member

public:
    void setValue(int v) {  // Public method to set value
        value = v;
    }

    void display() {
        cout << "Value: " << value << endl;
    }
};

int main() {
    Example obj;
    // obj.value = 10;  // Error: Cannot access private member
    obj.setValue(10);   // Access through public method
    obj.display();
    return 0;
}
```
# 3. Protected
* Members declared as protected are accessible:
>* Within the class where they are declared.
>* In derived classes.
* They are not accessible outside the class or by objects of the class

### Example (Syntax):
```cpp
class ClassName {
protected:
    // Protected members
};
```
### Example code:
```cpp
#include <iostream>
using namespace std;

class Base {
protected:
    int value;  // Protected member

public:
    void setValue(int v) {
        value = v;
    }
};

class Derived : public Base {
public:
    void display() {
        cout << "Value: " << value << endl;  // Accessible in derived class
    }
};

int main() {
    Derived obj;
    obj.setValue(10);  // Access through public method of base class
    obj.display();
    return 0;
}
```
|Access Specifier|Access in Same Class|Access in Derived Classes|Access Outside the Class|
|:---:|----|----|----|
|Public | Yes | Yes | Yes|
|Protected | Yes | Yes | No |
|Private | Yes | No | No |

![image](https://github.com/user-attachments/assets/cb92d8bc-24b0-4546-983d-353232e1ecd4)

Source: https://www.programiz.com/cpp-programming/public-protected-private-inheritance

Code Snippets: ChatGPT