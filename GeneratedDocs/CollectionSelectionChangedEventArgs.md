[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/CollectionSelectionChangedEventArgs.md)
 
CollectionSelectionChangedEventArgs
===================================

```
SolidShineUi.CollectionSelectionChangedEventArgs
```

A non-generic version of SelectionChangedEventArgs. This can be more generally used in other situations, and implemented by ISelectableCollection.


## Constructors

### CollectionSelectionChangedEventArgs(System.Collections.IEnumerable, System.Collections.IEnumerable)


Create a SelectionChangedEventArgs.

**Parameters:**

_removedItems_: The list of items to be removed.

_addedItems_: The list of items to be added.


## Properties

### AddedItems


The list of items being added to the selection ("selected").


### RemovedItems


The list of items being removed from the selection ("deselected").


