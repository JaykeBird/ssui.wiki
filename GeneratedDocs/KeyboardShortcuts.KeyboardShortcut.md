[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.KeyboardShortcut.md)
 
KeyboardShortcut
================

```
SolidShineUi.KeyboardShortcuts.KeyboardShortcut
```

Represents a single keyboard shortcut entry.


## Constructors

### KeyboardShortcut(SolidShineUi.KeyboardShortcuts.KeyboardCombination, System.Windows.Input.Key, SolidShineUi.KeyboardShortcuts.IKeyAction)


Create a keyboard shortcut entry.

**Parameters:**

_combination_: The key combination needed, if any, for activating this shortcut.

_key_: The specific key that corresponds to this shortcut.

_action_: The action to perform when this shortcut is activated.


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


## Methods

### GenerateKeyString


Generate the string to display to the user, so they know which keys to press to activate the shortcut, such as "Ctrl+G" or "F12".

## Fields

### UnmodifiedSafeKeys


Get a list of keys that are safe to use for keyboard shortcuts without having Ctrl or Alt pressed.
Using keys other than these in a program that has text input may end up with conflicts or unintended issues as users try to type.


