## Some remarks

Checkout what's new in Scout 2.0.0 [here](https://www.woodys-findings.com/scout/news-2.0.0).

### Invalid paths
When getting/setting/deleting a value, if a key does not exist in the path, an error will be returned/thrown.

### `add` command specificities
- When adding a value, all the keys which do not exist in the path will be created. Thus, to add a dictionary or an array, you have to specify one child key. Otherwise scout will consider that it is a single value which should be added.
- That said: when accessing an array child key using the index `-1` with the `add` command, the program will add a new key rather than accessing the last element of the array.
- Adding a value to an existing key is the same as using the `set` command.

### Automatic type
The type of a value is automatically inferred when setting or adding a key value. You can try to force the type with the `as type` parameter. An error will be thrown if the value is not convertible to the given type.

### Subscript

Unlike [SwiftyJson](https://github.com/SwiftyJSON/SwiftyJSON), Scout does not offer the `subscript` methods. As those methods do not allow today to throw an error, using them implies to find sometimes strange ways to return value when the key is missing.

## Path
You can instantiate a `Path` programmatically with the `init(:)` or `init(pathElements:)` but also with a string representing a path with `init(from: separator:)`. The latter one allows to make a path from a string like "first_key.second_key[index][#]". Note that you can choose a custom separator rather than the dot `.`. This is the `init` function used to instantiate paths from the command-line interface.

## Examples
To explore a format, start by creating the corresponding explorer:

```swift
let json = try Json(data: data)
```

Given the following Json

```json
{
  "people": {
    "Tom": {
      "height": 175,
      "age": 68,
      "hobbies": [
        "cooking",
        "guitar"
      ]
    },
    "Arnaud": {
      "height": 180,
      "age": 23,
      "hobbies": [
        "video games",
        "party",
        "tennis"
      ]
    }
    "Suzanne": {
      "job": "actress",
      "movies": [
        {
          "title": "Tomorrow is so far",
          "awards": "Best speech for a silent movie"
        },
        {
          "title": "Yesterday will never go",
          "awards": "Best title"
        },
        {
          "title": "What about today?"
        }
      ]
    }
  }
}
```
Here are some examples

### Get

```swift
try json.get("people", "Tom", "height").int // output 175
try json.get("people", "Arnaud", "hobbies", 2).string // output "party"
try json.get("people", PathElement.count).int // output 3
try json.get("people", "Arnaud", "hobbies", PathElement.count).int // output 3
// new json with an array value holding Tom, Arnaud, Suzanne
try json.get("people", PathElement.keysList)
```

### Group samples
#### Slicing an array
When defining a `Bound`, you can use the `.first` and `.last` elements to target the first and last element when slicing. They will be resolved when the array is exposed.

```swift
let bounds = Bounds(lower: 0, upper: 1)
// get the first two movies
json.get("people", "Suzanne", "movies", PathElement.slice(bounds))

// get the first two movies title
json.get("people", "Suzanne", "movies", PathElement.slice(bounds), "title")
```

##### Negative bounds
Given the array `ducks=["Riri", "Fifi", "Loulou", "Donald", "Daisy"]`, here are how negative indexes work
```
["Daisy", "Donald", "Loulou", "Fifi", "Riri", "Fifi", "Loulou", "Donald", "Daisy"]
[  -4   ,    -3   ,    -2   ,   -1  ,    0  ,    1  ,    2    ,    3    ,    4   ]
```

- `ducks[-1:]` targets ["Fifi", "Riri"]
- `ducks[-3:-1]` targets ["Donald", "Loulou",  "Fifi"]
- `ducks[:-2]` targets ["Riri", "Fifi", "Loulou"]
- `ducks[1:-2]` targets ["Fifi", "Loulou"]

```swift
// get the last two movies
try json.get("people", "Suzanne", "movies", PathElement.slice(Bounds(lower: -1, upper: .last)))

// get the first two movies
try json.get("people", "Suzanne", "movies", PathElement.slice(Bounds(lower: -2, upper: -1)))

// get all the movies except the last one
try json.get("people", "Suzanne", "movies", PathElement.slice(Bounds(lower: .first, upper: -1)))
```

#### Dictionary filter
You can filter the keys of a dictionary with a regular expression using the `filter(:) | #expression#` element. A key is valid when its overall content is a match found by the regular expression.

For example, the key "hobbies" is validated by the expression `h.*` because "hobbies" is a match. But "hobbies" is not validated by  `h.*b` because the longest match found is "hobb".

```swift
// get Tom and Arnaud hobbies
try json.get("people", PathElement.filter("Arnaud|Tom"), "hobbies")

// get all the keys starting with "h" in Tom's dictionary: height, hobbies
try json.get("people", "Tom", PathElement.filter("h.*"))
```

#### Mixing
You can mix array slicing and dictionary filtering.

```swift
// count of Tom and Arnaud dictionaries
let path = Path(pathElements: "people", .filter("Tom|Arnaud"), .count)
try json.get(path)

// Tom's and Arnaud's first two hobbies
let path = Path(pathElements: "people",
                              .filter("Tom|Arnaud"),
                              "hobbies",
                              .slice(Bounds(lower: .first, upper: 1)))
try json.get(path)

// Tom and Arnaud hobbies and heights
let path = Path(pathElements: "people", .filter("Tom|Arnaud"), .filter("h.*"))
try json.get(path)
```

### Set
```swift
// will change Tom's height from 175 to 160
try json.set("people", "Tom", "height", to: 160)

// will change Tom's height from 175 to the String value "160" 
try json.set("people", "Tom", "height", to: 160, as: .string)

// will change Tom's height from 175 to the Double value 160.0
try json.set("people", "Tom", "height", to: 160, as: .real)

// will throw an error as "height" is not convertible to an integer
try json.set("people", "Tom", "height", to: "height", as: .int)

// will change Arnaud second hobby from "party" to "basketball"
try json.set("people", "Arnaud", "hobbies",  1, to: "basketball")

// will change Tom's age key name from #age# to #years#
try json.set("people", "Tom", "age", keyNameTo: "years")
```

### Delete

```swift
try json.delete("people", "Tom", "height") // will delete Tom height key
```

#### Delete group samples
The group sample features mentioned for the [*read*](#group-samples) command can be used to delete several values at once.

```swift
let bounds = Bounds(lower: 0, upper: 1)
// delete the first two movies
json.delete("people", "Suzanne", "movies", PathElement.slice(bounds))

// delete the first two movie titles
json.delete("people", "Suzanne", "movies", PathElement.slice(bounds), "title")
```

##### Negative slicing
Given the array `ducks=["Riri", "Fifi", "Loulou", "Donald", "Daisy"]`, here are how negative indexes work
```
["Daisy", "Donald", "Loulou", "Fifi", "Riri", "Fifi", "Loulou", "Donald", "Daisy"]
[  -4   ,    -3   ,    -2   ,   -1  ,    0  ,    1  ,    2    ,    3    ,    4   ]
```

- `ducks[-1:]` targets ["Fifi", "Riri"]
- `ducks[-3:-1]` targets ["Donald", "Loulou",  "Fifi"]
- `ducks[:-2]` targets ["Riri", "Fifi", "Loulou"]
- `ducks[1:-2]` targets ["Fifi", "Loulou"]

```swift
// delete Tom and Arnaud hobbies
json.delete("people", PathElement.filter("Arnaud|Tom")).hobbies

// delete all the keys starting with "h" in Tom's dictionary: height, hobbies
json.delete("people", "Tom", PathElement.filter("h.*"))

// get all the movies except the last one
try json.get("people", "Suzanne", "movies", PathElement.slice(Bounds(lower: .first, upper: -1)))
```

#### Delete if empty
When an array or a dictionary is left empty because all its values have been deleted, you can specify that it should be deleted too.

```swift
let bounds = Bounds(lower: 0, upper: 1)
// delete the hobbies key from Tom as it only has two elements
json.delete("people", "Tom", "hobbies", PathElement.slice(bounds), deleteIfEmpty: true)

// delete the key hobbies from Robert as we are deleting all its keys
let bounds = Bounds(lower: .first, upper: .last)
let path = Path(pathElements: "people", "Robert", "hobbies", .slice(bounds))
json.delete(path, deleteIfEmpty: true)                     
```

### Add
```swift
// will add a new dictionary key named "Franklin" into "people" and insert a key named "height" into it with the value 190
try json.add(190, at: "people", "Franklin", "height")

// will add a new dictionary key named "Franklin" into "people" and insert a key named "height" into it with the String value "190"
try json.add(190, at: "people", "Franklin", "height", as: .string)

// will add a new dictionary key named "Franklin" into "people", adding a hobbies array with one element: "basket"
try json.add("basket", at: "people", "Franklin", "hobbies", 0)

// will add a new hobby to Tom's hobbies at the end of the hobbies array
try json.add("football", at: "people", "Tom", "hobbies", -1)

// will add a new key named "color" into "Arnaud" dictionary, with the value "blue"
try json.add("football", at: "people", "Arnaud", "color", "blue")
```

Note that when parsing the same file but with the Plist format, you would just have to change one line.

So use this
```swift
let plist = try Plist(data: data)
```
to parse this file

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>people</key>
	<dict>
		<key>Tom</key>
		<dict>
			<key>height</key>
			<integer>175</integer>
			<key>age</key>
			<integer>68</integer>
			<key>hobbies</key>
			<array>
				<string>cooking</string>
				<string>guitar</string>
			</array>
		</dict>
		<key>Arnaud</key>
		<dict>
			<key>height</key>
			<integer>181</integer>
			<key>age</key>
			<integer>23</integer>
			<key>hobbies</key>
			<array>
				<string>video games</string>
				<string>party</string>
				<string>tennis</string>
			</array>
		</dict>
	</dict>
</dict>
</plist>

```

## Export

If you have modified the path explorer, you can export it to a `Data` or a `String`

```swift
let xml = try Xml(data: data)

// do some modifications...

let data = try xml.exportData()
let string = try xml.exportString()
```
### CSV
You can export an array or a dictionary of arrays as CSV, with a default (';') or custom separator.

#### Export arrays
```swift
try json.get("people", "Suzanne", "movies").exportCSV()
```

will output

```
awards;title
Best speech for a silent movie;Tomorrow is so far
Best title;Yesterday will never go
NULL;What about today?
```

#### Export a dictionary of arrays
The first item on each line will be the key associated to the array.

```swift
let path = Path(pathElements: "people", .filter("Tom|Arnaud"), "hobbies")
try json.get(path).exportCSV(separator: ",")
```
Will output

```
Tom_hobbies,cooking,guitar
Robert_hobbies,video games,party,tennis
```

### Folding
You can fold a `PathExplorer` before displaying it for a clearer overview. This feature modifies the `PathExplorer` so it is to be used only for output purposes.

`pathExplorer.fold(upTo:)` will replace the arrays and dictionaries at the given level with a `~~SCOUT_FOLDING~~` unique value (and a `Folded` key name for dictionaries). Then the call of `pathExplorer.exportString()` or `pathExplorer.description` will replace those marks with a "..." string.

```swift
var foldedPlist = plist // copy the plist if the data should be kept
foldedPlist.fold(upTo: 2) //insert the ~~SCOUT_FOLDED~~ marks
print(foldedPlist.description) // display a folded plist
```