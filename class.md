# Class Diagram (Mermaid)

```mermaid
classDiagram
    class State {
        <<interface>>
        +insertQuarter()
        +ejectQuarter()
        +turnCrank()
        +dispense()
    }

    class NoQuarterState {
        -gumballMachine: GumballMachine
        +insertQuarter()
        +ejectQuarter()
        +turnCrank()
        +dispense()
    }

    class HasQuarterState {
        -gumballMachine: GumballMachine
        +insertQuarter()
        +ejectQuarter()
        +turnCrank()
        +dispense()
    }

    class SoldState {
        -gumballMachine: GumballMachine
        +insertQuarter()
        +ejectQuarter()
        +turnCrank()
        +dispense()
    }

    class SoldOutState {
        -gumballMachine: GumballMachine
        +insertQuarter()
        +ejectQuarter()
        +turnCrank()
        +dispense()
    }

    class GumballMachine {
        -soldOutState: State
        -noQuarterState: State
        -hasQuarterState: State
        -soldState: State
        -state: State
        -count: int
        +insertQuarter()
        +ejectQuarter()
        +turnCrank()
        +setState(State)
        +releaseBall()
    }

    State <|.. NoQuarterState
    State <|.. HasQuarterState
    State <|.. SoldState
    State <|.. SoldOutState

    GumballMachine o-- State : "current state"
    NoQuarterState "1" -- "1" GumballMachine
    HasQuarterState "1" -- "1" GumballMachine
    SoldState "1" -- "1" GumballMachine
    SoldOutState "1" -- "1" GumballMachine

```
