[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.GradientBar.md)
 
# GradientBar `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.Utils
  SolidShineUi.Utils.GradientBar[[GradientBar]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.UserControl[[UserControl]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.Utils.GradientBar
System.Windows.Controls.UserControl --> SolidShineUi.Utils.GradientBar
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | [`ColorScheme`](#colorscheme)<br>Get or set the color scheme used for this control. The color scheme can quickly apply a whole visual style to your control. | `get, set` |
| `GradientStopCollection` | [`GradientStops`](#gradientstops)<br>Get or set the list of gradient stops to display in this GradientBar. | `get, set` |
| `GradientStop` | [`SelectedGradientStop`](#selectedgradientstop)<br>Get the gradient stop that is currently selected, or returns `null` if no gradient stop is selected. | `get` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`OnColorSchemeChanged`](#oncolorschemechanged)(`DependencyObject` d, `DependencyPropertyChangedEventArgs` e)<br>Perform an action when the ColorScheme property has changed. Primarily used internally. |

#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ApplyColorScheme`](#applycolorscheme)([`ColorScheme`](./GeneratedDocs/ColorScheme) cs)<br>Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control. |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |

#### Internal  methods
| Returns | Name |
| --- | --- |
| `Delegate` | [`_CreateDelegate`](#createdelegate)(`Type` delegateType, `string` handler) |

## Details
### Inheritance
 - `IComponentConnector`
 - `UserControl`

### Constructors
#### GradientBar
```csharp
public GradientBar()
```
##### Summary
Create a new GradientBar.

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

#### InitializeComponent
```csharp
public virtual void InitializeComponent()
```
##### Summary
InitializeComponent

#### _CreateDelegate
```csharp
internal Delegate _CreateDelegate(Type delegateType, string handler)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | delegateType |   |
| `string` | handler |   |

### Properties
#### GradientStops
```csharp
public GradientStopCollection GradientStops { get; set; }
```
##### Summary
Get or set the list of gradient stops to display in this GradientBar.

#### ColorScheme
```csharp
public ColorScheme ColorScheme { get; set; }
```
##### Summary
Get or set the color scheme used for this control. The color scheme can quickly apply a whole visual style to your control.

#### SelectedGradientStop
```csharp
public GradientStop SelectedGradientStop { get; }
```
##### Summary
Get the gradient stop that is currently selected, or returns `null` if no gradient stop is selected.

### Events
#### ColorSchemeChanged
```csharp
public event DependencyPropertyChangedEventHandler ColorSchemeChanged
```
##### Summary
Raised when the ColorScheme property is changed.

#### SelectionChanged
```csharp
public event EventHandler SelectionChanged
```
##### Summary
Raised when the SelectedGradientStop is changed.

#### GradientChanged
```csharp
public event EventHandler GradientChanged
```
##### Summary
Raised when the SelectedGradientStop is changed.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
