## Basic Use

Multiple `move` calls will sequence animations one after the other at the order the calls are made:

```swift
aView.move(to: ["x": 300], during: 1.0).easeInOut() // this will happen first
    .move(to: ["a": 0], during: 0.2).easeOut()    // and then this
```

The result of the code above will be a move to x=300 and then a quick fade out **after** the move was completed. When in need to combine the two so that they run in parallel we must use the `parallel` function:


```swift
aView.move(to: ["x": 300], during: 1.0).easeInOut()  
    .move(to: ["a": 0.5], during: 0.2).easeOut()   
    .parallel()
```

This will start the move as the view fades to half its opacity in the first few steps and then continue half faded until it reaches to x=300.

If we wanted to have the fade happen at the end we must use delay

```swift
aView.move(to: ["x": 300], during: 1.0).easeInOut()  
    .move(to: ["a": 0.5], during: 0.2).delay(for: 0.8).easeOut()   
    .parallel()
```

## Delay and Wait in Parallel Actions

While the two snippets below have equivalent results:

```swift
aView.move(to: ["x": 300], during: 1.0).delay(for: 0.5)
aView.wait(for: 0.5).move(to: ["x": 300], during: 1.0)
```

There is a subtle difference between `wait` and `delay` and that is that the first is considered a standalone action while the second will act on a move. This becomes apparent when parallelising 

```swift
aView.move(to: ["x": 300], during: 1.0).easeInOut()   // 1: move
    .wait(for: 0.8).move(to: ["a": 0.5], during: 0.2) // 2: wait, 3: move
    .parallel()                                       // parallelize => (1, 2, 3)

aView.move(to: ["x": 300], during: 1.0).easeInOut()    // 1: move
    .move(to: ["a": 0.5], during: 0.2).delay(for: 0.8) // 2: move with delay  
    .parallel()                                        // parallelize => (1, 2)
```
In the first case from the code above, we have 3 distinct moves that will run in parallel and the wait be ignored (although it will technically still be running). In the second example we have 2 moves, the second having a delay attached to it and it will still have effect.