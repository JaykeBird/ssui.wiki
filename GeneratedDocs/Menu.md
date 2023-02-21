[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Menu.md)
 
# Menu `class`

## Description
A menu control that can display and organize commands within various drop-down elements. This differs from the WPF menu with a visual style that matches other Solid Shine UI controls.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.Menu[[Menu]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.Menu[[Menu]]
  end
System.Windows.Controls.Menu --> SolidShineUi.Menu
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Brush` | [`BorderBrush`](#borderbrush)<br>Get or set the brush used for the border of the menu's drop-down area. | `get, set` |
| `Brush` | [`CheckedBrush`](#checkedbrush)<br>Get or set the brush to use for the check highlight for checked menu items. | `get, set` |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | [`ColorScheme`](#colorscheme)<br>Get or set the color scheme used for this control. The color scheme can quickly apply a whole visual style to your control. | `get, set` |
| `Brush` | [`DisabledBrush`](#disabledbrush)<br>Get or set the brush used for the foreground of menu items that are disabled. | `get, set` |
| `Brush` | [`HighlightBrush`](#highlightbrush)<br>Get or set the brush used for the top-level menu items in the menu bar, when the mouse is over them or they have keyboard focus. | `get, set` |
| `Brush` | [`HighlightSubitemBrush`](#highlightsubitembrush)<br>Get or set the brush used for menu items that aren't top-level on the menu bar, when the mouse is over them or they have keyboard focus. | `get, set` |
| `Brush` | [`MenuBackground`](#menubackground)<br>Get or set the brush used for the background of the menu's drop-down area. This is different from the Background brush, which set the background of the top menu bar. | `get, set` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `void` | [`OnColorSchemeChanged`](#oncolorschemechanged)(`DependencyObject` d, `DependencyPropertyChangedEventArgs` e) |

#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ApplyColorScheme`](#applycolorscheme-12)(`...`)<br>Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control. |

## Details
### Summary
A menu control that can display and organize commands within various drop-down elements. This differs from the WPF menu with a visual style that matches other Solid Shine UI controls.

### Inheritance
 - `Menu`

### Constructors
#### Menu
```csharp
public Menu()
```

### Methods
#### OnColorSchemeChanged
```csharp
public static void OnColorSchemeChanged(DependencyObject d, DependencyPropertyChangedEventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `DependencyObject` | d |   |
| `DependencyPropertyChangedEventArgs` | e |   |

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
Get or set the brush used for the background of the menu's drop-down area. This is different from the Background brush, which set the background of the top menu bar.

#### DisabledBrush
```csharp
public Brush DisabledBrush { get; set; }
```
##### Summary
Get or set the brush used for the foreground of menu items that are disabled.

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
Get or set the brush used for the top-level menu items in the menu bar, when the mouse is over them or they have keyboard focus.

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

### Events
#### ColorSchemeChanged
```csharp
public event DependencyPropertyChangedEventHandler ColorSchemeChanged
```
##### Summary
Raised when the ColorScheme property is changed.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
