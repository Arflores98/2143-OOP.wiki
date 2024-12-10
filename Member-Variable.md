# Member Variable
A member variable is a variable that is declared within a class and is a part of its definition. It can hold data related to the objects of the class. Member variables define the state or attributes of the class and its objects.

## Types of Member variables:
Member variables can be categorized based on their association with instances or the class:

1. Instance Variables:
>* Associated with a specific object of the class.
>* Each object has its own copy of the instance variables.
>* Lifetime: Created when the object is created and destroyed when the object is destroyed.
2. Class Variables (also known as static variables):
>* Shared among all objects of the class.
>* Only one copy exists for the class, regardless of how many objects are created.
>* Lifetime: Exists as long as the program runs.

## Scope of Member Variables:
1. Private:
>* Accessible only within the class.
>* Used to implement encapsulation.
2. Protected:
>* Accessible within the class and its subclasses.
3. Public: 
>* Accessible from outside the class.

### Example code:
```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string model;       // Instance variable (member variable)
    int year;           // Instance variable (member variable)

public:
    static int count;   // Static member variable (class variable)

    // Constructor to initialize member variables
    Car(string m, int y) : model(m), year(y) {
        count++;
    }

    void displayDetails() {
        cout << "Model: " << model << ", Year: " << year << endl;
    }

    static void displayCount() {
        cout << "Total Cars: " << count << endl;
    }
};

// Initialize static member variable
int Car::count = 0;

int main() {
    Car car1("Toyota", 2020);
    Car car2("Honda", 2021);

    car1.displayDetails();  // Access instance variables
    car2.displayDetails();

    Car::displayCount();    // Access static member variable

    return 0;
}
```

|Aspect|Instance Variable|Class Variable (Static)|
|:---:|---|---|
|Scope|Specific to an object|Shared among all objects|
|Memory Allocation|Allocated per object|Allocated once for the entire class|
|Access|Accessed through object|Accessed through the class name|
|Lifetime|Exists as long as the object exists|Exists as long as the program runs|

## Advantages:
1. Encapsulation:
* Encapsulate data that defines the object's state.
2. Modularity:
* Member variables make it easier to manage and reuse code by associating data directly with a class.
3. Flexibility:
* Instance variables allow unique object states, while static variables allow shared states across objects.

![image](https://github.com/user-attachments/assets/1417ee86-dbfd-4ad7-857a-e485909d7556)


### Real-World Analogy
* Instance Variable: Like the personal data (name, age) unique to each student in a classroom.
* Class Variable: Like the school name, which is shared by all students in the class.

Sources: https://www.geeksforgeeks.org/cpp-variables/?ref=gcse_outind

Code Snippets: ChatGPT

