[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.KeyActionList.md)
 
# KeyActionList `class`

## Description
A list of IKeyActions, used for loading a keyboard shortcuts settings file and associating the commands' IDs to their key actions. Also verifies that there are not multiple key actions with the same ID.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.KeyboardShortcuts
  SolidShineUi.KeyboardShortcuts.KeyActionList[[KeyActionList]]
  end
  subgraph System.Collections.Generic
System.Collections.Generic.List_1[[List]]
  end
System.Collections.Generic.List_1 --> SolidShineUi.KeyboardShortcuts.KeyActionList
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| [`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction) | [`Item`](#item) | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `bool` | [`Add`](#add)([`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction) action)<br>Add an IKeyAction to the list. If an IKeyAction with the same ID is already on this list, this new IKeyAction is not added. |
| `IEnumerable`&lt;[`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction)&gt; | [`AddRange`](#addrange)(`IEnumerable`&lt;[`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction)&gt; actions) |
| `bool` | [`ContainsId`](#containsid)(`string` id)<br>Get if this list contains an IKeyAction with this ID. |
| [`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction) | [`GetFromId`](#getfromid)(`string` id)<br>Get an IKeyAction with a particular ID. |
| `bool` | [`Insert`](#insert)(`int` index, [`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction) action)<br>Inserts an IKeyAction to the list at the specified index. If an IKeyAction with the same ID is already on this list, this new IKeyAction is not inserted. |
| `IEnumerable`&lt;[`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction)&gt; | [`InsertRange`](#insertrange)(`int` index, `IEnumerable`&lt;[`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction)&gt; actions) |

## Details
### Summary
A list of IKeyActions, used for loading a keyboard shortcuts settings file and associating the commands' IDs to their key actions. Also verifies that there are not multiple key actions with the same ID.

### Inheritance
 - `List`&lt;[`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction)&gt;

### Constructors
#### KeyActionList
```csharp
public KeyActionList()
```

### Methods
#### Add
```csharp
public bool Add(IKeyAction action)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction) | action | The IKeyAction to add. |

##### Summary
Add an IKeyAction to the list. If an IKeyAction with the same ID is already on this list, this new IKeyAction is not added.

##### Returns
True if the item was added; false if the item was not added (an action is already on this list with the same ID).

#### AddRange
```csharp
public IEnumerable<IKeyAction> AddRange(IEnumerable<IKeyAction> actions)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;[`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction)&gt; | actions |   |

#### Insert
```csharp
public bool Insert(int index, IKeyAction action)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | index | The zero-based index to insert the IKeyAction at. |
| [`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction) | action | The IKeyAction to add. |

##### Summary
Inserts an IKeyAction to the list at the specified index. If an IKeyAction with the same ID is already on this list, this new IKeyAction is not inserted.

##### Returns
True if the item was added; false if the item was not added (an action is already on this list with the same ID).

#### InsertRange
```csharp
public IEnumerable<IKeyAction> InsertRange(int index, IEnumerable<IKeyAction> actions)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `int` | index |   |
| `IEnumerable`&lt;[`IKeyAction`](./GeneratedDocs/KeyboardShortcuts.IKeyAction)&gt; | actions |   |

#### ContainsId
```csharp
public bool ContainsId(string id)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | id |  |

##### Summary
Get if this list contains an IKeyAction with this ID.

##### Returns


#### GetFromId
```csharp
public IKeyAction GetFromId(string id)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | id | The ID to get. |

##### Summary
Get an IKeyAction with a particular ID.

##### Exceptions
| Name | Description |
| --- | --- |
| InvalidOperationException | Thrown if there is no item with this ID. |

### Properties
#### Item
```csharp
public IKeyAction Item { get; }
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
