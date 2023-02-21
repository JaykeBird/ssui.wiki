[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.KeyboardShortcutHandler.md)
 
# KeyboardShortcutHandler `class`

## Description
A helper class to manage keyboard shortcut support for a given WPF window. Connect this to a window to easily add and manage keyboard shortcuts.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.KeyboardShortcuts
  SolidShineUi.KeyboardShortcuts.KeyboardShortcutHandler[[KeyboardShortcutHandler]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`KeyRegistry`](./GeneratedDocs/KeyboardShortcuts.KeyRegistry) | [`KeyRegistry`](#keyregistry)<br>Get the KeyRegistry used by this KeyboardShortcutHandler. The KeyRegistry contains a list of all the shortcuts registered. | `get` |
| `Window` | [`Window`](#window)<br>Get the window that this KeyboardShortcutHandler is connected to. When keys are pressed in this window, this will activate keyboard shortcuts. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`LoadShortcutsFromFile`](#loadshortcutsfromfile)(`string` file, [`KeyActionList`](./GeneratedDocs/KeyboardShortcuts.KeyActionList) methodList)<br>Load in and register keyboard shortcuts from a file. A KeyActionList is needed to map the shortcuts to their actions. |
| `void` | [`LoadShortcutsFromList`](#loadshortcutsfromlist)(`List`&lt;[`KeyboardShortcut`](./GeneratedDocs/KeyboardShortcuts.KeyboardShortcut)&gt; ks) |
| `Task` | [`WriteShortcutsToFileAsync`](#writeshortcutstofileasync)(`string` file)<br>Write the currently registered keyboard shortcuts to a file, which can be loaded in later. |

## Details
### Summary
A helper class to manage keyboard shortcut support for a given WPF window. Connect this to a window to easily add and manage keyboard shortcuts.

### Remarks
This class listens to a Window's KeyDown and KeyUp events to detect when keyboard shortcuts are pressed and activate them. See online documentation for more info about keyboard shortcut support.

### Constructors
#### KeyboardShortcutHandler
```csharp
public KeyboardShortcutHandler(Window w)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Window` | w | The window to connect to this KeyboardShortcutHandler. |

##### Summary
Create a KeyboardShortcutHandler and connect it to a window.

### Methods
#### LoadShortcutsFromList
```csharp
public void LoadShortcutsFromList(List<KeyboardShortcut> ks)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `List`&lt;[`KeyboardShortcut`](./GeneratedDocs/KeyboardShortcuts.KeyboardShortcut)&gt; | ks |   |

#### LoadShortcutsFromFile
```csharp
public void LoadShortcutsFromFile(string file, KeyActionList methodList)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | file | The file to load from. |
| [`KeyActionList`](./GeneratedDocs/KeyboardShortcuts.KeyActionList) | methodList | The list of actions available for keyboard shortcuts, to use for mapping. |

##### Summary
Load in and register keyboard shortcuts from a file. A KeyActionList is needed to map the shortcuts to their actions.

##### Remarks
If there is a shortcut in the file that references an action not in the `methodList` , that shortcut is skipped.
            Also, if a shortcut in the file has the same keyboard combination and key as a shortcut already registed, that shortcut is skipped.

##### Exceptions
| Name | Description |
| --- | --- |
| FileNotFoundException | Thrown if the file cannot be found. |

#### WriteShortcutsToFileAsync
```csharp
public async Task WriteShortcutsToFileAsync(string file)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | file |  |

##### Summary
Write the currently registered keyboard shortcuts to a file, which can be loaded in later.

##### Returns


### Properties
#### Window
```csharp
public Window Window { get; }
```
##### Summary
Get the window that this KeyboardShortcutHandler is connected to. When keys are pressed in this window, this will activate keyboard shortcuts.

#### KeyRegistry
```csharp
public KeyRegistry KeyRegistry { get; }
```
##### Summary
Get the KeyRegistry used by this KeyboardShortcutHandler. The KeyRegistry contains a list of all the shortcuts registered.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
