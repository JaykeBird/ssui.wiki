# SsuiTheme and Themed Controls

Solid Shine UI 2.0 implements a new theming system called SsuiTheme, that is meant to replace the existing ColorScheme class. ColorScheme will still be present and useable in SSUI 2.0, but will likely be phased out in version 3.0 (whenever that ends up coming).

## Introduction / Background

SsuiTheme is (in the same way ColorScheme was) a class that contains a small collection of properties that can be set and then quickly applied to all of the Solid Shine UI controls and windows. This is used in order to create programs that have a distinct visual identity that I designed myself, rather than using the theme and style present in WPF out of the box or using other popular theming libraries. One key element with using SsuiTheme or ColorScheme is the ability to dynamically change the theme during runtime; rather than themes needing to be preset or premade, instead a custom one can be created by the user while using the application and it can be applied across the whole UI.

To accomplish this, each Solid Shine UI control has a SsuiTheme and ColorScheme property where the SsuiTheme or ColorScheme can be put in, and then that control reads from that and updates its appearance accordingly.

SsuiTheme has a few advantages over ColorScheme:

- Properties are set as brushes rather than colors, allowing things like gradients to be used
- Property names that more accurately reflect how the brushes are used in controls
- With ThemedWindow, ThemedControl, and similar controls, the SsuiTheme is inherited down the element tree, rather than needing to be explicitly set onto each control
- More properties to better tweak how the appearance should look
- Supports more WPF features, like binding, freezing, and animating

The above points were the primary reasons why I decided to create a new class rather than simply overhauling ColorScheme. In order to accomplish all of those things, I'd pretty much have to rewrite ColorScheme anyway, so I decided to instead just make a new class. The name "SsuiTheme" also gives a better indication of what it is for, rather than the more generic name "ColorScheme".

A key difference, as explained in that last bullet point above, is that SsuiTheme is created as a WPF Animatable object. In this way, it participates in WPF's dependency property system (and so controls can bind to its brushes) and can be inherited down the tree (rather than having to set each control's ColorScheme property). However, this difference in implementation and how it was implemented introduced a few things to watch out for:

- Setting brushes or certain visual properties via XAML or in the constructor may get overwritten when the SsuiTheme is applied
      - Setting these properties *after* applying the SsuiTheme is fine though
      - You can use the ThemeValueExclude property to name the properties that you don't want to be updated when a theme is applied
