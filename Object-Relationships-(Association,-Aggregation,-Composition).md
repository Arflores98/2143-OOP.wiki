# Object Relationships
object relationships define how objects of different classes interact with each other. These relationships help in modeling real-world scenarios and structuring the system effectively.
The key types of object relationships are association, aggregation, and composition.

## 1. Association
Association is a general relationship between two or more classes that shows how objects of one class are related to objects of another class. 
#### Key Points:
* Indicates a "uses-a" or "works-with" relationship.
* Both objects can exist independently of each other.
* It is typically implemented using references or pointers.
>* Example: A **Teacher** teaches a **Student**. The teacher and student can exist independently.

### Example code:
```cpp
#include <iostream>
#include <string>
using namespace std;

class Student {
public:
    string name;
    Student(string n) : name(n) {}
};

class Teacher {
public:
    string name;
    Teacher(string n) : name(n) {}
    void teach(Student& student) {
        cout << name << " teaches " << student.name << endl;
    }
};

int main() {
    Student s("Alice");
    Teacher t("Mr. Smith");
    t.teach(s);
    return 0;
}
```
### Output:
```cpp
Mr. Smith teaches Alice
```

***

## Aggregation
Aggregation is a specialized form of association where one object (the "whole") contains other objects (the "parts"), but the "parts" can exist independently of the "whole."

#### Key points:
* Represents a "has-a" relationship.
* The lifetime of the "part" objects is not tied to the lifetime of the "whole."
* Implemented by including pointers or references to the part objects.
>* Example: A **Library** has multiple **Books**, but a **Book** can exist outside the **Library**.

### Example code:
```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

class Book {
public:
    string title;
    Book(string t) : title(t) {}
};

class Library {
public:
    vector<Book*> books;
    void addBook(Book* book) {
        books.push_back(book);
    }
    void showBooks() {
        for (Book* book : books) {
            cout << book->title << endl;
        }
    }
};

int main() {
    Book b1("1984");
    Book b2("To Kill a Mockingbird");

    Library lib;
    lib.addBook(&b1);
    lib.addBook(&b2);

    cout << "Library books:" << endl;
    lib.showBooks();

    return 0;
}
```
### Output:
```cpp
Library books:
1984
To Kill a Mockingbird
```

***
## Composition
Composition is a stronger form of aggregation where the "whole" owns the "parts," and the "parts" cannot exist independently of the "whole."

#### Key points:
* Represents a "part-of" relationship.
* The lifetime of the "part" objects is tied to the lifetime of the "whole."
* When the "whole" is destroyed, the "parts" are also destroyed.
>* Example: A **Car** has an **Engine**, and the **Engine** cannot exist without the **Car**.

### Example code:
```cpp
#include <iostream>
#include <string>
using namespace std;

class Engine {
public:
    string type;
    Engine(string t) : type(t) {}
    void start() {
        cout << "Engine of type " << type << " started!" << endl;
    }
};

class Car {
private:
    Engine engine; // Engine is part of the Car
public:
    Car(string engineType) : engine(engineType) {}
    void startCar() {
        engine.start();
        cout << "Car started!" << endl;
    }
};

int main() {
    Car car("V8");
    car.startCar();
    return 0;
}
```
### Output:
```cpp
Engine of type V8 started!
Car started!
```
### Summary:
|Relationship |Description |Lifetime Dependency |Example|
|:---:|-----|-----|-----|
|Association |"Uses-a" or "works-with" |Independent |Teacher -> Student|
|Aggregation |"Has-a" |Independent |Library -> Books |
|Composition |"Part-of" |Dependent |Car -> Engine |

![image](https://github.com/user-attachments/assets/e4976d3f-11f4-4a5e-b286-0fc7d9b680a8)


Source: https://www.geeksforgeeks.org/association-composition-aggregation-java/

Code Snippets: ChatGPT