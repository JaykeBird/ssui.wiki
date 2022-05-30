ColorPaletteFileReader
======================

```
SolidShineUi.ColorPaletteFileReader
```

A class containing methods that can be used to load colors from various color palette file formats.


## Methods

### LoadPalFilePalette(System.String)


Loads colors from a .pal color palette file. Supports JASC and RIFF file types.

**Parameters:**
_filename_: The file to load.


**Exceptions:**
_System.FormatException_: Thrown if the file format doesn't match the JASC or RIFF types.

### LoadRiffPalette(System.String)


Loads colors from a color palette file formatted using the RIFF format.

**Parameters:**
_filename_: The file to load.


**Exceptions:**
_System.FormatException_: Thrown if the file doesn't match the expected format.

### LoadJascPalette(System.String)


Loads colors from a color palette file formatted using the JASC format.

**Parameters:**
_filename_: The file to load.


**Exceptions:**
_System.ArgumentNullException_: Thrown if the file cannot be opened for reading.
_System.FormatException_: Thrown if the file doesn't match the expected format.

### LoadRawPalette(System.String)


Loads colors from a color palette file, reading from raw binary bytes.

**Parameters:**
_filename_: The file to load.


**Exceptions:**
_System.ArgumentNullException_: Thrown if the file cannot be opened for reading.
_System.FormatException_: Thrown if the file doesn't match the expected format.

### ReadInt16(System.IO.Stream)


Reads a 16bit unsigned integer in big-endian format.

**Parameters:**
_stream_: The stream to read the data from.


### ReadInt32(System.IO.Stream)


Reads a 32bit unsigned integer in big-endian format.

**Parameters:**
_stream_: The stream to read the data from.


### LoadPhotoshopPalette(System.String)


Loads colors from a Photoshop color palette file (.aco). Note that Adobe Swatch Exchange files (.ase) are not supported.

**Parameters:**
_filename_: The file to load.


**Exceptions:**
_System.FormatException_: Thrown if the file doesn't match the expected format.

### ReadString(System.IO.Stream,System.Int32)


Reads a unicode string of the specified length.

**Parameters:**
_stream_: The stream to read the data from.

_length_: The number of characters in the string.


### LoadPaintNetPalette(System.String)


Loads colors from a PAINT.NET or basic HEX color palette file (.txt;.hex).

**Parameters:**
_filename_: The file to load.


**Exceptions:**
_System.ArgumentException_: Thrown if the file cannot be opened.

### LoadGimpPalette(System.String)


Loads colors from a GIMP color palette file (.gpl).

**Parameters:**
_filename_: The file to load.


**Exceptions:**
_System.FormatException_: Thrown if the file doesn't match the GIMP file format (the first line must say "gimp palette").
_System.ArgumentException_: Thrown if the file cannot be opened.

### LoadPowerToysColorList(System.String)


Load a color palette from a text file (.txt) that was exported by the Microsoft PowerToys Color Picker tool.

**Parameters:**
_filename_: The name of the file to read.


**Exceptions:**
_System.ArgumentException_: Thrown if the file could not be opened for reading.

**Remarks:**

Only the color formats HEX, RGB, and HSV are understood; if an exported file does not contain one of these formats,
then no colors will be read and empty list will be returned.
This function will not throw an exception for a file that could not be parsed or if there were no understood formats; if these issues occur,
then you'll see an empty list returned. A non-empty list will be returned if the file could be parsed and a format understood.
<para></para>
This is built to support the files exported by PowerToys version 0.57.


### LoadBitmapImagePalette(System.String)


Loads colors from the palette present in TIFF and GIF image files (.tif;.tiff;.gif). Only the first 256 colors are loaded.

**Parameters:**
_filename_: The file to load.


**Exceptions:**
_System.ArgumentException_: Thrown if the file cannot be opened.
_System.ArgumentNullException_: Thrown if a null value is passed in or if the file cannot be opened.
_System.UriFormatException_: Thrown if the file string does not appear to be a path or URL.

