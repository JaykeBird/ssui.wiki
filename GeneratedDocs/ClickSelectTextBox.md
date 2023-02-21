[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ClickSelectTextBox.md)
 
# ClickSelectTextBox `class`

## Description
A TextBox where all the text is automatically selected when the text box gets focus (i.e. mouse click or keyboard focus).

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.ClickSelectTextBox[[ClickSelectTextBox]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.TextBox[[TextBox]]
  end
System.Windows.Controls.TextBox --> SolidShineUi.ClickSelectTextBox
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`SelectOnFocus`](#selectonfocus)<br>Get or set whether all text will be selected when the text box receives focus. | `get, set` |

## Details
### Summary
A TextBox where all the text is automatically selected when the text box gets focus (i.e. mouse click or keyboard focus).

### Inheritance
 - `TextBox`

### Constructors
#### ClickSelectTextBox
```csharp
public ClickSelectTextBox()
```
##### Summary
Creates a new ClickSelectTextBox and defines the default event handlers.

### Properties
#### SelectOnFocus
```csharp
public bool SelectOnFocus { get; set; }
```
##### Summary
Get or set whether all text will be selected when the text box receives focus.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
