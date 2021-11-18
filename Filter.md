# Filter

## Aufgabe:

Gegeben ist ein Publisher, der eine Sequenz aus tausend Zahlen sendet:

```swift
(1...1000).publisher
```

Im Hintergrund soll eine Schleife nach tausend Durchläufen den Publisher dazu bringen, seine aktuelle Zahl auszugeben.

### Ausführung

```swift
var subscriptions = Set<AnyCancellable>()

let stop = PassthroughSubject<Void, Never>()

DispatchQueue.global().async {
    (1...1000).forEach { _ in }
    stop.send()
}

(1...1000).publisher
    .drop(untilOutputFrom: stop)
    .first()
    .sink { print("value:", $0) }
    .store(in: &subscriptions)
```

Beispielausgabe:

```
value: 748
```

### Anmerkungen

Weitere Filter:

```swift
.filter { $0.isMultiple(of: 2) }
.removeDuplicates()
.compactMap { Int($0) }
.first()
.first(where: { $0.isMultiple(of: 2) })
.last()
.last(where: { $0.isMultiple(of: 2) })
.dropFirst(3)
.drop(while: { $0.isMultiple(of: 2) }
.drop(untilOutputFrom: stop)
.prefix(3)
.prefix(while: { $0.isMultiple(of: 2) }
.prefix(untilOutputFrom: stop)
```