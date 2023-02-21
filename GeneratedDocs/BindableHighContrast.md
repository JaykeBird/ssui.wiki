[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/BindableHighContrast.md)
 
# BindableHighContrast `class`

## Description
When set up properly, allows a WPF control style to be triggered when the Windows High Contrast mode setting is changed. See remarks for details.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.BindableHighContrast[[BindableHighContrast]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `bool` | [`GetHighContrast`](#gethighcontrast)(`DependencyObject` obj)<br>Get whether a Windows High Contrast mode is currently activated. |
| `void` | [`SetHighContrast`](#sethighcontrast)(`DependencyObject` obj, `bool` value)<br>Set whether a Windows High Contrast mode is currently activated. This shouldn't be directly used in your code. Please see the remarks for [BindableHighContrast](BindableHighContrast) . |

## Details
### Summary
When set up properly, allows a WPF control style to be triggered when the Windows High Contrast mode setting is changed. See remarks for details.

### Remarks
For the control or style in question that you want to monitor changes to high contrast in, set the property `flat:BindableHighContrast.HighContrast = "{DynamicResource ResourceKey={x:Static Member=SystemParameters.HighContrastKey}}"` in the control or style.
            Then you can use the trigger as such: `<Trigger Property="flat:BindableHighContrast.HighContrast" Value="True"> ... </Trigger>` .
            Visit this StackOverflow question for more information and source.
            This class is identical to the "SystemParameterProperties" class in the accepted answer.

### Methods
#### GetHighContrast
```csharp
public static bool GetHighContrast(DependencyObject obj)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | obj | The object to get the property value for. |

##### Summary
Get whether a Windows High Contrast mode is currently activated.

#### SetHighContrast
```csharp
public static void SetHighContrast(DependencyObject obj, bool value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | obj |   |
| `bool` | value |   |

##### Summary
Set whether a Windows High Contrast mode is currently activated. This shouldn't be directly used in your code. Please see the remarks for [BindableHighContrast](BindableHighContrast) .

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
