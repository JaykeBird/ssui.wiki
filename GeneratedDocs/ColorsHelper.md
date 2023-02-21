[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ColorsHelper.md)
 
# ColorsHelper `class`

## Description
Contains a collection of helper functions in relation to colors.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.ColorsHelper[[ColorsHelper]]
  end
```

## Members
### Properties
#### Public Static properties
| Type | Name | Methods |
| --- | --- | --- |
| `Color` | [`Black`](#black)<br>A preselected color. Has hex string 000000. | `get` |
| `Color` | [`Blue`](#blue)<br>A preselected color, good to use for a color scheme. Has hex string 168FE5. | `get` |
| `Color` | [`Brown`](#brown)<br>A preselected color, good to use for a color scheme. Has hex string B05010. | `get` |
| `Color` | [`Cyan`](#cyan)<br>A preselected color, good to use for a color scheme. Has hex string 00AEDB. | `get` |
| `Color` | [`DarkGray`](#darkgray)<br>A preselected color, good to use for a color scheme. Has hex string 666666. | `get` |
| `Color` | [`DullGreen`](#dullgreen)<br>A preselected color, good to use for a color scheme. Has hex string 21B17E. | `get` |
| `Color` | [`Gold`](#gold)<br>A preselected color. Has hex string FFC22C. | `get` |
| `Color` | [`Gray`](#gray)<br>A preselected color, good to use for a color scheme. Has hex string 808080. | `get` |
| `Color` | [`GrayBlue`](#grayblue)<br>A preselected color. Has hex string 5C8ED3. | `get` |
| `Color` | [`GrayGreen`](#graygreen)<br>A preselected color, good to use for a color scheme. Has hex string 6C7C59. | `get` |
| `Color` | [`Green`](#green)<br>A preselected color, good to use for a color scheme. Has hex string 228B22. | `get` |
| `Color` | [`HighContrastBlue`](#highcontrastblue)<br>A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 0000FF. | `get` |
| `Color` | [`HighContrastGray`](#highcontrastgray)<br>A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string C0C0C0. | `get` |
| `Color` | [`HighContrastGreen`](#highcontrastgreen)<br>A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 00FF00. | `get` |
| `Color` | [`HighContrastLightBlue`](#highcontrastlightblue)<br>A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 1AEBFF. | `get` |
| `Color` | [`HighContrastLightGreen`](#highcontrastlightgreen)<br>A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 81FF81. | `get` |
| `Color` | [`HighContrastLightPurple`](#highcontrastlightpurple)<br>A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 9B7FB6. | `get` |
| `Color` | [`HighContrastPurple`](#highcontrastpurple)<br>A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 37006E. | `get` |
| `Color` | [`HighContrastRed`](#highcontrastred)<br>A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 900000. | `get` |
| `Color` | [`LightGray`](#lightgray)<br>A preselected color, good to use for a color scheme. Has hex string C0C0C0. | `get` |
| `Color` | [`LightGreen`](#lightgreen)<br>A preselected color, good to use for a color scheme. Has hex string 74C365. | `get` |
| `Color` | [`LightViolet`](#lightviolet)<br>A preselected color, good to use for a color scheme. Has hex string 947CFB. | `get` |
| `Color` | [`Olive`](#olive)<br>A preselected color. Has hex string 808000. | `get` |
| `Color` | [`Orange`](#orange)<br>A preselected color, good to use for a color scheme. Has hex string FF7000. | `get` |
| `Color` | [`Pink`](#pink)<br>A preselected color, good to use for a color scheme. Has hex string FDBCB9. | `get` |
| `Color` | [`Purple`](#purple)<br>A preselected color, good to use for a color scheme. Has hex string B571C7. | `get` |
| `Color` | [`Red`](#red)<br>A preselected color, good to use for a color scheme. Has hex string E34234. | `get` |
| `Color` | [`RedBrown`](#redbrown)<br>A preselected color, good to use for a color scheme. Has hex string 954535. | `get` |
| `Color` | [`Salmon`](#salmon)<br>A preselected color, good to use for a color scheme. Has hex string D95E40. | `get` |
| `Color` | [`SkyBlue`](#skyblue)<br>A preselected color, good to use for a color scheme. Has hex string 93D2FA. | `get` |
| `Color` | [`Violet`](#violet)<br>A preselected color, good to use for a color scheme. Has hex string 7F66AF. | `get` |
| `Color` | [`White`](#white)<br>A preselected color. Has hex string FFFFFF. | `get` |
| `Color` | [`Yellow`](#yellow)<br>A preselected color, good to use for a color scheme. Has hex string FFBE00. | `get` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `Color` | [`Blend`](#blend)(`Color` color, `Color` backColor, `double` amount)<br>Get a color by blending one color onto another color by a specified amount. |
| `Color` | [`CreateFromArgb`](#createfromargb)(`byte` a, `byte` r, `byte` g, `byte` b)<br>Create a color based upon RGB values, with alpha transparency as well. |
| `Color` | [`CreateFromHSV`](#createfromhsv)(`double` hue, `double` saturation, `double` value)<br>Create a color based upon HSV values. |
| `Color` | [`CreateFromHex`](#createfromhex)(`string` hex)<br>Create a color based upon a hex string. |
| `Color` | [`CreateFromOle`](#createfromole)(`int` oleColor)<br>Create a color based upon an OLE color value. |
| `Color` | [`CreateFromRgb`](#createfromrgb)(`byte` r, `byte` g, `byte` b)<br>Create a color based upon RGB values. |
| `string` | [`GetHexString`](#gethexstring)(`Color` c)<br>Get a hex triplet string for this color. Does not include the hash symbol, nor the alpha value. |
| `string` | [`GetHexStringWithAlpha`](#gethexstringwithalpha)(`Color` c)<br>Get a hex string for this color, including the alpha value, as ARGB. Does not include the hash symbol. |
| `Color` | [`GetInversion`](#getinversion)(`Color` c)<br>Get the color that is the invert of this color. The A (alpha) value of the color is also kept. |
| `Color` | [`GetX11Color`](#getx11color)(`string` colorName)<br>Get a color from the X11 Color table ( `System.Windows.Media.Colors` ) with a particular name. |
| `SolidColorBrush` | [`ToBrush`](#tobrush)(`Color` c)<br>Get a new SolidColorBrush with this color. |
| `void` | [`ToHSV`](#tohsv)(`Color` color, out `double` hue, out `double` saturation, out `double` value) |
| `string` | [`ToHexString`](#tohexstring)(`Color` color)<br>Returns an RGB hex triplet string that corresponds to this color. Note that A (alpha) is dropped, please use [ColorsHelper](ColorsHelper).ToHexStringWithAlpha(System.Windows.Media.Color) to keep the A value as well.. |
| `string` | [`ToHexStringWithAlpha`](#tohexstringwithalpha)(`Color` color)<br>Returns an ARGB hex string that corresponds to this color. "A" refers to alpha, or transparency. |
| `int` | [`ToOleColor`](#toolecolor)(`Color` color)<br>Get the OLE color value that translates to this color. |

#### Internal Static methods
| Returns | Name |
| --- | --- |
| `Color` | [`AddValue`](#addvalue)(`double` h, `double` s, `double` v, `double` add) |

## Details
### Summary
Contains a collection of helper functions in relation to colors.

### Methods
#### CreateFromRgb
```csharp
public static Color CreateFromRgb(byte r, byte g, byte b)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `byte` | r | The red value of the color. |
| `byte` | g | The green value of the color. |
| `byte` | b | The blue value of the color. |

