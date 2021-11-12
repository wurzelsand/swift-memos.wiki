# Subjects

## Aufgabe 1: `PassthroughSubject`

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

## Aufgabe 2: `CurrentValueSubject`

Ändere das `PassthroughSubject` in ein `CurrentValueSubject`. Prüfe den letzten Wert des *Subjects* bevor du ihn mit dem Fehler beendest.

## Ausführung

```swift
import Combine

enum MyError: Error {
    case myFailure
}

var subscriptions = Set<AnyCancellable>()
let subject = CurrentValueSubject<String, MyError>("")
subject
    .sink(receiveCompletion: { print("Sink completion:", $0)},
          receiveValue: { print("Sink received:", $0)})
    .store(in: &subscriptions)

subject.send("Hello")
subject.send("World")
print(subject.value)
subject.send(completion: .failure(.myFailure))
```

Ausgabe:

```
Sink received: 
Sink received: Hello
Sink received: World
World
Sink completion: failure(Combine_Terminal_Playing.MyError.myFailure)
Program ended with exit code: 0
```

## Anmerkungen

* Anstatt einen Wert zu senden, kann man den Wert des *Subjects* direkt ändern: `subject.value = "Hello"`.