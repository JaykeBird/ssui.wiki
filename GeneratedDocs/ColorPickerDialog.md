[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ColorPickerDialog.md)
 
# ColorPickerDialog `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.ColorPickerDialog[[ColorPickerDialog]]
  SolidShineUi.FlatWindow[[FlatWindow]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.ColorPickerDialog
SolidShineUi.FlatWindow --> SolidShineUi.ColorPickerDialog
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`CancelButtonLabel`](#cancelbuttonlabel)<br>Get or set the label to display on the "Invert" button in the Sliders tab; clicking this button inverts the current color. Default is "Invert". | `get, set` |
| `string` | [`CurrentColorLabel`](#currentcolorlabel)<br>Get or set the label to display next to the current/preset color (as in, the color that the dialog was loaded with). Default is "Current Color:". | `get, set` |
| `bool` | [`DialogResult`](#dialogresult)<br>Get or set the result of this dialog when closed. Set to true when the user clicks OK. | `get, set` |
| `string` | [`ImageTabTitle`](#imagetabtitle)<br>Get or set the title of the From Image tab. Default is "From Image". | `get, set` |
| `string` | [`InvertButtonLabel`](#invertbuttonlabel)<br>Get or set the label to display on the "Invert" button in the Sliders tab; clicking this button inverts the current color. Default is "Invert". | `get, set` |
| `string` | [`OkButtonLabel`](#okbuttonlabel)<br>Get or set the label to display on the "Invert" button in the Sliders tab; clicking this button inverts the current color. Default is "Invert". | `get, set` |
| `string` | [`PaletteFileTabTitle`](#palettefiletabtitle)<br>Get or set the title of the Palette File tab. Default is "Palette File". | `get, set` |
| `Color` | [`SelectedColor`](#selectedcolor)<br>Get or set the color that is selected in the dialog. | `get` |
| `string` | [`SelectedColorLabel`](#selectedcolorlabel)<br>Get or set the label to display next to the currently selected color. Default is "Selected Color:". | `get, set` |
| `bool` | [`ShowImageTab`](#showimagetab)<br>Get or set if the From Image tab is visible in the dialog. | `get, set` |
| `bool` | [`ShowPaletteFileTab`](#showpalettefiletab)<br>Get or set if the Palette File tab is visible in the dialog. | `get, set` |
| `bool` | [`ShowSlidersTab`](#showsliderstab)<br>Get or set if the Sliders tab is visible in the dialog. | `get, set` |
| `bool` | [`ShowSwatchesTab`](#showswatchestab)<br>Get or set if the Swatches tab is visible in the dialog. | `get, set` |
| `bool` | [`ShowTransparencyControls`](#showtransparencycontrols)<br>Get or set if transparency controls should be shown in the dialog. If true, then the user will be able to select and change the transparency (alpha) value of the selected color. | `get, set` |
| `string` | [`SlidersTabTitle`](#sliderstabtitle)<br>Get or set the title of the Sliders tab. Default is "Sliders". | `get, set` |
| `bool` | [`SwatchesResetTransparency`](#swatchesresettransparency)<br>Get or set if clicking on a swatch in the Swatches tab resets the transparency (alpha) value to 255, or totally opaque. If not, the transparency value remains unchanged. | `get, set` |
| `string` | [`SwatchesTabTitle`](#swatchestabtitle)<br>Get or set the title of the Swatches tab. Default is "Swatches". | `get, set` |
| `string` | [`TransparencyLabel`](#transparencylabel)<br>Get or set the label to display next to the Transparency slider. Default is "Transparency:". | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |

#### Internal  methods
| Returns | Name |
| --- | --- |
| `Delegate` | [`_CreateDelegate`](#createdelegate)(`Type` delegateType, `string` handler) |

## Details
### Inheritance
 - `IComponentConnector`
 - [
`FlatWindow`
](./GeneratedDocs/FlatWindow)

### Constructors
#### ColorPickerDialog [1/3]
```csharp
public ColorPickerDialog()
```
##### Summary
Create a ColorPickerDialog. Please use the constructor with the ColorScheme argument.

#### ColorPickerDialog [2/3]
```csharp
public ColorPickerDialog(ColorScheme cs)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The ColorScheme to use with this dialog. |

##### Summary
Create a ColorPickerDialog.

#### ColorPickerDialog [3/3]
```csharp
public ColorPickerDialog(ColorScheme cs, Color color)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The ColorScheme to use with this dialog. |
| `Color` | color | The Color to preset as the selected color (i.e. as an existing or default value). |

##### Summary
Create a ColorPickerDialog.

### Methods
#### InitializeComponent
```csharp
public virtual void InitializeComponent()
```
##### Summary
InitializeComponent

#### _CreateDelegate
```csharp
internal Delegate _CreateDelegate(Type delegateType, string handler)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | delegateType |   |
| `string` | handler |   |

### Properties
#### SelectedColor
```csharp
public Color SelectedColor { get; }
```
##### Summary
Get or set the color that is selected in the dialog.

#### DialogResult
```csharp
public bool DialogResult { get; set; }
```
##### Summary
Get or set the result of this dialog when closed. Set to true when the user clicks OK.

#### ShowSwatchesTab
```csharp
public bool ShowSwatchesTab { get; set; }
```
##### Summary
Get or set if the Swatches tab is visible in the dialog.

#### ShowSlidersTab
```csharp
public bool ShowSlidersTab { get; set; }
```
##### Summary
Get or set if the Sliders tab is visible in the dialog.

#### ShowImageTab
```csharp
public bool ShowImageTab { get; set; }
```
##### Summary
Get or set if the From Image tab is visible in the dialog.

#### ShowPaletteFileTab
```csharp
public bool ShowPaletteFileTab { get; set; }
```
##### Summary
Get or set if the Palette File tab is visible in the dialog.

#### SwatchesTabTitle
```csharp
public string SwatchesTabTitle { get; set; }
```
##### Summary
Get or set the title of the Swatches tab. Default is "Swatches".

#### SlidersTabTitle
```csharp
public string SlidersTabTitle { get; set; }
```
##### Summary
Get or set the title of the Sliders tab. Default is "Sliders".

#### ImageTabTitle
```csharp
public string ImageTabTitle { get; set; }
```
##### Summary
Get or set the title of the From Image tab. Default is "From Image".

#### PaletteFileTabTitle
```csharp
public string PaletteFileTabTitle { get; set; }
```
##### Summary
Get or set the title of the Palette File tab. Default is "Palette File".

#### ShowTransparencyControls
```csharp
public bool ShowTransparencyControls { get; set; }
```
##### Summary
Get or set if transparency controls should be shown in the dialog. If true, then the user will be able to select and change the transparency (alpha) value of the selected color.

#### SwatchesResetTransparency
```csharp
public bool SwatchesResetTransparency { get; set; }
```
##### Summary
Get or set if clicking on a swatch in the Swatches tab resets the transparency (alpha) value to 255, or totally opaque. If not, the transparency value remains unchanged.

#### TransparencyLabel
```csharp
public string TransparencyLabel { get; set; }
```
##### Summary
Get or set the label to display next to the Transparency slider. Default is "Transparency:".

#### SelectedColorLabel
```csharp
public string SelectedColorLabel { get; set; }
```
##### Summary
Get or set the label to display next to the currently selected color. Default is "Selected Color:".

#### CurrentColorLabel
```csharp
public string CurrentColorLabel { get; set; }
```
##### Summary
Get or set the label to display next to the current/preset color (as in, the color that the dialog was loaded with). Default is "Current Color:".

#### InvertButtonLabel
```csharp
public string InvertButtonLabel { get; set; }
```
##### Summary
Get or set the label to display on the "Invert" button in the Sliders tab; clicking this button inverts the current color. Default is "Invert".

#### OkButtonLabel
```csharp
public string OkButtonLabel { get; set; }
```
##### Summary
Get or set the label to display on the "Invert" button in the Sliders tab; clicking this button inverts the current color. Default is "Invert".

#### CancelButtonLabel
```csharp
public string CancelButtonLabel { get; set; }
```
##### Summary
Get or set the label to display on the "Invert" button in the Sliders tab; clicking this button inverts the current color. Default is "Invert".

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
