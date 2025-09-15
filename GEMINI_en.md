# Project Overview

This project is a Java implementation of the State design pattern, exemplified through a simulation of a gumball machine. The machine transitions between different states (e.g., `NoQuarterState`, `HasQuarterState`, `SoldState`, `SoldOutState`) based on user actions like inserting a quarter or turning the crank.

## Key Components

*   **`GumballMachine.java`**: The main class that represents the gumball machine. It maintains the current state and the number of gumballs.
*   **`State.java`**: An interface defining the actions that can be performed on the gumball machine (e.g., `insertQuarter`, `ejectQuarter`, `turnCrank`, `dispense`).
*   **State Implementations**:
    *   `NoQuarterState.java`: The state when there is no quarter in the machine.
    *   `HasQuarterState.java`: The state when a quarter has been inserted.
    *   `SoldState.java`: The state when the crank has been turned and a gumball is being dispensed.
    *   `SoldOutState.java`: The state when the machine is out of gumballs.
*   **`GumballMachineTest.java`**: A simple class to test the gumball machine's functionality.

# Building and Running

This project appears to be a standard Java project. To build and run the project, you can use the following commands in your terminal:

```bash
# Compile the Java source files
javac src/*.java -d bin

# Run the test class
java -cp bin GumballMachineTest
```

**Note:** These are inferred commands based on the project structure. If you are using an IDE like Eclipse or IntelliJ IDEA, you can import the project and run the `GumballMachineTest` class directly.

# Development Conventions

The code follows standard Java conventions. The use of an interface for the `State` and separate classes for each state implementation is a clear application of the State design pattern. The code is well-structured and easy to understand.
