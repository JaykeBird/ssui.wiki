[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/SelectableCollection(T).md)
 
SelectableCollection<T>
=======================

```
SolidShineUi.SelectableCollection<T>
```

Represents a dynamic data collection, which provides notifications as items are added or removed, and which items can be marked as "selected".
This is ideal for scenarios where you're working with a list or collection of objects, and want the ability to only affect any arbitrary subset of these objects.


## Constructors

### SelectableCollection<T>


Initializes a new SelectableCollection.

### SelectableCollection<T>(System.Collections.Generic.IEnumerable{T})


Initializes a new SelectableCollection that contains elements copied from the specified collection.

**Parameter:**
_collection_: The collection to copy from.

**Exception:**
_System.ArgumentNullException_: Thrown if the collection is null.

### SelectableCollection<T>(System.Collections.Generic.IList{T})


Initializes a new SelectableCollection that contains elements copied from the specified list.

**Parameter:**
_list_: The list to copy from.

**Exception:**
_System.ArgumentNullException_: Thrown if the list is null.

## Properties

### CanSelectMultiple


Get or set if multiple items can be selected in this SelectableCollection.


**Remarks:**
If CanSelectMultiple is set to false while there's currently more than 1 item selected, all items except the first are removed from the selection.

### SelectedItems


A collection of items that are currently selected (if no items are selected, the collection is empty). If ```CanSelectMultiple``` is false, this collection will only have 0 or 1 items.


**Remarks:**
To interact with the collection to add or remove items, use the methods of the SelectableCollection itself, such as Select, AddToSelection, Deselect, and ClearSelection.

## Methods

### Add(T)


Add an item to the end of this collection.

**Parameter:**
_item_: The item to add to the collection.

### AddToOrReplaceSelection(T)


Add an item to the existing list of selected items. If ```CanSelectMultiple``` is false, this item is selected, replacing the previous selection.

**Parameter:**
_item_: The item to add.

**Remarks:**
This function is a complement to **SolidShineUi.SelectableCollection`1.AddToSelection(`0)**.
```AddToSelection``` should be used if preserving the existing selection is more important while ```CanSelectMultiple``` is false.
```AddToOrReplaceSelection``` should be used if selecting the item in the parameter is more important while ```CanSelectMultiple``` is false.
While ```CanSelectMultiple``` is true, the two functions are identical.

### AddToSelection(T)


Add an item to the existing list of selected items. If ```CanSelectMultiple``` is false, this item is only selected if nothing else is selected. Otherwise, nothing happens.

**Parameter:**
_item_: The item to add.

**Remarks:**
This function is a complement to **SolidShineUi.SelectableCollection`1.AddToOrReplaceSelection(`0)**.
```AddToSelection``` should be used if preserving the existing selection is more important while ```CanSelectMultiple``` is false.
```AddToOrReplaceSelection``` should be used if selecting the item in the parameter is more important while ```CanSelectMultiple``` is false.
While ```CanSelectMultiple``` is true, the two functions are identical.

### ClearSelection


Clear the list of selected items. No items will be selected.

### Deselect(T)


Remove an item from the list of selected items.

**Parameter:**
_item_: The item to remove.

### Insert(int, T)


Insert an item into this collection at the specified index.

**Parameters:**

_index_: The zero-based index at which to add the item.

_item_: The item to add to the collection.


### IsSelected(T)


Check if an item is currently selected. Only returns true if the item is in this SelectableCollection and is selected; otherwise, this will return false.

**Parameter:**
_item_: The item to check.

### Remove(T)


Removes the first occurrence of a specific object in the collection.

**Parameter:**
_item_: The item to remove.

### RemoveAt(int)


Remove the item at the specified index of this collection.

**Parameter:**
_index_: The index of the item to remove.

### RemoveItem(int)


Remove the item at the specified index of this collection.

**Parameter:**
_index_: The index of the item to remove.

### Select(T)


Select an item, replacing the current selection.

**Parameter:**
_item_: The item to select.

**Remarks:**
If ```CanSelectMultiple``` is true, use **SolidShineUi.SelectableCollection`1.AddToSelection(`0)** to add more items to the selected list,
or **SolidShineUi.SelectableCollection`1.SelectRange(System.Collections.Generic.IEnumerable{`0})** to select multiple items at once.
This function will always replace whatever is currently selected.

### SelectAll


Select all items in the collection. If ```CanSelectMultiple``` is false, only the first item in the collection is selected.

### SelectRange(System.Collections.Generic.IEnumerable{T})


Select a collection of items, replacing the current selection. If ```CanSelectMultiple``` is false, only the first item in the collection is selected. If the collection is empty, the selection is not changed.

**Parameter:**
_items_: The items to select.

**Remarks:**
This function will always replace whatever is currently selected EXCEPT in the situation that the _items_ parameter is an empty collection.
If ```CanSelectMultiple``` is true, use **SolidShineUi.SelectableCollection`1.AddToSelection(`0)** to add to the existing list of selected items, rather than replacing it.

## Events

### ItemRemoving


Raised before an item is removed, to give the ability to cancel removing this item.


### ItemAdding


Raised before an item is added, to give the ability to cancel adding this item.


### SelectionChanged


Raised when the selection is changed in any way, including additions, removals, and the selection being cleared.


