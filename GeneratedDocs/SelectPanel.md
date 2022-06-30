[Return to home](Home) | [View raw text](GeneratedDocs/SelectPanel.md)
 
SelectPanel
===========

```
SolidShineUi.SelectPanel
```

A ListBox-like control that can be used to select and interact with multiple items, with extra functionality and a visual style that matches the rest of the Solid Shine UI controls.


## Constructors

### SelectPanel


Create a new NewSelectPanel.

## Properties

### AllowParentScrolling


Set whether the SelectPanel should allow its parent to scroll if the SelectPanel doesn't need to scroll. Note that enabling this may disable any child items from scrolling.


### Background


Get or set the brush used for the background of this control.


### BorderBrush


Get or set the brush used for the border around this control.


### BorderDisabledBrush


Get or set the brush used for the border when this control is disabled.


### BorderThickness


Get or set the thickness of the border around this control.


### ClickBrush


Get or set the brush used when an item in this control is being clicked.


### ColorScheme


Get or set the color scheme to apply to the control. The color scheme can quickly apply a whole visual style to your control.


### CornerRadius


Get or set the corner radius (or radii) to use for the control's border. Setting the corners to 0 means there is no rounding; square corners are used.
Any corners with a higher number will be rounded.


### Count


Gets the number of items in this NewSelectPanel.


### DisabledBrush


Get or set the brush used for the background when this control is disabled.


### HighlightBrush


Get or set the brush used when an item in this control is highlighted (i.e. has the mouse over it or has keyboard focus).


### HorizontalScrollBarVisibility


Get or set the appearance of the horizontal scroll bar for this control.


### Items


Get or set the list of items in this SelectPanel. This Items property can be used to add items, remove items, and also select items via the Select method.


### ItemsSource


Gets or sets a collection used to generate the content of this SelectPanel.


### MultiSelect


Get or set if multiple items can be selected at once. If false, then only 1 item can be selected at a time.


### SelectedBrush


Get or set the brush used when an item in this control is selected.


### SelectionCount


Gets the number of items that are currently selected.


### UseLighterBorder


Use a lighter border color when applying color schemes. Note that this does not apply in high-contrast mode,
nor does it apply if you are not using color schemes to set this control's appearance.


### VerticalScrollBarVisibility


Get or set the appearance of the vertical scroll bar for this control.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme, bool)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameters:**

_cs_: The color scheme to apply.

_useLighterBorder_: Set if a lighter border color should be used.


### DeselectAll


Deselect all items in this NewSelectPanel.

### GetSelectedItemsOfType``1


Get a collection of items that have been selected, returned as a certain type (that inherits from SelectableUserControl).

### MoveSelectedItemsDown


Move the currently selected items down by one in the list.

### MoveSelectedItemsUp


Move the currently selected items up by one in the list.

### RemoveSelectedItems


Remove the currently selected items from the list.

### SelectAll


Select all items in this NewSelectPanel.

## Fields

### use_lbrdr


This field is not meant to be public. This will be hidden in a future release. Please use the UseLighterBorder property.


## Events

### ColorSchemeChanged


Raised when the ColorScheme property is changed.


### SelectionChanged


Raised when an item is selected or deselected in this list.


### ItemsAdded


Raised when an item is added to this list.


### ItemsRemoved


Raised when an item is removed from this list.


