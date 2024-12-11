# SFML
SFML (Simple and Fast Multimedia Library) is a cross-platform multimedia library designed to provide an easy and fast way to handle graphics, audio, input, and networking in C++ programs. It is often used for creating 2D games and multimedia applications.

SFML is written in C++ and offers a simple interface for developers while providing powerful functionality under the hood. It also includes bindings for other programming languages, such as Python, C#, and Java.

## Features of SFML
1. Graphics:
    * Handles 2D rendering, including shapes, sprites, and textures.
    * Supports hardware-accelerated graphics via OpenGL.

2. Audio:
    * Plays sounds and music in various formats.
    * Provides real-time audio input/output capabilities.

3. Window:
    * Manages the creation and control of application windows.
    * Provides event handling for input (e.g., keyboard, mouse).

4. Networking:
    * Offers simple APIs for TCP and UDP communication.
    * Facilitates client-server application development.
5. Cross-Platform:
    * Compatible with Windows, macOS, Linux, and other platforms.

6. Ease of Use:
    * Designed with simplicity and developer productivity in mind.
    * Abstracts many low-level operations for ease of coding.

### Example of SFML in C++:
Here is a basic example that demonstrates how to create a window using SFML and draw a simple circle:
```cpp
#include <SFML/Graphics.hpp>

int main() {
    // Create a window with the title "SFML Window"
    sf::RenderWindow window(sf::VideoMode(800, 600), "SFML Window");

    // Create a circle shape with radius 50
    sf::CircleShape circle(50);
    circle.setFillColor(sf::Color::Green);
    circle.setPosition(375, 275); // Center the circle in the window

    // Main loop to keep the window open
    while (window.isOpen()) {
        sf::Event event;
        while (window.pollEvent(event)) {
            if (event.type == sf::Event::Closed) {
                window.close();
            }
        }

        // Clear the window
        window.clear();

        // Draw the circle
        window.draw(circle);

        // Display the content on the screen
        window.display();
    }

    return 0;
}
```
**Explanation:**

1. Window Creation:
    * The sf::RenderWindow object creates a window.
2. Shapes:
    * The sf::CircleShape is used to create a green circle.
3. Event Handling:
    * The loop processes events like window closing.
4. Rendering:
    * The draw() function draws the circle, and display() updates the window.

In summary, SFML is a versatile, beginner-friendly multimedia library for C++ that simplifies the development of 2D games and multimedia applications. Its features include support for graphics, audio, input, and networking, making it a popular choice among developers seeking a lightweight yet powerful toolset.


***

In SFML, Drawable and Transformable are two key base classes used for handling and rendering 2D graphical objects. These classes simplify the process of displaying and manipulating objects like shapes, sprites, and text on the screen.

## 1. **Drawable**
The `sf::Drawable` class is an abstract base class that defines how an object can be drawn on an SFML render target (e.g., a window or render texture). Any class derived from `sf::Drawable` must implement the `draw` functionality.

**Key Features:**
* Provides a unified way to draw objects on a render target using the `draw()` method.
* Ensures that all drawable objects can be used with `sf::RenderWindow::draw()`.
**Usage:**
To create a custom drawable object, inherit from `sf::Drawable` and override the `draw()` function.

#### Example code:
```cpp
#include <SFML/Graphics.hpp>
#include <iostream>

// Custom drawable class
class CustomShape : public sf::Drawable {
private:
    sf::CircleShape circle;

public:
    CustomShape(float radius) {
        circle.setRadius(radius);
        circle.setFillColor(sf::Color::Cyan);
        circle.setPosition(100, 100);
    }

protected:
    // Override the draw method
    void draw(sf::RenderTarget& target, sf::RenderStates states) const override {
        target.draw(circle, states);
    }
};

int main() {
    sf::RenderWindow window(sf::VideoMode(800, 600), "SFML Drawable Example");

    CustomShape shape(50); // Custom shape instance

    while (window.isOpen()) {
        sf::Event event;
        while (window.pollEvent(event)) {
            if (event.type == sf::Event::Closed)
                window.close();
        }

        window.clear();
        window.draw(shape); // Using draw() to render the shape
        window.display();
    }

    return 0;
}
```
* The `CustomShape` class inherits from `sf::Drawable`.
* The `draw()` function is overridden to define how the object is drawn on the render target.

## 2. **Transformable**
The `sf::Transformable` class is a base class that provides functionality for applying **transformations** to 2D objects, such as:

* Position
* Rotation
* Scale
* Origin

**Key Features:**
* Allows easy manipulation of an object's position, rotation, and scale.
* Stores transformation-related properties internally, avoiding the need to manage transformation matrices manually.

**Common Methods:**
* Position: `setPosition(float x, float y)` / `getPosition()`
* Rotation: `setRotation(float angle)` / `getRotation()`
* Scale: `setScale(float factorX, float factorY)` / `getScale()`
* Origin: `setOrigin(float x, float y)` / `getOrigin()`

**Usage:**
`sf::Transformable` is commonly used as a base class for drawable SFML objects like `sf::Sprite`, `sf::Text`, and `sf::Shape`.

### Example code:
```cpp
#include <SFML/Graphics.hpp>

int main() {
    sf::RenderWindow window(sf::VideoMode(800, 600), "SFML Transformable Example");

    // Create a rectangle shape
    sf::RectangleShape rectangle(sf::Vector2f(200, 100));
    rectangle.setFillColor(sf::Color::Blue);

    // Apply transformations
    rectangle.setPosition(300, 250);   // Move to position (300, 250)
    rectangle.setRotation(45);        // Rotate 45 degrees
    rectangle.setScale(1.5f, 1.5f);   // Scale 1.5x in both directions

    while (window.isOpen()) {
        sf::Event event;
        while (window.pollEvent(event)) {
            if (event.type == sf::Event::Closed)
                window.close();
        }

        window.clear();
        window.draw(rectangle); // Draw the transformed rectangle
        window.display();
    }

    return 0;
}
```
* The rectangle's position, rotation, and scale are modified using `sf::Transformable` methods.
* The transformations are applied automatically when the rectangle is drawn


***

**Combining Drawable and Transformable**
Many SFML objects (e.g., `sf::Sprite`, `sf::Text`, `sf::Shape`) inherit from both `sf::Drawable` and `sf::Transformable`, allowing them to be:

Easily drawn using `sf::RenderWindow::draw()`.
Transformed (moved, scaled, rotated) with `sf::Transformable` methods.

### Example code:
```cpp
#include <SFML/Graphics.hpp>

int main() {
    sf::RenderWindow window(sf::VideoMode(800, 600), "SFML Drawable + Transformable");

    // Create a circle shape
    sf::CircleShape circle(50);
    circle.setFillColor(sf::Color::Green);

    // Apply transformations
    circle.setPosition(300, 200); // Move the circle
    circle.setRotation(30);      // Rotate the circle

    while (window.isOpen()) {
        sf::Event event;
        while (window.pollEvent(event)) {
            if (event.type == sf::Event::Closed)
                window.close();
        }

        window.clear();
        window.draw(circle); // Draw the transformed and drawable object
        window.display();
    }

    return 0;
}
```

Source: Code snippet: ChatGPT
