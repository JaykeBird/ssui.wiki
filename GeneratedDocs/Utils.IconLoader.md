[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.IconLoader.md)
 
# IconLoader `class`

## Description
Load an icon from SolidShineUi's internal icon list.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.Utils
  SolidShineUi.Utils.IconLoader[[IconLoader]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `BitmapImage` | [`LoadIcon`](#loadicon-12)(`...`)<br>Load an icon from SolidShineUi's internal icon list. |

## Details
### Summary
Load an icon from SolidShineUi's internal icon list.

### Methods
#### LoadIcon [1/2]
```csharp
public static BitmapImage LoadIcon(string iconName, string colorVariation)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | iconName | The name of the icon. |
| `string` | colorVariation | The color variation to use: `"Color"` , `"Black"` , or `"White"` . |

##### Summary
Load an icon from SolidShineUi's internal icon list.

##### Returns


#### LoadIcon [2/2]
```csharp
public static BitmapSource LoadIcon(string iconName, ColorScheme cs)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | iconName | The name of the icon. |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The ColorScheme to use to determine which variation to use. |

##### Summary
Load an icon from SolidShineUI's internal icon list, using the given ColorScheme to determine which variation to use.

##### Returns


*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
