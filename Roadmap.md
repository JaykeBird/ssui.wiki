SolidShineUI Library Roadmap
============================

This is the general roadmap for the future of this library.

In general, this roadmap is based upon the year I plan to implement the given items and are not tied to a specific version.

This file will be edited as I make adjustments and changes. Nothing here is set in stone.

## Done

- Release version 1.7
  - NuGet support
  - .NET 5.0 support
- Release version 1.8
  - Keyboard shortcut classes
  - Improvements to FontSelectDialog
  - TabControl is now ready!
- Release version 1.8.1
  - Bug fixes
- Release version 1.8.2
  - Tab drag/drop
  - Improvements to KeyRegistry
  - Additional XML comments for code
- Release version 1.8.3
  - Bug fixes
- Release version 1.9
  - Rewrite SelectPanel to not base from UserControl
    - To help with this, SelectableCollection can be used
  - Add "light theme" and "dark theme" to ColorScheme
  - first pass at PropertyGrid control
- Versions 1.9.2 and 1.9.3
  - Further work on PropertyGrid
  - .NET 7.0 support
  - Bulk of online documentation set up
- Version 2.0
  - Revamp/polish all existing controls
  - Redesigned ColorScheme (to be called SsuiTheme)
  - New TimeSpinner, StringSpinner, ParticleEmitter controls

## Future

### First Half 2027

- Ribbon control
- Toolbar control
- ColorPicker control
- More premade SsuiThemes (e.g., Office 2010 theme, Visual Studio 2019 theme)
- TabControl vertical tabs
- Preview of Avalonia port?

### Later 2027

-   Avalonia port of most controls
-   New SelectableControl for SelectPanel?
-   Multiple TabControl drag-and-drop (named groups)
-   More editors for PropertyList (Pen, Matrix, ImageSource)
-   SsuiTheme editor dialog
    -   Use editor in PathfinderJson and PropertyBuilder as basis

### 2028

-   Ribbon control/tab rearrangement
-   Improve drag-drop visuals of TabControl
-   Tear off Ribbon groups
-   XML support for Ribbon/Toolbar
-   Typography support in FontSelectDialog
-   Finish Avalonia port of controls

### 2029

-   New major version - 3.0
    -   Drop .NET Framework support, .NET Standard
    -   Minimum .NET version: 10.0 or 12.0
-   DataTable, DataInputDialog (might be pushed back)
    -   Will rely on core bits of PropertyList
    -   Will require a global static list of property editors (rename to data type editors?), rather than a list being stored in a PropertyList instance
-   JSON support for Ribbon, Toolbar, SsuiTheme, keyboard shortcuts
-   Generic commands library?
-   More color spaces/profiles support?
    -   CMYK, CIELAB
-   Consider breaking library into separate parts?
    -   Non-UI elements in one package (i.e. WildcardMatch, ArithmeticParser)
    -   PropertyList and DataTable in its own package
    -   Ribbon, Toolbar in their own packages

### 2030

-   Figure out what I wanna even do after that