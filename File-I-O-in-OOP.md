# File I/O in OOP
File I/O (Input/Output) in object-oriented programming (OOP) refers to the process of reading data from files (input) and writing data to files (output) using file handling mechanisms provided by the programming language. It allows programs to interact with external storage, enabling data persistence beyond the program's runtime.

In OOP, file I/O operations are often encapsulated within classes and methods to align with the principles of modularity, abstraction, and reusability.

1.Input:
* Reading data from a file into the program for processing.

2.Output:
* Writing data from the program to a file for storage or sharing.

3.File Streams:
* Objects representing connections to a file, used to facilitate file I/O operations.
* Common types in C++:
>* **ifstream** (input file stream): For reading files.
>* **ofstream** (output file stream): For writing to files.
>* **fstream** (file stream): For both reading and writing.

4.File Modes:
* Modes determine how a file is opened (e.g., read-only, write-only, append).
* Examples in C++:
>* **ios::in:** Open for input (reading).
>* **ios::out:** Open for output (writing).
>* **ios::app:** Open for appending to the end of the file.

5.Error Handling:
* Checking for errors like a missing file, permission issues, or unexpected data formats.

### Writing to a File Example code:
```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ofstream outFile("example.txt");  // Create and open a file for writing
    if (!outFile) {
        cerr << "Error opening file for writing!" << endl;
        return 1;
    }

    outFile << "Hello, File I/O in OOP!" << endl;  // Write data to the file
    outFile << "This is a sample text file." << endl;

    outFile.close();  // Close the file
    cout << "Data written to file successfully." << endl;

    return 0;
}
```
### Reading from a File Example code:
```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main() {
    ifstream inFile("example.txt");  // Open the file for reading
    if (!inFile) {
        cerr << "Error opening file for reading!" << endl;
        return 1;
    }

    string line;
    while (getline(inFile, line)) {  // Read file line by line
        cout << line << endl;
    }

    inFile.close();  // Close the file

    return 0;
}
```
## Advantages:
1. **Data Persistence:** Allows saving program data to external files for future use
2. **Encapsulation:** File handling logic can be encapsulated in classes for better modularity and reusability
3. **Automation:** Enables programs to automate reading/writing operations for large datasets
4. **Seamless Integration:** Makes it easier to interact with external systems or store logs, configurations, and results.

## File I/O Encapsulation in OOP:
Using classes, file operations can be abstracted to simplify interaction and promote code reuse. For example:
```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class FileHandler {
private:
    string fileName;

public:
    FileHandler(const string& name) : fileName(name) {}

    void writeToFile(const string& content) {
        ofstream outFile(fileName);
        if (!outFile) {
            cerr << "Error opening file for writing!" << endl;
            return;
        }
        outFile << content << endl;
        outFile.close();
    }
```

![image](https://github.com/user-attachments/assets/5ae0ba00-a21c-4d97-a6c5-7caae6bcfd11)

![image](https://github.com/user-attachments/assets/ac8b7a63-4a0e-47df-a938-b4d8ae9649ef)


Source: https://www.seas.upenn.edu/~cis1xx/resources/java/fileIO/introToFileIO.html