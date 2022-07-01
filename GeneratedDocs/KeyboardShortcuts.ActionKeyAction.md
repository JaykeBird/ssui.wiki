[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.ActionKeyAction.md)
 
ActionKeyAction
===============

```
SolidShineUi.KeyboardShortcuts.ActionKeyAction
```

A key action that executes an **System.Action** delegate when activated.


## Constructors

### ActionKeyAction(System.Action, string, System.Windows.UIElement)


Create a new ActionKeyAction.

**Parameters:**

_action_: The action to execute when this key action is activated.

_methodId_: The unique ID of this key action.

_sourceElement_: The UI element, if any, this action is related to. For example, it could be a menu item or button that would alternatively trigger this action.


## Properties

### ID


Get or set the unique ID associated with this key action.


### SourceElement


Gets the UI element that this action is related to, if any.


## Methods

### Execute


Activate this key action.

