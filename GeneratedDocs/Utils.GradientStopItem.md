[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.GradientStopItem.md)
 
GradientStopItem
================

```
SolidShineUi.Utils.GradientStopItem
```

Interaction logic for GradientStopItem.xaml


## Constructors

### GradientStopItem


Create a GradientStopItem, with default property values.

### GradientStopItem(double, System.Windows.Media.Color)


Create a GradientStopItem, with preset property values.

**Parameters:**

_offset_: The offset from the gradient's start point where this stop appears.

_color_: The color of this gradient stop.


### GradientStopItem(System.Windows.Media.GradientStop)


Create a GradientStopItem, generated from a GradientStop.

**Parameter:**
_stop_: The GradientStop to load property values from.

## Properties

### ClickOnPress


Gets or sets whether the Click event should be raised when the checkbox is pressed, rather than when it is released.


### Color


Get or set the color for this gradient stop.


### GradientStop


Get or set the gradient stop for this GradientStopItem.


### IsSelected


Get or set whether this gradient stop is selected for editing.


### Offset


Get or set the offset value for this gradient stop. The offset determines how far along the gradient this stop occurs.


### StopFill


Get or set the brush used for the background of the gradient stop glyph.


### StopSelectedFill


Get or set the brush used for the background of the stop glyph while it is selected
(i.e. the ```IsSelected``` property is true).


## Methods

### DoClick


Perform a click programattically. The checkbox responds the same way as if it was clicked by the user.

### InitializeComponent


InitializeComponent

### PerformClick(bool)


If the button is prepared by PerformPress, perform the Click actions, including raising the Click event.

**Parameter:**
_rightClick_: Determine whether this should be treated as a right click (which usually invokes a context menu).

### PerformPress(bool)


Sets up the button to be clicked. This must be run before PerformClick.

**Parameter:**
_rightClick_: Determine whether this should be treated as a right click (which usually invokes a context menu).

## Fields

### OffsetProperty


A dependency property object backing the related property. See the property itself for more details.


### ColorProperty


A dependency property object backing the related property. See the property itself for more details.


### IsSelectedProperty


A dependency property object backing the related property. See the property itself for more details.


## Events

### Click


Raised when the check box is clicked.


### RightClick


Raised when the check box is right-clicked.


