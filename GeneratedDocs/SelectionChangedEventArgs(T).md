[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/SelectionChangedEventArgs(T).md)
 
SelectionChangedEventArgs<T>
============================

```
SolidShineUi.SelectionChangedEventArgs<T>
```

Event arguments for when the current selection of a SelectableCollection is changed.


## Constructors

### SelectionChangedEventArgs<T>(System.Collections.Generic.IList{T}, System.Collections.Generic.IList{T})


Create a SelectionChangedEventArgs.

**Parameters:**

_removedItems_: A list of items being removed.

_addedItems_: A list of item being added.


## Properties

### AddedItems


The list of items being added to the selection ("selected").


### RemovedItems


The list of items being removed from the selection ("deselected").


