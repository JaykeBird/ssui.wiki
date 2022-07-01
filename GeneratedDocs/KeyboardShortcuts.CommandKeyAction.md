[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.CommandKeyAction.md)
 
CommandKeyAction
================

```
SolidShineUi.KeyboardShortcuts.CommandKeyAction
```

A key action that executes a command when activated.


## Constructors

### CommandKeyAction(System.Windows.Input.ICommand, object, System.Windows.IInputElement, string, System.Windows.UIElement)


Create a CommandKeyAction.

**Parameters:**

_command_: The command to execute when this key action is activated.

_commandParameter_: The parameter to supply with this command. Set to null to not set a parameter.

_commandTarget_: The target of the command. Set to null to not set a target.

_methodId_: The unique ID to associate with this key action.

_sourceItem_: The UI element, if any, associated with this command. For example, it could be a menu item or button that would alternatively execute this command.


### CommandKeyAction(System.Windows.Input.ICommand, string, System.Windows.UIElement)


Create a CommandKeyAction.

**Parameters:**

_command_: The command to execute when this key action is activated.

_methodId_: The unique ID to associate with this key action.

_sourceItem_: The UI element, if any, associated with this command. For example, it could be a menu item or button that would alternatively execute this command.


## Properties

### Command


Get the command that will be executed when this key action is activated.


### CommandParameter


Get the command parameter associated with this key action. When the command is executed, this parameter is also supplied. Note: this can be null.


### CommandTarget


Get the command target to associated with this key action. When the command is executed, it will be executed in relation to this target. Note: this can be null.


### ID


Get or set the unique ID associated with this key action.


### SourceElement


Gets the UI element that this action is related to, if any.


## Methods

### Execute


Activate this key action.

