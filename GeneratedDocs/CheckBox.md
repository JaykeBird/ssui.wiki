[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/CheckBox.md)
 
CheckBox
========

```
SolidShineUi.CheckBox
```

A CheckBox control with more customization over the appearance, and a larger box for a more touch-friendly UI.


## Constructors

### CheckBox


Create a new CheckBox control.

## Properties

### BackgroundDisabledBrush


Get or set the brush to use for the background of the checkbox's box when it is disabled.


### BorderBrush


Get or set the brush used for the border of the checkbox's box.


### BorderDisabledBrush


Get or set the brush used for the border of the checkbox's box when it is disabled.


### BorderHighlightBrush


Get or set the brush used for the border of the checkbox's box, while the mouse is over the control or it has keyboard focus.


### BorderSelectionThickness


Get or set the thickness of the border of the check box, while the check box's IsChecked property is true.


### BorderThickness


Get or set the thickness of the border of the check box.


### CheckBackground


Get or set the brush used for the background of the checkbox's box. This is not set via a color scheme.


### CheckDisabledBrush


Get or set the brush used for the check mark when the control is disabled.


### CheckForeground


Get or set the brush used for the check mark in the checkbox's box.


### CheckState


Get or set the state of the checkbox, via a CheckState enum. Can be set via this property or via the IsChecked and IsIndeterminate properties.


### ClickOnPress


Gets or sets whether the Click event should be raised when the checkbox is pressed, rather than when it is released.


### ColorScheme


Get or set the color scheme used for this checkbox. For easier color scheme management, bind this to the window or larger control you're using.


### CornerRadius


Get or set the corner radius of the check box.


### IsChecked


Get or set if the check box is checked. (Note: if in the Indeterminate state, it will still return true as checked.)


### IsIndeterminate


Get or set if the check box is in the Indeterminate state.


### OnlyAllowCheckBoxClick


Gets or sets whether clicking should only occur when the checkbox's box is clicked, and not the rest of the control.


### TriStateClick


Gets or sets whether the checkbox should cycle through three states (rather than two) when clicked. The third state is the "Indeterminate" state, which can be checked via the IsIndeterminate property.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_cs_: The color scheme to apply.

### DoClick


Perform a click programattically. The checkbox responds the same way as if it was clicked by the user.

### OnColorSchemeChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when the ColorScheme property has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


### PerformClick(bool)


If the button is prepared by PerformPress, perform the Click actions, including raising the Click event.

**Parameter:**
_rightClick_: Determine whether this should be treated as a right click (which usually invokes a context menu).

### PerformPress(bool)


Sets up the button to be clicked. This must be run before PerformClick.

**Parameter:**
_rightClick_: Determine whether this should be treated as a right click (which usually invokes a context menu).

## Fields

### CheckBoxClickCommand


The command that activates when the box of the checkbox itself has been clicked.


### ColorSchemeProperty


A dependency property object backing the related ColorScheme property. See **SolidShineUi.CheckBox.ColorScheme** for more details.


### TriStateClickProperty


A dependency property object backing the related property. See the property itself for more details.


### OnlyAllowCheckBoxClickProperty


A dependency property object backing the related property. See the property itself for more details.


## Events

### CheckBoxClick


An event that raises only when the checkbox itself is clicked.


### CheckChanged


Raised when the CheckState property is changed, either to Checked, Indeterminate, or Unchecked.


### Checked


Raised when the CheckState property is changed to Checked.


### Unchecked


Raised when the CheckState property is changed to Unchecked.


### Indeterminate


Raised when the CheckState property is changed to Indeterminate.


### ColorSchemeChanged


Raised when the ColorScheme property is changed.


### Click


Raised when the check box is clicked.


### RightClick


Raised when the check box is right-clicked.


