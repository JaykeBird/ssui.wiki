Customizing the FlatWindow's Appearance
=======================================

The [FlatWindow](FlatWindow) class is Solid Shine UI's replacement for the standard WPF window. While you can still use all other aspects of Solid Shine UI while not using the FlatWindow, the FlatWindow integrates well with the other controls and can help with providing a consistent UI. FlatWindow also adds some customization features to allow you to modify how the title bar is rendered.

This page will focus on the properties that are available for FlatWindow and how to use them to customize aspects of the window and title bar.

(Note for RTL systems: there will be a lot of references to top-right and top-left. For RTL (right-to-left), these are reversed, so top-right becomes top-left and vice versa. Otherwise, all content here is the same.)

## Modifying the Caption Buttons and window actions

All windows, by default, display the full Minimize-Maximize-Close caption buttons in the top-right corner. While the [ResizeMode](https://learn.microsoft.com/en-us/dotnet/api/system.windows.window.resizemode) property already provides some control over what actions are displayed and enabled, the FlatWindow gives a lot more fine control over the display of the caption buttons.

The `CaptionDisplayType` property allows you to set specifically which caption buttons should be displayed in the top-right. This way, you can show just the Maximize and Close buttons, a combination that wasn't possible with native WPF. Note that this property only affects what's visually shown in the top-right.

To disable the Minimize or Maximize actions (and/or disabling other functions like resizing the window), you should pair setting `CaptionDisplayType` with either setting the appropriate `ResizeMode` property, and/or use [DisableMaximizeAction](https://github.com/JaykeBird/ssui/wiki/FlatWindow#disablemaximizeaction) and [DisableMinimizeAction](https://github.com/JaykeBird/ssui/wiki/FlatWindow#disableminimizeaction). Using these alone will not update `CaptionDisplayType` in current versions, so you'll need to use both together to make sure the actions and appearance match what you intend (I plan to address this further in version 2.0).

Starting with versions 1.9.5 and 2.0, you can edit the width and size of the caption buttons via the `CaptionButtonPadding` property.

## Adding your own content onto the title bar

You are able to add content onto the top title bar area of the FlatWindow, without needing to use Windows APIs or other libraries.

Using the `TopLeftElement` property, you can place content in the very top-left corner of the window, to the left of the icon and title. This can be, for example, a menu bar or a custom title to use instead of a plain-text title. If desired, you can also set `ShowTitle` and `ShowIcon` to false to hide the standard window icon and title in that corner.

Using the `TopRightElement` property, you can place content in the top-right corner of the window, immediately to the left of the caption buttons. This could be some buttons in a grid, another menu bar, or anything else that seems fitting immediately next to the caption buttons.

By default, content displayed in the `TopLeftElement` and `TopRightElement` properties are set to be interact-able and not be a draggable area of the title bar (i.e. for moving the window). If the content displayed is decorative or visual and does have interactive elements, you can set `ExcludeTopLeftElementFromChrome` and/or `ExcludeTopRightElementFromChrome` to false to allow them to be considered part of the title bar, and users can use that area for clicking and dragging the window.

## Using custom brushes

By default, you can use a [ColorScheme](https://github.com/JaykeBird/ssui/wiki/ColorScheme) object for setting the appearance of a FlatWindow at once. You can also choose to set the various brush properties to more fine-tune the appearance, either in conjunction with a ColorScheme or without using one at all.

If you're going to set brushes in conjunction with a ColorScheme object, be sure to change the brushes after you set the ColorScheme, as setting the ColorScheme will overwrite the previous brush settings.

Use these brush properties to set the appearance of the window:

* `Background` - used for the background of the title bar and non-client areas of the window
* `ContentBackground` - used for the background of the actual content (client area) of the window, where the main window contents are displayed
* `BorderBrush` - used for the border around the edges of the window
* `CaptionButtonsBrush` - used for the icons of the caption buttons in the top-right corner
* `CaptionTextBrush` - used for the title text of the window
* `HighlightBrush` - used for when a caption button is highlighted (i.e. has a mouse over it or has keyboard focus)
* `SelectionBrush` - used for when a caption button is being clicked
* `InactiveBackground` - used for the background of the title bar when the window doesn't have focus
* `InactiveTextBrush` - used for the title text of the window, when the window doesn't have focus

These brushes can all be used to give the windows a fully unique and tailored experience and colors.

## Going from here

You can interact and use a FlatWindow just like you do a standard WPF window. You can view the [FlatWindow docs](https://github.com/JaykeBird/ssui/wiki/FlatWindow) for a comprehensive list of FlatWindow-exclusive properties and methods, and you can view Microsoft's documentation for the [WPF window](https://learn.microsoft.com/en-us/dotnet/api/system.windows.window) for everything else that a window can do.
