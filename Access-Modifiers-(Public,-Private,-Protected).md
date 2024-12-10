# Access Modifiers
Access modifiers control the visibility and accessibility of class members (variables and methods). They define how and where these members can be accessed. C++ provides three main access modifiers: public, private, and protected.

## 1. **Public:**
 >* Members declared as public are accessible from anywhere in the program.
 >* This includes access from outside the class or by objects of the class.
### Example code:
```cpp
#include <iostream>
using namespace std;

class PublicExample {
public:
    int x;  // Public member
    void show() { cout << "x = " << x << endl; } // Public method
};

int main() {
    PublicExample obj;
    obj.x = 10;      // Accessible directly
    obj.show();      // Accessible directly
    return 0;
}
```
## 2. **Private:**
 >* Members declared as private are accessible only within the class in which they are defined.
 >* They cannot be accessed directly by objects of the class or from outside the class.
### Example code:
```cpp
#include <iostream>
using namespace std;

class PrivateExample {
private:
    int x;  // Private member

public:
    void setX(int val) { x = val; }  // Public method to access private member
    void show() { cout << "x = " << x << endl; }
};

int main() {
    PrivateExample obj;
    // obj.x = 10; // Error: 'x' is private
    obj.setX(10);  // Accessed through a public method
    obj.show();
    return 0;
}

```
## 3. **Protected:**
>* Members declared as protected are accessible:
>* * Within the class in which they are defined.
>* * In derived classes (subclasses).
>* However, they cannot be accessed directly from outside the class or by objects of the class.
### Example code:
```cpp
#include <iostream>
using namespace std;

class Base {
protected:
    int x;  // Protected member
};

class Derived : public Base {
public:
    void setX(int val) { x = val; }  // Accessible in derived class
    void show() { cout << "x = " << x << endl; }
};

int main() {
    Derived obj;
    // obj.x = 10; // Error: 'x' is protected
    obj.setX(10);  // Accessed through a public method in derived class
    obj.show();
    return 0;
}
```

![image](https://github.com/user-attachments/assets/f6a3a9c8-aaea-4bc9-8ffd-2507d0abf5bd)

Source: https://www.educba.com/access-modifiers-in-c-plus-plus/

## When to use each:
1. Public: Use for members that should be accessible from anywhere (e.g., APIs, interfaces).
2. Private: Use for members that should not be exposed and must be encapsulated within the class.
3. Protected: Use for members that should be accessible in derived classes but not from outside.

Source: https://www.geeksforgeeks.org/access-modifiers-in-c/?ref=gcse_outind

Code Snippets: ChatGPT

