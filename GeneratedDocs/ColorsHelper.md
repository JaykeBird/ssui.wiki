[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ColorsHelper.md)
 
ColorsHelper
============

```
SolidShineUi.ColorsHelper
```

Contains a collection of helper functions in relation to colors.


## Properties

### Black

A preselected color. Has hex string 000000.

### Blue

A preselected color, good to use for a color scheme. Has hex string 168FE5.

### Brown

A preselected color, good to use for a color scheme. Has hex string B05010.

### Cyan

A preselected color, good to use for a color scheme. Has hex string 00AEDB.

### DarkGray

A preselected color, good to use for a color scheme. Has hex string 666666.

### DullGreen

A preselected color, good to use for a color scheme. Has hex string 21B17E.

### Gold

A preselected color. Has hex string FFC22C.

### Gray

A preselected color, good to use for a color scheme. Has hex string 808080.

### GrayBlue

A preselected color. Has hex string 5C8ED3.

### GrayGreen

A preselected color, good to use for a color scheme. Has hex string 6C7C59.

### Green

A preselected color, good to use for a color scheme. Has hex string 228B22.

### HighContrastBlue

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 0000FF.

### HighContrastGray

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string C0C0C0.

### HighContrastGreen

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 00FF00.

### HighContrastLightBlue

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 1AEBFF.

### HighContrastLightGreen

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 81FF81.

### HighContrastLightPurple

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 9B7FB6.

### HighContrastPurple

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 37006E.

### HighContrastRed

A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 900000.

### LightGray

A preselected color, good to use for a color scheme. Has hex string C0C0C0.

### LightGreen

A preselected color, good to use for a color scheme. Has hex string 74C365.

### LightViolet

A preselected color, good to use for a color scheme. Has hex string 947CFB.

### Olive

A preselected color. Has hex string 808000.

### Orange

A preselected color, good to use for a color scheme. Has hex string FF7000.

### Pink

A preselected color, good to use for a color scheme. Has hex string FDBCB9.

### Purple

A preselected color, good to use for a color scheme. Has hex string B571C7.

### Red

A preselected color, good to use for a color scheme. Has hex string E34234.

### RedBrown

A preselected color, good to use for a color scheme. Has hex string 954535.

### Salmon

A preselected color, good to use for a color scheme. Has hex string D95E40.

### SkyBlue

A preselected color, good to use for a color scheme. Has hex string 93D2FA.

### Violet

A preselected color, good to use for a color scheme. Has hex string 7F66AF.

### White

A preselected color. Has hex string FFFFFF.

### Yellow

A preselected color, good to use for a color scheme. Has hex string FFBE00.

## Methods

### Blend(System.Windows.Media.Color, System.Windows.Media.Color, double)

Get a color by blending one color onto another color by a specified amount.
**Parameters:**

_color_: The color to blend onto the background color.

_backColor_: The color that is the background or base (that is being blended onto).

_amount_: How much of _color_ to blend onto _backColor_.
            Must be between 0 and 1: 0 leaves only the back color (new color blended in 0%), 0.5 is a perfect blend between the two colors, and 1 leaves only the new color (blended in 100%).


**Remarks:**

The alpha value of the new color will be 255 (opaque). No gamma correction is applied.


### CreateFromArgb(byte, byte, byte, byte)


Create a color based upon RGB values, with alpha transparency as well.

**Parameters:**

_a_: The alpha value (transparency) of the color.

_r_: The red value of the color.

_g_: The green value of the color.

_b_: The blue value of the color.


### CreateFromHex(string)


Create a color based upon a hex string.

**Parameter:**
_hex_: The hex string. Should have 3, 6, or 8 characters (i.e. "FFF", "FF00FF", or "FF00FF00"). The starting hash is also allowed (such as "#FF00FF").

**Exception:**
_System.FormatException_: Thrown if the string is not a hex string, or incorrectly formatted (including if the string is not of the length 3, 6, or 8).

**Remarks:**

Note that the expected format for the strings are RGB for 3-character and 6-character strings, and ARGB (with A first) for 8-character strings.
RGBA strings will be read incorrectly, so verify the format that another location displays/exports hex strings if you're experiencing unexpected results.


### CreateFromHSV(double, double, double)


Create a color based upon HSV values.

**Parameters:**

_hue_: The hue of the color.

_saturation_: The saturation of the color.

_value_: The value of the color.


### CreateFromRgb(byte, byte, byte)


Create a color based upon RGB values.

**Parameters:**

_r_: The red value of the color.

_g_: The green value of the color.

_b_: The blue value of the color.


### GetHexString(System.Windows.Media.Color)


Get a hex triplet string for this color. Does not include the hash symbol, nor the alpha value.

### GetInversion(System.Windows.Media.Color)


Get the color that is the invert of this color. The A (alpha) value of the color is also kept.

### GetX11Color(string)


Get a color from the X11 Color table (```System.Windows.Media.Colors```) with a particular name.

**Parameter:**
_colorName_: The name of the color to get.

**Exception:**
_System.ArgumentException_: Thrown if there is no X11 color with that name.

**Remarks:**
Make sure to enter the name as it appears in the class ```System.Windows.Media.Colors```, with no spaces or alternate spellings.

### ToBrush(System.Windows.Media.Color)


Get a new SolidColorBrush with this color.

### ToHexString(System.Windows.Media.Color)


Returns an RGB hex triplet string that corresponds to this color. Note that A (alpha) is dropped.

**Parameter:**
_color_: The color to convert to a hex string.

### ToHSV(System.Windows.Media.Color, _out_ double, _out_ double, _out_ double)


Get the HSV values for a particular color.

**Parameters:**

_color_: The color to convert to HSV.

_hue_: The hue value of the color.

_saturation_: The saturation value of the color.

_value_: The value (also known as brightness) value of the color.


