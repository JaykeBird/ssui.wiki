[Back to home](Home) | [Back to Reference](Reference) | [View raw text](GeneratedDocs/TabItem.md)
 
TabItem
=======

```
SolidShineUi.TabItem
```

A tab that can be added onto a **SolidShineUi.TabControl**. Each tab has a title, icon, and close button by default.


## Constructors

### TabItem


Create a TabItem.

## Properties

### AllowDrop


Get or set if this tab can be used as a target in drag-and-drop operations.


**Remarks:**

Note that this only sets if this tab can recieve data dropped onto it in the tab bar. The elements inside the tab can set their own AllowDrop property if you want to drop items inside the tab's contents.
This property does not need to be set to allow tab drag-and-drop on the TabControl (for rearranging tabs). Tab drag-and-drop is controlled via the **SolidShineUi.TabControl.AllowTabDragDrop** property.


### CanClose


Get or set if this tab can be closed via the UI (i.e. the close button).


**Remarks:**

This property does not prevent this tab being closed via other means, such as **SolidShineUi.TabItem.Close** or **SolidShineUi.SelectableCollection`1.Remove(`0)**.


### CanSelect


Get or set whether this tab can be selected via UI.


### Content


Get or set the content to display when this tab is selected.


### DisplayDirtyState


Get or set if the tab should display the state of its IsDirty property. When set to true, an asterisk (*) will be added to the title when it is dirty.


### ExtraTabElement


Get or set the element to display on the right side of the tab, next to the Close button.


### Icon


Get or set the icon to display with this tab.


### IsDirty


Get or set if the tab is dirty.


### IsVisible


Get or set if this tab is visible in the UI.


### Padding


Get or set the padding (or space) applied around the tab's title and icon. (This does not set the padding for the content.)


### ShowIcon


Get or set if an icon is shown for this tab. The icon section of the tab will be visible if this is true, even if there is no icon set.


### TabBackground


Get or set the brush displayed in the background of the tab. This will override the color of the TabControl itself, but transparency does allow the standard color to show through.


### TabContextMenu


Get or set the menu that appears when you right-click on the tab in the TabControl.


### Title


Get or set the title of this tab.


### ToolTip


Get or set the ToolTip to display when the mouse is hovering over this tab.


### Visibility


Get or set if this tab is visually displayed in the UI.


## Methods

### BringIntoView


Attempt to bring the current tab into view on the tab bar

### Close


Close this tab (and remove it from the TabControl), if it is currently in a TabControl.

**Remarks:**

This function can be run regardless of the state of the ```CanClose``` property.


### RaiseDragEvent(string, System.Windows.DragEventArgs)


Instructs the TabItem to raise a particular drag-and-drop event, used internally to support drag-and-drop in TabControls.

**Parameters:**

_ev_: The name of the event to raise.

_e_: The DragEventArgs to include with the event.


**Remarks:**

Due to how the WPF architecture is set up, routed events are not possible within the TabItem class, and thus regular .NET events are used instead.
This method allows visual representations of a TabItem (such as TabDisplayItem) to handle drag and drop events and hand them off to the TabItem.
Although the TabItem and TabDisplayItem in Solid Shine UI don't support being a drag source by themselves (excepting to drag and drop tabs within
a TabControl), the GiveFeedback and QueryContinueDrag events are present as well, in case it is needed by classes that inherit TabItem.
See **SolidShineUi.TabItem.RaiseGiveFeedbackEvent(System.Windows.GiveFeedbackEventArgs,System.Boolean)** and **SolidShineUi.TabItem.RaiseQueryContinueDragEvent(System.Windows.QueryContinueDragEventArgs,System.Boolean)**
for methods for raising those events.


### RaiseGiveFeedbackEvent(System.Windows.GiveFeedbackEventArgs, bool)


Invoke the GiveFeedback event for drag-and-drop.

**Parameters:**

_e_: The GiveFeedbackEventArgs to pass to the event.

_preview_: Determine if the PreviewGiveFeedback event should be raised, rather than GiveFeedback.


**Remarks:**
See the remarks for **SolidShineUi.TabItem.RaiseDragEvent(System.String,System.Windows.DragEventArgs)** for more information.

