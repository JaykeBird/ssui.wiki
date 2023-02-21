[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/SelectPanel.md)
 
# SelectPanel `class`

## Description
A ListBox-like control that can be used to select and interact with multiple items, with extra functionality and a visual style that matches the rest of the Solid Shine UI controls.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.SelectPanel[[SelectPanel]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.Control[[Control]]
  end
System.Windows.Controls.Control --> SolidShineUi.SelectPanel
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`AllowParentScrolling`](#allowparentscrolling)<br>Set whether the SelectPanel should allow its parent to scroll if the SelectPanel doesn't need to scroll. Note that enabling this may disable any child items from scrolling. | `get, set` |
| `Brush` | [`Background`](#background)<br>Get or set the brush used for the background of this control. | `get, set` |
| `Brush` | [`BorderBrush`](#borderbrush)<br>Get or set the brush used for the border around this control. | `get, set` |
| `Brush` | [`BorderDisabledBrush`](#borderdisabledbrush)<br>Get or set the brush used for the border when this control is disabled. | `get, set` |
| `Thickness` | [`BorderThickness`](#borderthickness)<br>Get or set the thickness of the border around this control. | `get, set` |
| `Brush` | [`ClickBrush`](#clickbrush)<br>Get or set the brush used when an item in this control is being clicked. | `get, set` |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | [`ColorScheme`](#colorscheme)<br>Get or set the color scheme to apply to the control. The color scheme can quickly apply a whole visual style to your control. | `get, set` |
| `CornerRadius` | [`CornerRadius`](#cornerradius)<br>Get or set the corner radius (or radii) to use for the control's border. Setting the corners to 0 means there is no rounding; square corners are used.<br>            Any corners with a higher number will be rounded. | `get, set` |
| `int` | [`Count`](#count)<br>Gets the number of items in this SelectPanel.<br>            Note that this function will be removed in a future version. Please instead use `Items.Count` . | `get` |
| `Brush` | [`DisabledBrush`](#disabledbrush)<br>Get or set the brush used for the background when this control is disabled. | `get, set` |
| `Brush` | [`HighlightBrush`](#highlightbrush)<br>Get or set the brush used when an item in this control is highlighted (i.e. has the mouse over it or has keyboard focus). | `get, set` |
| `ScrollBarVisibility` | [`HorizontalScrollBarVisibility`](#horizontalscrollbarvisibility)<br>Get or set the appearance of the horizontal scroll bar for this control. | `get, set` |
| [`SelectableUserControl`](./GeneratedDocs/SelectableUserControl) | [`Item`](#item) | `get` |
| [`SelectableCollection`](./GeneratedDocs/SelectableCollectionT)&lt;[`SelectableUserControl`](./GeneratedDocs/SelectableUserControl)&gt; | [`Items`](#items)<br>Get or set the list of items in this SelectPanel. This Items property can be used to add items, remove items, and also select items via the Select method. | `get` |
| `IEnumerable`&lt;[`SelectableUserControl`](./GeneratedDocs/SelectableUserControl)&gt; | [`ItemsSource`](#itemssource)<br>Gets or sets a collection used to generate the content of this SelectPanel. | `get, set` |
| `bool` | [`MultiSelect`](#multiselect)<br>Get or set if multiple items can be selected at once. If false, then only 1 item can be selected at a time. | `get, set` |
| `Brush` | [`SelectedBrush`](#selectedbrush)<br>Get or set the brush used when an item in this control is selected. | `get, set` |
| `int` | [`SelectionCount`](#selectioncount)<br>Gets the number of items that are currently selected.<br>            Note that this function will be removed in a future version. Please instead use `Items.SelectedItems.Count` . | `get` |
| `bool` | [`UseLighterBorder`](#uselighterborder)<br>Use a lighter border color when applying color schemes. Note that this does not apply in high-contrast mode,<br>            nor does it apply if you are not using color schemes to set this control's appearance. | `get, set` |
| `ScrollBarVisibility` | [`VerticalScrollBarVisibility`](#verticalscrollbarvisibility)<br>Get or set the appearance of the vertical scroll bar for this control. | `get, set` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`OnColorSchemeChanged`](#oncolorschemechanged)(`DependencyObject` d, `DependencyPropertyChangedEventArgs` e)<br>Perform an action when the ColorScheme property has changed. Primarily used internally. |

#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`AddItem`](#additem)([`SelectableUserControl`](./GeneratedDocs/SelectableUserControl) item)<br>Add an item to this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.Add` . |
| `void` | [`AddItems`](#additems)(`IEnumerable`&lt;[`SelectableUserControl`](./GeneratedDocs/SelectableUserControl)&gt; items) |
| `void` | [`ApplyColorScheme`](#applycolorscheme)([`ColorScheme`](./GeneratedDocs/ColorScheme) cs, `bool` useLighterBorder)<br>Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control. |
| `void` | [`Clear`](#clear)()<br>Clear all items in this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.Clear` . |
| `void` | [`DeselectAll`](#deselectall)()<br>Deselect all items in this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.ClearSelection` . |
| [`SelectableUserControl`](./GeneratedDocs/SelectableUserControl) | [`Get`](#get)(`int` index)<br>Get an item at a specified index in this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items[]` . |
| `IEnumerable`&lt;`T`&gt; | [`GetItemsAsType`](#getitemsastype)() |
| `IEnumerable`&lt;`T`&gt; | [`GetSelectedItemsOfType`](#getselecteditemsoftype)() |
| `int` | [`IndexOf`](#indexof)([`SelectableUserControl`](./GeneratedDocs/SelectableUserControl) item)<br>Get the index of an item in this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.IndexOf` . |
| `void` | [`InsertItem`](#insertitem)(`int` index, [`SelectableUserControl`](./GeneratedDocs/SelectableUserControl) item)<br>Insert an item into this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.Insert` . |
| `void` | [`InsertItems`](#insertitems)(`int` index, `IEnumerable`&lt;[`SelectableUserControl`](./GeneratedDocs/SelectableUserControl)&gt; items) |
| `void` | [`MoveItemDown`](#moveitemdown)(`int` index)<br>Move an item in the SelectPanel down by one position in the list. |
| `void` | [`MoveItemUp`](#moveitemup)(`int` index)<br>Move an item in the SelectPanel up by one position in the list. |
| `void` | [`MoveSelectedItemsDown`](#moveselecteditemsdown)()<br>Move the currently selected items down by one in the list. |
| `void` | [`MoveSelectedItemsUp`](#moveselecteditemsup)()<br>Move the currently selected items up by one in the list. |
| `void` | [`RemoveAt`](#removeat)(`int` index)<br>Remove an item at a specified index from this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.RemoveAt` . |
| `void` | [`RemoveItem`](#removeitem)([`SelectableUserControl`](./GeneratedDocs/SelectableUserControl) item)<br>Remove an item from this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.Remove` . |
| `void` | [`RemoveItems`](#removeitems)(`IEnumerable`&lt;[`SelectableUserControl`](./GeneratedDocs/SelectableUserControl)&gt; items) |
| `void` | [`RemoveSelectedItems`](#removeselecteditems)()<br>Remove the currently selected items from the list. |
| `void` | [`SelectAll`](#selectall)()<br>Select all items in this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.SelectAll` . |

## Details
### Summary
A ListBox-like control that can be used to select and interact with multiple items, with extra functionality and a visual style that matches the rest of the Solid Shine UI controls.

### Inheritance
 - `Control`

### Constructors
#### SelectPanel
```csharp
public SelectPanel()
```
##### Summary
Create a new NewSelectPanel.

### Methods
#### OnColorSchemeChanged
```csharp
public static void OnColorSchemeChanged(DependencyObject d, DependencyPropertyChangedEventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | d | The object containing the property that changed. |
| `DependencyPropertyChangedEventArgs` | e | Event arguments about the property change. |

##### Summary
Perform an action when the ColorScheme property has changed. Primarily used internally.

#### ApplyColorScheme
```csharp
public void ApplyColorScheme(ColorScheme cs, bool useLighterBorder)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The color scheme to apply. |
| `bool` | useLighterBorder | Set if a lighter border color should be used. |

##### Summary
Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

#### GetSelectedItemsOfType
```csharp
public IEnumerable<T> GetSelectedItemsOfType<T>()
where T : SelectableUserControl
```

#### SelectAll
```csharp
public void SelectAll()
```
##### Summary
Select all items in this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.SelectAll` .

#### DeselectAll
```csharp
public void DeselectAll()
```
##### Summary
Deselect all items in this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.ClearSelection` .

#### AddItem
```csharp
public void AddItem(SelectableUserControl item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`SelectableUserControl`](./GeneratedDocs/SelectableUserControl) | item | Item to be added. |

##### Summary
Add an item to this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.Add` .

#### AddItems
```csharp
public void AddItems(IEnumerable<SelectableUserControl> items)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;[`SelectableUserControl`](./GeneratedDocs/SelectableUserControl)&gt; | items |   |

#### InsertItem
```csharp
public void InsertItem(int index, SelectableUserControl item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | index | The index to insert the item at. |
| [`SelectableUserControl`](./GeneratedDocs/SelectableUserControl) | item | The item to insert. |

##### Summary
Insert an item into this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.Insert` .

#### InsertItems
```csharp
public void InsertItems(int index, IEnumerable<SelectableUserControl> items)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | index |   |
| `IEnumerable`&lt;[`SelectableUserControl`](./GeneratedDocs/SelectableUserControl)&gt; | items |   |

#### GetItemsAsType
```csharp
public IEnumerable<T> GetItemsAsType<T>()
where T : SelectableUserControl
```

#### RemoveItem
```csharp
public void RemoveItem(SelectableUserControl item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`SelectableUserControl`](./GeneratedDocs/SelectableUserControl) | item | The item to be removed. |

##### Summary
Remove an item from this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.Remove` .

#### RemoveItems
```csharp
public void RemoveItems(IEnumerable<SelectableUserControl> items)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;[`SelectableUserControl`](./GeneratedDocs/SelectableUserControl)&gt; | items |   |

#### RemoveAt
```csharp
public void RemoveAt(int index)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | index | The index of the item to be removed. |

##### Summary
Remove an item at a specified index from this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.RemoveAt` .

#### RemoveSelectedItems
```csharp
public void RemoveSelectedItems()
```
##### Summary
Remove the currently selected items from the list.

##### Remarks
Note: unlike many other functions, this one is not being removed in a near future version.

#### IndexOf
```csharp
public int IndexOf(SelectableUserControl item)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`SelectableUserControl`](./GeneratedDocs/SelectableUserControl) | item | The item to get the index of. |

##### Summary
Get the index of an item in this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.IndexOf` .

#### Get
```csharp
public SelectableUserControl Get(int index)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | index | The index of the item to be removed. |

##### Summary
Get an item at a specified index in this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items[]` .

#### Clear
```csharp
public void Clear()
```
##### Summary
Clear all items in this SelectPanel. Note that this function will be removed in a future version. Please instead use `Items.Clear` .

#### MoveSelectedItemsUp
```csharp
public void MoveSelectedItemsUp()
```
##### Summary
Move the currently selected items up by one in the list.

#### MoveSelectedItemsDown
```csharp
public void MoveSelectedItemsDown()
```
##### Summary
Move the currently selected items down by one in the list.

##### Remarks
This function does not operate if the ItemsSource is set to a different collection.

#### MoveItemUp
```csharp
public void MoveItemUp(int index)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | index | The index of the item to move. |

##### Summary
Move an item in the SelectPanel up by one position in the list.

##### Remarks
If the index passed in is 0, then nothing is moved, as it's already at the top of the list.
            This function does not operate if the ItemsSource is set to a different collection.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentOutOfRangeException | Thrown if the index passed in is beyond the number of items in the collection. |

#### MoveItemDown
```csharp
public void MoveItemDown(int index)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | index | The index of the item to move. |

##### Summary
Move an item in the SelectPanel down by one position in the list.

##### Remarks
If the index passed in is the last index in the collection, then nothing is moved, as it's already at the bottom of the list.
            This function does not operate if the ItemsSource is set to a different collection.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentOutOfRangeException | Thrown if the index passed in is beyond the number of items in the collection. |

### Properties
#### ItemsSource
```csharp
public IEnumerable<SelectableUserControl> ItemsSource { get; set; }
```
##### Summary
Gets or sets a collection used to generate the content of this SelectPanel.

##### Remarks
It is recommended to set this property to an ObservableCollection&lt;ModularDoc.Elements.Markdown.TextElement&gt; , [SelectableCollection&lt;T&gt;](./GeneratedDocs/SelectableCollectionT) , or [SelectableCollectionView&lt;T&gt;](./GeneratedDocs/SelectableCollectionViewT) .
            If you use other IEnumerable types that do not also implement INotifyCollectionChanged , then this control's contents will not update automatically.
            If you do not use a SelectableCollection or SelectableCollectionView, you may also need to implement your own code for handling the selection state of the items
            in your collection.

#### Items
```csharp
public SelectableCollection<SelectableUserControl> Items { get; }
```
##### Summary
Get or set the list of items in this SelectPanel. This Items property can be used to add items, remove items, and also select items via the Select method.

#### MultiSelect
```csharp
public bool MultiSelect { get; set; }
```
##### Summary
Get or set if multiple items can be selected at once. If false, then only 1 item can be selected at a time.

#### ColorScheme
```csharp
public ColorScheme ColorScheme { get; set; }
```
##### Summary
Get or set the color scheme to apply to the control. The color scheme can quickly apply a whole visual style to your control.

#### UseLighterBorder
```csharp
public bool UseLighterBorder { get; set; }
```
##### Summary
Use a lighter border color when applying color schemes. Note that this does not apply in high-contrast mode,
            nor does it apply if you are not using color schemes to set this control's appearance.

#### HorizontalScrollBarVisibility
```csharp
public ScrollBarVisibility HorizontalScrollBarVisibility { get; set; }
```
##### Summary
Get or set the appearance of the horizontal scroll bar for this control.

#### VerticalScrollBarVisibility
```csharp
public ScrollBarVisibility VerticalScrollBarVisibility { get; set; }
```
##### Summary
Get or set the appearance of the vertical scroll bar for this control.

#### Background
```csharp
public Brush Background { get; set; }
```
##### Summary
Get or set the brush used for the background of this control.

#### ClickBrush
```csharp
public Brush ClickBrush { get; set; }
```
##### Summary
Get or set the brush used when an item in this control is being clicked.

#### SelectedBrush
```csharp
public Brush SelectedBrush { get; set; }
```
##### Summary
Get or set the brush used when an item in this control is selected.

#### HighlightBrush
```csharp
public Brush HighlightBrush { get; set; }
```
##### Summary
Get or set the brush used when an item in this control is highlighted (i.e. has the mouse over it or has keyboard focus).

#### DisabledBrush
```csharp
public Brush DisabledBrush { get; set; }
```
##### Summary
Get or set the brush used for the background when this control is disabled.

#### BorderDisabledBrush
```csharp
public Brush BorderDisabledBrush { get; set; }
```
##### Summary
Get or set the brush used for the border when this control is disabled.

#### BorderBrush
```csharp
public Brush BorderBrush { get; set; }
```
##### Summary
Get or set the brush used for the border around this control.

#### BorderThickness
```csharp
public Thickness BorderThickness { get; set; }
```
##### Summary
Get or set the thickness of the border around this control.

#### CornerRadius
```csharp
public CornerRadius CornerRadius { get; set; }
```
##### Summary
Get or set the corner radius (or radii) to use for the control's border. Setting the corners to 0 means there is no rounding; square corners are used.
            Any corners with a higher number will be rounded.

#### Count
```csharp
public int Count { get; }
```
##### Summary
Gets the number of items in this SelectPanel.
            Note that this function will be removed in a future version. Please instead use `Items.Count` .

#### SelectionCount
```csharp
public int SelectionCount { get; }
```
##### Summary
Gets the number of items that are currently selected.
            Note that this function will be removed in a future version. Please instead use `Items.SelectedItems.Count` .

#### Item
```csharp
public SelectableUserControl Item { get; }
```

#### AllowParentScrolling
```csharp
public bool AllowParentScrolling { get; set; }
```
##### Summary
Set whether the SelectPanel should allow its parent to scroll if the SelectPanel doesn't need to scroll. Note that enabling this may disable any child items from scrolling.

### Events
#### ColorSchemeChanged
```csharp
public event DependencyPropertyChangedEventHandler ColorSchemeChanged
```
##### Summary
Raised when the ColorScheme property is changed.

#### SelectionChanged
```csharp
public event SelectionChangedEventHandler SelectionChanged
```
##### Summary
Raised when an item is selected or deselected in this list.

#### ItemsAdded
```csharp
public event SelectionChangedEventHandler ItemsAdded
```
##### Summary
Raised when an item is added to this list.

#### ItemsRemoved
```csharp
public event SelectionChangedEventHandler ItemsRemoved
```
##### Summary
Raised when an item is removed from this list.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
