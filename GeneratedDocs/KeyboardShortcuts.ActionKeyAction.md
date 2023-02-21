[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.ActionKeyAction.md)
 
# ActionKeyAction `class`

## Description
A key action that executes an Action delegate when activated.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.KeyboardShortcuts
  SolidShineUi.KeyboardShortcuts.ActionKeyAction[[ActionKeyAction]]
  SolidShineUi.KeyboardShortcuts.IKeyAction[[IKeyAction]]
  class SolidShineUi.KeyboardShortcuts.IKeyAction interfaceStyle;
  end
SolidShineUi.KeyboardShortcuts.IKeyAction --> SolidShineUi.KeyboardShortcuts.ActionKeyAction
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`ID`](#id)<br>Get or set the unique ID associated with this key action. | `get, set` |
| `UIElement` | [`SourceElement`](#sourceelement)<br>Gets the UI element that this action is related to, if any. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Execute`](#execute)()<br>Activate this key action. |

## Details
### Summary
A key action that executes an Action delegate when activated.

### Inheritance
 - [
`IKeyAction`
](./GeneratedDocs/KeyboardShortcuts.IKeyAction)

### Constructors
#### ActionKeyAction
```csharp
public ActionKeyAction(Action action, string methodId, UIElement sourceElement)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Action` | action | The action to execute when this key action is activated. |
| `string` | methodId | The unique ID of this key action. |
| `UIElement` | sourceElement | The UI element, if any, this action is related to. For example, it could be a menu item or button that would alternatively trigger this action. |

##### Summary
Create a new ActionKeyAction.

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

#### ID
```csharp
public virtual string ID { get; set; }
```
##### Summary
Get or set the unique ID associated with this key action.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
