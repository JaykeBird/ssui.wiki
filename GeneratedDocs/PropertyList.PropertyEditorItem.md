[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.PropertyEditorItem.md)
 
# PropertyEditorItem `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList
  SolidShineUi.PropertyList.PropertyEditorItem[[PropertyEditorItem]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.UserControl[[UserControl]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.PropertyList.PropertyEditorItem
System.Windows.Controls.UserControl --> SolidShineUi.PropertyList.PropertyEditorItem
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Type` | [`DeclaringType`](#declaringtype)<br>Get or set the type that actually declared the property shown. | `get, set` |
| `Brush` | [`GridlineBrush`](#gridlinebrush)<br>Get or set the brush to use for the gridlines. Use [PropertyEditorItem](PropertyList.-PropertyEditorItem).[ShowGridlines](#showgridlines) to determine if the gridlines will be visible or not. | `get, set` |
| `bool` | [`IsInherited`](#isinherited)<br>Get or set if this property is an inherited property (i.e. the [PropertyEditorItem](PropertyList.-PropertyEditorItem).[DeclaringType](#declaringtype) doesn't match the type of the object that is being observed in the parent [ExperimentalPropertyList](./GeneratedDocs/PropertyList.-ExperimentalPropertyList) ). | `get, set` |
| `bool` | [`IsReadOnly`](#isreadonly)<br>Get if this property is read only, meaning it cannot be edited or changed. | `get` |
| [`IPropertyEditor`](./GeneratedDocs/PropertyList.-IPropertyEditor) | [`PropertyEditorControl`](#propertyeditorcontrol)<br>Get or set the editor control to use to allow editing the value of this property. | `get, set` |
| `PropertyInfo` | [`PropertyInfo`](#propertyinfo)<br>Get or set the PropertyInfo representing the property shown. | `get` |
| `string` | [`PropertyName`](#propertyname)<br>Get or set the name of the property being shown. | `get, set` |
| `Type` | [`PropertyType`](#propertytype)<br>Get or set the type of the property being shown. | `get` |
| `string` | [`PropertyTypeText`](#propertytypetext)<br>Get or set the type of the property being shown, in a more user-friendly textual format. | `get, set` |
| `object` | [`PropertyValue`](#propertyvalue)<br>Get or set the value of the property shown. | `get, set` |
| `bool` | [`ShowGridlines`](#showgridlines)<br>Get or set if gridlines should be displayed in the editor entry. Showing the gridlines will make the editor appear more like the WinForms PropertyGrid control. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ApplyPropertyValue`](#applypropertyvalue)(`object` targetObject)<br>Set the value of this property, in regards to the target object. |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |
| `void` | [`LoadProperty`](#loadproperty)(`PropertyInfo` property, `object` value, [`IPropertyEditor`](./GeneratedDocs/PropertyList.-IPropertyEditor) editor)<br>Load in a property to show in this PropertyEditorItem, with (if possible) a IPropertyEditor control to allow editing the property value. |
| `void` | [`UpdateColumnWidths`](#updatecolumnwidths)(`GridLength` namesCol, `GridLength` typesCol, `GridLength` valueCol)<br>Update the widths of the internal columns in this control, to match the widths in some other location. |

## Details
### Inheritance
 - `IComponentConnector`
 - `UserControl`

### Constructors
#### PropertyEditorItem
```csharp
public PropertyEditorItem()
```
##### Summary
Create a new PropertyEditorItem

### Methods
#### LoadProperty
```csharp
public void LoadProperty(PropertyInfo property, object value, IPropertyEditor editor)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `PropertyInfo` | property | The information about this property being shown. This is used to fill most data in this control. |
| `object` | value | The value of the property, in regards to the object being observed in the parent [ExperimentalPropertyList](./GeneratedDocs/PropertyList.-ExperimentalPropertyList) . |
| [`IPropertyEditor`](./GeneratedDocs/PropertyList.-IPropertyEditor) | editor | The IPropertyEditor control, if present, that is useable for editing the value of this property. |

##### Summary
Load in a property to show in this PropertyEditorItem, with (if possible) a IPropertyEditor control to allow editing the property value.

#### ApplyPropertyValue
```csharp
public void ApplyPropertyValue(object targetObject)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | targetObject | The object to set the value of the property on. |

##### Summary
Set the value of this property, in regards to the target object.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentNullException | Thrown if the target object is null. |
| InvalidOperationException | Thrown if the PropertyInfo is null. If this is null, a property cannot be set. |

#### UpdateColumnWidths
```csharp
public void UpdateColumnWidths(GridLength namesCol, GridLength typesCol, GridLength valueCol)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `GridLength` | namesCol | The width for the Name column. |
| `GridLength` | typesCol | The width for the Type column. |
| `GridLength` | valueCol | The width for the Value column. |

##### Summary
Update the widths of the internal columns in this control, to match the widths in some other location.

#### InitializeComponent
```csharp
public virtual void InitializeComponent()
```
##### Summary
InitializeComponent

### Properties
#### PropertyInfo
```csharp
public PropertyInfo PropertyInfo { get; }
```
##### Summary
Get or set the PropertyInfo representing the property shown.

#### PropertyValue
```csharp
public object PropertyValue { get; set; }
```
##### Summary
Get or set the value of the property shown.

#### PropertyEditorControl
```csharp
public IPropertyEditor PropertyEditorControl { get; set; }
```
##### Summary
Get or set the editor control to use to allow editing the value of this property.

#### IsReadOnly
```csharp
public bool IsReadOnly { get; }
```
##### Summary
Get if this property is read only, meaning it cannot be edited or changed.

#### DeclaringType
```csharp
public Type DeclaringType { get; set; }
```
##### Summary
Get or set the type that actually declared the property shown.

#### IsInherited
```csharp
public bool IsInherited { get; set; }
```
##### Summary
Get or set if this property is an inherited property (i.e. the [PropertyEditorItem](PropertyList.-PropertyEditorItem).[DeclaringType](#declaringtype) doesn't match the type of the object that is being observed in the parent [ExperimentalPropertyList](./GeneratedDocs/PropertyList.-ExperimentalPropertyList) ).

#### PropertyName
```csharp
public string PropertyName { get; set; }
```
##### Summary
Get or set the name of the property being shown.

#### PropertyType
```csharp
public Type PropertyType { get; }
```
##### Summary
Get or set the type of the property being shown.

#### PropertyTypeText
```csharp
public string PropertyTypeText { get; set; }
```
##### Summary
Get or set the type of the property being shown, in a more user-friendly textual format.

#### ShowGridlines
```csharp
public bool ShowGridlines { get; set; }
```
##### Summary
Get or set if gridlines should be displayed in the editor entry. Showing the gridlines will make the editor appear more like the WinForms PropertyGrid control.

#### GridlineBrush
```csharp
public Brush GridlineBrush { get; set; }
```
##### Summary
Get or set the brush to use for the gridlines. Use [PropertyEditorItem](PropertyList.-PropertyEditorItem).[ShowGridlines](#showgridlines) to determine if the gridlines will be visible or not.

### Events
#### PropertyEditorValueChanged
```csharp
public event PropertyEditorValueChangedEventHandler PropertyEditorValueChanged
```
##### Summary
Raised when the value of this property is changed, by use of a [PropertyEditorItem](PropertyList.-PropertyEditorItem).[PropertyEditorControl](#propertyeditorcontrol) .

### Delegates
#### PropertyEditorValueChangedEventHandler
```csharp
public delegate void PropertyEditorValueChangedEventHandler(object sender, PropertyEditorValueChangedEventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | sender |   |
| [`PropertyEditorValueChangedEventArgs`](./GeneratedDocs/PropertyList.-PropertyEditorValueChangedEventArgs) | e |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
