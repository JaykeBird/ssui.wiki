[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ItemAddingEventArgs(T).md)
 
# ItemAddingEventArgs&lt;T&gt; `class`

## Description
Event arguments for an ItemAdding event. This is used for when an item is about to be added.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.ItemAddingEventArgs_1[[ItemAddingEventArgs< T >]]

  end
  subgraph System
System.EventArgs[[EventArgs]]
  end
System.EventArgs --> SolidShineUi.ItemAddingEventArgs_1
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`Cancel`](#cancel)<br>Get or set if the addition of this item should be cancelled. If true, the item will not be added. | `get, set` |
| `T` | [`Item`](#item)<br>The item being added. | `get` |

## Details
### Summary
Event arguments for an ItemAdding event. This is used for when an item is about to be added.

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | Represents the type of item being added. |  |

### Inheritance
 - `EventArgs`

### Constructors
#### ItemAddingEventArgs
```csharp
public ItemAddingEventArgs(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

### Properties
#### Item
```csharp
public T Item { get; }
```
##### Summary
The item being added.

#### Cancel
```csharp
public bool Cancel { get; set; }
```
##### Summary
Get or set if the addition of this item should be cancelled. If true, the item will not be added.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
