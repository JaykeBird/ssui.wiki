[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/PropertyList.Dialogs.RadialGradientEditorDialog.md)
 
RadialGradientEditorDialog
==========================

```
SolidShineUi.PropertyList.Dialogs.RadialGradientEditorDialog
```

A dialog for creating and editing radial gradients, specifically **System.Windows.Media.RadialGradientBrush** objects.


## Constructors

### RadialGradientEditorDialog


Create a LinearGradientEditorDialog.

### RadialGradientEditorDialog(SolidShineUi.ColorScheme, System.Windows.Media.RadialGradientBrush)


Create a LinearGradientEditorDialog, with the color scheme pre-defined and the linear gradient brush preloaded.

### RadialGradientEditorDialog(SolidShineUi.ColorScheme)


Create a LinearGradientEditorDialog, with the color scheme pre-defined.

### RadialGradientEditorDialog(System.Windows.Media.RadialGradientBrush)


Create a LinearGradientEditorDialog, with a linear gradient brush preloaded.

## Properties

### DialogResult

Get or set the result the user selected for this dialog; ```true``` is "OK", ```false``` is "Cancel" or the window was closed without making a choice.

## Methods

### GetGradientBrush


Get a **System.Windows.Media.RadialGradientBrush** based upon the options selected in this dialog.

### InitializeComponent


InitializeComponent

### LoadGradient(System.Windows.Media.RadialGradientBrush)


Load in a **System.Windows.Media.RadialGradientBrush** into this dialog for viewing/editing.

**Parameter:**
_rgb_: The RadialGradientBrush to load in.

