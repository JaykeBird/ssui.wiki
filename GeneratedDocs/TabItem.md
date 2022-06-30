[Return to home](Home) | [View raw text](GeneratedDocs/TabItem.md)
 
TabItem
=======

```
SolidShineUi.TabItem
```

A tab that can be added onto a **SolidShineUi.TabControl**. Each tab has a title, icon, and close button by default.


## Constructors

### TabItem


Create a TabItem.

## Properties

### AllowDrop


Get or set if this tab can be used as a target in drag-and-drop operations.


### CanClose


Get or set if this tab can be closed via the UI (i.e. the close button).


### CanSelect


Get or set whether this tab can be selected via UI.


### Content


Get or set the content to display when this tab is selected.


### DisplayDirtyState


Get or set if the tab should display the state of its IsDirty property. When set to true, an asterisk (*) will be added to the title when it is dirty.


### ExtraTabElement


Get or set the element to display on the right side of the tab, next to the Close button.


### Icon


Get or set the icon to display with this tab.


### IsDirty


Get or set if the tab is dirty.


### IsVisible


Get or set if this tab is visible in the UI.


### Padding


Get or set the padding (or space) applied around the tab's title and icon. (This does not set the padding for the content.)


### ShowIcon


Get or set if an icon is shown for this tab. The icon section of the tab will be visible if this is true, even if there is no icon set.


### TabBackground


Get or set the brush displayed in the background of the tab. This will override the color of the TabControl itself, but transparency does allow the standard color to show through.


### TabContextMenu


Get or set the menu that appears when you right-click on the tab in the TabControl.


### Title


Get or set the title of this tab.


### ToolTip


Get or set the ToolTip to display when the mouse is hovering over this tab.


### Visibility


Get or set if this tab is visually displayed in the UI.


## Methods

### BringIntoView


Attempt to bring the current tab into view on the tab bar

### Close


Close this tab (and remove it from the TabControl), if it is currently in a TabControl.

**Remarks:**

This function can be run regardless of the state of the <c>CanClose</c> property.


## Events

### IconChanged


Raised when the tab's icon is changed.


### TabBackgroundChanged


Raised when the tab's background is changed.


### ContentChanged


Raised when the tab's content property is changed.


### VisibilityChanged


Raised when the tab's visibility property is changed.


### ToolTipChanged


Raised when the tab's ToolTip property is changed.


