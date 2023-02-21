[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.DoubleStringConverter.md)
 
# DoubleStringConverter `class`

## Description
Converts a double into a string for display in XAML.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.Utils
  SolidShineUi.Utils.DoubleStringConverter[[DoubleStringConverter]]
  end
  subgraph System.Windows.Data
System.Windows.Data.IValueConverter[[IValueConverter]]
  end
System.Windows.Data.IValueConverter --> SolidShineUi.Utils.DoubleStringConverter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `object` | [`Convert`](#convert)(`object` value, `Type` targetType, `object` parameter, `CultureInfo` culture)<br>Convert a double into a string, with rounding possible by setting the `parameter` value. |
| `object` | [`ConvertBack`](#convertback)(`object` value, `Type` targetType, `object` parameter, `CultureInfo` culture)<br>Convert a string back into a double, by parsing the string. |

## Details
### Summary
Converts a double into a string for display in XAML.

### Inheritance
 - `IValueConverter`

### Constructors
#### DoubleStringConverter
```csharp
public DoubleStringConverter()
```

### Methods
#### Convert
```csharp
public virtual object Convert(object value, Type targetType, object parameter, CultureInfo culture)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | value | The double object to convert |
| `Type` | targetType | Not used, returned type will always be string |
| `object` | parameter | The number of decimals to use (integer) |
| `CultureInfo` | culture | Not used |

##### Summary
Convert a double into a string, with rounding possible by setting the `parameter` value.

##### Returns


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
Convert a string back into a double, by parsing the string.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
