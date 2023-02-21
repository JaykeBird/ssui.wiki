[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.FilePathToIconConverter.md)
 
# FilePathToIconConverter `class`

## Description
Converts a fully-qualified file path into a 16x16 icon for display in XAML.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.Utils
  SolidShineUi.Utils.FilePathToIconConverter[[FilePathToIconConverter]]
  end
  subgraph System.Windows.Data
System.Windows.Data.IValueConverter[[IValueConverter]]
  end
System.Windows.Data.IValueConverter --> SolidShineUi.Utils.FilePathToIconConverter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `object` | [`Convert`](#convert)(`object` value, `Type` targetType, `object` parameter, `CultureInfo` culture)<br>Converts a file's full path to a 16x16 BitmapSource icon. |
| `object` | [`ConvertBack`](#convertback)(`object` value, `Type` targetType, `object` parameter, `CultureInfo` culture)<br>This is not implemented. Throws a NotImplementedException . |

## Details
### Summary
Converts a fully-qualified file path into a 16x16 icon for display in XAML.

### Inheritance
 - `IValueConverter`

### Constructors
#### FilePathToIconConverter
```csharp
public FilePathToIconConverter()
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
Converts a file's full path to a 16x16 BitmapSource icon.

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
