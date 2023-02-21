[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.PropertyEditorValueChangedEventArgs.md)
 
# PropertyEditorValueChangedEventArgs `class`

## Description
The event arguments for the PropertyEditorValueChanged event, which takes place when the value of a property is changed using a property editor control.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList
  SolidShineUi.PropertyList.PropertyEditorValueChangedEventArgs[[PropertyEditorValueChangedEventArgs]]
  SolidShineUi.PropertyList.PropertyValueChangedEventArgs[[PropertyValueChangedEventArgs]]
  end
SolidShineUi.PropertyList.PropertyValueChangedEventArgs --> SolidShineUi.PropertyList.PropertyEditorValueChangedEventArgs
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`ChangeFailed`](#changefailed)<br>Get or set if the change to the property's value has failed. In cases where an exception occurred while attempting to set the value or something else unexpected happened and<br>            the new value could not be set, then set this value to `true` and then set the [PropertyEditorValueChangedEventArgs](PropertyList.-PropertyEditorValueChangedEventArgs).[FailedChangePropertyValue](#failedchangepropertyvalue) to what the updated value actually is. | `get, set` |
| `object` | [`FailedChangePropertyValue`](#failedchangepropertyvalue)<br>Get or set what the value of the property is after a failure to change the property to the new value above. | `get, set` |

## Details
### Summary
The event arguments for the PropertyEditorValueChanged event, which takes place when the value of a property is changed using a property editor control.

### Inheritance
 - [
`PropertyValueChangedEventArgs`
](./GeneratedDocs/PropertyList.-PropertyValueChangedEventArgs)

### Constructors
#### PropertyEditorValueChangedEventArgs
```csharp
public PropertyEditorValueChangedEventArgs(object oldValue, object newValue, string propertyName, PropertyInfo propertyInfo)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | oldValue | The old value of the property being changed. |
| `object` | newValue | The new value of the property being changed. |
| `string` | propertyName | The name of the property being changed. |
| `PropertyInfo` | propertyInfo | The PropertyInfo representing the property being changed. |

##### Summary
Create a PropertyEditorValueChangedEventArgs.

### Properties
#### ChangeFailed
```csharp
public bool ChangeFailed { get; set; }
```
##### Summary
Get or set if the change to the property's value has failed. In cases where an exception occurred while attempting to set the value or something else unexpected happened and
            the new value could not be set, then set this value to `true` and then set the [PropertyEditorValueChangedEventArgs](PropertyList.-PropertyEditorValueChangedEventArgs).[FailedChangePropertyValue](#failedchangepropertyvalue) to what the updated value actually is.

#### FailedChangePropertyValue
```csharp
public object FailedChangePropertyValue { get; set; }
```
##### Summary
Get or set what the value of the property is after a failure to change the property to the new value above.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
