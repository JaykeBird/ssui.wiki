[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ContextMenu.md)
 
# ContextMenu `class`

## Description
A popup menu that can display items specific to the context it's invoked by, with a visual style that matches the rest of the Solid Shine UI controls.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.ContextMenu[[ContextMenu]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.ContextMenu[[ContextMenu]]
  end
System.Windows.Controls.ContextMenu --> SolidShineUi.ContextMenu
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Brush` | [`BorderBrush`](#borderbrush)<br>Get or set the brush used for the border of the menu's drop-down area. | `get, set` |
| `Brush` | [`CheckedBrush`](#checkedbrush)<br>Get or set the brush to use for the check highlight for checked menu items. | `get, set` |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | [`ColorScheme`](#colorscheme)<br>Get or set the color scheme used for this control. The color scheme can quickly apply a whole visual style to your control. | `get, set` |
| `Brush` | [`DisabledBrush`](#disabledbrush)<br>Get or set the brush used for the foreground/text of a child menu item when it is disabled. | `get, set` |
| `Brush` | [`HighlightBrush`](#highlightbrush)<br>Get or set the brush used for the top-level menu items in the menu bar. This is not used in a ContextMenu; instead look at the HighlightSubitemBrush property. | `get, set` |
| `Brush` | [`HighlightSubitemBrush`](#highlightsubitembrush)<br>Get or set the brush used for menu items that aren't top-level on the menu bar, when the mouse is over them or they have keyboard focus. | `get, set` |
| `Brush` | [`MenuBackground`](#menubackground)<br>Get or set the brush used for the background of the menu's drop-down area. This is different from the Background brush, which is not used in a ContextMenu. | `get, set` |
| `bool` | [`RoundedCorners`](#roundedcorners)<br>Get or set if the context menu has rounded corners. When true, each corner has a corner radius of 4. | `get, set` |
| `ScrollBarVisibility` | [`VerticalScrollBarVisibility`](#verticalscrollbarvisibility)<br>Get or set if a vertical scroll bar is visible for the context menu.<br>            If the context menu is longer than the screen, the scroll bar can be used. | `get, set` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`OnColorSchemeChanged`](#oncolorschemechanged)(`DependencyObject` d, `DependencyPropertyChangedEventArgs` e)<br>Perform an action when the ColorScheme property has changed. Primarily used internally. |

#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ApplyColorScheme`](#applycolorscheme-12)(`...`)<br>Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control. |

## Details
### Summary
A popup menu that can display items specific to the context it's invoked by, with a visual style that matches the rest of the Solid Shine UI controls.

### Inheritance
 - `ContextMenu`

### Constructors
#### ContextMenu
```csharp
public ContextMenu()
```

### Methods
#### OnColorSchemeChanged
```csharp
public static void OnColorSchemeChanged(DependencyObject d, DependencyPropertyChangedEventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | d | The object containing the property that changed. |
| `DependencyPropertyChangedEventArgs` | e | Event arguments about the property change. |

##### Summary
Perform an action when the ColorScheme property has changed. Primarily used internally.

#### ApplyColorScheme [1/2]
```csharp
public void ApplyColorScheme(ColorScheme cs)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The color scheme to apply. |

##### Summary
Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

#### ApplyColorScheme [2/2]
```csharp
public void ApplyColorScheme(HighContrastOption hco)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`HighContrastOption`](./GeneratedDocs/HighContrastOption) | hco | The high-contrast color scheme to apply. |

##### Summary
Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

### Properties
#### ColorScheme
```csharp
public ColorScheme ColorScheme { get; set; }
```
##### Summary
Get or set the color scheme used for this control. The color scheme can quickly apply a whole visual style to your control.

#### MenuBackground
```csharp
public Brush MenuBackground { get; set; }
```
##### Summary
Get or set the brush used for the background of the menu's drop-down area. This is different from the Background brush, which is not used in a ContextMenu.

#### DisabledBrush
```csharp
public Brush DisabledBrush { get; set; }
```
##### Summary
Get or set the brush used for the foreground/text of a child menu item when it is disabled.

#### BorderBrush
```csharp
public Brush BorderBrush { get; set; }
```
##### Summary
Get or set the brush used for the border of the menu's drop-down area.

#### HighlightBrush
```csharp
public Brush HighlightBrush { get; set; }
```
##### Summary
Get or set the brush used for the top-level menu items in the menu bar. This is not used in a ContextMenu; instead look at the HighlightSubitemBrush property.

#### HighlightSubitemBrush
```csharp
public Brush HighlightSubitemBrush { get; set; }
```
##### Summary
Get or set the brush used for menu items that aren't top-level on the menu bar, when the mouse is over them or they have keyboard focus.

#### CheckedBrush
```csharp
public Brush CheckedBrush { get; set; }
```
##### Summary
Get or set the brush to use for the check highlight for checked menu items.

#### RoundedCorners
```csharp
public bool RoundedCorners { get; set; }
```
##### Summary
Get or set if the context menu has rounded corners. When true, each corner has a corner radius of 4.

#### VerticalScrollBarVisibility
```csharp
public ScrollBarVisibility VerticalScrollBarVisibility { get; set; }
```
##### Summary
Get or set if a vertical scroll bar is visible for the context menu.
            If the context menu is longer than the screen, the scroll bar can be used.

### Events
#### ColorSchemeChanged
```csharp
public event DependencyPropertyChangedEventHandler ColorSchemeChanged
```
##### Summary
Raised when the ColorScheme property is changed.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
