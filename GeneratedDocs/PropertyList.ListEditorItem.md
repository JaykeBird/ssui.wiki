[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.ListEditorItem.md)
 
ListEditorItem
==============

```
SolidShineUi.PropertyList.ListEditorItem
```

An entry in a list or collection, for display in the **SolidShineUi.PropertyList.Dialogs.ListEditorDialog**, and use in a **SolidShineUi.SelectPanel**.


## Constructors

### ListEditorItem


Create a ListEditorItem.

## Properties

### ItemIndex


Get or set the index of this item in the larger collection or list.


### ItemValue


Get or set the value of the property shown.


### PropertyEditorControl


Get or set the editor control to use to allow editing the value of this property.


### VisibleControls


Get or set the controls that visible for this ListEditorItem.


**Remarks:**

"None" should be used for a basic IEnumerable type, "RemoveOnly" should be used for an ICollection type, and "All" should be used for an IList type.


## Methods

### ApplyColorScheme(SolidShineUi.ColorScheme)


When overridden by a derived class, this method is automatically called each time the color scheme is updated by the parent SelectPanel. Use this to update child controls.

**Parameter:**
_cs_: The new color scheme.

### InitializeComponent


InitializeComponent

### LoadItem(object, System.Type, SolidShineUi.PropertyList.IPropertyEditor)


Load in a property to show in this PropertyEditorItem, with (if possible) a IPropertyEditor control to allow editing the property value.

**Parameters:**

_value_: The value of the property, in regards to the object being observed in the parent **SolidShineUi.PropertyList.ExperimentalPropertyList**.

_type_: The type of the item being passed in.

_editor_: The IPropertyEditor control, if present, that is useable for editing the value of this property.


## Events

### VisibleControlsChanged


Raised when the VisibleControls property is changed.


### PropertyEditorValueChanged


Raised when the value of this property is changed, by use of a **SolidShineUi.PropertyList.ListEditorItem.PropertyEditorControl**.


### RequestRemove


Raised when the Remove button is clicked, indicating the user wants to remove this item from the list.


### RequestMoveUp


Raised when the Move Up button is clicked, indicating the user wants to move this item up in the list.


### RequestMoveDown


Raised when the Move Down button is clicked, indicating the user wants to move this item down in the list.


