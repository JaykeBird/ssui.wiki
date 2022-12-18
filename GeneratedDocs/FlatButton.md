[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/FlatButton.md)
 
FlatButton
==========

```
SolidShineUi.FlatButton
```

A button with a custom, flat style and additional funcionality. Use ```SelectOnClick``` to have the button act like a toggle button.


## Constructors

### FlatButton


Create a new FlatButton.

## Properties

### Background


Get or set the brush used for the background of the control.


### BorderBrush


Get or set the brush used for the border around the edges of the control.


### BorderDisabledBrush


Get or set the brush used for the border of the control when the control is disabled.


### BorderHighlightBrush


Get or set the brush used for the border while the control has the mouse over it (or it has keyboard focus).


### BorderSelectedBrush


Get or set the brush used for the border while the control is selected
(i.e. the ```IsSelected``` property is true).


### BorderSelectionThickness


Get or set the thickness of the border around the button, while the button is in a selected (```IsSelected```) state.


### BorderThickness


Get or set the thickness of the border around the button.


### ClickBrush


Get or set the brush used for the background of the control while the mouse is clicking it.


### ColorScheme


Get or set the color scheme to apply to this button. The color scheme can quickly apply a whole visual style to your control.


### CornerRadius


Get or set the corner radius (or radii) to use for the button and its border. Can be used to create a rounded button.


### DisabledBrush


Get or set the brush used for the background of the control when the control is disabled.


### HighlightBrush


Get or set the brush used for the background of the control while the mouse is over it, or it has keyboard focus.


### IsDefault


Get or set if this button is the default button in the dialog or window it is located in. May not currently function correctly.


### IsDefaulted


Specifies whether or not this button is the button that would be invoked when Enter is pressed.


### IsSelected


Gets or sets whether this button is selected. This property (combined with ```SelectOnClick```) allows the button to function like a ToggleButton.


**Remarks:**

A selected button will have a slightly different visual appearance to differentiate it as being selected. This will include, by default, the border being a bit thicker.
This can be changed via the **SolidShineUi.FlatButton.BorderSelectionThickness** property. You can also directly edit the brushes used via the **SolidShineUi.FlatButton.SelectedBrush** and
**SolidShineUi.FlatButton.BorderSelectedBrush** properties.


### SelectedBrush


Get or set the brush used for the background of this button while it is selected
(i.e. the ```IsSelected``` property is true).


### SelectOnClick


Gets or sets whether the button should change its IsSelected property when a click is performed. With this enabled, this allows the button to take on the functionality of a ToggleButton.


**Remarks:**

While SelectOnClick is true, the button will toggle between **SolidShineUi.FlatButton.IsSelected** being true and false (similar to a ToggleButton). A selected button will, by default, have some visual
differences to help make it look distinct from unselected buttons. The button's Click event will still be raised while this property is set to ```true```, but the event occurs after the
IsSelected property has already changed. While you could use the Click event to check when the button's IsSelected property is changed, it is better to use the IsSelectedChanged event,
in case of situations where IsSelected is changed via methods other than clicking, such as programmatically or via WPF binding.


### TransparentBack


Get or set whether the button should have a transparent background when the button is not focused.


### UseAccentColors


Get or set if the button should use the accent colors of the color scheme, rather than the standard colors.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme, bool, bool)


Apply a color scheme to this control, and set some other optional appearance settings. The color scheme can quickly apply a whole visual style to the control.

**Parameters:**

_cs_: The color scheme to apply

_transparentBack_: Set if the button should have no background when not focused or highlighted. This can also be achieved with the <c>TransparentBack</c> property.

_useAccentColors_: Set if accent colors should be used for this button, rather than the main color scheme colors.
            This can also be achieved with the <c>UseAccentColors</c> property.
            


### ApplyColorScheme(SolidShineUi.HighContrastOption, bool)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameters:**

_hco_: The high-contrast color scheme to apply.

_transparentBack_: Set if the button should have no background when not focused or highlighted. This can also be achieved with the <c>TransparentBack</c> property.


### DoClick


Perform a click programattically. The button responds the same way as if it was clicked by the user.

### GetIsMouseDown(System.Windows.DependencyObject)


Get the IsMouseDown property for a FlatButton.

**Parameter:**
_obj_: The Flatbutton to get the property value from.

### OnClick


Defines the actions the button performs when it is clicked.

### OnColorSchemeChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when the ColorScheme property has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


### OnIsSelectedChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when a property of an object has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


### OnTransparentBackChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when a property of an object has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


### OnUseAccentColorsChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when a property of an object has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


### SetIsMouseDown(System.Windows.DependencyObject, bool)


Set the IsMouseDown property for a FlatButton.

**Parameters:**

_obj_: The FlatButton to apply the property change to.

_value_: The new value to set for the property.


## Fields

### IsMouseDownProperty


Get if there is a mouse button currently being pressed, while the mouse cursor is over this control.


## Events

### IsSelectedChanged


Raised if the button's IsSelected value is changed. This can be used to have the button act as a ToggleButton.


### ColorSchemeChanged


Raised when the ColorScheme property is changed.


### RightClick


Raised when the user right-clicks on the button, via a mouse click or via the keyboard.


