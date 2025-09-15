# Gumball Machine - State Pattern Example

This project is a simple Java implementation of the **State Design Pattern**. It simulates the behavior of a gumball machine to demonstrate how an object can alter its behavior when its internal state changes.

## About the State Pattern

The State pattern is a behavioral design pattern that allows an object to change its behavior when its internal state changes. The object appears to change its class. This pattern is used to encapsulate the state-specific behavior in separate classes and delegate the responsibility of changing the state to the context object.

## Class Diagram

```mermaid
classDiagram
    class GumballMachine {
        -soldOutState: State
        -noQuarterState: State
        -hasQuarterState: State
        -soldState: State
        -state: State
        -count: int
        +GumballMachine(int numberGumballs)
        +insertQuarter(): void
        +ejectQuarter(): void
        +turnCrank(): void
        +setState(State state): void
        +releaseBall(): void
        +getHasQuarterState(): State
        +getNoQuarterState(): State
        +getSoldOutState(): State
        +getSoldState(): State
        +getCount(): int
    }

    class State {
        <<interface>>
        +insertQuarter(): void
        +ejectQuarter(): void
        +turnCrank(): void
        +dispense(): void
    }

    class NoQuarterState {
        -gumballMachine: GumballMachine
        +NoQuarterState(GumballMachine gumballMachine)
        +insertQuarter(): void
        +ejectQuarter(): void
        +turnCrank(): void
        +dispense(): void
    }

    class HasQuarterState {
        -gumballMachine: GumballMachine
        +HasQuarterState(GumballMachine gumballMachine)
        +insertQuarter(): void
        +ejectQuarter(): void
        +turnCrank(): void
        +dispense(): void
    }

    class SoldState {
        -gumballMachine: GumballMachine
        +SoldState(GumballMachine gumballMachine)
        +insertQuarter(): void
        +ejectQuarter(): void
        +turnCrank(): void
        +dispense(): void
    }

    class SoldOutState {
        -gumballMachine: GumballMachine
        +SoldOutState(GumballMachine gumballMachine)
        +insertQuarter(): void
        +ejectQuarter(): void
        +turnCrank(): void
        +dispense(): void
    }

    GumballMachine "1" *-- "4" State : creates and owns
    State <|.. NoQuarterState
    State <|.. HasQuarterState
    State <|.. SoldState
    State <|.. SoldOutState

    NoQuarterState ..> GumballMachine : uses
    HasQuarterState ..> GumballMachine : uses
    SoldState ..> GumballMachine : uses
    SoldOutState ..> GumballMachine : uses

```

## Project Components

Here is a detailed breakdown of each class in the project:

*   ### `GumballMachine.java`
    This is the **context** class. It holds a reference to the current state object and delegates requests to it. It also manages the number of gumballs available. The `GumballMachine` class has methods like `insertQuarter()`, `ejectQuarter()`, and `turnCrank()` that are called by the client.

*   ### `State.java`
    This is an **interface** that defines a common set of methods for all concrete state classes. These methods (`insertQuarter`, `ejectQuarter`, `turnCrank`, `dispense`) represent the possible actions that can be performed on the gumball machine.

*   ### `NoQuarterState.java`
    A concrete implementation of the `State` interface. This is the default state when the machine has gumballs but no quarter has been inserted. In this state, it only accepts a quarter. Trying to turn the crank or eject a quarter will result in an appropriate message.

*   ### `HasQuarterState.java`
    A concrete implementation of the `State` interface. This state is active when a user has inserted a quarter. From here, the user can either turn the crank to get a gumball or eject the quarter.

*   ### `SoldState.java`
    A concrete implementation of the `State` interface. This state is entered after the user turns the crank. Its primary job is to dispense a gumball and then transition the machine to the `NoQuarterState` or `SoldOutState` depending on the remaining gumball count.

*   ### `SoldOutState.java`
    A concrete implementation of the `State` interface. This state is active when the machine is out of gumballs. It rejects any attempts to insert a quarter or turn the crank.

*   ### `GumballMachineTest.java`
    This is a simple client or driver class with a `main` method used to simulate interactions with the `GumballMachine` and observe its behavior as it transitions through different states.

## How to Run

You can compile and run this project from the command line.

1.  **Compile the source files:**
    Open a terminal in the project's root directory and run the following command to compile the Java files into the `bin` directory.

    ```sh
    javac -d bin src/*.java
    ```

2.  **Run the test application:**
    Use the following command to run the simulation.

    ```sh
    java -cp bin GumballMachineTest
    ```