[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ColorScheme.md)
 
# ColorScheme `class`

## Description
A collection of colors and other settings that can be used to set the color and appearance of various Solid Shine UI controls.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.ColorScheme[[ColorScheme]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Color` | [`AccentBackgroundColor`](#accentbackgroundcolor)<br>The primary background accent color of a window or pane.<br>            Accent colors can be used wherever you wish to add more contrasting color to your UI. | `get, set` |
| `Color` | [`AccentBorderColor`](#accentbordercolor)<br>The accent color used for the borders of elements and windows.<br>            Accent colors can be used wherever you wish to add more contrasting color to your UI. | `get, set` |
| `Color` | [`AccentHighlightColor`](#accenthighlightcolor)<br>The accent color used for when certain elements have focus or have the mouse over them; this is a darker color than the main color, and is generally used for the caption buttons of a window.<br>            Accent colors can be used wherever you wish to add more contrasting color to your UI. | `get, set` |
| `Color` | [`AccentLightBackgroundColor`](#accentlightbackgroundcolor)<br>The accent color used for the background of certain elements. This background color is lighter than the main background color.<br>            Accent colors can be used wherever you wish to add more contrasting color to your UI. | `get, set` |
| `Color` | [`AccentMainColor`](#accentmaincolor)<br>This is the main interface accent color, and generally the most vibrant. With High Contrast color schemes, this will be the same as AccentBackgroundColor.<br>            Accent colors can be used wherever you wish to add more contrasting color to your UI. | `get, set` |
| `Color` | [`AccentSecondHighlightColor`](#accentsecondhighlightcolor)<br>The accent color used for when certain elements have focus or have the mouse over them; this is a lighter color than the main color, and is generally used by many UI elements.<br>            Accent colors can be used wherever you wish to add more contrasting color to your UI. | `get, set` |
| `Color` | [`AccentSecondaryColor`](#accentsecondarycolor)<br>This is the secondary interface accent color, which can be used to differentiate regions of a user interface by color.<br>            Do not use this with High Contrast color schemes (use [ColorScheme](ColorScheme).[IsHighContrast](#ishighcontrast) to check if this color scheme is a high contrast theme.<br>            Accent colors can be used wherever you wish to add more contrasting color to your UI. | `get, set` |
| `Color` | [`AccentSelectionColor`](#accentselectioncolor)<br>The accent color used for when certain elements are being clicked on; this a darker color than the main color, and is generally used for the caption buttons of a window.<br>            Accent colors can be used wherever you wish to add more contrasting color to your UI. | `get, set` |
| `Color` | [`AccentThirdHighlightColor`](#accentthirdhighlightcolor)<br>The accent color used for when certain elements are being clicked on; this is a lighter color than the main color, and is generally used by many UI elements.<br>            Accent colors can be used wherever you wish to add more contrasting color to your UI. | `get, set` |
| `Color` | [`BackgroundColor`](#backgroundcolor)<br>The primary background color of a window or pane. | `get, set` |
| `Color` | [`BorderColor`](#bordercolor)<br>The color used for the borders of elements and windows. | `get, set` |
| `Color` | [`DarkDisabledColor`](#darkdisabledcolor)<br>The color to display for items that are disabled or not usable. This color is primarily used for the borders and foregrounds of disabled elements. | `get, set` |
| `Color` | [`ForegroundColor`](#foregroundcolor)<br>The main color used for foreground elements, such as text. Ideally, this color should contrast greatly against the background colors and also the main color. | `get, set` |
| `Color` | [`HighlightColor`](#highlightcolor)<br>The color used for when certain elements have focus or have the mouse over them; this is a darker color than the main color, and is generally used for the caption buttons of a window. | `get, set` |
| `bool` | [`IsHighContrast`](#ishighcontrast)<br>Get or set whether this is a high-contrast color scheme. Some controls will differ their appearnce if this color scheme is a high contrast one. | `get, set` |
| `Color` | [`ItemColor`](#itemcolor)<br>This color is not used in Solid Shine UI, and is included for backwards compatibility reasons. You can utilize this color for your own custom needs, if desired. | `get, set` |
| `Color` | [`LightBackgroundColor`](#lightbackgroundcolor)<br>The color used for the background of certain elements. This background color is lighter than the main background color. | `get, set` |
| `Color` | [`LightDisabledColor`](#lightdisabledcolor)<br>The color to display for items that are disabled or not usable. This color is primarily used for the backgrounds of disabled elements. | `get, set` |
| `Color` | [`MainColor`](#maincolor)<br>This is the main interface color, and generally the most vibrant. Despite the name, this color should not be used too commonly. With High Contrast color schemes, this will be the same as BackgroundColor. | `get, set` |
| `bool` | [`MenusUseAccent`](#menususeaccent)<br>Determine if menus should use some accent colors while highlighting items. | `get, set` |
| `Color` | [`SecondHighlightColor`](#secondhighlightcolor)<br>The color used for when certain elements have focus or have the mouse over them; this is a lighter color than the main color, and is generally used by many UI elements. | `get, set` |
| `Color` | [`SecondaryColor`](#secondarycolor)<br>This is the secondary interface color, which can be used to differentiate regions of a user interface by color.<br>            Do not use this with High Contrast color schemes (use [ColorScheme](ColorScheme).[IsHighContrast](#ishighcontrast) to check if this color scheme is a high contrast theme. | `get, set` |
| `Color` | [`SelectionColor`](#selectioncolor)<br>The color used for when certain elements are being clicked on; this a darker color than the main color, and is generally used for the caption buttons of a window. | `get, set` |
| `Color` | [`ThirdHighlightColor`](#thirdhighlightcolor)<br>The color used for when certain elements are being clicked on; this is a lighter color than the main color, and is generally used by many UI elements. | `get, set` |
| `Color` | [`WindowInactiveColor`](#windowinactivecolor)<br>This color is used for the titlebar of windows, while they are inactive (as in, does not have focus). | `get, set` |
| `Color` | [`WindowTitleBarColor`](#windowtitlebarcolor)<br>This color is used for the title bar of windows, while they are active (as in, in the foreground and with focus). | `get, set` |
| `Color` | [`WindowTitleBarTextColor`](#windowtitlebartextcolor)<br>This color is used for the text in the title bar of windows, as well as for the caption buttons' icons. | `get, set` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| [`ColorScheme`](ColorScheme) | [`CreateDarkTheme`](#createdarktheme-12)(`...`)<br>Create a premade dark theme color scheme. Darker gray colors are used. |
| [`ColorScheme`](ColorScheme) | [`CreateLightTheme`](#createlighttheme-12)(`...`)<br>Create a premade light theme color scheme. Lighter gray colors are used. |
| [`ColorScheme`](ColorScheme) | [`GetHighContrastScheme`](#gethighcontrastscheme)([`HighContrastOption`](./GeneratedDocs/HighContrastOption) hco)<br>Create a color scheme with high-contrast colors, based upon one of the available options. |

## Details
### Summary
A collection of colors and other settings that can be used to set the color and appearance of various Solid Shine UI controls.

### Constructors
#### ColorScheme [1/3]
```csharp
public ColorScheme()
```
##### Summary
Create a color scheme with no colors preset; default values are all grey. Can be used to custom build a scheme color by color.

#### ColorScheme [2/3]
```csharp
public ColorScheme(Color mainColor)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | mainColor | The main base color for this color scheme. |

##### Summary
Create a color scheme with a single preset color as the basis. All other colors in the scheme are based off this color.

#### ColorScheme [3/3]
```csharp
public ColorScheme(Color mainColor, Color accentColor)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | mainColor | The main base color for this color scheme. |
| `Color` | accentColor | The base color to use as the accent color for this color scheme. |

##### Summary
Create a color scheme with a preset color for the basis, and an additional preset color to use as a secondary accent. All other colors are based off one of these two colors.

### Methods
#### CreateLightTheme [1/2]
```csharp
public static ColorScheme CreateLightTheme()
```
##### Summary
Create a premade light theme color scheme. Lighter gray colors are used.

##### Returns


#### CreateLightTheme [2/2]
```csharp
public static ColorScheme CreateLightTheme(Color accentColor)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | accentColor | The accent color to use with the light theme, to add more color to certain elements. |

##### Summary
Create a premade light theme color scheme. Lighter gray colors are used, and a custom accent color can be provided to add some more color.

##### Returns


#### CreateDarkTheme [1/2]
```csharp
public static ColorScheme CreateDarkTheme()
```
##### Summary
Create a premade dark theme color scheme. Darker gray colors are used.

##### Returns


#### CreateDarkTheme [2/2]
```csharp
public static ColorScheme CreateDarkTheme(Color accentColor)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | accentColor | The accent color to use with the dark theme, to add more color to certain elements. |

##### Summary
Create a premade dark theme color scheme. Darker gray colors are used, and a custom accent color can be provided to add some more color.

##### Returns


#### GetHighContrastScheme
```csharp
public static ColorScheme GetHighContrastScheme(HighContrastOption hco)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`HighContrastOption`](./GeneratedDocs/HighContrastOption) | hco | The high-contrast scheme option to create. |

