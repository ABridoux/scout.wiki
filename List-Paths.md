This command allows to list all the paths in the data. It can be useful to iterate over the values in a shell script and then play with the `read`, `set`, `delete` and `add` commands.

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

## Basics
Use the option `-i|--input` to specify a file as input. Otherwise Scout can read the input stream.

❖ List all the paths in the file People.json.
<details>
<summary>Output</summary>

```
Robert
Robert.age
Robert.height
Robert.hobbies
Robert.hobbies[0]
Robert.hobbies[1]
Robert.hobbies[2]
Robert.running_records
Robert.running_records[0]
Robert.running_records[0][0]
Robert.running_records[0][1]
Robert.running_records[0][2]
Robert.running_records[0][3]
Robert.running_records[1]
Robert.running_records[1][0]
Robert.running_records[1][1]
Robert.running_records[1][2]
Suzanne
Suzanne.job
Suzanne.movies
Suzanne.movies[0]
Suzanne.movies[0].awards
Suzanne.movies[0].title
Suzanne.movies[1]
Suzanne.movies[1].awards
Suzanne.movies[1].title
Suzanne.movies[2]
Suzanne.movies[2].title
Tom
Tom.age
Tom.height
Tom.hobbies
Tom.hobbies[0]
Tom.hobbies[1]
```

</details>

## Target Single or Group Values
When listing paths, it's possible to target only single values (e.g. string, number...), group values (e.g. array, dictionary) or both. The default target is both single and group.

❖ List all the paths leading to single values in the file People.xml.
```bash
scout paths -i People.xml -f xml --single
```
<details>
<summary>Output</summary>

```
Robert.age
Robert.height
Robert.hobbies[0]
Robert.hobbies[1]
Robert.hobbies[2]
Robert.running_records[0][0]
Robert.running_records[0][1]
Robert.running_records[0][2]
Robert.running_records[0][3]
Robert.running_records[1][0]
Robert.running_records[1][1]
Robert.running_records[1][2]
Suzanne.job
Suzanne.movies[0].awards
Suzanne.movies[0].title
Suzanne.movies[1].awards
Suzanne.movies[1].title
Suzanne.movies[2].title
Tom.age
Tom.height
Tom.hobbies[0]
Tom.hobbies[1]
```

</details>

❖ List all the paths leading to group values in the file People.xml.
```bash
scout paths -i People.xml -f xml --group
```
<details>
<summary>Output</summary>

```
Robert
Robert.hobbies
Robert.running_records
Robert.running_records[0]
Robert.running_records[1]
Suzanne
Suzanne.movies
Suzanne.movies[0]
Suzanne.movies[1]
Suzanne.movies[2]
Tom
Tom.hobbies
```
</details>

## Initial Path
Optionally provide a path from which the paths should be listed. Special elements like array slices or dictionary keys filters are supported.

❖ List all the paths in the file People.yml in Robert dictionary.

```bash
scout paths "Robert" -i People.yml -f yaml
```

<details>
<summary>Output</summary>

```
Robert.age
Robert.height
Robert.hobbies
Robert.hobbies[0]
Robert.hobbies[1]
Robert.hobbies[2]
Robert.running_records
Robert.running_records[0]
Robert.running_records[0][0]
Robert.running_records[0][1]
Robert.running_records[0][2]
Robert.running_records[0][3]
Robert.running_records[1]
Robert.running_records[1][0]
Robert.running_records[1][1]
Robert.running_records[1][2]
```

</details>

❖ List all the paths in the file People.yml in Robert and Tom dictionary.
```bash
scout paths -i People.yml -f yaml "#Robert|Tom#"
```

<details>
<summary>Output</summary>

```
Robert
Robert.age
Robert.height
Robert.hobbies
Robert.hobbies[0]
Robert.hobbies[1]
Robert.hobbies[2]
Robert.running_records
Robert.running_records[0]
Robert.running_records[0][0]
Robert.running_records[0][1]
Robert.running_records[0][2]
Robert.running_records[0][3]
Robert.running_records[1]
Robert.running_records[1][0]
Robert.running_records[1][1]
Robert.running_records[1][2]
Tom
Tom.age
Tom.height
Tom.hobbies
Tom.hobbies[0]
Tom.hobbies[1]
```
</details>

❖ List all the paths leading to Suzanne's movies titles in the file People.yml.
```bash
scout paths -i People.yml -f yaml "Suzanne.movies[:].title"
```

<details>
<summary>Output</summary>

```
Suzanne.movies[0].title
Suzanne.movies[1].title
Suzanne.movies[2].title
```
</details>

## Filter Keys
It's possible to provide a regular expression to filter the paths final key. Only the paths whose final value is validated by the regular expression will be retrieved.

❖ List all the paths leading to a key "hobbies" in the file People.json.
```bash
scout paths -i People.json -f json -k "hobbies"
```

<details>
<summary>Output</summary>

```
Robert.hobbies
Robert.hobbies[0]
Robert.hobbies[1]
Robert.hobbies[2]
Tom.hobbies
Tom.hobbies[0]
Tom.hobbies[1]
```
</details>

❖ List all the paths leading to a key starting with "h" in the file People.json.
```bash
scout paths -i People.json -f json -k "h.*"
```

<details>
<summary>Output</summary>

```
Robert.height
Robert.hobbies
Robert.hobbies[0]
Robert.hobbies[1]
Robert.hobbies[2]
Tom.height
Tom.hobbies
Tom.hobbies[0]
Tom.hobbies[1]
```
</details>

## Filter Values
The values can be filtered with one ore more predicates. When such a filter is speicified, only the single values are targeted.
A path whose value is validated by one of the provided predicates is retrieved.
A predicate will contain the variable 'value' that will be replaced to evaluate each value.

❖ List the paths whose value is below 70.
```bash
scout paths -i People.plist -f plist -v "value < 70"
```

<details>
<summary>Output</summary>

```
Robert.age
Robert.running_records[0][0]
Robert.running_records[0][1]
Robert.running_records[0][2]
Robert.running_records[0][3]
Robert.running_records[1][0]
Robert.running_records[1][1]
Robert.running_records[1][2]
Tom.age
```
</details>

❖ List the paths whose value is greater than or equal to 20 and lesser than 70.
```bash
scout paths -i People.plist -f plist -v "value >= 20 && value < 70"
```

<details>
<summary>Output</summary>

```
Robert.age
Tom.age
```
</details>

❖ List the paths whose value starts with "guit" (case sensitive).
```bash
scout paths -i People.json -f json -v "value hasPrefix 'guit'"
```

<details>
<summary>Output</summary>

```
Tom.hobbies[1]
```
</details>

## Mixing Up
Tom.hobbies[1]

❖ List paths leading to Robert hobbies that contain the word "game".
```bash
scout paths -i People.yml -f yaml "Robert.hobbies" -v "value contains 'games'"
```

<details>
<summary>Output</summary>

```
Robert.hobbies[0]
```
</details>

❖ List paths leading to Robert or Tom hobbies array (group values).
```bash
scout paths -i People.yml -f yaml "#Tom|Robert#" -k "ho.*" --group
```

<details>
<summary>Output</summary>

```
Robert.hobbies
Tom.hobbies
```
</details>

❖ List paths leading to Suzanne's movies titles that contains the word "today".
```bash
scout paths -i People.json -f json "Suzanne.movies[:].title" -v "value contains 'today'"
```

<details>
<summary>Output</summary>

```
Suzanne.movies[2].title
```
</details>
