# Publisher mit Timer

## Aufgabe 1: delay

Gegeben ist ein Publisher, der alle 2 Sekunden die aktuelle Zeit publiziert:

```swift
Timer.publish(every: 2, on: .main, in: .common)
```

Ein `PassthroughSubject` soll sich bei diesem Publisher so einschreiben, dass alle zwei Sekunden von 1 weiter aufwärts gezählt wird. Ein zweiter Publisher soll das gleiche tun, aber um eine halbe Sekunde verzögert.

### Ausführung

```swift
import Combine
import Foundation

var subscriptions = Set<AnyCancellable>()

let publisher = PassthroughSubject<Int, Never>()
let delayedPublisher = publisher.delay(for: .seconds(0.5), scheduler: DispatchQueue.main)

publisher
    .sink { print("value:", $0) }
    .store(in: &subscriptions)

delayedPublisher
    .sink { print("delayed:", $0) }
    .store(in: &subscriptions)

Timer.publish(every: 2, on: .main, in: .common)
    .autoconnect()
    .scan(0) { count, date in
        return count + 1
    }
    .subscribe(publisher)
    .store(in: &subscriptions)

print("Run")
RunLoop.main.run(until: Date(timeIntervalSinceNow: 6))
```

Ausgabe:

```
Run
value: 1
delayed: 1
value: 2
delayed: 2
value: 3
Program ended with exit code: 0
```

Beschreibung:
`value: 1` erscheint zwei Sekunden nach `Run`. Eine halbe Sekunde später erscheint `delayed: 1` usw. Direkt nach 6 Sekunden wird `RunLoop.main` verlassen und noch gerade `value: 3` ausgegeben.

## Aufgabe 2: collect

* Nimm die Ausführung aus Aufgabe 1.

Erzeuge aus `publisher` einen weiteren Publisher, der dessen Publizierungen 4 Sekunden lang sammelt und dann als Array ausgibt.

### Ausführung

```swift
let collectedPublisher = publisher.collect(.byTime(DispatchQueue.main, .seconds(4)))

collectedPublisher
    .sink { print("collected:", $0) }
    .store(in: &subscriptions)
```

Ausgabe:

```
collected: [1, 2]
collected: [3, 4]
...
```

### Anmerkungen

* Ich kann das Sammeln der Werte zusätzlich zur Zeit auf eine maximale Anzahl der Werte beschränken:

    ```swift
    let collectedPublisher = publisher.collect(.byTimeOrCount(DispatchQueue.main, .seconds(4), 3))
    ````
