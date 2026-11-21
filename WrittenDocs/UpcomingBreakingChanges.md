Upcoming Breaking Changes
=========================

This is a central list of breaking changes that will be coming in future versions of Solid Shine UI.
Rather than making a lengthy reminder every time I make a new release, now it'll all be compiled here.

Please check on this page as you're planning to update your projects to new versions of Solid Shine
UI, so that you can see what changes are upcoming that you should prepare for.

This list is broken up by the version number that the breaking change is expected to occur in. In
other words, all the things listed under version 3.0 will be changes that will be occuring and
releasing in that version; all versions prior to 3.0 will not have those changes.

## Version 2.1

- ApplySsuiTheme method in `ThemedControl`, `ThemedContentControl`, `ThemedUserControl` will be changed to allow `SsuiTheme` to be nullable
    - In other words, `ApplySsuiTheme(SsuiTheme? theme, ...)` with the added question mark
    - The method already supports passing in null, just wanted to reflect this in the code
    - If you have a custom themeable control that overrides ApplySsuiTheme, you'll have to tweak your code a bit
- Adding/removing properties for SsuiTheme:
    - Adding MainMenuBarBackground
    - Adding AlternateMenuBarBackground
    - Adding ToolbarTrayBackground
    - Removing AllowTitleBarThemeOnMenus
- Replacing UseTitleBarTheme on Menu with UseAlternateBackground
    - This should make it more clear what this property (combined with the new AlternateMenuBarBackground) is for, and provide even further fine-tune control
- Adding UseTitleBarBackground property to FlatWindow
    - A practice I use in some of my apps, being codified finally into my own UI library
    - Who could I possibly blame for not getting this done sooner?
- Redesign of "Multiselect" property in SelectPanel
    - Instead, it will control whether the SelectPanel is actively in multi-selecting mode, where clicking on controls (even without holding Ctrl) will add them to the selection
    - To control if the collection itself supports multiple selections, instead edit the collection's CanSelectMultiple property
    - Will be better experience for non-keyboard usage, better clarity on functionality, and will allow better UI to be built that more visibly reflects the SelectPanel's state
- I'll be adjusting various controls to make sure `ColorSchemeChanged` is always raised after `ApplyColorScheme` is called
    - Currently for a number of controls, the event is raised before `ApplyColorScheme` actually applies the color scheme's values to the controls; the `ColorScheme` property itself has been updated though
    - Also `ColorSchemeChanged` will be changed to a DependencyPropertyChangedEventHandler
- Further adjustment to BrushSerializer to have different parsing/writing for certain values, more similar to something like Avalonia's RelativePoint or CSS values (e.g., to allow "100%", rather than "1.0" and setting "b")
    - This will not be backwards compatible with the existing version of BrushSerializer
    - I'll also add in a separate method to support deserializing brushes from the existing version of BrushSerializer
    - This should hopefully be the last major change to existing functionality in BrushSerializer. In order for this class to be helpful, it needs to stay stable

## Version 2.2

- `ColorScheme` will be marked as obsolete, will be removed in version 3.0
- `ExperimentalPropertyList` will be removed
    - Transition to `PropertyList` instead
- `RelativePositionSelect` (the non-templated control) will be removed
    - Transition to `PositionSelect` instead

## Version 3.0

Version 3.0 is not expected to come out for a short while still. Version 2.0 took about 3 years to
develop, and I have not yet started any work on 3.0 at all, if that's any reference.

Thus, there should be ample time right now to prepare for the upcoming changes below.

- .NET Framework will be dropped as a supported platform
- .NET 5 through 9 will be dropped as supported versions
    - Minimum will at least be .NET 10, although I may end up bumping that up to .NET 12
- `ColorScheme` will be removed
    - `SsuiTheme` is the new recommended way to do theming in SSUI
- Certain classes will be moved to a separate repo
    - These will be the non-UI ones, such as SelectableCollection, ArithmeticParser, WildcardMatch
    - This will allow me to offer these classes/features without tying them to any UI platform
