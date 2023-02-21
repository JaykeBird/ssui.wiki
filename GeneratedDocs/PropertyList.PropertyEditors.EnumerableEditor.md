[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.PropertyEditors.EnumerableEditor.md)
 
# EnumerableEditor `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList.PropertyEditors
  SolidShineUi.PropertyList.PropertyEditors.EnumerableEditor[[EnumerableEditor]]
  end
  subgraph SolidShineUi.PropertyList
  SolidShineUi.PropertyList.IPropertyEditor[[IPropertyEditor]]
  class SolidShineUi.PropertyList.IPropertyEditor interfaceStyle;
  end
  subgraph System.Windows
System.Windows.IInputElement[[IInputElement]]
System.Windows.IFrameworkInputElement[[IFrameworkInputElement]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.UserControl[[UserControl]]
  end
SolidShineUi.PropertyList.IPropertyEditor --> SolidShineUi.PropertyList.PropertyEditors.EnumerableEditor
System.Windows.IInputElement --> SolidShineUi.PropertyList.IPropertyEditor
System.Windows.IFrameworkInputElement --> SolidShineUi.PropertyList.IPropertyEditor
System.Windows.Markup.IComponentConnector --> SolidShineUi.PropertyList.PropertyEditors.EnumerableEditor
System.Windows.Controls.UserControl --> SolidShineUi.PropertyList.PropertyEditors.EnumerableEditor
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | [`ColorScheme`](#colorscheme)<br>Set the ColorScheme, to set the visual appearance of the control. | `set` |
| `bool` | [`EditorAllowsModifying`](#editorallowsmodifying)<br>Get whether this editor control actually has the capability to edit the value of a property, not just viewing it. | `get` |
| `bool` | [`IsPropertyWritable`](#ispropertywritable)<br>Get or set if the property being loaded can actually be edited (writeable). | `get, set` |
| [`ExperimentalPropertyList`](./GeneratedDocs/PropertyList.-ExperimentalPropertyList) | [`ParentPropertyList`](#parentPropertyList.)<br>Set the parent PropertyList control for this IPropertyEditor. This allows the IPropertyEditor to connect to the PropertyList directly, to get info or set certain values. | `set` |
| `List`&lt;`Type`&gt; | [`ValidTypes`](#validtypes)<br>Get a list of all valid types that this editor supports editing. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `FrameworkElement` | [`GetFrameworkElement`](#getframeworkelement)()<br>Get the FrameworkElement for this IPropertyEditor control. |
| `object` | [`GetValue`](#getvalue)()<br>Get the value of the property, as set in this editor control. |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |
| `void` | [`LoadValue`](#loadvalue)(`object` value, `Type` type)<br>Load in the value of a property. |
| `void` | [`OpenListDialog`](#openlistdialog)()<br>Open the ListEditorDialog, with its contents being the list or collection of this property. |

#### Internal  methods
| Returns | Name |
| --- | --- |
| `Delegate` | [`_CreateDelegate`](#createdelegate)(`Type` delegateType, `string` handler) |

## Details
### Inheritance
 - [
`IPropertyEditor`
](./GeneratedDocs/PropertyList.-IPropertyEditor)
 - `IInputElement`
 - `IFrameworkInputElement`
 - `IComponentConnector`
 - `UserControl`

### Constructors
#### EnumerableEditor
```csharp
public EnumerableEditor()
```
##### Summary
Create an EnumerableEditor.

### Methods
#### GetFrameworkElement
```csharp
public virtual FrameworkElement GetFrameworkElement()
```
##### Summary
Get the FrameworkElement for this IPropertyEditor control.

##### Remarks
This is present due to how the WPF architecture was designed, and limitations with C# itself.
            Please simply return `this` in your code when implementing this interface.

#### GetValue
```csharp
public virtual object GetValue()
```
##### Summary
Get the value of the property, as set in this editor control.

#### LoadValue
```csharp
public virtual void LoadValue(object value, Type type)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | value | The value to load. |
| `Type` | type | The type of the property; this may not exactly match the type of the value itself, but the value's type will always implement this type. |

##### Summary
Load in the value of a property.

#### OpenListDialog
```csharp
public void OpenListDialog()
```
##### Summary
Open the ListEditorDialog, with its contents being the list or collection of this property.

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
#### ValidTypes
```csharp
public virtual List<Type> ValidTypes { get; }
```
##### Summary
Get a list of all valid types that this editor supports editing.

#### EditorAllowsModifying
```csharp
public virtual bool EditorAllowsModifying { get; }
```
##### Summary
Get whether this editor control actually has the capability to edit the value of a property, not just viewing it.

#### IsPropertyWritable
```csharp
public virtual bool IsPropertyWritable { get; set; }
```
##### Summary
Get or set if the property being loaded can actually be edited (writeable).

#### ParentPropertyList
```csharp
public virtual ExperimentalPropertyList ParentPropertyList { set; }
```
##### Summary
Set the parent PropertyList control for this IPropertyEditor. This allows the IPropertyEditor to connect to the PropertyList directly, to get info or set certain values.

#### ColorScheme
```csharp
public virtual ColorScheme ColorScheme { set; }
```
##### Summary
Set the ColorScheme, to set the visual appearance of the control.

##### Remarks
This is a setter-only property in the interface as a getter is never needed. Implementers can add a getter for this property if needed.

### Events
#### ValueChanged
```csharp
public event EventHandler ValueChanged
```
##### Summary
Raised when the value is changed, by changing the data in this editor control.
            Handlers should then call [IPropertyEditor](./GeneratedDocs/PropertyList.-IPropertyEditor).[GetValue](#getvalue) to then get the value to set the underlying property to.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
