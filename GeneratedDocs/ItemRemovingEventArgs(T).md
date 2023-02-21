[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ItemRemovingEventArgs(T).md)
 
# ItemRemovingEventArgs&lt;T&gt; `class`

## Description
Event arguments for an ItemRemoving event. This is used for when an item is about to be removed.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.ItemRemovingEventArgs_1[[ItemRemovingEventArgs< T >]]

  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`Cancel`](#cancel)<br>Get or set if the removal of this item should be cancelled. If true, the item will not be removed. | `get, set` |
| `T` | [`Item`](#item)<br>The item being removed. | `get` |

## Details
### Summary
Event arguments for an ItemRemoving event. This is used for when an item is about to be removed.

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | Represents the type of item being removed. |  |

### Constructors
#### ItemRemovingEventArgs
```csharp
public ItemRemovingEventArgs(T item)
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
The item being removed.

#### Cancel
```csharp
public bool Cancel { get; set; }
```
##### Summary
Get or set if the removal of this item should be cancelled. If true, the item will not be removed.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