### RaiseQueryContinueDragEvent(System.Windows.QueryContinueDragEventArgs, bool)


Invoke the QueryContinueDrag event for drag-and-drop.

**Parameters:**

_e_: The QueryContinueDragEventArgs to pass to the event.

_preview_: Determine if the PreviewQueryContinueDrag event should be raised, rather than QueryContinueDrag.


**Remarks:**
See the remarks for **SolidShineUi.TabItem.RaiseDragEvent(System.String,System.Windows.DragEventArgs)** for more information.

## Fields

### TitleProperty


A dependency property object backing the related property. See the property itself for more details.


### IsDirtyProperty


A dependency property object backing the related property. See the property itself for more details.


### DisplayDirtyStateProperty


A dependency property object backing the related property. See the property itself for more details.


### CanCloseProperty


A dependency property object backing the related property. See the property itself for more details.


### ShowIconProperty


A dependency property object backing the related property. See the property itself for more details.


### CanSelectProperty


A dependency property object backing the related property. See the property itself for more details.


### IconProperty


A dependency property object backing the related property. See the property itself for more details.


### TabBackgroundProperty


A dependency property object backing the related property. See the property itself for more details.


### ContentProperty


A dependency property object backing the related property. See the property itself for more details.


### PaddingProperty


A dependency property object backing the related property. See the property itself for more details.


### VisibilityProperty


A dependency property object backing the related property. See the property itself for more details.


### TabContextMenuProperty


A dependency property object backing the related property. See the property itself for more details.


### AllowDropProperty


A dependency property object backing the related property. See the property itself for more details.


### ToolTipProperty


A dependency property object backing the related property. See the property itself for more details.


### ExtraTabElementProperty


A dependency property object backing the related property. See the property itself for more details.


## Events

### TitleChanged


Raised when the Title property is changed.


### IsDirtyChanged


Raised when the IsDirty property is changed.


### DisplayDirtyStateChanged


Raised when the DisplayDirtyState property is changed.


### CanCloseChanged


Raised when the CanClosed property is changed.


### ShowIconChanged


Raised when the ShowIcon property is changed.


### CanSelectChanged


Raised when the CanSelect property is changed.


### IconChanged


Raised when the tab's icon is changed.


### TabBackgroundChanged


Raised when the tab's background is changed.


### ContentChanged


Raised when the tab's content property is changed.


### PaddingChanged


Raised when the Padding property is changed.


### VisibilityChanged


Raised when the tab's visibility property is changed.


### AllowDropChanged


Raised when the AllowDrop property is changed.


### DragEnter


Raised when data is dragged into the TabItem.


### DragOver


Raised when data is dragged within this TabItem. This event is raised continuously while the data is over the tab.


### DragLeave


Raised when data is dragged out of this TabItem, and is not dropped.


### Drop


Raised when data is dropped within this TabItem.


### GiveFeedback


Raised while a drag-and-drop action is occurring, allowing feedback to be provided to the user and the drop target.


### QueryContinueDrag


Raised while a drag-and-drop action is occurring, allowing the drag-and-drop to be cancelled in certain situations.


### PreviewDragEnter


Raised when data is dragged into this TabItem. This is a tunneling version of the **SolidShineUi.TabItem.DragEnter** event.


### PreviewDragOver


Raised when data is dragged within this TabItem. This is a tunneling version of the **SolidShineUi.TabItem.DragOver** event.


### PreviewDragLeave


Raised when data is dragged out of this TabItem, without being dropped. This is a tunneling version of the **SolidShineUi.TabItem.DragLeave** event.


### PreviewDrop


Raised when data is dropped within this TabItem. This is a tunneling version of the **SolidShineUi.TabItem.Drop** event.


### PreviewGiveFeedback


Raised while a drag-and-drop action is occurring, allowing feedback to be provided to the user and the drop target.
This is a tunneling version of the **SolidShineUi.TabItem.GiveFeedback** event.


### PreviewQueryContinueDrag


Raised while a drag-and-drop action is occurring, allowing the drag-and-drop to be cancelled in certain situations.
This is a tunneling version of the **SolidShineUi.TabItem.QueryContinueDrag** event.


### ToolTipChanged


Raised when the tab's ToolTip property is changed.


