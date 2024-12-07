# Testing in OOP (Unit Testing, Test-Driven Development)
It involves verifying that individual components (classes, methods, and objects) work as intended and that the system behaves correctly as a whole. It ensures the software's functionality, reliability, and performance.

## Types of Testing:
### 1. Unit Testing
* Definition: Unit testing is a testing approach where individual units of code, such as classes or methods, are tested in isolation to verify their correctness.
    - Focuses on small, manageable pieces of code (ex. methods or classes)
    - Detects bugs early in development, making them easier and cheaper to fix
    - Test cases are typically written using frameworks.

#### Example in C++ using Google test:
```cpp
#include <gtest/gtest.h>
#include <string>

class Calculator {
public:
    int add(int a, int b) {
        return a + b;
    }

    int subtract(int a, int b) {
        return a - b;
    }
};

// Unit test for the Calculator class
TEST(CalculatorTest, AddTest) {
    Calculator calc;
    EXPECT_EQ(calc.add(3, 4), 7);  // Check if 3 + 4 = 7
}

TEST(CalculatorTest, SubtractTest) {
    Calculator calc;
    EXPECT_EQ(calc.subtract(5, 3), 2);  // Check if 5 - 3 = 2
}

int main(int argc, char **argv) {
    ::testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
```
**Benefits:**
* Identifies bugs in specific parts of the code.
* Facilitates safe refactoring.
* Helps in documenting the expected behavior of the code.

### 2. Test-Driven Development (TDD)
* Definition:
Test-Driven Development is a software development approach in which tests are written before the actual code. The development cycle follows three steps:

    1. Write a Test: Define a test case for a desired functionality.
    2. Make the Test Fail: Run the test; it should fail because the functionality is not yet implemented.
    3. Write the Code: Implement the code to make the test pass.
    4. Refactor: Improve the code structure while ensuring the test still passes

#### Example of TDD Workflow in C++:
1. Write a test
```cpp
TEST(CalculatorTest, MultiplyTest) {
    Calculator calc;
    EXPECT_EQ(calc.multiply(2, 3), 6);  // Test for multiplication
}
```
2. Run the Test:
    * Test fails because the **multiply** method does not exist
3. Write the Code:
```cpp
class Calculator {
public:
    int multiply(int a, int b) {
        return a * b;
    }
};
```
4. Refactor: 

Benefits:
* Ensures that the code is always tested and functional.
* Reduces the likelihood of introducing bugs.
* Encourages better design by focusing on small, testable units.

#### Real-life examples:
* Unit Testing:
    - Testing the functionality of individual parts of a machine, like checking if a car engine starts properly.
* TDD:
    - Writing the specification for how the engine should start (test) before building the engine itself.

### Conclusion:
Testing in OOP ensures reliability and robustness, promoting sustainable and efficient software development practices.

Source: Code Snippets: ChatGPT