##### Summary
Create a color based upon RGB values.

##### Returns


#### CreateFromArgb
```csharp
public static Color CreateFromArgb(byte a, byte r, byte g, byte b)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `byte` | a | The alpha value (transparency) of the color. |
| `byte` | r | The red value of the color. |
| `byte` | g | The green value of the color. |
| `byte` | b | The blue value of the color. |

##### Summary
Create a color based upon RGB values, with alpha transparency as well.

##### Returns


#### CreateFromHex
```csharp
public static Color CreateFromHex(string hex)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | hex | The hex string. Should have 3, 6, or 8 characters (i.e. "FFF", "FF00FF", or "FF00FF00"). The starting hash is also allowed (such as "#FF00FF"). |

##### Summary
Create a color based upon a hex string.

##### Remarks
Note that the expected format for the strings are RGB for 3-character and 6-character strings, and ARGB (with A first) for 8-character strings.
            RGBA strings will be read incorrectly, so verify the format that another location displays/exports hex strings if you're experiencing unexpected results.

##### Exceptions
| Name | Description |
| --- | --- |
| FormatException | Thrown if the string is not a hex string, or incorrectly formatted (including if the string is not of the length 3, 6, or 8). |

#### CreateFromOle
```csharp
public static Color CreateFromOle(int oleColor)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | oleColor | The OLE color value to translate. |

##### Summary
Create a color based upon an OLE color value.

##### Remarks
Most modern programs will not have much use or need for the OLE color value, but Microsoft Office does still use this in some areas/APIs.

##### Returns
A color that is the translation of the OLE color value.

#### ToHexString
```csharp
public static string ToHexString(Color color)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | color | The color to convert to a hex string. |

