[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.IKeyAction.md)
 
# IKeyAction `interface`

## Description
The interface which all key actions are based on.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.KeyboardShortcuts
  SolidShineUi.KeyboardShortcuts.IKeyAction[[IKeyAction]]
  class SolidShineUi.KeyboardShortcuts.IKeyAction interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`ID`](#id)<br>Get or set the unique ID associated with this key action. | `get, set` |
| `UIElement` | [`SourceElement`](#sourceelement)<br>Get the UI element associated with the key action's activator, if any. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Execute`](#execute)()<br>Execute this key action. |

## Details
### Summary
The interface which all key actions are based on.

### Methods
#### Execute
```csharp
public void Execute()
```
##### Summary
Execute this key action.

### Properties
#### ID
```csharp
public string ID { get; set; }
```
##### Summary
Get or set the unique ID associated with this key action.

#### SourceElement
```csharp
public UIElement SourceElement { get; }
```
##### Summary
Get the UI element associated with the key action's activator, if any.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
