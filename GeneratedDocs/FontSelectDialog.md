FontSelectDialog
================

```
SolidShineUi.FontSelectDialog
```

A dialog for the user to select a font, as well as being able to choose a font size and styling if desired.


## Properties

### PreserveFontFallback


If a font fallback sequence is defined in the FontFamily, preserve it even if the user changes the font. If preserved, only the first found font will be changed and the remaining values will be preserved.


### PreviewText


Get or set the preview text displayed at the bottom of the dialog, to allow the user to see how their font selections look.


## Methods

### InitializeComponent


InitializeComponent

### LoadFromControl(System.Windows.Controls.Control)


Load in the selected values of this dialog from a control.

**Parameter:**
_element_: The control to load from.

**Parameters:**

_element_: The control to load from.


**Remarks:**
If the control is a TextBox, it will also load in the TextDecorations; otherwise, no text decorations are loaded.

### LoadFromControl(System.Windows.Controls.TextBlock)


Load in the selected values of this dialog from a TextBlock control.

**Parameter:**
_element_: The TextBlock to load from.

**Parameters:**

_element_: The TextBlock to load from.


### SetToControl(System.Windows.Controls.Control)


Set a control's font properties to match the selected values of the dialog.

**Parameter:**
_element_: The control to set.

**Parameters:**

_element_: The control to set.


**Remarks:**
If the control is a TextBox, it will also set the TextDecorations property.

### SetToControl(System.Windows.Controls.TextBlock)


Set a TextBlock's font properties to match the selected values of the dialog.

**Parameter:**
_element_: The TextBlock to set.

**Parameters:**

_element_: The TextBlock to set.


