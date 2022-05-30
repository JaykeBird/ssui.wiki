StreamExtensions
================

```
SolidShineUi.Utils.StreamExtensions
```

Extension methods for Streams. Used in color palette file handling. In the future, I may remove this file.


## Methods

### ReadAsciiString(System.IO.Stream,System.Int32)


Reads a ASCII string of the specified length.

**Parameters:**

_stream_: The stream to read the data from.

_length_: The number of characters in the string.


### ReadSingleBigEndian(System.IO.Stream)


Reads a 4-byte floating point value from the current stream using big-endian encoding and advances the position of the stream by four bytes.

**Parameter:**
_stream_: The stream to read the data from.

**Parameters:**

_stream_: The stream to read the data from.


### ReadStringBigEndian(System.IO.Stream,System.Int32)


Reads a unicode string of the specified length in big-endian format.

**Parameters:**

_stream_: The stream to read the data from.

_length_: The number of characters in the string.


### ReadStringBigEndian(System.IO.Stream)


Reads a unicode string from the current stream in big-endian format. The string is prefixed with the length.

**Parameter:**
_stream_: The stream to read the data from.

**Parameters:**

_stream_: The stream to read the data from.


### ReadUInt16BigEndian(System.IO.Stream)


Reads a 2-byte unsigned integer from the current stream using big-endian encoding and advances the position of the stream by two bytes.

**Parameter:**
_stream_: The stream to read the data from.

**Parameters:**

_stream_: The stream to read the data from.


### ReadUInt32BigEndian(System.IO.Stream)


Reads a 4-byte unsigned integer from the current stream using big-endian encoding and advances the position of the stream by four bytes.

**Parameter:**
_stream_: The stream to read the data from.

**Parameters:**

_stream_: The stream to read the data from.


