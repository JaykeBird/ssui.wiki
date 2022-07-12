[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/SelectableCollectionView(T).md)
 
SelectableCollectionView<T>
===========================

```
SolidShineUi.SelectableCollectionView<T>
```

A type of CollectionView that operates as a SelectableCollection. This can be used as a SelectPanel's ItemsSource if <typeparamref name="T" /> is SelectableUserControl.


## Constructors

### SelectableCollectionView<T>(System.Collections.Generic.List{T})


Create a SelectableCollectionView, that represents a view of the specified list.

**Parameter:**
_collection_: The collection that is represented in this view.

### SelectableCollectionView<T>(System.Collections.IList)


Create a SelectableCollectionView, that represents a view of the specified list.

**Parameter:**
_collection_: The collection that is represented in this view.

**Exception:**
_System.ArgumentException_: Thrown if collection is not a generic IList of type <typeparamref name="T" /> (<c>IList&lt;<typeparamref name="T" />&gt;</c>).

## Properties

### IsReadOnly


Get if this collection is read-only.


### Item(System.Int32)


Get the item at the specified index in the underlying list.


### SelectedItems


Get a list of currently selected items.


## Methods

### AddToSelection(T)


Add an item to the existing list of selected items.

**Parameter:**
_item_: The item to select.

### ClearSelection


Clear the list of selected items. Nothing will be selected.

### Contains(T)


Returns if this collection currently contains the specified item.

**Parameter:**
_item_: The item to check.

### CopyTo(T[], int)


Copy this collection into an array.

**Parameters:**

_array_: The array to copy into.

_arrayIndex_: The index in the array to start copying in at.


### Deselect(T)


Remove an item from the list of selected items.

**Parameter:**
_item_: The item to remove.

### IndexOf(T)


Get the index of an item in this collection, or -1 if the index is unknown.

**Parameter:**
_item_: The index of the item.

### IsSelected(T)


Check if an item is currently in the list of selected items.

**Parameter:**
_item_: The item to check.

### Remove(T)


Remove an item from this collection.

**Parameter:**
_item_: The item to remove.

### Select(T)


Select an item, replacing the current list of selected items.

**Parameter:**
_item_: The item to select.

### SelectAll


Select all items in the base collection.

### SelectRange(System.Collections.Generic.IEnumerable{T})


Select a range of items, replacing the current selection list.

**Parameter:**
_items_: The items to select.

## Events

### SelectionChanged


Raised when the list of selected items is changed.


