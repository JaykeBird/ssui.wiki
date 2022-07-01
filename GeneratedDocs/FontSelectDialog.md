[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/FontSelectDialog.md)
 
FontSelectDialog
================

```
SolidShineUi.FontSelectDialog
```

A dialog for the user to select a font, as well as being able to choose a font size and styling if desired.


## Constructors

### FontSelectDialog


Create a FontSelectDialog.

## Properties

### DialogResult


Get or set the result of the dialog. Set to true if the user clicked OK.


### PreserveFontFallback


If a font fallback sequence is defined in the FontFamily, preserve it even if the user changes the font. If preserved, only the first found font will be changed and the remaining values will be preserved.


### PreviewText


Get or set the preview text displayed at the bottom of the dialog, to allow the user to see how their font selections look.


### SelectedFontFamily


Get or set the font family selected in the dialog.


### SelectedFontSize


Get or set the selected font size in the dialog.


### SelectedFontStyle


Get or set the selected font style in the dialog.


### SelectedFontWeight


Get or set the selected font weight in the dialog.


### SelectedTextDecorations


Get or set the selected text decorations in the dialog.


### ShowDecorations


Get or set if the text decorations section of the dialog is visible.


### ShowSizes


Get or set if the font sizes section of the dialog is visible.


### ShowStyles


Get or set if the font styles section of the dialog is visible.


### ShowWeights


Get or set if the font weights section of the dialog is visible.


## Methods

### InitializeComponent


InitializeComponent

### LoadFromControl(System.Windows.Controls.Control)


Load in the selected values of this dialog from a control.

**Parameter:**
_element_: The control to load from.

**Remarks:**
If the control is a TextBox, it will also load in the TextDecorations; otherwise, no text decorations are loaded.

### LoadFromControl(System.Windows.Controls.TextBlock)


Load in the selected values of this dialog from a TextBlock control.

**Parameter:**
_element_: The TextBlock to load from.

### SetToControl(System.Windows.Controls.Control)


Set a control's font properties to match the selected values of the dialog.

**Parameter:**
_element_: The control to set.

**Remarks:**
If the control is a TextBox, it will also set the TextDecorations property.

### SetToControl(System.Windows.Controls.TextBlock)


Set a TextBlock's font properties to match the selected values of the dialog.

**Parameter:**
_element_: The TextBlock to set.

## Fields

### AvailableFontWeights


The list of font weights that are displayed in the dialog. Note that there's a lot of repeats of FontWeights in the base enum.


