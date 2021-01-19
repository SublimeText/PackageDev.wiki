## Creating a Sublime Text Theme

1. Command Palette: <kbd>PackageDev: New Theme</kbd>
1. Edit the file to your liking
1. Save it within a package or somewhere else


## Completions

Static and dynamic completions are provided for:

- all keys, e.g. `opacity` and `rules`,
- element class names and attributes
- variable names
    - in definitions, when extending or in a user override
    - for usage
- theme paths for the `extends` key

![GIF with many completions](images/theme_completions.gif)

![Image with variable definition completions](images/theme-variable_definitions.png)

## Snippets

In addition to the <kbd>e</kbd> snippet for a rule entry,
there are snippets for texture and interpolation mappings.
You can access them with the triggers
<kbd>interpolation</kbd> and <kbd>texture</kbd> respectively.
