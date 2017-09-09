You can create a package
with the <kbd>PackageDev: Create Package</kbd> command.
It will:

1. Ask you for the package's name.
1. Check for name collisions with other installed packages.
1. Create a new folder for the package if it doesn't exist.
1. Open a new ST window with that folder.
1. Prompt for a resource file to be created.

See the [Unofficial Documentation][undocs-packages]
for explanations on what a package is

[undocs-packages]: http://docs.sublimetext.info/en/latest/extensibility/packages.html


## Creating Resource Files

As explained in [Home](Home),
resource files are files interfacing with Sublime Text
to configure it.
Detailed explanations on how they work
can be found in the official and unofficial documentations
and won't be discussed further.

To create a resource file,
open the Command Palette
and search for <kbd>PackageDev: New</kbd>.

![Image with command palette entries](images/new-resource-file-palette.png)


## Snippets

Most resource files
will have a few completions for the expected keys
and a snippet or two for sequence entries.
The snippets can be triggered with `e` or `ee`.

Some have extra snippets,
like `ctx` in key bindings
and `sep` for menus.
