[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/SelectionChangedEventArgs(T).md)
 
# SelectionChangedEventArgs&lt;T&gt; `class`

## Description
Event arguments for when the current selection of a SelectableCollection is changed.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.SelectionChangedEventArgs_1[[SelectionChangedEventArgs< T >]]

  SolidShineUi.CollectionSelectionChangedEventArgs[[CollectionSelectionChangedEventArgs]]
  end
SolidShineUi.CollectionSelectionChangedEventArgs --> SolidShineUi.SelectionChangedEventArgs_1
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IList`&lt;`T`&gt; | [`AddedItems`](#addeditems)<br>The list of items being added to the selection ("selected"). | `get` |
| `IList`&lt;`T`&gt; | [`RemovedItems`](#removeditems)<br>The list of items being removed from the selection ("deselected"). | `get` |

## Details
### Summary
Event arguments for when the current selection of a SelectableCollection is changed.

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | Represents the type of item in the collection. |  |

### Inheritance
 - [
`CollectionSelectionChangedEventArgs`
](./GeneratedDocs/CollectionSelectionChangedEventArgs)

### Constructors
#### SelectionChangedEventArgs
```csharp
public SelectionChangedEventArgs(IList<T> removedItems, IList<T> addedItems)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IList`&lt;`T`&gt; | removedItems |   |
| `IList`&lt;`T`&gt; | addedItems |   |

### Properties
#### AddedItems
```csharp
public IList<T> AddedItems { get; }
```
##### Summary
The list of items being added to the selection ("selected").

#### RemovedItems
```csharp
public IList<T> RemovedItems { get; }
```
##### Summary
The list of items being removed from the selection ("deselected").

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
