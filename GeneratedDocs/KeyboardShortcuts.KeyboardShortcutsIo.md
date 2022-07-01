[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.KeyboardShortcutsIo.md)
 
KeyboardShortcutsIo
===================

```
SolidShineUi.KeyboardShortcuts.KeyboardShortcutsIo
```

A helper class to save or load keyboard shortcuts into files.


## Methods

### LoadFromFile(string, SolidShineUi.KeyboardShortcuts.KeyActionList)


Load a list of keyboard shortcuts from a file. The list of available actions is also needed to map the shortcuts to these actions.

**Parameters:**

_file_: The file to load from.

_list_: A list of actions available to be accessed via keyboard shortcuts.


**Exception:**
_System.IO.FileNotFoundException_: Thrown if the file does not exist.

**Remarks:**
If there is a shortcut in this file that reference an action ID that isn't on the _list_, then that shortcut is skipped.

### WriteToFile(SolidShineUi.KeyboardShortcuts.KeyRegistry, string)


Write a list of keyboard shortcuts to a file.

**Parameters:**

_registry_: They keyboard shortcut registry to read from.

_file_: The file to write to.


