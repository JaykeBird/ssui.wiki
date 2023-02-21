[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.KeyRegistry.md)
 
# KeyRegistry `class`

## Description
A class to hold and handle keyboard shortcuts, and determine which shortcut to use based upon key presses.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.KeyboardShortcuts
  SolidShineUi.KeyboardShortcuts.KeyRegistry[[KeyRegistry]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `IReadOnlyList`&lt;[`KeyboardShortcut`](./GeneratedDocs/KeyboardShortcuts.KeyboardShortcut)&gt; | [`RegisteredShortcuts`](#registeredshortcuts)<br>A read-only list of all keyboard shortcuts registed in this registry. Use the RegisteryKeyShortcut and UnregisterKeyShortcut methods to add or remove shortcuts. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| ([`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction) Item1, `string` Item2) | [`GetActionForKey`](#getactionforkey-12)(`...`)<br>Get the IKeyAction associated with a certain keyboard shortcut. |
| `IEnumerable`&lt;[`KeyboardShortcut`](./GeneratedDocs/KeyboardShortcuts.KeyboardShortcut)&gt; | [`GetShortcutsForMethod`](#getshortcutsformethod)(`string` methodId)<br>Get a list of keyboard shortcuts registered to a certain method. |
| `void` | [`RegisterKeyShortcut`](#registerkeyshortcut-12)(`...`)<br>Register a keyboard shortcut with the registry. |
| `bool` | [`UnregisterKeyShortcut`](#unregisterkeyshortcut-12)(`...`)<br>Unregister (remove) a shortcut from this registry. |

## Details
### Summary
A class to hold and handle keyboard shortcuts, and determine which shortcut to use based upon key presses.

### Constructors
#### KeyRegistry
```csharp
public KeyRegistry()
```

### Methods
#### RegisterKeyShortcut [1/2]
```csharp
public void RegisterKeyShortcut(KeyboardShortcut kc)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`KeyboardShortcut`](./GeneratedDocs/KeyboardShortcuts.KeyboardShortcut) | kc | The keyboard shortcut to register. |

##### Summary
Register a keyboard shortcut with the registry.

#### RegisterKeyShortcut [2/2]
```csharp
public void RegisterKeyShortcut(KeyboardCombination combination, Key key, IKeyAction action)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`KeyboardCombination`](./GeneratedDocs/KeyboardShortcuts.KeyboardCombination) | combination | The combination of modifier keys to press for this shortcut. |
| `Key` | key | The specific key that activates this keyboard shortcut. |
| [`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction) | action | The action to perform when the keyboard shortcut is pressed. |

##### Summary
Register a keyboard shortcut with the registry.

#### UnregisterKeyShortcut [1/2]
```csharp
public bool UnregisterKeyShortcut(KeyboardShortcut ks)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`KeyboardShortcut`](./GeneratedDocs/KeyboardShortcuts.KeyboardShortcut) | ks | The keyboard shortcut to unregister. |

##### Summary
Unregister (remove) a shortcut from this registry.

##### Remarks
This overload of this method looks for a specific keyboard shortcut instance that is currently in the registry.
            To remove based upon the keys being pressed, use the other overload instead ( [KeyRegistry](KeyboardShortcuts.KeyRegistry).UnregisterKeyShortcut(SolidShineUi.KeyboardShortcuts.KeyboardCombination,System.Windows.Input.Key) ).

##### Returns
Returns if the shortcut was able to be removed or not. Will return false if this registry does not contain this specific shortcut.

#### UnregisterKeyShortcut [2/2]
```csharp
public bool UnregisterKeyShortcut(KeyboardCombination combination, Key key)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`KeyboardCombination`](./GeneratedDocs/KeyboardShortcuts.KeyboardCombination) | combination | The combination of modifier keys to be pressed for this shortcut. |
| `Key` | key | The key to press to activate this shortcut. |

##### Summary
Unregister (remove) a shortcut from this registry.

##### Returns
True if the shortcut was found and removed; false if there is no shortcut with this particular key and modifier key combination.

#### GetShortcutsForMethod
```csharp
public IEnumerable<KeyboardShortcut> GetShortcutsForMethod(string methodId)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | methodId | The name of the method. If you used [RoutedEventKeyAction](./GeneratedDocs/KeyboardShortcuts.RoutedEventKeyAction).CreateListFromMenu(SolidShineUi.Menu) to fill from a menu, the name will be the name of the MenuItem itself. |

##### Summary
Get a list of keyboard shortcuts registered to a certain method.

##### Returns


#### GetActionForKey [1/2]
```csharp
public (IKeyAction Item1, string Item2) GetActionForKey(KeyboardCombination combination, Key key)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`KeyboardCombination`](./GeneratedDocs/KeyboardShortcuts.KeyboardCombination) | combination | The combination of modifier keys to have pressed for this shortcut. |
| `Key` | key | The key for this shortcut. |

##### Summary
Get the IKeyAction associated with a certain keyboard shortcut.

##### Returns
A Tuple containing the IKeyAction associated with this shortcut, if there is one (null if there is not), and a friendly string that displays the keyboard combination to press (i.e. "Ctrl+Alt+V").

#### GetActionForKey [2/2]
```csharp
public (IKeyAction Item1, string Item2) GetActionForKey(Key key, bool shift, bool alt, bool ctrl)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Key` | key | The key for this shortcut. |
| `bool` | shift | Set if the Shift key is part of this shortcut. |
| `bool` | alt | Set if the Alt key is part of this shortcut. |
| `bool` | ctrl | Set if the Ctrl key is part of this shortcut. |

##### Summary
Get the IKeyAction associated with a certain keyboard shortcut.

##### Returns
A Tuple containing the IKeyAction associated with this shortcut, if there is one (null if there is not), and a friendly string that displays the keyboard combination to press (i.e. "Ctrl+Alt+V").

### Properties
#### RegisteredShortcuts
```csharp
public IReadOnlyList<KeyboardShortcut> RegisteredShortcuts { get; }
```
##### Summary
A read-only list of all keyboard shortcuts registed in this registry. Use the RegisteryKeyShortcut and UnregisterKeyShortcut methods to add or remove shortcuts.

### Events
#### ShortcutRegistered
```csharp
public event KeyboardShortcutEventHandler ShortcutRegistered
```
##### Summary
Raised when a shortcut is added (registered) to this KeyRegistry.

#### ShortcutUnregistered
```csharp
public event KeyboardShortcutEventHandler ShortcutUnregistered
```
##### Summary
Raised when a shortcut is removed (unregistered) from this KeyRegistry.

### Delegates
#### KeyboardShortcutEventHandler
```csharp
public delegate void KeyboardShortcutEventHandler(object sender, KeyboardShortcutEventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | sender |   |
| [`KeyboardShortcutEventArgs`](./GeneratedDocs/KeyboardShortcuts.KeyboardShortcutEventArgs) | e |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
