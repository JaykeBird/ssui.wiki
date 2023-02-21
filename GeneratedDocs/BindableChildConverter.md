[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/BindableChildConverter.md)
 
# BindableChildConverter `class`

## Description
A converter used to set the child of a control to a bound element.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.BindableChildConverter[[BindableChildConverter]]
  end
  subgraph System.Windows.Data
System.Windows.Data.IValueConverter[[IValueConverter]]
  end
System.Windows.Data.IValueConverter --> SolidShineUi.BindableChildConverter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `object` | [`Convert`](#convert)(`object` value, `Type` targetType, `object` parameter, `CultureInfo` culture)<br>Convert an UIElement to be the child of a Border. |
| `object` | [`ConvertBack`](#convertback)(`object` value, `Type` targetType, `object` parameter, `CultureInfo` culture)<br>Convert a Border's child to get the UIElement it represents. |

## Details
### Summary
A converter used to set the child of a control to a bound element.

### Inheritance
 - `IValueConverter`

### Constructors
#### BindableChildConverter
```csharp
public BindableChildConverter()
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
Convert an UIElement to be the child of a Border.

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
Convert a Border's child to get the UIElement it represents.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
