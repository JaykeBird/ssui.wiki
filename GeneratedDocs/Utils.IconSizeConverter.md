[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.IconSizeConverter.md)
 
# IconSizeConverter `class`

## Description
Forces the selection of a given size from the ICO file/resource. 
            If the exact size does not exists, selects the closest smaller if possible otherwise closest higher resolution.
            If no parameter is given, the smallest frame available will be selected

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.Utils
  SolidShineUi.Utils.IconSizeConverter[[IconSizeConverter]]
  end
  subgraph System.Windows.Data
System.Windows.Data.IValueConverter[[IValueConverter]]
  end
System.Windows.Data.IValueConverter --> SolidShineUi.Utils.IconSizeConverter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `object` | [`Convert`](#convert)(`object` value, `Type` targetType, `object` parameter, `CultureInfo` culture) |
| `object` | [`ConvertBack`](#convertback)(`object` value, `Type` targetType, `object` parameter, `CultureInfo` culture)<br>Not implemented, throws a NotImplementedException . |

## Details
### Summary
Forces the selection of a given size from the ICO file/resource. 
            If the exact size does not exists, selects the closest smaller if possible otherwise closest higher resolution.
            If no parameter is given, the smallest frame available will be selected

### Inheritance
 - `IValueConverter`

### Constructors
#### IconSizeConverter
```csharp
public IconSizeConverter()
```

### Methods
#### Convert
```csharp
public virtual object Convert(object value, Type targetType, object parameter, CultureInfo culture)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | value |   |
| `Type` | targetType |   |
| `object` | parameter |   |
| `CultureInfo` | culture |   |

#### ConvertBack
```csharp
public virtual object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | value |   |
| `Type` | targetType |   |
| `object` | parameter |   |
| `CultureInfo` | culture |   |

##### Summary
Not implemented, throws a NotImplementedException .

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
