You can find 4 folders inside *Sources* → *Scout*: _Constants_ holds the constants useful in the overall project, *Definitions* contains the struct, protocols and phantom types to be used to implement the path explorers in _Implementations_. Finally, _Extensions_ holds useful extensions.

## Definitions

### KeyType

This file contains phantom types of the possible types a value can have in a data format: `string`, `int`, `real`, `bool` and `automatic` (which is used to automatically infer the type from the previously mentioned ones). Do note that not all those types are used in all data format. For example, JSON does not care about `real` or `int`n and XML only uses `string` values.

Those phantom types are defined with a specific type from Foundation, which conforms to `KeyAllowedType` to enforce the usage of specific types inside the library.

Using such phantom types is useful when the type has to be specified, to not have something heavy like `String.self` and once again to enforce the usage of specific types. For example, with the function `convert<Type: KeyAllowedType>(_ value: Any, to type: KeyType<Type>) throws -> Type`  in an extension of `PathExplorer`. Using this function would be like the following:

```swift
let newValue = try convert(newValue, to: .string)
```

Finally, this is useful to have common function like `init(value:)` for all possible value types.

### PathElement
This enum holds the possible elements which can be used to specify a path to subscript data with a `PathExplorer`. This is useful to go further than the `String` and `Int` elements, with a `count` element for example to get a dictionary or an array count.

###  PathElementRepresentable
This protocol abstracts the usage of `PathElement` when it would be heavy to use it. For example to specify a path in an array:

```swift
// with PathElements
let path: [PathElements] = [.key("people"), .index(2), .count]

// with PathElementRepresentable
let path: [PathElementRepresentable] = ["people", 2, PathElement.count]
```

### Path
`Path` is a wrapper around an array of `PathElements`. It previously was a simple `typealias` of `[PathElement]` but this was a bit limited. So now it is rather a structure conforming to `Collection` as well as `Equatable`. Doing so allows more freedom when working on a `Path`, like having an `append(_ element: PathElementRepresentable)` function (conflicts with default `append(:)` function with a `typealias`):

```swift
mutating func append(_ element: PathElementRepresentable) {
  elements.append(element.pathValue)
}
```

### PathExplorer
A protocol to gather all variables functions that `PathExplorer`s should implement

### SerializationFormat
Used to define the formats used in `PathExplorerSerialization`, like JSON or Plist. In the end, it would be better to include XML as a serialized format.

## Implementations
There are two kinds of `PathExplorer` implementation: the one that can be serialized which is used for JSON and Plist, and a specific `PathExplorerXML` which has no serialization yet. 

Each implementation has a dedicated file to implement CRUD functions of the `PathExplorer` protocol, while the implementation of the protocol can be found in the main file (e.g. _PathExplorerSerialization_).

## Extensions

The _String+Jaro-Winkler_ file holds the implementation of the [Jaro-Winkler](https://en.wikipedia.org/wiki/Jaro–Winkler_distance) algorithm to find a distance between two strings. The associated `String` extension can be found in this file:

```swift
extension String {
  public func jaroWinklerDistanceFrom(_ string: String) -> Double
  
  public func bestJaroWinklerMatchIn(propositions: Set<String>) -> String?
}
```
