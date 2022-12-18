[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/BrushFactory.md)
 
BrushFactory
============

```
SolidShineUi.BrushFactory
```

A class that creates various brushes conveniently.


## Methods

### Create(string)


Create a brush based upon a single color.

**Parameter:**
_hex_: The hex value of the color to use.

### Create(System.Windows.Media.Color, System.Windows.Media.Color, double)


Create a brush based upon two colors, made into a linear gradient.

**Parameters:**

_col1_: The first color.

_col2_: The second color.

_angle_: The angle of the gradient to be made.


### Create(System.Windows.Media.Color)


Create a brush based upon a single color.

**Parameter:**
_color_: The color to use.

### CreateCheckerboardBrush(double, System.Windows.Media.Brush, System.Windows.Media.Brush)


Create a brush with a checkerboard pattern, where the size and colors of the squares are customizable.

**Parameters:**

_squareSize_: The size of each square in the pattern. A size of 4 will create a pattern of 4x4 squares, each of alternating colors.

_brush1_: The brush to use for the first set of squares.

_brush2_: The brush to use for the second, alternating set of squares.


### CreateCheckerboardBrush(double, System.Windows.Media.Color, System.Windows.Media.Color)


Create a brush with a checkerboard pattern, where the size and colors of the squares are customizable.

**Parameters:**

_squareSize_: The size of each square in the pattern. A size of 4 will create a pattern of 4x4 squares, each of alternating colors.

_color1_: The color to use for the first set of squares.

_color2_: The color to use for the second, alternating set of squares.


### CreateFromImage(System.Uri, System.Windows.Media.TileMode)


Create a brush based upon an image, with tiling.

**Parameters:**

_location_: The location, such as a web address or file location, of the image to use.

_tile_: The tiling mode to use for tiling this image.


### CreateFromImage(System.Uri)


Create a brush based upon an image.

**Parameter:**
_location_: The location, such as a web address or file location, of the image to use.

### CreateFromImage(System.Windows.Media.ImageSource, System.Windows.Media.TileMode)


Create a brush based upon an image, with tiling.

**Parameters:**

_image_: The image to use.

_tile_: The tiling mode to use for tiling this image.


### CreateFromImage(System.Windows.Media.ImageSource)


Create a brush based upon an image.

**Parameter:**
_image_: The image to use.

