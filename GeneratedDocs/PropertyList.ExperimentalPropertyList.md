[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.ExperimentalPropertyList.md)
 
# ExperimentalPropertyList `class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi.PropertyList
  SolidShineUi.PropertyList.ExperimentalPropertyList[[ExperimentalPropertyList]]
  end
  subgraph System.Windows.Markup
System.Windows.Markup.IComponentConnector[[IComponentConnector]]
  end
  subgraph System.Windows.Controls
System.Windows.Controls.UserControl[[UserControl]]
  end
System.Windows.Markup.IComponentConnector --> SolidShineUi.PropertyList.ExperimentalPropertyList
System.Windows.Controls.UserControl --> SolidShineUi.PropertyList.ExperimentalPropertyList
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `Brush` | [`ButtonClickBrush`](#buttonclickbrush)<br>Get or set the brush for the buttons on the toolbar when they are being clicked. | `get, set` |
| `Brush` | [`ButtonHighlightBorderBrush`](#buttonhighlightborderbrush)<br>Get or set the brush for the borders of the buttons on the toolbar, when the buttons are being highlighted or clicked. (The buttons display no border when not focused.) | `get, set` |
| `Brush` | [`ButtonHighlightBrush`](#buttonhighlightbrush)<br>Get or set the brush for the buttons on the toolbar when they are highlighted (i.e. mouse over or keyboard focus). | `get, set` |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | [`ColorScheme`](#colorscheme)<br>Get or set the color scheme to apply to the control. The color scheme can quickly apply a whole visual style to your control. | `get, set` |
| `object` | [`Content`](#content)<br>Get the internal contents of this PropertyList control. | `get, set` |
| [`PropertyListDisplayFlags`](./GeneratedDocs/PropertyList.-PropertyListDisplayFlags) | [`DisplayOptions`](#displayoptions)<br>Get or set the settings for what properties should be displayed in the PropertyList. | `get, set` |
| `string` | [`FilterBoxToolTip`](#filterboxtooltip)<br>Get or set the label to display in a tool-tip when the Filter text box has focus or mouse over. | `get, set` |
| `Brush` | [`GridlineBrush`](#gridlinebrush)<br>Get or set the brush of the gridlines in the control. Use [ExperimentalPropertyList](PropertyList.-ExperimentalPropertyList).[ShowGridlines](#showgridlines) to actually display the gridlines. | `get, set` |
| `Brush` | [`HeaderBackground`](#headerbackground)<br>Get or set the brush for the background of the column headers. | `get, set` |
| `Brush` | [`HeaderDividerBrush`](#headerdividerbrush)<br>Get or set the brush for the dividers between the column headers. | `get, set` |
| `Brush` | [`HeaderForeground`](#headerforeground)<br>Get or set the brush for the foreground of the column headers. | `get, set` |
| `string` | [`NameHeaderLabel`](#nameheaderlabel)<br>Get or set the label to display in the column header for the Name column. | `get, set` |
| `string` | [`ObjectDisplayName`](#objectdisplayname)<br>Get or set the string used to name the object being observed. The PropertyList will try to set this automatically via looking at the Name property,<br>            or otherwise you can set a custom name to display. | `get, set` |
| `ReadOnlyDictionary`&lt;`Type`, `Type`&gt; | [`RegisteredPropertyEditors`](#registeredpropertyeditors)<br>Get a list of editors currently registered for each property type. | `get` |
| `bool` | [`ShowFilterBox`](#showfilterbox)<br>Get or set if the Filter textbox should be visible at the top of the PropertyList control. | `get, set` |
| `bool` | [`ShowGridlines`](#showgridlines)<br>Get or set if gridlines are visible between the properties in the control. | `get, set` |
| `bool` | [`ShowInheritedProperties`](#showinheritedproperties)<br>Get or set if inherited properties (properties not defined directly in the observed object's type) are visible in the PropertyList. | `get, set` |
| `bool` | [`ShowNameDisplay`](#shownamedisplay)<br>Get or set if the name display text is displayed at the top of the PropertyList control. | `get, set` |
| `bool` | [`ShowReadOnlyProperties`](#showreadonlyproperties)<br>Get or set if inherited properties (properties not defined directly in the observed object's type) are visible in the PropertyList. | `get, set` |
| `bool` | [`ShowReloadButton`](#showreloadbutton)<br>Get or set if the Reload button should be visible at the top of the PropertyList control. | `get, set` |
| `bool` | [`ShowTypeDisplay`](#showtypedisplay)<br>Get or set if the type display text should be visible at the top of the PropertyList control. | `get, set` |
| `bool` | [`ShowViewMenu`](#showviewmenu)<br>Get or set if the View and Sort menu button should be visible at the top of the PropertyList control. | `get, set` |
| [`PropertySortOption`](./GeneratedDocs/PropertyList.-PropertySortOption) | [`SortOption`](#sortoption)<br>Get or set how the list of properties are sorted in the PropertyList. | `get, set` |
| `Brush` | [`ToolbarBackground`](#toolbarbackground)<br>Get or set the brush for the background of the toolbar near the top of the control. | `get, set` |
| `Brush` | [`TopPanelBackground`](#toppanelbackground)<br>Get or set the brush for the background of the top panel of the control (where the name and type are displayed). | `get, set` |
| `Brush` | [`TopPanelForeground`](#toppanelforeground)<br>Get or set the brush for the foreground of the top panel of the control (where the name and type are displayed). | `get, set` |
| `string` | [`TypeHeaderLabel`](#typeheaderlabel)<br>Get or set the label to display in the column header for the Type column. | `get, set` |
| `string` | [`TypeLabel`](#typelabel)<br>Get or set the label to display next to the object's type at the top of the control. | `get, set` |
| `string` | [`ValueHeaderLabel`](#valueheaderlabel)<br>Get or set the label to display in the column header for the Value column. | `get, set` |
| `string` | [`ViewMenuLabel`](#viewmenulabel)<br>Get or set the label to display in the View menu in the toolbar. | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ApplyColorScheme`](#applycolorscheme)([`ColorScheme`](./GeneratedDocs/ColorScheme) cs)<br>Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control. |
| `void` | [`Clear`](#clear)()<br>Unload the currently observed object, so that nothing is observed. |
| [`IPropertyEditor`](./GeneratedDocs/PropertyList.-IPropertyEditor) | [`CreateEditorForType`](#createeditorfortype)(`Type` propType)<br>Create a new IPropertyEditor object appropriate for the passed-in type. This is based upon what types are registered in this PropertyList control. |
| `void` | [`FilterProperties`](#filterproperties)(`string` filter)<br>Change the text used to filter the list of properties. Applying a filter text will hide any properties that don't contain this text (or its type doesn't contain this text). |
| `object` | [`GetCurrentlyLoadedObject`](#getcurrentlyloadedobject)()<br>Get the object that is currently being observed in this PropertyList. |
| `void` | [`InitializeComponent`](#initializecomponent)()<br>InitializeComponent |
| `void` | [`LoadObject`](#loadobject)(`object` o)<br>Set the object to observe. All properties of the observed object will be displayed in the ExperimentalPropertyList, alongside the values of these properties. |
| `void` | [`RegisterEditor`](#registereditor)(`Type` type, `Type` editor)<br>Register an editor for a certain property type. When the control loads an object with a property of this type, the registered editor will be used to view and edit it. |
| `void` | [`ReloadObject`](#reloadobject-12)(`...`)<br>Reload the properties and values from the currently observed object. |
| `bool` | [`UnregisterEditor`](#unregistereditor)(`Type` type)<br>Unregister the editor for a certain type. |

#### Internal  methods
| Returns | Name |
| --- | --- |
| `Delegate` | [`_CreateDelegate`](#createdelegate)(`Type` delegateType, `string` handler) |

#### Public Static methods
| Returns | Name |
| --- | --- |
| `string` | [`PrettifyPropertyType`](#prettifypropertytype)(`Type` type, `bool` fullName)<br>Get a slightly cleaned up and more human-readable name of a type. |

## Details
### Inheritance
 - `IComponentConnector`
 - `UserControl`

### Constructors
#### ExperimentalPropertyList
```csharp
public ExperimentalPropertyList()
```
##### Summary
Create a PropertyList.

### Methods
#### ApplyColorScheme
```csharp
public void ApplyColorScheme(ColorScheme cs)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ColorScheme`](./GeneratedDocs/ColorScheme) | cs | The color scheme to apply. |

##### Summary
Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

#### GetCurrentlyLoadedObject
```csharp
public object GetCurrentlyLoadedObject()
```
##### Summary
Get the object that is currently being observed in this PropertyList.

#### ReloadObject [1/2]
```csharp
public void ReloadObject()
```
##### Summary
Reload the properties and values from the currently observed object.

#### ReloadObject [2/2]
```csharp
public void ReloadObject(bool resetViewSettings)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `bool` | resetViewSettings | Set if the filter and view settings should be reset when the object is reloaded. |

##### Summary
Reload the properties and values from the currently observed object, with the option to reset filter and view settings if desired.

#### Clear
```csharp
public void Clear()
```
##### Summary
Unload the currently observed object, so that nothing is observed.

##### Remarks
This clears out the UI and resets internal properties; however, this does not need to be run before loading in another object.

#### LoadObject
```csharp
public void LoadObject(object o)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | o | The object to load and observe. |

##### Summary
Set the object to observe. All properties of the observed object will be displayed in the ExperimentalPropertyList, alongside the values of these properties.

##### Remarks
Note that if the object has a property called "Name", that name will be displayed at the top of the ExperimentalPropertyList control.
            If this object doesn't have a Name property, or you want to set a different name, please use the [ExperimentalPropertyList](PropertyList.-ExperimentalPropertyList).[ObjectDisplayName](#objectdisplayname) property.

#### FilterProperties
```csharp
public void FilterProperties(string filter)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filter | The filter text to apply. Use `null` or an empty string to not apply a filter. Start the string with "@" to only filter by property name only (not name or type). |

##### Summary
Change the text used to filter the list of properties. Applying a filter text will hide any properties that don't contain this text (or its type doesn't contain this text).

#### RegisterEditor
```csharp
public void RegisterEditor(Type type, Type editor)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | type | The type to register the `editor` for. |
| `Type` | editor | The type of the IPropertyEditor control that will handle viewing and editing `type` . |

##### Summary
Register an editor for a certain property type. When the control loads an object with a property of this type, the registered editor will be used to view and edit it.

##### Remarks
If a different editor is already registered for a certain type, this will replace that registration and the control will use this editor instead.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException | Thrown if the editor type does not inherit the IPropertyEditor interface. |

#### UnregisterEditor
```csharp
public bool UnregisterEditor(Type type)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | type | The property type to unregister the editor of. (For example, enter in `typeof(string)` , not `typeof(StringEditor)` ). |

##### Summary
Unregister the editor for a certain type.

##### Returns
Returns true on success. Returns false if the editor couldn't be unregistered, or there was no editor registered to begin with.

#### CreateEditorForType
```csharp
public IPropertyEditor CreateEditorForType(Type propType)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | propType | The type for which to get a IPropertyEditor for. |

##### Summary
Create a new IPropertyEditor object appropriate for the passed-in type. This is based upon what types are registered in this PropertyList control.

##### Returns


#### PrettifyPropertyType
```csharp
public static string PrettifyPropertyType(Type type, bool fullName)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | type | The type to get the name of. |
| `bool` | fullName | Determine if the full name (including namespaces) should be returned or just the type's own name |

##### Summary
Get a slightly cleaned up and more human-readable name of a type.

##### Returns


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
#### Content
```csharp
public object Content { get; set; }
```
##### Summary
Get the internal contents of this PropertyList control.

##### Remarks
To load in an object into the PropertyList, please use the [ExperimentalPropertyList](PropertyList.-ExperimentalPropertyList).LoadObject(System.Object) function instead.
            It is highly unrecommended to access and modify the internal contents of the PropertyList control in this way, but it is possible.

#### ColorScheme
```csharp
public ColorScheme ColorScheme { get; set; }
```
##### Summary
Get or set the color scheme to apply to the control. The color scheme can quickly apply a whole visual style to your control.

#### ObjectDisplayName
```csharp
public string ObjectDisplayName { get; set; }
```
##### Summary
Get or set the string used to name the object being observed. The PropertyList will try to set this automatically via looking at the Name property,
            or otherwise you can set a custom name to display.

#### TypeLabel
```csharp
public string TypeLabel { get; set; }
```
##### Summary
Get or set the label to display next to the object's type at the top of the control.

##### Remarks
You can hide the entire type label and display by setting [ExperimentalPropertyList](PropertyList.-ExperimentalPropertyList).[ShowTypeDisplay](#showtypedisplay) to false.

#### ViewMenuLabel
```csharp
public string ViewMenuLabel { get; set; }
```
##### Summary
Get or set the label to display in the View menu in the toolbar.

#### NameHeaderLabel
```csharp
public string NameHeaderLabel { get; set; }
```
##### Summary
Get or set the label to display in the column header for the Name column.

#### TypeHeaderLabel
```csharp
public string TypeHeaderLabel { get; set; }
```
##### Summary
Get or set the label to display in the column header for the Type column.

#### ValueHeaderLabel
```csharp
public string ValueHeaderLabel { get; set; }
```
##### Summary
Get or set the label to display in the column header for the Value column.

#### FilterBoxToolTip
```csharp
public string FilterBoxToolTip { get; set; }
```
##### Summary
Get or set the label to display in a tool-tip when the Filter text box has focus or mouse over.

#### SortOption
```csharp
public PropertySortOption SortOption { get; set; }
```
##### Summary
Get or set how the list of properties are sorted in the PropertyList.

##### Remarks
If this setting is changed, you will need to reload the object ( [ExperimentalPropertyList](PropertyList.-ExperimentalPropertyList).[ReloadObject](#reloadobject-12) ) or load a new object to apply that change.

#### DisplayOptions
```csharp
public PropertyListDisplayFlags DisplayOptions { get; set; }
```
##### Summary
Get or set the settings for what properties should be displayed in the PropertyList.

##### Remarks
When loading in an object, the attributes for each property in that object are looked at. If a property has an attribute that matches what a flag disallows,
            that property is not loaded. If this setting is changed, you will need to reload the object ( [ExperimentalPropertyList](PropertyList.-ExperimentalPropertyList).[ReloadObject](#reloadobject-12) ) or load a new object to apply that change.

#### ShowInheritedProperties
```csharp
public bool ShowInheritedProperties { get; set; }
```
##### Summary
Get or set if inherited properties (properties not defined directly in the observed object's type) are visible in the PropertyList.

#### ShowReadOnlyProperties
```csharp
public bool ShowReadOnlyProperties { get; set; }
```
##### Summary
Get or set if inherited properties (properties not defined directly in the observed object's type) are visible in the PropertyList.

#### RegisteredPropertyEditors
```csharp
public ReadOnlyDictionary<Type, Type> RegisteredPropertyEditors { get; }
```
##### Summary
Get a list of editors currently registered for each property type.

##### Remarks
The key of the dictionary is a property type. The corresponding value is the type of the editor that will handle viewing and editing that type.

#### ShowNameDisplay
```csharp
public bool ShowNameDisplay { get; set; }
```
##### Summary
Get or set if the name display text is displayed at the top of the PropertyList control.

##### Remarks
PropertyList tries to load the name of a control by looking at its `Name` property; otherwise, you can also custom set a name via the [ExperimentalPropertyList](PropertyList.-ExperimentalPropertyList).[ObjectDisplayName](#objectdisplayname) property.

#### ShowTypeDisplay
```csharp
public bool ShowTypeDisplay { get; set; }
```
##### Summary
Get or set if the type display text should be visible at the top of the PropertyList control.

#### ShowFilterBox
```csharp
public bool ShowFilterBox { get; set; }
```
##### Summary
Get or set if the Filter textbox should be visible at the top of the PropertyList control.

#### ShowReloadButton
```csharp
public bool ShowReloadButton { get; set; }
```
##### Summary
Get or set if the Reload button should be visible at the top of the PropertyList control.

#### ShowViewMenu
```csharp
public bool ShowViewMenu { get; set; }
```
##### Summary
Get or set if the View and Sort menu button should be visible at the top of the PropertyList control.

#### ShowGridlines
```csharp
public bool ShowGridlines { get; set; }
```
##### Summary
Get or set if gridlines are visible between the properties in the control.

#### GridlineBrush
```csharp
public Brush GridlineBrush { get; set; }
```
##### Summary
Get or set the brush of the gridlines in the control. Use [ExperimentalPropertyList](PropertyList.-ExperimentalPropertyList).[ShowGridlines](#showgridlines) to actually display the gridlines.

#### HeaderBackground
```csharp
public Brush HeaderBackground { get; set; }
```
##### Summary
Get or set the brush for the background of the column headers.

#### HeaderForeground
```csharp
public Brush HeaderForeground { get; set; }
```
##### Summary
Get or set the brush for the foreground of the column headers.

#### ToolbarBackground
```csharp
public Brush ToolbarBackground { get; set; }
```
##### Summary
Get or set the brush for the background of the toolbar near the top of the control.

#### ButtonHighlightBrush
```csharp
public Brush ButtonHighlightBrush { get; set; }
```
##### Summary
Get or set the brush for the buttons on the toolbar when they are highlighted (i.e. mouse over or keyboard focus).

#### ButtonClickBrush
```csharp
public Brush ButtonClickBrush { get; set; }
```
##### Summary
Get or set the brush for the buttons on the toolbar when they are being clicked.

#### ButtonHighlightBorderBrush
```csharp
public Brush ButtonHighlightBorderBrush { get; set; }
```
##### Summary
Get or set the brush for the borders of the buttons on the toolbar, when the buttons are being highlighted or clicked. (The buttons display no border when not focused.)

#### TopPanelBackground
```csharp
public Brush TopPanelBackground { get; set; }
```
##### Summary
Get or set the brush for the background of the top panel of the control (where the name and type are displayed).

#### TopPanelForeground
```csharp
public Brush TopPanelForeground { get; set; }
```
##### Summary
Get or set the brush for the foreground of the top panel of the control (where the name and type are displayed).

#### HeaderDividerBrush
```csharp
public Brush HeaderDividerBrush { get; set; }
```
##### Summary
Get or set the brush for the dividers between the column headers.

### Events
#### PropertyValueChanged
```csharp
public event PropertyValueChangedEventHandler PropertyValueChanged
```
##### Summary
Raised when the value of a property has changed via a property editor. This refers to the properties of the object currently being observed by the PropertyList control.

#### LoadedObjectChanged
```csharp
public event PropertyListObjectEventHandler LoadedObjectChanged
```
##### Summary
Raised when the currently loaded/observed object in the PropertyList control changes.

##### Remarks
This is also raised when the ReloadObject

#### ColorSchemeChanged
```csharp
public event DependencyPropertyChangedEventHandler ColorSchemeChanged
```
##### Summary
Raised when the ColorScheme property is changed.

#### GridlinePropertyChanged
```csharp
internal event EventHandler GridlinePropertyChanged
```

### Delegates
#### PropertyValueChangedEventHandler
```csharp
public delegate void PropertyValueChangedEventHandler(object sender, PropertyValueChangedEventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | sender |   |
| [`PropertyValueChangedEventArgs`](./GeneratedDocs/PropertyList.-PropertyValueChangedEventArgs) | e |   |

#### PropertyListObjectEventHandler
```csharp
public delegate void PropertyListObjectEventHandler(object sender, PropertyListObjectEventArgs e)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | sender |   |
| [`PropertyListObjectEventArgs`](./GeneratedDocs/PropertyList.-PropertyListObjectEventArgs) | e |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
