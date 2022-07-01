[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ISelectableCollectionSource(T).md)
 
ISelectableCollectionSource<T>
==============================

```
SolidShineUi.ISelectableCollectionSource<T>
```

Defines a generic interface for a collection where items within it can be selected.


## Properties

### SelectedItems


Get a list of currently selected items.


## Methods

### AddToSelection(T)


Add an item to the existing list of selected items.

**Parameter:**
_item_: The item to add to the selection.

### ClearSelection


Clear the list of selected items. No items will be selected.

### Deselect(T)


Remove an item from the list of selected items.

**Parameter:**
_item_: The item to remove from the selection.

### IsSelected(T)


Check if an item is currently selected. Only returns true if the item is in this
collection, and is currently selected; otherwise, this always returns false.

**Parameter:**
_item_: The item to check.

### Select(T)


Select an item, replacing the current selection.

**Parameter:**
_item_: The item to select.

### SelectAll


Select all items in the collection.

### SelectRange(System.Collections.Generic.IEnumerable{T})


Select a collection of items, replacing the current selection.
Only items currently in the collection can be selected.

**Parameter:**
_items_: The items to select.

## Events

### SelectionChanged


Raised when the selection is changed, including additions and removals.


