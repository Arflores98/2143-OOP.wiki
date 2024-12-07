# Virtual
It's used to enable **runtime polymorphism**, primarily in the context of inheritance and function overriding. It allows derived classes to override methods in the base class, ensuring the correct method is called for an object, regardless of the type of reference or pointer being used.

### **Key Concepts of `virtual`**

1. **Virtual Functions**:  
   - A **virtual function** is a member function in a base class that you can override in a derived class.
   - It is declared using the `virtual` keyword in the base class.
   - When accessed through a base class pointer or reference, the function call resolves to the version of the function in the derived class, if overridden. This is called **dynamic dispatch**.

2. **Virtual Table (vtable)**:  
   - The mechanism behind virtual functions. Each class with virtual functions has a table of pointers (vtable) pointing to the function implementations. At runtime, the appropriate function is chosen based on the object's actual type.

### **Example of Virtual Function**
```cpp
#include <iostream>
using namespace std;

class Base {
public:
    virtual void display() {  // Virtual function
        cout << "Base class display" << endl;
    }
};

class Derived : public Base {
public:
    void display() override {  // Overriding the virtual function
        cout << "Derived class display" << endl;
    }
};

int main() {
    Base* basePtr;          // Base class pointer
    Derived derivedObj;     // Derived class object
    basePtr = &derivedObj;  // Pointer points to derived class object

    basePtr->display();     // Calls Derived's display() due to virtual
    return 0;
}
```

**Output**:
```
Derived class display
```

### **Key Characteristics of `virtual`**

1. **Polymorphism**:  
   - Allows behavior to depend on the actual object type, not the type of pointer or reference.

2. **Overriding Rules**:  
   - The `virtual` keyword needs to be in the base class for dynamic binding.
   - Derived class methods overriding the base class method should have the same signature.

3. **Performance Consideration**:  
   - Virtual functions incur a slight runtime overhead due to vtable lookups.

4. **Virtual Destructors**:  
   - A base class destructor should be declared as `virtual` if the class is intended to be inherited, ensuring proper cleanup of derived class resources.

### **Example of Virtual Destructor**
```cpp
#include <iostream>
using namespace std;

class Base {
public:
    virtual ~Base() {  // Virtual destructor
        cout << "Base destructor called" << endl;
    }
};

class Derived : public Base {
public:
    ~Derived() {
        cout << "Derived destructor called" << endl;
    }
};

int main() {
    Base* obj = new Derived();
    delete obj;  // Ensures both Base and Derived destructors are called
    return 0;
}
```
**Output**:
```
Derived destructor called
Base destructor called
```

### **Benefits of Virtual Functions**

1. **Runtime Polymorphism**:  
   - Allows for dynamic method resolution, enabling flexible and reusable code.

2. **Code Reusability**:  
   - Base class pointers or references can interact with objects of derived classes.

3. **Extensibility**:  
   - Enables extending the behavior of classes without modifying existing code.

### **Real-World Analogy**

### In summary: 
**`virtual`** in C++ is essential for achieving dynamic polymorphism, making it a cornerstone of object-oriented programming.