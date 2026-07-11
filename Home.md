# PackageDev - The Sublime Text Meta Package

PackageDev provides syntax highlighting
and other helpful utility for Sublime Text resource files.

Resource files are ways of configuring the Sublime Text text editor
to various extends,
including but not limited to
custom syntax definitions,
context menus (and the main menu),
key bindings.

Thus, this package is ideal for package developers,
but even normal users of Sublime Text
who want to configure it to their liking
should find it very useful.


## Installation

Install the package using [Package Control][].
The package's name is <kbd>PackageDev</kbd>.

The current version of PackageDev targets recent builds of Sublime Text.
Older unmaintaned versions are available back until Sublime Text 2, however.

[Package Control]: https://packages.sublimetext.com//


## Getting Started

Syntax highlighting for various resource files
is available immediately.

Various commands,
for example creating a new resource,
are made available
through the command palette (<kbd>Primary+Shift+P</kbd>)
with the "PackageDev:" prefix
and in the main menu under *Tools → Packages → Package Development*,

*Note*:
The <kbd>Primary</kbd> key refers to
<kbd>Ctrl</kbd> on Windows and Linux
and <kbd>Command</kbd> (<kbd>⌘</kbd>) on macOS.


## Completions

JSON resource files have completions
for each of their expected keys.
They are completed both within the key string
and in the bare mapping.
An example for build systems can be found below:

![Image with completions popup](images/example-completions.png)
![Image with inserted completion](images/example-completed.png)

TextMate Preferences files also have completions,
e.g. like so:

![Image with tmpref completions](images/tmprefs-completions.png)
![Image with inserted tmpref completion](images/tmprefs-completed.png)


## Snippets

### General

Most JSON resource files
have a snippet or two for sequence entries.
They can be triggered
with <kbd>e</kbd> or <kbd>ee</kbd> (longer version).

### Menu Snippets

- <kbd>ec</kbd> and <kbd>eec</kbd> - Menu entry with the `children` key (over multiple lines)

### Snippet Snippets

- <kbd>snippet</kbd> - Base skeleton for a snippet file

### Property Lists

- <kbd>plist</kbd> - Base skeleton for a Property List


## What's Next?

Additional feature descriptions
can be found in the sidebar.

Resource files that don't have more than
a syntax definition,
snippets,
completions
and a command to create them
do not get their own page.

To create an entirely new package
with resource files,
continue with [Creating a Package](Creating-a-Package).
