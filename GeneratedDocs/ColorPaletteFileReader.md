[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ColorPaletteFileReader.md)
 
# ColorPaletteFileReader `class`

## Description
A class containing methods that can be used to load colors from various color palette file formats.

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph SolidShineUi
  SolidShineUi.ColorPaletteFileReader[[ColorPaletteFileReader]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `List`&lt;`Color`&gt; | [`LoadBitmapImagePalette`](#loadbitmapimagepalette)(`string` filename)<br>Loads colors from the palette present in TIFF and GIF image files (.tif;.tiff;.gif). Only the first 256 colors are loaded. |
| `List`&lt;`Color`&gt; | [`LoadGimpPalette`](#loadgimppalette)(`string` filename)<br>Loads colors from a GIMP color palette file (.gpl). |
| `List`&lt;`Color`&gt; | [`LoadJascPalette`](#loadjascpalette)(`string` filename)<br>Loads colors from a color palette file formatted using the JASC format. |
| `List`&lt;`Color`&gt; | [`LoadPaintNetPalette`](#loadpaintnetpalette)(`string` filename)<br>Loads colors from a PAINT.NET or basic HEX color palette file (.txt;.hex). |
| `List`&lt;`Color`&gt; | [`LoadPalFilePalette`](#loadpalfilepalette)(`string` filename)<br>Loads colors from a .pal color palette file. Supports JASC and RIFF file types. |
| `List`&lt;`Color`&gt; | [`LoadPhotoshopPalette`](#loadphotoshoppalette)(`string` filename)<br>Loads colors from a Photoshop color palette file (.aco). Note that Adobe Swatch Exchange files (.ase) are not supported. |
| `List`&lt;`Color`&gt; | [`LoadPowerToysColorList`](#loadpowertoyscolorlist)(`string` filename)<br>Load a color palette from a text file (.txt) that was exported by the Microsoft PowerToys Color Picker tool. |
| `List`&lt;`Color`&gt; | [`LoadRawPalette`](#loadrawpalette)(`string` filename)<br>Loads colors from a color palette file, reading from raw binary bytes. |
| `List`&lt;`Color`&gt; | [`LoadRiffPalette`](#loadriffpalette)(`string` filename)<br>Loads colors from a color palette file formatted using the RIFF format. |

#### Internal Static methods
| Returns | Name |
| --- | --- |
| `Nullable`&lt;`Color`&gt; | [`<LoadPowerToysColorList>g__GetColorFromByColorLine|15_1`](#loadpowertoyscolorlistggetcolorfrombycolorline151)(`string``[]` entries) |
| `List`&lt;`Color`&gt; | [`<LoadPowerToysColorList>g__GetColorsFromByFormatLine|15_0`](#loadpowertoyscolorlistggetcolorsfrombyformatline150)(`string``[]` entries) |
| `string` | [`<LoadPowerToysColorList>g__GetStringInsideParantheses|15_4`](#loadpowertoyscolorlistggetstringinsideparantheses154)(`string` input) |
| `byte` | [`<LoadPowerToysColorList>g__TryParseByte|15_2`](#loadpowertoyscolorlistgtryparsebyte152)(`string` value) |
| `double` | [`<LoadPowerToysColorList>g__TryParseDouble|15_3`](#loadpowertoyscolorlistgtryparsedouble153)(`string` value) |

## Details
### Summary
A class containing methods that can be used to load colors from various color palette file formats.

### Methods
#### LoadPalFilePalette
```csharp
public static List<Color> LoadPalFilePalette(string filename)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filename | The file to load. |

##### Summary
Loads colors from a .pal color palette file. Supports JASC and RIFF file types.

##### Exceptions
| Name | Description |
| --- | --- |
| FormatException | Thrown if the file format doesn't match the JASC or RIFF types. |

#### LoadRiffPalette
```csharp
public static List<Color> LoadRiffPalette(string filename)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filename | The file to load. |

##### Summary
Loads colors from a color palette file formatted using the RIFF format.

##### Exceptions
| Name | Description |
| --- | --- |
| FormatException | Thrown if the file doesn't match the expected format. |

#### LoadJascPalette
```csharp
public static List<Color> LoadJascPalette(string filename)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filename | The file to load. |

##### Summary
Loads colors from a color palette file formatted using the JASC format.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentNullException | Thrown if the file cannot be opened for reading. |
| FormatException | Thrown if the file doesn't match the expected format. |

#### LoadRawPalette
```csharp
public static List<Color> LoadRawPalette(string filename)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filename | The file to load. |

##### Summary
Loads colors from a color palette file, reading from raw binary bytes.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentNullException | Thrown if the file cannot be opened for reading. |
| FormatException | Thrown if the file doesn't match the expected format. |

#### LoadPhotoshopPalette
```csharp
public static List<Color> LoadPhotoshopPalette(string filename)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filename | The file to load. |

##### Summary
Loads colors from a Photoshop color palette file (.aco). Note that Adobe Swatch Exchange files (.ase) are not supported.

##### Exceptions
| Name | Description |
| --- | --- |
| FormatException | Thrown if the file doesn't match the expected format. |

#### LoadPaintNetPalette
```csharp
public static List<Color> LoadPaintNetPalette(string filename)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filename | The file to load. |

##### Summary
Loads colors from a PAINT.NET or basic HEX color palette file (.txt;.hex).

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException | Thrown if the file cannot be opened. |

#### LoadGimpPalette
```csharp
public static List<Color> LoadGimpPalette(string filename)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filename | The file to load. |

##### Summary
Loads colors from a GIMP color palette file (.gpl).

##### Exceptions
| Name | Description |
| --- | --- |
| FormatException | Thrown if the file doesn't match the GIMP file format (the first line must say "gimp palette"). |
| ArgumentException | Thrown if the file cannot be opened. |

#### LoadPowerToysColorList
```csharp
public static List<Color> LoadPowerToysColorList(string filename)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filename | The name of the file to read. |

##### Summary
Load a color palette from a text file (.txt) that was exported by the Microsoft PowerToys Color Picker tool.

##### Remarks
Only the color formats HEX, RGB, and HSV are understood; if an exported file does not contain one of these formats,
            then no colors will be read and empty list will be returned.
            This function will not throw an exception for a file that could not be parsed or if there were no understood formats; if these issues occur,
            then you'll see an empty list returned. A non-empty list will be returned if the file could be parsed and a format understood. 

 This is built to support the files exported by PowerToys version 0.57.

##### Returns
A list of colors, if the formats in the palette could be read. Otherwise, an empty list if there were no compatible formats.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException | Thrown if the file could not be opened for reading. |

#### LoadBitmapImagePalette
```csharp
public static List<Color> LoadBitmapImagePalette(string filename)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | filename | The file to load. |

##### Summary
Loads colors from the palette present in TIFF and GIF image files (.tif;.tiff;.gif). Only the first 256 colors are loaded.

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentException | Thrown if the file cannot be opened. |
| ArgumentNullException | Thrown if a null value is passed in or if the file cannot be opened. |
| UriFormatException | Thrown if the file string does not appear to be a path or URL. |

#### <LoadPowerToysColorList>g__GetColorsFromByFormatLine|15_0
```csharp
internal static List<Color> <LoadPowerToysColorList>g__GetColorsFromByFormatLine|15_0(string[] entries)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string``[]` | entries |   |

#### <LoadPowerToysColorList>g__GetColorFromByColorLine|15_1
```csharp
internal static Nullable<Color> <LoadPowerToysColorList>g__GetColorFromByColorLine|15_1(string[] entries)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string``[]` | entries |   |

#### <LoadPowerToysColorList>g__TryParseByte|15_2
```csharp
internal static byte <LoadPowerToysColorList>g__TryParseByte|15_2(string value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | value |   |

#### <LoadPowerToysColorList>g__TryParseDouble|15_3
```csharp
internal static double <LoadPowerToysColorList>g__TryParseDouble|15_3(string value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | value |   |

#### <LoadPowerToysColorList>g__GetStringInsideParantheses|15_4
```csharp
internal static string <LoadPowerToysColorList>g__GetStringInsideParantheses|15_4(string input)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | input |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
