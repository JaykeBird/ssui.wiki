[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.CommandKeyAction.md)
 
# CommandKeyAction `class`

## Description
A key action that executes a command when activated.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.KeyboardShortcuts
  SolidShineUi.KeyboardShortcuts.CommandKeyAction[[CommandKeyAction]]
  SolidShineUi.KeyboardShortcuts.IKeyAction[[IKeyAction]]
  class SolidShineUi.KeyboardShortcuts.IKeyAction interfaceStyle;
  end
  subgraph System.Windows.Input
System.Windows.Input.ICommandSource[[ICommandSource]]
  end
SolidShineUi.KeyboardShortcuts.IKeyAction --> SolidShineUi.KeyboardShortcuts.CommandKeyAction
System.Windows.Input.ICommandSource --> SolidShineUi.KeyboardShortcuts.CommandKeyAction
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `ICommand` | [`Command`](#command)<br>Get the command that will be executed when this key action is activated. | `get` |
| `object` | [`CommandParameter`](#commandparameter)<br>Get the command parameter associated with this key action. When the command is executed, this parameter is also supplied. Note: this can be null. | `get` |
| `IInputElement` | [`CommandTarget`](#commandtarget)<br>Get the command target to associated with this key action. When the command is executed, it will be executed in relation to this target. Note: this can be null. | `get` |
| `string` | [`ID`](#id)<br>Get or set the unique ID associated with this key action. | `get, set` |
| `UIElement` | [`SourceElement`](#sourceelement)<br>Gets the UI element that this action is related to, if any. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Execute`](#execute)()<br>Activate this key action. |

## Details
### Summary
A key action that executes a command when activated.

### Inheritance
 - [
`IKeyAction`
](./GeneratedDocs/KeyboardShortcuts.IKeyAction)
 - `ICommandSource`

### Constructors
#### CommandKeyAction [1/2]
```csharp
public CommandKeyAction(ICommand command, object commandParameter, IInputElement commandTarget, string methodId, UIElement sourceItem)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ICommand` | command | The command to execute when this key action is activated. |
| `object` | commandParameter | The parameter to supply with this command. Set to null to not set a parameter. |
| `IInputElement` | commandTarget | The target of the command. Set to null to not set a target. |
| `string` | methodId | The unique ID to associate with this key action. |
| `UIElement` | sourceItem | The UI element, if any, associated with this command. For example, it could be a menu item or button that would alternatively execute this command. |

##### Summary
Create a CommandKeyAction.

#### CommandKeyAction [2/2]
```csharp
public CommandKeyAction(ICommand command, string methodId, UIElement sourceItem)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ICommand` | command | The command to execute when this key action is activated. |
| `string` | methodId | The unique ID to associate with this key action. |
| `UIElement` | sourceItem | The UI element, if any, associated with this command. For example, it could be a menu item or button that would alternatively execute this command. |

##### Summary
Create a CommandKeyAction.

### Methods
#### Execute
```csharp
public virtual void Execute()
```
##### Summary
Activate this key action.

### Properties
#### SourceElement
```csharp
public virtual UIElement SourceElement { get; }
```
##### Summary
Gets the UI element that this action is related to, if any.

#### CommandParameter
```csharp
public virtual object CommandParameter { get; }
```
##### Summary
Get the command parameter associated with this key action. When the command is executed, this parameter is also supplied. Note: this can be null.

#### CommandTarget
```csharp
public virtual IInputElement CommandTarget { get; }
```
##### Summary
Get the command target to associated with this key action. When the command is executed, it will be executed in relation to this target. Note: this can be null.

#### ID
```csharp
public virtual string ID { get; set; }
```
##### Summary
Get or set the unique ID associated with this key action.

#### Command
```csharp
public virtual ICommand Command { get; }
```
##### Summary
Get the command that will be executed when this key action is activated.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
