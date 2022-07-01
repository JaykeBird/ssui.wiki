[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.LimitableStringCollection.md)
 
LimitableStringCollection
=========================

```
SolidShineUi.Utils.LimitableStringCollection
```

A string collection where a limit can be applied to the number of items allowed. This collection can be observed via the CollectionChanged event.


## Constructors

### LimitableStringCollection


Create a LimitableStringCollection.

### LimitableStringCollection(int)


Create a LimitableStringCollection, with a max limit of items preset.

**Parameter:**
_maxCount_: The maximum number of items allowed in this collection.

## Properties

### MaxCount


Get or set the maximum number of items allowed for this collection. If the maximum count is less than 0, then the collection is allowed to grow to any size without a limit.


## Methods

### Add(string)


Adds an object to the end of this collection.

**Parameter:**
_item_: The item to add.

**Remarks:**

If the LimitableStringCollection's ItemAdding event is handled, it is possible that the addition of this item could be cancelled.
If the item being added would bring the count over the maximum count of items allowed (via **SolidShineUi.Utils.LimitableStringCollection.MaxCount**), then this item
replaces the last item already in the collection (with the last item being removed before this item is added in).


### Insert(int, string)


Insert an object into the collection at the specified index.

**Parameters:**

_item_: The item to add.

_index_: The zero-based index at which the item should be inserted.


**Remarks:**

If the LimitableStringCollection's ItemAdding event is handled, it is possible that the insertion of this item could be cancelled.
If the item being inserted would bring the count over the maximum count of items allowed (via **SolidShineUi.Utils.LimitableStringCollection.MaxCount**), then this item
is inserted after the current last item in the collection is removed.


## Events

### ItemAdding


Raised prior to an item being added to this collection, with the ability to cancel adding the item.


