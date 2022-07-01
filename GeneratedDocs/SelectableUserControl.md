[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/SelectableUserControl.md)
 
SelectableUserControl
=====================

```
SolidShineUi.SelectableUserControl
```

The basic control that can be added into a SelectPanel. Extend this class to create your own UI elements to use with the SelectPanel.


## Constructors

### SelectableUserControl


Create a SelectableUserControl.

## Properties

### Background


Get or set the brush to use for the background of this control.


### CanSelect


Get or set if this control can be selected.


### ClickBrush


Get or set the brush to use for the background of this control while it is being clicked.


### HighlightBrush


Get or set the brush to use for the background of this contol while it is highlighted (i.e. has a mouse over it, or has keyboard focus).


### IsSelected


Get or set if this control is currently selected.


### SelectedBrush


Get or set the brush to use for the background of this control while it is selected.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


When overridden by a derived class, this method is automatically called each time the color scheme is updated by the parent SelectPanel. Use this to update child controls.

**Parameter:**
_cs_: The new color scheme.

### UpdateBrushes


Make sure the control's visuals match the set brush properties. Call this if the parent's ColorScheme was changed.

## Events

### SelectionChanged


Raised if the IsSelected property is changed.


### CanSelectChanged


Raised if the CanSelect property is changed.


### Click


Raised when the control is clicked.


### RightClick


Raised when the control is right-clicked.


