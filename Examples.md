Use these commands with the People files in the [Playground](https://github.com/ABridoux/scout/tree/master/Playground). The commands work regardless of the file format you choose with the `-i | --input` option: People.json, People.plist, People.yml or People.xml. The JSON version is provided below.

<details>
<summary>JSON version of the People files</summary>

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

## Read

Output Tom's height: 175
```bash
scout read "Tom.height" -i People.json -f json
```

Output Tom's first hobby: cooking
```bash
scout read "Tom.hobbies[0]" -i People.xml -f xml
```

Output Tom's last hobby: guitar
```bash
scout read "Tom.hobbies[-1]" -i People.xml -f xml
```

Output Suzanne first movie title: Tomorrow is so far
```bash
scout read "Suzanne.movies[0].title" -i People.yml -f yaml
```

Output Suzanne second movie title from the end: "Yesterday will never go"
```bash
scout read "Suzanne.movies[-2].title" -i People.yml -f yaml
```

Output Robert running records second record first value: 9
```bash
scout read "Robert.running_records[1][0]" -i People.json -f json
```

The following:
```bash
scout read "Tom" -i People.json -f json
```
outputs Tom dictionary:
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

### Get Dictionary or Array Count
Get a dictionary or an array count with the `[#]` symbol.

Get people count: 3
```bash
scout read "[#]" -i People.plist
Get Suzanne's movies count: 3

scout read "Suzanne.movies[#]" -i People.xml -f xml