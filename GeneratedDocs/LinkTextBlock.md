[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/LinkTextBlock.md)
 
# LinkTextBlock `class`

## Description
A text block that has a Click event, thus looking and acting more like a generic hyperlink from a web page.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.LinkTextBlock[[LinkTextBlock]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.TextBlock[[TextBlock]]
  end
System.Windows.Controls.TextBlock --> SolidShineUi.LinkTextBlock
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `bool` | [`AutoSetLinkFromText`](#autosetlinkfromtext)<br>Get or set if the LinkTextBlock should automatically create a link based upon the Text property. See remarks for more details. | `get, set` |
| `Brush` | [`DisabledBrush`](#disabledbrush)<br>Get or set the brush for when the control is disabled. | `get, set` |
| `Brush` | [`HighlightBrush`](#highlightbrush)<br>Get or set the brush for when the control has mouseover or keyboard focus. | `get, set` |
| `bool` | [`IsEnabled`](#isenabled)<br>Gets or sets a value indicating whether this element is enabled in the user interface (UI). | `get, set` |
| `Brush` | [`TextBrush`](#textbrush)<br>Get or set the standard foreground brush for the text. This overwrites the Foreground property. | `get, set` |
| `bool` | [`UnderlineOnHighlight`](#underlineonhighlight)<br>Get or set if the text should be underlined when the control has mouseover or keyboard focus. | `get, set` |

## Details
### Summary
A text block that has a Click event, thus looking and acting more like a generic hyperlink from a web page.

### Inheritance
 - `TextBlock`

### Constructors
#### LinkTextBlock [1/2]
```csharp
public LinkTextBlock()
```
##### Summary
Create a LinkTextBlock.

#### LinkTextBlock [2/2]
```csharp
public LinkTextBlock(Inline inline)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Inline` | inline | The object to be displayed as the initial content. |

##### Summary
Create a LinkTextBlock, with a Inline as the initial display content.

### Properties
#### TextBrush
```csharp
public Brush TextBrush { get; set; }
```
##### Summary
Get or set the standard foreground brush for the text. This overwrites the Foreground property.

#### HighlightBrush
```csharp
public Brush HighlightBrush { get; set; }
```
##### Summary
Get or set the brush for when the control has mouseover or keyboard focus.

#### DisabledBrush
```csharp
public Brush DisabledBrush { get; set; }
```
##### Summary
Get or set the brush for when the control is disabled.

#### AutoSetLinkFromText
```csharp
public bool AutoSetLinkFromText { get; set; }
```
##### Summary
Get or set if the LinkTextBlock should automatically create a link based upon the Text property. See remarks for more details.

##### Remarks
When AutoSetLinkFromText is set to `true` , the LinkTextBlock attempts to open a file or URL based upon the value of the Text property when the user clicks on the control.
            For example, if this property is set to `true` and the Text property is set to `"https://microsoft.com"` , the LinkTextBlock will open "https://microsoft.com" when the control is clicked,
            even if a Click event handler is not attached. Note that for web links, the scheme/protocol should be present (i.e. "http", "https", "ftp", etc.). 

 Note that the Click event will still fire even if this property is set to `true` . 

 If an error occurs while attempting to open the link, nothing happens. If a debugger is attached, the LinkTextBlock attempts to log a message to the debugger.

#### UnderlineOnHighlight
```csharp
public bool UnderlineOnHighlight { get; set; }
```
##### Summary
Get or set if the text should be underlined when the control has mouseover or keyboard focus.

#### IsEnabled
```csharp
public bool IsEnabled { get; set; }
```
##### Summary
Gets or sets a value indicating whether this element is enabled in the user interface (UI).

### Events
#### Click
```csharp
public event RoutedEventHandler Click
```
##### Summary
This event is raised when the control is clicked.

#### InternalBrushChanged
```csharp
protected event DependencyPropertyChangedEventHandler InternalBrushChanged
```
##### Summary
Internal event for handling a property changed. Please view the event that is not prefixed as "Internal".

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
