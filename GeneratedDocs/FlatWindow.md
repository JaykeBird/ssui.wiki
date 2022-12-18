[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/FlatWindow.md)
 
FlatWindow
==========

```
SolidShineUi.FlatWindow
```

A WPF window that has a custom, flat style and additional functionality.


## Constructors

### FlatWindow


Create a new FlatWindow.

## Properties

### Background


Get or set the background brush to use for the caption area (title bar). Use ```ContentBackground``` for the content area of the window.


### BorderBrush


Get or set the brush used for the border around the window.


### BorderThickness


Get or set the thickness of the border of the window. Setting the thickness to 0 means the border is not visible.


### CaptionButtonsBrush


Get or set the brush used for the icons of the caption buttons (in the top-right in non-RTL systems).


### CaptionDisplayType


Gets or sets the visibility of the caption buttons (close, maximize, minimize). The actions may still be available via other methods even if the buttons are hidden.


**Remarks:**
Use the ```DisableMinimizeAction``` and ```DisableMaximizeAction``` methods to further prevent the user from being able to minimize or maximize the window. The standard ```ResizeMode``` property works as well.

### CaptionHeight


Get or set the height of the caption (title bar) area of the window. Default is 29.


### CaptionTextBrush


Get or set the brush used for the text in the caption area (title bar). This has no effect if ```ShowTitle``` is false.


### ColorScheme


Get or set the color scheme to apply to the window. The color scheme can quickly apply a whole visual style to your control.


### ContentBackground


Get or set the brush used for the background of the content area of the window (where most content and controls are displayed).


### ExcludeTopLeftElementFromChrome


Get or set if the top-left element should be considered part of the window chrome or not. Set to ```true``` to exclude it from the window chrome.


**Remarks:**

This changes the IsHitTestVisibleInChrome property for the top-left element. If set to true, the element can be interacted with.
If set to false, the element cannot be interacted with, and clicking, dragging, etc. acts as if you're clicking on the window's title bar.


### ExcludeTopRightElementFromChrome


Get or set if the top-right element should be considered part of the window chrome or not. Set to ```true``` to exclude it from the window chrome.


**Remarks:**

This changes the IsHitTestVisibleInChrome property for the top-right element. If set to true, the element can be interacted with.
If set to false, the element cannot be interacted with, and clicking, dragging, etc. acts as if you're clicking on the window's title bar.


### HighContrastMode


Get if the window's color scheme is a high contrast theme (and thus, the window is displaying high-contrast colors).


### HighlightBrush


Get or set the brush used when one of the caption buttons (in the top-right on non-RTL systems) has focus or has the mouse over it.


### InactiveBackground


Get or set the brush used for the caption area (title bar) when the window isn't focused/active. This does not change the color of the content area of the window.


### InactiveTextBrush


Get or set the brush used for the text in the caption area (title bar) when the window isn't focused/active. This has no effect if ```ShowTitle``` is false.


### SelectionBrush


Get or set the brush used when one of the caption buttons (in the top-right on non-RTL systems) is being clicked.


### ShowTitle


Get or set if the **System.Windows.Window.Title** should be displayed at the top of the window.


### TopLeftElement


Gets or sets the UI element to place in the top-left corner of the window.


### TopRightElement


Gets or sets the UI element to place in the top-right of the window, to the left of the caption buttons.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_cs_: The color scheme to apply.

### ApplyColorScheme(SolidShineUi.HighContrastOption)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_hco_: The high-contrast color scheme to apply.

### DisableMaximizeAction


Calls the native Windows method to disable the Maximize action (via the right-click menu and the like). For **SolidShineUi.FlatWindow**,
you'll want to update the CaptionDisplayType to remove the physical button.

### DisableMaximizeAndMinimizeActions


Calls the native Windows method to disable the Minimize and Maximize actions (via the right-click menu and the like). For **SolidShineUi.FlatWindow**,
you'll want to update the CaptionDisplayType to remove the physical buttons.

### DisableMinimizeAction


Calls the native Windows method to disable the Minimize action (via the right-click menu and the like). For **SolidShineUi.FlatWindow**,
you'll want to update the CaptionDisplayType to remove the physical button.

### OnColorSchemeChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when the ColorScheme property has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


## Events

### ColorSchemeChanged


Raised when the ColorScheme property is changed.


