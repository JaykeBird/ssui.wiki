# Solid Shine UI Button Controls

Buttons are some of the most basic elements of UI design. For Solid Shine UI, I've created my own drop-in replacements for various WPF and Avalonia button controls, as well as a few additional button controls.

Here, we'll dive into each of these buttons and the features they provide. Again, these are meant as drop-in replacements, so most functionality present with a WPF or Avalonia button will also be present here, alongside a couple other added features and appearance properties.

The four button controls we'll go into are:

- **FlatButton** - a replacement for the standard Button control
- **MenuButton** - a button that displays a menu when clicked
- **SplitButton** - a two-part button: the main part can be clicked like a regular button, and the secondary part opens a menu with more options
- **FlatRepeatButton** - a replacement for the standard RepeatButton control

What you don't see on that list is a ToggleButton - instead of a dedicated button for this functionality, all of the above buttons include toggleable functionality with them (enabled via the `SelectOnClick` property). I'll discuss that in its own dedicated section.

Let's start now with talking about the FlatButton, as well as properties present in all buttons.

## FlatButton / common button properties

The FlatButton is the most basic button control present in Solid Shine UI, and is essentially nothing more than a rectangle that reacts to being clicked on by a mouse - like you'd expect with a button control.

(I named this the FlatButton to go along with the existing FlatWindow in Solid Shine UI. In addition, this was made back when Windows 7 and Windows 8 were the newest versions of Windows and the system-themed buttons all used gradients for the background.)

All of your standard button properties are here - use the Content property to set what is displayed inside the button, and use the Padding property to set how much space there is between the content and the edges of the button (and optionally use HorizontalContentAlignment and VerticalContentAlignment properties to also affect how the content is displayed inside the button).

```xml
<ssui:FlatButton Padding="7" HorizontalContentAlignment="Left" >
    <StackPanel Orientation="Horizontal">
        <Image Source="smiley.png" />
        <TextBlock Text="Button Text" Margin="2,0" />
    </StackPanel>
</ssui:FlatButton>
```

Like other WPF button controls, the FlatButton has a Click event which is raised whenever the button is clicked using the left mouse button or other primary interaction method (the button being touched via pen or touch input, or the Space key being pressed on the keyboard). In addition, the FlatButton has a RightClick event, which is raised when using the right mouse button or a secondary interaction method. While right-clicking is primarily associated with displaying a context menu, this event also opens up other options if desired for your UI - that being said, it's probably a good idea to provide a label in your UI notifying the user about what right-clicking the button can/will do, as that isn't a common action to take with a button (or provide some other way to access the same functionality).

There are a few functions in the standard WPF or Avalonia button that does not work with the Solid Shine UI FlatButton though; most notable of which will be the IsDefault property. Due to how the WPF and Avalonia systems are designed, I'm not able to replicate the functionality of this property on my own. Instead, you will need to continue to use the standard WPF/Avalonia Button control, or find an alternative way to implement the same functionality. For similar reasons, the IsCancel property is also not present.

Random fun fact: all of the button controls inherit the IClickSelectableControl interface, so these can be used as items in a SelectPanel if desired (starting with version 1.9.8 and version 2.0).

## Appearance Properties

A major change from standard WPF/Avalonia buttons is additional appearance properties.

### Backgrounds and Borders

The `Background` property sets the background brush of the button in its default state, and the `BorderBrush` sets the brush for the border used around the edge of the button; these properties are typical in all WPF controls. Additional properties are present to change the background and border while the button is in its "highlighted" and "clicked" states - the "highlighted" state occurs when the button has focus or the mouse cursor is over the button, and the "clicked" state occurs when the button is actively being clicked/pressed.

Use this table to determine which property will affect the button's background or border brush based upon the state its in. (Later states in the table will override the previous states, so "Disabled" will override all other states).

