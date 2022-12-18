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

### CancelButtonLabel


Get or set the label to display on the "Invert" button in the Sliders tab; clicking this button inverts the current color. Default is "Invert".


### CurrentColorLabel


Get or set the label to display next to the current/preset color (as in, the color that the dialog was loaded with). Default is "Current Color:".


### DialogResult


Get or set the result of this dialog when closed. Set to true when the user clicks OK.


### ImageTabTitle


Get or set the title of the From Image tab. Default is "From Image".


### InvertButtonLabel


Get or set the label to display on the "Invert" button in the Sliders tab; clicking this button inverts the current color. Default is "Invert".


### OkButtonLabel


Get or set the label to display on the "Invert" button in the Sliders tab; clicking this button inverts the current color. Default is "Invert".


### PaletteFileTabTitle


Get or set the title of the Palette File tab. Default is "Palette File".


### SelectedColor


Get or set the color that is selected in the dialog.


### SelectedColorLabel


Get or set the label to display next to the currently selected color. Default is "Selected Color:".


### ShowImageTab


Get or set if the From Image tab is visible in the dialog.


### ShowPaletteFileTab


Get or set if the Palette File tab is visible in the dialog.


### ShowSlidersTab


Get or set if the Sliders tab is visible in the dialog.


### ShowSwatchesTab


Get or set if the Swatches tab is visible in the dialog.


### ShowTransparencyControls


Get or set if transparency controls should be shown in the dialog. If true, then the user will be able to select and change the transparency (alpha) value of the selected color.


### SlidersTabTitle


Get or set the title of the Sliders tab. Default is "Sliders".


### SwatchesResetTransparency


Get or set if clicking on a swatch in the Swatches tab resets the transparency (alpha) value to 255, or totally opaque. If not, the transparency value remains unchanged.


### SwatchesTabTitle


Get or set the title of the Swatches tab. Default is "Swatches".


### TransparencyLabel


Get or set the label to display next to the Transparency slider. Default is "Transparency:".


## Methods

### InitializeComponent


InitializeComponent

## Fields

### ShowTransparencyControlsProperty


A dependency property object backing the related property. See the property itself for more details.


### SwatchesResetTransparencyProperty


A dependency property object backing the related property. See the property itself for more details.


### TransparencyLabelProperty


A dependency property object backing the related property. See the property itself for more details.


### SelectedColorLabelProperty


A dependency property object backing the related property. See the property itself for more details.


### CurrentColorLabelProperty


A dependency property object backing the related property. See the property itself for more details.


