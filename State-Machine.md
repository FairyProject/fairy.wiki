# State Machine

State machine is a State pattern built-in Fairy framework allows you to easily built things related to state easily.

State machine in Fairy requires 2 generics.

### 1. S = State

The type that identifies which state you are currently in, enum is recommended.

### 2. T = Trigger

The type that identifies trigger type.

## Starting

Starting up, you need a `StateMachine` instance. A state machine instance is the container that contains all the states.

```java
StateMachine<ExampleState, ExampleTrigger> stateMachine = StateMachine.create();
```

for the example, we will be having two dummy enums.

```java
private enum ExampleState {
    A, B, C
}

private enum ExampleTrigger {
    T1, T2, T3
}
```

After having state machine, we can start giving it some states by calling `stateMachine.state(S)`. 
And then you should start seeing a lot of methods you can use to add behaviours to the state. 
You can handle 3 of the life cycles in each states, which is start, tick, and stop.
You can also handle 3 of them using `StateHandler`, a StateHandler can either be implemented using custom class or using `StateHandler.builder()`.

```java
stateMachine.state(ExampleState.A)
            // Handle the start of the state A
            .handleStart(t -> System.out.println("A has started in handleStart()!"))
            // Handle the ticking
            .handleTick(() -> System.out.println("A is being ticked in handleTick()!"))
            // Handle the stop
            .handleStop(t -> System.out.println("A has stopped in handleStop()!"))
            // Or do 3 of them in StateHandler, you can also override StateHandler to implement it.
            .handler(StateHandler.<ExampleState, ExampleTrigger>builder()
                    .onStart(() -> System.out.println("We can also do all of them in StateHandler approach!"))
                    .build());
```

After having states, you can already start using it by calling `stateMachine.start(S, trigger)`, put the initial state at first parameter and a trigger (nullable) to start,
and `stateMachine.swap(S, trigger)` to swap current state to a specified state.
In side state machine, it will handle the transition and state life cycle for you. 