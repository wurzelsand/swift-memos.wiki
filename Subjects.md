# Subjects

## Aufgabe

Erstelle ein `PassthroughSubject`, verschicke darüber die Strings "Hello" und "World" und fange sie über eine *Subscription* auf. Beende die *Subscription* mit dem Senden eines Fehlers vom Typ `MyError`:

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

var subscriptions = Set<AnyCancellable>()
let subject = PassthroughSubject<String, MyError>()
subject
    .sink(receiveCompletion: { print("Sink completion:", $0)},
          receiveValue: { print("Sink received:", $0)})
    .store(in: &subscriptions)

subject.send("Hello")
subject.send("World")
subject.send(completion: .failure(.myFailure))
```

Ausgabe:

```
Sink received: Hello
Sink received: World
Sink completion: failure(Xxxxx.MyError.myFailure)
Program ended with exit code: 0
```