[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.KeyboardShortcutsIo.md)
 
# KeyboardShortcutsIo `class`

## Description
A helper class to save or load keyboard shortcuts into files.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.KeyboardShortcuts
  SolidShineUi.KeyboardShortcuts.KeyboardShortcutsIo[[KeyboardShortcutsIo]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `List`&lt;[`KeyboardShortcut`](./GeneratedDocs/KeyboardShortcuts.KeyboardShortcut)&gt; | [`LoadFromFile`](#loadfromfile)(`string` file, [`KeyActionList`](./GeneratedDocs/KeyboardShortcuts.KeyActionList) list)<br>Load a list of keyboard shortcuts from a file. The list of available actions is also needed to map the shortcuts to these actions. |
| `Task`&lt;`string`&gt; | [`WriteToFile`](#writetofile)([`KeyRegistry`](./GeneratedDocs/KeyboardShortcuts.KeyRegistry) registry, `string` file)<br>Write a list of keyboard shortcuts to a file. |

## Details
### Summary
A helper class to save or load keyboard shortcuts into files.

### Methods
#### LoadFromFile
```csharp
public static List<KeyboardShortcut> LoadFromFile(string file, KeyActionList list)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | file | The file to load from. |
| [`KeyActionList`](./GeneratedDocs/KeyboardShortcuts.KeyActionList) | list | A list of actions available to be accessed via keyboard shortcuts. |

##### Summary
Load a list of keyboard shortcuts from a file. The list of available actions is also needed to map the shortcuts to these actions.

##### Remarks
If there is a shortcut in this file that reference an action ID that isn't on the `list` , then that shortcut is skipped.

##### Returns
A list of keyboard shortcuts, which can be loaded into a KeyRegistry.

##### Exceptions
| Name | Description |
| --- | --- |
| FileNotFoundException | Thrown if the file does not exist. |

#### WriteToFile
```csharp
public static async Task<string> WriteToFile(KeyRegistry registry, string file)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`KeyRegistry`](./GeneratedDocs/KeyboardShortcuts.KeyRegistry) | registry | They keyboard shortcut registry to read from. |
| `string` | file | The file to write to. |

##### Summary
Write a list of keyboard shortcuts to a file.

##### Returns
The filename of the file written to. This should match the filename passed in.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
