# Mehrere Publisher kombinieren

## Aufgabe 1: Werte oder Publisher hinzufügen

Ich habe zwei Publisher:

```swift
let publisher1 = (1...3).publisher
let publisher2 = (4...6).publisher
```

`publisher2` soll hinter `publisher1` angehängt werden. Anschließend hänge ich noch die Werte 1, 2 und 3 an.

### Ausführung

```swift
import Combine

var subscriptions = Set<AnyCancellable>()

let publisher1 = (1...3).publisher
let publisher2 = (4...6).publisher


publisher1
    .append(publisher2)
    .append(7, 8, 9)
    .sink {
        print($0)
    }
    .store(in: &subscriptions)

```

Ausgabe:

```
1
2
3
4
5
6
7
8
9
Program ended with exit code: 0
```

### Anmerkungen

* Mit `prepend` lassen sich Werte oder Publisher auch **vor** den Publisher einfügen.

## Aufgabe 2: Zwischen Publishern wechseln

Ich habe zwei Publisher in Form von `PassthroughSubjects`:

```swift
let publisher1 = PassthroughSubject<Int, Never>()
let publisher2 = PassthroughSubject<Int, Never>()
```

Der eine sendet immer negative Zahlen, der andere positive. Es sollen aber immer nur von einem der Publisher Werte empfangen werden.

### Ausführung

```swift
import Combine

var subscriptions = Set<AnyCancellable>()

let publisher1 = PassthroughSubject<Int, Never>()
let publisher2 = PassthroughSubject<Int, Never>()

let publisherContainer = PassthroughSubject<PassthroughSubject<Int, Never>, Never>()

publisherContainer
    .switchToLatest()
    .sink(receiveCompletion: { print("completion:", $0)},
          receiveValue: { print("value:", $0) })
    .store(in: &subscriptions)

publisher1.send(1)
publisher2.send(-1)
publisherContainer.send(publisher1)
publisher1.send(2)
publisher2.send(-2)
publisherContainer.send(publisher2)
publisher1.send(3)
publisher2.send(-3)
// #1:
publisher2.send(completion: .finished)
publisherContainer.send(completion: .finished)
```

Ausgabe:

```
value: 2
value: -3
completion: finished
Program ended with exit code: 0
```

### Anmerkungen

1. Nur wenn beide `completions` abgeschickt wurden, ist der `SwitchToLatest`-Publisher beendet und `receiveCompletion` wird aufgerufen.