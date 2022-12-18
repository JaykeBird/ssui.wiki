[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ContextMenu.md)
 
ContextMenu
===========

```
SolidShineUi.ContextMenu
```

A popup menu that can display items specific to the context it's invoked by, with a visual style that matches the rest of the Solid Shine UI controls.


## Properties

### BorderBrush


Get or set the brush used for the border of the menu's drop-down area.


### CheckedBrush


Get or set the brush to use for the check highlight for checked menu items.


### ColorScheme


Get or set the color scheme used for this control. The color scheme can quickly apply a whole visual style to your control.


### DisabledBrush


Get or set the brush used for the foreground/text of a child menu item when it is disabled.


### HighlightBrush


Get or set the brush used for the top-level menu items in the menu bar. This is not used in a ContextMenu; instead look at the HighlightSubitemBrush property.


### HighlightSubitemBrush


Get or set the brush used for menu items that aren't top-level on the menu bar, when the mouse is over them or they have keyboard focus.


### MenuBackground


Get or set the brush used for the background of the menu's drop-down area. This is different from the Background brush, which is not used in a ContextMenu.


### RoundedCorners


Get or set if the context menu has rounded corners. When true, each corner has a corner radius of 4.


### VerticalScrollBarVisibility


Get or set if a vertical scroll bar is visible for the context menu.
If the context menu is longer than the screen, the scroll bar can be used.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_cs_: The color scheme to apply.

### ApplyColorScheme(SolidShineUi.HighContrastOption)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_hco_: The high-contrast color scheme to apply.

### OnColorSchemeChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when the ColorScheme property has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


## Events

### ColorSchemeChanged


Raised when the ColorScheme property is changed.


