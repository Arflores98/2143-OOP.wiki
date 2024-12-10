## Attributes / Properties
Attributes (also called properties) refer to the data members of a class. They represent the characteristics or state of an object and are usually implemented as variables inside the class. It allows the programmer to specify additional information to the compiler to enforce constraints(conditions), optimize certain pieces of code or do some specific code generation

1. Encapsulation:
    * Attributes are typically encapsulated within a class using access modifiers (private, protected, or public) to control how they are accessed and modified.

2. Association with Objects:
    * Each object of a class has its own set of attributes that store its specific data.

3. Access Control:
    * Access to attributes is often managed using getter (accessor) and setter (mutator) methods.

4. Types of Attributes:
    * Instance Attributes: Belong to an individual object.
    * Static Attributes: Shared among all objects of the class.

### Attributes Example code 
#### Without Encapsulation (Direct Access):
```cpp
#include <iostream>
using namespace std;

class Person {
public:
    string name;  // Attribute
    int age;      // Attribute
};

int main() {
    Person person;
    person.name = "Alice";  // Accessing attributes directly
    person.age = 25;

    cout << "Name: " << person.name << ", Age: " << person.age << endl;
    return 0;
}
```
#### With Encapsulation (Using Getter and Setter Methods):
```cpp
#include <iostream>
using namespace std;

class Person {
private:
    string name;  // Attribute
    int age;      // Attribute

public:
    // Setter for name
    void setName(string n) { name = n; }

    // Getter for name
    string getName() const { return name; }

    // Setter for age
    void setAge(int a) { age = a; }

    // Getter for age
    int getAge() const { return age; }
};

int main() {
    Person person;
    person.setName("Alice");  // Setting attributes via setters
    person.setAge(25);

    cout << "Name: " << person.getName() << ", Age: " << person.getAge() << endl;
    return 0;
}
```

## Static Attributes:
Static attributes belong to the class rather than any specific instance. All objects of the class share the same static attribute.
### Example code:
```cpp
#include <iostream>
using namespace std;

class Counter {
public:
    static int count;  // Static attribute

    Counter() {
        count++;  // Increment static attribute
    }
};

int Counter::count = 0;  // Initialize static attribute

int main() {
    Counter c1, c2, c3;
    cout << "Total objects created: " << Counter::count << endl; // Access static attribute
    return 0;
}
```
#### Output:
```cpp
Total objects created: 3
```
## Attributes vs. Properties:
In some languages like Python or C#, properties provide a higher-level mechanism for managing attributes using built-in getter and setter functionality. In C++, attributes and properties are conceptually the same but often require explicit methods for encapsulation.

### Conclusion:
Attributes (or properties) define the state of an object and represent the data it holds. Proper management of attributes through encapsulation ensures the integrity and security of an object's data, promoting better design and maintainability in OOP.

Source: https://www.geeksforgeeks.org/attributes-in-c/?ref=gcse_outind

Code Snippets: ChatGPT

