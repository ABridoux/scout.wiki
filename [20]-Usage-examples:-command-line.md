## Some remarks

Checkout what's new in Scout 2.0.0 [here](https://www.woodys-findings.com/scout/whats-new).

### Colorise
When dealing with large files (although it is not recommended to ouput large files in the terminal), colorising the ouput might bring to slowdowns. You can deactivate the colorisation with the flag `--no-color` or its shorter version `--nc`.

### Invalid paths
When getting/setting/deleting a value, if a key does not exist in the path, an error will be returned/thrown.

### `add` command specificities
- When adding a value, all the keys which do not exist in the path will be created. Thus, to add a dictionary or an array, you have to specify one child key. Otherwise scout will consider that it is a single value which should be added.
- That said: when accessing an array child key using the index `-1` with the `add` command, the program will add a new key rather than accessing the last element of the array.
- Adding a value to an existing key is the same as using the `set` command.

## Playground
You can find and try examples with one file *People* using the different available formats in the [Playground folder](Playground). The folder contains a *Commands.md* file so that you can see how to use the same commands to parse the different formats.

## Examples
Given the following Json (as input stream or file with the `input` option)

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
  }
}
```

### Reading
`scout read "people.Tom.hobbies[0]"` will output "cooking"

`scout read "people.Arnaud.height"` will output "180"

`scout read "people.Arnaud"` will output Arnaud dictionary:

```json
"height": 180,
"age": 23,
"hobbies": [
    "video games",
    "party",
    "tennis"
]
```

The command `scout` with no reading path will output the overall Json. No reading path means to read the overall input stream. This is useful when you just want to enjoy the syntax highlighting feature.

#### Get array or dictionary count
`scout read "people[#]"` will output the keys count in `people`: 2

`scout read "people.Arnaud.hobbies[#]"` will output the count of Arnaud's hobbies: 3

#### Get dictionary keys
You can get a dictionary or an array count with the `{#}` symbol. The keys are returned as an array.

Get "people" dictionary keys list
```bash
scout read -i People.plist "people{#}"
```

Useful to iterate over a dictionary when combined with the `--csv-sep` option:

```bash
keys=(`scout read -i People.json "people{#}" -—csv-sep " "`)

for key in $keys;  do
    scout read -i People.json "people.$key";
done
```

#### Get group sample
##### Get array slice
Target a slice in an array with square brackets and a double point ':' between the bounds: [lower:upper]. No lower means 0 like [:10] and no upper means the last index like [10:].

Use a negative index for the lower bound to target the last nth elements like [-4:] to target the last 4 elements. Use negative indexes for lower and upper bounds to slice between the last nth elements like `[-4:-2]`. Here is a helpful figure.

Given the array `ducks=["Riri", "Fifi", "Loulou", "Donald", "Daisy"]`, here are how negative indexes work
```
["Daisy", "Donald", "Loulou", "Fifi", "Riri", "Fifi", "Loulou", "Donald", "Daisy"]
[  -4   ,    -3   ,    -2   ,   -1  ,    0  ,    1  ,    2    ,    3    ,    4   ]
```

- `ducks[-1:]` targets ["Fifi", "Riri"]
- `ducks[-3:-1]` targets ["Donald", "Loulou",  "Fifi"]
- `ducks[:-2]` targets ["Riri", "Fifi", "Loulou"]
- `ducks[1:-2]` targets ["Fifi", "Loulou"]

`scout read "people.Arnaud.hobbies[0:1]"` or `scout read "people.Arnaud.hobbies[:1]"` will output Arnaud first two hobbies

`scout read "people.Arnaud.hobbies[-1:0]"`, `scout read "people.Arnaud.hobbies[-1:]"` or `scout read "people.Arnaud.hobbies[1:]"` will output Arnaud last two hobbies

`scout read "people.Arnaud.hobbies[:-1]"` will output all Arnaud hobbies except the last one.

##### Get dictionary filter
Target specific keys with a regular expression by enclosing it with sharp signs: #.*device.*# to target all the keys containing the word device. To be validated by the regular expression, the overall key has to be a match. Use `\#` to specify a sharp sign in the regular expression as the expression is enclosed with sharp signs.

`scout read "people.Tom.#h.*#"` will output Tom hobbies and height

`scout read "people.#Tom|Robert#.hobbies"` will output Tom and Robert hobbies

##### Mixing
You can mix several array slicing and dictionary filter elements.

`scout read "people.#Tom|Robert#[#]"` will output the count of Tom and Arnaud dictionaries

`scout read "people.#.*#.hobbies[:1]"` will output Tom's and Arnaud's first two hobbies

`scout read "people.#.*#.#h.*#"` will output Tom's and Arnaud's hobbies and heights

<br>

### Setting
`scout set "people.Tom.hobbies[0]"=basket` will change Tom first hobby from "cooking" to "basket"

`scout set "people.Arnaud.height=160"` will change Arnaud's height from 180 to 160

`scout set "people.Tom.hobbies[0]=basket" "people.Arnaud.height"=160` will change Tom first hobby from "cooking" to "basket" **and** change Arnaud's height from 180 to 160

`scout set "people.Tom.age=#years#"` will change Tom age key name from #age# to #years#

`scout set "people.Tom.height=/175/"` will change Tom height from 180 to a **String value** "175"

`scout set "people.Tom.height=~175~"` will change Tom height from 180 to a **Real value** 175

<br>

### Deleting
`scout delete "people.Tom.height"` will delete Tom height

`scout delete "people.Tom.hobbies[0]"` will delete Tom first hobby


#### Delete group sample
##### Delete array slice
Target a slice in an array with square brackets and a double point ':' between the bounds: [lower:upper]. No lower means 0 like [:10] and no upper means the last index like [10:]. Use a negative index for the lower bound to target the last nth elements like [-4:] to target the last 4 elements. Use negative indexes for lower and upper bounds to slice between the last nth elements like `[-4:-2]`

Given the array `ducks=["Riri", "Fifi", "Loulou", "Donald", "Daisy"]`, here are how negative indexes work.
```
["Daisy", "Donald", "Loulou", "Fifi", "Riri", "Fifi", "Loulou", "Donald", "Daisy"]
[  -4   ,    -3   ,    -2   ,   -1  ,    0  ,    1  ,    2    ,    3    ,    4   ]
```

- `ducks[-1:]` targets ["Fifi", "Riri"]
- `ducks[-3:-1]` targets ["Donald", "Loulou",  "Fifi"]
- `ducks[:-2]` targets ["Riri", "Fifi", "Loulou"]
- `ducks[1:-2]` targets ["Fifi", "Loulou"]

`scout delete "people.Arnaud.hobbies[0:1]"` or `scout delete "people.Arnaud.hobbies[:1]"` will delete Arnaud first two hobbies

`scout delete "people.Arnaud.hobbies[-1:0]"`, `scout delete "people.Arnaud.hobbies[-1:]"` or `scout delete "people.Arnaud.hobbies[1:]"` will delete Arnaud last two hobbies

##### Delete dictionary filter
Target specific keys with a regular expression by enclosing it with sharp signs: #.*device.*# to target all the keys containing the word device. To be validated by the regular expression, the overall key has to be a match. Use `\#` to specify a sharp sign in the regular expression.

`scout delete "people.Tom.#h.*#"` will delete Tom hobbies and height

`scout delete "people.#Tom|Robert#.hobbies"` delete output Tom and Robert hobbies

##### Delete if empty
Use the flag `-r|--recursive` to delete an array or a dictionary key when left empty

`scout delete -r "people.#.*#.hobbies[:1]"` will delete Arnaud's first two hobbies and Tom hobbies

##### Mixing
You can mix several array slicing and dictionary filter elements.

`scout delete "people.#.*#.hobbies[:1]"` will delete Tom's and Arnaud's first two hobbies

`scout Delete "people.#.*#.#h.*#"` will Delete Tom's and Arnaud's hobbies and heights

<br>

### Adding
`scout add "people.Franklin.height"=165` will create a new dictionary Franklin and add a height key into it with the value 165

`scout add "people.Tom.hobbies[-1]="Playing music"` will add the hobby "Playing music" to Tom hobbies at the end of the array

`scout add "people.Arnaud.hobbies[1]"=reading` will insert the hobby "reading" to Arnaud hobbies between the hobby "video games" and "party"

`scout add "people.Franklin.hobbies[0]"=football` will create a new dictionary Franklin, add a hobbies array into it, and insert the value "football" in the array

`scout add "people.Franklin.height"=/165/` will create a new dictionary Franklin and add a height key into it with the **String value** "165"

`scout set "people.Tom.isChild"=true` or `scout set "people.Tom.isChild=?y?"` will add a key #isChild# to Tom dictionary with the value `true`

### Options
Each command will have several options, like the possibility to output the modified data to string or into a file.

`cat People.json | scout "people.Tom.height" `
<br>
is the same as
<br>
`scout "people.Tom.height -i People.json `

The command
``` bash
scout set \
"people.Tom.height"=190 \
"people.Arnaud.hobbies[1]"=football \
-m People.json
```
 will copy the content in the file *People.json*, modify it and write it back to *People.json*.

The command
```bash
scout set \
"people.Tom.height"=190 \
"people.Arnaud.hobbies[1]"=football \
-i People.json
```
will output the modified data in the console.

### Key names containing dots

If a key name contains dots, e.g. `com.company.product`, you can enclose it between brackets:

```bash
scout "bundle.(com.company.product).version"
```

### Forcing a type
When setting or adding a value, scout will automatically infer the value type. For example, `true` will be interpreted as a boolean, and `25.3` as a real.  That said, you can ask scout to try to force a type when setting or adding a value. This is useful to force a number to be interpreted as a string for example, if the key has to be a string. This type enforcing is not useful for all types and all formats. Xml for example only has string values. Finally, the program will return an error if the value cannot be converted to the given type. For example `Hello` cannot be converted as an Integer, nor a Real. Here is the syntax for each type:

#### String
`/value/`<br>
Example: `scout set "path=/valueToConvertToString/"`<br>
Useful for Plist and Json

#### Boolean
`?value?`<br>
 Example: `scout add "path=?valueToConvertToBoolean?"`<br>
 Useful for Plist and Json<br>
 Available **recognised boolean strings**: "y", "yes", "Y", "Yes", "YES", "t", "true", "T", "True", "TRUE", "n", "no", "N", "No", "NO", "f", "false", "F", "False", "FALSE"
 
#### Real
`~value~`<br>
Example: `scout add "path=~valueToConvertToReal~"`<br>
Useful for Plist

#### Integer
`<value>`<br>
Example: `scout set "path=<valueToConvertToInteger>"`<br>
Useful for Plist

## Export
You can write the content of the data inside a new file using the `--output | -o` option. The `--modify | -m` option act as an input/output option to read and write in the same file.

### Export CSV
You can output an array or a dictionary of arrays as CSV, with the default separator ';' or a custom one.

#### Export an array
```bash
scout read -i People.json "people.Suzanne.movies" --csv
```
will output

```
awards;title
Best speech for a silent movie;Tomorrow is so far
Best title;Yesterday will never go
NULL;What about today?
````
#### Export a dictionary of arrays
In this case, the first element of each line is the name of the key associated to the array.

```bash
scout read -i People.json "people.#Tom|Robert#.hobbies" --csv
```

will output
```bash
Tom_hobbies;cooking;guitar
Robert_hobbies;video games;party;tennis
```