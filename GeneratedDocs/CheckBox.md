CheckBox
========

```
SolidShineUi.CheckBox
```

A CheckBox control with more customization over the appearance, and a larger box for a more touch-friendly UI.


## Properties

### BackgroundDisabledBrush


Get or set the brush to use for the background of the checkbox's box when it is disabled.


### BorderBrush


Get or set the brush used for the border of the checkbox's box.


### BorderHighlightBrush


Get or set the brush used for the border of the checkbox's box, while the mouse is over the control or it has keyboard focus.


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


### IsChecked


Get or set if the check box is checked. (Note: if in the Indeterminate state, it will still return true as checked.)


### IsIndeterminate


Get or set if the check box is in the Indeterminate state.


### OnlyAllowCheckBoxClick


Gets or sets whether clicking should only occur when the checkbox's box is clicked, and not the rest of the control.


### TriStateClick


Gets or sets whether the checkbox should cycle through three states (rather than two) when clicked. The third state is the "Indeterminate" state, which can be checked via the IsIndeterminate property.


## Methods

### #ctor


Create a new CheckBox control.

### DoClick


Perform a click programattically. The checkbox responds the same way as if it was clicked by the user.

### PerformClick(System.Boolean)


If the button is prepared by PerformPress, perform the Click actions, including raising the Click event.

**Parameter:**
_rightClick_: Determine whether this should be treated as a right click (which usually invokes a context menu).

**Parameters:**

_rightClick_: Determine whether this should be treated as a right click (which usually invokes a context menu).


### PerformPress(System.Boolean)


Sets up the button to be clicked. This must be run before PerformClick.

**Parameter:**
_rightClick_: Determine whether this should be treated as a right click (which usually invokes a context menu).

**Parameters:**

_rightClick_: Determine whether this should be treated as a right click (which usually invokes a context menu).


## Events

### CheckBoxClick


An event that raises only when the checkbox itself is clicked.


