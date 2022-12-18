[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.Dialogs.ListEditorDialog.md)
 
ListEditorDialog
================

```
SolidShineUi.PropertyList.Dialogs.ListEditorDialog
```

A dialog for viewing and editing the contents of a list or IEnumerable.


## Constructors

### ListEditorDialog


Create a ListEditorDialog.

## Properties

### Description


Get or set the description text to display at the top of the dialog.
This should describe the collection/list being viewed, and maybe some other general info like the type of the items in the collection and the total count of items.


### EditItemLabel


Get or set the text in the "Edit current item:" label.


### EnumerableWarningDescriptionLabel


Get or set the text in the description of the IEnumerable warning section.


### EnumerableWarningTitleLabel


Get or set the text in the "Full Collection May Not Be Available" label, displayed at the top of the IEnumerable warning section.


### ListOfItemsLabel


Get or set the text in the "List of items:" label.


### LoadCollectionLabel


Get or set the text of the "Load Collection" label.


## Methods

### InitializeComponent


InitializeComponent

### LoadEnumerable(System.Collections.IEnumerable, System.Type, System.Type)


Load in a list or IEnumerable to display in this dialog.

**Parameters:**

_items_: The items to load into the dialog.

_enumerableType_: The type of items being contained in this IEnumerable.

_editor_: The editor type for the type of the items in the IEnumerable, if there is any


## Fields

### baseType

the type of the items contained in the list (i.e. a ```List&lt;string&gt;``` has a baseType ```string```)

### editorType

the type of the IPropertyEditor, if there is one, to use with this list

### parentList

the parent PropertyList control

