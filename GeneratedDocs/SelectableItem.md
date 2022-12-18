[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/SelectableItem.md)
 
SelectableItem
==============

```
SolidShineUi.SelectableItem
```

A standard selectable control that can be used with a SelectPanel. This has a number of customization options out of the box,
including being able to set left-aligned and right-aligned text, an image, and also indent the contents to mimic the appearance of a tree view.


## Constructors

### SelectableItem


Create a SelectableItem to use with a SelectPanel.

### SelectableItem(string, System.Windows.Media.ImageSource, double)


Create a SelectableItem to use with a SelectPanel, with certain properties preset.

**Parameters:**

_text_: The text to display in the item.

_image_: The image to display in the item. (If the image is wider than 16 pixels, you may need to update the <c>ImageWidth</c> property.) Set to <c>null</c> to not show an image.

_indent_: The left indent to apply to the item's content. The indent can be used to make an improvised tree view.


### SelectableItem(string)


Create a SelectableItem to use with a SelectPanel, with the text preset.

**Parameter:**
_text_: The text to display in the item.

## Properties

### AllowTextEditing


Get or set whether the user should be allowed to edit the text in the Text property. If enabled, a text box will appear when the user clicks on the text.


**Remarks:**
While editing, pressing "Enter" will confirm the edit, while pressing "Escape" will cancel the operation.

### AutoShowImageOnSourceSet


Get or set whether the ```ShowImage``` property should be updated when the ```ImageSource``` property is set. Default is true.


### ImageSource


Get or set the source for the image to show on the left side of the item. If set, the item automatically displays the image (unless ```AutoShowImageOnSourceSet``` is set to false).


### ImageWidth


Get or set the width to afford to the image. By default, the width is set to 16, but larger images will require the width to be set higher.


### Indent


Get or set the left indent to apply to the item's content. This can be used to make an improvised tree view.


### RightFontFamily


Get or set the FontFamily to use for the text on the right side of the control.


### RightFontSize


Get or set the font size to use for the text on the right side of the control.


### RightFontStretch


Get or set the font stretch to use for the text on the right side of the control.


### RightFontStyle


Get or set the FontStyle to use for the text on the right side of the control.


### RightFontWeight


Get or set the font weight to use for the text on the right side of the control.


### RightText


Get or set the text to display on the far-right side of the item. This text cannot be edited directly by the user.


### RightTextWidth


Get or set the width of the right text section of the control.
This can be used to limit the width of the right text section, or make it as wide as needed for the right text to fit fully.


### SelectOnFocusTextEdit


Get or set whether all of the text should be selected when the text-editing text box recieves focus.


### ShowCheckbox


Get or set whether a checkbox should be displayed on the item. Checkboxes can make it easy to select mutliple items.


### ShowImage


Get or set whether to display an image on the left side of the item. Set the image via the ```ImageSource``` property.


### Text


Get or set the text to display within the item. This text can be edited by setting ```AllowTextEditing``` to true, or by calling **SolidShineUi.SelectableItem.DisplayEditText**.


### TextColumnWidth


Get or set the width of the main text section of the control.
This can be used to limit the width of the main text section, or make it as wide as needed for the full text to fit.


### TextTrimming


Get or set the text trimming behavior to use when the text overflows the visible area.


### TextUnderlineOnMouseOver


Get or set if the text should have an underline effect when the mouse is over the text. This is enabled by default when ```AllowTextEditing``` is set to "true", but otherwise is disabled.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_cs_: The color scheme to apply.

### CancelEdit


Cancel the user's edit to the text and exits the text editing view (if in the view). This can be called at any time.

### ConfirmEdit


Confirm the user's edit to the text, as changed via the text editing view. Also exits the text editing view. This can only be called when in the text editing view.

**Exception:**
_System.InvalidOperationException_: Thrown if this item is not in the text editing view.

### DisplayEditText


Display the text editing view to the user. This is the same as the user clicking on the text while ```AllowTextEditing``` is set to true.

**Remarks:**
This method will activate the text editing view even if ```AllowTextEditing``` is set to false.

### InitializeComponent


InitializeComponent

## Events

### TextChanged


Raised when the Text property is changed, either via updating the property or via the the user's text editing view.