| State       | Background brush property | Border brush property      | Set when                             |
|-------------|---------------------------|----------------------------|--------------------------------------|
| Default     | Background                | `BorderBrush`              | No other state is set                |
| Selected    | SelectedBrush             | `BorderSelectedBrush`      | IsSelected is true                   |
| Highlighted | HighlightBrush            | `BorderHighlightBrush`     | Has focus, or IsMouseOver is true    |
| Clicked     | ClickBrush                | `BorderHighlightBrush` (1) | Is being clicked (IsPressed is true) |
| Disabled    | DisabledBrush             | `BorderDisabledBrush`      | IsEnabled is false                   |

(1) (a dedicated property for setting the border brush is not present for the "clicked" state; instead, the `BorderHighlightBrush` is used here as well)

With the presence of all of these properties, you're able to fully control the appearance of each button in all states without having to rely upon creating a custom style or control template. (Actually, to be honest, I created this control years ago before I fully understood the concept of styles and templates, so these properties and the FlatButton control as a whole were all made back when I wanted to achieve these changes without knowing how to make a custom style or template.)

Of course, these are a lot of brush properties to set for an individual button control. To make it easier to apply these properties, you have some options. The pure XAML option would be to create a custom style which you set all the brush properties onto, and then apply it to any or all button instances you want. The Solid Shine UI option would be to use a ColorScheme object; you can store one as an app resource or somewhere and then apply it to a FlatButton (and also most other Solid Shine UI controls/windows) via the `ColorScheme` property. (ColorScheme can also be set via binding if the parent control/window also has a `ColorScheme` property.)

```xaml
<ssui:FlatWindow x:Name="window" Title="My Window" >
    <StackPanel>
        <ssui:FlatButton Content="Btn 1" ColorScheme="{Binding ElementName=window, Path=ColorScheme}" />
        <ssui:FlatButton Content="Btn 2" ColorScheme="{Binding ElementName=window, Path=ColorScheme}" />
        <ssui:FlatButton Content="Btn 3" ColorScheme="{Binding ElementName=window, Path=ColorScheme}" />
    </StackPanel>
</ssui:FlatWindow>
```

### Additional Appearance Properties

There's a few other appearance properties to mention as well, beyond just the brushes.

The `TransparentBack` property will cause the button to hide its background and border when in the "default" state, and display the border only when in the "highlight", "clicked", or "selected" states. This can help with reducing the amount of visual noise in an UI with fewer colors and lines, and is also good for simulating the look of a toolbar.

The `UseAccentColors` property pairs with having a ColorScheme set via the `ColorScheme` property. If the set ColorScheme includes a separate set of accent colors, the `UseAccentColors` property can be used to make the button use the accent colors rather than the ColorScheme's standard colors. These accent colors can be used to draw focus to a particular button or action in an UI (such as highlighting a "Create" button in a dialog about making a new item).

```csharp
ColorScheme cs = new ColorScheme(mainColor: Colors.CornflowerBlue, accentColor: Colors.LightOrange);
FlatButton fb = new FlatButton();
fb.Content = "Button 1";
fb.ColorScheme = cs;
fb.UseAccentColors = true; // this Button will be light orange in color, not blue
myWindow.Content = fb;
```

Finally, the button controls have a few other appearance options that you'd expect from a WPF or Avalonia control: `BorderThickness` can be used for setting how thick the border around the button is (including setting it to 0 all around to completely hide the border), and `CornerRadius` can be used to turn the corners into rounded corners (by default, this is 0 for completely straight corners).

All of the button controls in Solid Shine UI (the FlatButton, MenuButton, SplitButton, and FlatRepeatButton) have all of these same properties, and can be modified in the same ways.

## Selecting a Button (ToggleButton functionality)

In the above states table, you probably noticed a state called "Selected"; this is the state that is used when the button has its `IsSelected` property set to true; this is the equivalent to the `IsChecked` property of a ToggleButton.

All button controls in Solid Shine UI - not just the FlatButton - have the ability to emulate the functionality of a ToggleButton. To set this up, there's two properties to keep in mind:

- `SelectOnClick`: when set to true, this will cause the button to toggle between being selected and not selected when it's clicked - this is essentially the functionality you'll expect to see with a ToggleButton
- `IsSelected`: this is the property you can use to get the current selection status of the button; you can also set this property to set a button as selected even without using the `SelectOnClick` property.

Changes to the `IsSelected` property will also raise the `IsSelectedChanged` event.

