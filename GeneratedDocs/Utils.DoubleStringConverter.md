[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/Utils.DoubleStringConverter.md)
 
DoubleStringConverter
=====================

```
SolidShineUi.Utils.DoubleStringConverter
```

Converts a double into a string for display in XAML.


## Methods

### Convert(object, System.Type, object, System.Globalization.CultureInfo)


Convert a double into a string, with rounding possible by setting the _parameter_ value.

**Parameters:**

_value_: The double object to convert

_targetType_: Not used, returned type will always be string

_parameter_: The number of decimals to use (integer)

_culture_: Not used


### ConvertBack(object, System.Type, object, System.Globalization.CultureInfo)


Convert a string back into a double, by parsing the string.

