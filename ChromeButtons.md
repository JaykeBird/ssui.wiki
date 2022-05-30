ChromeButtons
=============

```
SolidShineUi.ChromeButtons
```

Interaction logic for ChromeButtons.xaml


## Properties

### MarginButton


Gets or sets the margin button.


### DisplayType


Gets or sets the visibility of the buttons.


## Methods

### #ctor


Initializes a new instance of the <see cref="T:SolidShineUi.ChromeButtons" /> class.

### CaptionButtonsLoaded(System.Object,System.Windows.RoutedEventArgs)


Event when the control is loaded.

**Parameters:**
_sender_: The sender.

_e_: The <see cref="T:System.Windows.RoutedEventArgs" /> instance containing the event data.


### CloseButtonClick(System.Object,System.Windows.RoutedEventArgs)


Action on the button to close the window.

**Parameters:**
_sender_: The sender.

_e_: The <see cref="T:System.Windows.RoutedEventArgs" /> instance containing the event data.


### RestoreButtonClick(System.Object,System.Windows.RoutedEventArgs)


Changes the view of the window (maximized or normal).

**Parameters:**
_sender_: The sender.

_e_: The <see cref="T:System.Windows.RoutedEventArgs" /> instance containing the event data.


### MinimizeButtonClick(System.Object,System.Windows.RoutedEventArgs)


Minimizes the Window.

**Parameters:**
_sender_: The sender.

_e_: The <see cref="T:System.Windows.RoutedEventArgs" /> instance containing the event data.


### GetTopParent


Gets the top parent (Window).

### InitializeComponent


InitializeComponent

## Fields

### _parent


The parent Window of the control.


### MarginButtonProperty


The dependency property for the Margin between the buttons.


### CaptionType.Full


Display the close, maximize/restore, and minimize buttons.


### CaptionType.Close


Display only the close button.


### CaptionType.MinimizeClose


Display only the close and minimize buttons.


### CaptionType.MaximizeClose


Display only the close and maximize/restore buttons.


### TypeProperty


The dependency property for the Margin between the buttons.


