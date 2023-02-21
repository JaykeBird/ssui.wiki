[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/SelectableCollection(T).md)
 
# SelectableCollection&lt;T&gt; `class`

## Description
Represents a dynamic data collection, which provides notifications as items are added or removed, and which items can be marked as "selected".
            This is ideal for scenarios where you're working with a list or collection of objects, and want the ability to only affect any arbitrary subset of these objects.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.SelectableCollection_1[[SelectableCollection< T >]]

  SolidShineUi.ISelectableCollectionSource_1[[ISelectableCollectionSource< T >]]
  class SolidShineUi.ISelectableCollectionSource_1 interfaceStyle;

  end
  subgraph System.Collections.ObjectModel
System.Collections.ObjectModel.ObservableCollection_1[[ObservableCollection]]
  end
SolidShineUi.ISelectableCollectionSource_1 --> SolidShineUi.SelectableCollection_1
System.Collections.ObjectModel.ObservableCollection_1 --> SolidShineUi.SelectableCollection_1
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`CanSelectMultiple`](#canselectmultiple)<br>Get or set if multiple items can be selected in this SelectableCollection. | `get, set` |
| `ReadOnlyCollection`&lt;`T`&gt; | [`SelectedItems`](#selecteditems)<br>A collection of items that are currently selected (if no items are selected, the collection is empty). If `CanSelectMultiple` is false, this collection will only have 0 or 1 items. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`Add`](#add)(`T` item) |
| `void` | [`AddToOrReplaceSelection`](#addtoorreplaceselection)(`T` item) |
| `void` | [`AddToSelection`](#addtoselection)(`T` item) |
| `void` | [`ClearSelection`](#clearselection)()<br>Clear the list of selected items. No items will be selected. |
| `void` | [`Deselect`](#deselect)(`T` item) |
| `void` | [`Insert`](#insert)(`int` index, `T` item) |
| `bool` | [`IsSelected`](#isselected)(`T` item) |
| `bool` | [`Remove`](#remove)(`T` item) |
| `bool` | [`RemoveAt`](#removeat)(`int` index)<br>Remove the item at the specified index of this collection. |
| `bool` | [`RemoveItem`](#removeitem)(`int` index)<br>Remove the item at the specified index of this collection. |
| `void` | [`Select`](#select)(`T` item) |
| `void` | [`SelectAll`](#selectall)()<br>Select all items in the collection. If `CanSelectMultiple` is false, only the first item in the collection is selected. |
| `void` | [`SelectRange`](#selectrange)(`IEnumerable`&lt;`T`&gt; items) |

## Details
### Summary
Represents a dynamic data collection, which provides notifications as items are added or removed, and which items can be marked as "selected".
            This is ideal for scenarios where you're working with a list or collection of objects, and want the ability to only affect any arbitrary subset of these objects.

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | The type of elements in the collection. |  |

### Inheritance
 - [`ISelectableCollectionSource`](./GeneratedDocs/ISelectableCollectionSourceT)&lt;`T`&gt;
 - `ObservableCollection`&lt;`T`&gt;

### Constructors
#### SelectableCollection [1/3]
```csharp
public SelectableCollection()
```
##### Summary
Initializes a new SelectableCollection.

#### SelectableCollection [2/3]
```csharp
public SelectableCollection(IEnumerable<T> collection)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;`T`&gt; | collection |   |

#### SelectableCollection [3/3]
```csharp
public SelectableCollection(IList<T> list)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IList`&lt;`T`&gt; | list |   |

### Methods
#### Add
```csharp
public void Add(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

#### Insert
```csharp
public void Insert(int index, T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | index |   |
| `T` | item |   |

#### Remove
```csharp
public bool Remove(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

#### RemoveAt
```csharp
public bool RemoveAt(int index)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | index | The index of the item to remove. |

##### Summary
Remove the item at the specified index of this collection.

##### Returns
`true` if the item is removed, otherwise `false` . It will be `false` if the removal was cancelled via the ItemRemoving event.

#### RemoveItem
```csharp
public bool RemoveItem(int index)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | index | The index of the item to remove. |

##### Summary
Remove the item at the specified index of this collection.

##### Returns
`true` if the item is removed, otherwise `false` . It will be `false` if the removal was cancelled via the ItemRemoving event.

#### Select
```csharp
public virtual void Select(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

#### AddToSelection
```csharp
public virtual void AddToSelection(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

#### AddToOrReplaceSelection
```csharp
public void AddToOrReplaceSelection(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

#### Deselect
```csharp
public virtual void Deselect(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

#### ClearSelection
```csharp
public virtual void ClearSelection()
```
##### Summary
Clear the list of selected items. No items will be selected.

#### IsSelected
```csharp
public virtual bool IsSelected(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

#### SelectRange
```csharp
public virtual void SelectRange(IEnumerable<T> items)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;`T`&gt; | items |   |

#### SelectAll
```csharp
public virtual void SelectAll()
```
##### Summary
Select all items in the collection. If `CanSelectMultiple` is false, only the first item in the collection is selected.

### Properties
#### SelectedItems
```csharp
public virtual ReadOnlyCollection<T> SelectedItems { get; }
```
##### Summary
A collection of items that are currently selected (if no items are selected, the collection is empty). If `CanSelectMultiple` is false, this collection will only have 0 or 1 items.

##### Remarks
To interact with the collection to add or remove items, use the methods of the SelectableCollection itself, such as Select, AddToSelection, Deselect, and ClearSelection.

#### CanSelectMultiple
```csharp
public virtual bool CanSelectMultiple { get; set; }
```
##### Summary
Get or set if multiple items can be selected in this SelectableCollection.

##### Remarks
If CanSelectMultiple is set to false while there's currently more than 1 item selected, all items except the first are removed from the selection.

### Events
#### ItemRemoving
```csharp
public event ItemRemovingEventHandler ItemRemoving
```
##### Summary
Raised before an item is removed, to give the ability to cancel removing this item.

#### ItemAdding
```csharp
public event ItemAddingEventHandler ItemAdding
```
##### Summary
Raised before an item is added, to give the ability to cancel adding this item.

#### SelectionChanged
```csharp
public event SelectionChangedEventHandler SelectionChanged
```
##### Summary
Raised when the selection is changed in any way, including additions, removals, and the selection being cleared.

### Delegates
#### ItemRemovingEventHandler
```csharp
public delegate void ItemRemovingEventHandler<T>(object sender, ItemRemovingEventArgs<T> e)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | sender |   |
| [`ItemRemovingEventArgs`](./GeneratedDocs/ItemRemovingEventArgsT)&lt;`T`&gt; | e |   |

#### ItemAddingEventHandler
```csharp
public delegate void ItemAddingEventHandler<T>(object sender, ItemAddingEventArgs<T> e)
where T : 
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | sender |   |
| [`ItemAddingEventArgs`](./GeneratedDocs/ItemAddingEventArgsT)&lt;`T`&gt; | e |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
