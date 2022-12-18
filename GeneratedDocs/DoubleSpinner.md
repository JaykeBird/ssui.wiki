[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/DoubleSpinner.md)
 
DoubleSpinner
=============

```
SolidShineUi.DoubleSpinner
```

A control for selecting a number, via typing in a number, an arithmetic expression, or using the up and down buttons.


## Constructors

### DoubleSpinner


Create a DoubleSpinner.

## Properties

### AcceptExpressions


Get or set if the spinner should evaluate arithmetic expressions (such as "2+5") to accept as a value.


**Remarks:**

See the **SolidShineUi.ArithmeticParser** class for more info about how expressions are parsed.


### BorderBrush


Get or set the brush of the border around the control.


### BorderDisabledBrush


Get or set the brush used for the border around the control, while the control is disabled.


### ButtonBackground


Get or set the brush used for the background of the buttons of the spinner.


### ClickBrush


Get or set the brush used when a button is being clicked.


### ColorScheme


Get or set the color scheme used for this spinner. For easier color scheme management, bind this to the window or larger control you're using.


### CornerRadius


Get or set the corner radius to use around the corners of this control. Setting the corner radius to a value other than 0 displays rounded corners.


### Decimals


Get or set how many decimal places to display. Values entered with a more precise decimal point will be rounded.


### DisabledBrush


Get or set the brush used for the background of the buttons when the control is disabled.


### HighlightBrush


Get or set the brush used when a button is highlighted (i.e. has a mouse over it or keyboard focus).


### MaxValue


Get or set the maximum value allowed for this spinner (inclusive).


### MinValue


Get or set the minimum value allowed for this spinner (inclusive).


### RepeatDelay


Get or set the delay period before starting the repeatedly stepping up or down while the button is held, in milliseconds. Default is 300 milliseconds.


### ShowArrows


Get or set whether the up and down arrow buttons are shown.


### Step


Get or set how much to change the value by when you press the up or down button.


### Value


Get or set the value of the spinner.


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


### ValidateValue


Validate the value and update the UI if neede.

## Events

### PropertyChanged


Raised when the Value, Decimals, MinValue, or MaxValue properties are changed. Used internally to trigger revalidating the value.


### ValueChanged


Raised when the Value property is changed.


### ValueValidated


Raised when the Value property is validated, and changed to a valid value if needed.


### ColorSchemeChanged


Raised when the ColorScheme property is changed.


### RepeatDelayChanged


Raised when the RepeatDelay property is changed.


### CornerRadiusChanged


Raised when the CornerRadius property is changed.


### ShowArrowsChanged


Raised when the ShowArrows property is changed.


