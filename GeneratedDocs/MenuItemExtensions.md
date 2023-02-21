[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/MenuItemExtensions.md)
 
# MenuItemExtensions `class`

## Description
Adds additional methods that can be used to hook into the menu item's IsEnabledChanged event.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.MenuItemExtensions[[MenuItemExtensions]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`AttachEnabledHandler`](#attachenabledhandler)(`MenuItem` mi, `DependencyPropertyChangedEventHandler` eh)<br>Attach a handler for the IsEnabledChanged event for a particular MenuItem. |
| `void` | [`DetachEnabledHandler`](#detachenabledhandler)(`MenuItem` mi, `DependencyPropertyChangedEventHandler` eh)<br>Detach a handler for the IsEnabledChanged event for a particular MenuItem. |

## Details
### Summary
Adds additional methods that can be used to hook into the menu item's IsEnabledChanged event.

### Methods
#### AttachEnabledHandler
```csharp
public static void AttachEnabledHandler(MenuItem mi, DependencyPropertyChangedEventHandler eh)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `MenuItem` | mi | The MenuItem to attach to. |
| `DependencyPropertyChangedEventHandler` | eh | The event handler to use. |

##### Summary
Attach a handler for the IsEnabledChanged event for a particular MenuItem.

##### Remarks
When done listening to this event or when deconstructing or cleaning up the UI, call `DetachEnabledHandler` to detach this event handler.

#### DetachEnabledHandler
```csharp
public static void DetachEnabledHandler(MenuItem mi, DependencyPropertyChangedEventHandler eh)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `MenuItem` | mi | The MenuItem to detach from. |
| `DependencyPropertyChangedEventHandler` | eh | The event handler to detach. |

##### Summary
Detach a handler for the IsEnabledChanged event for a particular MenuItem.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
