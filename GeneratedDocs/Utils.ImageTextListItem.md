[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.ImageTextListItem.md)
 
# ImageTextListItem `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.Utils
  SolidShineUi.Utils.ImageTextListItem[[ImageTextListItem]]
  end
  subgraph System.Windows.Input
System.Windows.Input.ICommandSource[[ICommandSource]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
  subgraph SolidShineUi
  SolidShineUi.SelectableUserControl[[SelectableUserControl]]
  end
System.Windows.Input.ICommandSource --> SolidShineUi.Utils.ImageTextListItem
System.Windows.Markup.IComponentConnector --> SolidShineUi.Utils.ImageTextListItem
SolidShineUi.SelectableUserControl --> SolidShineUi.Utils.ImageTextListItem
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Brush` | [`ButtonBackground`](#buttonbackground)<br>Get or set the brush used for the background of the Remove button in the control. | `get, set` |
| `Brush` | [`ButtonBackgroundDisabledBrush`](#buttonbackgrounddisabledbrush)<br>Get or set the brush used for the background of the Remove button when the control is disabled. | `get, set` |
| `Brush` | [`ButtonBorderDisabledBrush`](#buttonborderdisabledbrush)<br>Get or set the brush used for the border of the Remove button when the control is disabled. | `get, set` |
| `Brush` | [`ButtonClickBrush`](#buttonclickbrush)<br>Get or set the brush used for the Remove button when it is being clicked. | `get, set` |
| `Brush` | [`ButtonHighlightBrush`](#buttonhighlightbrush)<br>Get or set the brush used for the Remove button when it is highlighted (i.e. has mouse over it, or has keyboard focus). | `get, set` |
| `object` | [`ButtonToolTip`](#buttontooltip)<br>Get or set the tooltip to display with the Remove button. | `get, set` |
| `bool` | [`CanRemove`](#canremove)<br>Get or set if this item can be removed. If true, the Remove button is visible; if false, the Remove button is hidden. | `get, set` |
| `ICommand` | [`Command`](#command)<br>Get or set the command that is executed when the Remove button is pressed. | `get, set` |
| `object` | [`CommandParameter`](#commandparameter)<br>Get or set the parameter sent with the command when it is executed. | `get, set` |
| `IInputElement` | [`CommandTarget`](#commandtarget)<br>Get or set the target of the command. | `get, set` |
| `ImageSource` | [`Icon`](#icon)<br>Get or set the icon displayed on the left side of the control. | `get, set` |
| `bool` | [`ShowIcon`](#showicon)<br>Get or set if the icon on the left side of the control should be visible. | `get, set` |
| `string` | [`Title`](#title)<br>Get or set the title or text to display within the control. | `get, set` |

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
 - `ICommandSource`
 - `IComponentConnector`
 - [
`SelectableUserControl`
](./GeneratedDocs/SelectableUserControl)

### Constructors
#### ImageTextListItem
```csharp
public ImageTextListItem()
```
##### Summary
Create an ImageTextListItem.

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
#### Title
```csharp
public string Title { get; set; }
```
##### Summary
Get or set the title or text to display within the control.

#### CanRemove
```csharp
public bool CanRemove { get; set; }
```
##### Summary
Get or set if this item can be removed. If true, the Remove button is visible; if false, the Remove button is hidden.

#### ShowIcon
```csharp
public bool ShowIcon { get; set; }
```
##### Summary
Get or set if the icon on the left side of the control should be visible.

#### Icon
```csharp
public ImageSource Icon { get; set; }
```
##### Summary
Get or set the icon displayed on the left side of the control.

#### ButtonBackground
```csharp
public Brush ButtonBackground { get; set; }
```
##### Summary
Get or set the brush used for the background of the Remove button in the control.

#### ButtonHighlightBrush
```csharp
public Brush ButtonHighlightBrush { get; set; }
```
##### Summary
Get or set the brush used for the Remove button when it is highlighted (i.e. has mouse over it, or has keyboard focus).

#### ButtonClickBrush
```csharp
public Brush ButtonClickBrush { get; set; }
```
##### Summary
Get or set the brush used for the Remove button when it is being clicked.

#### ButtonBackgroundDisabledBrush
```csharp
public Brush ButtonBackgroundDisabledBrush { get; set; }
```
##### Summary
Get or set the brush used for the background of the Remove button when the control is disabled.

#### ButtonBorderDisabledBrush
```csharp
public Brush ButtonBorderDisabledBrush { get; set; }
```
##### Summary
Get or set the brush used for the border of the Remove button when the control is disabled.

#### Command
```csharp
public ICommand Command { get; set; }
```
##### Summary
Get or set the command that is executed when the Remove button is pressed.

#### CommandParameter
```csharp
public object CommandParameter { get; set; }
```
##### Summary
Get or set the parameter sent with the command when it is executed.

#### CommandTarget
```csharp
public IInputElement CommandTarget { get; set; }
```
##### Summary
Get or set the target of the command.

#### ButtonToolTip
```csharp
public object ButtonToolTip { get; set; }
```
##### Summary
Get or set the tooltip to display with the Remove button.

### Events
#### RequestRemove
```csharp
public event EventHandler RequestRemove
```
##### Summary
Raised when the control requested to be removed, such as when the Remove button is clicked.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
