# Class Variable
A class variable is a variable that is shared among all instances of a class. It belongs to the class itself rather than any specific object (or instance) of the class. In C++, class variables are implemented as static member variables.

1. Shared across ALL instances:
    * All objects of the class share the same copy of the class variable. Changes made by one object are reflected across all objects.
2. Belongs to the class:
    * It is associated with the class itself, not with individual instances.
3. Memory allocation:
    * Memory for class variables is allocated only once, when the class is loaded or declared.
4. Declaration and definition:
    * Class variables are declared within the class using the `static` keyword.
    * They must be defined and initialized outside the class.
5. Access:
    * Can be accessed using either the class name (`ClassName::variable`) or an object of the class, though the former is preferred for clarity.

### Example Code:
```cpp
#include <iostream>
using namespace std;

class Counter {
public:
    static int count;  // Class variable (shared by all instances)

    Counter() {
        count++;  // Increment the class variable
    }

    static int getCount() {  // Static method to access class variable
        return count;
    }
};

// Definition and initialization of the class variable
int Counter::count = 0;
```

![image](https://github.com/user-attachments/assets/4ced3f7f-f135-4bf3-968a-e603d2a8785a)

Source: https://garycordero1690.medium.com/class-variables-vs-instance-variables-874b63e231a4

#### When to use:
* To track information relevant to the class as a whole (e.g., count of objects created).
* To store constants or configuration values shared by all instances.
* To provide shared resources among all objects of the class.

## Types of Variables:
* Local variables
* Instance variables
* Static variables

![image](https://github.com/user-attachments/assets/26a7e779-f70e-4a6f-b13b-972719f58127)


##### Side Note:
Class variables are a cornerstone for efficient memory usage and shared state management in C++.

Source: https://www.geeksforgeeks.org/cpp-variables/?ref=gcse_outind

Code Snippets: ChatGPT

