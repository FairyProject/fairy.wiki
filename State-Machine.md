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

This is basically all you need for a simple state machine, but to make it more easier, we provided another system called **Trigger**.

## Triggers

Triggers are the system allows you to fire and listen to different events easiler inside of a state.
A trigger can be fired from anywhere, but it will only be listened by the current state. 

Triggering something will be covered by the class `Trigger`. A `Trigger` instance may NOT contain a T instance, it could also be other thing.

To have a `Trigger` instance, there are two ways.

1. `Trigger.of(T)` which creates a trigger that contains a T instance.

2. `Trigger.keyed("KEY")` which creates a trigger that has a key in it but may not have a T instance.

To fire a trigger, you simply call `stateMachine.fire(T)` or `stateMachine.fire(Trigger)`.

And to listen a trigger, you can do it while in the state machine building codes.

```java
stateMachine.state(ExampleState.A)
        .handleStart(t -> System.out.println("A has started in handleStart()!"))
        .handleTick(() -> System.out.println("A is being ticked in handleTick()!"))
        .handleStop(t -> System.out.println("A has stopped in handleStop()!"))
        .handler(StateHandler.<ExampleState, ExampleTrigger>builder()
                .onStart(() -> System.out.println("We can also do all of them in StateHandler approach!"))
                .build())
        // When a trigger fired, do something!
        .when(ExampleTrigger.T1, t -> t.run(() -> System.out.println("T1 has been fired!")));
```

You also can do multiple tasks which in a trigger event.

```java
state.when(ExampleTrigger.T1, t -> t
            .run(() -> System.out.println("T1 has been fired!"))
            // transits to another state using .to(S) 
            .to(ExampleState.B));
```

Finally, you can also handle uncatched triggers using `state.unhandled(trigger -> )`

```java
state.unhandled(trigger -> System.out.println("Unhandled trigger: " + trigger));
```

## Example

```java
        StateMachine<ExampleState, ExampleTrigger> stateMachine = StateMachine.create();

        stateMachine.state(ExampleState.A)
                .handleStart(t -> System.out.println("A has started in handleStart()!"))
                .handleTick(() -> System.out.println("A is being ticked in handleTick()!"))
                .handleStop(t -> System.out.println("A has stopped in handleStop()!"))
                .handler(StateHandler.<ExampleState, ExampleTrigger>builder()
                        .onStart(() -> System.out.println("We can also do all of them in StateHandler approach!"))
                        .build())
                .when(ExampleTrigger.T1, t -> t
                        .run(() -> System.out.println("T1 has been fired!"))
                        .to(ExampleState.B))
                .unhandled(trigger -> System.out.println("Unhandled trigger: " + trigger));
        stateMachine.state(ExampleState.B)
                .handleStart(t -> System.out.println("B"))
                .when(ExampleTrigger.T2, trigger -> trigger.to(ExampleState.C));
        stateMachine.state(ExampleState.C)
                .handleStart(t -> System.out.println("C"))
                .when(ExampleTrigger.T3, TriggerTask::end);

        // Start at A, current state should be A
        stateMachine.start(ExampleState.A, null);

        Assertions.assertEquals(ExampleState.A, stateMachine.current());

        // Fire T1, current state should be B
        stateMachine.fire(ExampleTrigger.T1);

        Assertions.assertEquals(ExampleState.B, stateMachine.current());

        // Fire T2, current state should be C
        stateMachine.fire(ExampleTrigger.T2);
```