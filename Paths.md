A path is provided to scout for any operation. It is composed of path elements in a specific order, which are exposed below.

| Name | Role | Representation | Example |
| ---- | ---- | -------------- | :-----: |
| Key | Subscripts a dictionary | A dot followed by the key name. | `.key` |
| Literal Key | A key with dots | A key with dots enclosed by brackets. | `.(key.with.dots)` |
| Index | Subscripts an array | An integer enclosed by square brackets. | `[2]` |
| Count | Get a dictionary or an array count | The sharp sign enclosed by square brackets. | `[#]`|
| Keys List | Get a dictionary key names in a list | The sharp sign enclosed by curl brackets. | `{#}`|
| Array Slice | Slice an array between specified bounds | Two integers separated by a double points character and enclosed by square brackets. A negative value targets an element starting from the end. | `[1:2]`, `[:1]`, `[:-2]`|
| Dictionary Keys Filter | Filter the keys of a dictionary with a regular expression | A regular expression enclosed by sharp signs and preceded by a dot. | `.#.*#`|