When a button is selected, its appearance is altered by the presence of a few properties, which you can modify to set how you want the button to appear while it's selected:

- `SelectedBrush`: sets the brush to use for the background of the button
- `BorderSelectedBrush`: sets the brush to use for the border around the edges of the button
- `BorderSelectionThickness`: sets the thickness of the border around the edges of the button

By default, the border thickness is set to 2 pixels thick around the edges of the button when the button is selected; this provides a much more obvious indicator that the button is being selected, but you can of change it to 1 or any other value via the `BorderSelectionThickness` property.

```xaml
<ssui:FlatWindow x:Name="window">
    <ssui:FlatWindow.Resources>
        <BooleanToVisibilityConverter x:Key="btv" />
    </ssui:FlatWindow.Resources>

    <StackPanel>
        <ssui:FlatButton ColorScheme="{Binding ElementName=window, Path=ColorScheme}"
            Content="Click me!" SelectOnClick="True" x:Name="myButton" />
        <TextBlock Text="Oh hello!" Margin="4"
            Visibility="{Binding ElementName=myButton, Path=IsSelected, Converter={StaticResource btv}}" />
    </StackPanel>

</ssui:FlatWindow>
```

If you want to be clever, these properties can be used as an arbitrary extra state that you can use for your buttons that don't need the ToggleButton functionality. Since setting `IsSelected` to true will cause the button to use the "selected" state properties listed above, rather than the default state values, you can change `IsSelected` whenever you need to activate this extra state. Note, however, that the "highlighted" and "clicked" states will override the "selected" state.

## MenuButton

For when you want a menu to appear when you click on the button, that is what the **MenuButton** is for.

In reality, the functionality in this control wouldn't be too hard to implement on your own, but now it's much easier to just drop in this already-built control whenever you need it.

The MenuButton contains all of the properties present in the FlatButton control, along with a few extra to facilitate having a menu. Most importantly, you access and set the menu for the button via its Menu property.

```xaml
<ssui:MenuButton Content="Menu" TransparentBack="True">
    <ssui:MenuButton.Menu>
        <ssui:ContextMenu>
            <MenuItem Header="Item 1" />
            <Separator />
            <MenuItem Header="Item 2" />
        </ssui:ContextMenu>
    </ssui:MenuButton.Menu>
</ssui:MenuButton>
```

It's important to note that when setting the `Menu` property in XAML, you can't immediately go into defining the menu items; instead, you'll need to set the Solid Shine UI ContextMenu object first, and then within that, list the menu items. While this adds a bit of extra text to the XAML, it also opens up the possibility of using a resource or binding to set the menu that appears.

An obvious visual addition to the MenuButton is that by default, a little down arrow is displayed immediately to the right of the content, to indicate that clicking on this button will display a menu. You can hide this arrow via the `ShowMenuArrow` property, or you can force it to always remain at the right edge of the button (even when `HorizontalContentAlignment` is set to a different value) via the `KeepMenuArrowOnRight` property.

```xml
<ssui:MenuButton Content="Super Wide Button" HorizontalAlignment="Stretch"
    HorizontalContentAlignment="Left" KeepMenuArrowOnRight="True" />
```

### Additional MenuButton Options

To control how the menu is shown, the MenuButton provides a few more properties.

Firstly, you can use the `StaysOpen` property to keep the menu open even when it no longer has focus; pair this with the `StaysOpenOnClick` property for any menu items in the menu to prevent the menu from closing right away.

```xaml
<ssui:MenuButton Content="Multi-Select Menu" TransparentBack="True" StaysOpen="true" >
    <ssui:MenuButton.Menu>
        <ssui:ContextMenu>
            <MenuItem Header="Item 1" StaysOpenOnClick="true" IsCheckable="true" />
            <MenuItem Header="Item 2" StaysOpenOnClick="true" IsCheckable="true" />
            <MenuItem Header="Item 3" StaysOpenOnClick="true" IsCheckable="true" />
            <Separator />
            <MenuItem Header="Close Menu" />
            <!-- this one doesn't have 'StaysOpenOnClick', so this will close the menu -->
        </ssui:ContextMenu>
    </ssui:MenuButton.Menu>
</ssui:MenuButton>
```

