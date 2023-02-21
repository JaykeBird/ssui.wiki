[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/BindableChild.md)
 
# BindableChild `class`

## Description
Add the ability to set a child to an object via WPF binding.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.BindableChild[[BindableChild]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `UIElement` | [`GetBindableChild`](#getbindablechild)(`DependencyObject` obj)<br>Get the bindable child element for this object. |
| `void` | [`SetBindableChild`](#setbindablechild)(`DependencyObject` obj, `UIElement` value)<br>Set the bindable child element for this object. |

## Details
### Summary
Add the ability to set a child to an object via WPF binding.

### Constructors
#### BindableChild
```csharp
public BindableChild()
```

### Methods
#### GetBindableChild
```csharp
public static UIElement GetBindableChild(DependencyObject obj)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | obj |  |

##### Summary
Get the bindable child element for this object.

##### Returns


#### SetBindableChild
```csharp
public static void SetBindableChild(DependencyObject obj, UIElement value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | obj |  |
| `UIElement` | value |  |

##### Summary
Set the bindable child element for this object.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
