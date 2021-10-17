# Notification Center

## Aufgabe

Füge dem *NotificationCenter* einen *Observer* einer *Notification* namens *MyNotification* hinzu. Dieser *Observer* soll mit der Ausgabe einer Bildschirmnachricht (`print("Notification received!")`) auf ein *Posting* reagieren.

## Ausführung

```swift
import Foundation

let myNotification = Notification.Name("MyNotification")
let notificationCenter = NotificationCenter.default

let observer = notificationCenter.addObserver(forName: myNotification,
                                              object: nil,
                                              queue: nil) { notification in
    print("Notification received!")
}

notificationCenter.post(name: myNotification, object: nil)
notificationCenter.removeObserver(observer)
```

Ausgabe:

```
Notification received!
```
