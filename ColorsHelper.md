ColorsHelper
============

```
SolidShineUi.ColorsHelper
```

Contains a collection of helper functions in relation to colors.


## Properties

### Blue

A preselected color, good to use for a color scheme. Has hex string 168FE5.

### Cyan

A preselected color, good to use for a color scheme. Has hex string 00AEDB.

### GrayBlue

A preselected color. Has hex string 5C8ED3.

### Yellow

A preselected color, good to use for a color scheme. Has hex string FFBE00.

### Orange

A preselected color, good to use for a color scheme. Has hex string FF7000.

### Red

A preselected color, good to use for a color scheme. Has hex string E34234.

### SkyBlue

A preselected color, good to use for a color scheme. Has hex string 93D2FA.

### Pink

A preselected color, good to use for a color scheme. Has hex string FDBCB9.

### Green

A preselected color, good to use for a color scheme. Has hex string 228B22.

### DullGreen

A preselected color, good to use for a color scheme. Has hex string 21B17E.

### LightGreen

A preselected color, good to use for a color scheme. Has hex string 74C365.

### GrayGreen

A preselected color, good to use for a color scheme. Has hex string 6C7C59.

### LightViolet

A preselected color, good to use for a color scheme. Has hex string 947CFB.

### Violet

A preselected color, good to use for a color scheme. Has hex string 7F66AF.

### Purple

A preselected color, good to use for a color scheme. Has hex string B571C7.

### Gray

A preselected color, good to use for a color scheme. Has hex string 808080.

### RedBrown

A preselected color, good to use for a color scheme. Has hex string 954535.

### Salmon

A preselected color, good to use for a color scheme. Has hex string D95E40.

### Brown

A preselected color, good to use for a color scheme. Has hex string B05010.

### White

A preselected color. Has hex string FFFFFF.

### Black

A preselected color. Has hex string 000000.

### LightGray

A preselected color, good to use for a color scheme. Has hex string C0C0C0.

### Olive

A preselected color. Has hex string 808000.

### DarkGray

A preselected color, good to use for a color scheme. Has hex string 666666.

### Gold

A preselected color. Has hex string FFC22C.

### HighContrastLightBlue

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 1AEBFF.

### HighContrastPurple

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 37006E.

### HighContrastLightPurple

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 9B7FB6.

### HighContrastGreen

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 00FF00.

### HighContrastLightGreen

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 81FF81.

### HighContrastBlue

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 0000FF.

### HighContrastGray

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string C0C0C0.

### HighContrastRed

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 900000.

## Methods

### CreateFromRgb(System.Byte,System.Byte,System.Byte)


Create a color based upon RGB values.

**Parameters:**
_r_: The red value of the color.

_g_: The green value of the color.

_b_: The blue value of the color.


### CreateFromArgb(System.Byte,System.Byte,System.Byte,System.Byte)


Create a color based upon RGB values, with alpha transparency as well.

**Parameters:**
_a_: The alpha value (transparency) of the color.

_r_: The red value of the color.

_g_: The green value of the color.

_b_: The blue value of the color.


### CreateFromHex(System.String)


Create a color based upon a hex string.

**Parameters:**
_hex_: The hex string. Should have 3, 6, or 8 characters (i.e. "FFF", "FF00FF", or "FF00FF00"). The starting hash is also allowed (such as "#FF00FF").


**Exceptions:**
_System.FormatException_: Thrown if the string is not a hex string, or incorrectly formatted (including if the string is not of the length 3, 6, or 8).

### ToHexString(System.Windows.Media.Color)


Returns an RGB hex triplet string that corresponds to this color. Note that A (alpha) is dropped.

**Parameters:**
_color_: The color to convert to a hex string.


### Blend(System.Windows.Media.Color,System.Windows.Media.Color,System.Double)

Blends the specified colors together.
**Parameters:**
_color_: Color to blend onto the background color.

_backColor_: Color to blend the other color onto.

_amount_: How much of <paramref name="color" /> to keep,
            “on top of” <paramref name="backColor" />. Must be between 0 and 1.


### ToHSV(System.Windows.Media.Color,System.Double@,System.Double@,System.Double@)


Get the HSV values for a particular color.

**Parameters:**
_color_: The color to convert to HSV.

_hue_: The hue value of the color.

_saturation_: The saturation value of the color.

_value_: The value (also known as brightness) value of the color.


### CreateFromHSV(System.Double,System.Double,System.Double)


Create a color based upon HSV values.

**Parameters:**
_hue_: The hue of the color.

_saturation_: The saturation of the color.

_value_: The value of the color.


### GetX11Color(System.String)


Get a color from the X11 Color table (<c>System.Windows.Media.Colors</c>) with a particular name.

**Parameters:**
_colorName_: The name of the color to get.


**Exceptions:**
_System.ArgumentException_: Thrown if there is no X11 color with that name.

**Remarks:**
Make sure to enter the name as it appears in the class <c>System.Windows.Media.Colors</c>, with no spaces or alternate spellings.

### ToBrush(System.Windows.Media.Color)


Get a SolidColorBrush for this color.

### GetHexString(System.Windows.Media.Color)


Get a hex triplet string for this color. Does not include the hash symbol.

### GetInversion(System.Windows.Media.Color)


Get the color that is the invert of this color. The A (alpha) value of the color is also kept.

