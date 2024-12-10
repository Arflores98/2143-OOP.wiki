# Operator Overloading
It allows you to define or modify the behavior of existing operators (such as `+`, `-`, `*`, `==`, etc.) for user-defined types (e.g., classes or structs). This feature enables you to use operators in a way that makes sense for your custom types, allowing them to behave similarly to built-in types.

## Key Points:
1. Custom Behavior for Operators:
    * You can redefine how an operator works for your class objects, such as adding two objects, comparing them, or manipulating them in a custom way.
2. Syntax:
    * Operator overloading is done by defining a function with the keyword operator followed by the operator symbol.
3. Member Function or Non-Member Function:
    * Operators can be overloaded either as member functions (if the left operand is an object of the class) or as non-member functions (if the operator involves operands from different classes).

### Example code:
```cpp
#include <iostream>
using namespace std;

class Complex {
private:
    int real;
    int imag;

public:
    Complex(int r, int i) : real(r), imag(i) {}

    // Overloading the '+' operator as a member function
    Complex operator+(const Complex& other) {
        return Complex(real + other.real, imag + other.imag);
    }

    // Display function
    void display() {
        cout << real << " + " << imag << "i" << endl;
    }
};

int main() {
    Complex c1(3, 4), c2(1, 2);
    Complex result = c1 + c2;  // Using overloaded '+' operator
    result.display();  // Output: 4 + 6i
    return 0;
}
```
* The `+` operator is overloaded in the Complex class to add the real and imaginary parts of two complex numbers.
* The operator is defined as a member function, meaning it operates on the left operand (`this`), which is the current object, and the right operand is passed as an argument.

***

## **Types of Operators That Can Be Overloaded**
You can overload many operators in C++, including:

* Arithmetic operators (`+`, `-`, `*`, `/`, etc.)
* Comparison operators (`==`, `!=`, `<`, `>`, etc.)
* Assignment operator (`=`)
* Subscript operator (`[]`)
* Increment and Decrement operators (`++`, `--`)
* Stream insertion and extraction (`<<`, `>>`)

### Important Rules:
1. Cannot Change Operator Arity:
You cannot change the number of operands an operator works with. For example, you cannot overload the `+` operator to work with three operands.

2. Cannot Overload Certain Operators:
Some operators cannot be overloaded, such as `::` (scope resolution), `.` (member selection), `.*` (pointer-to-member), and `sizeof`.

3. Must Preserve Operator Semantics:
The overloaded operator must retain the meaning and intent of the original operator, ensuring that it still behaves in a logical way.

### Example of Overloading Comparison Operators:
```cpp
#include <iostream>
using namespace std;

class Complex {
private:
    int real;
    int imag;

public:
    Complex(int r, int i) : real(r), imag(i) {}

    // Overloading the '==' operator as a member function
    bool operator==(const Complex& other) {
        return (real == other.real && imag == other.imag);
    }

    void display() {
        cout << real << " + " << imag << "i" << endl;
    }
};

int main() {
    Complex c1(3, 4), c2(3, 4), c3(1, 2);
    if (c1 == c2) {
        cout << "c1 and c2 are equal" << endl;  // Output: c1 and c2 are equal
    }
    if (c1 == c3) {
        cout << "c1 and c3 are equal";
    } else {
        cout << "c1 and c3 are not equal" << endl;  // Output: c1 and c3 are not equal
    }
    return 0;
}
```
Here's an example of overloading the equality operator (==) to compare two Complex numbers.

In summary, operator overloading enhances C++'s expressiveness by allowing the behavior of operators to be customized for user-defined types, improving the clarity and flexibility of the code.

Source: https://www.geeksforgeeks.org/operator-overloading-cpp/?ref=gcse_outind

Code Snippets: ChatGPT