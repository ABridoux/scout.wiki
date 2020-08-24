- The [Playground](https://github.com/ABridoux/scout/tree/2.0.0_alpha01/Playground) is updated with new examples
- The [wiki](https://github.com/ABridoux/scout/wiki) is updated and has a new ”Outputting the data” page
- Noticing a bug or having an improvement in mind? [Open an issue](https://github.com/ABridoux/scout/issues/new/choose).

## Array slicing
*read* or *delete* commands.
- [ ] Positive range like `[1:10]`, `[1:]` and `[:10:]`
- [ ] Negative range like `[-5:-3]`, `[-5:]`. It is not possible yet to use a negative index up to the last nth element like `[:-2]`. This should be added in the next release.

##  Dictionary filtering
*read* or *delete* commands.
- [ ] Filtering keys with a regular expression.
- [ ] Filtering keys containing sharp signs ‘#' using the '\#' syntax.

## Mixing array slicing and dictionary filtering
*read* or *delete* commands.
- [ ] Specify several array slicing and dictionary filtering elements in a single path

## Folding
- [ ] Fold arrays and dictionaries at different levels

## Auto-completions
- [ ] Use `scout install-completion-script` to install the completion script. Find more information [here](https://github.com/apple/swift-argument-parser/blob/master/Documentation/07%20Completion%20Scripts.md) if necessary.
- [ ] Test the auto-completion for scout commands

## CSV export
`--csv` flag and `—csv-sep`
- [ ] Export arrays with single values
- [ ] Export arrays of dictionaries
- [ ] Export dictionaries of arrays