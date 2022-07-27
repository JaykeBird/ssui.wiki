[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/LinkTextBlock.md)
 
LinkTextBlock
=============

```
SolidShineUi.LinkTextBlock
```

A text block that has a Click event, thus looking and acting more like a generic hyperlink from a web page.


## Constructors

### LinkTextBlock


Create a LinkTextBlock.

### LinkTextBlock(System.Windows.Documents.Inline)


Create a LinkTextBlock, with a **System.Windows.Documents.Inline** as the initial display content.

**Parameter:**
_inline_: The object to be displayed as the initial content.

## Properties

### AutoSetLinkFromText


Get or set if the LinkTextBlock should automatically create a link based upon the Text property. See remarks for more details.


**Remarks:**

When AutoSetLinkFromText is set to ```true```, the LinkTextBlock attempts to open a file or URL based upon the value of the Text property when the user clicks on the control.
For example, if this property is set to ```true``` and the Text property is set to ```"https://microsoft.com"```, the LinkTextBlock will open "https://microsoft.com" when the control is clicked,
even if a Click event handler is not attached. Note that for web links, the scheme/protocol should be present (i.e. "http", "https", "ftp", etc.).


Note that the Click event will still fire even if this property is set to ```true```.


If an error occurs while attempting to open the link, nothing happens. If a debugger is attached, the LinkTextBlock attempts to log a message to the debugger.


### DisabledBrush


Get or set the brush for when the control is disabled.


### HighlightBrush


Get or set the brush for when the control has mouseover or keyboard focus.


### IsEnabled


Gets or sets a value indicating whether this element is enabled in the user interface (UI).


### TextBrush


Get or set the standard foreground brush for the text. This overwrites the Foreground property.


### UnderlineOnHighlight


Get or set if the text should be underlined when the control has mouseover or keyboard focus.


## Events

### Click


This event is raised when the control is clicked.


