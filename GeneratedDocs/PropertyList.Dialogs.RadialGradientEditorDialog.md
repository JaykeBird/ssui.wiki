[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.Dialogs.RadialGradientEditorDialog.md)
 
# RadialGradientEditorDialog `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList.Dialogs
  SolidShineUi.PropertyList.Dialogs.RadialGradientEditorDialog[[RadialGradientEditorDialog]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
  subgraph SolidShineUi
  SolidShineUi.FlatWindow[[FlatWindow]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.PropertyList.Dialogs.RadialGradientEditorDialog
SolidShineUi.FlatWindow --> SolidShineUi.PropertyList.Dialogs.RadialGradientEditorDialog
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`DialogResult`](#dialogresult)<br>Get or set the result the user selected for this dialog; `true` is "OK", `false` is "Cancel" or the window was closed without making a choice. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `RadialGradientBrush` | [`GetGradientBrush`](#getgradientbrush)()<br>Get a RadialGradientBrush based upon the options selected in this dialog. |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |
| `void` | [`LoadGradient`](#loadgradient)(`RadialGradientBrush` rgb)<br>Load in a RadialGradientBrush into this dialog for viewing/editing. |

#### Internal  methods
| Returns | Name |
| --- | --- |
| `Delegate` | [`_CreateDelegate`](#createdelegate)(`Type` delegateType, `string` handler) |

## Details
### Inheritance
 - `IComponentConnector`
 - [
`FlatWindow`
](./GeneratedDocs/FlatWindow)

### Constructors
#### RadialGradientEditorDialog [1/4]
```csharp
public RadialGradientEditorDialog()
```
##### Summary
Create a LinearGradientEditorDialog.

#### RadialGradientEditorDialog [2/4]
```csharp
public RadialGradientEditorDialog(ColorScheme cs)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs |   |

##### Summary
Create a LinearGradientEditorDialog, with the color scheme pre-defined.

#### RadialGradientEditorDialog [3/4]
```csharp
public RadialGradientEditorDialog(RadialGradientBrush br)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `RadialGradientBrush` | br |   |

##### Summary
Create a LinearGradientEditorDialog, with a linear gradient brush preloaded.

#### RadialGradientEditorDialog [4/4]
```csharp
public RadialGradientEditorDialog(ColorScheme cs, RadialGradientBrush br)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs |   |
| `RadialGradientBrush` | br |   |

##### Summary
Create a LinearGradientEditorDialog, with the color scheme pre-defined and the linear gradient brush preloaded.

### Methods
#### LoadGradient
```csharp
public void LoadGradient(RadialGradientBrush rgb)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `RadialGradientBrush` | rgb | The RadialGradientBrush to load in. |

##### Summary
Load in a RadialGradientBrush into this dialog for viewing/editing.

#### GetGradientBrush
```csharp
public RadialGradientBrush GetGradientBrush()
```
##### Summary
Get a RadialGradientBrush based upon the options selected in this dialog.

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
#### DialogResult
```csharp
public bool DialogResult { get; set; }
```
##### Summary
Get or set the result the user selected for this dialog; `true` is "OK", `false` is "Cancel" or the window was closed without making a choice.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
