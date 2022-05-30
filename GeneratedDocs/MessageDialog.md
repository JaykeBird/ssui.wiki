MessageDialog
=============

```
SolidShineUi.MessageDialog
```

A dialog to display a message to the user, and potentially allowing them to select from a few options via selecting the appropriate button. Similar to the generic WPF MessageBox.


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

### InitializeComponent


InitializeComponent

### ShowDialog


Display this message dialog. Use the properties such as <c>OkButtonText</c> or <c>CancelButtonText</c> and <c>Message</c> to control the appearance of the message dialog.

### ShowDialog(System.String,SolidShineUi.ColorScheme,System.Windows.Window,System.String,ButtonDisplay,Image,Result,System.String,System.String,System.String,System.String,System.String,System.String,System.String)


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


### ShowDialog(System.String,SolidShineUi.ColorScheme,System.Windows.Window,System.String,System.Boolean,Image,Result,System.String,System.String,System.String,System.String,System.String,System.String)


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


### ImageConverter.GetImage(Image,ImageConverter.MessageDialogImageColor)


Return a 32x32 image to use with a message dialog. If the MessageDialogImage argument is "None", then <c>null</c> is returned.

**Parameters:**

_image_: The image to display. If "None", then <c>null</c> is returned.

_color_: The color to use for the image. Use black or white for high-contrast themes.


## Fields

### Image.None

No image is displayed. This may be good for generic messages, but is not recommended for situations where the user should pay attention to the message.

### Image.Error

A white X on a red background is displayed. This is good for situations where an error or exception has occurred, or something isn't acting as intended.

### Image.Warning

An exclamation point on a yellow triangle is displayed. This is good when informing the user about potential errors or unintended side effects.

### Image.Question

A white question mark on a blue background is displayed. This is good when asking a question or when asking for confirmation for a routine task.

### Image.Hand

A white exclamation point on a blue background is displayed. This is good for when wanting to alert the user about something that isn't considered a warning.

### Image.Info

A white I on a blue background is displayed. This is good for generally informing the user about something, such as a task being completed or the response to a request.

### Image.Stop

A red stop sign is displayed. This is good for informing the user that this action isn't valid in the current state, or that an unavoidable major issue has occurred.

### Image.Lock

A yellow lock is displayed. This is good for situations where security or authentication are involved.

### ButtonDisplay.Auto


If set, uses the OkButtonText, CancelButtonText, and DiscardButtonText properties to determine which buttons should be displayed. If a property is null, then the corresponding button isn't displayed.


### ButtonDisplay.One


Display only one button, the OK button. Outputs as <c>MessageDialogResult.OK</c> when clicked.


### ButtonDisplay.Two


Display two buttons, the OK and Cancel buttons. Outputs as <c>MessageDialogResult.OK</c> or <c>MessageDialogResult.Cancel</c> when clicked.


### ButtonDisplay.Three


Display three buttons, the OK, Discard, and Cancel buttons. Outputs as <c>MessageDialogResult.OK</c>, <c>MessageDialogResult.Discard</c> or <c>MessageDialogResult.Cancel</c> when clicked.


