[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.ExperimentalPropertyList.md)
 
ExperimentalPropertyList
========================

```
SolidShineUi.PropertyList.ExperimentalPropertyList
```

A control that can display the properties and values of a .NET object, with support for live editing of many of them.
(Note that there are missing features and potential bugs.)


## Constructors

### ExperimentalPropertyList


Create a PropertyList.

## Properties

### ColorScheme


Get or set the color scheme to apply to the control. The color scheme can quickly apply a whole visual style to your control.


### ObjectDisplayName


Get or set the string used to name the object being observed. The PropertyList will try to set this automatically via looking at the Name property,
or otherwise you can set a custom name to display.


### RegisteredPropertyEditors


Get a list of editors currently registered for each property type.


**Remarks:**

The key of the dictionary is a property type. The corresponding value is the type of the editor that will handle viewing and editing that type.


### ShowFilterBox


Get or set if the Filter textbox should be visible at the top of the PropertyList control.


### ShowInheritedProperties


Get or set if inherited properties (properties not defined directly in the observed object's type) are visible in the PropertyList.


### ShowReloadButton


Get or set if the Reload button should be visible at the top of the PropertyList control.


### ShowViewMenu


Get or set if the View and Sort menu button should be visible at the top of the PropertyList control.


### SortOption


Get or set how the list of properties are sorted in this PropertyList.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


Apply a color scheme to this control. The color scheme can quickly apply a whole visual style to the control.

**Parameter:**
_cs_: The color scheme to apply.

### Clear


Unload the currently observed object, so that nothing is observed.

**Remarks:**

This clears out the UI and resets internal properties; however, this does not need to be run before loading in another object.


### CreateEditorForType(System.Type)


Create a new IPropertyEditor object appropriate for the passed-in type. This is based upon what types are registered in this PropertyList control.

**Parameter:**
_propType_: The type for which to get a IPropertyEditor for.

### FilterProperties(string)


Change the text used to filter the list of properties. Applying a filter text will hide any properties that don't contain this text (or its type doesn't contain this text).

**Parameter:**
_filter_: 
            The filter text to apply. Use <c>null</c> or an empty string to not apply a filter. Start the string with "@" to only filter by property name only (not name or type).
            

### GetCurrentlyLoadedObject


Get the object that is currently being observed in this PropertyList.

### InitializeComponent


InitializeComponent

### LoadObject(object)


Set the object to observe. All properties of the observed object will be displayed in the ExperimentalPropertyList, alongside the values of these properties.

**Parameter:**
_o_: The object to load and observe.

**Remarks:**

Note that if the object has a property called "Name", that name will be displayed at the top of the ExperimentalPropertyList control.
If this object doesn't have a Name property, or you want to set a different name, please use the **SolidShineUi.PropertyList.ExperimentalPropertyList.ObjectDisplayName** property.


### OnColorSchemeChanged(System.Windows.DependencyObject, System.Windows.DependencyPropertyChangedEventArgs)


Perform an action when the ColorScheme property has changed. Primarily used internally.

**Parameters:**

_d_: The object containing the property that changed.

_e_: Event arguments about the property change.


### RegisterEditor(System.Type, System.Type)


Register an editor for a certain property type. When the control loads an object with a property of this type, the registered editor will be used to view and edit it.

**Parameters:**

_type_: The type to register the _editor_ for.

_editor_: The type of the IPropertyEditor control that will handle viewing and editing _type_.


**Exception:**
_System.ArgumentException_: Thrown if the editor type does not inherit the IPropertyEditor interface.

**Remarks:**
If a different editor is already registered for a certain type, this will replace that registration and the control will use this editor instead.

### ReloadObject


Reload the properties and values from the currently observed object.

### UnregisterEditor(System.Type)


Unregister the editor for a certain type.

**Parameter:**
_type_: The property type to unregister the editor of. (For example, enter in <c>typeof(string)</c>, not <c>typeof(StringEditor)</c>).

## Fields

### NO_NAME


The string "No name", used for objects that don't have a Name property to get a name from.


## Events

### ColorSchemeChanged


Raised when the ColorScheme property is changed.