##### Summary
Returns an RGB hex triplet string that corresponds to this color. Note that A (alpha) is dropped, please use [ColorsHelper](ColorsHelper).ToHexStringWithAlpha(System.Windows.Media.Color) to keep the A value as well..

#### ToHexStringWithAlpha
```csharp
public static string ToHexStringWithAlpha(Color color)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | color | The color to convert to a hex string. |

##### Summary
Returns an ARGB hex string that corresponds to this color. "A" refers to alpha, or transparency.

##### Remarks
Note that this returns ARGB, which is the same format that [ColorsHelper](ColorsHelper).CreateFromHex(System.String) supports.
            If using this string with another service, please make sure they import strings as ARGB, not RGBA.

#### ToOleColor
```csharp
public static int ToOleColor(Color color)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | color | The color to translate to an OLE color value. |

##### Summary
Get the OLE color value that translates to this color.

##### Remarks
Most modern programs will not have much use or need for the OLE color value, but Microsoft Office does still use this in some areas/APIs.

##### Returns
A color that is the translation of the OLE color value.

#### Blend
```csharp
public static Color Blend(Color color, Color backColor, double amount)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | color | The color to blend onto the background color. |
| `Color` | backColor | The color that is the background or base (that is being blended onto). |
| `double` | amount | How much of `color` to blend onto `backColor` .<br>            Must be between 0 and 1: 0 leaves only the back color (new color blended in 0%), 0.5 is a perfect blend between the two colors, and 1 leaves only the new color (blended in 100%). |

##### Summary
Get a color by blending one color onto another color by a specified amount.

##### Remarks
The alpha value of the new color will be 255 (opaque). No gamma correction is applied.

##### Returns
The color that is the result of blending the two colors together.

#### AddValue
```csharp
internal static Color AddValue(double h, double s, double v, double add)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `double` | h |   |
| `double` | s |   |
| `double` | v |   |
| `double` | add |   |

