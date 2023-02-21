[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ChromeButtons.md)
 
# ChromeButtons `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.ChromeButtons[[ChromeButtons]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.UserControl[[UserControl]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.ChromeButtons
System.Windows.Controls.UserControl --> SolidShineUi.ChromeButtons
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Thickness` | [`ButtonPadding`](#buttonpadding)<br>Gets or sets the internal padding in each of the caption buttons. | `get, set` |
| `CaptionType` | [`DisplayType`](#displaytype)<br>Gets or sets the visibility of the caption buttons, specifically which buttons should be visible. | `get, set` |
| `Brush` | [`HighlightBrush`](#highlightbrush)<br>Get or set the brush used when a button is being highlighted. | `get, set` |
| `Thickness` | [`MarginButton`](#marginbutton)<br>Gets or sets the margin (spacing) around each of the caption buttons. | `get, set` |
| `Brush` | [`SelectionBrush`](#selectionbrush)<br>Get or set the brush used when a button is being clicked. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |

## Details
### Inheritance
 - `IComponentConnector`
 - `UserControl`

### Nested types
#### Enums
 - `CaptionType`

### Constructors
#### ChromeButtons
```csharp
public ChromeButtons()
```
##### Summary
Initializes a new instance of the [ChromeButtons](ChromeButtons) class.

### Methods
#### InitializeComponent
```csharp
public virtual void InitializeComponent()
```
##### Summary
InitializeComponent

### Properties
#### ButtonPadding
```csharp
public Thickness ButtonPadding { get; set; }
```
##### Summary
Gets or sets the internal padding in each of the caption buttons.

#### MarginButton
```csharp
public Thickness MarginButton { get; set; }
```
##### Summary
Gets or sets the margin (spacing) around each of the caption buttons.

#### DisplayType
```csharp
public CaptionType DisplayType { get; set; }
```
##### Summary
Gets or sets the visibility of the caption buttons, specifically which buttons should be visible.

##### Remarks
Note that this does not disable these functions from being possible with a window, it only hides the buttons in the top corner.
            Please use [FlatWindow](./GeneratedDocs/FlatWindow).DisableMaximizeAction and [FlatWindow](./GeneratedDocs/FlatWindow).DisableMinimizeAction to disable actions in a window.

##### Value
The visible buttons.

#### SelectionBrush
```csharp
public Brush SelectionBrush { get; set; }
```
##### Summary
Get or set the brush used when a button is being clicked.

#### HighlightBrush
```csharp
public Brush HighlightBrush { get; set; }
```
##### Summary
Get or set the brush used when a button is being highlighted.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
