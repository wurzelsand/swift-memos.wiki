# Subjects

## Aufgabe

Erstelle ein `PassthroughSubject` und reagiere auf das Senden von Strings in einer *Subscription*. Verschicke die Strings "Hello" und "World" über das `PassthroughSubject` und beende die *Subscription* mit dem Senden eines Fehlers vom Typ `MyError`:

```swift
enum MyError: Error {
    case myFailure
}
```

## Ausführung

```swift
import Combine

enum MyError: Error {
    case myFailure
}

let subject = PassthroughSubject<String, MyError>()
let subscription = subject
    .sink(receiveCompletion: { print("Sink completion:", $0)},
          receiveValue: { print("Sink received:", $0)})

subject.send("Hello")
subject.send("World")
subject.send(completion: .failure(.myFailure))
```

Ausgabe:

```
Sink received: Hello
Sink received: World
Sink completion: failure(Combine_Terminal_Playing.MyError.myFailure)
Program ended with exit code: 0
```