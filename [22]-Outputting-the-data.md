When reading or modifying data, you can choose to output it using several options.

## Exporting as the same format
### Command line
The `read` command already output the value, but to see the modified data with the other commands, specify the `v|--verbose` flag

## Prevent highlighting
### Command line
To prevent the highlighting of the data, specify the `--no-color` or `--nc` flag

## Export the CSV (2.0.0 alpha 01)
You can export arrays or dictionaries of arrays as CSV, using the default separator ';' or the default one. The separator is then escaped in the values by enclosing them with double quotes when necessary.

### Command line
When outputting the data, use the `--csv` flag to get the data into CSV with the default ';' separator, and the `--csp-sep` option to specify a custom separator.

### Swift package
Use the `exportCSV()` or `exportCSV(separator:)` function of the path explorer.

## Folding (2.0.0 alpha 01)
You can fold dictionaries and arrays at a certain depth level to make the data more readable. This operation changes the data so it has to be used only when working on the data, not for exporting.

### Command line
Use the `-l|--level` option to specify a level at which the dictionaries and arrays are folded.

### Swift package
Use the `fold(upTo:)` function of the path explorer to replace the content of dictionaries and arrays at the given level by a "\~\~SCOUT_FOLDED\~\~" value. This is then replaced by 3 dots "..." when accessing to the path explorer description or when using its `exportString()` function.