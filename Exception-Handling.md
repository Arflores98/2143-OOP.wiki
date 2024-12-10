# Exception Handling
A mechanism in programming that allows developers to manage runtime errors or exceptions in a controlled manner, ensuring the program can handle unexpected situations without crashing or producing incorrect results. It provides a way to transfer control from the point where an error occurs to a designated block of code that handles the error.

1.Exception:
* An event or condition that disrupts the normal flow of a program, such as division by zero, accessing invalid memory, or reading from a file that doesn't exist.

2.Try-Catch Blocks:
* `try`: A block of code where exceptions may occur
* `catch`: A block of code to handle specific exceptions

3.Throw:
* Used to explicitly signal an exception in the program

4.Termination vs. Resumption:
* **Termination:** The program stops executing the try block after an exception. (Most languages follow this model, e.g., C++, Python, Java.)
* **Resumption:** Control returns to the point of error after handling the exception. (Less common.)

### Example code:
```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        int num1 = 10, num2 = 0;

        if (num2 == 0) {
            throw runtime_error("Division by zero error");
        }

        cout << "Result: " << num1 / num2 << endl;
    }
    catch (const runtime_error& e) {
        cout << "Exception caught: " << e.what() << endl;
    }

    cout << "Program continues after exception handling." << endl;

    return 0;
}
```

### Key points of common errors handled by Exception handling:
* **Arithmetic Errors:** Division by zero, overflow, or underflow.
* **File I/O Errors:** File not found, permission denied.
* **Memory Errors:** Out-of-bounds access, null pointer dereferencing.
* **Logic Errors:** Invalid input, incorrect function calls.

### Key points of the advantages of Exception Handling:
* **Error Isolation:** Separates error-handling code from regular code, improving readability and maintainability.
* **Graceful Recovery:** Allows programs to recover from errors and continue execution instead of abruptly terminating.
* **Debugging:** Provides detailed error messages for easier identification and resolution of issues.
* **Prevention of Resource Leaks:** Ensures proper cleanup (e.g., closing files or releasing memory) even if an error occurs.

## End Note:
By using exception handling, programs can handle errors predictably and maintain robust behavior, even in the face of unforeseen issues.

Source : https://www.geeksforgeeks.org/exception-handling-c/?ref=gcse_outind

Code Snippets: ChatGPT

