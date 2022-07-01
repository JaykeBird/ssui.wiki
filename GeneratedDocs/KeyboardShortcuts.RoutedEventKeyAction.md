[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.RoutedEventKeyAction.md)
 
RoutedEventKeyAction
====================

```
SolidShineUi.KeyboardShortcuts.RoutedEventKeyAction
```

A key action that executes a routed event when activated.


## Constructors

### RoutedEventKeyAction(System.Windows.RoutedEventHandler, string, System.Windows.UIElement)


Create a RoutedEventKeyAction.

**Parameters:**

_reh_: The RoutedEventHandler to invoke when this key action is activated.

_methodId_: The unique ID to associate with this key action.

_sourceElement_: The UI element, if any, associated with this RoutedEventHandler. For example, it could be a menu item or button that would alternatively invoke this routed event handler.


## Properties

### ID


Get or set the unique ID associated with this key action.


### SourceElement


Gets the UI element that this action is related to, if any.


## Methods

### CreateFromMenuItem(System.Windows.Controls.MenuItem)


Generate a RoutedEventKeyAction using the Click event of a MenuItem. If the MenuItem doesn't have the Click event handled, an exception is thrown.

**Parameter:**
_mi_: The menu item to use the Click event from.

**Exceptions:**

_System.MissingMethodException_: Thrown if the MenuItem does not have any Click event handlers.

_System.InvalidOperationException_: Thrown if there was an issue entering into the MenuItem via reflection. If this error occurs, please contact the library creator.

_System.ArgumentNullException_: Thrown if the MenuItem is null.


### CreateListFromMenu(SolidShineUi.Menu)


Create a list of key actions from all the menu items in a particular menu. Each menu item with a name and Click event handler will be added to this list.

**Parameter:**
_m_: The menu to load from.

**Remarks:**
No exceptions are thrown from this method; a blank list is returned if no menu items could be added. Each menu item should have a name (via the <c>Name</c> or <c>x:Name</c> properties).
If multiple menu items do not have a name, then only the first one encountered will be added to the list.

### Execute


Activate this key action.

