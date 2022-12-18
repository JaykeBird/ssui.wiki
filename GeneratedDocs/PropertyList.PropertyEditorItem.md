[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.PropertyEditorItem.md)
 
PropertyEditorItem
==================

```
SolidShineUi.PropertyList.PropertyEditorItem
```

A control hosting a visual representation of an object's property, including the property's name, type, and (where possible) an editor control for editing the property.
For use with the **SolidShineUi.PropertyList.ExperimentalPropertyList**, not generally for use directly by itself.


## Constructors

### PropertyEditorItem


Create a new PropertyEditorItem

## Properties

### DeclaringType


Get or set the type that actually declared the property shown.


### IsInherited


Get or set if this property is an inherited property (i.e. the **SolidShineUi.PropertyList.PropertyEditorItem.DeclaringType** doesn't match the type of the object that is being observed in the parent **SolidShineUi.PropertyList.ExperimentalPropertyList**).


### PropertyEditorControl


Get or set the editor control to use to allow editing the value of this property.


### PropertyInfo


Get or set the PropertyInfo representing the property shown.


### PropertyName


Get or set the name of the property being shown.


### PropertyType


Get or set the type of the property being shown.


### PropertyTypeText


Get or set the type of the property being shown, in a more user-friendly textual format.


### PropertyValue


Get or set the value of the property shown.


## Methods

### ApplyPropertyValue(object)


Set the value of this property, in regards to the target object.

**Parameter:**
_targetObject_: The object to set the value of the property on.

**Exceptions:**

_System.ArgumentNullException_: Thrown if the target object is null.

_System.InvalidOperationException_: Thrown if the PropertyInfo is null. If this is null, a property cannot be set.


### InitializeComponent


InitializeComponent

### LoadProperty(System.Reflection.PropertyInfo, object, SolidShineUi.PropertyList.IPropertyEditor)


Load in a property to show in this PropertyEditorItem, with (if possible) a IPropertyEditor control to allow editing the property value.

**Parameters:**

_property_: The information about this property being shown. This is used to fill most data in this control.

_value_: The value of the property, in regards to the object being observed in the parent **SolidShineUi.PropertyList.ExperimentalPropertyList**.

_editor_: The IPropertyEditor control, if present, that is useable for editing the value of this property.


### UpdateColumnWidths(System.Windows.GridLength, System.Windows.GridLength, System.Windows.GridLength)


Update the widths of the internal columns in this control, to match the widths in some other location.

**Parameters:**

_namesCol_: The width for the Name column.

_typesCol_: The width for the Type column.

_valueCol_: The width for the Value column.


## Events

### PropertyEditorValueChanged


Raised when the value of this property is changed, by use of a **SolidShineUi.PropertyList.PropertyEditorItem.PropertyEditorControl**.


