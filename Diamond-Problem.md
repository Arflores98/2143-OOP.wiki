# Diamond Problem
It occurs when a class inherits from two classes that both inherit from a common base class, leading to ambiguity and duplication in the inheritance hierarchy.


![image](https://github.com/user-attachments/assets/4c7d8afe-8141-40c5-b35a-c7ae082c600f)

### Example code:
```cpp
#include <iostream>
using namespace std;

class A {
public:
    void display() {
        cout << "Class A display" << endl;
    }
};

class B : public A {
public:
    void display() {
        cout << "Class B display" << endl;
    }
};

class C : public A {
public:
    void display() {
        cout << "Class C display" << endl;
    }
};

class D : public B, public C {
public:
    // No display method, ambiguous inheritance
};

int main() {
    D obj;
    obj.display();  // Error: which 'display' to call? Class B or C?
    return 0;
}
```
In this case:
* Class `B` and `C` both inherit from class `A` and override the `display()` method.
* Class `D` inherits from both `B` and `C`, so it has two copies of the `display()` method: one from `B` and one from `C`.
When `obj.display()` is called in `D`, the compiler is unable to determine whether to call `display()` from `B` or from `C`, leading to ambiguity. This is the essence of the diamond problem.


***

## **Key Issues in the Diamond Problem**
1. Ambiguity:
    * The derived class (`D`) inherits multiple versions of the same base class (`A`), leading to ambiguity when calling members or methods.
2. Redundancy:
    * The common base class (`A`) is inherited more than once in the inheritance hierarchy, which can result in duplicate data or methods being inherited.


***

Solution to the Diamond Problem in C++
C++ addresses the diamond problem through **virtual inheritance**. Virtual inheritance ensures that a class (such as `D`) only has one instance of the common base class (`A`), even if it is inherited multiple times.

### Example code:
```cpp
#include <iostream>
using namespace std;

class A {
public:
    void display() {
        cout << "Class A display" << endl;
    }
};

class B : virtual public A {  // Virtual inheritance
public:
    void display() {
        cout << "Class B display" << endl;
    }
};

class C : virtual public A {  // Virtual inheritance
public:
    void display() {
        cout << "Class C display" << endl;
    }
};

class D : public B, public C {
public:
    // Resolves ambiguity by calling the appropriate display method
    void display() {
        cout << "Class D display" << endl;
    }
};

int main() {
    D obj;
    obj.display();  // Output: Class D display
    return 0;
}
```
Explanation:
* Virtual inheritance ensures that only one instance of A is inherited by D, even though it is inherited through both B and C.
* This resolves the ambiguity, and the program can now correctly call the display() method.

### Key points:
* The diamond problem creates ambiguity when a class inherits from multiple classes that have a common ancestor, resulting in multiple instances of the same base class.
* The solution to this problem in C++ is virtual inheritance, which ensures that only one instance of the common base class is inherited, resolving the ambiguity.
* While virtual inheritance solves the diamond problem, it introduces complexity and can impact performance. It’s important to consider whether multiple inheritance is truly needed or if design alternatives (like interfaces or composition) might be better.

Sources: https://www.geeksforgeeks.org/diamond-problem-in-cpp/?ref=gcse_outind

Code Snippets: ChatGPT

