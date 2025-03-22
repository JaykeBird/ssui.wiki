SSUI Design Principles
======================

This document outlines the design principles for SSUI's controls. This should be the guiding document when wanting to create new controls for the project, as well as wanting to make visual modifications to existing controls. This combines a previously-internal design document with additional previously-unwritten rules and practices. Thus far, this is my most comprehensive document about how to design and develop for SSUI.

Please reach out to me (JaykeBird) if you have any questions.

## Terminology / Goals ##

The Solid Shine UI project is aimed to help developers create consistent UIs with only small amounts of additional effort. The end result should be a UI that looks pleasing for end users. Developers shouldn't need to create or mess with ResourceDictionary objects or create custom control templates (but flexibility should be provided so that developers can fine-tune the UI to what they want).

SSUI also aims to fill some holes that are present in the standard WPF library, adding controls like the IntegerSpinner, FileSelect, and the ColorPickerDialog. These controls should also be consistent with the SSUI theming, but given that they may be used without building the entire UI using SSUI, these controls shouldn't stand out _too much_ amongst standard WPF controls.

Developers and contributors following this guide and creating controls for SSUI should be knowledgeable about C# and the design principles of WPF - specifically things like dependency properties, routed events, and control templates.

I will define "developers" to be the engineers/designers/developers who consume the SSUI library and use it in their projects.

I will define "users" or "end users" as the people who ultimately use the program/project that the developer is creating.

## General Rules ##

When creating controls (or dialogs), these general rules should be followed:

- Outline controls in a border (this doesn't apply to controls that are designed to be placed within others, such as SelectableUserControl, although border support should still be present)
- Make sure there is decent spacing/padding - at least 3 px between content and border (although the user should be able to override using Padding or other appropriate property)
- Avoid bold/italics text; use spacing for emphasis
- Do not color text for emphasis or to draw attention - you cannot guarantee this color will be discernable (either due to color scheme setting or disability)
- Controls must respond to keyboard, mouse, touch, and stylus. All primary/essential functionality must be accessible via all methods. Secondary functions should be accessible via most/all.

## Properties / Dependency properties ##

### Dependency properties

Whenever reasonable, dependency properties should be used. This is especially true for properties that affect a Control's appearance. Dependency properties enable binding, styling, animating, and other WPF/Avalonia features for developers to use.

If you write an auto property such as `public string Title { get; set; } = "MyControl's Title"`, you may as well set that up as a dependency property instead:

```csharp
        public static DependencyProperty TitleProperty = DependencyProperty.Register(
            "Title", typeof(string), typeof(MyControl),
            new PropertyMetadata("MyControl's Title"));

        public string Title
        {
            get => (string)GetValue(TitleProperty);
            set => SetValue(TitleProperty, value);
        }
```

(For Avalonia, instead use styled properties where possible, and direct properties otherwise.)

Even classes that aren't controls should try to inherit from `DependencyObject` to enable making dependency properties (where it makes sense).

### Property usage

A property's `get` part should always just be a matter of returning a stored value (for dependency properties, that'll be done via `GetValue`). No extra logic or anything else should occur here; I especially want to avoid raising exceptions while trying to get a property's value - if a property doesn't have a defined value, then return `null` (and make sure to mark the property as nullable), and use the property's name and documentation to help guide developers for when it's best to use this property.

