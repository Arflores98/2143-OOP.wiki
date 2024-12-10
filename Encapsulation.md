# Encapsulation
The bundling of data (attributes) and methods (functions) that operate on the data, restricting access to some of the object's components.
It helps protect the internal state of an object and ensures that access and modifications are controlled through well-defined interfaces.

1. Data Hiding:
>* The internal state of the object is hidden from the outside world using access modifiers (`private`, `protected`, `public`).
>* External code can only interact with the object through its public methods.

2. Controlled Access:
>* The internal details of an object can only be accessed and modified through defined getters and setters.

3. Improved Maintainability:
>* By encapsulating implementation details, changes to the internal code do not affect the external code using the object.

4. Encapsulation in C++:
>* Attributes are usually declared `private` or `protected`.
>* Public methods act as an interface to access or modify these attributes.

### Example code:
```cpp
#include <iostream>
using namespace std;

class Person {
private:
    string name;   // Hidden data (private)
    int age;

public:
    // Setter methods to set values
    void setName(const string& newName) {
        name = newName;
    }

    void setAge(int newAge) {
        if (newAge > 0) {  // Add validation
            age = newAge;
        } else {
            cout << "Invalid age!" << endl;
        }
    }

    // Getter methods to access values
    string getName() const {
        return name;
    }

    int getAge() const {
        return age;
    }
};

int main() {
    Person person;

    // Setting values using setter methods
    person.setName("Alice");
    person.setAge(25);

    // Accessing values using getter methods
    cout << "Name: " << person.getName() << ", Age: " << person.getAge() << endl;

    return 0;
}
```

![image](https://github.com/user-attachments/assets/9d32c0e0-0302-4fef-b636-b11226a45462)

Source: https://www.tutorialandexample.com/cpp-encapsulation

![image](https://github.com/user-attachments/assets/ab794eff-43df-4ab9-b41b-962f89052cb8)

Source: https://www.geeksforgeeks.org/encapsulation-in-cpp/

#### Key points:
1. Data Protection
2. Improved Code Maintenance
3. Validation
4. Modualrity

### Conclusion:
Encapsulation ensures that complex systems are easy to use, secure, and maintain, making it a cornerstone of object-oriented programming.

Source: Code Snippets: ChatGPT