##### Summary
Create a color scheme with high-contrast colors, based upon one of the available options.

##### Returns


### Properties
#### IsHighContrast
```csharp
public bool IsHighContrast { get; set; }
```
##### Summary
Get or set whether this is a high-contrast color scheme. Some controls will differ their appearnce if this color scheme is a high contrast one.

#### MainColor
```csharp
public Color MainColor { get; set; }
```
##### Summary
This is the main interface color, and generally the most vibrant. Despite the name, this color should not be used too commonly. With High Contrast color schemes, this will be the same as BackgroundColor.

#### SecondaryColor
```csharp
public Color SecondaryColor { get; set; }
```
##### Summary
This is the secondary interface color, which can be used to differentiate regions of a user interface by color.
            Do not use this with High Contrast color schemes (use [ColorScheme](ColorScheme).[IsHighContrast](#ishighcontrast) to check if this color scheme is a high contrast theme.

#### BackgroundColor
```csharp
public Color BackgroundColor { get; set; }
```
##### Summary
The primary background color of a window or pane.

#### SelectionColor
```csharp
public Color SelectionColor { get; set; }
```
##### Summary
The color used for when certain elements are being clicked on; this a darker color than the main color, and is generally used for the caption buttons of a window.

#### HighlightColor
```csharp
public Color HighlightColor { get; set; }
```
##### Summary
The color used for when certain elements have focus or have the mouse over them; this is a darker color than the main color, and is generally used for the caption buttons of a window.

#### BorderColor
```csharp
public Color BorderColor { get; set; }
```
##### Summary
The color used for the borders of elements and windows.

#### SecondHighlightColor
```csharp
public Color SecondHighlightColor { get; set; }
```
##### Summary
The color used for when certain elements have focus or have the mouse over them; this is a lighter color than the main color, and is generally used by many UI elements.

#### ThirdHighlightColor
```csharp
public Color ThirdHighlightColor { get; set; }
```
##### Summary
The color used for when certain elements are being clicked on; this is a lighter color than the main color, and is generally used by many UI elements.

#### LightBackgroundColor
```csharp
public Color LightBackgroundColor { get; set; }
```
##### Summary
The color used for the background of certain elements. This background color is lighter than the main background color.

#### ForegroundColor
```csharp
public Color ForegroundColor { get; set; }
```
##### Summary
The main color used for foreground elements, such as text. Ideally, this color should contrast greatly against the background colors and also the main color.

#### ItemColor
```csharp
public Color ItemColor { get; set; }
```
##### Summary
This color is not used in Solid Shine UI, and is included for backwards compatibility reasons. You can utilize this color for your own custom needs, if desired.

#### LightDisabledColor
```csharp
public Color LightDisabledColor { get; set; }
```
##### Summary
The color to display for items that are disabled or not usable. This color is primarily used for the backgrounds of disabled elements.

#### DarkDisabledColor
```csharp
public Color DarkDisabledColor { get; set; }
```
##### Summary
The color to display for items that are disabled or not usable. This color is primarily used for the borders and foregrounds of disabled elements.

#### AccentMainColor
```csharp
public Color AccentMainColor { get; set; }
```
##### Summary
This is the main interface accent color, and generally the most vibrant. With High Contrast color schemes, this will be the same as AccentBackgroundColor.
            Accent colors can be used wherever you wish to add more contrasting color to your UI.

#### AccentSecondaryColor
```csharp
public Color AccentSecondaryColor { get; set; }
```
##### Summary
This is the secondary interface accent color, which can be used to differentiate regions of a user interface by color.
            Do not use this with High Contrast color schemes (use [ColorScheme](ColorScheme).[IsHighContrast](#ishighcontrast) to check if this color scheme is a high contrast theme.
            Accent colors can be used wherever you wish to add more contrasting color to your UI.

#### AccentBackgroundColor
```csharp
public Color AccentBackgroundColor { get; set; }
```
##### Summary
The primary background accent color of a window or pane.
            Accent colors can be used wherever you wish to add more contrasting color to your UI.

#### AccentHighlightColor
```csharp
public Color AccentHighlightColor { get; set; }
```
##### Summary
The accent color used for when certain elements have focus or have the mouse over them; this is a darker color than the main color, and is generally used for the caption buttons of a window.
            Accent colors can be used wherever you wish to add more contrasting color to your UI.

#### AccentSelectionColor
```csharp
public Color AccentSelectionColor { get; set; }
```
##### Summary
The accent color used for when certain elements are being clicked on; this a darker color than the main color, and is generally used for the caption buttons of a window.
            Accent colors can be used wherever you wish to add more contrasting color to your UI.

#### AccentBorderColor
```csharp
public Color AccentBorderColor { get; set; }
```
##### Summary
The accent color used for the borders of elements and windows.
            Accent colors can be used wherever you wish to add more contrasting color to your UI.

#### AccentSecondHighlightColor
```csharp
public Color AccentSecondHighlightColor { get; set; }
```
##### Summary
The accent color used for when certain elements have focus or have the mouse over them; this is a lighter color than the main color, and is generally used by many UI elements.
            Accent colors can be used wherever you wish to add more contrasting color to your UI.

#### AccentThirdHighlightColor
```csharp
public Color AccentThirdHighlightColor { get; set; }
```
##### Summary
The accent color used for when certain elements are being clicked on; this is a lighter color than the main color, and is generally used by many UI elements.
            Accent colors can be used wherever you wish to add more contrasting color to your UI.

#### AccentLightBackgroundColor
```csharp
public Color AccentLightBackgroundColor { get; set; }
```
##### Summary
The accent color used for the background of certain elements. This background color is lighter than the main background color.
            Accent colors can be used wherever you wish to add more contrasting color to your UI.

#### WindowTitleBarColor
```csharp
public Color WindowTitleBarColor { get; set; }
```
##### Summary
This color is used for the title bar of windows, while they are active (as in, in the foreground and with focus).

#### WindowTitleBarTextColor
```csharp
public Color WindowTitleBarTextColor { get; set; }
```
##### Summary
This color is used for the text in the title bar of windows, as well as for the caption buttons' icons.

#### WindowInactiveColor
```csharp
public Color WindowInactiveColor { get; set; }
```
##### Summary
This color is used for the titlebar of windows, while they are inactive (as in, does not have focus).

#### MenusUseAccent
```csharp
public bool MenusUseAccent { get; set; }
```
##### Summary
Determine if menus should use some accent colors while highlighting items.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
