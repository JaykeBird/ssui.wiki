[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/SelectableUserControl.md)
 
# SelectableUserControl `class`

## Description
The basic control that can be added into a SelectPanel. Extend this class to create your own UI elements to use with the SelectPanel.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.SelectableUserControl[[SelectableUserControl]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.UserControl[[UserControl]]
  end
System.Windows.Controls.UserControl --> SolidShineUi.SelectableUserControl
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Brush` | [`Background`](#background)<br>Get or set the brush to use for the background of this control. | `get, set` |
| `bool` | [`CanSelect`](#canselect)<br>Get or set if this control can be selected. | `get, set` |
| `Brush` | [`ClickBrush`](#clickbrush)<br>Get or set the brush to use for the background of this control while it is being clicked. | `get, set` |
| `Brush` | [`HighlightBrush`](#highlightbrush)<br>Get or set the brush to use for the background of this contol while it is highlighted (i.e. has a mouse over it, or has keyboard focus). | `get, set` |
| `bool` | [`IsSelected`](#isselected)<br>Get or set if this control is currently selected. | `get, set` |
| `Brush` | [`SelectedBrush`](#selectedbrush)<br>Get or set the brush to use for the background of this control while it is selected. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ApplyColorScheme`](#applycolorscheme)([`ColorScheme`](./GeneratedDocs/ColorScheme) cs)<br>When overridden by a derived class, this method is automatically called each time the color scheme is updated by the parent SelectPanel. Use this to update child controls. |
| `void` | [`SetIsSelectedWithSource`](#setisselectedwithsource)(`bool` value, [`SelectionChangeTrigger`](./GeneratedDocs/SelectionChangeTrigger) triggerMethod, `object` triggerSource)<br>Set the [SelectableUserControl](SelectableUserControl).[IsSelected](#isselected) value of this control, while also defining how the selection was changed. |

## Details
### Summary
The basic control that can be added into a SelectPanel. Extend this class to create your own UI elements to use with the SelectPanel.

### Inheritance
 - `UserControl`

### Constructors
#### SelectableUserControl
```csharp
public SelectableUserControl()
```
##### Summary
Create a SelectableUserControl.

### Methods
#### ApplyColorScheme
```csharp
public virtual void ApplyColorScheme(ColorScheme cs)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The new color scheme. |

##### Summary
When overridden by a derived class, this method is automatically called each time the color scheme is updated by the parent SelectPanel. Use this to update child controls.

#### SetIsSelectedWithSource
```csharp
public void SetIsSelectedWithSource(bool value, SelectionChangeTrigger triggerMethod, object triggerSource)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `bool` | value | The value to set [SelectableUserControl](SelectableUserControl).[IsSelected](#isselected) to. |
| [`SelectionChangeTrigger`](./GeneratedDocs/SelectionChangeTrigger) | triggerMethod | The source or method used to trigger the change in selection. |
| `object` | triggerSource | The object that triggered the change. |

##### Summary
Set the [SelectableUserControl](SelectableUserControl).[IsSelected](#isselected) value of this control, while also defining how the selection was changed.

### Properties
#### ClickBrush
```csharp
public Brush ClickBrush { get; set; }
```
##### Summary
Get or set the brush to use for the background of this control while it is being clicked.

#### Background
```csharp
public Brush Background { get; set; }
```
##### Summary
Get or set the brush to use for the background of this control.

#### SelectedBrush
```csharp
public Brush SelectedBrush { get; set; }
```
##### Summary
Get or set the brush to use for the background of this control while it is selected.

#### HighlightBrush
```csharp
public Brush HighlightBrush { get; set; }
```
##### Summary
Get or set the brush to use for the background of this contol while it is highlighted (i.e. has a mouse over it, or has keyboard focus).

#### CanSelect
```csharp
public bool CanSelect { get; set; }
```
##### Summary
Get or set if this control can be selected.

#### IsSelected
```csharp
public bool IsSelected { get; set; }
```
##### Summary
Get or set if this control is currently selected.

### Events
#### SelectionChanged
```csharp
public event ItemSelectionChangedEventHandler SelectionChanged
```
##### Summary
Raised if the IsSelected property is changed.

#### CanSelectChanged
```csharp
public event EventHandler CanSelectChanged
```
##### Summary
Raised if the CanSelect property is changed.

#### Click
```csharp
public event EventHandler Click
```
##### Summary
Raised when the control is clicked.

#### RightClick
```csharp
public event EventHandler RightClick
```
##### Summary
Raised when the control is right-clicked.

### Delegates
#### ItemSelectionChangedEventHandler
```csharp
public delegate void ItemSelectionChangedEventHandler(object sender, ItemSelectionChangedEventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | sender |   |
| [`ItemSelectionChangedEventArgs`](./GeneratedDocs/ItemSelectionChangedEventArgs) | e |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
