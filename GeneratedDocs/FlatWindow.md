[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/FlatWindow.md)
 
# FlatWindow `class`

## Description
A WPF window that has a custom, flat style and additional functionality.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.FlatWindow[[FlatWindow]]
  end
  subgraph System.Windows
System.Windows.Window[[Window]]
  end
System.Windows.Window --> SolidShineUi.FlatWindow
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Brush` | [`Background`](#background)<br>Get or set the background brush to use for the caption area (title bar). Use `ContentBackground` for the content area of the window. | `get, set` |
| `Brush` | [`BorderBrush`](#borderbrush)<br>Get or set the brush used for the border around the window. | `get, set` |
| `Thickness` | [`BorderThickness`](#borderthickness)<br>Get or set the thickness of the border of the window. Setting the thickness to 0 means the border is not visible. | `get, set` |
| `Thickness` | [`CaptionButtonPadding`](#captionbuttonpadding)<br>Gets or sets the amount of padding to use with each of the caption buttons. A higher padding will make the buttons larger. | `get, set` |
| `Brush` | [`CaptionButtonsBrush`](#captionbuttonsbrush)<br>Get or set the brush used for the icons of the caption buttons (in the top-right in non-RTL systems). | `get, set` |
| `CaptionType` | [`CaptionDisplayType`](#captiondisplaytype)<br>Gets or sets the visibility of the caption buttons (close, maximize, minimize). The actions may still be available via other methods even if the buttons are hidden. | `get, set` |
| `int` | [`CaptionHeight`](#captionheight)<br>Get or set the height of the caption (title bar) area of the window. Default is 29. | `get, set` |
| `Brush` | [`CaptionTextBrush`](#captiontextbrush)<br>Get or set the brush used for the text in the caption area (title bar). This has no effect if `ShowTitle` is false. | `get, set` |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | [`ColorScheme`](#colorscheme)<br>Get or set the color scheme to apply to the window. The color scheme can quickly apply a whole visual style to your control. | `get, set` |
| `Brush` | [`ContentBackground`](#contentbackground)<br>Get or set the brush used for the background of the content area of the window (where most content and controls are displayed). | `get, set` |
| `bool` | [`ExcludeTopLeftElementFromChrome`](#excludetopleftelementfromchrome)<br>Get or set if the top-left element should be considered part of the window chrome or not. Set to `true` to exclude it from the window chrome. | `get, set` |
| `bool` | [`ExcludeTopRightElementFromChrome`](#excludetoprightelementfromchrome)<br>Get or set if the top-right element should be considered part of the window chrome or not. Set to `true` to exclude it from the window chrome. | `get, set` |
| `bool` | [`HighContrastMode`](#highcontrastmode)<br>Get if the window's color scheme is a high contrast theme (and thus, the window is displaying high-contrast colors). | `get` |
| `Brush` | [`HighlightBrush`](#highlightbrush)<br>Get or set the brush used when one of the caption buttons (in the top-right on non-RTL systems) has focus or has the mouse over it. | `get, set` |
| `Brush` | [`InactiveBackground`](#inactivebackground)<br>Get or set the brush used for the caption area (title bar) when the window isn't focused/active. This does not change the color of the content area of the window. | `get, set` |
| `Brush` | [`InactiveTextBrush`](#inactivetextbrush)<br>Get or set the brush used for the text in the caption area (title bar) when the window isn't focused/active. This has no effect if `ShowTitle` is false. | `get, set` |
| `Brush` | [`SelectionBrush`](#selectionbrush)<br>Get or set the brush used when one of the caption buttons (in the top-right on non-RTL systems) is being clicked. | `get, set` |
| `bool` | [`ShowIcon`](#showicon)<br>Get or set if the Window.Icon should be displayed at the top-left of the window. | `get, set` |
| `bool` | [`ShowTitle`](#showtitle)<br>Get or set if the Window.Title should be displayed at the top of the window. | `get, set` |
| `UIElement` | [`TopLeftElement`](#topleftelement)<br>Gets or sets the UI element to place in the top-left corner of the window. | `get, set` |
| `UIElement` | [`TopRightElement`](#toprightelement)<br>Gets or sets the UI element to place in the top-right of the window, to the left of the caption buttons. | `get, set` |

### Methods
#### Protected  methods
| Returns | Name |
| --- | --- |
| `void` | [`OnSourceInitialized`](#onsourceinitialized)(`EventArgs` e)<br>Raises the Window.SourceInitialized event. |

#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ApplyColorScheme`](#applycolorscheme-12)(`...`)<br>Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control. |
| `void` | [`DisableMaximizeAction`](#disablemaximizeaction)()<br>Calls the native Windows method to disable the Maximize action (via the right-click menu and the like). For [FlatWindow](FlatWindow) , <br>            you'll want to update the CaptionDisplayType to remove the physical button. |
| `void` | [`DisableMaximizeAndMinimizeActions`](#disablemaximizeandminimizeactions)()<br>Calls the native Windows method to disable the Minimize and Maximize actions (via the right-click menu and the like). For [FlatWindow](FlatWindow) , <br>            you'll want to update the CaptionDisplayType to remove the physical buttons. |
| `void` | [`DisableMinimizeAction`](#disableminimizeaction)()<br>Calls the native Windows method to disable the Minimize action (via the right-click menu and the like). For [FlatWindow](FlatWindow) , <br>            you'll want to update the CaptionDisplayType to remove the physical button. |
| `void` | [`DisplaySystemMenu`](#displaysystemmenu)(`Point` p)<br>Display the system menu for this window (i.e. the menu containing values like Move, Size, Minimize, and Close), at a specified point on the screen. |

#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`OnColorSchemeChanged`](#oncolorschemechanged)(`DependencyObject` d, `DependencyPropertyChangedEventArgs` e)<br>Perform an action when the ColorScheme property has changed. Primarily used internally. |

## Details
### Summary
A WPF window that has a custom, flat style and additional functionality.

### Inheritance
 - `Window`

### Constructors
#### FlatWindow
```csharp
public FlatWindow()
```
##### Summary
Create a new FlatWindow.

### Methods
#### OnSourceInitialized
```csharp
protected override void OnSourceInitialized(EventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `EventArgs` | e |   |

##### Summary
Raises the Window.SourceInitialized event.

#### OnColorSchemeChanged
```csharp
public static void OnColorSchemeChanged(DependencyObject d, DependencyPropertyChangedEventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | d | The object containing the property that changed. |
| `DependencyPropertyChangedEventArgs` | e | Event arguments about the property change. |

##### Summary
Perform an action when the ColorScheme property has changed. Primarily used internally.

#### ApplyColorScheme [1/2]
```csharp
public void ApplyColorScheme(ColorScheme cs)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The color scheme to apply. |

##### Summary
Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

#### ApplyColorScheme [2/2]
```csharp
public void ApplyColorScheme(HighContrastOption hco)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`HighContrastOption`](./GeneratedDocs/HighContrastOption) | hco | The high-contrast color scheme to apply. |

##### Summary
Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

#### DisableMaximizeAction
```csharp
public void DisableMaximizeAction()
```
##### Summary
Calls the native Windows method to disable the Maximize action (via the right-click menu and the like). For [FlatWindow](FlatWindow) , 
            you'll want to update the CaptionDisplayType to remove the physical button.

#### DisableMinimizeAction
```csharp
public void DisableMinimizeAction()
```
##### Summary
Calls the native Windows method to disable the Minimize action (via the right-click menu and the like). For [FlatWindow](FlatWindow) , 
            you'll want to update the CaptionDisplayType to remove the physical button.

#### DisableMaximizeAndMinimizeActions
```csharp
public void DisableMaximizeAndMinimizeActions()
```
##### Summary
Calls the native Windows method to disable the Minimize and Maximize actions (via the right-click menu and the like). For [FlatWindow](FlatWindow) , 
            you'll want to update the CaptionDisplayType to remove the physical buttons.

#### DisplaySystemMenu
```csharp
public void DisplaySystemMenu(Point p)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Point` | p | The coordinates of the pixel at which to display this menu (relative to the screen). |

##### Summary
Display the system menu for this window (i.e. the menu containing values like Move, Size, Minimize, and Close), at a specified point on the screen.

### Properties
#### HighContrastMode
```csharp
public bool HighContrastMode { get; }
```
##### Summary
Get if the window's color scheme is a high contrast theme (and thus, the window is displaying high-contrast colors).

#### ColorScheme
```csharp
public ColorScheme ColorScheme { get; set; }
```
##### Summary
Get or set the color scheme to apply to the window. The color scheme can quickly apply a whole visual style to your control.

#### CaptionDisplayType
```csharp
public CaptionType CaptionDisplayType { get; set; }
```
##### Summary
Gets or sets the visibility of the caption buttons (close, maximize, minimize). The actions may still be available via other methods even if the buttons are hidden.

##### Remarks
Use the `DisableMinimizeAction` and `DisableMaximizeAction` methods to further prevent the user from being able to minimize or maximize the window.
            The standard `ResizeMode` property works as well.

#### CaptionButtonPadding
```csharp
public Thickness CaptionButtonPadding { get; set; }
```
##### Summary
Gets or sets the amount of padding to use with each of the caption buttons. A higher padding will make the buttons larger.

##### Remarks
The default value is (9,7,9,7).

#### CaptionHeight
```csharp
public int CaptionHeight { get; set; }
```
##### Summary
Get or set the height of the caption (title bar) area of the window. Default is 29.

#### TopRightElement
```csharp
public UIElement TopRightElement { get; set; }
```
##### Summary
Gets or sets the UI element to place in the top-right of the window, to the left of the caption buttons.

#### TopLeftElement
```csharp
public UIElement TopLeftElement { get; set; }
```
##### Summary
Gets or sets the UI element to place in the top-left corner of the window.

#### ShowTitle
```csharp
public bool ShowTitle { get; set; }
```
##### Summary
Get or set if the Window.Title should be displayed at the top of the window.

#### ShowIcon
```csharp
public bool ShowIcon { get; set; }
```
##### Summary
Get or set if the Window.Icon should be displayed at the top-left of the window.

#### ExcludeTopLeftElementFromChrome
```csharp
public bool ExcludeTopLeftElementFromChrome { get; set; }
```
##### Summary
Get or set if the top-left element should be considered part of the window chrome or not. Set to `true` to exclude it from the window chrome.

##### Remarks
This changes the IsHitTestVisibleInChrome property for the top-left element. If set to true, the element can be interacted with.
            If set to false, the element cannot be interacted with, and clicking, dragging, etc. acts as if you're clicking on the window's title bar.

#### ExcludeTopRightElementFromChrome
```csharp
public bool ExcludeTopRightElementFromChrome { get; set; }
```
##### Summary
Get or set if the top-right element should be considered part of the window chrome or not. Set to `true` to exclude it from the window chrome.

##### Remarks
This changes the IsHitTestVisibleInChrome property for the top-right element. If set to true, the element can be interacted with.
            If set to false, the element cannot be interacted with, and clicking, dragging, etc. acts as if you're clicking on the window's title bar.

#### BorderThickness
```csharp
public Thickness BorderThickness { get; set; }
```
##### Summary
Get or set the thickness of the border of the window. Setting the thickness to 0 means the border is not visible.

#### SelectionBrush
```csharp
public Brush SelectionBrush { get; set; }
```
##### Summary
Get or set the brush used when one of the caption buttons (in the top-right on non-RTL systems) is being clicked.

#### HighlightBrush
```csharp
public Brush HighlightBrush { get; set; }
```
##### Summary
Get or set the brush used when one of the caption buttons (in the top-right on non-RTL systems) has focus or has the mouse over it.

#### Background
```csharp
public Brush Background { get; set; }
```
##### Summary
Get or set the background brush to use for the caption area (title bar). Use `ContentBackground` for the content area of the window.

#### CaptionButtonsBrush
```csharp
public Brush CaptionButtonsBrush { get; set; }
```
##### Summary
Get or set the brush used for the icons of the caption buttons (in the top-right in non-RTL systems).

#### CaptionTextBrush
```csharp
public Brush CaptionTextBrush { get; set; }
```
##### Summary
Get or set the brush used for the text in the caption area (title bar). This has no effect if `ShowTitle` is false.

#### BorderBrush
```csharp
public Brush BorderBrush { get; set; }
```
##### Summary
Get or set the brush used for the border around the window.

#### InactiveTextBrush
```csharp
public Brush InactiveTextBrush { get; set; }
```
##### Summary
Get or set the brush used for the text in the caption area (title bar) when the window isn't focused/active. This has no effect if `ShowTitle` is false.

#### InactiveBackground
```csharp
public Brush InactiveBackground { get; set; }
```
##### Summary
Get or set the brush used for the caption area (title bar) when the window isn't focused/active. This does not change the color of the content area of the window.

#### ContentBackground
```csharp
public Brush ContentBackground { get; set; }
```
##### Summary
Get or set the brush used for the background of the content area of the window (where most content and controls are displayed).

### Events
#### ColorSchemeChanged
```csharp
public event DependencyPropertyChangedEventHandler ColorSchemeChanged
```
##### Summary
Raised when the ColorScheme property is changed.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
