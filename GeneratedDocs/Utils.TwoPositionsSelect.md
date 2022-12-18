[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.TwoPositionsSelect.md)
 
TwoPositionsSelect
==================

```
SolidShineUi.Utils.TwoPositionsSelect
```

A control to visually select two values between 0.0 and 1.0 in both the X (width) and Y (height) axes.


## Constructors

### TwoPositionsSelect


Create a TwoPositionsSelect.

## Properties

### BackgroundDisabledBrush


Get or set the brush to use for the background of the TwoPositionsSelect's box when it is disabled.


### BorderBrush


Get or set the brush used for the border of the TwoPositionsSelect's box.


### BorderDisabledBrush


Get or set the brush to use for the border of the cotnrol, while the control is disabled.


### ColorScheme


Get or set the color scheme used for this TwoPositionsSelect. For easier color scheme management, bind this to the window or larger control you're using.


### ControlBackground


Get or set the brush used for the background of the TwoPositionsSelect's box.


### HorizontalSnapPoints


Get or set the list of snap points that are displayed along the horizontal (X) axis of the control.
```0.0``` represents the far left of the control, and ```1.0``` represents the far right of the control.


### KeyboardFocusHighlight


Get or set the brush used for the outline when the control is keyboard focused.


### KeyMoveStep


Get or set the amount the selector is moved each time an arrow key is pressed (while the control is focused).


### SelectedHeight1


Get or set the first selected value on the vertical (Y) axis.
This is how far from the top of the control that the selector is, on a relative scale from ```0.0``` to ```1.0```.


### SelectedHeight2


Get or set the second selected value on the vertical (Y) axis.
This is how far from the top of the control that the selector is, on a relative scale from ```0.0``` to ```1.0```.


### SelectedWidth1


Get or set the first selected value on the horizontal (X) axis.
This is how far from the left edge of the control that the selector is, on a relative scale from ```0.0``` to ```1.0```.


### SelectedWidth2


Get or set the second selected value on the horizontal (X) axis.
This is how far from the left edge of the control that the selector is, on a relative scale from ```0.0``` to ```1.0```.


### SelectorBrush


Get or set the brush used for the selector ellipses in the TwoPositionsSelect.


### SelectorDisabledBrush


Get or set the brush used for the check mark when the control is disabled.


### SelectorSize


Get or set the size of the selector. The larger the selector, the easier it will be to see and also to click and drag, but also harder to visualize a particular value.


### SnapDistance


The distance, in pixels, within which the selector should snap to the nearest snap line.
The larger the distance, the further the selector can be away from a snap line before it snaps to the line.


### SnapLineBrush


Get or set the brush used for the snap point lines.


### SnapToSnapLines


Get or set if the selector should snap to the snap lines within the control.


### VerticalSnapPoints


Get or set the list of snap points that are displayed along the vertical (Y) axis of the control.
```0.0``` represents the far top of the control, and ```1.0``` represents the far bottom of the control.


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


### OnKeyboardFocusHighlightBrushChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when a property of an object has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


### OnSnapLineBrushChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when a property of an object has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


### SetSelectorFocus(System.Nullable{System.Boolean})


Set which selector is receiving key and mouse focus. ```false``` for selector 1, ```true``` for selector 2, and ```null``` for neither.

**Parameter:**
_focusValue_: Value indicating which selector should have focus: <c>false</c> for selector 1, <c>true</c> for selector 2, and <c>null</c> for neither

### UpdateKeyboardFocusHighlightBrush


An internal method to use for updating the brush when this control has keyboard focus.

### UpdateSnapLineBrush


Updates the visuals of the snap lines in the control to match the SnapLineBrush property.

## Fields

### SnapToSnapLinesProperty


A dependency property object backing the related property. See the property itself for more details.


### SnapDistanceProperty


A dependency property object backing the related property. See the property itself for more details.


### KeyMoveStepProperty


A dependency property object backing the related property. See the property itself for more details.


## Events

### ColorSchemeChanged


Raised when the ColorScheme property is changed.


### SelectedPositionChanged


Raised when any of the SelectedHeight or SelectedWidth properties change (i.e., when the selector was moved).


