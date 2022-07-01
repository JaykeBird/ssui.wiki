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

## Properties

### SelectedItems


Get a list of currently selected items.


## Methods

### AddToSelection(T)


Add an item to the existing list of selected items.

**Parameter:**
_item_: The item to select.

### ClearSelection


Clear the list of selected items. Nothing will be selected.

### Deselect(T)


Remove an item from the list of selected items.

**Parameter:**
_item_: The item to remove.

### IsSelected(T)


Check if an item is currently in the list of selected items.

**Parameter:**
_item_: The item to check.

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


