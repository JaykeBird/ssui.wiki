[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/SelectableItem.md)
 
# SelectableItem `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.SelectableItem[[SelectableItem]]
  SolidShineUi.SelectableUserControl[[SelectableUserControl]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.SelectableItem
SolidShineUi.SelectableUserControl --> SolidShineUi.SelectableItem
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`AllowTextEditing`](#allowtextediting)<br>Get or set whether the user should be allowed to edit the text in the Text property. If enabled, a text box will appear when the user clicks on the text. | `get, set` |
| `bool` | [`AutoShowImageOnSourceSet`](#autoshowimageonsourceset)<br>Get or set whether the `ShowImage` property should be updated when the `ImageSource` property is set. Default is true. | `get, set` |
| [`CheckState`](./GeneratedDocs/CheckState) | [`CheckboxState`](#checkboxstate)<br>Get or set the state of the checkbox. The checkbox is only shown if [SelectableItem](SelectableItem).[ShowCheckbox](#showcheckbox) is set to true. | `get, set` |
| `ImageSource` | [`ImageSource`](#imagesource)<br>Get or set the source for the image to show on the left side of the item. If set, the item automatically displays the image (unless `AutoShowImageOnSourceSet` is set to false). | `get, set` |
| `double` | [`ImageWidth`](#imagewidth)<br>Get or set the width to afford to the image. By default, the width is set to 16, but larger images will require the width to be set higher. | `get, set` |
| `double` | [`Indent`](#indent)<br>Get or set the left indent to apply to the item's content. This can be used to make an improvised tree view. | `get, set` |
| `bool` | [`IsCheckboxChecked`](#ischeckboxchecked)<br>Get or set if the checkbox is checked. The checkbox is only shown if [SelectableItem](SelectableItem).[ShowCheckbox](#showcheckbox) is set to true. | `get, set` |
| `bool` | [`MatchCheckboxValueToSelect`](#matchcheckboxvaluetoselect)<br>Get or set if the checkbox's value should be changed if this control is selected (and vice-versa). Default is true | `get, set` |
| `FontFamily` | [`RightFontFamily`](#rightfontfamily)<br>Get or set the FontFamily to use for the text on the right side of the control. | `get, set` |
| `double` | [`RightFontSize`](#rightfontsize)<br>Get or set the font size to use for the text on the right side of the control. | `get, set` |
| `FontStretch` | [`RightFontStretch`](#rightfontstretch)<br>Get or set the font stretch to use for the text on the right side of the control. | `get, set` |
| `FontStyle` | [`RightFontStyle`](#rightfontstyle)<br>Get or set the FontStyle to use for the text on the right side of the control. | `get, set` |
| `FontWeight` | [`RightFontWeight`](#rightfontweight)<br>Get or set the font weight to use for the text on the right side of the control. | `get, set` |
| `string` | [`RightText`](#righttext)<br>Get or set the text to display on the far-right side of the item. This text cannot be edited directly by the user. | `get, set` |
| `GridLength` | [`RightTextWidth`](#righttextwidth)<br>Get or set the width of the right text section of the control.<br>            This can be used to limit the width of the right text section, or make it as wide as needed for the right text to fit fully. | `get, set` |
| `bool` | [`SelectOnFocusTextEdit`](#selectonfocustextedit)<br>Get or set whether all of the text should be selected when the text-editing text box recieves focus. | `get, set` |
| `bool` | [`ShowCheckbox`](#showcheckbox)<br>Get or set whether a checkbox should be displayed on the item. Checkboxes can make it easy to select mutliple items. | `get, set` |
| `bool` | [`ShowImage`](#showimage)<br>Get or set whether to display an image on the left side of the item. Set the image via the `ImageSource` property. | `get, set` |
| `string` | [`Text`](#text)<br>Get or set the text to display within the item. This text can be edited by setting `AllowTextEditing` to true, or by calling [SelectableItem](SelectableItem).[DisplayEditText](#displayedittext) . | `get, set` |
| `GridLength` | [`TextColumnWidth`](#textcolumnwidth)<br>Get or set the width of the main text section of the control.<br>            This can be used to limit the width of the main text section, or make it as wide as needed for the full text to fit. | `get, set` |
| `TextTrimming` | [`TextTrimming`](#texttrimming)<br>Get or set the text trimming behavior to use when the text overflows the visible area. | `get, set` |
| `bool` | [`TextUnderlineOnMouseOver`](#textunderlineonmouseover)<br>Get or set if the text should have an underline effect when the mouse is over the text. This is enabled by default when `AllowTextEditing` is set to "true", but otherwise is disabled. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ApplyColorScheme`](#applycolorscheme)([`ColorScheme`](./GeneratedDocs/ColorScheme) cs)<br>Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control. |
| `void` | [`CancelEdit`](#canceledit)()<br>Cancel the user's edit to the text and exits the text editing view (if in the view). This can be called at any time. |
| `void` | [`ConfirmEdit`](#confirmedit)()<br>Confirm the user's edit to the text, as changed via the text editing view. Also exits the text editing view. This can only be called when in the text editing view. |
| `void` | [`DisplayEditText`](#displayedittext)()<br>Display the text editing view to the user. This is the same as the user clicking on the text while `AllowTextEditing` is set to true. |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |

#### Internal  methods
| Returns | Name |
| --- | --- |
| `Delegate` | [`_CreateDelegate`](#createdelegate)(`Type` delegateType, `string` handler) |

## Details
### Inheritance
 - `IComponentConnector`
 - [
`SelectableUserControl`
](./GeneratedDocs/SelectableUserControl)

### Constructors
#### SelectableItem [1/3]
```csharp
public SelectableItem()
```
##### Summary
Create a SelectableItem to use with a SelectPanel.

#### SelectableItem [2/3]
```csharp
public SelectableItem(string text)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text | The text to display in the item. |

##### Summary
Create a SelectableItem to use with a SelectPanel, with the text preset.

#### SelectableItem [3/3]
```csharp
public SelectableItem(string text, ImageSource image, double indent)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | text | The text to display in the item. |
| `ImageSource` | image | The image to display in the item. (If the image is wider than 16 pixels, you may need to update the `ImageWidth` property.) Set to `null` to not show an image. |
| `double` | indent | The left indent to apply to the item's content. The indent can be used to make an improvised tree view. |

##### Summary
Create a SelectableItem to use with a SelectPanel, with certain properties preset.

### Methods
#### ApplyColorScheme
```csharp
public override void ApplyColorScheme(ColorScheme cs)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The color scheme to apply. |

##### Summary
Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

#### DisplayEditText
```csharp
public void DisplayEditText()
```
##### Summary
Display the text editing view to the user. This is the same as the user clicking on the text while `AllowTextEditing` is set to true.

##### Remarks
This method will activate the text editing view even if `AllowTextEditing` is set to false.

#### ConfirmEdit
```csharp
public void ConfirmEdit()
```
##### Summary
Confirm the user's edit to the text, as changed via the text editing view. Also exits the text editing view. This can only be called when in the text editing view.

##### Exceptions
| Name | Description |
| --- | --- |
| InvalidOperationException | Thrown if this item is not in the text editing view. |

#### CancelEdit
```csharp
public void CancelEdit()
```
##### Summary
Cancel the user's edit to the text and exits the text editing view (if in the view). This can be called at any time.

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
#### Indent
```csharp
public double Indent { get; set; }
```
##### Summary
Get or set the left indent to apply to the item's content. This can be used to make an improvised tree view.

#### ShowCheckbox
```csharp
public bool ShowCheckbox { get; set; }
```
##### Summary
Get or set whether a checkbox should be displayed on the item. Checkboxes can make it easy to select mutliple items.

#### CheckboxState
```csharp
public CheckState CheckboxState { get; set; }
```
##### Summary
Get or set the state of the checkbox. The checkbox is only shown if [SelectableItem](SelectableItem).[ShowCheckbox](#showcheckbox) is set to true.

#### IsCheckboxChecked
```csharp
public bool IsCheckboxChecked { get; set; }
```
##### Summary
Get or set if the checkbox is checked. The checkbox is only shown if [SelectableItem](SelectableItem).[ShowCheckbox](#showcheckbox) is set to true.

#### MatchCheckboxValueToSelect
```csharp
public bool MatchCheckboxValueToSelect { get; set; }
```
##### Summary
Get or set if the checkbox's value should be changed if this control is selected (and vice-versa). Default is true

#### ImageWidth
```csharp
public double ImageWidth { get; set; }
```
##### Summary
Get or set the width to afford to the image. By default, the width is set to 16, but larger images will require the width to be set higher.

#### ShowImage
```csharp
public bool ShowImage { get; set; }
```
##### Summary
Get or set whether to display an image on the left side of the item. Set the image via the `ImageSource` property.

#### ImageSource
```csharp
public ImageSource ImageSource { get; set; }
```
##### Summary
Get or set the source for the image to show on the left side of the item. If set, the item automatically displays the image (unless `AutoShowImageOnSourceSet` is set to false).

#### AutoShowImageOnSourceSet
```csharp
public bool AutoShowImageOnSourceSet { get; set; }
```
##### Summary
Get or set whether the `ShowImage` property should be updated when the `ImageSource` property is set. Default is true.

#### Text
```csharp
public string Text { get; set; }
```
##### Summary
Get or set the text to display within the item. This text can be edited by setting `AllowTextEditing` to true, or by calling [SelectableItem](SelectableItem).[DisplayEditText](#displayedittext) .

#### TextColumnWidth
```csharp
public GridLength TextColumnWidth { get; set; }
```
##### Summary
Get or set the width of the main text section of the control.
            This can be used to limit the width of the main text section, or make it as wide as needed for the full text to fit.

#### TextTrimming
```csharp
public TextTrimming TextTrimming { get; set; }
```
##### Summary
Get or set the text trimming behavior to use when the text overflows the visible area.

#### RightText
```csharp
public string RightText { get; set; }
```
##### Summary
Get or set the text to display on the far-right side of the item. This text cannot be edited directly by the user.

#### RightFontFamily
```csharp
public FontFamily RightFontFamily { get; set; }
```
##### Summary
Get or set the FontFamily to use for the text on the right side of the control.

#### RightFontSize
```csharp
public double RightFontSize { get; set; }
```
##### Summary
Get or set the font size to use for the text on the right side of the control.

#### RightFontWeight
```csharp
public FontWeight RightFontWeight { get; set; }
```
##### Summary
Get or set the font weight to use for the text on the right side of the control.

#### RightFontStretch
```csharp
public FontStretch RightFontStretch { get; set; }
```
##### Summary
Get or set the font stretch to use for the text on the right side of the control.

#### RightFontStyle
```csharp
public FontStyle RightFontStyle { get; set; }
```
##### Summary
Get or set the FontStyle to use for the text on the right side of the control.

#### RightTextWidth
```csharp
public GridLength RightTextWidth { get; set; }
```
##### Summary
Get or set the width of the right text section of the control.
            This can be used to limit the width of the right text section, or make it as wide as needed for the right text to fit fully.

#### TextUnderlineOnMouseOver
```csharp
public bool TextUnderlineOnMouseOver { get; set; }
```
##### Summary
Get or set if the text should have an underline effect when the mouse is over the text. This is enabled by default when `AllowTextEditing` is set to "true", but otherwise is disabled.

#### SelectOnFocusTextEdit
```csharp
public bool SelectOnFocusTextEdit { get; set; }
```
##### Summary
Get or set whether all of the text should be selected when the text-editing text box recieves focus.

#### AllowTextEditing
```csharp
public bool AllowTextEditing { get; set; }
```
##### Summary
Get or set whether the user should be allowed to edit the text in the Text property. If enabled, a text box will appear when the user clicks on the text.

##### Remarks
While editing, pressing "Enter" will confirm the edit, while pressing "Escape" will cancel the operation.

### Events
#### TextChanged
```csharp
public event RoutedPropertyChangedEventHandler<string> TextChanged
```
##### Summary
Raised when the Text property is changed, either via updating the property or via the the user's text editing view.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
