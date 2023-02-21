[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.TabItemDropEventArgs.md)
 
# TabItemDropEventArgs `class`

## Description
Event arguments for a TabItem being dropped onto a TabControl. Primarily used internally.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.Utils
  SolidShineUi.Utils.TabItemDropEventArgs[[TabItemDropEventArgs]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`Before`](#before)<br>Get whether the dropped TabItem should be put before or after the source TabItem. (Please use [TabItemDropEventArgs](Utils.TabItemDropEventArgs).[PlaceBefore](#placebefore) instead, as this property will be removed in the future.) | `get` |
| [`TabItem`](./GeneratedDocs/TabItem) | [`DroppedTabItem`](#droppedtabitem)<br>Get the TabItem that is being dropped. | `get` |
| `bool` | [`PlaceBefore`](#placebefore)<br>Get whether the dropped TabItem should be put before or after the source TabItem. | `get` |
| [`TabItem`](./GeneratedDocs/TabItem) | [`SourceTabItem`](#sourcetabitem)<br>Get the TabItem that triggered the TabItemDrop event. | `get` |

## Details
### Summary
Event arguments for a TabItem being dropped onto a TabControl. Primarily used internally.

### Constructors
#### TabItemDropEventArgs
```csharp
public TabItemDropEventArgs(TabItem sourceTabItem, TabItem droppedTabItem, bool before)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`TabItem`](./GeneratedDocs/TabItem) | sourceTabItem | The tab item that triggered the event. |
| [`TabItem`](./GeneratedDocs/TabItem) | droppedTabItem | The tab item to be dropped. |
| `bool` | before | Determine whether to drop the `droppedTabItem` before or after the `sourceTabItem` . |

##### Summary
Create a TabItemDropEventArgs.

### Properties
#### SourceTabItem
```csharp
public TabItem SourceTabItem { get; }
```
##### Summary
Get the TabItem that triggered the TabItemDrop event.

#### DroppedTabItem
```csharp
public TabItem DroppedTabItem { get; }
```
##### Summary
Get the TabItem that is being dropped.

#### Before
```csharp
public bool Before { get; }
```
##### Summary
Get whether the dropped TabItem should be put before or after the source TabItem. (Please use [TabItemDropEventArgs](Utils.TabItemDropEventArgs).[PlaceBefore](#placebefore) instead, as this property will be removed in the future.)

#### PlaceBefore
```csharp
public bool PlaceBefore { get; }
```
##### Summary
Get whether the dropped TabItem should be put before or after the source TabItem.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
