[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/RectConverter.md)
 
RectConverter
=============

```
SolidShineUi.RectConverter
```

A MultiValueConverter that takes 4 values and creates a Rect. This class can be used to get around the fact that a Rect cannot be used for XAML binding.


## Methods

### Convert(System.Object[], System.Type, object, System.Globalization.CultureInfo)


Convert 4 doubles to a Rect structure.

**Parameters:**

_values_: The four doubles to use to measure the Rect's X, Y, Width, and Height values respectively.

_targetType_: Not used, always returns a **System.Windows.Rect**

_parameter_: Not used

_culture_: Not used


### ConvertBack(object, System.Type[], object, System.Globalization.CultureInfo)


Convert a Rect into an array of doubles representing its X, Y, Width, and Height values respectively.

**Exception:**
_System.InvalidCastException_: Thrown if the value passed in is not a Rect structure.

## Fields

### ZERO


A double defined as zero. Can be used if there is a value in your Rect that you do not want to set (via {x:Static} in XAML).


