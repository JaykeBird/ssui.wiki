[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/MenuItemExtensions.md)
 
MenuItemExtensions
==================

```
SolidShineUi.MenuItemExtensions
```

Adds additional methods that can be used to hook into the menu item's IsEnabledChanged event.


## Methods

### AttachEnabledHandler(System.Windows.Controls.MenuItem, System.Windows.DependencyPropertyChangedEventHandler)


Attach a handler for the IsEnabledChanged event for a particular MenuItem.

**Parameters:**

_mi_: The MenuItem to attach to.

_eh_: The event handler to use.


**Remarks:**
When done listening to this event or when deconstructing or cleaning up the UI, call <c>DetachEnabledHandler</c> to detach this event handler.

### DetachEnabledHandler(System.Windows.Controls.MenuItem, System.Windows.DependencyPropertyChangedEventHandler)


Detach a handler for the IsEnabledChanged event for a particular MenuItem.

**Parameters:**

_mi_: The MenuItem to detach from.

_eh_: The event handler to detach.


