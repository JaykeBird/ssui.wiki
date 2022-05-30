TabItem
=======

```
SolidShineUi.TabItem
```

A tab that can be added onto a <see cref="T:SolidShineUi.TabControl" />. Each tab has a title, icon, and close button by default.


## Properties

### Title


Get or set the title of this tab.


### IsDirty


Get or set if the tab is dirty.


### DisplayDirtyState


Get or set if the tab should display the state of its IsDirty property. When set to true, an asterisk (*) will be added to the title when it is dirty.


### CanClose


Get or set if this tab can be closed via the UI (i.e. the close button).


### ShowIcon


Get or set if an icon is shown for this tab. The icon section of the tab will be visible if this is true, even if there is no icon set.


### CanSelect


Get or set whether this tab can be selected via UI.


### Icon


Get or set the icon to display with this tab.


### TabBackground


Get or set the brush displayed in the background of the tab. This will override the color of the TabControl itself, but transparency does allow the standard color to show through.


### Content


Get or set the content to display when this tab is selected.


### Padding


Get or set the padding (or space) applied around the tab's title and icon. (This does not set the padding for the content.)


### Visibility


Get or set if this tab is visually displayed in the UI.


### TabContextMenu


Get or set the menu that appears when you right-click on the tab in the TabControl.


### AllowDrop


Get or set if this tab can be used as a target in drag-and-drop operations.


### ToolTip


Get or set the ToolTip to display when the mouse is hovering over this tab.


### ExtraTabElement


Get or set the element to display on the right side of the tab, next to the Close button.


### IsVisible


Get or set if this tab is visible in the UI.


## Methods

### Close


Close this tab (and remove it from the TabControl), if it is currently in a TabControl.

**Remarks:**

This function can be run regardless of the state of the <c>CanClose</c> property.


### BringIntoView


Attempt to bring the current tab into view on the tab bar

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


