[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.Dialogs.CharInputDialog.md)
 
CharInputDialog
===============

```
SolidShineUi.PropertyList.Dialogs.CharInputDialog
```

A dialog for the user to select a char or Rune via their Unicode code point. Primarily designed for the **SolidShineUi.PropertyList.PropertyEditors.CharEditor**, but can be used independently as well.


## Constructors

### CharInputDialog


Create a CharInputDialog.

### CharInputDialog(SolidShineUi.ColorScheme, System.Char)


Create a CharInputDialog with prefilled values, with a char being entered in.

**Parameters:**

_cs_: The color scheme to use for the window.

_value_: The value to preload into this dialog. The user is able to change the value though.


### CharInputDialog(SolidShineUi.ColorScheme, System.Text.Rune)


Create a StringInputBox with prefilled values, with a Rune being entered in.

**Parameters:**

_cs_: The color scheme to use for the window.

_value_: The value to preload into this dialog. The user is able to change the value though.


**Remarks:**
Entering in a Rune value will put the dialog into "Rune mode", which can be used to enter in and display characters beyond what a single char can support.

### CharInputDialog(SolidShineUi.ColorScheme)


Create a CharInputDialog with a color scheme.

**Parameter:**
_cs_: The color scheme to use for the window.

## Properties

### Description


Get or set the description text to display above the text box. This text should describe what the user should enter into the text box.


**Remarks:**
Try to keep the description to about a sentence long.
Ideally, the overall design of the program should make it apparent what the user should enter into the text box without reading the description.

### DialogResult


Get the result of the dialog when it is closed. "False" refers to the user cancelling the operation, while "True" refers to the user confirming, by clicking "OK" or pressing the Enter key.


### EnterKeyConfirms


Get or set whether the Enter key can be used to confirm the dialog. If enabled, pressing down the Enter key will be treated as if the user pressed "OK".


### EscapeKeyCancels


Get or set whether the Escape key can be used to cancel the dialog. If enabled, pressing down the Escape key will be treated as if the user pressed "Cancel".


### ValueAsChar


Get the Unicode character selected in this dialog, as a char.


**Remarks:**

Note that chars are explicitly UTF-16. Many code points (especially multilingual, extended, or symbol/emoji characters) cannot be represented as a single UTF-16 char, and instead will require two.
This dialog only returns one char, but you can check if it is such a char by using **System.Char.IsSurrogate(System.Char)**.

If using .NET Core or .NET 5 or higher, you can use Runes instead.


### ValueAsRune


Get the Unicode character selected in this dialog, as a Rune.


## Methods

### EnterIntoRuneMode


Enable rune mode for this dialog, which will allow the display of characters beyond what a single char can support. This is meant to be used in situations where a Rune, not a char, is needed.

**Remarks:**

If you suppled a Rune in the constructor for this dialog, then the dialog is already in Rune mode.
When using Rune mode, you should get the value entered in via using **SolidShineUi.PropertyList.Dialogs.CharInputDialog.ValueAsRune**.


### InitializeComponent


InitializeComponent

