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

## Aufgabe 3: debounce

Ich möchte die Tastatureingabe eines Benutzers simulieren, bei der die eingegebenen Buchstaben immer so lange gesammelt werden, bis die Eingabe für eine Sekunde pausiert. Erst dann werden die gesammelten Buchstaben ausgegeben. Dazu nutze ich zunächst ein Array aus Tuples:

```swift
let letters: [(TimeInterval, String)] =
    [(0, "H"), (0.2, "e"), (0.2, "l"), (1.5, "l"), (0.2, "o")]
```

Simuliert werden soll hier: Der Benutzer gibt sofort den Buchstaben "H" ein (0 Sekunden), 0,2 Sekunden später folgt der Buchstabe "e" und wieder 0,2 Sekunden später der Buchstabe "l". Dann pausiert der Benutzer 1,5 Sekunden lang bevor er mit der Eingabe fortfährt.

Dazu erweitere ich die Klasse `Subject`:

```swift
extension Subject where Output == String {
    func feed(with data: [(TimeInterval, String)], overtime: TimeInterval = 2) {
        guard let entry = data.first else {
            DispatchQueue.main.asyncAfter(deadline: .now() + overtime) { // #1
                self.send(completion: .finished)
            }
            return
        }
        let remaining = Array(data.dropFirst())
        DispatchQueue.main.asyncAfter(deadline: .now() + entry.0) {
            self.send(entry.1)
            self.feed(with: remaining, overtime: overtime)
        }
    }
}
```

Erstelle nun zwei Subscriptions: Eine, die die gesammelten Buchstaben sofort nach der simulierten Eingabe ausgibt und eine andere, die immer erst nach einer einsekündigen Pause die Eingabe ausgibt.

### Ausführung

```swift
import Foundation
import Combine

var subscriptions = Set<AnyCancellable>()

let letters: [(TimeInterval, String)] =
    [(0, "H"), (0.2, "e"), (0.2, "l"), (1.5, "l"), (0.2, "o")]

extension Subject where Output == String {
    func feed(with data: [(TimeInterval, String)], overtime: TimeInterval = 2) {
        guard let entry = data.first else {
            DispatchQueue.main.asyncAfter(deadline: .now() + overtime) { // #1
                self.send(completion: .finished)
            }
            return
        }
        let remaining = Array(data.dropFirst())
        DispatchQueue.main.asyncAfter(deadline: .now() + entry.0) {
            self.send(entry.1)
            self.feed(with: remaining, overtime: overtime)
        }
    }
}

let subject = PassthroughSubject<String, Never>()
subject.feed(with: letters)
let scan = subject
    .scan("", +)
    .share() // #2

scan
    .sink {
        print("immediately:", $0)
    }
    .store(in: &subscriptions)

scan
    .debounce(for: .seconds(1), scheduler: DispatchQueue.main)
    .sink(receiveCompletion: { print("completed:", $0) },
          receiveValue: { print("debounced:", $0) })
    .store(in: &subscriptions)

RunLoop.main.run(until: Date(timeIntervalSinceNow: 5))
```

Ausgabe:

```
immediately: H
immediately: He
immediately: Hel
debounced: Hel
immediately: Hell
immediately: Hello
debounced: Hello
completed: finished
Program ended with exit code: 0
```

### Anmerkungen:

1. `overtime`: `.finished` darf nicht sofort nach dem letzten Element gesendet werden, damit `.debounce` noch die Möglichkeit hat, die Pause abzuwarten.

2. `share` benutze ich hier, damit nicht für jede Subscription ein neues Subject erstellt wird, sondern dass sich mehrere Subscriptions dasselbe Subject teilen. Aufpassen muss ich nur, dass die Subscriptions erzeugt werden, **bevor** das geteilte Subject Daten sendet. Das Subject sollte eigentlich in meinem Beispiel bereits nach 0 Sekunden den Buchstaben "H" senden. Daher hätte ich erwartet, dass die beiden Subscriptions zu spät erzeugt werden. Da hier jedoch alle Befehle an denselben Thread - nämlich den Hauptthread - gesendet werden, kann es durchaus sein, dass die Subscriptions rechtzeitig erzeugt werden. Insbesondere wenn ich das Senden der Elemente aus dem Subject in einen anderen Thread verschiebe, sollte ich lieber darauf achten, dass der erste Buchstabe mit Verzögerung gesendet wird, hier nach 0,1 Sekunden:

    ```swift
    let letters: [(TimeInterval, String)] =
        [(0.1, "H"), (0.2, "e"), (0.2, "l"), (1.5, "l"), (0.2, "o")] # !

    extension Subject where Output == String {
        ...
                DispatchQueue.global().asyncAfter(deadline: .now() + overtime) { # !
                    self.send(completion: .finished)
                }
        ...
            DispatchQueue.global().asyncAfter(deadline: .now() + entry.0) { # !
                self.send(entry.1)
                self.feed(with: remaining, overtime: overtime)
            }
        ...
    ```