#### ToHSV
```csharp
public static void ToHSV(Color color, out double hue, out double saturation, out double value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | color |   |
| `out` `double` | hue |   |
| `out` `double` | saturation |   |
| `out` `double` | value |   |

#### CreateFromHSV
```csharp
public static Color CreateFromHSV(double hue, double saturation, double value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `double` | hue | The hue of the color. |
| `double` | saturation | The saturation of the color. |
| `double` | value | The value of the color. |

##### Summary
Create a color based upon HSV values.

##### Returns
Return a color that corresponds to these HSV values.

#### GetX11Color
```csharp
public static Color GetX11Color(string colorName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | colorName | The name of the color to get. |

##### Summary
Get a color from the X11 Color table ( `System.Windows.Media.Colors` ) with a particular name.

##### Remarks
Make sure to enter the name as it appears in the class `System.Windows.Media.Colors` , with no spaces or alternate spellings.

##### Returns
A Color that corresponds to that name.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException | Thrown if there is no X11 color with that name. |

#### ToBrush
```csharp
public static SolidColorBrush ToBrush(Color c)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | c |   |

##### Summary
Get a new SolidColorBrush with this color.

#### GetHexString
```csharp
public static string GetHexString(Color c)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | c |   |

##### Summary
Get a hex triplet string for this color. Does not include the hash symbol, nor the alpha value.

#### GetHexStringWithAlpha
```csharp
public static string GetHexStringWithAlpha(Color c)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | c |   |

##### Summary
Get a hex string for this color, including the alpha value, as ARGB. Does not include the hash symbol.

#### GetInversion
```csharp
public static Color GetInversion(Color c)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | c |   |

##### Summary
Get the color that is the invert of this color. The A (alpha) value of the color is also kept.

### Properties
#### Blue
```csharp
public static Color Blue { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string 168FE5.

#### Cyan
```csharp
public static Color Cyan { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string 00AEDB.

#### GrayBlue
```csharp
public static Color GrayBlue { get; }
```
##### Summary
A preselected color. Has hex string 5C8ED3.

#### Yellow
```csharp
public static Color Yellow { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string FFBE00.

#### Orange
```csharp
public static Color Orange { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string FF7000.

#### Red
```csharp
public static Color Red { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string E34234.

#### SkyBlue
```csharp
public static Color SkyBlue { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string 93D2FA.

#### Pink
```csharp
public static Color Pink { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string FDBCB9.

#### Green
```csharp
public static Color Green { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string 228B22.

#### DullGreen
```csharp
public static Color DullGreen { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string 21B17E.

#### LightGreen
```csharp
public static Color LightGreen { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string 74C365.

#### GrayGreen
```csharp
public static Color GrayGreen { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string 6C7C59.

#### LightViolet
```csharp
public static Color LightViolet { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string 947CFB.

#### Violet
```csharp
public static Color Violet { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string 7F66AF.

#### Purple
```csharp
public static Color Purple { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string B571C7.

#### Gray
```csharp
public static Color Gray { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string 808080.

#### RedBrown
```csharp
public static Color RedBrown { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string 954535.

#### Salmon
```csharp
public static Color Salmon { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string D95E40.

#### Brown
```csharp
public static Color Brown { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string B05010.

#### White
```csharp
public static Color White { get; }
```
##### Summary
A preselected color. Has hex string FFFFFF.

#### Black
```csharp
public static Color Black { get; }
```
##### Summary
A preselected color. Has hex string 000000.

#### LightGray
```csharp
public static Color LightGray { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string C0C0C0.

#### Olive
```csharp
public static Color Olive { get; }
```
##### Summary
A preselected color. Has hex string 808000.

#### DarkGray
```csharp
public static Color DarkGray { get; }
```
##### Summary
A preselected color, good to use for a color scheme. Has hex string 666666.

#### Gold
```csharp
public static Color Gold { get; }
```
##### Summary
A preselected color. Has hex string FFC22C.

#### HighContrastLightBlue
```csharp
public static Color HighContrastLightBlue { get; }
```
##### Summary
A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 1AEBFF.

#### HighContrastPurple
```csharp
public static Color HighContrastPurple { get; }
```
##### Summary
A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 37006E.

#### HighContrastLightPurple
```csharp
public static Color HighContrastLightPurple { get; }
```
##### Summary
A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 9B7FB6.

#### HighContrastGreen
```csharp
public static Color HighContrastGreen { get; }
```
##### Summary
A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 00FF00.

#### HighContrastLightGreen
```csharp
public static Color HighContrastLightGreen { get; }
```
##### Summary
A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 81FF81.

#### HighContrastBlue
```csharp
public static Color HighContrastBlue { get; }
```
##### Summary
A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 0000FF.

#### HighContrastGray
```csharp
public static Color HighContrastGray { get; }
```
##### Summary
A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string C0C0C0.

#### HighContrastRed
```csharp
public static Color HighContrastRed { get; }
```
##### Summary
A color used in high contrast color schemes, which mirrors Windows's high contrast themes. Has hex string 900000.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
