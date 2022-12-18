[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/MessageDialog.md)
 
MessageDialog
=============

```
SolidShineUi.MessageDialog
```

A dialog to display a message to the user, and potentially allowing them to select from a few options via selecting the appropriate button. Similar to the generic WPF MessageBox.


## Constructors

### MessageDialog


Create a new MessageDialog.

### MessageDialog(SolidShineUi.ColorScheme)


Create a new MessageDialog, with the ColorScheme property preset.

**Parameter:**
_cs_: The ColorScheme to use for this MessageDialog.

## Properties

### CancelButtonText

Get or set the text to display in the Cancel button. If empty, the button will not be displayed.

### CheckBoxText

Get or set the text to display with the checkbox. If empty, the checkbox will not be displayed.

### CheckBoxValue

Get or set the checked state of the checkbox. Use the checkbox to display a "Remember my choice"-style option.

### ColorScheme


The color scheme to use with the message dialog.


### DialogResult

Get the result of the message dialog, indicating which button the user pressed.

### DiscardButtonText

Get or set the text to display in the Discard button. If empty, the button will not be displayed.

### ExtraButton1Text

Get or set the text to display in the first extra button. If empty, the button will not be displayed.

### ExtraButton2Text

Get or set the text to display in the second extra button. If empty, the button will not be displayed.

### ExtraButton3Text

Get or set the text to display in the third extra button. If empty, the button will not be displayed.

### Image

Get or set the image to display with the message.

### Message

Get or set the text to display for the message.

### OkButtonText

Get or set the text to display in the OK button. If empty, the button will not be displayed (unless the other buttons are also not displayed, in which case this one will be).

## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_cs_: The color scheme to apply.

### ApplyColorScheme(SolidShineUi.HighContrastOption)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_hco_: The high-contast color scheme to apply.

### InitializeComponent


InitializeComponent

### OnColorSchemeChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when the ColorScheme property has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


### ShowDialog


Display this message dialog. Use the properties such as ```OkButtonText``` or ```CancelButtonText``` and ```Message``` to control the appearance of the message dialog.

### ShowDialog(string, SolidShineUi.ColorScheme, System.Windows.Window, string, ButtonDisplay, Image, Result, string, string, string, string, string, string, string)


Display this message dialog.

**Parameters:**

_message_: The message to display.

_colorScheme_: The color scheme to use with the dialog. Use <c>null</c> if already set via property.

_owner_: The owner window of this dialog. Use <c>null</c> if already set via property.

_title_: The window title for this dialog. Use <c>null</c> if already set via property.

_buttonDisplay_: Determine how many buttons should be displayed at the bottom of the dialog, either [OK], [OK] and [Cancel], or [OK] [Discard] and [Cancel].

_image_: The image to display with this dialog.

_defaultButton_: The button to have selected by default when the dialog opens. (DOESN'T CURRENTLY WORK)

_customOkButtonText_: The text to use in the OK button. Use <c>null</c> if already set via property.

_customCancelButtonText_: The text to use in the Cancel button. Use <c>null</c> if already set via property.

_customDiscardButtonText_: The text to use in the Discard button. Use <c>null</c> if already set via property.

_extraButton1Text_: The text to use in the first extra button. If this is set to a null or empty string, this button will not be displayed.

_extraButton2Text_: The text to use in the second extra button. If this is set to a null or empty string, this button will not be displayed.

_extraButton3Text_: The text to use in the third extra button. If this is set to a null or empty string, this button will not be displayed.

_checkBoxText_: The text to use in the check box. If this is set to a null or empty string, the check box will not be displayed.


### ShowDialog(string, SolidShineUi.ColorScheme, System.Windows.Window, string, bool, Image, Result, string, string, string, string, string, string)


Display this message dialog. This is an obsolete method, please use one of the other ones.

**Parameters:**

_message_: The message to display.

_colorScheme_: The color scheme to use with the dialog. Use <c>null</c> if already set via property.

_owner_: The owner window of this dialog. Use <c>null</c> if already set via property.

_title_: The window title for this dialog. Use <c>null</c> if already set via property.

_showTwoBottomButtons_: Determine if one or two buttons should be shown (either [OK], or [OK] and [Cancel]). If false, only OK button is displayed.

_image_: The image to display with this dialog.

_defaultButton_: The button to have selected by default when the dialog opens. (DOESN'T CURRENTLY WORK)

_customOkButtonText_: The text to use in the OK button. Use <c>null</c> if already set via property.

_customCancelButtonText_: The text to use in the Cancel button. Use <c>null</c> if already set via property.

_extraButton1Text_: The text to use in the first extra button. If this is set to a null or empty string, this button will not be displayed.

_extraButton2Text_: The text to use in the second extra button. If this is set to a null or empty string, this button will not be displayed.

_extraButton3Text_: The text to use in the third extra button. If this is set to a null or empty string, this button will not be displayed.

_checkBoxText_: The text to use in the check box. If this is set to a null or empty string, the check box will not be displayed.


