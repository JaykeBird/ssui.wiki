[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ColorPickerDialog.md)
 
ColorPickerDialog
=================

```
SolidShineUi.ColorPickerDialog
```

A dialog for the user to be able to select a color, either from a preset list, or via sliders, an image source, or from a color palette file.


## Constructors

### ColorPickerDialog


Create a ColorPickerDialog. Please use the constructor with the ColorScheme argument.

### ColorPickerDialog(SolidShineUi.ColorScheme, System.Windows.Media.Color)


Create a ColorPickerDialog.

**Parameters:**

_cs_: The ColorScheme to use with this dialog.

_color_: The Color to preset as the selected color (i.e. as an existing or default value).


### ColorPickerDialog(SolidShineUi.ColorScheme)


Create a ColorPickerDialog.

**Parameter:**
_cs_: The ColorScheme to use with this dialog.

## Properties

### DialogResult


Get or set the result of this dialog when closed. Set to true when the user clicks OK.


### SelectedColor


Get or set the color that is selected in the dialog.


### ShowImageTab


Get or set if the From Image tab is visible in the dialog.


### ShowPaletteFileTab


Get or set if the Palette File tab is visible in the dialog.


### ShowSlidersTab


Get or set if the Sliders tab is visible in the dialog.


### ShowSwatchesTab


Get or set if the Swatches tab is visible in the dialog.


## Methods

### InitializeComponent


InitializeComponent

