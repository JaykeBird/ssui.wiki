[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ChromeButtons.md)
 
ChromeButtons
=============

```
SolidShineUi.ChromeButtons
```

A control that hosts the caption buttons for a **SolidShineUi.FlatWindow**.
These buttons are the Minimize, Maximize/Restore, and Close buttons visible at the top corner of most windows.


## Constructors

### ChromeButtons


Initializes a new instance of the **SolidShineUi.ChromeButtons** class.

## Properties

### DisplayType


Gets or sets the visibility of the caption buttons, specifically which buttons should be visible.


**Remarks:**

Note that this does not disable these functions from being possible with a window, it only hides the buttons in the top corner.
Please use **SolidShineUi.FlatWindow.DisableMaximizeAction** and **SolidShineUi.FlatWindow.DisableMinimizeAction** to disable actions in a window.


### HighlightBrush


Get or set the brush used when a button is being highlighted.


### MarginButton


Gets or sets the padding around each of the caption buttons.


### SelectionBrush


Get or set the brush used when a button is being clicked.


## Methods

### InitializeComponent


InitializeComponent

## Fields

### Full


Display the close, maximize/restore, and minimize buttons.


### Close


Display only the close button.


### MinimizeClose


Display only the close and minimize buttons.


### MaximizeClose


Display only the close and maximize/restore buttons.


