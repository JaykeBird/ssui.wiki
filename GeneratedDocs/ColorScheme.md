[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ColorScheme.md)
 
ColorScheme
===========

```
SolidShineUi.ColorScheme
```

A collection of colors and other settings that can be used to set the color and appearance of various Solid Shine UI controls.


## Constructors

### ColorScheme


Create a color scheme with no colors preset; default values are all grey. Can be used to custom build a scheme color by color.

### ColorScheme(System.Windows.Media.Color, System.Windows.Media.Color)


Create a color scheme with a preset color for the basis, and an additional preset color to use as a secondary accent. All other colors are based off one of these two colors.

**Parameters:**

_mainColor_: The main base color for this color scheme.

_accentColor_: The base color to use as the accent color for this color scheme.


### ColorScheme(System.Windows.Media.Color)


Create a color scheme with a single preset color as the basis. All other colors in the scheme are based off this color.

**Parameter:**
_mainColor_: The main base color for this color scheme.

## Properties

### AccentBackgroundColor


The primary background accent color of a window or pane.
Accent colors can be used wherever you wish to add more contrasting color to your UI.


### AccentBorderColor


The accent color used for the borders of elements and windows.
Accent colors can be used wherever you wish to add more contrasting color to your UI.


### AccentHighlightColor


The accent color used for when certain elements have focus or have the mouse over them; this is a darker color than the main color, and is generally used for the caption buttons of a window.
Accent colors can be used wherever you wish to add more contrasting color to your UI.


### AccentLightBackgroundColor


The accent color used for the background of certain elements. This background color is lighter than the main background color.
Accent colors can be used wherever you wish to add more contrasting color to your UI.


### AccentMainColor


This is the main interface accent color, and generally the most vibrant. With High Contrast color schemes, this will be the same as AccentBackgroundColor.
Accent colors can be used wherever you wish to add more contrasting color to your UI.


### AccentSecondaryColor


This is the secondary interface accent color, which can be used to differentiate regions of a user interface by color.
Do not use this with High Contrast color schemes (use **SolidShineUi.ColorScheme.IsHighContrast** to check if this color scheme is a high contrast theme.
Accent colors can be used wherever you wish to add more contrasting color to your UI.


### AccentSecondHighlightColor


The accent color used for when certain elements have focus or have the mouse over them; this is a lighter color than the main color, and is generally used by many UI elements.
Accent colors can be used wherever you wish to add more contrasting color to your UI.


### AccentSelectionColor


The accent color used for when certain elements are being clicked on; this a darker color than the main color, and is generally used for the caption buttons of a window.
Accent colors can be used wherever you wish to add more contrasting color to your UI.


### AccentThirdHighlightColor


The accent color used for when certain elements are being clicked on; this is a lighter color than the main color, and is generally used by many UI elements.
Accent colors can be used wherever you wish to add more contrasting color to your UI.


### BackgroundColor


The primary background color of a window or pane.


### BorderColor


The color used for the borders of elements and windows.


### DarkDisabledColor


The color to display for items that are disabled or not usable. This color is primarily used for the borders and foregrounds of disabled elements.


### ForegroundColor


The main color used for foreground elements, such as text. Ideally, this color should contrast greatly against the background colors and also the main color.


### HighlightColor


The color used for when certain elements have focus or have the mouse over them; this is a darker color than the main color, and is generally used for the caption buttons of a window.


### IsHighContrast


Get or set whether this is a high-contrast color scheme. Some controls will differ their appearnce if this color scheme is a high contrast one.


### ItemColor


This color is not used in Solid Shine UI, and is included for backwards compatibility reasons. You can utilize this color for your own custom needs, if desired.


### LightBackgroundColor


The color used for the background of certain elements. This background color is lighter than the main background color.


### LightDisabledColor


The color to display for items that are disabled or not usable. This color is primarily used for the backgrounds of disabled elements.


### MainColor


This is the main interface color, and generally the most vibrant. Despite the name, this color should not be used too commonly. With High Contrast color schemes, this will be the same as BackgroundColor.


### MenusUseAccent


Determine if menus should use some accent colors while highlighting items.


### SecondaryColor


This is the secondary interface color, which can be used to differentiate regions of a user interface by color.
Do not use this with High Contrast color schemes (use **SolidShineUi.ColorScheme.IsHighContrast** to check if this color scheme is a high contrast theme.


### SecondHighlightColor


The color used for when certain elements have focus or have the mouse over them; this is a lighter color than the main color, and is generally used by many UI elements.


### SelectionColor


The color used for when certain elements are being clicked on; this a darker color than the main color, and is generally used for the caption buttons of a window.


### ThirdHighlightColor


The color used for when certain elements are being clicked on; this is a lighter color than the main color, and is generally used by many UI elements.


### WindowInactiveColor


This color is used for the titlebar of windows, while they are inactive (as in, does not have focus).


### WindowTitleBarColor


This color is used for the title bar of windows, while they are active (as in, in the foreground and with focus).


### WindowTitleBarTextColor


This color is used for the text in the title bar of windows, as well as for the caption buttons' icons.


## Methods

### CreateDarkTheme


Create a premade dark theme color scheme. Darker gray colors are used.

### CreateDarkTheme(System.Windows.Media.Color)


Create a premade dark theme color scheme. Darker gray colors are used, and a custom accent color can be provided to add some more color.

**Parameter:**
_accentColor_: The accent color to use with the dark theme, to add more color to certain elements.

### CreateLightTheme


Create a premade light theme color scheme. Lighter gray colors are used.

### CreateLightTheme(System.Windows.Media.Color)


Create a premade light theme color scheme. Lighter gray colors are used, and a custom accent color can be provided to add some more color.

**Parameter:**
_accentColor_: The accent color to use with the light theme, to add more color to certain elements.

### GetHighContrastScheme(SolidShineUi.HighContrastOption)


Create a color scheme with high-contrast colors, based upon one of the available options.

**Parameter:**
_hco_: The high-contrast scheme option to create.

