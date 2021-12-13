# Erstelle aus einem Array ein Array aus 2er-Arrays

## Themen

* `reduce`

## Aufgabe

```swift
let array = [1, 2, 3, 4, 5, 6]
let arrayOfPairs = makeArrayOfPairs(array)
```

Die Funktion `makeArrayOfPairs(array)` soll `[[1, 2], [3, 4], [5, 6]]` ergeben.

### Ausführung

```swift
func makeArrayOfPairs<T>(_ array: [T]) -> [[T]] {
    var index = 0
    let result = array.reduce(into: [[]]) { (result: inout [[T]], element: T) in
        if result[index].count > 1 {
            result.append([])
            index += 1
        }
        result[index].append(element)
    }
    return result
}
```