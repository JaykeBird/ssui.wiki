[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Menu.md)
 
Menu
====

```
SolidShineUi.Menu
```

A menu control that can display and organize commands within various drop-down elements. This differs from the WPF menu with a visual style that matches other Solid Shine UI controls.


## Properties

### BorderBrush


Get or set the brush used for the border of the menu's drop-down area.


### CheckedBrush


Get or set the brush to use for the check highlight for checked menu items.


### ColorScheme


Get or set the color scheme used for this control. The color scheme can quickly apply a whole visual style to your control.


### DisabledBrush


Get or set the brush used for the foreground of menu items that are disabled.


### HighlightBrush


Get or set the brush used for the top-level menu items in the menu bar, when the mouse is over them or they have keyboard focus.


### HighlightSubitemBrush


Get or set the brush used for menu items that aren't top-level on the menu bar, when the mouse is over them or they have keyboard focus.


### MenuBackground


Get or set the brush used for the background of the menu's drop-down area. This is different from the Background brush, which set the background of the top menu bar.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_cs_: The color scheme to apply.

### ApplyColorScheme(SolidShineUi.HighContrastOption)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_hco_: The high-contrast color scheme to apply.

## Events

### ColorSchemeChanged


Raised when the ColorScheme property is changed.


