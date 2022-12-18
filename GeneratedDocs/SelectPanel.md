[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/SelectPanel.md)
 
SelectPanel
===========

```
SolidShineUi.SelectPanel
```

A ListBox-like control that can be used to select and interact with multiple items, with extra functionality and a visual style that matches the rest of the Solid Shine UI controls.


## Constructors

### SelectPanel


Create a new NewSelectPanel.

## Properties

### AllowParentScrolling


Set whether the SelectPanel should allow its parent to scroll if the SelectPanel doesn't need to scroll. Note that enabling this may disable any child items from scrolling.


### Background


Get or set the brush used for the background of this control.


### BorderBrush


Get or set the brush used for the border around this control.


### BorderDisabledBrush


Get or set the brush used for the border when this control is disabled.


### BorderThickness


Get or set the thickness of the border around this control.


### ClickBrush


Get or set the brush used when an item in this control is being clicked.


### ColorScheme


Get or set the color scheme to apply to the control. The color scheme can quickly apply a whole visual style to your control.


### CornerRadius


Get or set the corner radius (or radii) to use for the control's border. Setting the corners to 0 means there is no rounding; square corners are used.
Any corners with a higher number will be rounded.


### Count


Gets the number of items in this SelectPanel.
Note that this function will be removed in a future version. Please instead use ```Items.Count```.


### DisabledBrush


Get or set the brush used for the background when this control is disabled.


### HighlightBrush


Get or set the brush used when an item in this control is highlighted (i.e. has the mouse over it or has keyboard focus).


### HorizontalScrollBarVisibility


Get or set the appearance of the horizontal scroll bar for this control.


### Item(System.Int32)


Get an item at a specified index in this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items[]```.


### Items


Get or set the list of items in this SelectPanel. This Items property can be used to add items, remove items, and also select items via the Select method.


### ItemsSource


Gets or sets a collection used to generate the content of this SelectPanel.


**Remarks:**

It is recommended to set this property to an **System.Collections.ObjectModel.ObservableCollection`1**, **SolidShineUi.SelectableCollection`1**, or **SolidShineUi.SelectableCollectionView`1**.
If you use other IEnumerable types that do not also implement **System.Collections.Specialized.INotifyCollectionChanged**, then this control's contents will not update automatically.
If you do not use a SelectableCollection or SelectableCollectionView, you may also need to implement your own code for handling the selection state of the items
in your collection.


### MultiSelect


Get or set if multiple items can be selected at once. If false, then only 1 item can be selected at a time.


### SelectedBrush


Get or set the brush used when an item in this control is selected.


### SelectionCount


Gets the number of items that are currently selected.
Note that this function will be removed in a future version. Please instead use ```Items.SelectedItems.Count```.


### UseLighterBorder


Use a lighter border color when applying color schemes. Note that this does not apply in high-contrast mode,
nor does it apply if you are not using color schemes to set this control's appearance.


### VerticalScrollBarVisibility


Get or set the appearance of the vertical scroll bar for this control.


## Methods

### AddItem(SolidShineUi.SelectableUserControl)


Add an item to this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items.Add```.

**Parameter:**
_item_: Item to be added.

### AddItems(System.Collections.Generic.IEnumerable{SolidShineUi.SelectableUserControl})


Add a collection of items to this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items.Add```.

**Parameter:**
_items_: The items to be added.

### ApplyColorScheme(SolidShineUi.ColorScheme, bool)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameters:**

_cs_: The color scheme to apply.

_useLighterBorder_: Set if a lighter border color should be used.


### Clear


Clear all items in this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items.Clear```.

### DeselectAll


Deselect all items in this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items.ClearSelection```.

### Get(int)


Get an item at a specified index in this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items[]```.

**Parameter:**
_index_: The index of the item to be removed.

### GetItemsAsType``1


Get all items in the SelectPanel that match the specified type. Note that this function will be removed in a future version. Please instead use ```Items.OfType``` (Linq).

### GetSelectedItemsOfType``1


Get a collection of items that have been selected, returned as a certain type (that inherits from SelectableUserControl).
Note that this function will be removed in a future version. Please instead use ```Items.SelectedItems.OfType``` (Linq).

### IndexOf(SolidShineUi.SelectableUserControl)


Get the index of an item in this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items.IndexOf```.

**Parameter:**
_item_: The item to get the index of.

### InsertItem(int, SolidShineUi.SelectableUserControl)


Insert an item into this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items.Insert```.

**Parameters:**

_index_: The index to insert the item at.

_item_: The item to insert.


### InsertItems(int, System.Collections.Generic.IEnumerable{SolidShineUi.SelectableUserControl})


Insert a collection of items into this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items.Insert```.

**Parameters:**

_index_: The index to insert the items at.

_items_: The items to insert.


### MoveItemDown(int)


Move an item in the SelectPanel down by one position in the list.

**Parameter:**
_index_: The index of the item to move.

**Exception:**
_System.ArgumentOutOfRangeException_: Thrown if the index passed in is beyond the number of items in the collection.

**Remarks:**

If the index passed in is the last index in the collection, then nothing is moved, as it's already at the bottom of the list.
This function does not operate if the ItemsSource is set to a different collection.


### MoveItemUp(int)


Move an item in the SelectPanel up by one position in the list.

**Parameter:**
_index_: The index of the item to move.

**Exception:**
_System.ArgumentOutOfRangeException_: Thrown if the index passed in is beyond the number of items in the collection.

**Remarks:**

If the index passed in is 0, then nothing is moved, as it's already at the top of the list.
This function does not operate if the ItemsSource is set to a different collection.


### MoveSelectedItemsDown


Move the currently selected items down by one in the list.

**Remarks:**

This function does not operate if the ItemsSource is set to a different collection.


### MoveSelectedItemsUp


Move the currently selected items up by one in the list.

### OnColorSchemeChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when the ColorScheme property has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


### RemoveAt(int)


Remove an item at a specified index from this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items.RemoveAt```.

**Parameter:**
_index_: The index of the item to be removed.

### RemoveItem(SolidShineUi.SelectableUserControl)


Remove an item from this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items.Remove```.

**Parameter:**
_item_: The item to be removed.

### RemoveItems(System.Collections.Generic.IEnumerable{SolidShineUi.SelectableUserControl})


Remove multiple items from this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items.Remove```.

**Parameter:**
_items_: The items to be removed.

### RemoveSelectedItems


Remove the currently selected items from the list.

**Remarks:**

Note: unlike many other functions, this one is not being removed in a near future version.


### SelectAll


Select all items in this SelectPanel. Note that this function will be removed in a future version. Please instead use ```Items.SelectAll```.

## Fields

### use_lbrdr


This field is not meant to be public. This will be hidden in a future release. Please use the UseLighterBorder property.


## Events

### ColorSchemeChanged


Raised when the ColorScheme property is changed.


### SelectionChanged


Raised when an item is selected or deselected in this list.


### ItemsAdded


Raised when an item is added to this list.


### ItemsRemoved


Raised when an item is removed from this list.