You can also control the placement of the menu via the `MenuPlacement`, `MenuPlacementTarget`, and `MenuPlacementRectangle` properties. These are equivalent to the `Placement`, `PlacementTarget`, and `PlacementRectangle` properties on a ContextMenu or Popup control, and are applied to the menu when it is opened.

Note that the MenuButton is specifically designed to display a menu when clicked; you'll need to implement functionality into a FlatButton or other control to display a different kind of popup rather than a menu if you need that instead.

## SplitButton

The **SplitButton** feels like an important control (to me) for building more advanced UI designs, but it is annoyingly missing in WPF. So for Solid Shine UI, I've implemented my own SplitButton control.

In essence, a SplitButton is made of two parts: the larger main part acts like a regular button, performing a main action when you click on it; and the smaller secondary part acts more like a MenuButton, displaying a menu below with more actions and options for the user to select from. (I feel it's easier to understand when seen rather than described.) A SplitButton is great if there's one common action that you want users to have quick access to, and there's a collection of actions related to that common one that you want accessible nearby for when the occasional need arises.

One example is a Save split button where clicking on the main part will activate the "Save" command, and then additional commands like "Save as…", "Export…" or "Save Options…" are available in the menu. Another example could be a "Back" button in a web browser: the main part just goes back one page or location, while the menu displays a list of previously-visited pages that can be selected from.

```xaml
<ssui:SplitButton>
    <!-- content of the button -->
    <StackPanel Orientation="Horizontal">
        <Image Source="save.png" />
        <TextBlock Text="Save" Margin="2,0" />
    </StackPanel>
    <!-- the secondary part's menu -->
    <ssui:SplitButton.Menu>
        <ssui:ContextMenu>
            <MenuItem Header="Save As…" />
            <MenuItem Header="Advanced Save Options…" />
            <Separator />
            <MenuItem Header="Save all" />
        </ssui:ContextMenu>
    </ssui:SplitButton.Menu>
</ssui:SplitButton>
```

Similar to the MenuButton, a SplitButton contains the `StaysOpen`, `MenuPlacement`, `MenuPlacementRectangle`, and `MenuPlacementTarget` properties to control how and where the menu gets shown when the menu portion of the button is clicked. All other properties in FlatButton are present here too, including using `SelectOnClick` and `IsSelected` to provide ToggleButton-like functionality.

Various appearance properties are present to control where the menu portion of the button is placed, and how large it is. There are also appearance properties for the separator bar between the main portion and menu portion of the button. Let's describe these briefly:

- `ShowSeparator`: set if a separator should actually be displayed between the main and menu portions; without this separator, it may be hard to quickly distinguish between this SplitButton and a regular MenuButton
- `SeparatorBrush`: the brush to apply to the separator
- `SeparatorEdgeMargin`: set how big of a gap there is between the edges of the separator and the edges of the button. This is primarily a stylistic choice; try setting this to 0 or to other (non-negative) values to see what you like for your UI
- `SeparatorThickness`: set how thick the separator is; by default, this is 1 pixel thick, but you can also make this thicker if desired
- `MenuButtonPlacement`: set which side of the button that the menu portion is displayed on; by default, this is on the right side, but you could also set it to below the main portion via setting it to "Bottom" or even just hide it altogether via setting it to "None"
- `MenuButtonSize`: set how wide the menu portion of the button is; the larger this size, the larger of an area that can be clicked to activate the menu portion (if `MenuButtonPlacement` is set to "Top" or "Bottom", then this affects the height instead)

Clicking on the main portion of the button will raise the `Click` event and activate the command (if a command is provided). Clicking on the menu portion of the button will raise the `MenuClick` event (this is raised immediately after the menu is opened). If you use the right mouse button or a secondary interaction action on either portion of the button, this will raise the `RightClick` event.

For the default control template, custom XAML converters are used when setting the `BorderThickness`, `BorderSelectionThickness`, and `CornerRadius` properties of the SplitButton so that the values are applied predictably across the whole button, avoiding weird border thicknesses and rounded corners between the main and menu portions of the button.

## FlatRepeatButton

A RepeatButton is used to execute a certain command or function repeatedly while the button is being pressed (held down). The **FlatRepeatButton** is the Solid Shine UI version of this control, by taking a FlatButton and adding the repeating functionality to it.

```xaml
<ssui:FlatWindow x:Name="window">
    <StackPanel>
        <ssui:FlatRepeatButton ColorScheme="{Binding ElementName=window, Path=ColorScheme}"
            Content="Increase Counter" Delay="500" Interval="200"
            ExecuteCommand="{x:Static ssui:SpinnerBase.StepUp}" ExecuteCommandTarget="counter" />
        <ssui:IntegerSpinner Value="0" ShowArrows="False" x:Name="counter"
            ColorScheme="{Binding ElementName=window, Path=ColorScheme}" />
        <ssui:FlatRepeatButton ColorScheme="{Binding ElementName=window, Path=ColorScheme}"
            Content="Decrease Counter" Delay="500" Interval="200"
            ExecuteCommand="{x:Static ssui:SpinnerBase.StepDown}" ExecuteCommandTarget="counter" />
    </StackPanel>
</ssui:FlatWindow>
```

The FlatRepeatButton provides more fine functionality and triggers out of the box than a standard FlatButton, for situations where you want something triggered when the button is pushed down, while it is being held down, and/or when it's released. To achieve this, this control fires different events while it goes through the stages of being pressed (the mouse button or Space key being pushed down) and then released (the mouse button or Space key being released).

Essentially, when the button is pressed, the `PressBegins` event is raised, and then after a short delay, the `Execute` event will start to be raised over and over again while the button continues to be pressed, until you finally release the button and the `PressEnds` event is raised.

### Finer Control

For most use cases, just listening to the `Execute` event (or setting the `ExecuteCommand`) is all you need to use the FlatRepeatButton, and maybe changing the `Delay` and `Interval` properties a little bit.

However, if you need even finer control with specific actions while the button is interacted with, this is where the `PressBegins` and `PressEnds` events and the `ExecuteOnFirstClick` property can come in handy.

There is a short delay between the button being pressed (and `PressBegins` being raised) and the `Execute` event starting to be raised, to prevent a quick click being mistaken as pressing and holding for a tiny period. You can set how long this delay is via the `Delay` property, including setting it to 0 to not have a delay at all. Additionally, once raising the `Execute` event gets started, there is a short pause between each subsequent raising of that event; you can control how long that pause is via the `Interval` property - in other words, `Interval` sets how frequently the `Execute` event is being raised, with lower values meaning a higher frequency. (Both `Delay` and `Interval` are measured in milliseconds.)

If you press down on the button but then quickly release it before the `Delay` timer is elapsed, then the `Execute` event is raised just one, single time. By using a high enough `Delay` value, users can rely upon this to finely control how often `Execute` is raised, with just quick clicks to raise `Execute` once at a time as needed, or holding down the button for when they want `Execute` to be raised repeatedly for a little while. Additionally, you can disable this functionality (where `Execute` is raised once by a quick click) by setting `ExecuteOnFirstClick` to false, meaning that `Execute` will only start raising after the button is held down for long enough.

You may notice (especially if you've used the WPF or Avalonia RepeatButton) that I don't mention the Click event at all; for the FlatRepeatButton, the `Click` event is only fired once, when it is normally done for a FlatButton. For repeating actions, you'll want to make sure to listen to or use the `Execute` event. I didn't want to use "Click" as I only want to associate that event with the specific “clicking" action.

## Going from Here

The button is one of the most core pieces of a program's GUI. Again, the FlatButton is built as a drop-in replacement for WPF and Avalonia button controls.

If you want further information about the controls, you can view their dedicated documentation pages:

- [FlatButton](FlatButton)
- [MenuButton](MenuButton)
- [SplitButton](SplitButton)

If you want more information on the core classes that these buttons are built on top of, see these pages:

- [ButtonBase](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.primitives.buttonbase) (WPF)
- [Control](https://reference.avaloniaui.net/api/Avalonia.Controls/Control/) (Avalonia)
