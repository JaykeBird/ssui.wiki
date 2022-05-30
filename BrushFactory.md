BrushFactory
============

```
SolidShineUi.BrushFactory
```

A class that creates various brushes conveniently.


## Methods

### Create(System.Windows.Media.Color)


Create a brush based upon a single color.

**Parameters:**
_color_: The color to use.


### Create(System.String)


Create a brush based upon a single color.

**Parameters:**
_hex_: The hex value of the color to use.


### Create(System.Windows.Media.Color,System.Windows.Media.Color,System.Double)


Create a brush based upon two colors, made into a linear gradient.

**Parameters:**
_col1_: The first color.

_col2_: The second color.

_angle_: The angle of the gradient to be made.


### CreateFromImage(System.Windows.Media.ImageSource)


Create a brush based upon an image.

**Parameters:**
_image_: The image to use.


### CreateFromImage(System.Uri)


Create a brush based upon an image.

**Parameters:**
_location_: The location, such as a web address or file location, of the image to use.


