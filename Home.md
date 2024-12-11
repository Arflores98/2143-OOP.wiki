Welcome to the 2143-OOP wiki!

[Abstract Classes and Interfaces](./Abstract-Classes-and-Interfaces)
> An abstract class is a cornerstone of polymorphism. It allows you to define a common interface for a group of related classes while leaving the implementation details to the derived classes.

[Abstraction](./Abstraction)
>Abstraction focuses on hiding the implementation details of a system and exposing only the relevant or essential features to the user. It allows developers to focus on what an object does rather than how it does it.

[Access Modifiers (Public, Private, Protected)](./Access-Modifiers-(Public,-Private,-Protected))
> Access modifiers control the visibility and accessibility of class members (variables and methods). They define how and where these members can be accessed. C++ provides three main access modifiers: public, private, and protected.

[Attributes / Properties](./Attributes---Properties)
> Attributes (also called properties) refer to the data members of a class. They represent the characteristics or state of an object and are usually implemented as variables inside the class. It allows the programmer to specify additional information to the compiler to enforce constraints(conditions), optimize certain pieces of code or do some specific code generation

[Class Variable](./Class-Variable)
> A class variable is a variable that is shared among all instances of a class. It belongs to the class itself rather than any specific object (or instance) of the class. In C++, class variables are implemented as static member variables.

[Classes and Objects](./Classes-and-Objects)
> A class is a blueprint or template for creating objects. It defines the properties (attributes) and behaviors (methods) that the objects created from the class will have.

[Collections and Iterators](./Collections-and-Iterators)
> In programming, a collection is a container or data structure used to store multiple elements, typically of the same type, in an organized way. Collections allow for efficient storage, retrieval, and manipulation of groups of objects or data elements.

> An iterator is an object that enables sequential access to elements in a collection without exposing the underlying structure of the collection. Iterators act as a pointer to elements in the container and provide a standardized way to traverse a collection.

[Composition](./Composition)
> Composition is a design principle where one class contains objects of another class as part of its attributes. It represents a "has-a" relationship, meaning that one class is made up of one or more instances of other classes.

[Concrete Class](./Concrete-Class)
> It's a class that can be instantiated (i.e., objects can be created from it). Unlike abstract classes, which cannot be instantiated directly, a concrete class provides complete implementations for all its methods, and all of its methods can be invoked on instances of the class.

[Constructors and Destructors](./Constructors-and-Destructors)
> A constructor is a special type of function in object-oriented programming that is automatically invoked when an object of a class is created. Its primary purpose is to initialize the object’s attributes or perform setup operations.

> A destructor is a special type of function in object-oriented programming that is automatically invoked when an object goes out of scope or is explicitly deleted. Its primary purpose is to release resources or perform cleanup operations (e.g., deallocate memory).

[Design Patterns (e.g., Singleton, Factory, Observer)](./Design-Patterns-(e.g.,-Singleton,-Factory,-Observer))
> Design patterns in software engineering are reusable solutions to common problems encountered in software design. They are not code but templates or guidelines that help developers design flexible, maintainable, and scalable systems.

[Diamond Problem](./Diamond-Problem)
> It occurs when a class inherits from two classes that both inherit from a common base class, leading to ambiguity and duplication in the inheritance hierarchy.

[Encapsulation](./Encapsulation)
> The bundling of data (attributes) and methods (functions) that operate on the data, restricting access to some of the object's components. It helps protect the internal state of an object and ensures that access and modifications are controlled through well-defined interfaces.

[Exception Handling](./Exception-Handling)
> A mechanism in programming that allows developers to manage runtime errors or exceptions in a controlled manner, ensuring the program can handle unexpected situations without crashing or producing incorrect results. It provides a way to transfer control from the point where an error occurs to a designated block of code that handles the error.

[File I/O in OOP](./File-I-O-in-OOP)
> File I/O (Input/Output) refers to the process of reading data from files (input) and writing data to files (output) using file handling mechanisms provided by the programming language. It allows programs to interact with external storage, enabling data persistence beyond the program's runtime.

[Friends](./Friends)
> In C++, it's a function or class that is granted special access to the private and protected members of another class. By default, private and protected members of a class cannot be accessed directly by non-member functions or other classes. However, by declaring a function or another class as a friend, the class gives explicit permission to access its private and protected members.

[Generics and Templates](./Generics-and-Templates)
> Generics and Templates, in C++, are programming constructs that enable code reusability and type safety by allowing developers to write generic, type-independent code that can operate on a variety of data types.

>In C++, templates are the mechanism used to create generic classes and functions.

[Inheritance](./Inheritance)
> Inheritance allows one class (the child class or subclass) to inherit the properties and behaviors of another class (the parent class or superclass). This enables reuse of existing code and facilitates the creation of hierarchical relationships between classes.

[Instance Variable](./Instance-Variable)
> An instance variable is a variable defined in a class that is associated with each instance (or object) of that class. It represents the state or attributes of the object and is unique to each object. Instance variables are created when an object is instantiated and destroyed when the object is destroyed.

[Instantiate](./Instantiate)
> To instantiate means to create an instance of a class, i.e., to create an actual object from a class blueprint. An instance is a specific occurrence of a class, where the class defines the properties and behaviors (methods), but the instance holds actual values for those properties and can execute the class's behaviors. In simpler terms, instantiating a class means creating an object that is based on that class definition.

