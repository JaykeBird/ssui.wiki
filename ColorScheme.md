ColorScheme
===========

```
SolidShineUi.ColorScheme
```

A collection of colors and other settings that can be used to set the color and appearance of various Solid Shine UI controls.


## Properties

### IsHighContrast


Get or set whether this is a high-contrast color scheme. Some controls will differ their appearnce if this color scheme is a high contrast one.


### MainColor


This is the main interface color, and generally the most vibrant. Despite the name, this color should not be used too commonly. With High Contrast color schemes, this will be the same as BackgroundColor.


### SecondaryColor


This is the secondary interface color, which can be used to differentiate regions of a user interface by color.
Do not use this with High Contrast color schemes (use <see cref="P:SolidShineUi.ColorScheme.IsHighContrast" /> to check if this color scheme is a high contrast theme.


### BackgroundColor


The primary background color of a window or pane.


### SelectionColor


The color used for when certain elements are being clicked on; this a darker color than the main color, and is generally used for the caption buttons of a window.


### HighlightColor


The color used for when certain elements have focus or have the mouse over them; this is a darker color than the main color, and is generally used for the caption buttons of a window.


### BorderColor


The color used for the borders of elements and windows.


### SecondHighlightColor


The color used for when certain elements have focus or have the mouse over them; this is a lighter color than the main color, and is generally used by many UI elements.


### ThirdHighlightColor


The color used for when certain elements are being clicked on; this is a lighter color than the main color, and is generally used by many UI elements.


### LightBackgroundColor


The color used for the background of certain elements. This background color is lighter than the main background color.


### ForegroundColor


The main color used for foreground elements, such as text. Ideally, this color should contrast greatly against the background colors and also the main color.


### ItemColor


This color is not used in Solid Shine UI, and is included for backwards compatibility reasons. You can utilize this color for your own custom needs, if desired.


### LightDisabledColor


The color to display for items that are disabled or not usable. This color is primarily used for the backgrounds of disabled elements.


### DarkDisabledColor


The color to display for items that are disabled or not usable. This color is primarily used for the borders and foregrounds of disabled elements.


### WindowTitleBarColor


This color is used for the title bar of windows, while they are active (as in, in the foreground and with focus).


### WindowTitleBarTextColor


This color is used for the text in the title bar of windows, as well as for the caption buttons' icons.


### WindowInactiveColor


This color is used for the titlebar of windows, while they are inactive (as in, does not have focus).


## Methods

### #ctor


Create a color scheme with no colors preset; default values are all grey. Can be used to custom build a scheme color by color.

### #ctor(System.Windows.Media.Color)


Create a color scheme with a single preset color as the basis. All other colors in the scheme are based off this color.

**Parameters:**
_mainColor_: The main base color for this color scheme.


### #ctor(System.Windows.Media.Color,System.Windows.Media.Color)


Create a color scheme with a preset color for the basis, and an additional preset color to use as a secondary accent. All other colors are based off one of these two colors.

**Parameters:**
_mainColor_: The main base color for this color scheme.

_accentColor_: The base color to use as the accent color for this color scheme.


### GetHighContrastScheme(SolidShineUi.HighContrastOption)


Create a color scheme with high-contrast colors, based upon one of the available options.

**Parameters:**
_hco_: The high-contrast scheme option to create.


