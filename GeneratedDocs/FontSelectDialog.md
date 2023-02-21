[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/FontSelectDialog.md)
 
# FontSelectDialog `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.FontSelectDialog[[FontSelectDialog]]
  SolidShineUi.FlatWindow[[FlatWindow]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.FontSelectDialog
SolidShineUi.FlatWindow --> SolidShineUi.FontSelectDialog
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`DialogResult`](#dialogresult)<br>Get or set the result of the dialog. Set to true if the user clicked OK. | `get, set` |
| `bool` | [`PreserveFontFallback`](#preservefontfallback)<br>If a font fallback sequence is defined in the FontFamily, preserve it even if the user changes the font. If preserved, only the first found font will be changed and the remaining values will be preserved. | `get, set` |
| `string` | [`PreviewText`](#previewtext)<br>Get or set the preview text displayed at the bottom of the dialog, to allow the user to see how their font selections look. | `get, set` |
| `FontFamily` | [`SelectedFontFamily`](#selectedfontfamily)<br>Get or set the font family selected in the dialog. | `get, set` |
| `double` | [`SelectedFontSize`](#selectedfontsize)<br>Get or set the selected font size in the dialog. | `get, set` |
| `FontStyle` | [`SelectedFontStyle`](#selectedfontstyle)<br>Get or set the selected font style in the dialog. | `get, set` |
| `FontWeight` | [`SelectedFontWeight`](#selectedfontweight)<br>Get or set the selected font weight in the dialog. | `get, set` |
| `TextDecorationCollection` | [`SelectedTextDecorations`](#selectedtextdecorations)<br>Get or set the selected text decorations in the dialog. | `get, set` |
| `bool` | [`ShowDecorations`](#showdecorations)<br>Get or set if the text decorations section of the dialog is visible. | `get, set` |
| `bool` | [`ShowSizes`](#showsizes)<br>Get or set if the font sizes section of the dialog is visible. | `get, set` |
| `bool` | [`ShowStyles`](#showstyles)<br>Get or set if the font styles section of the dialog is visible. | `get, set` |
| `bool` | [`ShowWeights`](#showweights)<br>Get or set if the font weights section of the dialog is visible. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |
| `void` | [`LoadFromControl`](#loadfromcontrol-12)(`...`)<br>Load in the selected values of this dialog from a control. |
| `void` | [`SetToControl`](#settocontrol-12)(`...`)<br>Set a control's font properties to match the selected values of the dialog. |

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
#### FontSelectDialog
```csharp
public FontSelectDialog()
```
##### Summary
Create a FontSelectDialog.

### Methods
#### LoadFromControl [1/2]
```csharp
public void LoadFromControl(Control element)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Control` | element | The control to load from. |

##### Summary
Load in the selected values of this dialog from a control.

##### Remarks
If the control is a TextBox, it will also load in the TextDecorations; otherwise, no text decorations are loaded.

#### LoadFromControl [2/2]
```csharp
public void LoadFromControl(TextBlock element)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `TextBlock` | element | The TextBlock to load from. |

##### Summary
Load in the selected values of this dialog from a TextBlock control.

#### SetToControl [1/2]
```csharp
public void SetToControl(Control element)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Control` | element | The control to set. |

##### Summary
Set a control's font properties to match the selected values of the dialog.

##### Remarks
If the control is a TextBox, it will also set the TextDecorations property.

#### SetToControl [2/2]
```csharp
public void SetToControl(TextBlock element)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `TextBlock` | element | The TextBlock to set. |

##### Summary
Set a TextBlock's font properties to match the selected values of the dialog.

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
#### DialogResult
```csharp
public bool DialogResult { get; set; }
```
##### Summary
Get or set the result of the dialog. Set to true if the user clicked OK.

#### PreserveFontFallback
```csharp
public bool PreserveFontFallback { get; set; }
```
##### Summary
If a font fallback sequence is defined in the FontFamily, preserve it even if the user changes the font. If preserved, only the first found font will be changed and the remaining values will be preserved.

#### SelectedFontFamily
```csharp
public FontFamily SelectedFontFamily { get; set; }
```
##### Summary
Get or set the font family selected in the dialog.

#### SelectedFontWeight
```csharp
public FontWeight SelectedFontWeight { get; set; }
```
##### Summary
Get or set the selected font weight in the dialog.

#### SelectedFontSize
```csharp
public double SelectedFontSize { get; set; }
```
##### Summary
Get or set the selected font size in the dialog.

#### SelectedFontStyle
```csharp
public FontStyle SelectedFontStyle { get; set; }
```
##### Summary
Get or set the selected font style in the dialog.

#### SelectedTextDecorations
```csharp
public TextDecorationCollection SelectedTextDecorations { get; set; }
```
##### Summary
Get or set the selected text decorations in the dialog.

#### ShowStyles
```csharp
public bool ShowStyles { get; set; }
```
##### Summary
Get or set if the font styles section of the dialog is visible.

#### ShowDecorations
```csharp
public bool ShowDecorations { get; set; }
```
##### Summary
Get or set if the text decorations section of the dialog is visible.

#### ShowWeights
```csharp
public bool ShowWeights { get; set; }
```
##### Summary
Get or set if the font weights section of the dialog is visible.

#### ShowSizes
```csharp
public bool ShowSizes { get; set; }
```
##### Summary
Get or set if the font sizes section of the dialog is visible.

#### PreviewText
```csharp
public string PreviewText { get; set; }
```
##### Summary
Get or set the preview text displayed at the bottom of the dialog, to allow the user to see how their font selections look.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
