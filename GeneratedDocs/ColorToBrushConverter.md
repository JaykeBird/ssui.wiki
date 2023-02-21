[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ColorToBrushConverter.md)
 
# ColorToBrushConverter `class`

## Description
Converts a Color into a SolidColorBrush.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.ColorToBrushConverter[[ColorToBrushConverter]]
  end
  subgraph System.Windows.Data
System.Windows.Data.IValueConverter[[IValueConverter]]
  end
System.Windows.Data.IValueConverter --> SolidShineUi.ColorToBrushConverter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `object` | [`Convert`](#convert)(`object` value, `Type` targetType, `object` parameter, `CultureInfo` culture)<br>Convert a Color into a SolidColorBrush. |
| `object` | [`ConvertBack`](#convertback)(`object` value, `Type` targetType, `object` parameter, `CultureInfo` culture)<br>Convert a SolidColorBrush to its Color. If the passed in value is not a SolidColorBrush, this returns null. |

## Details
### Summary
Converts a Color into a SolidColorBrush.

### Inheritance
 - `IValueConverter`

### Constructors
#### ColorToBrushConverter
```csharp
public ColorToBrushConverter()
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

##### Summary
Convert a Color into a SolidColorBrush.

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
Convert a SolidColorBrush to its Color. If the passed in value is not a SolidColorBrush, this returns null.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
