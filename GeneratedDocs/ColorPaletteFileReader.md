[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/ColorPaletteFileReader.md)
 
ColorPaletteFileReader
======================

```
SolidShineUi.ColorPaletteFileReader
```

A class containing methods that can be used to load colors from various color palette file formats.


## Methods

### LoadBitmapImagePalette(string)


Loads colors from the palette present in TIFF and GIF image files (.tif;.tiff;.gif). Only the first 256 colors are loaded.

**Parameter:**
_filename_: The file to load.

**Exceptions:**

_System.ArgumentException_: Thrown if the file cannot be opened.

_System.ArgumentNullException_: Thrown if a null value is passed in or if the file cannot be opened.

_System.UriFormatException_: Thrown if the file string does not appear to be a path or URL.


### LoadGimpPalette(string)


Loads colors from a GIMP color palette file (.gpl).

**Parameter:**
_filename_: The file to load.

**Exceptions:**

_System.FormatException_: Thrown if the file doesn't match the GIMP file format (the first line must say "gimp palette").

_System.ArgumentException_: Thrown if the file cannot be opened.


### LoadJascPalette(string)


Loads colors from a color palette file formatted using the JASC format.

**Parameter:**
_filename_: The file to load.

**Exceptions:**

_System.ArgumentNullException_: Thrown if the file cannot be opened for reading.

_System.FormatException_: Thrown if the file doesn't match the expected format.


### LoadPaintNetPalette(string)


Loads colors from a PAINT.NET or basic HEX color palette file (.txt;.hex).

**Parameter:**
_filename_: The file to load.

**Exception:**
_System.ArgumentException_: Thrown if the file cannot be opened.

### LoadPalFilePalette(string)


Loads colors from a .pal color palette file. Supports JASC and RIFF file types.

**Parameter:**
_filename_: The file to load.

**Exception:**
_System.FormatException_: Thrown if the file format doesn't match the JASC or RIFF types.

### LoadPhotoshopPalette(string)


Loads colors from a Photoshop color palette file (.aco). Note that Adobe Swatch Exchange files (.ase) are not supported.

**Parameter:**
_filename_: The file to load.

**Exception:**
_System.FormatException_: Thrown if the file doesn't match the expected format.

### LoadPowerToysColorList(string)


Load a color palette from a text file (.txt) that was exported by the Microsoft PowerToys Color Picker tool.

**Parameter:**
_filename_: The name of the file to read.

**Exception:**
_System.ArgumentException_: Thrown if the file could not be opened for reading.

**Remarks:**

Only the color formats HEX, RGB, and HSV are understood; if an exported file does not contain one of these formats,
then no colors will be read and empty list will be returned.
This function will not throw an exception for a file that could not be parsed or if there were no understood formats; if these issues occur,
then you'll see an empty list returned. A non-empty list will be returned if the file could be parsed and a format understood.
<para></para>
This is built to support the files exported by PowerToys version 0.57.


### LoadRawPalette(string)


Loads colors from a color palette file, reading from raw binary bytes.

**Parameter:**
_filename_: The file to load.

**Exceptions:**

_System.ArgumentNullException_: Thrown if the file cannot be opened for reading.

_System.FormatException_: Thrown if the file doesn't match the expected format.


### LoadRiffPalette(string)


Loads colors from a color palette file formatted using the RIFF format.

**Parameter:**
_filename_: The file to load.

**Exception:**
_System.FormatException_: Thrown if the file doesn't match the expected format.

### ReadInt16(System.IO.Stream)


Reads a 16bit unsigned integer in big-endian format.

**Parameter:**
_stream_: The stream to read the data from.

### ReadInt32(System.IO.Stream)


Reads a 32bit unsigned integer in big-endian format.

**Parameter:**
_stream_: The stream to read the data from.

### ReadString(System.IO.Stream, int)


Reads a unicode string of the specified length.

**Parameters:**

_stream_: The stream to read the data from.

_length_: The number of characters in the string.


