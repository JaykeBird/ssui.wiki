[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.Dialogs.LinearGradientEditorDialog.md)
 
LinearGradientEditorDialog
==========================

```
SolidShineUi.PropertyList.Dialogs.LinearGradientEditorDialog
```

A dialog for creating and editing linear gradients, specifically **System.Windows.Media.LinearGradientBrush** objects.


## Constructors

### LinearGradientEditorDialog


Create a LinearGradientEditorDialog.

### LinearGradientEditorDialog(SolidShineUi.ColorScheme, System.Windows.Media.LinearGradientBrush)


Create a LinearGradientEditorDialog, with the color scheme pre-defined and the linear gradient brush preloaded.

### LinearGradientEditorDialog(SolidShineUi.ColorScheme)


Create a LinearGradientEditorDialog, with the color scheme pre-defined.

### LinearGradientEditorDialog(System.Windows.Media.LinearGradientBrush)


Create a LinearGradientEditorDialog, with a linear gradient brush preloaded.

## Properties

### DialogResult

Get or set the result the user selected for this dialog; ```true``` is "OK", ```false``` is "Cancel" or the window was closed without making a choice.

## Methods

### GetGradientBrush


Get a **System.Windows.Media.LinearGradientBrush** based upon the options selected in this dialog.

### InitializeComponent


InitializeComponent

### LoadGradient(System.Windows.Media.LinearGradientBrush)


Load in a **System.Windows.Media.LinearGradientBrush** into this dialog for viewing/editing.

**Parameter:**
_lgb_: The LinearGradientBrush to load in.

