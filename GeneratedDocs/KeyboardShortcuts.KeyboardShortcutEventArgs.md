[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.KeyboardShortcutEventArgs.md)
 
# KeyboardShortcutEventArgs `class`

## Description
The generic event arguments for keyboard shortcut related events in the KeyRegistry.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.KeyboardShortcuts
  SolidShineUi.KeyboardShortcuts.KeyboardShortcutEventArgs[[KeyboardShortcutEventArgs]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`KeyboardShortcut`](./GeneratedDocs/KeyboardShortcuts.KeyboardShortcut) | [`KeyboardShortcut`](#keyboardshortcut)<br>The keyboard shortcut referenced in the event. | `get` |

## Details
### Summary
The generic event arguments for keyboard shortcut related events in the KeyRegistry.

### Constructors
#### KeyboardShortcutEventArgs
```csharp
public KeyboardShortcutEventArgs(KeyboardShortcut shortcut)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`KeyboardShortcut`](./GeneratedDocs/KeyboardShortcuts.KeyboardShortcut) | shortcut | The keyboard shortcut referenced in the event. |

##### Summary
Create a KeyboardShortcutEventArgs.

### Properties
#### KeyboardShortcut
```csharp
public KeyboardShortcut KeyboardShortcut { get; }
```
##### Summary
The keyboard shortcut referenced in the event.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
