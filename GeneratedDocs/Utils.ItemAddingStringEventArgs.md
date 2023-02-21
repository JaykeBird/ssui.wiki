[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.ItemAddingStringEventArgs.md)
 
# ItemAddingStringEventArgs `class`

## Description
The event arguments for the ItemAdding event of the LimitableStringCollection.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.Utils
  SolidShineUi.Utils.ItemAddingStringEventArgs[[ItemAddingStringEventArgs]]
  end
  subgraph System
System.EventArgs[[EventArgs]]
  end
System.EventArgs --> SolidShineUi.Utils.ItemAddingStringEventArgs
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`Cancel`](#cancel)<br>Get or set whether the addition of this item should be cancelled. By default, this is set to `false` , as in "do not cancel". | `get, set` |
| `string` | [`Item`](#item)<br>Get the item about to be added. | `get` |

## Details
### Summary
The event arguments for the ItemAdding event of the LimitableStringCollection.

### Inheritance
 - `EventArgs`

### Constructors
#### ItemAddingStringEventArgs
```csharp
public ItemAddingStringEventArgs(string item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | item | The item about to be added. |

##### Summary
Create an ItemAddingStringEventArgs.

### Properties
#### Item
```csharp
public string Item { get; }
```
##### Summary
Get the item about to be added.

#### Cancel
```csharp
public bool Cancel { get; set; }
```
##### Summary
Get or set whether the addition of this item should be cancelled. By default, this is set to `false` , as in "do not cancel".

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
