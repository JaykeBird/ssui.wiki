[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/SelectableCollectionView(T).md)
 
# SelectableCollectionView&lt;T&gt; `class`

## Description
A type of CollectionView that operates as a SelectableCollection. This can be used as a SelectPanel's ItemsSource if `T` derives from SelectableUserControl.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.SelectableCollectionView_1[[SelectableCollectionView< T >]]

  SolidShineUi.ISelectableCollectionSource_1[[ISelectableCollectionSource< T >]]
  class SolidShineUi.ISelectableCollectionSource_1 interfaceStyle;

  end
  subgraph System.Collections.Generic
System.Collections.Generic.IEnumerable_1[[IEnumerable]]
  end
  subgraph System.Collections
System.Collections.IEnumerable[[IEnumerable]]
  end
  subgraph System.Windows.Data
System.Windows.Data.ListCollectionView[[ListCollectionView]]
  end
SolidShineUi.ISelectableCollectionSource_1 --> SolidShineUi.SelectableCollectionView_1
System.Collections.Generic.IEnumerable_1 --> SolidShineUi.SelectableCollectionView_1
System.Collections.IEnumerable --> SolidShineUi.SelectableCollectionView_1
System.Windows.Data.ListCollectionView --> SolidShineUi.SelectableCollectionView_1
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`CanSelectMultiple`](#canselectmultiple)<br>Get if multiple items can be selected at once. This property cannot be changed or set to; trying to call the setter will raise a NotSupportedException . | `get, set` |
| `T` | [`Item`](#item) | `get` |
| `ReadOnlyCollection`&lt;`T`&gt; | [`SelectedItems`](#selecteditems)<br>Get a list of currently selected items. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`AddToSelection`](#addtoselection)(`T` item) |
| `void` | [`ClearSelection`](#clearselection)()<br>Clear the list of selected items. Nothing will be selected. |
| `bool` | [`Contains`](#contains)(`T` item) |
| `void` | [`Deselect`](#deselect)(`T` item) |
| `int` | [`IndexOf`](#indexof)(`T` item) |
| `bool` | [`IsSelected`](#isselected)(`T` item) |
| `void` | [`Remove`](#remove)(`T` item) |
| `void` | [`Select`](#select)(`T` item) |
| `void` | [`SelectAll`](#selectall)()<br>Select all items in the base collection. |
| `void` | [`SelectRange`](#selectrange)(`IEnumerable`&lt;`T`&gt; items) |

## Details
### Summary
A type of CollectionView that operates as a SelectableCollection. This can be used as a SelectPanel's ItemsSource if `T` derives from SelectableUserControl.

### Generic types
| Type | Description | Constraints |
| --- | --- | --- |
| `T` | The type of items in the collection. |  |

### Inheritance
 - [`ISelectableCollectionSource`](./GeneratedDocs/ISelectableCollectionSourceT)&lt;`T`&gt;
 - `IEnumerable`&lt;`T`&gt;
 - `IEnumerable`
 - `ListCollectionView`

### Constructors
#### SelectableCollectionView [1/2]
```csharp
public SelectableCollectionView(List<T> collection)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `List`&lt;`T`&gt; | collection |   |

#### SelectableCollectionView [2/2]
```csharp
public SelectableCollectionView(IList collection)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IList` | collection | The collection that is represented in this view. |

##### Summary
Create a SelectableCollectionView, that represents a view of the specified list.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException | Thrown if collection is not a generic IList of type `T` ( `IList<T>` ). |

### Methods
#### AddToSelection
```csharp
public virtual void AddToSelection(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

#### Select
```csharp
public virtual void Select(T item)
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

#### SelectAll
```csharp
public virtual void SelectAll()
```
##### Summary
Select all items in the base collection.

#### ClearSelection
```csharp
public virtual void ClearSelection()
```
##### Summary
Clear the list of selected items. Nothing will be selected.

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

#### IndexOf
```csharp
public int IndexOf(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

#### Contains
```csharp
public bool Contains(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

#### Remove
```csharp
public void Remove(T item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `T` | item |   |

### Properties
#### SelectedItems
```csharp
public virtual ReadOnlyCollection<T> SelectedItems { get; }
```
##### Summary
Get a list of currently selected items.

#### CanSelectMultiple
```csharp
public virtual bool CanSelectMultiple { get; set; }
```
##### Summary
Get if multiple items can be selected at once. This property cannot be changed or set to; trying to call the setter will raise a NotSupportedException .

##### Exceptions
| Name | Description |
| --- | --- |
| NotSupportedException | Raised if the setter for this property is called. This property is implemented as read-only here. |

#### Item
```csharp
public T Item { get; }
```

### Events
#### SelectionChanged
```csharp
public event SelectionChangedEventHandler SelectionChanged
```
##### Summary
Raised when the list of selected items is changed.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
