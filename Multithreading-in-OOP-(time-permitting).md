# Multithreading in OOP
A program to execute multiple threads concurrently, where each thread represents a separate path of execution. It is commonly used to perform multiple tasks simultaneously, enhancing the performance and responsiveness of an application.

1. Concurrency:
    * Allows multiple threads to run in parallel or concurrently.

2. Shared Resources:
    * Threads within a process share the same memory space, enabling resource sharing.

3. Independent Execution:
    * Each thread operates independently, allowing different tasks to run simultaneously.

4. Synchronization:
    * Mechanisms like mutexes, locks, and semaphores are used to manage access to shared resources and avoid race conditions.

### Example code (Basic Syntax of Threads):
```cpp
#include <iostream>
#include <thread>
using namespace std;

// Function to be executed by a thread
void printMessage(string message) {
    cout << message << endl;
}

int main() {
    // Creating a thread
    thread t1(printMessage, "Hello from thread 1!");

    // Main thread execution
    cout << "Hello from the main thread!" << endl;

    // Waiting for t1 to finish
    t1.join();

    return 0;
}
```
### Output (however, order may vary):
```cpp
Hello from the main thread!
Hello from thread 1!
```

***

| **Advantages** | **Challenges**|
|:--------------:|------------------|
|1. Improved Performance: Utilizes multiple CPU cores to execute tasks faster.| 1. Race Conditions: Occur when multiple threads access shared data simultaneously without proper synchronization.|
|2. Responsiveness: Keeps applications responsive by performing tasks like UI rendering and background computations simultaneously.| 2.Deadlocks: Occur when two or more threads are waiting for each other to release resources, leading to a standstill.|
|3. Resource Sharing: Threads within a process share resources like memory, improving communication and reducing overhead.| 3. Debugging Complexity: Multithreaded programs are harder to debug due to their non-deterministic nature.|
|4. Scalability: Facilitates better utilization of modern multi-core processors.| 4. Overhead: Managing threads adds overhead in terms of context switching and synchronization.|

## Thread Synchronization
Synchronization mechanisms ensure that multiple threads can safely access shared resources.

### Mutex (Mutual Exclusion)
A mutex ensures that only one thread can access a critical section at a time.

#### Example code:
```cpp
#include <iostream>
#include <thread>
#include <mutex>
using namespace std;

mutex mtx; // Mutex object

void printMessage(string message) {
    mtx.lock();
    cout << message << endl;
    mtx.unlock();
}

int main() {
    thread t1(printMessage, "Thread 1");
    thread t2(printMessage, "Thread 2");

    t1.join();
    t2.join();

    return 0;
}
```
### Key Points:
1. Minimize Shared Resources:
    * Reduce dependency on shared data to avoid synchronization overhead.

2. Use Synchronization Wisely:
    * Use mutexes, locks, or other mechanisms to manage access to shared resources effectively.

3. Avoid Deadlocks:
    * Design your program to avoid circular dependencies.

4. Use Thread Pools:
    * Instead of creating and destroying threads repeatedly, use thread pools to manage thread lifecycle efficiently.

#### Side Note:
C++ provides support for multithreading via the <thread> library (introduced in C++11). It allows the creation and management of threads.

### Conclusion:
Multithreading is a powerful tool in OOP, enabling efficient use of system resources and improving application performance. However, careful design and proper synchronization are essential to avoid pitfalls like race conditions and deadlocks.

Source: Code Snippets: ChatGPT