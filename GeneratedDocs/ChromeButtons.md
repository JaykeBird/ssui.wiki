ChromeButtons
=============

```
SolidShineUi.ChromeButtons
```

Interaction logic for ChromeButtons.xaml


## Constructors

### ChromeButtons


Initializes a new instance of the **SolidShineUi.ChromeButtons** class.

## Properties

### DisplayType


Gets or sets the visibility of the buttons.


### HighlightBrush


Get or set the brush used when a button is being highlighted.


### MarginButton


Gets or sets the margin button.


### SelectionBrush


Get or set the brush used when a button is being clicked.


## Methods

### CaptionButtonsLoaded(object, System.Windows.RoutedEventArgs)


Event when the control is loaded.

**Parameters:**

_sender_: The sender.

_e_: The **System.Windows.RoutedEventArgs** instance containing the event data.


### CloseButtonClick(object, System.Windows.RoutedEventArgs)


Action on the button to close the window.

**Parameters:**

_sender_: The sender.

_e_: The **System.Windows.RoutedEventArgs** instance containing the event data.


### GetTopParent


Gets the top parent (Window).

### InitializeComponent


InitializeComponent

### MinimizeButtonClick(object, System.Windows.RoutedEventArgs)


Minimizes the Window.

**Parameters:**

_sender_: The sender.

_e_: The **System.Windows.RoutedEventArgs** instance containing the event data.


### RestoreButtonClick(object, System.Windows.RoutedEventArgs)


Changes the view of the window (maximized or normal).

**Parameters:**

_sender_: The sender.

_e_: The **System.Windows.RoutedEventArgs** instance containing the event data.


## Fields

### _parent


The parent Window of the control.


### MarginButtonProperty


The dependency property for the Margin between the buttons.


### Full


Display the close, maximize/restore, and minimize buttons.


### Close


Display only the close button.


### MinimizeClose


Display only the close and minimize buttons.


### MaximizeClose


Display only the close and maximize/restore buttons.


### TypeProperty


The dependency property for the Margin between the buttons.


