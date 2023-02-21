[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/TabItemChangeEventArgs.md)
 
# TabItemChangeEventArgs `class`

## Description
Event arguments for the TabChanged event in TabControl.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.TabItemChangeEventArgs[[TabItemChangeEventArgs]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`TabItem`](./GeneratedDocs/TabItem) | [`TabItem`](#tabitem)<br>The TabItem being changed to. This is the new TabItem being displayed. | `get` |

## Details
### Summary
Event arguments for the TabChanged event in TabControl.

### Constructors
#### TabItemChangeEventArgs
```csharp
public TabItemChangeEventArgs(TabItem t)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`TabItem`](./GeneratedDocs/TabItem) | t | The TabItem being changed to. |

##### Summary
Create a TabItemChangeEventArgs.

### Properties
#### TabItem
```csharp
public TabItem TabItem { get; }
```
##### Summary
The TabItem being changed to. This is the new TabItem being displayed.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
