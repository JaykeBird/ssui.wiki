MessageDialogImage
==================

```
SolidShineUi.MessageDialogImage
```

The image to use when displaying a message dialog.


## Methods

### Converter.GetImage(,Converter.MessageDialogImageColor)


Return a 32x32 image to use with a message dialog. If the MessageDialogImage argument is "None", then <c>null</c> is returned.

**Parameters:**

_image_: The image to display. If "None", then <c>null</c> is returned.

_color_: The color to use for the image. Use black or white for high-contrast themes.


## Fields

### None

No image is displayed. This may be good for generic messages, but is not recommended for situations where the user should pay attention to the message.

### Error

A white X on a red background is displayed. This is good for situations where an error or exception has occurred, or something isn't acting as intended.

### Warning

An exclamation point on a yellow triangle is displayed. This is good when informing the user about potential errors or unintended side effects.

### Question

A white question mark on a blue background is displayed. This is good when asking a question or when asking for confirmation for a routine task.

### Hand

A white exclamation point on a blue background is displayed. This is good for when wanting to alert the user about something that isn't considered a warning.

### Info

A white I on a blue background is displayed. This is good for generally informing the user about something, such as a task being completed or the response to a request.

### Stop

A red stop sign is displayed. This is good for informing the user that this action isn't valid in the current state, or that an unavoidable major issue has occurred.

### Lock

A yellow lock is displayed. This is good for situations where security or authentication are involved.

