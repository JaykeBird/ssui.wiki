[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/EnumComboBox.md)
 
# EnumComboBox `class`

## Description
A ComboBox where the items are populated from an Enum.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.EnumComboBox[[EnumComboBox]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.ComboBox[[ComboBox]]
  end
System.Windows.Controls.ComboBox --> SolidShineUi.EnumComboBox
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Type` | [`Enum`](#enum)<br>The enum to use with this EnumComboBox. When the Enum value is set, the ComboBox's items are changed to match the different values of the enum. | `get, set` |
| `object` | [`SelectedEnumValue`](#selectedenumvalue)<br>Get or set the selected item of the EnumComboBox. To avoid casting, use the SelectedEnumValueAsEnum function. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `T` | [`SelectedEnumValueAsEnum`](#selectedenumvalueasenum)() |

## Details
### Summary
A ComboBox where the items are populated from an Enum.

### Inheritance
 - `ComboBox`

### Constructors
#### EnumComboBox
```csharp
public EnumComboBox()
```
##### Summary
Create an EnumComboBox.

### Methods
#### SelectedEnumValueAsEnum
```csharp
public T SelectedEnumValueAsEnum<T>()
where T : 
```

### Properties
#### Enum
```csharp
public Type Enum { get; set; }
```
##### Summary
The enum to use with this EnumComboBox. When the Enum value is set, the ComboBox's items are changed to match the different values of the enum.

#### SelectedEnumValue
```csharp
public object SelectedEnumValue { get; set; }
```
##### Summary
Get or set the selected item of the EnumComboBox. To avoid casting, use the SelectedEnumValueAsEnum function.

### Events
#### InternalEnumChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalEnumChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

#### EnumChanged
```csharp
public event RoutedEventHandler EnumChanged
```
##### Summary
Raised when the Enum property is changed.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
