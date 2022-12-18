[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.TabItemDropEventArgs.md)
 
TabItemDropEventArgs
====================

```
SolidShineUi.Utils.TabItemDropEventArgs
```

Event arguments for a TabItem being dropped onto a TabControl. Primarily used internally.


## Constructors

### TabItemDropEventArgs(SolidShineUi.TabItem, SolidShineUi.TabItem, bool)


Create a TabItemDropEventArgs.

**Parameters:**

_sourceTabItem_: The tab item that triggered the event.

_droppedTabItem_: The tab item to be dropped.

_before_: Determine whether to drop the _droppedTabItem_ before or after the _sourceTabItem_.


## Properties

### Before


Get whether the dropped TabItem should be put before or after the source TabItem. (Please use **SolidShineUi.Utils.TabItemDropEventArgs.PlaceBefore** instead, as this property will be removed in the future.)


### DroppedTabItem


Get the TabItem that is being dropped.


### PlaceBefore


Get whether the dropped TabItem should be put before or after the source TabItem.


### SourceTabItem


Get the TabItem that triggered the TabItemDrop event.


