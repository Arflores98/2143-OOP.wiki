# Operator Overloading
It's a feature that allows developers to redefine the behavior of operators (like `+`, `-`, `*`, etc.) for user-defined types such as classes and structures. This makes it possible to perform operations on objects in an intuitive and natural way, similar to built-in types.

1. Custom Behavior:
    * Operators can be redefined to work with objects of user-defined types.

2. Syntax:
    * Uses the keyword `operator` followed by the symbol of the operator.

3. Cannot Overload Certain Operators:
* The following operators cannot be overloaded:
    * `.` (member access)
    * `.*` (member pointer access)
    * `::` (scope resolution)
    * `sizeof` (size operator)
    * `typeid` (runtime type information)

4. Preserves Original Precedence and Associativity:
    * The precedence and associativity of operators cannot be changed during overloading.

## Syntax for Operator Overloading
### Example code:
```cpp
return_type operator symbol (parameters) {
    // Custom behavior
}
```
* `return_type`: The type of value the operator returns.
* `operator`: The keyword used for overloading.
* `symbol`: The operator being overloaded.
* `parameters`: Input parameters, often involving the object(s) for the operation.

## Example of Operator Overloading
Overloading the `+` Operator for a `Complex` Class
### Example code:
```cpp
#include <iostream>
using namespace std;

class Complex {
private:
    double real;
    double imag;

public:
    // Constructor
    Complex(double r = 0, double i = 0) : real(r), imag(i) {}

    // Overload + operator
    Complex operator+(const Complex& other) {
        return Complex(real + other.real, imag + other.imag);
    }

    // Display function
    void display() {
        cout << real << " + " << imag << "i" << endl;
    }
};

int main() {
    Complex c1(3.0, 4.0);
    Complex c2(1.0, 2.0);
    Complex c3 = c1 + c2; // Using overloaded + operator

    cout << "c1: ";
    c1.display();
    cout << "c2: ";
    c2.display();
    cout << "c1 + c2 = ";
    c3.display();

    return 0;
}
```
## Overloading Comparison Operators
Overloading the `==` Operator
### Example code:
```cpp
#include <iostream>
using namespace std;

class Point {
private:
    int x, y;

public:
    Point(int x = 0, int y = 0) : x(x), y(y) {}

    // Overload == operator
    bool operator==(const Point& other) {
        return (x == other.x && y == other.y);
    }
};

int main() {
    Point p1(1, 2), p2(1, 2), p3(3, 4);

    if (p1 == p2)
        cout << "p1 and p2 are equal." << endl;
    else
        cout << "p1 and p2 are not equal." << endl;

    if (p1 == p3)
        cout << "p1 and p3 are equal." << endl;
    else
        cout << "p1 and p3 are not equal." << endl;

    return 0;
}
```

## Types of Operator Overloading
1. Unary Operators: Operators that operate on a single operand (e.g., `-`, `++`, `--`).
* Example: Overloading `-` for negating a value.
```cpp
Complex operator-() {
    return Complex(-real, -imag);
}
```
2. Binary Operators: Operators that operate on two operands (e.g., `+`, `-`, `*`, `/`).
* Example: Overloading `+` for adding two objects (shown above).

3. Relational Operators: Operators used for comparison (e.g., `==`, `<`, `>`).

4. Input/Output Operators: Overloading `<<` and `>>` for formatted input and output.
* Example:
```cpp
friend ostream& operator<<(ostream& out, const Complex& c) {
    out << c.real << " + " << c.imag << "i";
    return out;
}
```
![image](https://github.com/user-attachments/assets/429c92eb-eca6-40d4-b69a-b621aa46c4ae)


Source: https://inprogrammer.com/operator-overloading-in-cpp/

Code Snippets: ChatGPT

