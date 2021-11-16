# Publisher umwandeln mit Operatoren

## Aufgabe 1: Collect

Schicke aus einer Schleife die Zahlen von 0 bis 9 über ein `PassthroughSubject` an ein *Sink* und gebe sie als Array aus.

## Ausführung

```swift
import Combine

var subscriptions = Set<AnyCancellable>()

let subject = PassthroughSubject<Int, Never>()

subject
    .collect()
    .sink(receiveCompletion: { print("completion:", $0)}, receiveValue: { print("value:", $0)})
    .store(in: &subscriptions)

for i in 0..<10 {
    subject.send(i)
}
subject.send(completion: .finished)
```

Ausgabe:

```
value: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
completion: finished
Program ended with exit code: 0
```

## Anmerkungen

* Mit `collect(3)` würden immer nur maximal 3 Werte zwischengespeichert und dementsprechend mehrere Arrays aus maximal 3 Werten verschickt.