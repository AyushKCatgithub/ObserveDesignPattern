# Observe Design Pattern Implementation

A basic implementation of the **Observer Design Pattern** in C++.

## 💡 About the Observer Pattern

The Observer pattern is a behavioral design pattern that defines a one-to-many dependency between objects so that when one object changes state, all its dependents (observers) are notified and updated automatically.

* **Subject (Publisher):** The object that holds the state and notifies observers when its state changes.
* **Observer (Subscriber):** The objects that watch the subject and are updated when the state changes.

This repository demonstrates how to establish this relationship using C++ classes and interfaces.

## 🛠️ Project Structure

The entire implementation and demonstration are contained within a single source file.

└── main.cpp # Contains all class definitions and the usage demonstration.
## 🚀 How to Run

This project can be easily compiled and executed using a standard C++ compiler (like GCC or Clang).

### Prerequisites

You need a C++ compiler installed on your system (e.g., `g++`).

### Compilation and Execution

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/AyushKCatgithub/ObserveDesignPattern.git](https://github.com/AyushKCatgithub/ObserveDesignPattern.git)
    cd ObserveDesignPattern
    ```

2.  **Compile the code:**
    Use your compiler to compile the `main.cpp` file.
    ```bash
    g++ main.cpp -o observer_demo
    ```

3.  **Run the executable:**
    ```bash
    ./observer_demo
    ```

### Expected Output

The program's output will show the Subject's state changing and the Observer objects receiving notifications and updating their own state accordingly.

## 📁 Implementation Details

The C++ implementation typically involves:

1.  **`Subject` Interface/Class:** Defines methods to **attach** (`registerObserver`), **detach** (`unregisterObserver`), and **notify** (`notifyObservers`) observers.
2.  **`Observer` Interface/Class:** Defines the **update** method that is called by the Subject.
3.  **`ConcreteSubject` Class:** Implements the Subject interface, maintains the actual state, and keeps a list of Concrete Observers.
4.  **`ConcreteObserver` Class:** Implements the Observer interface, registers itself with the Subject, and performs an action when its `update` method is called.
