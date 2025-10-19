The text printed in the console can be highlighted with scout. If needed, this feature can be deactivated with the flag `--no-color or --nc`.

> [!Note]
> Highlighting deactivation is performed automatically when the program modifies a file with the `-o|--output` or `-m|--modify` options, or when the program output is piped.

## Customize Colors
By editing a Plist file, you can specify custom colors to use when Scout will highlight the output. This file has to be in the folder *~/.scout* and be named *Colors.plist*. So the final path is *~/.scout/Colors.plist*.

### File Format
The *Colors.plist* file should have one section per supported format: currently Json, Plist and Xml.

Here are each format possible keys.

| Format| Keys |
| :---- | :--- |
| JSON | `punctuation`, `keyName`, `keyValue` |
| YAML | `punctuation`, `keyName`, `keyValue` |
| Plist | `tag`, `keyName`, `keyValue`, `header`, `comment` |
| XML | `punctuation`, `openingTag`, `closingTag`, `key`, `header`, `comment` |

> [!Note]
> All sections are optional, as well as their keys.

To understand the keys, you can read [this page](https://github.com/ABridoux/lux/wiki/%5B40%5D-CSS-classes) from the Lux wiki as Scout uses this library to highlight the output.

### Colors
To specify a color, you have to write the integer corresponding to it, as explained on [this website](https://misc.flogisoft.com/bash/tip_colors_and_formatting).

Here is the table as displayed on the website.

<img width="642" height="443" alt="256_colors_fg" src="https://github.com/user-attachments/assets/b4e11589-aa1f-4e0f-bbb6-c20f477c8791" />

### Example
To change the Json key names color to green (color code: 46), here is the Colors.plist file.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>json</key>
  <dict>
    <key>keyName</key>
    <integer>46</integer>
  </dict>
</dict>
</plist>
```

### Presets
You can find presets for some macOS terminal default styles in the [Highlight presets folder](https://github.com/ABridoux/scout/tree/master/Highlight-presets).
