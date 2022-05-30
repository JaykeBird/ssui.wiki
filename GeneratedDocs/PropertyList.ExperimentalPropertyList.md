ExperimentalPropertyList
========================

```
SolidShineUi.PropertyList.ExperimentalPropertyList
```

Interaction logic for PropertyList.xaml


## Properties

### RegisteredPropertyEditors


Get a list of editors currently registered for each property type.


## Methods

### FilterProperties(System.String)


Change the text used to filter the list of properties. Applying a filter text will hide any properties that don't contain this text (or its type doesn't contain this text).

**Parameter:**
_filter_: 
            The filter text to apply. Use <c>null</c> or an empty string to not apply a filter. Start the string with "@" to only filter by property name (not type).
            

**Parameters:**

_filter_: 
            The filter text to apply. Use <c>null</c> or an empty string to not apply a filter. Start the string with "@" to only filter by property name (not type).
            


### InitializeComponent


InitializeComponent

### RegisterEditor(System.Type,System.Type)


Register an editor for a certain property type. When the control loads an object with a property of this type, the registered editor will be used to view and edit it.

**Parameters:**

_type_: The type to register the _editor_ for.

_editor_: The type of the IPropertyEditor control that will handle viewing and editing _type_.


**Exception:**
_System.ArgumentException_: Thrown if the editor type does not inherit the IPropertyEditor interface.

**Remarks:**
If a different editor is already registered for a certain type, this will replace that registration and the control will use this editor instead.

### UnregisterEditor(System.Type)


Unregister the editor for a certain type.

**Parameter:**
_type_: The property type to unregister the editor of. (For example, enter in <c>typeof(string)</c>, not <c>typeof(StringEditor)</c>).

**Parameters:**

_type_: The property type to unregister the editor of. (For example, enter in <c>typeof(string)</c>, not <c>typeof(StringEditor)</c>).


