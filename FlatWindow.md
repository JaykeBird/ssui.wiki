FlatWindow
==========

```
SolidShineUi.FlatWindow
```

A WPF window that has a custom, flat style and additional functionality.


## Properties

### HighContrastMode


Get if the window's color scheme is a high contrast theme (and thus, the window is displaying high-contrast colors).


### ColorScheme


Get or set the color scheme to apply to the window. The color scheme can quickly apply a whole visual style to your control.


### CaptionDisplayType


Gets or sets the visibility of the caption buttons (close, maximize, minimize). The actions may still be available via other methods even if the buttons are hidden.


### CaptionHeight


Get or set the height of the caption (title bar) area of the window. Default is 29.


### TopRightElement


Gets or sets the UI element to place in the top-right of the window, to the left of the caption buttons.


### TopLeftElement


Gets or sets the UI element to place in the top-left corner of the window.


### ExcludeTopLeftElementFromChrome


Get or set if the top-left element should be considered part of the window chrome or not. Set to <c>true</c> to exclude it from the window chrome.


### ExcludeTopRightElementFromChrome


Get or set if the top-right element should be considered part of the window chrome or not. Set to <c>true</c> to exclude it from the window chrome.


### BorderThickness


Get or set the thickness of the border of the window. Setting the thickness to 0 means the border is not visible.


### SelectionBrush


Get or set the brush used when one of the caption buttons (in the top-right on non-RTL systems) is being clicked.


### HighlightBrush


Get or set the brush used when one of the caption buttons (in the top-right on non-RTL systems) has focus or has the mouse over it.


### Background


Get or set the background brush to use for the caption area (title bar). Use <c>ContentBackground</c> for the content area of the window.


### CaptionButtonsBrush


Get or set the brush used for the icons of the caption buttons (in the top-right in non-RTL systems).


### CaptionTextBrush


Get or set the brush used for the text in the caption area (title bar). This has no effect if <c>ShowTitle</c> is false.


### BorderBrush


Get or set the brush used for the border around the window.


### InactiveTextBrush


Get or set the brush used for the text in the caption area (title bar) when the window isn't focused/active. This has no effect if <c>ShowTitle</c> is false.


### InactiveBackground


Get or set the brush used for the caption area (title bar) when the window isn't focused/active. This does not change the color of the content area of the window.


### ContentBackground


Get or set the brush used for the background of the content area of the window (where most content and controls are displayed).


## Methods

### #ctor


Create a new FlatWindow.

### ApplyColorScheme(SolidShineUi.ColorScheme)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameters:**
_cs_: The color scheme to apply.


### ApplyColorScheme(SolidShineUi.HighContrastOption)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameters:**
_hco_: The high-contrast color scheme to apply.


### DisableMaximizeAction


Calls the native Windows method to disable the Maximize action (via the right-click menu and the like). For <see cref="T:SolidShineUi.FlatWindow" />,
you'll want to update the CaptionDisplayType to remove the physical button.

### DisableMinimizeAction


Calls the native Windows method to disable the Minimize action (via the right-click menu and the like). For <see cref="T:SolidShineUi.FlatWindow" />,
you'll want to update the CaptionDisplayType to remove the physical button.

### DisableMaximizeAndMinimizeActions


Calls the native Windows method to disable the Minimize and Maximize actions (via the right-click menu and the like). For <see cref="T:SolidShineUi.FlatWindow" />,
you'll want to update the CaptionDisplayType to remove the physical buttons.

