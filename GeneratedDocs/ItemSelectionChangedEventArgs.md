[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ItemSelectionChangedEventArgs.md)
 
# ItemSelectionChangedEventArgs `class`

## Description
The event arguments for the SelectionChanged event of the SelectableUserControl.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.ItemSelectionChangedEventArgs[[ItemSelectionChangedEventArgs]]
  end
  subgraph System
System.EventArgs[[EventArgs]]
  end
System.EventArgs --> SolidShineUi.ItemSelectionChangedEventArgs
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`NewValue`](#newvalue)<br>The new value of the IsSelected property. | `get` |
| `bool` | [`OldValue`](#oldvalue)<br>The old value of the IsSelected property. | `get` |
| [`SelectionChangeTrigger`](./GeneratedDocs/SelectionChangeTrigger) | [`TriggerMethod`](#triggermethod)<br>The method that was used to update the value. | `get` |
| `object` | [`TriggerSource`](#triggersource)<br>The object that caused the update to occur, if available. | `get` |

## Details
### Summary
The event arguments for the SelectionChanged event of the SelectableUserControl.

### Inheritance
 - `EventArgs`

### Constructors
#### ItemSelectionChangedEventArgs
```csharp
public ItemSelectionChangedEventArgs(bool oldValue, bool newValue, SelectionChangeTrigger trigger, object triggerSource)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `bool` | oldValue | The old IsSelected value. |
| `bool` | newValue | The new IsSelected value. |
| [`SelectionChangeTrigger`](./GeneratedDocs/SelectionChangeTrigger) | trigger | The trigger method that caused the value to be updated. |
| `object` | triggerSource | The source object that updated the value. |

##### Summary
Create a new ItemSelectionChangedEventArgs.

### Properties
#### OldValue
```csharp
public bool OldValue { get; }
```
##### Summary
The old value of the IsSelected property.

#### NewValue
```csharp
public bool NewValue { get; }
```
##### Summary
The new value of the IsSelected property.

#### TriggerMethod
```csharp
public SelectionChangeTrigger TriggerMethod { get; }
```
##### Summary
The method that was used to update the value.

#### TriggerSource
```csharp
public object TriggerSource { get; }
```
##### Summary
The object that caused the update to occur, if available.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
