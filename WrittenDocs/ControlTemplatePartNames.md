The Solid Shine UI controls have a lot of properties to control their appearance. You should be able to
modify the appearance of the controls pretty heavily without needing to create a custom control template,
but if you still need or want to move forward with making your own template, please read on.

> [!NOTE]
> 
> This only applies to the WPF version of Solid Shine UI. I'll be writing a version in the future for the Avalonia version

One of the core concepts of many XAML frameworks, including WPF, is the idea of "lookless controls" - the logic and behavior is stored separately from the control's actual appearance. This means a developer could create their own appearance for a control, and it'll still have the same logic and functionality.

The appearance part in WPF is called a control template. Even though the logic and appearance are separated, the logic part may still expect or require certain elements to be present in the control template. For example, a scroll bar control usually expects to have scroll buttons to be able to hook up to, to allow users to click on the buttons to scroll by line.

To allow the logic (C# code) to find and interact with elements in a control template, it expects the elements to have certain names. So if you're developing your own control template for a control, you'll also want to include elements with the same names in your template. This document here lists what the expected named elements are for each control.

Only the controls listed below are built using a control template. Some other controls are instead based on UserControls and aren't quite as easily malleable in this way.

## SolidShineUi controls

### FlatButton / MenuButton / CheckBox / FlatWindow / Menu / ContextMenu / ContentContextMenu / ContentControlWithMenu

- None

These controls use a control template, but no named items are referred to by the logic. So if you're making your own control template for these, you don't need to worry about using specific names for any part of them.

### SplitButton

As a reminder, these elements need to be present in your control template for SplitButton, or else it will not function properly. These names are case sensitive.

Starting with 2.0, the expected type is actually ISsuiButton, which FlatButton implements.

| Name      | Type       | Function                                   |
|-----------|------------|--------------------------------------------|
| PART_Main | FlatButton | The main button portion of the SplitButton |
| PART_Menu | FlatButton | The menu button portion of the SplitButton |

### SelectPanel

Starting with version 1.9.8, the SelectPanel's contents need to IClickSelectableControl, rather than SelectableUserControl.

As a reminder, these elements need to be present in your control template for SelectPanel, or else it will not function properly. These names are case sensitive.

Starting with 2.0, the ItemsControl (PART_Ic) is not actually needed.

| Name    | Type         | Function                                                                                      |
|---------|--------------|-----------------------------------------------------------------------------------------------|
| PART_Ic | ItemsControl | The element which the SelectPanel's children are rendered within                              |
| PART_Sv | ScrollViewer | The scroll viewer that contains the ItemsControl - used for the AllowParentScrolling property |

### TabControl

The TabDisplayItem is the control that is used to render the actual "tabs" in Solid Shine UI's tab control; the TabDisplayItem control does not have a control template. You can supply your own control to use for rendering tabs in your own control template for the TabControl, with the below limitation in mind:

In versions prior to 2.0, you'd need to build your own user control in WPF that inherited from TabDisplayItem in order to be usable by the TabControl. Starting with version 2.0, you can provide any control as long as it inherits the ITabDisplayItem interface.

For the TabControl itself, here's what's needed for its control template. As a reminder, these elements need to be present in your control template for TabControl, or else it will not function properly. These names are case sensitive.

Starting in version 2.0, PART_Content isn't needed anymore, and btnScrollLeft and btnScrollLeft are expecting type ISsuiButton, which FlatButton does implement.

| Name           | Type         | Function                                                                                                            |
|----------------|--------------|---------------------------------------------------------------------------------------------------------------------|
| PART_TabBar    | ItemsControl | The element that contains the TabDisplayItem children (the child tabs, in the tab bar)                              |
| PART_TabScroll | ScrollViewer | The scroll viewer that contains the tab bar                                                                         |
| PART_Content   | Border       | The control which contains the current tab's content (specifically, this is the border around the ContentPresenter) |
| PART_TabMenu   | MenuButton   | The menu button which displays the TabListMenu when it is clicked on                                                |
| btnScrollLeft  | FlatButton   | The button used for scrolling the horizontal tab bar to the left when there are more tabs than can fit in the view  |
| btnScrollRight | FlatButton   | The button used for scrolling the horizontal tab bar to the right when there are more tabs than can fit in the view |

### IntegerSpinner / DoubleSpinner / LongSpinner / StringSpinner / TimeSpinner

The various spinner controls did not use control templates prior to version 2.0. All of them have identical control templates, so this element is common to each of these.

As a reminder, this element need to be present in your control template for the related spinner control, or else it will not function properly. These names are case sensitive.

| Name      | Type    | Function                                                  |
|-----------|---------|-----------------------------------------------------------|
| PART_Text | TextBox | The text box that values are displayed in, and typed into |

### PositionSelect

The RelativePositionSelect control in the 1.9.x versions did not use a control template, and thus could not be
customized in this way. This control template started to be used with version 2.0.

As a reminder, these elements need to be present in your control template for SelectPanel, or else it will not function properly. These names are case sensitive.

| Name                     | Type    | Function                                             |
|--------------------------|---------|------------------------------------------------------|
| PART_Selector            | Ellipse | The selector ellipse, for the user to select a value |
| PART_VerticalLinesGrid   | Grid    | The grid used to draw the vertical snap lines        |
| PART_HorizontalLinesGrid | Grid    | The grid used to draw the horizontal snap lines      |

### ParticleEmitter

The ParticleEmitter's template wasn't properly set in version 2.0. Please use the version in 2.0.1 or later.

ParticleEmitter's control template is pretty simple (just a grid), and so shouldn't really need replacing.

As a reminder, this element need to be present in your control template for the related spinner control, or else it will not function properly. These names are case sensitive.

| Name      | Type    | Function                                  |
|-----------|---------|-------------------------------------------|
| grid      | Grid    | The grid used for rendering the particles |

## SolidShineUi.PropertyList controls

### PropertyList

The ExperimentalPropertyList control in the 1.9.x versions did not use a control template, and thus could not be customized in this way. This control template started to be used with version 2.0.

| Name           | Type       | Function                                                        |
|----------------|------------|-----------------------------------------------------------------|
| PART_PropList  | StackPanel | The element that the property names and editors are loaded into |
| PART_TypeLabel | TextBlock  | The label that is used to display the observed object's type    |

## SolidShineUi.Ribbon controls

The Ribbon and related controls were added in version 2.0, so these control templates are only available in version 2.0 and later.

### Ribbon

The RibbonTabDisplayItem is the control that is used to render the actual "tabs" in Solid Shine UI's Ribbon control; the RibbonTabDisplayItem control does not have a control template. You can supply your own control to use for rendering tabs in your own control template for the Ribbon, but your control will need to inherit from RibbonTabDisplayItem.

As a reminder, these elements need to be present in your control template for Ribbon, or else it will not function properly. These names are case sensitive.

| Name             | Type         | Function                                                                        |
|------------------|--------------|---------------------------------------------------------------------------------|
| PART_TabBar      | ItemsControl | The element that contains the tab list at the top of the Ribbon                 |
| PART_TabScroll   | ScrollViewer | The scroll viewer that contains the tab list ItemsControl                       |
| PART_Content     | Border       | The control which contains the area where the current tab's groups are rendered |
| PART_MainContent | ItemsControl | The element that renders the groups of the currently selected Ribbon tab        |
| PART_MainScroll  | ScrollViewer | The scroll viewer that contains the groups ItemsControl                         |

### RibbonGroup / RibbonButton / RibbonMenuButton / RibbonContentControl / RibbonCheckBox / Gallery / GalleryItem

- None

These controls use a control template, but no named items are referred to by the logic. So if you're making your own control template for these, you don't need to worry about using specific names for any part of them.

### RibbonSplitButton

As a reminder, these elements need to be present in your control template for RibbonSplitButton, or else it will not function properly. These names are case sensitive.

| Name      | Type       | Function                                         |
|-----------|------------|--------------------------------------------------|
| PART_Main | FlatButton | The main button portion of the RibbonSplitButton |
| PART_Menu | FlatButton | The menu button portion of the RibbonSplitButton |

### RibbonFileMenu

As a reminder, these elements need to be present in your control template for RibbonFileMenu, or else it will not function properly. These names are case sensitive.

| Name       | Type   | Function                                            |
|------------|--------|-----------------------------------------------------|
| PART_Popup | Popup  | The base popup object that contains the opened menu |
| btn_Border | Border | The "File" button                                   |