[Member Variable](./Member-Variable)
> A member variable is a variable that is declared within a class and is a part of its definition. It can hold data related to the objects of the class. Member variables define the state or attributes of the class and its objects.

[Memory Management (Garbage Collection, Pointers)](./Memory-Management-(Garbage-Collection,-Pointers))
> Memory management refers to how memory is allocated, used, and deallocated during a program's execution. It includes both manual memory management (via pointers) and modern techniques like smart pointers introduced in C++11.

[Method](./Method)
> A method is a function that is defined within a class and is associated with an object. Methods describe the behavior or operations that an object of the class can perform.



[Method Overloading](./Method-Overloading)
> Defining multiple functions in the same class with the same name but with different parameter lists (type, number, or order of parameters). It allows a function to perform different tasks based on the arguments provided, enhancing code readability and reusability.

[Multiple Inheritance](./Multiple-Inheritance)
> It allows a class to inherit attributes and behaviors (methods) from more than one base class. This means the derived class can access and use properties and methods of all its parent classes.
In C++, multiple inheritance is supported, making it possible to create complex hierarchies by combining functionality from multiple classes.

[Multithreading in OOP (time permitting)](./Multithreading-in-OOP-(time-permitting))
> A program to execute multiple threads concurrently, where each thread represents a separate path of execution. It is commonly used to perform multiple tasks simultaneously, enhancing the performance and responsiveness of an application.

[Object Relationships (Association, Aggregation, Composition)](./Object-Relationships-(Association,-Aggregation,-Composition))
> Object relationships define how objects of different classes interact with each other. These relationships help in modeling real-world scenarios and structuring the system effectively. The key types of object relationships are association, aggregation, and composition.

[Object‐Oriented Design Principles](./Object‐Oriented-Design-Principles)
> Object-Oriented Design Principles are guidelines or best practices that help developers design software systems in a structured, reusable, and maintainable way using object-oriented programming (OOP). These principles aim to enhance code readability, minimize complexity, and promote extensibility and reusability of software components.

[Operator Overloading](./Operator-Overloading)
> It's a feature that allows developers to redefine the behavior of operators (like +, -, *, etc.) for user-defined types such as classes and structures. This makes it possible to perform operations on objects in an intuitive and natural way, similar to built-in types.

[Operator Overloading updated](./Operator-Overloading-updated)
> It allows you to define or modify the behavior of existing operators (such as +, -, *, ==, etc.) for user-defined types (e.g., classes or structs). This feature enables you to use operators in a way that makes sense for your custom types, allowing them to behave similarly to built-in types.

[Overloading](./Overloading)
> The ability to define multiple functions or operators with the same name but with different parameters or implementations. It allows programmers to use a single name to represent multiple functionalities, making code more intuitive and versatile.

[Overriding](./Overriding)
> It refers to the process where a subclass (derived class) provides a specific implementation of a method that is already defined in its superclass (base class). The overridden method in the derived class replaces the method in the base class for objects of the derived class, allowing for customized behavior. Overriding is a key concept in polymorphism, enabling derived classes to change or extend the behavior of base class methods.

[Polymorphism](./Polymorphism)
> It's the ability of a single interface, function, or operator to behave differently based on the context or the object it operates upon. It allows objects of different types to be treated as objects of a common base type, enabling flexibility and extensibility in code.

> Compile-Time Polymorphism (Static Binding/Early Binding):

>Runtime Polymorphism (Dynamic Binding/Late Binding):

[Public / Private / Protected](./Public---Private---Protected)
> Public, private, and protected are access specifiers that determine the visibility and accessibility of members (variables and methods) in a class. These specifiers define how the members of a class can be accessed in relation to other parts of the program, including derived classes.

[SFML Definition](./SFML-Definition)
> SFML (Simple and Fast Multimedia Library) is a cross-platform multimedia library designed to provide an easy and fast way to handle graphics, audio, input, and networking in C++ programs. It is often used for creating 2D games and multimedia applications.

[SOLID Principles](./SOLID-Principles)
> They are a set of design guidelines that promote maintainable, scalable, and robust software systems and they represent five core principles to guide developers in creating clean and efficient code.

[Static (Methods and Variables)](./Static-(Methods-and-Variables))
> Static methods and variables are special class members associated with the class itself rather than any specific instance of the class. They are shared among all instances of the class and can be accessed without creating an object of the class.

[Testing in OOP (Unit Testing, Test-Driven Development)](./Testing-in-OOP-(Unit-Testing,-Test‐Driven-Development))
> It involves verifying that individual components (classes, methods, and objects) work as intended and that the system behaves correctly as a whole. It ensures the software's functionality, reliability, and performance.

[UML Diagrams and Modeling](./UML-Diagrams-and-Modeling)
> 1. Visualize: Provides a graphical representation of system components and their relationships.
> 2. Document: Serves as a blueprint for implementation or as documentation for maintenance.
> 3. Design: Facilitates planning and design before implementation begins.
> 4. Communicate: Ensures all stakeholders have a shared understanding of the system.

[Virtual](./Virtual)
> It's used to enable runtime polymorphism, primarily in the context of inheritance and function overriding. It allows derived classes to override methods in the base class, ensuring the correct method is called for an object, regardless of the type of reference or pointer being used.