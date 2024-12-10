# Method Overloading
Defining multiple functions in the same class with the same name but with different parameter lists (type, number, or order of parameters). It allows a function to perform different tasks based on the arguments provided, enhancing code readability and reusability.

1.Function Name:
* The functions have the same name but differ in their parameter lists.

2.Parameter List:
* Overloaded methods must differ by:
>* The number of parameters.
>* The type of parameters.
>* The order of parameters.

3. Return Type:
* The return type of the functions can be the same or different, **but return type alone cannot distinguish overloaded methods.**

## Rules:
1. Overloaded functions must have different parameter lists.
2. They must be declared in the same scope.
3. Default arguments can be used, but they must not create ambiguity.

### Example code:
```cpp
#include <iostream>
using namespace std;

class Calculator {
public:
    // Method to add two integers
    int add(int a, int b) {
        return a + b;
    }

    // Method to add three integers
    int add(int a, int b, int c) {
        return a + b + c;
    }

    // Method to add two floating-point numbers
    double add(double a, double b) {
        return a + b;
    }
};

int main() {
    Calculator calc;

    // Calling different overloaded methods
    cout << "Sum of 10 and 20: " << calc.add(10, 20) << endl;
    cout << "Sum of 10, 20, and 30: " << calc.add(10, 20, 30) << endl;
    cout << "Sum of 5.5 and 4.5: " << calc.add(5.5, 4.5) << endl;

    return 0;
}
```

***

## Advantages:
* Code Readability:
>* Makes code easier to read and understand by using the same function name for related operations.
* Flexibility:
>* Allows functions to handle different types and numbers of arguments.
* Reusability:
>* Eliminates the need to create new function names for similar operations.

## Common mistakes:
1. Ambiguity:
>* Avoid using overloaded methods that can lead to ambiguity during compilation.
#### Example:
```cpp
void display(int a, double b);
void display(double a, int b); // Ambiguous when called with (int, int)
```
2. Relying on Return Type:
>* Return type alone cannot differentiate overloaded methods.
#### Incorrect:
```cpp
int calculate(int a);
double calculate(int a); // Compiler error
```
### Real-World Analogy
Method overloading is like using the same word with different meanings based on the context. For instance, the word "run" can mean:
* Running a race (context: physical activity).
* Running a program (context: computers).

#### Side Note:
Similarly, overloaded methods adapt to the context (parameter list) in which they are used. ***Function overloading is primarily based on the function name and the types or number of its parameters. The return type alone does not distinguish overloaded functions. Therefore, changing only the return type of a function without changing its parameters does not create an overload and may lead to a compilation error due to ambiguity.***

Source: https://www.geeksforgeeks.org/function-overloading-c/?ref=gcse_outind

Code snippets: ChatGPT
