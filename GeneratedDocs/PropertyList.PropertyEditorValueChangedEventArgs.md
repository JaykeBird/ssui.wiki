[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.PropertyEditorValueChangedEventArgs.md)
 
PropertyEditorValueChangedEventArgs
===================================

```
SolidShineUi.PropertyList.PropertyEditorValueChangedEventArgs
```

The event arguments for the PropertyEditorValueChanged event, which takes place when the value of a property is changed using a property editor control.


## Constructors

### PropertyEditorValueChangedEventArgs(object, object, string, System.Reflection.PropertyInfo)


Create a PropertyEditorValueChangedEventArgs.

**Parameters:**

_oldValue_: The old value of the property being changed.

_newValue_: The new value of the property being changed.

_propertyName_: The name of the property being changed.

_propertyInfo_: The PropertyInfo representing the property being changed.


## Properties

### ChangeFailed


Get or set if the change to the property's value has failed. In cases where an exception occurred while attempting to set the value or something else unexpected happened and
the new value could not be set, then set this value to ```true``` and then set the **SolidShineUi.PropertyList.PropertyEditorValueChangedEventArgs.FailedChangePropertyValue** to what the updated value actually is.


### FailedChangePropertyValue


Get or set what the value of the property is after a failure to change the property to the new value above.


### NewValue


Get the new value to apply to this property.


### OldValue


Get the old value of the property. Note that this may not always be set.


### PropertyInfo


Get the PropertyInfo representing the property being changed.


### PropertyName


Get the name of the property being changed.


