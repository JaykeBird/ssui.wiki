[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/TabItemClosingEventArgs.md)
 
TabItemClosingEventArgs
=======================

```
SolidShineUi.TabItemClosingEventArgs
```

Event arguments for the TabClosing event in TabControl.


## Constructors

### TabItemClosingEventArgs(SolidShineUi.TabItem)


Create a TabItemClosingEventArgs.

**Parameter:**
_t_: The tab item being closed.

## Properties

### Cancel


Get or set if this operation should be cancelled. If <c>true</c>, this tab will not be closed and removed from the TabControl.


### TabItem


The TabItem being closed (and removed from the TabControl).


