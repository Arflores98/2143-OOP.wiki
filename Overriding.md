# Overriding
It refers to the process where a subclass (derived class) provides a specific implementation of a method that is already defined in its superclass (base class). The overridden method in the derived class replaces the method in the base class for objects of the derived class, allowing for customized behavior.
Overriding is a key concept in polymorphism, enabling derived classes to change or extend the behavior of base class methods.

### **Key Characteristics of Overriding**

1. **Same Method Signature**:  
   - The method in the derived class must have the **same name**, **return type**, and **parameters** as the method in the base class that it overrides.

2. **Method Resolution**:  
   - The decision of which method to call (base class or derived class version) is made at **runtime** when the object is accessed through a pointer or reference to the base class. This is known as **runtime polymorphism**.

3. **Virtual Keyword**:  
   - For overriding to occur, the method in the base class must be marked as **`virtual`**. This enables dynamic dispatch, where the appropriate method is selected based on the actual object type, not the pointer/reference type.


### **Example code**
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    // Virtual function to allow overriding
    virtual void speak() {
        cout << "Animal makes a sound" << endl;
    }
};

class Dog : public Animal {
public:
    // Overriding the 'speak' method in the derived class
    void speak() override {
        cout << "Dog barks" << endl;
    }
};

class Cat : public Animal {
public:
    // Overriding the 'speak' method in the derived class
    void speak() override {
        cout << "Cat meows" << endl;
    }
};

int main() {
    Animal* animalPtr;

    Dog dog;
    Cat cat;

    // Using base class pointer to call overridden methods
    animalPtr = &dog;
    animalPtr->speak();  // Output: Dog barks

    animalPtr = &cat;
    animalPtr->speak();  // Output: Cat meows

    return 0;
}
```

**Explanation**:
- The method `speak()` is declared as `virtual` in the `Animal` class, allowing derived classes (`Dog` and `Cat`) to override it.
- When accessed through the base class pointer `animalPtr`, the appropriate method (`Dog::speak` or `Cat::speak`) is called, depending on the object type (`dog` or `cat`), demonstrating **runtime polymorphism**.

---

### **Important Rules for Overriding**

1. **Same Signature**:  
   - The overriding method must have the same method signature (name, parameters, return type) as the method in the base class.

2. **Access Modifiers**:  
   - The access level (public, private, protected) of the overriding method cannot be more restrictive than the base class method. For example, you cannot override a public method in the base class with a private method in the derived class.

3. **Virtual Keyword**:  
   - In order for a method to be overridden, it must be declared as `virtual` in the base class. This enables the mechanism of dynamic dispatch.

4. **`override` Keyword**:  
   - In C++, the `override` keyword (optional but recommended) is used to indicate that a method is intentionally overriding a base class method. This provides a compile-time check to ensure that the method is correctly overriding a base class method.

### **Benefits of Overriding**

1. **Polymorphism**:  
   - Overriding allows for **runtime polymorphism**, where the correct method is chosen based on the actual object type, not the reference or pointer type.

2. **Customization**:  
   - It provides flexibility, allowing subclasses to define their own behavior while retaining the method signature from the base class.

3. **Code Reusability**:  
   - The base class can define general behavior, and subclasses can refine or extend this behavior as needed.

![image](https://github.com/user-attachments/assets/fc6b34f2-a6d3-449c-a917-e902883c0650)


---

**More Examples**
Imagine a **vehicle** class that defines a general method `startEngine()`. You could have subclasses like `Car`, `Motorcycle`, or `Truck`, where each subclass overrides `startEngine()` to implement specific behaviors (e.g., a car starts with a key, a motorcycle starts with a kickstart). This way, the method `startEngine()` can be called on any vehicle object, but the specific implementation depends on the type of vehicle.

In summary, **overriding** allows a derived class to **provide a specific implementation** of a method that is already defined in its base class, enabling **runtime polymorphism** and **customized behavior** for objects of the derived class.

Sources: https://www.geeksforgeeks.org/function-overriding-in-cpp/?ref=gcse_outind

Code Snippets: ChatGPT