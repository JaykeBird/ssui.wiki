[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/KeyboardShortcuts.SubKeyRegistry.md)
 
# SubKeyRegistry `class`

## Description
A key registry that has a master key registry that it syncs up with. Useful in scenarios where you want to have multiple layers of shortcuts, with only some layers being applicable at certain points.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.KeyboardShortcuts
  SolidShineUi.KeyboardShortcuts.SubKeyRegistry[[SubKeyRegistry]]
  SolidShineUi.KeyboardShortcuts.KeyRegistry[[KeyRegistry]]
  end
SolidShineUi.KeyboardShortcuts.KeyRegistry --> SolidShineUi.KeyboardShortcuts.SubKeyRegistry
```

## Details
### Summary
A key registry that has a master key registry that it syncs up with. Useful in scenarios where you want to have multiple layers of shortcuts, with only some layers being applicable at certain points.

### Inheritance
 - [
`KeyRegistry`
](./GeneratedDocs/KeyboardShortcuts.KeyRegistry)

### Constructors
#### SubKeyRegistry
```csharp
public SubKeyRegistry(KeyRegistry master)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`KeyRegistry`](./GeneratedDocs/KeyboardShortcuts.KeyRegistry) | master | The master KeyRegistry to stay in sync with. |

##### Summary
Create a SubKeyRegistry.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
