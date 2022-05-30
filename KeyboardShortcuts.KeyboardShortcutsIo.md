KeyboardShortcutsIo
===================

```
SolidShineUi.KeyboardShortcuts.KeyboardShortcutsIo
```

A helper class to save or load keyboard shortcuts into files.


## Methods

### LoadFromFile(System.String,SolidShineUi.KeyboardShortcuts.KeyActionList)


Load a list of keyboard shortcuts from a file. The list of available actions is also needed to map the shortcuts to these actions.

**Parameters:**
_file_: The file to load from.

_list_: A list of actions available to be accessed via keyboard shortcuts.


**Exceptions:**
_System.IO.FileNotFoundException_: Thrown if the file does not exist.

**Remarks:**
If there is a shortcut in this file that reference an action ID that isn't on the <paramref name="list" />, then that shortcut is skipped.

### WriteToFile(SolidShineUi.KeyboardShortcuts.KeyRegistry,System.String)


Write a list of keyboard shortcuts to a file.

**Parameters:**
_registry_: They keyboard shortcut registry to read from.

_file_: The file to write to.