- SsuiTheme by itself cannot be serialized easily (as it's a WPF dependency object)
      - Instead, you can create a SerializableSsuiTheme to use for serialization instead

## Using SsuiTheme in your application

### Creating a SsuiAppTheme

For using in your application, you should create a SsuiAppTheme rather than just a SsuiTheme.

SsuiAppTheme includes all of the features of SsuiTheme, and a few extra, like being able to set the theme of windows and setting an accent theme if desired. Most Solid Shine UI controls can support providing it a SsuiTheme, but also have special handling for SsuiAppTheme.

There are a few ways you can create a SsuiAppTheme to use in your application. You will want to store this in your App.xaml.cs file, or in a similar place where your app-wide properties and resources are stored.

The easiest would be to use one of the existing themes present in the SsuiThemes class. These come with Solid Shine UI to provide themes out of the box, and in future versions, more premade themes will be provided here as well.

As of version 2.0, these are present in SsuiThemes:

- `DarkTheme`: a dark grays and black theme to provide a standard "dark theme"
- `LightTheme`: a light grays and white theme to provide a standard "light theme"
- `SystemTheme`: a theme that uses the defined system colors in WPF to make a solid, neutral experience
- `SystemThemeRoundedCorners`: similar to SystemTheme, but most controls will have rounded corners
- High contrast themes: three high contrast themes are included to provide high contrast accessibility as needed

Version 2.0.1 also added a `WindowsAccentTheme` theme, for .NET 9 and later, which uses the current Windows accent color.

You are also able to create a SsuiTheme or SsuiAppTheme by providing it a base color which it will then use to generate a theme around that color (similar to doing so with a ColorScheme).

```csharp
public static SsuiAppTheme MyAppTheme { get; set; } = new SsuiAppTheme(Colors.CornflowerBlue);
```

You can also optionally provide an accent color to an SsuiAppTheme, which you can then selectively use on certain controls by setting their UseAccentTheme property to true.

```csharp
public static SsuiAppTheme MyAppTheme { get; set; } = new SsuiAppTheme(Colors.CornflowerBlue, accentColor: Colors.Orchid);
```

You are also able to import an existing ColorScheme to create a SsuiTheme or SsuiAppTheme out of (if, say, you're upgrading from Solid Shine UI 1.x), or you can just create a default SsuiTheme or SsuiAppTheme and set all of the brushes individually yourself.

SsuiAppTheme also has a SubitemTheme feature, which can apply different theming for subitems of certain controls, such as menus or SelectPanels.

### Using ThemedWindow

Once you have a SsuiAppTheme set for your application, you can then start applying it in your application where you have Solid Shine UI controls. (Note that this isn't exclusively just for the out-of-the-box Solid Shine UI controls either, you can create your own controls that support SsuiTheme! I'll cover this in a later section. So as to not give the wrong impression, I'll say "SSUI-themed controls" or "themed controls" rather than "Solid Shine UI controls".)

To set the theme onto a window (to apply to the themed controls within the window), you can use the `ThemedWindow` class as a drop-in replacement for the WPF Window. The only change with ThemedWindow is adding in support for setting a SsuiAppTheme to the window, which can then be inherited by any child themed controls.

You'll want to update the XAML side to make sure SolidShineUi is referenced (if it's not already) and change the Window to ThemedWindow:

```xml
<ssui:ThemedWindow x:Class="MyApp.MyWindow" x:Name="window"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:ssui="clr-namespace:SolidShineUi;assembly=SolidShineUi"
        mc:Ignorable="d" Title="My Window" >
   <!-- make sure to include the above xmlns:ssui reference -->
   <!-- your existing UI here -->
</ssui:ThemedWindow>
```

And then in the code-behind C# file or VB.NET file, change the window to inherit from SolidShineUi.ThemedWindow as well.

```csharp
public partial class MainWindow : SolidShineUi.ThemedWindow
```

```vb
Partial Public Class MainWindow Inherits SolidShineUi.ThemedWindow
```

And then you can set the window's SsuiTheme property to that SsuiAppTheme that you just created.

```csharp
    public MainWindow()
    {
        InitializeComponent();
        
        SsuiTheme = App.MyAppTheme; // <--- this sets up the color scheme for the window

        // the rest of your constructor code here
    }
```

And then that's it! Any SSUI-themed controls that you put in this window (either the ones included in Solid Shine UI, or ones you make yourself) will automatically inherit the SsuiTheme property and apply it properly.

After this, you can then change any of the brushes in App.MyAppTheme and the relevant controls will also update automatically.

Solid Shine UI also includes a FlatWindow, which is a more stylized window with a visual style that is designed to match the rest of the library and also utilize the SsuiAppTheme. You can choose to inherit from that instead if you want that full experience, or otherwise just use ThemedWindow if you don't want to change the window's style/appearance.

> [!WARNING]
> When a child control inherits the SsuiTheme from the window, this will overwrite the brushes you may have set for that control in XAML. You can re-set the properties as needed by listening to the window's `SsuiThemeApplied` event, or you can use the `ThemeValueExclude` property and include the name of that property to prevent it from being changed.

```xml
    <ssui:FlatButton x:Name="myFlatButton" Background="Red" ThemeValueExclude="Background" />
    <ssui:FlatButton x:Name="myFlatButton" Background="Red" HighlightBrush="#FF3333"
        ThemeValueExclude="Background,HighlightBrush" />
```

### Applying SsuiTheme directly to controls

Rather than using a ThemedWindow, you can instead just choose to apply the theme directly to certain controls. This may be useful if you're only wanting to use one or two Solid Shine UI controls rather than building a majority of your UI using SSUI-themed controls.

(Note that having a SsuiTheme is not *required* to use Solid Shine UI's controls. If you just only want to use a control or two, you can just put them in and set their brush properties directly like any other WPF control, rather than creating a whole SsuiAppTheme just to use in a few places.)

This can be done in the code-behind C# file or VB.NET file by setting the control's SsuiTheme property in your constructor or the Window's Loaded event. (Or if you've set up the SsuiAppTheme as a resource in XAML, then you can set it via XAML!)

```csharp
public void MainWindow_Loaded(object sender, EventArgs e)
{
    // your other code here

    mySpinner.SsuiTheme = App.MyAppTheme;
}
```

You can then…

- update the theme to a wholly new theme at any point by changing the SsuiTheme property
- change any of the brushes in the theme itself and the control will automatically update
- remove the SsuiTheme from the control by using the ClearSsuiTheme method

Note that when the SsuiTheme is applied to a control, this will overwrite the brushes you may have set for that control in XAML. You can re-set the properties as needed after setting the SsuiTheme, or you can use the ThemeValueExclude property in XAML and include the name of that property to prevent it from being changed.

```xml
    <ssui:IntegerSpinner x:Name="mySpinner" ButtonBackground="Red" ThemeValueExclude="ButtonBackground" />
```

## Other Features and More Notes

### Accent theme

The `SsuiAppTheme` class allows you to set an accent theme that you can use in any SSUI-themed control. This can be used to give certain controls a different color or pop, to help them stand out from the rest of the controls.

> [!NOTE]
> This is the recommended way to have controls with different colors. While `ThemeValueExclude` allows you to have a control ignore the SsuiTheme for a few properties (so that you can instead set them locally), that can become a cumbersome way to supply alternate theming for multiple controls. Setting the AccentTheme and SubitemTheme (explained in brief later) are the best ways to have differently-themed controls while using SsuiAppTheme.

There's a few ways to set up an accent theme for your SsuiAppTheme, one of the easiest being specifying a different accent theme color that's different from the main theme color in the constructor:

```csharp
    // we'll use Green as the main color, and Yellow as the accent color
    public static SsuiAppTheme AppTheme { get; set; } = new SsuiAppTheme(Colors.Green, Colors.Yellow);
```

You can also set or edit a SsuiAppTheme's accent theme via its `AccentTheme` property, allowing you to initialize the SsuiTheme a different way or to modify specific brushes in the accent theme.

From there, you can set `UseAccentTheme` on any control to have them use the accent theme's colors/brushes instead.

```xaml
    <flat:FlatButton Content="My Button 2" x:Name="btn2" UseAccentTheme="true" />
```

There is also a subitem theme that you can set in `SsuiAppTheme`, if you want the `Menu`, `ContextMenu`, and `SelectPanel` controls to use that for its child items instead. Make sure to also set the `UseSubitemThemeWith...` properties in the SsuiAppTheme to set which types of controls to use the subitem theme with. You won't need to change anything with the Menu, ContextMenu, or SelectPanel controls; they will start using the subitem theme with their child items automatically.

### Serializing SsuiTheme

The SsuiTheme and SsuiAppTheme classes themselves are not suited for your regular serialization methods like XML or JSON serialization. WPF dependency objects are generally not built for supporting this (although from what I've seen online, this is generally worked around by serializing objects or controls to XAML instead).

To help SsuiTheme and SsuiAppTheme fit in with your existing methods for XML or JSON serialization (such as for storing data in a settings file), I provided a companion class called SerializableSsuiTheme that can be easily converted to/from a SsuiTheme or SsuiAppTheme.

To create a SerializableSsuiTheme from your existing theme, you can just use ToSerializableObject

```csharp
var serializableTheme = MyAppTheme.ToSerializableObject();
```

This SerializableSsuiTheme can then be used in XML or JSON, and then when you later deserialize it and want to create a SsuiTheme or SsuiAppTheme from it, you have a few methods to do so:

```csharp
MyAppTheme = new SsuiAppTheme(serializableTheme);

// or

MyAppTheme = serializableTheme.ToSsuiAppTheme();
```

Note that you'll want to make sure you're matching up your types when converting back to a SsuiTheme or SsuiAppTheme: while a serialized SsuiAppTheme can be converted into a SsuiTheme no problem, a serialized SsuiTheme won't convert fully into a SsuiAppTheme without leaving some of its extra properties with their default values.

### Cloning, Freezing, and Animating a SsuiTheme

Since SsuiTheme (and SsuiAppTheme) take from the WPF Animatable class, this means that you can use the same methods to animate, freeze, or clone a SsuiTheme the same way you do with other similar objects in WPF:

```csharp
    SsuiAppTheme myTheme = new SsuiAppTheme(Colors.RosyBrown);

    // freezing to prevent further changes and to improve performance
    myTheme.Freeze();

    // we can make a clone that isn't frozen
    SsuiAppTheme newTheme = myTheme.Clone();

    // set up an animation
    newTheme.BeginAnimation(SolidShineUi.SsuiTheme.ButtonBackgroundProperty, new ObjectAnimationUsingKeyFrames()
    {
        Duration = new Duration(TimeSpan.FromSeconds(8)),
        RepeatBehavior = RepeatBehavior.Forever,
        FillBehavior = FillBehavior.HoldEnd,
        KeyFrames = new ObjectKeyFrameCollection()
        {
            new DiscreteObjectKeyFrame(new SolidColorBrush(Colors.Red)),
            new DiscreteObjectKeyFrame(new SolidColorBrush(Colors.Blue)),
            new DiscreteObjectKeyFrame(new SolidColorBrush(Colors.Orange)),
            new DiscreteObjectKeyFrame(new SolidColorBrush(Colors.Yellow), KeyTime.FromPercent(0.95))
        }
    });

    // we can make a clone of that too, with the current animation value now statically applied
    SsuiAppTheme newNewTheme = newTheme.CloneCurrentValue();
```

> [!TIP]
> If you are not planning on providing customization to your end users, and there's going to be no need to change any of a theme's brushes after you've set up the theme, I would recommend freezing it just for that little extra bit of performance afterwards.

```csharp
public static SsuiAppTheme MyAppTheme { get; set; } = new SsuiAppTheme(Colors.CornflowerBlue, accentColor: Colors.Orchid);

private void App_Startup(object sender, StartupEventArgs e)
{
    // your other app startup code here
    // (including potentially any code where you tweak MyAppTheme)

    // freeze the theme once you're done; note that now this can't be changed later!
    MyAppTheme.Freeze();
}
```

See Microsoft's documentation on [WPF Freezable objects](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/advanced/freezable-objects-overview) for more information on freezing.

## Creating Your Own Themed Control

Most of the controls in Solid Shine UI have built-in support for applying and using a SsuiTheme, and if you want to, you can set up your own custom controls to also be able to support applying and using a SsuiTheme too!

Solid Shine UI comes with "themed" versions of various base WPF controls that contains most of the logic and code needed: a `ThemedControl`, `ThemedContentControl`, and `ThemedUserControl`. Just change your control to inherit from one of these "themed" ones in place of the standard WPF control.

After that, you will then want to override the OnApplySsuiTheme method, and within there, set which properties to update with the applied SsuiTheme. You can use this code snippet to get started:

```csharp
    /// <inheritdoc/>
    protected override void OnApplySsuiTheme(SsuiTheme ssuiTheme, bool useLightBorder = false, bool useAccentTheme = false)
    {
        base.OnApplySsuiTheme(ssuiTheme, useLightBorder, useAccentTheme);
        if (useAccentTheme && ssuiTheme is SsuiAppTheme ssuiAppTheme)
        {
            ApplyTheme(ssuiAppTheme.AccentTheme);
        }
        else
        {
            ApplyTheme(ssuiTheme);
        }

        void ApplyTheme(SsuiTheme theme)
        {
            // put in your own code for applying theme values here
            //
            // updating the BorderBrush is already handled by the base method, so no need to worry about that here
            //
            // if you have dependency properties, use ApplyThemeBinding:
            ApplyThemeBinding(ForegroundProperty, SsuiTheme.ForegroundProperty, theme);
        }
    }
```

The recommended way to apply theme brushes to your controls is to use the `ApplyThemeBinding` method, which will set up the binding between the SsuiTheme object and the dependency properties in your control. With the binding, this means that any changes to the theme itself will reflect immediately with your control. ApplyThemeBinding will also check the `ThemeValueExclude` property for you, to skip any bindings that you want excluded (as the binding part is what will overwrite what's been set for the property previously).

Keep in mind that `null` can be passed in for theme. ApplyThemeBinding can handle the null value, it will then clear the existing SsuiTheme binding instead.

For examples of how I have implemented this, take a look at the OnApplySsuiTheme code for [TabControl](https://github.com/JaykeBird/ssui/blob/main/SolidShineUi/TabControl.cs#L953), [SpinnerBase](https://github.com/JaykeBird/ssui/blob/main/SolidShineUi/Utils/SpinnerBase.cs#L492), and [PositonSelect](https://github.com/JaykeBird/ssui/blob/main/SolidShineUi/PositionSelect.cs#L325).

If you're wanting to look into using the SubitemTheme for child controls within your control, you can use the [OnApplySsuiTheme code for ContextMenu](https://github.com/JaykeBird/ssui/blob/main/SolidShineUi/ContextMenu.cs#L511) as a starting point (just change `sat.UseSubitemThemeWithMenus` to `sat.UseSubitemThemeWithPanels`).

If your control may create and display windows and you want to pass a SsuiAppTheme to it, you can use this code to try to locate a SsuiAppTheme:

```csharp
    SsuiAppTheme TryGetSsuiAppTheme()
    {
        if (SsuiTheme is SsuiAppTheme sat)
        {
            // in most cases, it should be this - the inherited SsuiTheme is most likely an SsuiAppTheme
            return sat;
        }
        else if (Window.GetWindow(this) is ThemedWindow fw)
        {
            // okay, let's try to pull from the parent window if possible, as it should have a SsuiAppTheme as its theme
            return fw.SsuiTheme;
        }
        else
        {
            // okay, we'll have to go with a default or fallback value
            // this can be creating a new SsuiAppTheme for a gray-ish color, or using something like SsuiThemes.SystemTheme
            return new SsuiAppTheme();
        }
    }
```

And that should mostly cover it!
