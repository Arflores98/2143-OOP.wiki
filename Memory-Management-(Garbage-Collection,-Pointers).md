# Memory Management (Garbage Collection, Pointers)
Memory management in C++ refers to how memory is allocated, used, and deallocated during a program's execution. It includes both manual memory management (via pointers) and modern techniques like smart pointers introduced in C++11.

1. Static Memory Allocation
* Memory is allocated at compile time.
* Variables are allocated on the stack or in global/static memory.
* Automatically deallocated when they go out of scope.

### Example code:
```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 10;  // Allocated on the stack
    cout << "Value of x: " << x << endl;
    return 0; // Automatically deallocated
}
```
2. Dynamic Memory Allocation
* Memory is allocated at runtime using the new keyword and deallocated using delete.
* Allocated memory resides on the heap, which is manually managed by the programmer.

### Example code:
```cpp
#include <iostream>
using namespace std;

int main() {
    int* ptr = new int(10);  // Dynamically allocate memory for an integer
    cout << "Value: " << *ptr << endl;

    delete ptr;  // Free the allocated memory
    ptr = nullptr;  // Avoid dangling pointers
    return 0;
}
```

#### Common Issues:
* Memory Leaks: Forgetting to free memory with delete.
* Dangling Pointers: Using a pointer after memory is freed.

## Garbage Collection in C++
C++ does not have a built-in garbage collector like Java or Python. Memory management is manual or aided by RAII (Resource Acquisition Is Initialization) principles and smart pointers.

## Comparison: Manual vs. Smart Pointers

|Aspect|Manual Pointers|Smart Pointers|
|:-----:|-----|-----|
|Memory Management|Programmer must explicitly allocate and deallocate memory using **new** and **delete**.|Automatically manages memory.|
|Ease of Use|Error-prone, leading to issues like memory leaks.|Simplifies memory management.|
|Overhead|Minimal rumtime overhead|Slightly higher runtime overhead.|
|Use Cases|Low-level programming, performance-critical code.|High-level programming, safety-critical code.|

### Best Practices in C++ Memory Management:
1. Prefer Smart Pointers:
* Use std::unique_ptr and std::shared_ptr to avoid manual memory management pitfalls.

2. Always Deallocate Dynamically Allocated Memory:
* Use delete for every new to avoid memory leaks.
* Set pointers to nullptr after deallocation.

3. Avoid Raw Pointers Where Possible:
* Use references or smart pointers instead.

## Conclusion:
Proper memory management in C++ is crucial for writing efficient, robust, and maintainable programs. Smart pointers have significantly simplified memory handling in modern C++.