[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/MenuButton.md)
 
MenuButton
==========

```
SolidShineUi.MenuButton
```

A flat-styled button that displays a menu when it is clicked.


## Constructors

### MenuButton


Create a new MenuButton.

## Properties

### KeepMenuArrowOnRight


Get or set if the arrow should be kept to the right side of the button, even if the content of the button is left or center aligned.


### Menu


Get or set the menu that appears when the button is clicked.


### MenuPlacement


Get or set the placement mode for the MenuButton's menu.


### MenuPlacementRectangle


Get or set the placement rectangle for the MenuButton's menu. This sets the area relative to the button that the menu is positioned.


### ShowMenuArrow


Get or set if an arrow should be shown to the right of the button content to indicate the button as a menu button.


### StaysOpen


Get or set if the menu should close automatically. Remember to set the <c>StaysOpenOnClick</c> property for child menu items as well.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme, bool, bool)


Apply a color scheme to this control, and set some other optional appearance settings. The color scheme can quickly apply a whole visual style to the control.

**Parameters:**

_cs_: The color scheme to apply

_transparentBack_: Set if the button should have no background when not focused or highlighted. This can also be achieved with the <c>TransparentBack</c> property.

_useAccentColors_: Set if accent colors should be used for this button, rather than the main color scheme colors.
            This can also be achieved with the <c>UseAccentColors</c> property.
            


### ApplyColorScheme(SolidShineUi.HighContrastOption, bool)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameters:**

_hco_: The high-contrast color scheme to apply.

_transparentBack_: Set if the button should have no background when not focused or highlighted. This can also be achieved with the <c>TransparentBack</c> property.


### MenuButton_Click(object, System.Windows.RoutedEventArgs)


Internal method for opening up the menu when the button is clicked

## Fields

### MenuClosed


This event is raised when this MenuButtons's menu is closed.


