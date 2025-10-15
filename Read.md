This command outputs a single value (e.g. a string) or a group value (e.g. a dictionary) for a given path.

The examples on this page will refer to the JSON file "People.json" that can be found in the [playground](https://github.com/ABridoux/scout/blob/develop/Playground/People.json).

> [!Tip]
> Any of the four People files could be used.

<details>
<summary>People.json</summary>

```json
{
  "Tom" : {
    "age" : 68,
    "hobbies" : [
      "cooking",
      "guitar"
    ],
    "height" : 175
  },
  "Robert" : {
    "age" : 23,
    "hobbies" : [
      "video games",
      "party",
      "tennis"
    ],
    "running_records" : [
      [
        10,
        12, 9,
        10
      ],
      [ 9,
        12,
        11
      ]
    ],
    "height" : 181
  },
  "Suzanne" : {
    "job" : "actress",
    "movies" : [
      {
        "title" : "Tomorrow is so far",
        "awards" : "Best speech for a silent movie"
      },
      {
        "title" : "Yesterday will never go",
        "awards" : "Best title"
      },
      {
        "title" : "What about today?"
      }
    ]
  }
}
```

</details>

## Basic
Read Tom's height.

Use the option `-i|--input` to specify a file as input. Otherwise Scout can read the input stream.
```bash
scout read -i People.json -f json "Tom.height"
```

> [!Important]
> In the next examples, the option `-i People.json -f json` will be implicitly specified.

## Get a Group Value
❖ Read Tom's dictionary.
```bash
scout read "Tom"
```
will output
```json
{
  "age" : 68,
  "hobbies" : [
    "cooking",
    "guitar"
  ],
  "height" : 175
}
```

## Common
If the [path](https://github.com/ABridoux/scout/wiki/Paths) is invalid, the command will return/throw an error with a proper message. A path can be invalid for several reasons. For instance:

- A given key does not exist in a dictionary.
- An index is greater than an array element's count.
- A special element is not used properly.

For instance the following command will return an error because the key "score" does not exist in Tom's dictionary.
```bash
scout read "Tom.score"
```

When that's possible, the program will display a message to offer another possible key name. For instance the command
```bash
scout read "Tom.heiht"
```
will return an error but will also inform that the key 'height' is close to the 'heiht' word.

## Array Subscripting
It's possible to access an element in an array by specifying its index.
When the index is negative, this targets an element starting from the end of the array.
This table gives an example with an example 'ducks' array composed of 5 strings.

<details>
<summary>'ducks' array</summary>

```json
[
  "Riri",
  "Fifi",
  "Loulou",
  "Donald",
  "Daisy"
]
```
</details>

| "Riri" | "Fifi" | "Loulou" | "Donald" | "Daisy" |
| :----: | :----: | :------: | :------: | :-----: |
| 0 | 1 | 2 | 3 | 4 | 5 |
| -5 | -4 | -3 | -2 | -1 |

- `ducks[1]` targets "Fifi"
- `ducks[-2]` targets "Donald"

❖ Targets Robert's second hobby.
```bash
scout read "Robert.hobbies[1]"
```

❖ Targets Robert's last hobby.
```bash
scout read "Robert.hobbies[-1]"
```

## Read Command Specificities
### Count
It's possible to get a dictionary or an array count with the count `[#]` symbol.

❖ Get Robert hobbies count.
```bash
scout read "Robert.hobbies[#]"
```

❖ Get people count.
```bash
scout read "[#]"
```

### Keys Symbols
List the keys of a dictionary with the keys list `{#}` symbol.

❖ Get the keys of the Suzanne's dictionary.
```bash
scout read "Suzanne{#}"
```
<details>
<summary>Output</summary>

```json
[
  "job",
  "movies"
]
```
</details>

## Array Slicing
It's possible to target a slice of an array from a lower bound to an upper bound. The upper bound is included.
When a array is sliced, it's possible to continue the path with a next element that elements in the slice have in common.

A slice is specified with square brackets and a double point ':' between the bounds: '[lower:upper]'. No lower means 0 like `[:10]` and no upper means the last index like `[10:]`.
Use a negative index to target the last nth elements like `[-4:]` to target the last 4 elements or `[-4: -2]` to target from the last fourth to the last second element.

❖ Get Robert's first two hobbies.
```bash
scout read "Robert.hobbies[:1]"
```
<details>
<summary>Output</summary>

```json
[
  "video games",
  "party"
]
```
</details>

❖ Get Suzanne's movies titles.
```bash
scout read "Suzanne.movies[:].title"
```

<details>
<summary>Output</summary>

```json
[
  "Tomorrow is so far",
  "Yesterday will never go",
  "What about today?"
]
```
</details>

### Keys Filtering
It's possible to target specific keys in a dictionary with a regular expression.
When a dictionary is filtered, it's possible to continue the path with a next element that elements in the slice have in common.
If the provided regular expression is invalid, an error will be thrown/returned.

This element is enclosed by sharp '#' signs. For instance `#.*device.*#` to target all the keys in a dictionary containing the word device.

❖ Get Tom keys that start with 'h'.
```bash
scout read "Tom.#h.*#"
```
<details>
<summary>Output</summary>

```json
{
  "hobbies" : [
    "cooking",
    "guitar"
  ],
  "height" : 175
}
```
</details>

❖ Get Tom and Robert first hobby.
```bash
scout read "#Tom|Robert#.hobbies[0]"
```
<details>
<summary>Output</summary>

```json
{
  "Robert_hobbies_index(0)" : "video games",
  "Tom_hobbies_index(0)" : "cooking"
}
```
</details>

### Mixing
It's possible to mix the array slicing and dictionary filtering features.

❖ Get Tom and Robert first two hobbies.
<details>
<summary>Output</summary>

```json
{
  "Tom" : [
    "cooking",
    "guitar"
  ],
  "Robert" : [
    "video games",
    "party"
  ]
}
```
</details>

### Zsh Arrays
Scout allows to read a Zsh array directly from an array or dictionary.
To get a 1-dimension array from the data, the option `—export|-e` can be used with the array option and by enclosing the result with brackets.

```bash
hobbies=("${(@f)$(scout read -i People.json -f json "Robert.hobbies" -e array)}")
echo $hobbies[1] # video games
```

The same goes for dictionaries to associative arrays with the dictionary option.
```bash
declare -A movie=("${(@f)$(scout read -i People.json -f json "Suzanne.movies[0]" -e dictionary)}")
echo $movie[title] # Tomorrow is so far
```

### XML Attributes
When working with XML and the read features, Scout will allow to read an attribute with a key element from `4.0.0`.

For instance with the following XML.
```xml
<Tom score="20">
    <height>175</height>
    <age>68</age>
</Tom>
```

It’s possible to read the score value.

❖ The following will output 20.
```bash
scout read -i File.json -f json "Tom.score"
```

❖ When the following will output 68.
```bash
scout read -i File.json -f json "Tom.[1]"
```