Solid Shine UI includes a number of various WPF value converters that can be used in any WPF app, even if you don't use any of the controls or other features included in the library. (Or, alternatively, if there's just a value converter or two that you need, you could also just copy that converter's code into your own project; this is totally fine, although I would appreciate a credit/mention!)

> [!NOTE]
> 
> If you're not familiar with WPF value converters, see Microsoft's documentation on [IValueConverter](https://learn.microsoft.com/en-us/dotnet/api/system.windows.data.ivalueconverter) and [WPF Data Binding](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/data-binding-overview).

For Solid Shine UI 1.9.10 (and below), these converters are in either the `SolidShineUi` or `SolidShineUi.Utils` namespace.  
Starting with version 2.0, these have all been moved and are now found in the `SolidShineUi.Converters` namespace for convenience and ease of discoverability.

For me, these converters are primarily used in order to perform calculations or selectively apply or discard values when updating a property via a binding - mainly within control templates. This allows me to avoid having to create special logic for these properties in my controls, and instead just automatically do it via XAML. Many of these can have uses outside of such a scenario too, so feel free to use these where you may find a use!

To describe the converters added in this library, here's a basic list/table, and then we'll further describe each one afterwards.

| Name                            | Function                                                                                              |
| ------------------------------- | ----------------------------------------------------------------------------------------------------- |
| ColorToBrushConverter           | Creates a SolidColorBrush based upon a Color object.                                                  |
| CornerRadiusModifierConverter   | Adds two CornerRadius values together, or adds a uniform double to all corners.                       |
| DebugOutputValueConverter       | Does not actually do any converting; instead, the passed through value is printed out to the console. |
| DelimitedStringToListConverter  | Converts a string with comma-separated values (or other delimiter) to a list of strings.              |
| DoubleStringConverter           | Converts a double to a string, rounding the output to a set max number of digits.                     |
| FilePathToIconConverter         | Provides an icon BitmapSource for a file if a file path is passed in.                                 |
| FilePathToNameConverter         | Provides just the name portion for a file if a file path is passed in.                                |
| FontWeightStringConverter       | Converts certain OpenType weight values to a corresponding English string.                            |
| FontWeightValueConverter        | Converts an integer to the corresponding OpenType weight value.                                       |
| IconSizeConverter               | Returns an icon of a specified size from an ICO file/resource.                                        |
| MultiplierConverter             | Multiplies a double by a specified value.                                                             |
| ThicknessMultiplierConverter    | Multiplies all values of a Thickness by a specified value.                                            |
| CornerRadiusMultiplierConverter | Multiplies all values of a CornerRadius by a specified value.                                         |
| PointMultiplierConverter        | Multiplies all values of a Point by a specified value.                                                |
| PartialCornerRadiusConverter    | Selects only some values of a CornerRadius to pass through.                                           |
| PartialThicknessConverter       | Selects only some values of a Thickness to pass through.                                              |
| RectConverter                   | Creates a Rect by inputting 4 doubles.                                                                |

## ColorToBrushConverter

*   **Valid input types:** Color
*   **Output type:** SolidColorBrush
*   **Valid parameter types:** No parameter needed
*   **Supports convert back:** Yes

Pretty basic and straightforward converter, to the point that Microsoft themselves use their own version of this as an example for demonstrating how to create a value converter. This simply allows creating a Brush from a Color object, by creating a SolidColorBrush and providing the inputted Color in the constructor.

## CornerRadiusModifierConverter

*   **Valid input types:** CornerRadius, double
*   **Output type:** CornerRadius
*   **Valid parameter types:** CornerRadius, double
*   **Supports convert back:** No

This allows adding in two CornerRadius values, or adding a double value to an existing CornerRadius (e.g., to increase the radius of all corners by a value).

For example, when updating a bound CornerRadius property but you want to increase each corner's radius by 0.5, you can use this converter, and set the parameter to be the double 0.5. Inputting a CornerRadius value as the parameter works too, in case you only want to modify or increase certain corners' values and leave others be (in which case, for the parameter CornerRadius, set that corner to 0).

## DebugOutputValueConverter

*   **Valid input types:** Any
*   **Output type:** Any
*   **Valid parameter types:** string, IValueConverter, or none (no parameter needed)
*   **Supports convert back:** Yes

This is less an actual "converter" and more of a debugging tool.

I was having difficulties at points in making sure the template bindings I have were working, so this converter allowed me to print out the values of properties as they were updated.

Printing out is done by using Debug.WriteLine, which should then appear in your debugger's Output pane/stream. If you don't have a debugger attached, this ultimately doesn't do anything, but it may still be good to remove this for any release builds to avoid wasting the (small) amount of time processing this converter, and potentially leaking internal code/info if someone does attach a debugger.

If a parameter is provided and that parameter is an IValueConverter, that converter is then called and its Convert or ConvertBack function is run after the inputted value is printed out. This allows you to still perform an actual conversion if needed, although in this case you won't be able to provide a parameter to this converter.

If a parameter is provided and that parameter is a string, that string value is prepended to the printed out value - this can be helpful to identify the particular property if you're using this converter in multiple places. If there is a parameter that is any other type, that parameter's ToString method is called and it is then treated as a string as described here.

## DelimitedStringToListConverter

*   **Valid input types:** string
*   **Output type:** List<string>
*   **Valid parameter types:** char, string, or none (no parameter needed)
*   **Supports convert back:** Yes

> [!WARNING] 
> This converter was added in SolidShineUi 2.0.2. This is not present in earlier versions of the library.

This converter can take a string of comma-separated values (such as `apple,banana,orange`) and convert it into a List (`["apple", "banana", "orange"]`). This includes supporting quotes for values that contain a comma (such as `apple,"orange, mandarin",banana`). (If a value is in quotes and needs a quotation mark inside it, use double quotes to escape. E.g., `"orange, mandarin (""mandarin"")",apple` changes to `["orange, mandarin (\"mandarin\")", "apple"]`.)

This is handled using the CsvLineHelper class that was added in SolidShineUi 2.0.2. Conversion is done with the `CsvLineToArray` function, and converting back is done with the `ArrayToCsvLine` function.

The delimiter between values is a comma (`,`) by default, but can be changed if a parameter is passed in with a different delimiter character. For example, passing in `';'` as the parameter allows the string `apple;banana;orange` to be parsed as values. If the parameter passed in is a string, then the first character of that string is used as the delimiter.

If the input value is an empty or null string, then the conversion fails.

## DoubleStringConverter

*   **Valid input types:** double
*   **Output type:** string
*   **Valid parameter types:** int, or none (no parameter needed)
*   **Supports convert back:** Yes

On the surface, having a converter that converts a double to a string seems unnecessary since in many cases, the double's string representation is automatically used where needed in WPF/XAML. However, the primary feature of this converter is providing the ability to round the double to a certain digit before outputting it as a string. This is useful for, say, a text block displaying the status/updates of a number that has a lot of fractional digits, and you only want/need the first 3 digits.

If no parameter is provided, the converter just simply uses the input double's ToString method and outputs that result. If a parameter of an int is provided, then the rounding is performed before using the rounded double's ToString method.

For example, providing an int parameter of "2" will convert the double 2.1345 to "2.13". Providing an int parameter of 0 will remove all of the fractional digits, changing 2.1345 to be just "2".

## FilePathToIconConverter

*   **Valid input types:** string, IEnumerable<string>
*   **Output type:** BitmapSource
*   **Valid parameter types:** No parameter needed
*   **Supports convert back:** No

If the input string is a Windows file path, this converter will attempt to use a Windows API to get the system's icon for that file type. This can be useful when you have a file path and want to display an icon to go alongside it. If the string isn't a valid file path, then a null image source is returned.

If an IEnumerable (e.g., a list) of strings is supplied, only the first string on the list/enumerable is looked at, and that icon is gotten.

## FilePathToNameConverter

*   **Valid input types:** string, IEnumerable<string>
*   **Output type:** string
*   **Valid parameter types:** No parameter needed
*   **Supports convert back:** No

If the input string is a file path, this converter will grab the filename for the path provided; this is the name as the file appears within the folder itself, not including any of the parent directories. For example, "C:/folder/myfile.txt" will just return "myfile.txt". This is done using the [Path.GetFileName](https://learn.microsoft.com/en-us/dotnet/api/system.io.path.getfilename) method.

If an IEnumerable (e.g., a list) of strings is supplied, only the first string on the list/enumerable is looked at, and that name is returned.

## FontWeightStringConverter

*   **Valid input types:** int, FontWeight
*   **Output type:** string
*   **Valid parameter types:** No parameter needed
*   **Supports convert back:** Yes

This converter provides a corresponding English string for certain FontWeight values, based upon the values in WPF's [FontWeights](https://learn.microsoft.com/en-us/dotnet/api/system.windows.fontweights) class. For example, `400` will return the string "Normal" and `700` will return the string "Bold". If a value doesn't have a corresponding value in FontWeights, then the string "(no name)" is returned.

For converting back, the valid string (not case sensitive) needs to be entered and the corresponding FontWeight is returned. If the inputted string isn't a valid string, then the conversion fails.

Corresponding strings and values:

| Value | String     |
| ----- | ---------- |
| 100   | Thin       |
| 200   | ExtraLight |
| 300   | Light      |
| 400   | Normal     |
| 500   | Medium     |
| 600   | SemiBold   |
| 700   | Bold       |
| 800   | ExtraBold  |
| 900   | Black      |
| 950   | ExtraBlack |

(Some more values are also present in FontWeights, such as "Regular" or "Heavy", but they correspond to one of the existing integers above. The above values are what is returned by this converter, but the other values are supported for converting back.)

## FontWeightValueConverter

*   **Valid input types:** int
*   **Output type:** FontWeight
*   **Valid parameter types:** No parameter needed
*   **Supports convert back:** Yes

This is a simple converter that will take an integer value, and return the FontWeight by using the method [FontWeight.FromOpenTypeWeight](https://learn.microsoft.com/en-us/dotnet/api/system.windows.fontweight.fromopentypeweight). Use the table above for FontWeightStringConverter for some common values. The inputted values should be between (or including) 1 and 999.

Most fonts will only support some of the common values (typically "Normal" and "Bold", and occasionally "Light" and "Black"), and any other numbers will simply be interpreted as one of the values the font does support. However, some newer fonts do support all valid OpenType weight values, and scale the weights/thicknesses of their letters accordingly.

## IconSizeConverter

*   **Valid input types:** BitmapFrame, BitmapImage, string
*   **Output type:** BitmapFrame
*   **Valid parameter types:** int
*   **Supports convert back:** No

This converter will return a particular icon out of an ICO file that contains multiple icons at various sizes. The inputted string value should be from an ICO file that is an actual physical file, or is a URI resource (such as a http URL or pack URL) that can be located via the [BitmapDecoder.Create](https://learn.microsoft.com/en-us/dotnet/api/system.windows.media.imaging.bitmapdecoder.create#system-windows-media-imaging-bitmapdecoder-create(system-uri-system-windows-media-imaging-bitmapcreateoptions-system-windows-media-imaging-bitmapcacheoption)) method. A BitmapFrame or BitmapImage is supported as the source URI can be located from there. ICO file data from a stream or a byte array/span is not supported.

The parameter should be an int indicating the size of the icon to return. For example, the value `32` will have the converter return a 32x32 icon from the ICO file; the value `256` will have the converter return a 256x256 icon from the ICO file. If there is not an icon of the specified size, the next size that is smaller than the input is returned (for example, if an ICO file has a 16x16, 32x32, and 64x64 icon, the parameter value of `48` will return the 32x32 icon). If the parameter value is `0` or below, or cannot be parsed as an int, then the smallest available size is found and returned. If there are multiple icons within the ICO file that are the same size, it will return the first one that is found by the list of frames in the BitmapDecoder.

This is primarily used within Solid Shine UI to display a 16x16 icon in the top-left corner of a FlatWindow, as WPF itself may sometimes select the wrong size icon to display if left to decide by itself.

## MultiplierConverter

*   **Valid input types:** double, IConvertible, string
*   **Output type:** double
*   **Valid parameter types:** double, IConvertible, string
*   **Supports convert back:** Yes

This converter is pretty straightforward based upon the name: it will multiply a double by the value specified in the parameter. So if the value `8` is put in and the parameter is set to `6`, then the returned value will be `48`.

If the inputted value or parameter is a string or an IConvertible object, it will be attempted to be parsed as or converted to a double. If it cannot be parsed or converted, then the conversion fails. Thus, this converter also has the functionality of being able to provide parsing or converting values into a double if needed, and the parameter can be set to `1` to not multiply it.

Converting back is supported by dividing the value by the parameter value rather than multiplying.

## ThicknessMultiplierConverter

*   **Valid input types:** Thickness, double, IConvertible, string
*   **Output type:** Thickness
*   **Valid parameter types:** double, IConvertible, string
*   **Supports convert back:** Yes

This converter is pretty straightforward based upon the name: it will multiply all values of a Thickness by the value specified in the parameter. So if the parameter is set to `4`, a Thickness of `(2, 2, 2, 2)` will return `(8, 8, 8, 8)`, and a Thickness of `(3, 1, 4, 2)` will return `(12, 4, 16, 8)`.

If the inputted value is a double, then a uniform Thickness will be created and multiplied (e.g., the value `2` will create a Thickness of `(2, 2, 2, 2)`, which will then be multiplied). If the inputted value is a string or an IConvertible object, it will be attempted to be parsed as or converted to a double and then a uniform Thickness created. Thus, this converter also has the functionality of being able to provide parsing or converting values into a Thickness if needed, and the parameter can be set to `1` to not multiply it.

If the parameter is a string or an IConvertible object, it will be attempted to be parsed as or converted to a double. If either the input or the parameter cannot be parsed or converted, then the conversion fails.

Converting back is supported by dividing the values by the parameter value rather than multiplying.

## CornerRadiusMultiplierConverter

*   **Valid input types:** CornerRadius, double, IConvertible, string
*   **Output type:** CornerRadius
*   **Valid parameter types:** double, IConvertible, string
*   **Supports convert back:** Yes

This converter is pretty straightforward based upon the name: it will multiply all values of a CornerRadius by the value specified in the parameter. So if the parameter is set to `4`, a CornerRadius of `(2, 2, 2, 2)` will return `(8, 8, 8, 8)`, and a CornerRadius of `(3, 1, 4, 2)` will return `(12, 4, 16, 8)`.

If the inputted value is a double, then a uniform CornerRadius will be created and multiplied (e.g., the value `2` will create a CornerRadius of `(2, 2, 2, 2)`, wwhich will then be multiplied). If the inputted value is a string or an IConvertible object, it will be attempted to be parsed as or converted to a double and then a uniform CornerRadius created. Thus, this converter also has the functionality of being able to provide parsing or converting values into a CornerRadius if needed, and the parameter can be set to `1` to not multiply it.

If the parameter is a string or an IConvertible object, it will be attempted to be parsed as or converted to a double. If either the input or the parameter cannot be parsed or converted, then the conversion fails.

Converting back is supported by dividing the values by the parameter value rather than multiplying.

## PointMultiplierConverter

*   **Valid input types:** Point, double, IConvertible, string
*   **Output type:** Point
*   **Valid parameter types:** double, IConvertible, string
*   **Supports convert back:** Yes

This converter is pretty straightforward based upon the name: it will multiply all values of a Point by the value specified in the parameter. So if the parameter is set to `4`, a Point of `(2, 2)` will return `(8, 8)`, and a Point of `(3, 4)` will return `(12, 16)`.

If the inputted value is a double, then a uniform Point will be created and multiplied (e.g., the value `2` will create a Point of `(2, 2)`, which will then be multiplied). If the inputted value is a string or an IConvertible object, it will be attempted to be parsed as or converted to a double and then a uniform Point created. Thus, this converter also has the functionality of being able to provide parsing or converting values into a Point if needed, and the parameter can be set to `1` to not multiply it.

If the parameter is a string or an IConvertible object, it will be attempted to be parsed as or converted to a double. If either the input or the parameter cannot be parsed or converted, then the conversion fails.

Converting back is supported by dividing the values by the parameter value rather than multiplying.

## PartialCornerRadiusConverter

*   **Valid input types:** CornerRadius, double, IConvertible
*   **Output type:** CornerRadius
*   **Valid parameter types:** string, byte
*   **Supports convert back:** No

This converter allows you to select certain values of a CornerRadius to pass through in the returned CornerRadius object, and leave the others set to 0. For example, if you input a CornerRadius of `(2, 2, 2, 2)` and you only want the BottomRight and TopRight values to be passed through (and the others set to 0), this converter can change those particular values to 0 and return `(0, 2, 2, 0)`.

To specify which values should be passed through, a string or byte specifying the particular values need to be provided as a parameter. It's recommended to put together a string (by combining the strings "TL", "TR", "BL", and "BR" into a string, such as "BR,TR") or to use the PartialValueHelper helper class to create the correct string or byte. If a string or byte is passed in that wasn't parseable, then a CornerRadius of `(0, 0, 0, 0)` is returned.

If the input is a double or an IConvertible object that can be converted to a double, then a CornerRadius is created where the specified values are set to that double and the others are set to `0`.

This is recommended if you have a CornerRadius value that you want to use across your interface, but for particular controls, you only want some of the corners to be rounded and others to remain square.

> [!WARNING] 
> Support for an IConvertible as an input is added in Solid Shine UI 2.0. Previous versions with this converter still support a double being inputted.

## PartialThicknessConverter

*   **Valid input types:** Thickness, double, IConvertible
*   **Output type:** Thickness
*   **Valid parameter types:** string, byte
*   **Supports convert back:** No

This converter allows you to select certain values of a Thickness to pass through in the returned Thickness object, and leave the others at 0. For example, if you input a Thickness of `(2, 2, 2, 2)` and you only want the Bottom and Right values to be passed through (and the others set to 0), this converter can change those particular values to 0 and return `(0, 0, 2, 2)`.

To specify which values should be passed through, a string or byte specifying the particular values need to be provided as a parameter. It's recommended to put together a string (by combining the chars "`T`", "`R`", "`L`", and "`B`" into a string, such as "B,R") or to use the PartialValueHelper helper class to create the correct string or byte. If a string or byte is passed in that wasn't parseable, then a Thickness of `(0, 0, 0, 0)` is returned.

If the input is a double or an IConvertible object that can be converted to a double, then a Thickness is created where the specified values are set to that double and the others are set to `0`.

This is recommended if you have a Thickness you need to apply to a control, but you need to leave particular sides as 0.

> [!WARNING] 
> Support for an IConvertible as an input is added in Solid Shine UI 2.0. Previous versions with this converter still support a double being inputted.

## RectConverter

*   **Valid input types:** Array of 4 doubles
*   **Output type:** Rect
*   **Valid parameter types:** No parameter needed
*   **Supports convert back:** Yes

This is a multi-value converter to use with a MultiBinding.

By default, a Rect or its values cannot be used for binding with WPF, so this operates as a workaround. A Rect object is created by inputting 4 doubles representing the X, Y, Width, and Height values respectively.

The X and Y values correspond to the X and Y coordinates of the Rect's top-left corner. A static value of Zero is also provided as part of this converter in case that is needed (for example, to set the top-left corner to `(0, 0)`).

Example:

```xaml
    <MultiBinding Converter="{StaticResource RectConverter}" >
        <Binding Source="{x:Static ssui:RectConverter.ZERO}" /> <!-- top-left corner's X coordinate -->
        <Binding Source="{x:Static ssui:RectConverter.ZERO}" /> <!-- top-left corner's Y coordinate -->
        <Binding ElementName="parentControl" Path="ActualWidth" />
        <Binding ElementName="parentControl" Path="ActualHeight" />
    </MultiBinding>
```