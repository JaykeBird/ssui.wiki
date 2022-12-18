[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.TabDisplayItem.md)
 
TabDisplayItem
==============

```
SolidShineUi.Utils.TabDisplayItem
```

A visual rendering of a **SolidShineUi.TabItem**, to display in a **SolidShineUi.TabControl**.


## Constructors

### TabDisplayItem


Create a TabDisplayItem.

### TabDisplayItem(SolidShineUi.TabItem)


Create a TabDisplayItem.

**Parameter:**
_tab_: The base TabItem that this TabDisplayItem represents.

## Properties

### AllowDataDragDrop


Get or set if data can be dropped onto this TabDisplayItem.


### AllowDragDrop


Get or set if the tab can be dragged and dropped.


### BorderBrush


Get or set the brush for the border of this control.


### BorderHighlightBrush


Get or set the brush for the border while this TabDisplayItem is highlighted (i.e. the mouse is over it, or it had keyboard focus).


### CanSelect


Get or set if the tab can be selected.


### ColorScheme


Get or set the color scheme to apply to the window.


### HighlightBrush


Get or set the brush for the background while this TabDisplayItem is highlighted (i.e. the mouse is over it, or it has keyboard focus).


### IsDirty


Get or set if this tab is dirty. This can be used to visually indicate, for example, unsaved changes in the tab's contents.


### IsSelected


Get or set if this tab is selected. A selected tab will have visual differences to show that it is selected.


### ParentTabControl


Get or set the parent TabControl item that holds this tab item.


### ShowTabsOnBottom


Get or set if the parent tab control has its ShowTabsOnBottom property set.


**Remarks:**

This setting is used as there are some visual differences, depending upon if the tab list is on the top or bottom of the tab control.


### TabBackground


Get or set the brush used for the custom background of this tab. Taken from **SolidShineUi.TabItem.TabBackground**.


### TabItem


The TabItem that this TabDisplayItem is representing. It is not advisable to change this property after the control is loaded; instead, just create a new TabDisplayItem.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_cs_: The color scheme to apply.

### InitializeComponent


InitializeComponent

### OnColorSchemeChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when the ColorScheme property has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


## Fields

### TabBackgroundProperty


A dependency property object backing the related property. See the property itself for more details.


### CanSelectProperty


A dependency property object backing the related property. See the property itself for more details.


### IsDirtyProperty


A dependency property object backing the related property. See the property itself for more details.


### IsSelectedProperty


A dependency property object backing the related property. See the property itself for more details.


### TabItemProperty


A dependency property object backing the related property. See the property itself for more details.


### ShowTabsOnBottomProperty


A dependency property object backing the related property. See the property itself for more details.


### ParentTabControlProperty


A dependency property object backing the related property. See the property itself for more details.


### ColorSchemeProperty


A dependency property object backing the related ColorScheme property. See **SolidShineUi.Utils.TabDisplayItem.ColorScheme** for more details.


## Events

### RequestClose


Raised when the Close button is clicked, and this tab wants to be closed.


### RightClick


Raised when the control is right-clicked.


### Click


Raised when the control is clicked.


### TabItemDrop


Raised when a TabItem is dropped onto this TabDisplayItem. Used as part of the TabControl's drag-and-drop system.


