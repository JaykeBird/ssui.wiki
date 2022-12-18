[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.IPropertyEditor.md)
 
IPropertyEditor
===============

```
SolidShineUi.PropertyList.IPropertyEditor
```

Represents the common interface that all property editor controls inherit from, to provide methods in regards to loading, editing, and setting properties.
Classes that implement this interface should inherit from **System.Windows.Controls.Control** or **System.Windows.Controls.UserControl**.


## Properties

### ColorScheme


Set the ColorScheme, to set the visual appearance of the control.


**Remarks:**

This is a setter-only property in the interface as a getter is never needed. Implementers can add a getter for this property if needed.


### EditorAllowsModifying


Get whether this editor control actually has the capability to edit the value of a property, not just viewing it.


### IsPropertyWritable


Get or set if the property being loaded can actually be edited (writeable).


### ParentPropertyList


Set the parent PropertyList control for this IPropertyEditor. This allows the IPropertyEditor to connect to the PropertyList directly, to get info or set certain values.


### ValidTypes


Get a list of all valid types that this editor supports editing.


## Methods

### GetFrameworkElement


Get the FrameworkElement for this IPropertyEditor control.

**Remarks:**

This is present due to how the WPF architecture was designed, and limitations with C# itself.
Please simply return ```this``` in your code when implementing this interface.


### GetValue


Get the value of the property, as set in this editor control.

### LoadValue(object, System.Type)


Load in the value of a property.

**Parameters:**

_value_: The value to load.

_type_: The type of the property; this may not exactly match the type of the value itself, but the value's type will always implement this type.


## Events

### ValueChanged


Raised when the value is changed, by changing the data in this editor control.
Handlers should then call **SolidShineUi.PropertyList.IPropertyEditor.GetValue** to then get the value to set the underlying property to.


