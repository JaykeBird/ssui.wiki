[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.Dialogs.CharInputDialog.md)
 
# CharInputDialog `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList.Dialogs
  SolidShineUi.PropertyList.Dialogs.CharInputDialog[[CharInputDialog]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
  subgraph SolidShineUi
  SolidShineUi.FlatWindow[[FlatWindow]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.PropertyList.Dialogs.CharInputDialog
SolidShineUi.FlatWindow --> SolidShineUi.PropertyList.Dialogs.CharInputDialog
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Description`](#description)<br>Get or set the description text to display above the text box. This text should describe what the user should enter into the text box. | `get, set` |
| `bool` | [`DialogResult`](#dialogresult)<br>Get the result of the dialog when it is closed. "False" refers to the user cancelling the operation, while "True" refers to the user confirming, by clicking "OK" or pressing the Enter key. | `get` |
| `bool` | [`EnterKeyConfirms`](#enterkeyconfirms)<br>Get or set whether the Enter key can be used to confirm the dialog. If enabled, pressing down the Enter key will be treated as if the user pressed "OK". | `get, set` |
| `bool` | [`EscapeKeyCancels`](#escapekeycancels)<br>Get or set whether the Escape key can be used to cancel the dialog. If enabled, pressing down the Escape key will be treated as if the user pressed "Cancel". | `get, set` |
| `char` | [`ValueAsChar`](#valueaschar)<br>Get the Unicode character selected in this dialog, as a char. | `get, set` |
| `Rune` | [`ValueAsRune`](#valueasrune)<br>Get the Unicode character selected in this dialog, as a Rune. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`EnterIntoRuneMode`](#enterintorunemode)()<br>Enable rune mode for this dialog, which will allow the display of characters beyond what a single char can support. This is meant to be used in situations where a Rune, not a char, is needed. |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |

#### Internal  methods
| Returns | Name |
| --- | --- |
| `Delegate` | [`_CreateDelegate`](#createdelegate)(`Type` delegateType, `string` handler) |

## Details
### Inheritance
 - `IComponentConnector`
 - [
`FlatWindow`
](./GeneratedDocs/FlatWindow)

### Constructors
#### CharInputDialog [1/4]
```csharp
public CharInputDialog()
```
##### Summary
Create a CharInputDialog.

#### CharInputDialog [2/4]
```csharp
public CharInputDialog(ColorScheme cs)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The color scheme to use for the window. |

##### Summary
Create a CharInputDialog with a color scheme.

#### CharInputDialog [3/4]
```csharp
public CharInputDialog(ColorScheme cs, char value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The color scheme to use for the window. |
| `char` | value | The value to preload into this dialog. The user is able to change the value though. |

##### Summary
Create a CharInputDialog with prefilled values, with a char being entered in.

#### CharInputDialog [4/4]
```csharp
public CharInputDialog(ColorScheme cs, Rune value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The color scheme to use for the window. |
| `Rune` | value | The value to preload into this dialog. The user is able to change the value though. |

##### Summary
Create a StringInputBox with prefilled values, with a Rune being entered in.

##### Remarks
Entering in a Rune value will put the dialog into "Rune mode", which can be used to enter in and display characters beyond what a single char can support.

### Methods
#### EnterIntoRuneMode
```csharp
public void EnterIntoRuneMode()
```
##### Summary
Enable rune mode for this dialog, which will allow the display of characters beyond what a single char can support. This is meant to be used in situations where a Rune, not a char, is needed.

##### Remarks
If you suppled a Rune in the constructor for this dialog, then the dialog is already in Rune mode.
            When using Rune mode, you should get the value entered in via using [CharInputDialog](PropertyList.DialogsCharInputDialog).[ValueAsRune](#valueasrune) .

#### InitializeComponent
```csharp
public virtual void InitializeComponent()
```
##### Summary
InitializeComponent

#### _CreateDelegate
```csharp
internal Delegate _CreateDelegate(Type delegateType, string handler)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | delegateType |   |
| `string` | handler |   |

### Properties
#### ValueAsChar
```csharp
public char ValueAsChar { get; set; }
```
##### Summary
Get the Unicode character selected in this dialog, as a char.

##### Remarks
Note that chars are explicitly UTF-16. Many code points (especially multilingual, extended, or symbol/emoji characters) cannot be represented as a single UTF-16 char, and instead will require two.
            This dialog only returns one char, but you can check if it is such a char by using Char.IsSurrogate(System.Char) .
            
            If using .NET Core or .NET 5 or higher, you can use Runes instead.

#### ValueAsRune
```csharp
public Rune ValueAsRune { get; }
```
##### Summary
Get the Unicode character selected in this dialog, as a Rune.

#### DialogResult
```csharp
public bool DialogResult { get; }
```
##### Summary
Get the result of the dialog when it is closed. "False" refers to the user cancelling the operation, while "True" refers to the user confirming, by clicking "OK" or pressing the Enter key.

#### EnterKeyConfirms
```csharp
public bool EnterKeyConfirms { get; set; }
```
##### Summary
Get or set whether the Enter key can be used to confirm the dialog. If enabled, pressing down the Enter key will be treated as if the user pressed "OK".

#### EscapeKeyCancels
```csharp
public bool EscapeKeyCancels { get; set; }
```
##### Summary
Get or set whether the Escape key can be used to cancel the dialog. If enabled, pressing down the Escape key will be treated as if the user pressed "Cancel".

#### Description
```csharp
public string Description { get; set; }
```
##### Summary
Get or set the description text to display above the text box. This text should describe what the user should enter into the text box.

##### Remarks
Try to keep the description to about a sentence long. 
            Ideally, the overall design of the program should make it apparent what the user should enter into the text box without reading the description.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
