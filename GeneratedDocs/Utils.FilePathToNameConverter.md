[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.FilePathToNameConverter.md)
 
# FilePathToNameConverter `class`

## Description
Convert a fully-qualified path to a file into just displaying the filename, for use in XAML.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.Utils
  SolidShineUi.Utils.FilePathToNameConverter[[FilePathToNameConverter]]
  end
  subgraph System.Windows.Data
System.Windows.Data.IValueConverter[[IValueConverter]]
  end
System.Windows.Data.IValueConverter --> SolidShineUi.Utils.FilePathToNameConverter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `object` | [`Convert`](#convert)(`object` value, `Type` targetType, `object` parameter, `CultureInfo` culture)<br>Convert a file's full path to only display the filename. |
| `object` | [`ConvertBack`](#convertback)(`object` value, `Type` targetType, `object` parameter, `CultureInfo` culture)<br>This is not implemented. Throws a NotImplementedException . |

## Details
### Summary
Convert a fully-qualified path to a file into just displaying the filename, for use in XAML.

### Inheritance
 - `IValueConverter`

### Constructors
#### FilePathToNameConverter
```csharp
public FilePathToNameConverter()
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
Convert a file's full path to only display the filename.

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
This is not implemented. Throws a NotImplementedException .

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
