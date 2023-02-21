[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.ColorListItem.md)
 
# ColorListItem `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.Utils
  SolidShineUi.Utils.ColorListItem[[ColorListItem]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
  subgraph SolidShineUi
  SolidShineUi.SelectableUserControl[[SelectableUserControl]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.Utils.ColorListItem
SolidShineUi.SelectableUserControl --> SolidShineUi.Utils.ColorListItem
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Color` | [`Color`](#color)<br>Get or set the color to display in the ColorListItem. | `get, set` |
| [`ColorListItemDisplay`](./GeneratedDocs/Utils.ColorListItemDisplay) | [`DisplayMode`](#displaymode)<br>Get or set the text to display with the color, such as RGB values or HEX values. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |

#### Internal  methods
| Returns | Name |
| --- | --- |
| `Delegate` | [`_CreateDelegate`](#createdelegate)(`Type` delegateType, `string` handler) |

## Details
### Inheritance
 - `IComponentConnector`
 - [
`SelectableUserControl`
](./GeneratedDocs/SelectableUserControl)

### Constructors
#### ColorListItem [1/3]
```csharp
public ColorListItem()
```
##### Summary
Create a ColorListItem.

#### ColorListItem [2/3]
```csharp
public ColorListItem(Color col)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | col | The color to display in this ColorListItem. |

##### Summary
Create a ColorListItem, with the Color property preset.

#### ColorListItem [3/3]
```csharp
public ColorListItem(Color col, ColorListItemDisplay displayMode)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Color` | col | The color to display in this ColorListItem. |
| [`ColorListItemDisplay`](./GeneratedDocs/Utils.ColorListItemDisplay) | displayMode | The display mode to use for the text in the ColorListItem. |

##### Summary
Create a ColorListItem, with the Color and DisplayMode properties preset.

### Methods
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
#### DisplayMode
```csharp
public ColorListItemDisplay DisplayMode { get; set; }
```
##### Summary
Get or set the text to display with the color, such as RGB values or HEX values.

#### Color
```csharp
public Color Color { get; set; }
```
##### Summary
Get or set the color to display in the ColorListItem.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
