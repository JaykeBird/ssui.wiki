[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.ListEditorItem.md)
 
# ListEditorItem `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList
  SolidShineUi.PropertyList.ListEditorItem[[ListEditorItem]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
  subgraph SolidShineUi
  SolidShineUi.SelectableUserControl[[SelectableUserControl]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.PropertyList.ListEditorItem
SolidShineUi.SelectableUserControl --> SolidShineUi.PropertyList.ListEditorItem
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `int` | [`ItemIndex`](#itemindex)<br>Get or set the index of this item in the larger collection or list. | `get, set` |
| `object` | [`ItemValue`](#itemvalue)<br>Get or set the value of the property shown. | `get, set` |
| [`IPropertyEditor`](./GeneratedDocs/PropertyList.-IPropertyEditor) | [`PropertyEditorControl`](#propertyeditorcontrol)<br>Get or set the editor control to use to allow editing the value of this property. | `get, set` |
| [`ListEditorItemControls`](./GeneratedDocs/PropertyList.-ListEditorItemControls) | [`VisibleControls`](#visiblecontrols)<br>Get or set the controls that visible for this ListEditorItem. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ApplyColorScheme`](#applycolorscheme)([`ColorScheme`](./GeneratedDocs/ColorScheme) cs)<br>When overridden by a derived class, this method is automatically called each time the color scheme is updated by the parent SelectPanel. Use this to update child controls. |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |
| `void` | [`LoadItem`](#loaditem)(`object` value, `Type` type, [`IPropertyEditor`](./GeneratedDocs/PropertyList.-IPropertyEditor) editor)<br>Load in a property to show in this PropertyEditorItem, with (if possible) a IPropertyEditor control to allow editing the property value. |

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
#### ListEditorItem
```csharp
public ListEditorItem()
```
##### Summary
Create a ListEditorItem.

### Methods
#### ApplyColorScheme
```csharp
public override void ApplyColorScheme(ColorScheme cs)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The new color scheme. |

##### Summary
When overridden by a derived class, this method is automatically called each time the color scheme is updated by the parent SelectPanel. Use this to update child controls.

#### LoadItem
```csharp
public void LoadItem(object value, Type type, IPropertyEditor editor)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | value | The value of the property, in regards to the object being observed in the parent [ExperimentalPropertyList](./GeneratedDocs/PropertyList.-ExperimentalPropertyList) . |
| `Type` | type | The type of the item being passed in. |
| [`IPropertyEditor`](./GeneratedDocs/PropertyList.-IPropertyEditor) | editor | The IPropertyEditor control, if present, that is useable for editing the value of this property. |

##### Summary
Load in a property to show in this PropertyEditorItem, with (if possible) a IPropertyEditor control to allow editing the property value.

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
#### ItemIndex
```csharp
public int ItemIndex { get; set; }
```
##### Summary
Get or set the index of this item in the larger collection or list.

#### VisibleControls
```csharp
public ListEditorItemControls VisibleControls { get; set; }
```
##### Summary
Get or set the controls that visible for this ListEditorItem.

##### Remarks
"None" should be used for a basic IEnumerable type, "RemoveOnly" should be used for an ICollection type, and "All" should be used for an IList type.

#### ItemValue
```csharp
public object ItemValue { get; set; }
```
##### Summary
Get or set the value of the property shown.

#### PropertyEditorControl
```csharp
public IPropertyEditor PropertyEditorControl { get; set; }
```
##### Summary
Get or set the editor control to use to allow editing the value of this property.

### Events
#### InternalVisibleControlsChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalVisibleControlsChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### VisibleControlsChanged
```csharp
public event DependencyPropertyChangedEventHandler VisibleControlsChanged
```
##### Summary
Raised when the VisibleControls property is changed.

#### PropertyEditorValueChanged
```csharp
public event PropertyEditorValueChangedEventHandler PropertyEditorValueChanged
```
##### Summary
Raised when the value of this property is changed, by use of a [ListEditorItem](PropertyList.-ListEditorItem).[PropertyEditorControl](#propertyeditorcontrol) .

#### RequestRemove
```csharp
public event EventHandler RequestRemove
```
##### Summary
Raised when the Remove button is clicked, indicating the user wants to remove this item from the list.

#### RequestMoveUp
```csharp
public event EventHandler RequestMoveUp
```
##### Summary
Raised when the Move Up button is clicked, indicating the user wants to move this item up in the list.

#### RequestMoveDown
```csharp
public event EventHandler RequestMoveDown
```
##### Summary
Raised when the Move Down button is clicked, indicating the user wants to move this item down in the list.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
