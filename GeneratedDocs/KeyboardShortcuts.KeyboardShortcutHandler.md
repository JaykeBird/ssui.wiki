KeyboardShortcutHandler
=======================

```
SolidShineUi.KeyboardShortcuts.KeyboardShortcutHandler
```

A helper class to manage keyboard shortcut support for a given WPF window. Connect this to a window to easily add and manage keyboard shortcuts.


## Properties

### KeyRegistry


Get the KeyRegistry used by this KeyboardShortcutHandler. The KeyRegistry contains a list of all the shortcuts registered.


### Window


Get the window that this KeyboardShortcutHandler is connected to. When keys are pressed in this window, this will activate keyboard shortcuts.


## Methods

### #ctor(System.Windows.Window)


Create a KeyboardShortcutHandler and connect it to a window.

**Parameter:**
_w_: The window to connect to this KeyboardShortcutHandler.

**Parameters:**

_w_: The window to connect to this KeyboardShortcutHandler.


### LoadShortcutsFromFile(System.String,SolidShineUi.KeyboardShortcuts.KeyActionList)


Load in and register keyboard shortcuts from a file. A KeyActionList is needed to map the shortcuts to their actions.

**Parameters:**

_file_: The file to load from.

_methodList_: The list of actions available for keyboard shortcuts, to use for mapping.


**Exception:**
_System.IO.FileNotFoundException_: Thrown if the file cannot be found.

**Remarks:**

If there is a shortcut in the file that references an action not in the _methodList_, that shortcut is skipped.
Also, if a shortcut in the file has the same keyboard combination and key as a shortcut already registed, that shortcut is skipped.


### LoadShortcutsFromList(System.Collections.Generic.List{SolidShineUi.KeyboardShortcuts.KeyboardShortcut})


Load in and register a list of keyboard shortcuts.

**Parameter:**
_ks_: The list of shortcuts to load.

**Parameters:**

_ks_: The list of shortcuts to load.


### WriteShortcutsToFileAsync(System.String)


Write the currently registered keyboard shortcuts to a file, which can be loaded in later.

**Parameter:**
_file_: 

**Parameters:**

_file_: 


