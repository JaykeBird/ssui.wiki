KeyboardShortcut
================

```
SolidShineUi.KeyboardShortcuts.KeyboardShortcut
```

Represents a single keyboard shortcut entry.


## Properties

### Action


The action associated with this keyboard shortcut. When this shortcut is activated, this is the action that will occur.


### Combination


The control key combination needed before activating this shortcut. This shortcut will not activate unless these keys are also held down.


### Key


The specific key that, when pressed, triggers the shortcut.


### KeyString


The string to display to the user, so they know which keys to press to activate the shortcut.


### MethodId


Get or set the ID associated with the action of the keyboard shortcut, which is used for mapping shortcuts to actions (for example while loading or saving files). This should match the ID in the Action property.


### SourceElement


Get or set the element associated with this keyboard shortcut and action (such as a menu item if the action is associated with the command of a menu item). Having an element is not required.


### Handler.KeyRegistry


Get the KeyRegistry used by this KeyboardShortcutHandler. The KeyRegistry contains a list of all the shortcuts registered.


### Handler.Window


Get the window that this KeyboardShortcutHandler is connected to. When keys are pressed in this window, this will activate keyboard shortcuts.


## Methods

### #ctor(SolidShineUi.KeyboardShortcuts.KeyboardCombination,System.Windows.Input.Key,SolidShineUi.KeyboardShortcuts.IKeyAction)


Create a keyboard shortcut entry.

**Parameters:**

_combination_: The key combination needed, if any, for activating this shortcut.

_key_: The specific key that corresponds to this shortcut.

_action_: The action to perform when this shortcut is activated.


### GenerateKeyString


Generate the string to display to the user, so they know which keys to press to activate the shortcut, such as "Ctrl+G" or "F12".

### Handler.#ctor(System.Windows.Window)


Create a KeyboardShortcutHandler and connect it to a window.

**Parameter:**
_w_: The window to connect to this KeyboardShortcutHandler.

**Parameters:**

_w_: The window to connect to this KeyboardShortcutHandler.


### Handler.LoadShortcutsFromFile(System.String,SolidShineUi.KeyboardShortcuts.KeyActionList)


Load in and register keyboard shortcuts from a file. A KeyActionList is needed to map the shortcuts to their actions.

**Parameters:**

_file_: The file to load from.

_methodList_: The list of actions available for keyboard shortcuts, to use for mapping.


**Exception:**
_System.IO.FileNotFoundException_: Thrown if the file cannot be found.

**Remarks:**

If there is a shortcut in the file that references an action not in the _methodList_, that shortcut is skipped.
Also, if a shortcut in the file has the same keyboard combination and key as a shortcut already registed, that shortcut is skipped.


### Handler.LoadShortcutsFromList(System.Collections.Generic.List{})


Load in and register a list of keyboard shortcuts.

**Parameter:**
_ks_: The list of shortcuts to load.

**Parameters:**

_ks_: The list of shortcuts to load.


### Handler.WriteShortcutsToFileAsync(System.String)


Write the currently registered keyboard shortcuts to a file, which can be loaded in later.

**Parameter:**
_file_: 

**Parameters:**

_file_: 


### sIo.LoadFromFile(System.String,SolidShineUi.KeyboardShortcuts.KeyActionList)


Load a list of keyboard shortcuts from a file. The list of available actions is also needed to map the shortcuts to these actions.

**Parameters:**

_file_: The file to load from.

_list_: A list of actions available to be accessed via keyboard shortcuts.


**Exception:**
_System.IO.FileNotFoundException_: Thrown if the file does not exist.

**Remarks:**
If there is a shortcut in this file that reference an action ID that isn't on the _list_, then that shortcut is skipped.

### sIo.WriteToFile(SolidShineUi.KeyboardShortcuts.KeyRegistry,System.String)


Write a list of keyboard shortcuts to a file.

**Parameters:**

_registry_: They keyboard shortcut registry to read from.

_file_: The file to write to.


## Fields

### UnmodifiedSafeKeys


Get a list of keys that are safe to use for keyboard shortcuts without having Ctrl or Alt pressed.
Using keys other than these in a program that has text input may end up with conflicts or unintended issues as users try to type.


