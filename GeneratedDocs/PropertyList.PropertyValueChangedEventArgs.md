[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.PropertyValueChangedEventArgs.md)
 
# PropertyValueChangedEventArgs `class`

## Description
The event arguments for the PropertyValueChanged event, which takes place when the value of a property is changed in a PropertyList.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList
  SolidShineUi.PropertyList.PropertyValueChangedEventArgs[[PropertyValueChangedEventArgs]]
  end
  subgraph System
System.EventArgs[[EventArgs]]
  end
System.EventArgs --> SolidShineUi.PropertyList.PropertyValueChangedEventArgs
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `object` | [`NewValue`](#newvalue)<br>Get the new value to apply to this property. | `get` |
| `object` | [`OldValue`](#oldvalue)<br>Get the old value of the property. Note that this may not always be set. | `get` |
| `PropertyInfo` | [`PropertyInfo`](#propertyinfo)<br>Get the PropertyInfo representing the property being changed. | `get` |
| `string` | [`PropertyName`](#propertyname)<br>Get the name of the property being changed. | `get` |

## Details
### Summary
The event arguments for the PropertyValueChanged event, which takes place when the value of a property is changed in a PropertyList.

### Inheritance
 - `EventArgs`

### Constructors
#### PropertyValueChangedEventArgs [1/2]
```csharp
public PropertyValueChangedEventArgs(object oldValue, object newValue, string propertyName, PropertyInfo propertyInfo)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | oldValue | The old value of the property being changed. |
| `object` | newValue | The new value of the property being changed. |
| `string` | propertyName | The name of the property being changed. |
| `PropertyInfo` | propertyInfo | The PropertyInfo representing the property being changed. |

##### Summary
Create a PropertyValueChangedEventArgs.

#### PropertyValueChangedEventArgs [2/2]
```csharp
public PropertyValueChangedEventArgs(PropertyValueChangedEventArgs args)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`PropertyValueChangedEventArgs`](PropertyList.-PropertyValueChangedEventArgs) | args | The class to copy the values from. |

##### Summary
Create a PropertyValueChangedEventArgs, by copying the values of an existing PropertyValueChangedEventArgs class. Note that this isn't a deep copy.

### Properties
#### NewValue
```csharp
public object NewValue { get; }
```
##### Summary
Get the new value to apply to this property.

#### OldValue
```csharp
public object OldValue { get; }
```
##### Summary
Get the old value of the property. Note that this may not always be set.

#### PropertyName
```csharp
public string PropertyName { get; }
```
##### Summary
Get the name of the property being changed.

#### PropertyInfo
```csharp
public PropertyInfo PropertyInfo { get; }
```
##### Summary
Get the PropertyInfo representing the property being changed.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
