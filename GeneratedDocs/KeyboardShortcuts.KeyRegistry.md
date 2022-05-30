KeyRegistry
===========

```
SolidShineUi.KeyboardShortcuts.KeyRegistry
```

A class to hold and handle keyboard shortcuts, and determine which shortcut to use based upon key presses.


## Properties

### RegisteredShortcuts


A read-only list of all keyboard shortcuts registed in this registry. Use the RegisteryKeyShortcut and UnregisterKeyShortcut methods to add or remove shortcuts.


## Methods

### GetActionForKey(SolidShineUi.KeyboardShortcuts.KeyboardCombination,System.Windows.Input.Key)


Get the IKeyAction associated with a certain keyboard shortcut.

**Parameters:**

_key_: The key for this shortcut.

_combination_: The combination of modifier keys to have pressed for this shortcut.


### GetActionForKey(System.Windows.Input.Key,System.Boolean,System.Boolean,System.Boolean)


Get the IKeyAction associated with a certain keyboard shortcut.

**Parameters:**

_key_: The key for this shortcut.

_shift_: Set if the Shift key is part of this shortcut.

_alt_: Set if the Alt key is part of this shortcut.

_ctrl_: Set if the Ctrl key is part of this shortcut.


### GetShortcutsForMethod(System.String)


Get a list of keyboard shortcuts registered to a certain method.

**Parameter:**
_methodId_: The name of the method. If you used *M:SolidShineUi.KeyboardShortcuts.RoutedEventKeyAction.CreateListFromMenu(SolidShineUi.Menu)* to fill from a menu, the name will be the name of the MenuItem itself.

**Parameters:**

_methodId_: The name of the method. If you used *M:SolidShineUi.KeyboardShortcuts.RoutedEventKeyAction.CreateListFromMenu(SolidShineUi.Menu)* to fill from a menu, the name will be the name of the MenuItem itself.


### RegisterKeyShortcut(SolidShineUi.KeyboardShortcuts.KeyboardCombination,System.Windows.Input.Key,SolidShineUi.KeyboardShortcuts.IKeyAction)


Register a keyboard shortcut with the registry.

**Parameters:**

_combination_: The combination of modifier keys to press for this shortcut.

_key_: The specific key that activates this keyboard shortcut.

_action_: The action to perform when the keyboard shortcut is pressed.


### RegisterKeyShortcut(SolidShineUi.KeyboardShortcuts.KeyboardShortcut)


Register a keyboard shortcut with the registry.

**Parameter:**
_kc_: The keyboard shortcut to register.

**Parameters:**

_kc_: The keyboard shortcut to register.


### UnregisterKeyShortcut(SolidShineUi.KeyboardShortcuts.KeyboardCombination,System.Windows.Input.Key)


Unregister (remove) a shortcut from this registry.

**Parameters:**

_combination_: The combination of modifier keys to be pressed for this shortcut.

_key_: The key to press to activate this shortcut.


### UnregisterKeyShortcut(SolidShineUi.KeyboardShortcuts.KeyboardShortcut)


Unregister (remove) a shortcut from this registry.

**Parameter:**
_ks_: The keyboard shortcut to unregister.

**Parameters:**

_ks_: The keyboard shortcut to unregister.


**Remarks:**
This overload of this method looks for a specific keyboard shortcut instance that is currently in the registry.
To remove based upon the keys being pressed, use the other overload instead (*M:SolidShineUi.KeyboardShortcuts.KeyRegistry.UnregisterKeyShortcut(SolidShineUi.KeyboardShortcuts.KeyboardCombination,System.Windows.Input.Key)*).

