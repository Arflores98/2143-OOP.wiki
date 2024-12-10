# Generics and Templates
## Generics
Generics and Templates, in C++, are programming constructs that enable code reusability and type safety by allowing developers to write generic, type-independent code that can operate on a variety of data types.

1.Type Independence:
* Allow the creation of classes, functions, or methods that can work with any data type without duplicating code.

2.Type Safety:
* Ensure that type mismatches are caught at compile time, reducing runtime errors.

3.Reusability:
* Enable the design of algorithms or data structures that can handle multiple data types while using a single implementation.

4.Instantiation:
* At compile time, the generic/template code is instantiated for the specific data type being used.

### Templates in C++
In C++, templates are the mechanism used to create generic classes and functions.

#### Function Templates
A function template allows the creation of functions that can work with any data type.

##### Example code:
```cpp
#include <iostream>
using namespace std;

// Function template
template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << "Integer addition: " << add(10, 20) << endl;
    cout << "Double addition: " << add(3.5, 2.5) << endl;

    return 0;
}
```
#### Class Templates
A class template allows creating type-safe, reusable data structures.

##### Example code:
```cpp
#include <iostream>
using namespace std;

// Class template
template <typename T>
class Box {
private:
    T value;

public:
    Box(T val) : value(val) {}
    void display() {
        cout << "Value: " << value << endl;
    }
};

int main() {
    Box<int> intBox(100);
    intBox.display();

    Box<string> strBox("Hello, Templates!");
    strBox.display();

    return 0;
}
```

### Generics (Java):
#### Example code:
```java
public class GenericMethod {
    public static <T> void display(T value) {
        System.out.println("Value: " + value);
    }

    public static void main(String[] args) {
        display(10);                // Integer
        display(3.14);              // Double
        display("Generics in Java"); // String
    }
}
```


### Advantages:
1. Code Reusability
2. Type Safety
3. Flexibility
4. Cleaner Code

## Conclusion:
Generics and templates are powerful tools for writing efficient, reusable, and type-safe programs, making them essential in object-oriented programming.

Source: Code Snippets: ChatGPT
