[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.GradientBar.md)
 
GradientBar
===========

```
SolidShineUi.Utils.GradientBar
```

Interaction logic for GradientBar.xaml


## Constructors

### GradientBar


Create a new GradientBar.

## Properties

### ColorScheme


Get or set the color scheme used for this control. The color scheme can quickly apply a whole visual style to your control.


### GradientStops


Get or set the list of gradient stops to display in this GradientBar.


### SelectedGradientStop


Get the gradient stop that is currently selected, or returns ```null``` if no gradient stop is selected.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_cs_: The color scheme to apply.

### InitializeComponent


InitializeComponent

### OnColorSchemeChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when the ColorScheme property has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


## Events

### ColorSchemeChanged


Raised when the ColorScheme property is changed.


### SelectionChanged


Raised when the SelectedGradientStop is changed.


### GradientChanged


Raised when the SelectedGradientStop is changed.


