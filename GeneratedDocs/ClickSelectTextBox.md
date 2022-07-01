[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ClickSelectTextBox.md)
 
ClickSelectTextBox
==================

```
SolidShineUi.ClickSelectTextBox
```

A TextBox where all the text is automatically selected when the text box gets focus (i.e. mouse click or keyboard focus).


## Constructors

### ClickSelectTextBox


Creates a new ClickSelectTextBox and defines the default event handlers.

## Properties

### SelectOnFocus


Get or set whether all text will be selected when the text box receives focus.


## Methods

### MouseButtonDown(object, System.Windows.Input.MouseButtonEventArgs)


Handler for when the left mouse button is pressed.

**Parameters:**

_sender_: The sender of the event.

_e_: Event arguments representing the mouse button being pressed.


### SelectAllText(object, System.Windows.RoutedEventArgs)


Locate the TextBox and have it select all text.

**Parameters:**

_sender_: The sender of the event.

_e_: Event arguments providing details about the event.