If, for setting a property, validation or other calculations are needed, then this may require some extra work. If it's a dependency property, you can just simply add in a property changed handler in the dependency property's PropertyMetadata (see most controls' implementation of `ColorScheme` for an example of this); otherwise, some minor logic can be added into the `set` part of a property (such as updating related properties), but it should be kept to a minimum. If any further logic or work is needed, then developers should then be guided towards calling a `Initialize` or `Start` method where the remaining logic can occur.

That being said, it may be good to see what WPF/Avalonia-offered methods can be used rather than trying to do work in the C# backend - things such as using binding and converters, or triggers and commands. This way, we can keep more properties as dependency properties, and we can also open up the controls' logic to be overwritten by developers when they create their own control templates.

## Routed Events ##

It is also recommended to use routed events for situations where a developer may be expecting a routed event. It may be good to compare against similar controls in the WPF library to see which events are routed. Click events must always be routed events. (For ease of developing, this can be quickly accomplished by reusing the "Click Handling" section of code from other controls such as CheckBox.)

While dependency properties should be used whenever and wherever possible, routed events can be used primarily for where you deem it best for the control. It is certainly recommended to use routed events as much as possible as well, but it isn't so steadfast a design requirement.

## Colors / Brushes ##

Controls should never use hardcoded color values. Instead, the coloring of controls should be taken from the ColorScheme that the developer (or user) has selected.

However, developers are not required to use a ColorScheme object (especially if they only want to use a few controls, and not take in the entire library). To that end, developers should be able to set a control's appearance by using brush properties, similar to what you'd expect out of a standard WPF or Avalonia control.

### ApplyColorScheme

The best way to implement the best of both worlds is to bind the control's appearance to the brush properties via XAML, and then use the `ApplyColorScheme` method in the control to set these brush properties from a ColorScheme object. Changing the ColorScheme property should then call the ApplyColorScheme method.

For a good and easy-to-follow example, please look to see how IntegerSpinner and DoubleSpinner implement the ColorScheme property. A number of other controls, such as FlatButton and StackPanel, have additional properties that make them not good examples to start with for trying to learn this implementation.

See the table below for guidelines about which ColorScheme colors to use for what within the ApplyColorScheme method. Note that these are guidelines, and so differences are okay, as long as the resulting control doesn't look too out of place alongside the other SSUI controls.

ColorScheme Item            | Usage
----------------------------|----------------------------------------------------------------------------------------------
Main color                  | Emphasis, make things stand out (often too vibrant to be of much use though)
Secondary color             | Use for background of controls that should "pop out", such as buttons. Also usable for emphasis/status (i.e. IsSelected).
Background color            | Background of window; use for background for controls that should blend in with the window (not common)
Light background color      | Background of controls that should "sink in", such as panels.
Border color                | Use for border of control
Highlight color             | Use for border while control is highlighted (mouseover, focus)
Second highlight color      | Use for background while control is highlighted (mouseover, focus)
Third highlight color       | Use for background while control is being clicked/activated, or for emphasis/status (i.e. IsSelected)
Selection color             | Use for border while control is being clicked/activated (often too dark for much other usage, although it is also used in FlatWindow)
Foreground color            | Use for text/content of control, like any other WPF control
Light disabled color        | Use for the background of controls while disabled
Dark disabled color         | Use for the text/foreground/border of controls while disabled
Window title bar color      | **ONLY** for usage in title bar of window (FlatWindow)
Window inactive color       | **ONLY** for usage in title bar of window, when not focused (inactive) (FlatWindow)
Window title bar text color | **ONLY** for usage for text in title bar of window (FlatWindow)

Also include special handling if the color scheme is a High Contrast theme (check via ColorScheme.IsHighContrast). If so, do not use the MainColor and SecondaryColor properties; instead, rely upon the BackgroundColor or HighlightColor respectively. Some additional details or flourishes should also be hidden (either set to the BackgroundColor or set to transparent) if a High Contrast theme is being used; the goal here is to focus on readability.

Note that in version 2.0, the ColorScheme object will be replaced with a much more comprehensive SsuiTheme object.

## Templated control vs UserControl ##

Templated controls (a Control/ContentControl with a ControlTemplate) offer a lot more flexibility and direct control over the appearance of the control for developers. However, it also does have its caveats, and can make certain actions harder to accomplish than using a UserControl. Thus, depending upon the control, it may be preferable to use one method or another.

Here's some factors to consider to help decide upon using one or the other:

Templated Control                                                 | UserControl
------------------------------------------------------------------|-----------------------------------------------------
Expect developers to set control's content (via Content property) | Control's contents is either statically set or controlled via specific properties or methods
Developers will want to name child elements                       | Developers don't need direct access to child elements
Developers will access/use this control a lot directly            | This control is used internally by other SSUI controls (i.e. TabDisplayItem)
Allow developers to directly extend/overwrite control appearance  | Control appearance only changeable through set properties/methods
Able to use existing Control properties to affect appearance      | Need to create custom properties to accomplish the same task (i.e. PanelBorderBrush)
Content property present when it makes sense in a ContentControl  | Always has a Content property, can be inadvertently changed by a developer
More set up to interact with child elements in control            | Can directly access/handle events from child elements with no extra fuss

If creating a templated control, it's a bit more difficult to actually directly access the child controls in the template from code, such as to add handlers for events or to modify the appearance or behavior of the child controls. As is recommended by Microsoft, child controls should be modified via the XAML ControlTemplate whenever possible, using dependency properties and template binding.

Where it is absolutely needed (such as listening to events directly), child controls can be accessed by giving the child control a name in the template, locating that control using `FindName` within an override of `OnApplyTemplate`, and then assigning a field to that control for usage later; doing this should be kept to a minimum though. The more of these named controls that we have, the more we're needing developers' templates to name their controls, and the more that we're expecting their templates to look and act the same; this decreases flexibility and customizability. However, that's not to say usage of this should be avoided - just minimized. If you will be needing these named controls, make sure to publicly document them, including their name, their type, and the function they play in the control, so that developers supplying their own template can make sure to put those in.

If a control heavily depends upon accessing and handling events of child controls, it may be preferred to instead use a UserControl. With a UserControl, we can get direct access and handling of child elements, although it comes at the cost of limiting developers' abilities to directly access any child controls or content they may want to set.

The eventual end goal, though, should be that all controls that a developer will drop directly into their UI should be templated controls.

In my experience, a lot more work can be done via using template binding, dependency properties, and templated controls than you may think; it may just take a bit of extra time, thinking, and potentially reengineering to make a control work as a templated control vs using a UserControl.

## CornerRadius ##

If and when reasonable, a control should have a CornerRadius dependency property.

This can be easy to implement by wrapping the Control's contents in a Border element, and then binding the Border's CornerRadius property to the Control's CornerRadius property.

Note that there are situations, depending upon the controls in the border itself, where this simple solution doesn't work too well. In such situations, another border with a VisualBrush may need to be used. Please see the implementation that IntegerSpinner or DoubleSpinner use for an example of this. How FlatButton implements CornerRadius is the easy ideal solution to use when possible.

Always set the CornerRadius to 0 by default. I want to expose the CornerRadius properties as an option for users that want to use it, but using rounded corners does not match the default style for SSUI. You should test your control against CornerRadius values all the way up to 8, to make sure it looks acceptable at 0 or 8, and all ranges in between. I do not regularly test above the value of 8.
