[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/TabControl.md)
 
TabControl
==========

```
SolidShineUi.TabControl
```

A control that can house multiple controls under a number of tabs. Each tab has a title, icon, and close button (see **SolidShineUi.TabItem**).


## Constructors

### TabControl


Create a TabControl.

## Properties

### AllowTabDragDrop


Get or set if tabs can be dragged and dropped.


**Remarks:**

Note that dragging and dropping tabs between TabControls is not currently supported.


### ColorScheme


Get or set the color scheme to apply to the control. The color scheme can quickly apply a whole visual style to your control.


### CurrentTab


Get the tab currently selected. Use ```Items.Select()``` to select another tab.


### HorizontalTabBarHeight


Get or set the height of the horizontal tab bar. The default value is 24.


### Items


Get or set the list of tabs in this TabControl. This Items property can be used to add tabs, remove tabs, and also select tabs via the Select method.


### LeftTabBarElement


Get or set the element to display on the left side of the tab bar.


### RightTabBarElement


Get or set the element to display on the right side of the tab bar (to the left of the Tab List Menu).


### ScrollButtonsVisible


Get if the scroll buttons are currently visible in the tab bar.


### SelectedTab


Get the tab currently selected. Use ```Items.Select()``` to select another tab.


### SelectedTabClosedAction


Get or set the action to take when the currently selected tab is closed.


**Remarks:**

Clearing the selection (via ```Items.ClearSelection``` or other methods) will trigger this action as well, meaning the TabControl will attempt to select another tab if
this action is not ```SelectNothing```. If you need to clear the selection, you'll need to set this property to ```SelectNothing``` first, clear the selection, and then reset
this to whatever value you had previously (by default, the value is ```SelectTabToLeft```).


When a tab that isn't currently the selected tab is closed, that is not affected with this property.


### SelectedTabContent


Get the currently shown content in the main part of the control. This is the content of the currently selected tab.


### SelectFirstTabOnLoad


Get or set if the first tab should be selected right away when the control is loaded. This property has no effect after the control is loaded.


### ShowTabListMenu


Get or set if a tab list menu should be shown on the far-right edge of the control's tab bar, listing all the open tabs. This mimics a similar menu found in Visual Studio.


### ShowTabsOnBottom


Get or set if the tab bar should be shown at the bottom of the control, rather than the top.


### TabMinWidth


Get or set the minimum width a tab should have in the tab bar. While tabs may be wider than this width, they will never be shorter than it.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_cs_: The color scheme to apply.

### CloseTab(SolidShineUi.TabItem)


Close a specific tab in this TabControl.

**Parameter:**
_tab_: The tab to close.

**Remarks:**

If _tab_ is not in this TabControl, or if the tab closing is cancelled via the TabClosing event, then nothing will happen.
This does not take the _tab_'s ```CanClose``` property into account; the tab will be closed regardless.


### OnColorSchemeChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when the ColorScheme property has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


### PrepareCloseTab(SolidShineUi.TabItem)


Set up the process to close a tab. This function does not actually close the tab.

**Parameter:**
_tab_: The tab to close.

### SetupTabDisplay(SolidShineUi.Utils.TabDisplayItem)


Set up a new TabDisplayItem that was added to this TabControl.
This will set up the necessary event handlers and other properties to allow the TabDisplayItem to interact with the TabControl.

**Parameter:**
_tdi_: The TabDisplayItem to set up.

## Fields

### SelectedTabProperty


A dependency property object backing a related property. See the related property for more details.


### SelectedTabContentProperty


A dependency property object backing a related property. See the related property for more details.


### CloseCurrentTab

A WPF command that when executed, will close the currently open tab.

### CloseSpecificTab

A WPF command that when executed, will close a specific tab on this TabControl.

### SwitchToTab

A WPF command that when executed, will select and display a specific tab on this TabControl.

### ColorSchemeProperty


A dependency property object backing the related ColorScheme property. See **SolidShineUi.TabControl.ColorScheme** for more details.


### TabBarScrollCommand


A WPF command that when executed, will scroll the tab control's tab bar to the left or right.


## Events

### TabChanged


Raised when the tab currently selected is changed.


### TabClosing


Raised when a tab is about to be closed, with the ability to cancel the action.


### TabClosed


Raised when a tab is closed.


### TabsCleared


Raised when all tabs are closed at once (via ```Items.Clear()```).


### ShowTabsOnBottomChanged


Raised when the ShowTabsOnBottom property is changed.


### HorizontalTabBarHeightChanged


Raised when the HorizontalTabBarHeight property is changed.


### ShowTabListMenuChanged


Raised when the ShowTabListMenu property is changed.


### TabMinWidthChanged


Raised when the TabMinWidth property is changed.


### AllowTabDragDropChanged


Raised when the AllowTabDragDrop property is changed.


