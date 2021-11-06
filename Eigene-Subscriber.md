# Eigene Subscriber

## Aufgabe:

```swift
import Combine

class StringSubscriber: Subscriber {
    ...
}

let publisher = ["A", "B", "C", "D"].publisher
let subscriber = StringSubscriber()
publisher.subscribe(subscriber)
```

Implementiere `StringSubscriber` so, dass das Programm folgendes ausgibt:

* Benachrichtigung, wenn ein Publisher eine Subscription angefordert hat.

* Den Inhalt eines übertragenen Strings ("A", "B", ...).

* Benachrichtigung, nachdem ein Publisher seinen letzten Wert übertragen hat.

## Ausführung

```swift
import Combine

class StringSubscriber: Subscriber {
    typealias Input = String
    typealias Failure = Never
    
    func receive(subscription: Subscription) {
        print("Received Subscription")
        subscription.request(.max(1))
    }
    
    func receive(_ input: String) -> Subscribers.Demand {
        print("Received value:", input)
        return .max(1)
    }
    
    func receive(completion: Subscribers.Completion<Never>) {
        print("Completed")
    }
}

let publisher = ["A", "B", "C", "D"].publisher
let subscriber = StringSubscriber()
publisher.subscribe(subscriber)
```