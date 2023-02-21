[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/RectConverter.md)
 
# RectConverter `class`

## Description
A MultiValueConverter that takes 4 values and creates a Rect. This class can be used to get around the fact that a Rect cannot be used for XAML binding.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.RectConverter[[RectConverter]]
  end
  subgraph System.Windows.Data
System.Windows.Data.IMultiValueConverter[[IMultiValueConverter]]
  end
System.Windows.Data.IMultiValueConverter --> SolidShineUi.RectConverter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `object` | [`Convert`](#convert)(`object``[]` values, `Type` targetType, `object` parameter, `CultureInfo` culture)<br>Convert 4 doubles to a Rect structure. |
| `object``[]` | [`ConvertBack`](#convertback)(`object` value, `Type``[]` targetTypes, `object` parameter, `CultureInfo` culture)<br>Convert a Rect into an array of doubles representing its X, Y, Width, and Height values respectively. |

## Details
### Summary
A MultiValueConverter that takes 4 values and creates a Rect. This class can be used to get around the fact that a Rect cannot be used for XAML binding.

### Inheritance
 - `IMultiValueConverter`

### Constructors
#### RectConverter
```csharp
public RectConverter()
```

### Methods
#### Convert
```csharp
public virtual object Convert(object[] values, Type targetType, object parameter, CultureInfo culture)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object``[]` | values | The four doubles to use to measure the Rect's X, Y, Width, and Height values respectively. |
| `Type` | targetType | Not used, always returns a Rect |
| `object` | parameter | Not used |
| `CultureInfo` | culture | Not used |

##### Summary
Convert 4 doubles to a Rect structure.

##### Returns


#### ConvertBack
```csharp
public virtual object ConvertBack(object value, Type[] targetTypes, object parameter, CultureInfo culture)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | value |   |
| `Type``[]` | targetTypes |   |
| `object` | parameter |   |
| `CultureInfo` | culture |   |

##### Summary
Convert a Rect into an array of doubles representing its X, Y, Width, and Height values respectively.

##### Exceptions
| Name | Description |
| --- | --- |
| InvalidCastException | Thrown if the value passed in is not a Rect structure. |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
