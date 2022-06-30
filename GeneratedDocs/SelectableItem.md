[Return to home](Home) | [View raw text](GeneratedDocs/SelectableItem.md)
 
SelectableItem
==============

```
SolidShineUi.SelectableItem
```

Interaction logic for SelectableItem.xaml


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


### AutoShowImageOnSourceSet


Get or set whether the <c>ShowImage</c> property should be updated when the <c>ImageSource</c> property is set. Default is true.


### ImageSource


Get or set the source for the image to show on the left side of the item. If set, the item automatically displays the image (unless <c>AutoShowImageOnSourceSet</c> is set to false).


### ImageWidth


Get or set the width to afford to the image. By default, the width is set to 16, but larger images will require the width to be set higher.


### Indent


Get or set the left indent to apply to the item's content. This can be used to make an improvised tree view.


### RightText


Get or set the text to display on the far-right side of the item. This text cannot be edited directly by the user.


### SelectOnFocusTextEdit


Get or set whether all of the text should be selected when the text-editing text box recieves focus.


### ShowCheckbox


Get or set whether a checkbox should be displayed on the item. Checkboxes can make it easy to select mutliple items.


### ShowImage


Get or set whether to display an image on the left side of the item. Set the image via the <c>ImageSource</c> property.


### Text


Get or set the text to display within the item. This text can be edited by setting <c>AllowTextEditing</c> to true, or by calling **SolidShineUi.SelectableItem.DisplayEditText**.


### TextTrimming


Get or set the text trimming behavior to use when the text overflows the visible area.


### TextUnderlineOnMouseOver


Get or set if the text should have an underline effect when the mouse is over the text. This is enabled by default when <c>AllowTextEditing</c> is set to "true", but otherwise is disabled.


## Methods

### CancelEdit


Cancel the user's edit to the text and exits the text editing view (if in the view). This can be called at any time.

### ConfirmEdit


Confirm the user's edit to the text, as changed via the text editing view. Also exits the text editing view. This can only be called when in the text editing view.

**Exception:**
_System.InvalidOperationException_: Thrown if this item is not in the text editing view.

### DisplayEditText


Display the text editing view to the user. This is the same as the user clicking on the text while <c>AllowTextEditing</c> is set to true.

**Remarks:**
This method will activate the text editing view even if <c>AllowTextEditing</c> is set to false.

### InitializeComponent


InitializeComponent

## Events

### TextChanged


Raised when the Text property is changed, either via updating the property or via the the user's text editing view.


