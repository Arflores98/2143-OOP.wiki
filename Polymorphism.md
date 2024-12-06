# Polymorphism
It's the ability of a single interface, function, or operator to behave differently based on the context or the object it operates upon. It allows objects of different types to be treated as objects of a common base type, enabling flexibility and extensibility in code.

### **Types of Polymorphism in C++**

1. **Compile-Time Polymorphism** (Static Binding/Early Binding):
   - Achieved through function overloading and operator overloading.
   - The decision about which function or operator to invoke is made during compile time.

### Examples code:
   - **Function Overloading**:
     ```cpp
     #include <iostream>
     using namespace std;

     class Calculator {
     public:
         int add(int a, int b) {
             return a + b;
         }

         double add(double a, double b) {
             return a + b;
         }
     };

     int main() {
         Calculator calc;
         cout << calc.add(5, 3) << endl;        // Calls add(int, int)
         cout << calc.add(2.5, 3.7) << endl;    // Calls add(double, double)
         return 0;
     }
     ```

### - Example code **(Operator Overloading)**:
     ```cpp
     class Complex {
     public:
         double real, imag;
         Complex(double r, double i) : real(r), imag(i) {}

         Complex operator+(const Complex& other) {
             return Complex(real + other.real, imag + other.imag);
         }
     };
     ```

2. **Runtime Polymorphism** (Dynamic Binding/Late Binding):
   - Achieved through inheritance and virtual functions.
   - The decision about which function to invoke is made at runtime based on the object type.

### Example code:
   ```cpp
   #include <iostream>
   using namespace std;

   class Shape {
   public:
       virtual void draw() {  // Virtual function
           cout << "Drawing a shape." << endl;
       }
   };

   class Circle : public Shape {
   public:
       void draw() override {
           cout << "Drawing a circle." << endl;
       }
   };

   class Rectangle : public Shape {
   public:
       void draw() override {
           cout << "Drawing a rectangle." << endl;
       }
   };

   int main() {
       Shape* shape1 = new Circle();
       Shape* shape2 = new Rectangle();

       shape1->draw();  // Calls Circle's draw
       shape2->draw();  // Calls Rectangle's draw

       delete shape1;
       delete shape2;
       return 0;
   }
   ```

### Output:
   ```
   Drawing a circle.
   Drawing a rectangle.
   ```

---

### Benefits of Polymorphism

1. **Code Reusability**: A single interface can work with different data types or objects, reducing code duplication.

2. **Extensibility**: New classes can be introduced without modifying existing code.

3. **Flexibility**: Enables dynamic behavior by selecting the appropriate method or operation at runtime.

4. **Improved Maintainability**: Simplifies code management by abstracting complex behaviors.

### Key points:
1. **Inheritance**: Required for runtime polymorphism as base and derived classes must have a relationship.

2. **Virtual Functions**: Essential for enabling late binding in C++.

3. **Function Overriding**: Allows derived classes to provide specific implementations of base class methods.

---

### **Real-World Analogy**

- **Compile-Time Polymorphism**:
  - A Swiss Army knife has different tools (e.g., knife, scissors, bottle opener), but you decide which one to use based on your need.

- **Runtime Polymorphism**:
  - Consider a universal remote that can operate TVs of different brands. The behavior (e.g., volume control) changes dynamically based on the TV it is paired with.

## Conclusion:
Polymorphism is a cornerstone of OOP, enabling the design of flexible and modular systems that can grow and adapt over time.