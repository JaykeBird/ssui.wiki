[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.KeyboardShortcut.md)
 
# KeyboardShortcut `class`

## Description
Represents a single keyboard shortcut entry.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.KeyboardShortcuts
  SolidShineUi.KeyboardShortcuts.KeyboardShortcut[[KeyboardShortcut]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction) | [`Action`](#action)<br>The action associated with this keyboard shortcut. When this shortcut is activated, this is the action that will occur. | `get` |
| [`KeyboardCombination`](./GeneratedDocs/KeyboardShortcuts.KeyboardCombination) | [`Combination`](#combination)<br>The control key combination needed before activating this shortcut. This shortcut will not activate unless these keys are also held down. | `get` |
| `Key` | [`Key`](#key)<br>The specific key that, when pressed, triggers the shortcut. | `get` |
| `string` | [`KeyString`](#keystring)<br>The string to display to the user, so they know which keys to press to activate the shortcut. | `get` |
| `string` | [`MethodId`](#methodid)<br>Get or set the ID associated with the action of the keyboard shortcut, which is used for mapping shortcuts to actions (for example while loading or saving files). This should match the ID in the Action property. | `get, set` |
| `UIElement` | [`SourceElement`](#sourceelement)<br>Get or set the element associated with this keyboard shortcut and action (such as a menu item if the action is associated with the command of a menu item). Having an element is not required. | `get, set` |

## Details
### Summary
Represents a single keyboard shortcut entry.

### Constructors
#### KeyboardShortcut
```csharp
public KeyboardShortcut(KeyboardCombination combination, Key key, IKeyAction action)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`KeyboardCombination`](./GeneratedDocs/KeyboardShortcuts.KeyboardCombination) | combination | The key combination needed, if any, for activating this shortcut. |
| `Key` | key | The specific key that corresponds to this shortcut. |
| [`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction) | action | The action to perform when this shortcut is activated. |

##### Summary
Create a keyboard shortcut entry.

### Properties
#### Combination
```csharp
public KeyboardCombination Combination { get; }
```
##### Summary
The control key combination needed before activating this shortcut. This shortcut will not activate unless these keys are also held down.

#### Key
```csharp
public Key Key { get; }
```
##### Summary
The specific key that, when pressed, triggers the shortcut.

#### KeyString
```csharp
public string KeyString { get; }
```
##### Summary
The string to display to the user, so they know which keys to press to activate the shortcut.

#### Action
```csharp
public IKeyAction Action { get; }
```
##### Summary
The action associated with this keyboard shortcut. When this shortcut is activated, this is the action that will occur.

#### MethodId
```csharp
public string MethodId { get; set; }
```
##### Summary
Get or set the ID associated with the action of the keyboard shortcut, which is used for mapping shortcuts to actions (for example while loading or saving files). This should match the ID in the Action property.

#### SourceElement
```csharp
public UIElement SourceElement { get; set; }
```
##### Summary
Get or set the element associated with this keyboard shortcut and action (such as a menu item if the action is associated with the command of a menu item). Having an element is not required.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
