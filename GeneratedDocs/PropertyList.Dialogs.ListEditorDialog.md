[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.Dialogs.ListEditorDialog.md)
 
# ListEditorDialog `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList.Dialogs
  SolidShineUi.PropertyList.Dialogs.ListEditorDialog[[ListEditorDialog]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
  subgraph SolidShineUi
  SolidShineUi.FlatWindow[[FlatWindow]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.PropertyList.Dialogs.ListEditorDialog
SolidShineUi.FlatWindow --> SolidShineUi.PropertyList.Dialogs.ListEditorDialog
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Description`](#description)<br>Get or set the description text to display at the top of the dialog.<br>            This should describe the collection/list being viewed, and maybe some other general info like the type of the items in the collection and the total count of items. | `get, set` |
| `string` | [`EditItemLabel`](#edititemlabel)<br>Get or set the text in the "Edit current item:" label. | `get, set` |
| `string` | [`EnumerableWarningDescriptionLabel`](#enumerablewarningdescriptionlabel)<br>Get or set the text in the description of the IEnumerable warning section. | `get, set` |
| `string` | [`EnumerableWarningTitleLabel`](#enumerablewarningtitlelabel)<br>Get or set the text in the "Full Collection May Not Be Available" label, displayed at the top of the IEnumerable warning section. | `get, set` |
| `string` | [`ListOfItemsLabel`](#listofitemslabel)<br>Get or set the text in the "List of items:" label. | `get, set` |
| `string` | [`LoadCollectionLabel`](#loadcollectionlabel)<br>Get or set the text of the "Load Collection" label. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |
| `void` | [`LoadEnumerable`](#loadenumerable)(`IEnumerable` items, `Type` enumerableType, `Type` editor)<br>Load in a list or IEnumerable to display in this dialog. |

#### Internal  methods
| Returns | Name |
| --- | --- |
| `Delegate` | [`_CreateDelegate`](#createdelegate)(`Type` delegateType, `string` handler) |

## Details
### Inheritance
 - `IComponentConnector`
 - [
`FlatWindow`
](./GeneratedDocs/FlatWindow)

### Constructors
#### ListEditorDialog
```csharp
public ListEditorDialog()
```
##### Summary
Create a ListEditorDialog.

### Methods
#### LoadEnumerable
```csharp
public void LoadEnumerable(IEnumerable items, Type enumerableType, Type editor)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable` | items | The items to load into the dialog. |
| `Type` | enumerableType | The type of items being contained in this IEnumerable. |
| `Type` | editor | The editor type for the type of the items in the IEnumerable, if there is any |

##### Summary
Load in a list or IEnumerable to display in this dialog.

#### InitializeComponent
```csharp
public virtual void InitializeComponent()
```
##### Summary
InitializeComponent

#### _CreateDelegate
```csharp
internal Delegate _CreateDelegate(Type delegateType, string handler)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | delegateType |   |
| `string` | handler |   |

### Properties
#### Description
```csharp
public string Description { get; set; }
```
##### Summary
Get or set the description text to display at the top of the dialog.
            This should describe the collection/list being viewed, and maybe some other general info like the type of the items in the collection and the total count of items.

#### ListOfItemsLabel
```csharp
public string ListOfItemsLabel { get; set; }
```
##### Summary
Get or set the text in the "List of items:" label.

#### EditItemLabel
```csharp
public string EditItemLabel { get; set; }
```
##### Summary
Get or set the text in the "Edit current item:" label.

#### EnumerableWarningTitleLabel
```csharp
public string EnumerableWarningTitleLabel { get; set; }
```
##### Summary
Get or set the text in the "Full Collection May Not Be Available" label, displayed at the top of the IEnumerable warning section.

#### EnumerableWarningDescriptionLabel
```csharp
public string EnumerableWarningDescriptionLabel { get; set; }
```
##### Summary
Get or set the text in the description of the IEnumerable warning section.

#### LoadCollectionLabel
```csharp
public string LoadCollectionLabel { get; set; }
```
##### Summary
Get or set the text of the "Load Collection" label.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
