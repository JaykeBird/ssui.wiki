[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.ImageTextListItem.md)
 
ImageTextListItem
=================

```
SolidShineUi.Utils.ImageTextListItem
```

A basic control that can be displayed in a SelectPanel, with the ability to set its title, icon, and also display a Remove button.


## Constructors

### ImageTextListItem


Create an ImageTextListItem.

## Properties

### ButtonBackground


Get or set the brush used for the background of the Remove button in the control.


### ButtonBackgroundDisabledBrush


Get or set the brush used for the background of the Remove button when the control is disabled.


### ButtonBorderDisabledBrush


Get or set the brush used for the border of the Remove button when the control is disabled.


### ButtonClickBrush


Get or set the brush used for the Remove button when it is being clicked.


### ButtonHighlightBrush


Get or set the brush used for the Remove button when it is highlighted (i.e. has mouse over it, or has keyboard focus).


### ButtonToolTip


Get or set the tooltip to display with the Remove button.


### CanRemove


Get or set if this item can be removed. If true, the Remove button is visible; if false, the Remove button is hidden.


### Command


Get or set the command that is executed when the Remove button is pressed.


### CommandParameter


Get or set the parameter sent with the command when it is executed.


### CommandTarget


Get or set the target of the command.


### Icon


Get or set the icon displayed on the left side of the control.


### ShowIcon


Get or set if the icon on the left side of the control should be visible.


### Title


Get or set the title or text to display within the control.


## Methods

### InitializeComponent


InitializeComponent

## Events

### RequestRemove


Raised when the control requested to be removed, such as when the Remove button is clicked.


