# Friends in C++
In C++, it's a function or class that is granted special access to the private and protected members of another class. By default, private and protected members of a class cannot be accessed directly by non-member functions or other classes. However, by declaring a function or another class as a friend, the class gives explicit permission to access its private and protected members.

1. Friend Function:
    * A function declared as a friend within a class can access the class's private and protected members.
    * It is not a member of the class but has special privileges.

2. Friend Class:
    * A class declared as a friend of another class can access all private and protected members of that class.

3. Scope of Friendship:
    * Friendship is not reciprocal:
        * If class `A` is a friend of class `B`, `B` does not automatically become a friend of `A`.
    * Friendship is not inherited:
        * If class `A` is a friend of class `B`, subclasses of `A` are not automatically friends of `B`.

4. Encapsulation Implications:
    * While friendship allows breaking encapsulation for specific cases, it should be used sparingly to avoid violating object-oriented principles.

### Example code (Friend Function):
```cpp
#include <iostream>
using namespace std;

class Box {
private:
    double width;

public:
    Box(double w) : width(w) {}

    // Declare a friend function
    friend void displayWidth(const Box& b);
};

// Friend function definition
void displayWidth(const Box& b) {
    cout << "Width: " << b.width << endl;  // Accessing private member
}

int main() {
    Box box(10.5);
    displayWidth(box);  // Friend function has access to private member

    return 0;
}
```
### Output:
```cpp
Width: 10.5
```

***
### Example code (Friend Class):
```cpp
#include <iostream>
using namespace std;

class Engine {
private:
    int horsepower;

public:
    Engine(int hp) : horsepower(hp) {}

    // Declare a friend class
    friend class Car;
};

class Car {
public:
    void displayHorsepower(const Engine& engine) {
        cout << "Engine Horsepower: " << engine.horsepower << endl;  // Access private member
    }
};

int main() {
    Engine engine(250);
    Car car;
    car.displayHorsepower(engine);  // Friend class accessing private member

    return 0;
}
```

### Output:
```cpp
Engine Horsepower: 250
```

***

|Advantages|Disadvantages|
| :-------:|-------------|
|**Tight Coupling:** Useful when two classes or a class and a function need direct access to each other’s internal details.|**Encapsulation Violation:** Friendship breaks the encapsulation principle of OOP, as private members are exposed.|
|**Improved Functionality:** Facilitates operations requiring access to private members without making them public.|**Maintenance Challeges:** Overusing friends can make code harder to understand and maintain, as the boundaries between classes blur.|
|**Flexibility:** Allows external functions or classes to interact with a class's internal data in controlled scenarios.|

![image](https://github.com/user-attachments/assets/87f8f06c-079e-4756-88a7-af27bf8a978e)
![image](https://github.com/user-attachments/assets/ff067893-7885-4fbb-91d2-6d8aaf5768e0)
![image](https://github.com/user-attachments/assets/51f69334-30b0-452f-9f64-50c9087b6242)


### Key Points:
1. Use sparingly to maintain encapsulation
2. Prefer member functions or public accessors when possible
3. Use it for highly coupled classes or helper functions that need special access.

Sources: https://www.geeksforgeeks.org/friend-class-function-cpp/?ref=gcse_outind

Code Snippets: ChatGPT

