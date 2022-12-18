[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/StringInputDialog.md)
 
StringInputDialog
=================

```
SolidShineUi.StringInputDialog
```

A dialog for the user to enter in a string (in response to a message or prompt).


## Constructors

### StringInputDialog


Create a StringInputDialog with nothing preset.

### StringInputDialog(SolidShineUi.ColorScheme, string, string, string)


Create a StringInputBox with prefilled values.

**Parameters:**

_cs_: The color scheme to use for the window.

_title_: The title of the window.

_desc_: The description to give to the user.

_value_: The value to place in the text box. By default, the text box is empty.


### StringInputDialog(SolidShineUi.ColorScheme)


Create a StringInputDialog with a color scheme.

**Parameter:**
_cs_: The color scheme to use for the window.

## Properties

### Description


Get or set the description text to display above the text box. This text should describe what the user should enter into the text box.


**Remarks:**
Try to keep the description to about a sentence long. If you do have a lengthier description, you may need to resize the window to make it fit properly.
Ideally, the overall design of the program should make it apparent what the user should enter into the text box without reading the description.
However, the description is helpful to remind the user what is being asked of them here, and also to potentially clarify the types of values that are valid or invalid.

### DialogResult


Get the result of the dialog when it is closed. "False" refers to the user cancelling the operation, while "True" refers to the user confirming, by clicking "OK" or pressing the Enter key.


### EnterKeyConfirms


Get or set whether the Enter key can be used to confirm the dialog. If enabled, pressing down the Enter key will be treated as if the user pressed "OK".


### EscapeKeyCancels


Get or set whether the Escape key can be used to cancel the dialog. If enabled, pressing down the Escape key will be treated as if the user pressed "Cancel".


### SelectTextOnFocus


Get or set whether all of the text in the text box should be selected when the text box receives focus.


### Value


Get or set the text value of the input dialog's text box.


## Methods

### InitializeComponent


InitializeComponent

