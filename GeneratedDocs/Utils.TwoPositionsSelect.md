[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.TwoPositionsSelect.md)
 
# TwoPositionsSelect `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.Utils
  SolidShineUi.Utils.TwoPositionsSelect[[TwoPositionsSelect]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.UserControl[[UserControl]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.Utils.TwoPositionsSelect
System.Windows.Controls.UserControl --> SolidShineUi.Utils.TwoPositionsSelect
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Brush` | [`BackgroundDisabledBrush`](#backgrounddisabledbrush)<br>Get or set the brush to use for the background of the TwoPositionsSelect's box when it is disabled. | `get, set` |
| `Brush` | [`BorderBrush`](#borderbrush)<br>Get or set the brush used for the border of the TwoPositionsSelect's box. | `get, set` |
| `Brush` | [`BorderDisabledBrush`](#borderdisabledbrush)<br>Get or set the brush to use for the border of the cotnrol, while the control is disabled. | `get, set` |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | [`ColorScheme`](#colorscheme)<br>Get or set the color scheme used for this TwoPositionsSelect. For easier color scheme management, bind this to the window or larger control you're using. | `get, set` |
| `Brush` | [`ControlBackground`](#controlbackground)<br>Get or set the brush used for the background of the TwoPositionsSelect's box. | `get, set` |
| `ObservableCollection`&lt;`double`&gt; | [`HorizontalSnapPoints`](#horizontalsnappoints)<br>Get or set the list of snap points that are displayed along the horizontal (X) axis of the control. `0.0` represents the far left of the control, and `1.0` represents the far right of the control. | `get, set` |
| `double` | [`KeyMoveStep`](#keymovestep)<br>Get or set the amount the selector is moved each time an arrow key is pressed (while the control is focused). | `get, set` |
| `Brush` | [`KeyboardFocusHighlight`](#keyboardfocushighlight)<br>Get or set the brush used for the outline when the control is keyboard focused. | `get, set` |
| `double` | [`SelectedHeight1`](#selectedheight1)<br>Get or set the first selected value on the vertical (Y) axis.<br>            This is how far from the top of the control that the selector is, on a relative scale from `0.0` to `1.0` . | `get, set` |
| `double` | [`SelectedHeight2`](#selectedheight2)<br>Get or set the second selected value on the vertical (Y) axis.<br>            This is how far from the top of the control that the selector is, on a relative scale from `0.0` to `1.0` . | `get, set` |
| `double` | [`SelectedWidth1`](#selectedwidth1)<br>Get or set the first selected value on the horizontal (X) axis.<br>            This is how far from the left edge of the control that the selector is, on a relative scale from `0.0` to `1.0` . | `get, set` |
| `double` | [`SelectedWidth2`](#selectedwidth2)<br>Get or set the second selected value on the horizontal (X) axis.<br>            This is how far from the left edge of the control that the selector is, on a relative scale from `0.0` to `1.0` . | `get, set` |
| `Brush` | [`SelectorBrush`](#selectorbrush)<br>Get or set the brush used for the selector ellipses in the TwoPositionsSelect. | `get, set` |
| `Brush` | [`SelectorDisabledBrush`](#selectordisabledbrush)<br>Get or set the brush used for the check mark when the control is disabled. | `get, set` |
| `double` | [`SelectorSize`](#selectorsize)<br>Get or set the size of the selector. The larger the selector, the easier it will be to see and also to click and drag, but also harder to visualize a particular value. | `get, set` |
| `double` | [`SnapDistance`](#snapdistance)<br>The distance, in pixels, within which the selector should snap to the nearest snap line.<br>            The larger the distance, the further the selector can be away from a snap line before it snaps to the line. | `get, set` |
| `Brush` | [`SnapLineBrush`](#snaplinebrush)<br>Get or set the brush used for the snap point lines. | `get, set` |
| `bool` | [`SnapToSnapLines`](#snaptosnaplines)<br>Get or set if the selector should snap to the snap lines within the control. | `get, set` |
| `ObservableCollection`&lt;`double`&gt; | [`VerticalSnapPoints`](#verticalsnappoints)<br>Get or set the list of snap points that are displayed along the vertical (Y) axis of the control. `0.0` represents the far top of the control, and `1.0` represents the far bottom of the control. | `get, set` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`OnColorSchemeChanged`](#oncolorschemechanged)(`DependencyObject` d, `DependencyPropertyChangedEventArgs` e)<br>Perform an action when the ColorScheme property has changed. Primarily used internally. |
| `void` | [`OnKeyboardFocusHighlightBrushChanged`](#onkeyboardfocushighlightbrushchanged)(`DependencyObject` d, `DependencyPropertyChangedEventArgs` e)<br>Perform an action when a property of an object has changed. Primarily used internally. |
| `void` | [`OnSnapLineBrushChanged`](#onsnaplinebrushchanged)(`DependencyObject` d, `DependencyPropertyChangedEventArgs` e)<br>Perform an action when a property of an object has changed. Primarily used internally. |

#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ApplyColorScheme`](#applycolorscheme)([`ColorScheme`](./GeneratedDocs/ColorScheme) cs)<br>Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control. |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |

#### Protected internal  methods
| Returns | Name |
| --- | --- |
| `void` | [`UpdateKeyboardFocusHighlightBrush`](#updatekeyboardfocushighlightbrush)()<br>An internal method to use for updating the brush when this control has keyboard focus. |
| `void` | [`UpdateSnapLineBrush`](#updatesnaplinebrush)()<br>Updates the visuals of the snap lines in the control to match the SnapLineBrush property. |

## Details
### Inheritance
 - `IComponentConnector`
 - `UserControl`

### Constructors
#### TwoPositionsSelect
```csharp
public TwoPositionsSelect()
```
##### Summary
Create a TwoPositionsSelect.

### Methods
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

#### ApplyColorScheme
```csharp
public void ApplyColorScheme(ColorScheme cs)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The color scheme to apply. |

##### Summary
Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

#### OnSnapLineBrushChanged
```csharp
public static void OnSnapLineBrushChanged(DependencyObject d, DependencyPropertyChangedEventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | d | The object containing the property that changed. |
| `DependencyPropertyChangedEventArgs` | e | Event arguments about the property change. |

##### Summary
Perform an action when a property of an object has changed. Primarily used internally.

#### UpdateSnapLineBrush
```csharp
protected internal void UpdateSnapLineBrush()
```
##### Summary
Updates the visuals of the snap lines in the control to match the SnapLineBrush property.

#### OnKeyboardFocusHighlightBrushChanged
```csharp
public static void OnKeyboardFocusHighlightBrushChanged(DependencyObject d, DependencyPropertyChangedEventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | d | The object containing the property that changed. |
| `DependencyPropertyChangedEventArgs` | e | Event arguments about the property change. |

##### Summary
Perform an action when a property of an object has changed. Primarily used internally.

#### UpdateKeyboardFocusHighlightBrush
```csharp
protected internal void UpdateKeyboardFocusHighlightBrush()
```
##### Summary
An internal method to use for updating the brush when this control has keyboard focus.

#### InitializeComponent
```csharp
public virtual void InitializeComponent()
```
##### Summary
InitializeComponent

### Properties
#### ColorScheme
```csharp
public ColorScheme ColorScheme { get; set; }
```
##### Summary
Get or set the color scheme used for this TwoPositionsSelect. For easier color scheme management, bind this to the window or larger control you're using.

#### ControlBackground
```csharp
public Brush ControlBackground { get; set; }
```
##### Summary
Get or set the brush used for the background of the TwoPositionsSelect's box.

#### SelectorBrush
```csharp
public Brush SelectorBrush { get; set; }
```
##### Summary
Get or set the brush used for the selector ellipses in the TwoPositionsSelect.

#### BackgroundDisabledBrush
```csharp
public Brush BackgroundDisabledBrush { get; set; }
```
##### Summary
Get or set the brush to use for the background of the TwoPositionsSelect's box when it is disabled.

#### BorderDisabledBrush
```csharp
public Brush BorderDisabledBrush { get; set; }
```
##### Summary
Get or set the brush to use for the border of the cotnrol, while the control is disabled.

#### SelectorDisabledBrush
```csharp
public Brush SelectorDisabledBrush { get; set; }
```
##### Summary
Get or set the brush used for the check mark when the control is disabled.

#### BorderBrush
```csharp
public Brush BorderBrush { get; set; }
```
##### Summary
Get or set the brush used for the border of the TwoPositionsSelect's box.

#### SnapLineBrush
```csharp
public Brush SnapLineBrush { get; set; }
```
##### Summary
Get or set the brush used for the snap point lines.

#### KeyboardFocusHighlight
```csharp
public Brush KeyboardFocusHighlight { get; set; }
```
##### Summary
Get or set the brush used for the outline when the control is keyboard focused.

#### SnapToSnapLines
```csharp
public bool SnapToSnapLines { get; set; }
```
##### Summary
Get or set if the selector should snap to the snap lines within the control.

#### SnapDistance
```csharp
public double SnapDistance { get; set; }
```
##### Summary
The distance, in pixels, within which the selector should snap to the nearest snap line.
            The larger the distance, the further the selector can be away from a snap line before it snaps to the line.

#### HorizontalSnapPoints
```csharp
public ObservableCollection<double> HorizontalSnapPoints { get; set; }
```
##### Summary
Get or set the list of snap points that are displayed along the horizontal (X) axis of the control. `0.0` represents the far left of the control, and `1.0` represents the far right of the control.

#### VerticalSnapPoints
```csharp
public ObservableCollection<double> VerticalSnapPoints { get; set; }
```
##### Summary
Get or set the list of snap points that are displayed along the vertical (Y) axis of the control. `0.0` represents the far top of the control, and `1.0` represents the far bottom of the control.

#### SelectorSize
```csharp
public double SelectorSize { get; set; }
```
##### Summary
Get or set the size of the selector. The larger the selector, the easier it will be to see and also to click and drag, but also harder to visualize a particular value.

#### KeyMoveStep
```csharp
public double KeyMoveStep { get; set; }
```
##### Summary
Get or set the amount the selector is moved each time an arrow key is pressed (while the control is focused).

#### SelectedWidth1
```csharp
public double SelectedWidth1 { get; set; }
```
##### Summary
Get or set the first selected value on the horizontal (X) axis.
            This is how far from the left edge of the control that the selector is, on a relative scale from `0.0` to `1.0` .

#### SelectedHeight1
```csharp
public double SelectedHeight1 { get; set; }
```
##### Summary
Get or set the first selected value on the vertical (Y) axis.
            This is how far from the top of the control that the selector is, on a relative scale from `0.0` to `1.0` .

#### SelectedWidth2
```csharp
public double SelectedWidth2 { get; set; }
```
##### Summary
Get or set the second selected value on the horizontal (X) axis.
            This is how far from the left edge of the control that the selector is, on a relative scale from `0.0` to `1.0` .

#### SelectedHeight2
```csharp
public double SelectedHeight2 { get; set; }
```
##### Summary
Get or set the second selected value on the vertical (Y) axis.
            This is how far from the top of the control that the selector is, on a relative scale from `0.0` to `1.0` .

### Events
#### ColorSchemeChanged
```csharp
public event DependencyPropertyChangedEventHandler ColorSchemeChanged
```
##### Summary
Raised when the ColorScheme property is changed.

#### SelectedPositionChanged
```csharp
public event EventHandler SelectedPositionChanged
```
##### Summary
Raised when any of the SelectedHeight or SelectedWidth properties change (i.e., when the selector was moved).

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
