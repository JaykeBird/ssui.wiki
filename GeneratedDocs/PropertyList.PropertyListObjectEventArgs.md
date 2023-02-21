[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.PropertyListObjectEventArgs.md)
 
# PropertyListObjectEventArgs `class`

## Description
The event arguments for the LoadedObjectChanged event, when the loaded object changes in the PropertyList control.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList
  SolidShineUi.PropertyList.PropertyListObjectEventArgs[[PropertyListObjectEventArgs]]
  end
  subgraph System
System.EventArgs[[EventArgs]]
  end
System.EventArgs --> SolidShineUi.PropertyList.PropertyListObjectEventArgs
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`IsReload`](#isreload)<br>Get if this event was triggered by reloading the current object, rather than | `get` |
| `object` | [`LoadedObject`](#loadedobject)<br>The object that was loaded into the PropertyList control. | `get` |
| `Type` | [`LoadedObjectType`](#loadedobjecttype)<br>The determined type of the object that was loaded into the PropertyList control. | `get` |

## Details
### Summary
The event arguments for the LoadedObjectChanged event, when the loaded object changes in the PropertyList control.

### Inheritance
 - `EventArgs`

### Constructors
#### PropertyListObjectEventArgs
```csharp
public PropertyListObjectEventArgs(object loadedObject, Type loadedType, bool isReload)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | loadedObject | The object being loaded in |
| `Type` | loadedType | the type of the object being loaded |
| `bool` | isReload | Set if this loading action actually a reload |

##### Summary
Create a new PropertyListObjectEventArgs.

### Properties
#### LoadedObject
```csharp
public object LoadedObject { get; }
```
##### Summary
The object that was loaded into the PropertyList control.

#### LoadedObjectType
```csharp
public Type LoadedObjectType { get; }
```
##### Summary
The determined type of the object that was loaded into the PropertyList control.

#### IsReload
```csharp
public bool IsReload { get; }
```
##### Summary
Get if this event was triggered by reloading the current object, rather than

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
